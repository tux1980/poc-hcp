# Hosted Control Planes on Bare Metal (Disconnected)

> **Public repository / dedicated lab environment**
>
> This repository documents how we built an OpenShift **Hosted Control Plane (HCP)** cluster
> with bare-metal workers in a **fully disconnected** environment.
> The "bare-metal" workers are KVM virtual machines that are managed through an emulated BMC (Redfish).
> The working directory used throughout this README is **`/var/poc-hcp`**.

**Important:** All usernames, passwords, IP addresses and hostnames in this repository are freely chosen
values for an isolated lab. Real secrets (pull secret, kubeconfigs, etcd encryption keys) are **not** part
of this repository.

**Related repository:** The management cluster used here was built in
[tux1980/poc-berlin](https://github.com/tux1980/poc-berlin) (agent-based install, disconnected, Quay mirror, OSUS).

---



## Table of Contents

1. [Overview](#1-overview)
2. [Lab Environment](#2-lab-environment)
3. [Install the Multicluster Engine (MCE)](#3-install-the-multicluster-engine-mce)
4. [Configure the Bare Metal Operator](#4-configure-the-bare-metal-operator)
5. [Assisted Service in a Disconnected Environment](#5-assisted-service-in-a-disconnected-environment)
6. [Make the Mirrored Releases Visible (ClusterImageSet)](#6-make-the-mirrored-releases-visible-clusterimageset)
7. [Worker VMs and Redfish BMC (sushy-tools)](#7-worker-vms-and-redfish-bmc-sushy-tools)
8. [Hardware Inventory: NMStateConfig, InfraEnv, BareMetalHosts](#8-hardware-inventory-nmstateconfig-infraenv-baremetalhosts)
9. [MetalLB on the Management Cluster](#9-metallb-on-the-management-cluster)
10. [Create the Hosted Cluster](#10-create-the-hosted-cluster)
11. [Access the Hosted Cluster and Configure Ingress](#11-access-the-hosted-cluster-and-configure-ingress)
12. [DNS Pitfalls (and How We Fixed Them)](#12-dns-pitfalls-and-how-we-fixed-them)
13. [Advanced Cluster Management (ACM) on Top of MCE](#13-advanced-cluster-management-acm-on-top-of-mce)
14. [Make the Hosted Cluster Truly Disconnected](#14-make-the-hosted-cluster-truly-disconnected)
15. [Node Configuration: MachineConfig and Tuned](#15-node-configuration-machineconfig-and-tuned)
16. [Scaling the Hosted Cluster](#16-scaling-the-hosted-cluster)
17. [OpenShift on OpenShift (KubeVirt Hosted Cluster)](#17-openshift-on-openshift-kubevirt-hosted-cluster)
18. [Destroying the Hosted Cluster](#18-destroying-the-hosted-cluster)
19. [Lessons Learned](#19-lessons-learned)
20. [Open Topics](#20-open-topics)
21. [References](#21-references)

---

## 1. Overview

### What is a Hosted Control Plane?

In a classic OpenShift cluster, the control plane (API server, etcd, controllers) runs on dedicated
master nodes. With **Hosted Control Planes**, the control plane runs as **pods on a management cluster**.
The hosted cluster itself only has worker nodes.

```text
┌──────────────────────────────────────────────────────┐
│ Management cluster (3 compact nodes)                 │
│   MCE + ACM, HyperShift operator, Assisted Service   │
│   Namespace "hosted-hosted":                         │
│     etcd, kube-apiserver, controllers, ... (pods)    │
└──────────────────────────────────────────────────────┘
                 │  API (MetalLB IP), Konnectivity
                 ▼
┌──────────────────────────────────────────────────────┐
│ Hosted cluster "hosted": worker nodes only           │
│   hcp-worker0, hcp-worker1 (+ hcp-worker2 as spare)  │
│   installed by the Assisted Installer via Redfish    │
└──────────────────────────────────────────────────────┘
```

Benefits: less hardware per cluster, fast cluster creation, and central operations of many clusters.

### What this lab covers

- MCE and ACM on an existing disconnected management cluster
- Bare-metal workers booted through a **Redfish BMC** with **virtual media** (no manual ISO handling)
- Static network configuration (bond + VLAN) during discovery
- Everything disconnected: mirrored images, mirrored catalogs, local update service (OSUS)
- Scaling (manual and automatic), MachineConfigs and Tuned profiles through NodePools

We used the official lab [RHsyseng/hypershift-baremetal-lab](https://github.com/RHsyseng/hypershift-baremetal-lab)  
(branch `lab-4.18`) as a guide and adapted it to OCP 4.22 and a disconnected setup.

### Software versions

| Component | Version |
|---|---|
| OpenShift (management + hosted) | 4.22.22 |
| Multicluster Engine (MCE) | 5.0.0 (channel `stable-5.0`) |
| Advanced Cluster Management (ACM) | 5.0.0 |
| MetalLB Operator | 4.22 |
| RHCOS (discovery ISO) | 9.8.20261026-0 |
| `hcp` CLI | from the MCE download route |

### Repository layout

| File / directory | Content |
|---|---|
| `01`–`02` | MCE operator and MCE instance |
| `03`–`04a` | Assisted Service and mirror configuration |
| `04b` | Visible ClusterImageSets for the mirrored releases |
| `05`–`07` | NMStateConfigs, InfraEnv, BareMetalHosts |
| `08`–`09` | MetalLB on the management cluster |
| `10.hostedcluster-live.json` | HostedCluster spec (without secrets) |
| `11`–`13` | MetalLB and ingress inside the hosted cluster |
| `14` | ACM instance (MultiClusterHub) |
| `15`–`16b` | Mirrored catalog and CA bundles for the hosted cluster |
| `17` | Example MachineConfig |
| `18`–`19` | Additional worker `hcp-worker2` |
| `20` | Tuned profile (hugepages) |
| `kvm/` | libvirt definitions of the worker VMs |
| `mirror/` | `registries.conf`, image content sources, CA certificates |
| `sushy/` | sushy-tools (Redfish emulator) configuration |

### Further reading

- [What are hosted control planes? (Red Hat)](https://www.redhat.com/en/topics/containers/what-are-hosted-control-planes)
- [Demystify the architecture of OpenShift hosted control planes](https://developers.redhat.com/articles/2026/07/08/demystify-architecture-openshift-hosted-control-planes)
- [Red Hat Documentation: Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/index)

---

## 2. Lab Environment

### Bastion / KVM host `storm4`

`storm4` is a RHEL 9 server. It runs:

- the KVM virtual machines (management cluster and HCP workers)
- the libvirt network `ocp-net` with dnsmasq (DNS for the lab)
- the Quay mirror registry `quay.ocp.berlin.test:8447`
- an HTTP server for the RHCOS images (port `8080`)
- sushy-tools as Redfish BMC (port `8000`)

### IP plan

The machine network is `192.168.60.0/24` on **VLAN 40**. The VLAN tag is set **inside** the nodes
(bond0 → bond0.40). `storm4` reaches VLAN 40 through `virbr1.40` with explicit `/32` host routes.

| Purpose | IP / name |
|---|---|
| storm4 (DNS, NTP, Quay, HTTP, Redfish) | `192.168.60.1` |
| Management cluster API VIP | `192.168.60.10` (`api.pb-poc.ocp.berlin.test`) |
| Management cluster nodes | `192.168.60.11`–`.13` |
| Management cluster ingress VIP | `192.168.60.20` (`*.apps.pb-poc.ocp.berlin.test`) |
| HCP workers `hcp-worker0` / `1` / `2` | `192.168.60.31` / `.32` / `.33` |
| Hosted cluster API (MetalLB) | `192.168.60.40` (`api.hosted.ocp.berlin.test`) |
| Hosted cluster ingress (MetalLB) | `192.168.60.41` (`*.apps.hosted.ocp.berlin.test`) |
| VM network (VLAN 100) | `192.168.70.0/24` |

**[LAB]** Add host routes for every new IP on VLAN 40:

```bash
nmcli connection modify virbr1.40 +ipv4.routes "192.168.60.31/32, 192.168.60.32/32, 192.168.60.33/32, 192.168.60.40/32, 192.168.60.41/32"
nmcli device reapply virbr1.40
```

`device reapply` activates the routes without taking the interface down.

### Disconnected setup

The cluster nodes have **no internet access**. Only the NetApp storage is allowed:  
We did this already in the previous GitHub Repo (poc-berlin, airgapped OCP+V Cluster)

```bash
iptables -I FORWARD 1 -o enp132s0f0 -s 192.168.60.0/24 -d 10.32.97.1,10.32.97.3 -j ACCEPT
iptables -A FORWARD -o enp132s0f0 -s 192.168.60.0/24 -j DROP
```

Quick check from a node (Or just ping from a node, up to you!):

```bash
oc debug node/ocp4-node1.pb-poc.ocp.berlin.test -- chroot /host \
  curl -s -m5 -o /dev/null -w "internet: %{http_code}\n" https://quay.io
```

Expected: `internet: 000`. Means "000" - No Internet!

### Working with two clusters

We merged both kubeconfigs into one file with two short contexts, `mgmt` and `hosted`
(see [chapter 11](#11-access-the-hosted-cluster-and-configure-ingress)). All commands in this README
use `--context mgmt` or `--context hosted`.

---

## 3. Install the Multicluster Engine (MCE)

MCE provides cluster lifecycle management, the **HyperShift operator** and the **Assisted Service**.

### Step 1: Find the right channel and catalog

In a disconnected cluster, the default catalog `redhat-operators` does not exist. Check which catalog
and channel provide MCE:

```bash
oc get packagemanifest multicluster-engine -n openshift-marketplace \
  -o jsonpath='{.status.catalogSource}{"  default: "}{.status.defaultChannel}{"\n"}'
```

In our lab: catalog `cs-redhat-operator-index-v4-22`, channel `stable-5.0`.

### Step 2: Install the operator

File: `01.create-mlo-objects.yaml` (Namespace, OperatorGroup, Subscription)

```bash
oc apply -f 01.create-mlo-objects.yaml
oc get csv -n multicluster-engine -w | grep multicluster-engine
```

Wait until the phase is `Succeeded`.

**Pitfall:** If the Subscription points to `source: redhat-operators`, it fails with
`CatalogSourcesUnhealthy`. Always use your mirrored catalog.

### Step 3: Create the MCE instance

File: `02.create-mce-instance.yaml`

```bash
oc apply -f 02.create-mce-instance.yaml
oc get mce -w
```

Wait until the status is `Available`. HyperShift is enabled by default.

`availabilityConfig: Basic` runs one replica per component, which is enough for a lab.
Use `High` for production hosting clusters.

### Step 4: Check the HyperShift addon

```bash
oc get managedclusteraddons -n local-cluster hypershift-addon
oc get pods -n hypershift
```

Expected: `AVAILABLE=True`, `DEGRADED=False`, and the `operator` pods running.

---

## 4. Configure the Bare Metal Operator

The Bare Metal Operator (Metal3) only watches its own namespace by default. Our BareMetalHosts
live in `hardware-inventory`, so it must watch **all** namespaces:

```bash
oc patch provisioning/provisioning-configuration \
  -p '{"spec":{"watchAllNamespaces":true}}' --type merge

oc get pods -n openshift-machine-api | grep metal3-baremetal-operator
```

The `metal3-baremetal-operator` pod restarts with the new setting.

This only works on clusters installed with platform `BareMetal`
(`oc get infrastructure cluster -o jsonpath='{.status.platformStatus.type}'`).

---

## 5. Assisted Service in a Disconnected Environment

The Assisted Service builds the **discovery ISO** and installs the workers. In a disconnected
environment it needs three things the connected lab doesn't need:

1. The RHCOS ISO and rootfs from an **internal HTTP server**
2. A **mirror configuration** (`registries.conf` + CA), so the agents pull from Quay
3. An image **signature policy** fix for the discovery ISO (see [chapter 8](#8-hardware-inventory-nmstateconfig-infraenv-baremetalhosts))

### Step 1: Find the matching RHCOS build

The cluster knows which RHCOS build belongs to its release:

```bash
oc get configmap coreos-bootimages -n openshift-machine-config-operator \
  -o jsonpath='{.data.stream}' | jq -r '
  .architectures.x86_64.artifacts.metal.release,
  .architectures.x86_64.artifacts.metal.formats.iso.disk.location,
  .architectures.x86_64.artifacts.metal.formats.pxe.rootfs.location'
```

### Step 2: Download and verify (on storm4, which has internet)

```bash
mkdir -p /var/poc-hcp/rhcos && cd /var/poc-hcp/rhcos
curl -LO -C - <ISO-URL from step 1>
curl -LO -C - <ROOTFS-URL from step 1>

# Compare with the checksums from the cluster
oc get configmap coreos-bootimages -n openshift-machine-config-operator \
  -o jsonpath='{.data.stream}' | jq -r '
  .architectures.x86_64.artifacts.metal.formats.iso.disk.sha256,
  .architectures.x86_64.artifacts.metal.formats.pxe.rootfs.sha256'
sha256sum /var/poc-hcp/rhcos/*
```

### Step 3: Serve the files via HTTP

```bash
podman run -d --name rhcos-http --restart=always -p 8080:8080 \
  -v /var/poc-hcp/rhcos:/var/www/html:z,ro \
  registry.access.redhat.com/ubi9/httpd-24

systemctl enable podman-restart.service
```

`podman-restart.service` makes sure `--restart=always` containers come back after a reboot.

Test from a cluster node (not from storm4):

```bash
oc debug node/ocp4-node1.pb-poc.ocp.berlin.test -- chroot /host curl -sI \
  http://192.168.60.1:8080/rhcos-9.8.20261026-0-live-iso.x86_64.iso | head -1
```

Expected: `HTTP/1.1 200 OK`.

### Step 4: Build the mirror configuration

We generate `registries.conf` from the cluster's existing ImageDigestMirrorSets, so the agents use
exactly the same mirrors as the cluster:

```bash
cd /var/poc-hcp
oc get idms -o json | jq -r '
  [.items[].spec.imageDigestMirrors[]] | unique_by(.source)[] |
  "[[registry]]\n  prefix = \"\"\n  location = \"\(.source)\"\n  mirror-by-digest-only = true\n\n  [[registry.mirror]]\n    location = \"\(.mirrors[0])\"\n"' \
  > mirror/registries.conf

oc get cm combined-registry-cas -n openshift-config -o json \
  | jq -r '.data["quay.ocp.berlin.test..8447"]' > mirror/ca-bundle.crt
```

Create the ConfigMap (file `04a.assisted-mirror-config.yaml`). The key names
`registries.conf` and `ca-bundle.crt` are required:

```bash
oc create configmap assisted-mirror-config -n multicluster-engine \
  --from-file=registries.conf=mirror/registries.conf \
  --from-file=ca-bundle.crt=mirror/ca-bundle.crt \
  --dry-run=client -o yaml > 04a.assisted-mirror-config.yaml
oc apply -f 04a.assisted-mirror-config.yaml
```

### Step 5: Create the AgentServiceConfig

File: `03.agentserviceconfig.yaml`

Differences to the connected lab:

| Field | Value |
|---|---|
| `storageClassName` | `netapp-nfs` (our only StorageClass) |
| `osImages.url` / `rootFSUrl` | `http://192.168.60.1:8080/...` |
| `mirrorRegistryRef` | `assisted-mirror-config` |
| `imageStorage` | added, so ISOs survive pod restarts |

```bash
oc apply -f 03.agentserviceconfig.yaml
oc wait agentserviceconfig/agent --for=condition=DeploymentsHealthy --timeout=600s
oc get pods -n multicluster-engine --selector 'app in (assisted-image-service,assisted-service)'
```

Expected: `assisted-service` 2/2 and `assisted-image-service-0` 1/1.

---

## 6. Make the Mirrored Releases Visible (ClusterImageSet)

The hosted cluster wizard only shows releases that have a `ClusterImageSet` with the label `visible=true`.

MCE creates its own ClusterImageSets (`img<version>-<arch>-appsub`) and decides which ones are visible.
In a disconnected environment, these are often releases that are **not in your mirror** (e.g. `5.0.x` or `*-multi`).
Manual label changes on MCE's sets are reset automatically.

**Solution:** Create your own ClusterImageSets for the releases that are in your mirror.
MCE does not touch them.

File: `04b.clusterimageset-mirror.yaml` (one entry per mirrored release, here `4.22.18` to `4.22.22`)

```yaml
apiVersion: hive.openshift.io/v1
kind: ClusterImageSet
metadata:
  name: img4.22.22-x86-64-mirror
  labels:
    visible: "true"
    channel: stable
    releaseTag: 4.22.22-x86_64
spec:
  releaseImage: quay.io/openshift-release-dev/ocp-release@sha256:03bc1715c33a8a6de571bb9845ac07f93eebcc03a5ff6182494fcbb6dfeb49a5
```

<details>
<summary>How we generated the file for all mirrored releases</summary>

```bash
: > 04b.clusterimageset-mirror.yaml
for v in $(skopeo list-tags --tls-verify=false \
    docker://quay.ocp.berlin.test:8447/openshift/release/openshift/release-images \
    | jq -r '.Tags[]' | grep -E '^4\.22\.[0-9]+-x86_64$' | sed 's/-x86_64//' | sort -V); do
  IMG=$(oc get clusterimageset img${v}-x86-64-appsub -o jsonpath='{.spec.releaseImage}')
  cat <<EOF >> 04b.clusterimageset-mirror.yaml
---
apiVersion: hive.openshift.io/v1
kind: ClusterImageSet
metadata:
  name: img${v}-x86-64-mirror
  labels:
    visible: "true"
    channel: stable
    releaseTag: ${v}-x86_64
spec:
  releaseImage: ${IMG}
EOF
done
```

</details>

```bash
oc apply -f 04b.clusterimageset-mirror.yaml
oc get clusterimageset -l visible=true | grep mirror
```

Notes:

- **`releaseTag` is required.** Without it, the wizard does not show the release.
- Take the digest from MCE's matching set: `oc get clusterimageset img4.22.22-x86-64-appsub -o jsonpath='{.spec.releaseImage}'`
- The image still points to `quay.io/...@sha256:...`. That's correct: the ImageDigestMirrorSets redirect it to the mirror.
- In the wizard, click **"Show all available versions"** and select a `4.22.xx-x86_64` release.
  Don't select `5.0.x` or `*-multi`.
- The `hcp` CLI doesn't need a ClusterImageSet (it uses `--release-image` directly).

---

## 15. Node Configuration: MachineConfig and Tuned

In a hosted cluster, `MachineConfig` and `Tuned` are **not** applied inside the cluster.
Node configuration is done from the **management cluster**:

1. Wrap the `MachineConfig` or `Tuned` object in a **ConfigMap** in the HostedCluster namespace (`hosted`)
2. Reference the ConfigMap in the **NodePool**
3. The NodePool rolls the change out to all its workers, and to every worker added later

This is by design: the cluster service provider controls the node configuration, not the hosted cluster admin.

### InPlace vs. Replace

The NodePool's `upgradeType` decides how changes are rolled out:

| | **InPlace** (our lab) | **Replace** |
|---|---|---|
| What happens | The existing node is drained, reconfigured and rebooted | A new node is installed, then the old one is removed |
| Extra hardware | None | One spare host (free agent) per node in rollout |
| Duration | One reboot per node | One full installation per node |
| Typical use | Bare metal, on-premise | Cloud, KubeVirt |

```bash
oc --context mgmt get nodepool hosted -n hosted -o jsonpath='{.spec.management.upgradeType}{"\n"}'
```

**Important:** `upgradeType` cannot be changed after the NodePool is created.

### Example 1: MachineConfig (test file on every worker)

File: `17.hosted-machineconfig.yaml` writes `/var/tmp/testfile.txt` on every worker.

```bash
oc --context mgmt apply -f 17.hosted-machineconfig.yaml
oc --context mgmt patch nodepool hosted -n hosted --type=merge \
  -p '{"spec":{"config":[{"name":"hosted-cluster-example-mc"}]}}'
```

### Example 2: Tuned profile (hugepages)

File: `20.hosted-tuned-hugepages.yaml` adds the kernel argument for **50 hugepages of 2 MB**.
Hugepages are typical for VM workloads with OpenShift Virtualization.

```bash
oc --context mgmt apply -f 20.hosted-tuned-hugepages.yaml
oc --context mgmt patch nodepool hosted -n hosted --type=merge \
  -p '{"spec":{"tuningConfig":[{"name":"hosted-cluster-example-tuned"}]}}'
```

### Watch the rollout

```bash
watch -n 30 "oc --context mgmt get nodepool hosted -n hosted; oc --context hosted get nodes"
```

- `UPDATINGCONFIG True` while the rollout runs
- One worker at a time shows `SchedulingDisabled`, reboots and returns `Ready`
- Done when `UPDATINGCONFIG` is `False` again

**Note:** The node `AGE` does not change after a reboot. It shows when the node joined the cluster.
Use `uptime` on the node to see the last reboot.

### Verify

<details>
<summary>Check test file, hugepages and last reboot on every worker</summary>

```bash
for n in $(oc --context hosted get nodes -o name); do
  echo "=== $n"
  oc --context hosted debug $n -- chroot /host sh -c '
    ls -l /var/tmp/testfile.txt
    grep HugePages_Total /proc/meminfo
    grep -o "hugepages[^ ]*" /proc/cmdline
    uptime -p' 2>/dev/null
done
```

Our result on both workers:

```text
-rw-r--r--. 1 root root 9 ... /var/tmp/testfile.txt
HugePages_Total:      50
hugepagesz=2M
hugepages=50
up 15 hours, 31 minutes
```

</details>

### Good to know

- **New workers get the configuration automatically.** `hcp-worker2` (chapter 16) had the test file right after installation.
- **Autoscaling and rollouts:** If pods go `Pending` during a drain, the autoscaler may temporarily add a free agent. That's harmless.
- **`spec.config` and `spec.tuningConfig` are lists.** A merge patch replaces the whole list, so include all ConfigMaps you want to keep.

### Further reading

- [Red Hat Documentation: Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/index)



---


## 21. References

### Red Hat documentation

- [Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/index)
- [What are hosted control planes?](https://www.redhat.com/en/topics/containers/what-are-hosted-control-planes)

### Red Hat Developer articles

- [How hosted control planes are getting smarter about resource management](https://developers.redhat.com/articles/2026/02/26/how-hosted-control-planes-are-getting-smarter-about-resource-management)
- [Demystify the architecture of OpenShift hosted control planes](https://developers.redhat.com/articles/2026/07/08/demystify-architecture-openshift-hosted-control-planes)
- [Deploy hosted control planes with OpenShift Virtualization (Part 1)](https://developers.redhat.com/articles/2026/04/20/deploy-hosted-control-planes-openshift-virtualization)
- [Deploy hosted control planes with OpenShift Virtualization: split hub (Part 2)](https://developers.redhat.com/articles/2026/04/27/deploy-hosted-control-planes-openshift-virtualization-split-hub)
- [Deploy hosted control planes with OpenShift Virtualization: distributed hosting (Part 3)](https://developers.redhat.com/articles/2026/05/04/deploy-hosted-control-planes-openshift-virtualization-distributed-hosting)

### Lab guide

- [RHsyseng/hypershift-baremetal-lab (branch lab-4.18)](https://github.com/RHsyseng/hypershift-baremetal-lab)

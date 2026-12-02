# Hosted Control Planes on Bare Metal and OpenShift Virtualization (Disconnected)

> **Public repository / dedicated lab environment**
>
> This repository documents how we built OpenShift **Hosted Control Plane (HCP)** clusters in a
> **fully disconnected** environment:
>
> - `hosted`: a hosted cluster with **bare-metal workers** (Agent platform). The "bare-metal" servers are
>   KVM virtual machines that are managed through an emulated Redfish BMC.
> - `kubevirt`: a hosted cluster whose workers are **virtual machines on OpenShift Virtualization**
>   ("OpenShift on OpenShift", KubeVirt platform).
>
> Working directory: **`/var/poc-hcp`** (OpenShift on OpenShift: **`/var/poc-hcp/ocp-on-ocp`**).

**Important:** All usernames, passwords, IP addresses and hostnames are freely chosen lab values.
Real secrets (pull secret, kubeconfigs, etcd encryption keys) are **not** part of this repository.

**Related repository:** The management cluster was built in
[tux1980/poc-berlin](https://github.com/tux1980/poc-berlin) (agent-based install, disconnected, Quay mirror, OSUS).

**Legend:**
- **[LAB]**: only needed because of this KVM lab. WE did this in our CoE in Mubich at Red Hat.
- **[ENTERPRISE]**: relevant for the "real" prod env for customers. 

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
18. [Destroying a Hosted Cluster](#18-destroying-a-hosted-cluster)
19. [Troubleshooting and Lessons Learned](#19-troubleshooting-and-lessons-learned)
20. [References](#21-references)

---

## 1. Overview

### What is a Hosted Control Plane?

In a classic OpenShift cluster, the control plane (API server, etcd, controllers) runs on dedicated
master nodes. With **Hosted Control Planes**, the control plane runs as **pods on a management cluster**.
The hosted cluster itself only has worker nodes.

```text
┌──────────────────────────────────────────────────────────────┐
│ Management cluster (3 compact nodes, OCP 4.22.22)            │
│   MCE + ACM, HyperShift operator, Assisted Service, OCP-V    │
│   Namespace "hosted-hosted":     control plane of "hosted"   │
│   Namespace "kubevirt-kubevirt": control plane of "kubevirt" │
│                                  + its worker VMs (OCP-V)    │
└──────────────────────────────────────────────────────────────┘
          │ API (MetalLB), Konnectivity, Ignition, OAuth
          ▼
┌───────────────────────────────┐  ┌───────────────────────────┐
│ Hosted cluster "hosted"       │  │ Hosted cluster "kubevirt" │
│ Agent platform                │  │ KubeVirt platform         │
│ hcp-worker0/1/2 (KVM via      │  │ worker VMs created by     │
│ Redfish + Assisted Installer) │  │ OpenShift Virtualization  │
└───────────────────────────────┘  └───────────────────────────┘
```

Benefits: less hardware per cluster, fast cluster creation, central operations of many clusters.

### What this lab covers

- MCE and ACM on an existing disconnected management cluster
- Bare-metal workers booted through a **Redfish BMC** with **virtual media**
- Static network configuration (bond + VLAN) during discovery
- Everything disconnected: mirrored images, mirrored catalogs, local update service (OSUS)
- Scaling (manual and automatic), MachineConfigs and Tuned profiles through NodePools
- A second hosted cluster on OpenShift Virtualization (OpenShift on OpenShift)

We used the lab [RHsyseng/hypershift-baremetal-lab](https://github.com/RHsyseng/hypershift-baremetal-lab)
(branch `lab-4.18`) as a guide and adapted it to OCP 4.22 and a disconnected setup.

### Software versions

| Component | Version |
|---|---|
| OpenShift (management + both hosted clusters) | 4.22.22 |
| Multicluster Engine (MCE) | 5.0.0 (channel `stable-5.0`) |
| Advanced Cluster Management (ACM) | 5.0.0 |
| MetalLB Operator | 4.22 |
| RHCOS (discovery ISO) | 9.8.20261026-0 |
| `hcp` CLI | from the MCE download route |

"5.0" in MCE/ACM is the **operator product version**, not OpenShift 5.0. MCE 5.0 manages hosted
clusters from OCP 4.14 up to 5.0 (`hcp version` shows the supported list).

### Repository layout

| File / directory | Content |
|---|---|
| `01`–`02` | MCE operator and MCE instance |
| `03`, `04a` | AgentServiceConfig and mirror configuration |
| `04b` | Visible ClusterImageSets for the mirrored releases |
| `05`–`07` | NMStateConfigs, InfraEnv, BareMetalHosts |
| `08`–`09` | MetalLB on the management cluster |
| `10.hostedcluster-live.json` | HostedCluster spec of `hosted` (without secrets) |
| `11`–`13` | MetalLB and ingress inside the hosted cluster |
| `14` | ACM instance (MultiClusterHub) |
| `15`, `16a`, `16b` | Mirrored catalog and CA bundles for the hosted cluster |
| `17` | Example MachineConfig |
| `18`–`19` | Additional worker `hcp-worker2` |
| `20` | Tuned profile (hugepages) |
| `21` | Chrony (NTP) MachineConfig |
| `ocp-on-ocp/` | OpenShift on OpenShift (chapter 17) |
| `kvm/` | libvirt definitions of the worker VMs |
| `mirror/` | `registries.conf`, image content sources, CA certificates |
| `sushy/` | sushy-tools (Redfish emulator) configuration |

***Not in the repository (.gitignore):***  
<br>
`pull-secret*.json`, `*kubeconfig*`, `10.hostedcluster.yaml`,
`ocp-on-ocp/02.hostedcluster-kubevirt.yaml` (they contain secrets!), RHCOS images and binaries.

### Further reading

- [What are hosted control planes? (Red Hat)](https://www.redhat.com/en/topics/containers/what-are-hosted-control-planes)
- [Demystify the architecture of OpenShift hosted control planes](https://developers.redhat.com/articles/2026/07/08/demystify-architecture-openshift-hosted-control-planes)
- [Red Hat Documentation: Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/index)

---

## 2. Lab Environment

### Bastion / KVM host `storm4`

`storm4 in our CoE in Munich` is a RHEL 9 server. It runs:

- the KVM virtual machines (management cluster and HCP workers)
- the libvirt network `ocp-net` with dnsmasq (DNS for the lab)
- the Quay mirror registry `quay.ocp.berlin.test:8447`
- an HTTP server for the RHCOS images (port `8080`)
- sushy-tools as Redfish BMC (port `8000`)
- chrony as NTP server for `192.168.60.0/24`

### IP Stuff

The machine network is `192.168.60.0/24` on **VLAN 40**. The VLAN tag is set **inside** the nodes
(bond0 → bond0.40). `storm4` reaches VLAN 40 through `virbr1.40` with explicit `/32` host routes.

| Purpose | IP / name |
|---|---|
| storm4 (DNS, NTP, Quay, HTTP, Redfish) | `192.168.60.1` |
| Management cluster API VIP | `192.168.60.10` (`api.pb-poc.ocp.berlin.test`) |
| Management cluster nodes | `192.168.60.11`–`.13` |
| Management cluster ingress VIP | `192.168.60.20` (`*.apps.pb-poc.ocp.berlin.test`) |
| `hosted` workers `hcp-worker0` / `1` / `2` | `192.168.60.31` / `.32` / `.33` |
| `hosted` API (MetalLB on management) | `192.168.60.40` (`api.hosted.ocp.berlin.test`) |
| `hosted` ingress (MetalLB in hosted cluster) | `192.168.60.41` (`*.apps.hosted.ocp.berlin.test`) |
| `kubevirt` API (MetalLB on management) | `192.168.60.42` (`api.kubevirt.ocp.berlin.test`) |
| `kubevirt` apps | via management ingress `.20` (`*.apps.kubevirt.apps.pb-poc.ocp.berlin.test`) |
| VM network (VLAN 100) | `192.168.70.0/24` |

**[LAB]** Every new IP on VLAN 40 needs a host route on storm4:

```bash
nmcli connection modify virbr1.40 +ipv4.routes "192.168.60.31/32, 192.168.60.32/32, 192.168.60.33/32, 192.168.60.40/32, 192.168.60.41/32, 192.168.60.42/32"
nmcli device reapply virbr1.40
```

`device reapply` activates the routes without taking the interface down.

### Disconnected setup

The cluster nodes have **no internet access**. Only the NetApp storage is allowed (set up in poc-berlin):

```bash
iptables -I FORWARD 1 -o enp132s0f0 -s 192.168.60.0/24 -d 10.32.97.1,10.32.97.3 -j ACCEPT
iptables -A FORWARD -o enp132s0f0 -s 192.168.60.0/24 -j DROP
```

Check from a node (`000` = no internet):

```bash
oc --context mgmt debug node/ocp4-node1.pb-poc.ocp.berlin.test -- chroot /host \
  curl -s -m5 -o /dev/null -w "internet: %{http_code}\n" https://quay.io
```

storm4 itself still has internet (needed for oc-mirror and the RHCOS download).

### Working with three clusters

All kubeconfigs are merged into `~/.kube/config` with short contexts. All commands use `--context`.

| Context | Cluster |
|---|---|
| `mgmt` | Management cluster |
| `hosted-bm` | Hosted cluster `hosted` (bare metal) |
| `hosted-kubevirt` | Hosted cluster `kubevirt` (OpenShift on OpenShift) |

<details>
<summary>How we merged the kubeconfigs and created the aliases</summary>

The hosted kubeconfigs all use the generic names `admin` / `cluster`. A plain merge would overwrite
entries, so each cluster gets unique names.

```bash
cp ~/.kube/config ~/.kube/config.bak-$(date +%F)

# Management cluster: rename the current oc-login context
oc config rename-context "$(oc config current-context)" mgmt

# Add a hosted cluster with unique names (repeat with other names for each cluster)
KC=/var/poc-hcp/ocp-on-ocp/kubevirt-kubeconfig
SERVER=$(oc config view --kubeconfig $KC --raw -o jsonpath='{.clusters[0].cluster.server}')
oc config view --kubeconfig $KC --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > /tmp/ca.crt
oc config view --kubeconfig $KC --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d > /tmp/cert.crt
oc config view --kubeconfig $KC --raw -o jsonpath='{.users[0].user.client-key-data}' | base64 -d > /tmp/key.key
oc config set-cluster kubevirt-cluster --server="$SERVER" --certificate-authority=/tmp/ca.crt --embed-certs
oc config set-credentials kubevirt-admin --client-certificate=/tmp/cert.crt --client-key=/tmp/key.key --embed-certs
oc config set-context hosted-kubevirt --cluster=kubevirt-cluster --user=kubevirt-admin --namespace=default
rm -f /tmp/ca.crt /tmp/cert.crt /tmp/key.key

cat <<'EOF' >> ~/.bashrc
alias mgmt='oc config use-context mgmt'
alias hosted-bm='oc config use-context hosted-bm'
alias hosted-kubevirt='oc config use-context hosted-kubevirt'
EOF
```

The `mgmt` context uses an `oc login` token that expires. After a new `oc login`, run `mgmt` again.

</details>

---

## 3. Install the Multicluster Engine (MCE)

MCE provides cluster lifecycle management, the **HyperShift operator** and the **Assisted Service**.

### Step 1: Find the right catalog and channel

In a disconnected cluster, the default catalog `redhat-operators` does not exist:

```bash
oc --context mgmt get packagemanifest multicluster-engine -n openshift-marketplace \
  -o jsonpath='{.status.catalogSource}{" default: "}{.status.defaultChannel}{"\n"}'
```

In our lab: catalog `cs-redhat-operator-index-v4-22`, channel `stable-5.0`.

### Step 2: Install the operator

File: `01.create-mlo-objects.yaml` (Namespace, OperatorGroup, Subscription)

```bash
oc --context mgmt apply -f 01.create-mlo-objects.yaml
oc --context mgmt get csv -n multicluster-engine -w | grep multicluster-engine
```

**Pitfall:** With `source: redhat-operators`, the Subscription fails with `CatalogSourcesUnhealthy`.
Always use your mirrored catalog - as mentioned, in our case: cs-redhat-operator-index-v4-22

### Step 3: Create the MCE instance

File: `02.create-mce-instance.yaml` (`availabilityConfig: Basic` for the lab, `High` for production)

```bash
oc --context mgmt apply -f 02.create-mce-instance.yaml
oc --context mgmt get mce -w
```

### Step 4: Check the HyperShift addon

```bash
oc --context mgmt get managedclusteraddons -n local-cluster hypershift-addon
oc --context mgmt get pods -n hypershift
```

Expected: `AVAILABLE=True`, `DEGRADED=False`, `operator` pods running.

---

## 4. Configure the Bare Metal Operator

Metal3 only watches its own namespace by default. Our BareMetalHosts live in `hardware-inventory`:

```bash
oc --context mgmt patch provisioning/provisioning-configuration \
  -p '{"spec":{"watchAllNamespaces":true}}' --type merge
```

This only exists on clusters installed with platform `BareMetal`.

---

## 5. Assisted Service in a Disconnected Environment

The Assisted Service builds the **discovery ISO** and installs the bare-metal workers. Disconnected, it needs:

1. RHCOS ISO and rootfs from an **internal HTTP server**
2. A **mirror configuration** (`registries.conf` + CA)
3. An image **signature policy** fix for the discovery ISO (chapter 8)

### Step 1: Download the matching RHCOS build (on storm4)

<details>
<summary>Find, download and verify RHCOS</summary>

```bash
oc --context mgmt get configmap coreos-bootimages -n openshift-machine-config-operator \
  -o jsonpath='{.data.stream}' | jq -r '
  .architectures.x86_64.artifacts.metal.release,
  .architectures.x86_64.artifacts.metal.formats.iso.disk.location,
  .architectures.x86_64.artifacts.metal.formats.pxe.rootfs.location'

mkdir -p /var/poc-hcp/rhcos && cd /var/poc-hcp/rhcos
curl -LO -C - <ISO-URL>
curl -LO -C - <ROOTFS-URL>

oc --context mgmt get configmap coreos-bootimages -n openshift-machine-config-operator \
  -o jsonpath='{.data.stream}' | jq -r '
  .architectures.x86_64.artifacts.metal.formats.iso.disk.sha256,
  .architectures.x86_64.artifacts.metal.formats.pxe.rootfs.sha256'
sha256sum /var/poc-hcp/rhcos/*
```

</details>

### Step 2: Serve the files via HTTP **[LAB]**

```bash
podman run -d --name rhcos-http --restart=always -p 8080:8080 \
  -v /var/poc-hcp/rhcos:/var/www/html:z,ro \
  registry.access.redhat.com/ubi9/httpd-24
systemctl enable podman-restart.service
```

Test from a cluster node (not from storm4): `curl -sI http://192.168.60.1:8080/<iso-file>` → `200 OK`.

### Step 3: Mirror configuration

**Why a separate mirror config?** 
<br>
The discovery ISO boots hosts that are not part of any cluster!
ImageDigestMirrorSets are applied by the Machine Config Operator ONLY to nodes of their own cluster,
so the discovery agent never sees them. The ConfigMap is baked into the ISO in "04a.assisted-mirror-config.yaml".  
<br>
It maps repository prefixes, not versions, so you only need to rebuild it when a new source registry
is needed during discovery. New releases or operator versions don't require a change.  

File: `04a.assisted-mirror-config.yaml`, built from the cluster's ImageDigestMirrorSets
(`mirror/registries.conf`) and the Quay CA (`mirror/ca-bundle.crt`). The key names `registries.conf`
and `ca-bundle.crt` are required.

<details>
<summary>How we generated the mirror files</summary>

```bash
cd /var/poc-hcp
oc --context mgmt get idms -o json | jq -r '
  [.items[].spec.imageDigestMirrors[]] | unique_by(.source)[] |
  "[[registry]]\n  prefix = \"\"\n  location = \"\(.source)\"\n  mirror-by-digest-only = true\n\n  [[registry.mirror]]\n    location = \"\(.mirrors[0])\"\n"' \
  > mirror/registries.conf

oc --context mgmt get cm combined-registry-cas -n openshift-config -o json \
  | jq -r '.data["quay.ocp.berlin.test..8447"]' > mirror/ca-bundle.crt

oc create configmap assisted-mirror-config -n multicluster-engine \
  --from-file=registries.conf=mirror/registries.conf \
  --from-file=ca-bundle.crt=mirror/ca-bundle.crt \
  --dry-run=client -o yaml > 04a.assisted-mirror-config.yaml
```

</details>

### Step 4: AgentServiceConfig

File: `03.agentserviceconfig.yaml`. Differences to the connected lab: `storageClassName: netapp-nfs`,
`osImages` from `http://192.168.60.1:8080`, `mirrorRegistryRef: assisted-mirror-config`, and `imageStorage`.  
Apply the mirror ConfigMap "04a.assisted-mirror-config.yaml" **first**. The AgentServiceConfig refers to it.

```bash
oc --context mgmt apply -f 04a.assisted-mirror-config.yaml
oc --context mgmt apply -f 03.agentserviceconfig.yaml
oc --context mgmt wait agentserviceconfig/agent --for=condition=DeploymentsHealthy --timeout=600s
```

### Further reading

- [Red Hat Documentation: Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/hosted_control_planes/index)

---

## 6. Make the Mirrored Releases Visible (ClusterImageSet)

The hosted cluster wizard only shows releases that have a `ClusterImageSet` with the label `visible=true`.

MCE creates its own ClusterImageSets (`img<version>-<arch>-appsub`) and decides which ones are visible.
In a disconnected environment, these are often releases that are **not in your mirror** (e.g. `5.0.x`
or `*-multi`). Manual label changes on MCE's sets are reset automatically.

**Solution:** Create your own ClusterImageSets for the mirrored releases. MCE does not touch them.

File: `04b.clusterimageset-mirror.yaml` (one entry per mirrored release, here `4.22.18` to `4.22.22`).
Each entry is named `img<version>-x86-64-mirror` and has the labels `visible: "true"`, `channel: stable`
and `releaseTag: <version>-x86_64`.

<details>
<summary>How we generated the file for all mirrored releases</summary>

```bash
: > 04b.clusterimageset-mirror.yaml
for v in $(skopeo list-tags --tls-verify=false \
    docker://quay.ocp.berlin.test:8447/openshift/release/openshift/release-images \
    | jq -r '.Tags[]' | grep -E '^4\.22\.[0-9]+-x86_64$' | sed 's/-x86_64//' | sort -V); do
  IMG=(ocgetclusterimagesetimg{v}-x86-64-appsub -o jsonpath='{.spec.releaseImage}')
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
oc --context mgmt apply -f 04b.clusterimageset-mirror.yaml
oc --context mgmt get clusterimageset -l visible=true | grep mirror
```

Notes:

- **`releaseTag` is required.** Without it, the wizard does not show the release.
- The image still points to `quay.io/...@sha256:...`. That's correct: the IDMS redirect it to the mirror.
- In the wizard, click **"Show all available versions"** and select a `4.22.xx-x86_64` release.
- The `hcp` CLI doesn't need a ClusterImageSet (it uses `--release-image` directly).

---

## 7. Worker VMs and Redfish BMC (sushy-tools)

**[LAB]** On real hardware, the server's BMC (iLO, iDRAC) replaces this chapter.

### Why sushy-tools and not vbmc

The BareMetal Operator boots the discovery ISO via **Redfish virtual media**. vbmc only speaks IPMI,
which can power a VM on and off but cannot mount an ISO. The management nodes keep using vbmc; the HCP
workers use sushy-tools.

### Step 1: Create the worker VMs (powered off)

6 vCPU, 16 GiB RAM, 150 GiB disk, `host-passthrough` (for nested virtualization later), two NICs on
`ocp-net` (bond legs), one NIC on `vtn-net`, an empty CD-ROM. The definitions are in `kvm/`.

| VM | Leg 1 (boot MAC) | Leg 2 | vtn-net | bond0.40 |
|---|---|---|---|---|
| hcp-worker0 | `52:54:00:aa:cc:31` | `52:54:00:aa:cc:41` | `52:54:00:aa:dd:31` | `.31` |
| hcp-worker1 | `52:54:00:aa:cc:32` | `52:54:00:aa:cc:42` | `52:54:00:aa:dd:32` | `.32` |
| hcp-worker2 | `52:54:00:aa:cc:33` | `52:54:00:aa:cc:43` | `52:54:00:aa:dd:33` | `.33` |

```bash
for i in 0 1 2; do
  qemu-img create -f qcow2 /var/lib/libvirt/images/hcp-worker${i}.qcow2 150G
  virsh define /var/poc-hcp/kvm/hcp-worker${i}.xml
done
```

### Step 2: Run sushy-tools

Configuration: `sushy/sushy-emulator.conf` (port `8000`, plain HTTP, basic auth from `sushy/htpasswd`).
`SUSHY_EMULATOR_ALLOWED_INSTANCES` lists only the worker VM UUIDs, so Redfish can never touch the
management nodes.

```bash
podman run -d --name sushy-tools --restart=always --net host --privileged \
  -v /var/poc-hcp/sushy:/etc/sushy:z \
  -v /var/run/libvirt:/var/run/libvirt:z \
  quay.io/metal3-io/sushy-tools \
  sushy-emulator --config /etc/sushy/sushy-emulator.conf

curl -s -u admin:redhat http://192.168.60.1:8000/redfish/v1/Systems/ | jq -r '.Members[]."@odata.id"'
```

Notes:

- Virtual media is exposed under `/redfish/v1/Systems/<uuid>/VirtualMedia/Cd` (newer layout).
- In the BareMetalHost, use `redfish-virtualmedia+http://...`. Without `+http`, Metal3 tries HTTPS.
- After adding a new VM, add its UUID (`virsh domuuid <vm>`) and recreate the container.

---

## 8. Hardware Inventory: NMStateConfig, InfraEnv, BareMetalHosts

### Step 1: Namespace and pull secret

```bash
oc --context mgmt create namespace hardware-inventory
oc --context mgmt extract secret/pull-secret -n openshift-config --to=- > /var/poc-hcp/pull-secret.json
oc --context mgmt create secret generic pull-secret -n hardware-inventory \
  --from-file=.dockerconfigjson=/var/poc-hcp/pull-secret.json --type=kubernetes.io/dockerconfigjson
```

### Step 2: NMStateConfig (static network during discovery)

File: `05.nmstateconfig.yaml`: `bond0` (active-backup) → `bond0.40` with a static IP, VLAN 100,
DNS and default route `192.168.60.1`. The `interfaces` list maps names to **MAC addresses**, so the
names don't need to match the real NIC names.

**[ENTERPRISE]** Real servers with bonded NICs and tagged VLANs need exactly this pattern to reach the
Assisted Service during discovery. Create NMStateConfigs **before** the InfraEnv, so the ISO contains them.

```bash
oc --context mgmt apply -f 05.nmstateconfig.yaml
```

### Step 3: InfraEnv

File: `06.infraenv.yaml`: pull secret, SSH key, NTP `192.168.60.1`, NMStateConfig label selector and
an `ignitionConfigOverride` (see below).

```bash
oc --context mgmt apply -f 06.infraenv.yaml
oc --context mgmt wait infraenv/hosted -n hardware-inventory --for=condition=ImageCreated --timeout=300s
```

**Disconnected pitfall: image signatures.** The RHCOS 9.8 discovery system requires Red Hat signatures
for `registry.redhat.io`. It looks them up online, which fails disconnected, so the agent image pull is
rejected (`A signature was required, but no signature exists`). The `ignitionConfigOverride` in
`06.infraenv.yaml` writes a relaxed `/etc/containers/policy.json` into the discovery ISO.

**[ENTERPRISE]** For production, mirror the signatures (oc-mirror v2 stores `.sig` tags) and configure
signature lookup against the mirror instead of disabling the check.

### Step 4: BareMetalHosts

File: `07.baremetalhosts.yaml`: BMC secrets, BareMetalHosts and the role `capi-provider-role`.
The label `infraenvs.agent-install.openshift.io: hosted` links each host to the InfraEnv.

```bash
oc --context mgmt apply -f 07.baremetalhosts.yaml
oc --context mgmt get bmh,agents -n hardware-inventory
```

Expected after 5–10 minutes: agents with `APPROVED=true` and `ROLE=auto-assign`.

BMH state `provisioning` means "running the discovery ISO, waiting in the inventory". It becomes
`provisioned` only after the agent was installed into a hosted cluster.

---

## 9. MetalLB on the Management Cluster

MetalLB provides the LoadBalancer IPs for the hosted cluster APIs.

Files: `08.metallb-operator.yaml` (operator from the mirrored catalog) and `09.metallb-config.yaml`
(MetalLB instance, pool `hcp-api-pool` with `192.168.60.40/32`, L2Advertisement).

```bash
oc --context mgmt apply -f 08.metallb-operator.yaml
oc --context mgmt apply -f 09.metallb-config.yaml
```

Each hosted cluster API gets its own single-IP pool (the KubeVirt cluster uses `.42`, see chapter 17),
so services can't take each other's IP.

---

## 10. Create the Hosted Cluster

We use the CLI instead of the wizard, because the disconnected settings (mirror, CA, etcd storage)
must be in the HostedCluster from the start, and the rendered file is GitOps-ready.

### Step 1: Install the `hcp` CLI from the MCE download route

```bash
curl -k -L -o hcp-linux-amd64.tar.gz \
  https://hcp-cli-download-multicluster-engine.apps.pb-poc.ocp.berlin.test/hcp-linux-amd64.tar.gz
tar xzf hcp-linux-amd64.tar.gz -C /tmp && install -m 0755 /tmp/hcp /usr/local/bin/hcp
hcp version
```

### Step 2: Image content sources from the IDMS

```bash
oc --context mgmt get idms -o json | jq -r '
  [.items[].spec.imageDigestMirrors[]] | unique_by(.source)[] |
  "- source: \(.source)\n  mirrors:\n  - \(.mirrors[0])"' > mirror/ics.yaml
```

### Step 3: Render, adjust, apply

<details>
<summary>hcp create cluster agent --render</summary>

```bash
hcp create cluster agent \
  --name hosted --namespace hosted \
  --base-domain ocp.berlin.test \
  --agent-namespace hardware-inventory \
  --pull-secret /var/poc-hcp/pull-secret.json \
  --ssh-key ~/.ssh/id_ed25519.pub \
  --release-image quay.io/openshift-release-dev/ocp-release@sha256:03bc1715c33a8a6de571bb9845ac07f93eebcc03a5ff6182494fcbb6dfeb49a5 \
  --image-content-sources /var/poc-hcp/mirror/ics.yaml \
  --additional-trust-bundle /var/poc-hcp/mirror/ca-bundle.crt \
  --etcd-storage-class netapp-nfs \
  --control-plane-availability-policy SingleReplica \
  --infra-availability-policy SingleReplica \
  --node-pool-replicas 2 \
  --render --render-sensitive > 10.hostedcluster.yaml
```

- `--render-sensitive` is required, otherwise the pull secret and SSH key secrets are missing.
- The output file contains secrets and is excluded from Git. `10.hostedcluster-live.json` is the
  exported spec without secrets.

</details>

Before applying, we changed the `APIServer` service from `NodePort` to `LoadBalancer`
(see "Service publishing strategy" below).

```bash
oc --context mgmt apply -f 10.hostedcluster.yaml
oc --context mgmt get svc -n hosted-hosted | grep LoadBalancer
oc --context mgmt get hostedcluster,nodepool -n hosted
```

**[ENTERPRISE] Set these in the rendered file before the first apply**, so the cluster comes up clean
without day-2 patches and without extra worker rollouts:

| Setting | Why (chapter) |
|---|---|
| `spec.configuration.operatorhub.disableAllDefaultSources: true` | Default catalogs can't be pulled offline (14) |
| `spec.channel`, `spec.updateService` | Local update service (14) |
| `spec.configuration.proxy.trustedCA` | CVO must trust the OSUS route (14) |
| `--disable-cluster-capabilities Insights` | Insights can't be disabled afterwards |
| `spec.services` | Can't be changed afterwards (below) |

### Service publishing strategy (decide before you create the cluster)

A hosted cluster exposes four control plane services, set in `HostedCluster.spec.services`:

| Service | Used for |
|---|---|
| `APIServer` | `oc`, kubelets on the workers |
| `OAuthServer` | Console login (the browser is redirected here) |
| `Konnectivity` | Tunnel from the control plane to the workers (`oc logs`, `oc exec`) |
| `Ignition` | New workers download their configuration |

**Important:** `spec.services` can only be set **when the cluster is created**.

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| `NodePort` | High port on **one** management node IP | No DNS, no load balancer | Single point of failure |
| `LoadBalancer` | Own IP from MetalLB | Highly available | One IP per service and cluster |
| `Route` | Management ingress (`*.apps`), port 443 | No extra IPs, highly available | Needs the management `*.apps` DNS wildcard |

**What we used in this lab:** `hcp` detected `ocp4-node1` and published everything as `NodePort` on
`192.168.60.11`. We changed only the `APIServer` to `LoadBalancer` (`.40`). At that time we had no DNS
wildcard, so `Route` was not an option.

That's why the console login of `hosted` redirects to `https://192.168.60.11:32xxx`. If `ocp4-node1` is
down, logins, `oc logs`/`oc exec` and new worker joins fail. API (`.40`) and console (`.41`) keep working.

**Recommendation for production:** `APIServer` → `LoadBalancer`; `OAuthServer`, `Konnectivity`,
`Ignition` → `Route`. Never `NodePort`. The KubeVirt cluster (chapter 17) uses this pattern by default.

<details>
<summary>Example: spec.services with Route publishing</summary>

```yaml
services:
- service: APIServer
  servicePublishingStrategy:
    type: LoadBalancer
- service: OAuthServer
  servicePublishingStrategy:
    type: Route
- service: Konnectivity
  servicePublishingStrategy:
    type: Route
- service: Ignition
  servicePublishingStrategy:
    type: Route
```

</details>

### Further reading

- [Red Hat Documentation: Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/index)

---

## 11. Access the Hosted Cluster and Configure Ingress

### Kubeconfig and password

```bash
oc --context mgmt extract secret/hosted-admin-kubeconfig -n hosted --to=- > hosted-kubeconfig
oc --context mgmt extract secret/hosted-kubeadmin-password -n hosted --to=-
```

Merge it as context `hosted-bm` (chapter 2).

### Why the hosted cluster needs its own ingress IP

After the workers join, the cluster stays `Partial`: `console` and `ingress` are degraded. On the
Agent platform, HyperShift provides **no** `*.apps` IP. The management cluster uses keepalived for its
ingress VIP; the hosted cluster has nothing.

Options: MetalLB inside the hosted cluster (our lab), an external load balancer in front of the workers
(common in enterprises), or DNS straight to one worker (lab hack, no HA).

**[ENTERPRISE]** Decide per hosted cluster: own MetalLB or existing load balancers. It affects IP
planning and firewall requests.

### MetalLB inside the hosted cluster

Files: `11.hosted-metallb-operator.yaml`, `12.hosted-metallb-config.yaml` (pool `192.168.60.41/32`),
`13.hosted-ingress-service.yaml` (LoadBalancer service for the default router).

```bash
oc --context hosted-bm apply -f 11.hosted-metallb-operator.yaml
oc --context hosted-bm apply -f 12.hosted-metallb-config.yaml
oc --context hosted-bm apply -f 13.hosted-ingress-service.yaml
oc --context hosted-bm get svc metallb-ingress -n openshift-ingress
```

MetalLB service IPs don't answer `ping`. Test with `curl` instead.

### Browser access from a workstation

`/etc/hosts` has no wildcards, so each route needs a line:

```text
# Hosted cluster "hosted"
192.168.60.40  api.hosted.ocp.berlin.test
192.168.60.41  console-openshift-console.apps.hosted.ocp.berlin.test
192.168.60.41  downloads-openshift-console.apps.hosted.ocp.berlin.test
192.168.60.41  canary-openshift-ingress-canary.apps.hosted.ocp.berlin.test
```

OAuth of `hosted` is reached by IP (NodePort on `.11`), so no OAuth entry is needed.

---

## 12. DNS Pitfalls (and How We Fixed Them)

DNS caused most of our troubleshooting time. In short:

### 1. The canary check uses TCP DNS through the Konnectivity tunnel

The hosted `ingress` operator stayed degraded although the console worked. Its canary check runs in the
control plane and resolves names through the Konnectivity tunnel via the hosted CoreDNS, which forwards
to `192.168.60.1` over **TCP**. UDP `dig` tests all worked, TCP failed.

### 2. TCP/53 loop on storm4

storm4's `/etc/resolv.conf` pointed to `127.0.0.1` (NetworkManager's dnsmasq). That dnsmasq forwarded
lab domains back to the libvirt dnsmasq, which forwarded unknown names to `127.0.0.1` again. The
libvirt dnsmasq has a hard limit of **20 TCP connections**; the loop filled them all.

**Fix:** NetworkManager `dns=none` and a static `/etc/resolv.conf`.

<details>
<summary>Permanent fix on storm4</summary>

NetworkManager reads `conf.d/` files alphabetically, and the **last one wins** (`99-*.conf` sorts
before `localdns.conf`). So we changed the existing `dns=dnsmasq` line itself.

```bash
grep -rl '^\s*dns=dnsmasq' /etc/NetworkManager/ | xargs -r sed -i.bak 's/^\s*dns=dnsmasq/dns=none/'
nmcli general reload
NetworkManager --print-config | grep -E '^\s*dns='

cat <<'EOF' > /etc/resolv.conf
search coe.muc.redhat.com ocp.berlin.test
nameserver 192.168.60.1
nameserver 10.32.96.1
options edns0
EOF

ss -lnt 'sport = :53' | grep 192.168.60.1   # Recv-Q must be 0
```

</details>

### 3. Wildcards in the libvirt dnsmasq

Without wildcards, every new route (assisted service, `cluster-proxy-anp`, OCP-V, monitoring) needs its
own entry. We added two wildcards to `ocp-net`:

```xml
<dnsmasq:option value='address=/apps.pb-poc.ocp.berlin.test/192.168.60.20'/>
<dnsmasq:option value='address=/apps.hosted.ocp.berlin.test/192.168.60.41'/>
```

`*.apps.pb-poc` also covers the KubeVirt cluster's apps domain (`*.apps.kubevirt.apps.pb-poc...`).

<details>
<summary>Activate without restarting the libvirt network</summary>

A network restart disconnects all cluster VMs. Instead: save the options with `virsh net-edit ocp-net`,
append them to the generated config, and restart only the dnsmasq process. libvirt starts dnsmasq with
`VIR_BRIDGE_NAME` set; without it, the lease helper aborts the start.

```bash
CONF=/var/lib/libvirt/dnsmasq/ocp-net.conf
echo 'address=/apps.pb-poc.ocp.berlin.test/192.168.60.20' >> $CONF
echo 'address=/apps.hosted.ocp.berlin.test/192.168.60.41' >> $CONF
kill $(pgrep -f 'dnsmasq/ocp-net.conf' -o); sleep 1
VIR_BRIDGE_NAME=virbr1 /usr/sbin/dnsmasq --conf-file=$CONF --leasefile-ro \
  --dhcp-script=/usr/libexec/libvirt_leaseshelper
dig @192.168.60.1 anything.apps.hosted.ocp.berlin.test +short
```

</details>

**[ENTERPRISE]** Make sure the upstream DNS answers **TCP/53**, and that a `*.apps` wildcard exists for
every hub and hosted cluster. Test with `dig +tcp`, not only UDP.

---

## 13. Advanced Cluster Management (ACM) on Top of MCE

ACM adds governance/policies, search, application lifecycle and observability. It **adopts** the
existing MCE instance; it doesn't create a second one.

1. Install the ACM operator via the console (OperatorHub, mirrored catalog).
2. Create the MultiClusterHub. File: `14.multiclusterhub.yaml` (`availabilityConfig: High`).

```bash
oc --context mgmt apply -f 14.multiclusterhub.yaml
oc --context mgmt get mch -n open-cluster-management -w
```

Notes:

- With ACM installed, `oc get subscription` refers to ACM application subscriptions. For operators use
  `oc get subscriptions.operators.coreos.com`.
- Hosted clusters are auto-imported as managed clusters. The `cluster-proxy` addon showed `Unknown`
  until DNS resolved `cluster-proxy-anp.apps.pb-poc...` (chapter 12).
- Every operator install with a console plugin restarts the console pods, which makes the UI slow for a
  few minutes. That's normal.

---

## 14. Make the Hosted Cluster Truly Disconnected

### Mirrored catalog instead of the default catalogs

HyperShift imports the default catalogs from `registry.redhat.io` into the management cluster's
internal registry. Offline, that import can't refresh.

```bash
oc --context mgmt patch hostedcluster hosted -n hosted --type=merge \
  -p '{"spec":{"configuration":{"operatorhub":{"disableAllDefaultSources":true}}}}'
oc --context hosted-bm apply -f 15.hosted-catalogsource.yaml
```

Then point existing subscriptions (e.g. MetalLB) to `cs-redhat-operator-index-v4-22`.

### Two different trust bundles

| Purpose | Management cluster | HostedCluster |
|---|---|---|
| Image pulls from Quay | `image.config` → `combined-registry-cas` | `spec.additionalTrustBundle` → `user-ca-bundle` (`16b`) |
| CVO → update service (OSUS) | `proxy/cluster` → `custom-ca` | `spec.configuration.proxy.trustedCA` → `custom-ca` (`16a`) |

The hosted CVO mounts no CA bundle; it reads the hosted `proxy/cluster` object. That's why only
`proxy.trustedCA` fixed the `x509` error.

### Local update service (OSUS)

```bash
oc --context mgmt apply -f 16a.hosted-custom-ca.yaml
POLICY_URI=$(oc --context mgmt -n openshift-update-service get updateservice update-service-oc-mirror \
  -o jsonpath='{.status.policyEngineURI}')
oc --context mgmt patch hostedcluster hosted -n hosted --type=merge -p "{\"spec\":{
  \"channel\":\"stable-4.22\",
  \"updateService\":\"${POLICY_URI}/api/upgrades_info/v1/graph\",
  \"configuration\":{\"proxy\":{\"trustedCA\":{\"name\":\"custom-ca\"}}}}}"
```

**Lesson learned:** The CVO reads its trust bundle only at startup. After changing it, restart the CVO
pod (in `hosted-hosted` for a hosted cluster):

```bash
oc --context mgmt delete pod -n hosted-hosted \
  $(oc --context mgmt get pods -n hosted-hosted -o name | grep cluster-version-operator | cut -d/ -f2)
oc --context hosted-bm get clusterversion version \
  -o jsonpath='{range .status.conditions[?(@.type=="RetrievedUpdates")]}{.status}{"\n"}{end}'
```

Don't remove `spec.channel` inside a hosted cluster; HyperShift reconciles it from the HostedCluster.

### NTP and Insights

- **NTP:** The InfraEnv NTP source only applies to the discovery ISO. Installed workers need a chrony
  MachineConfig. File: `21.hosted-chrony.yaml` (chapter 15).
- **Insights:** Disabled when `cloud.openshift.com` is missing from the pull secret
  (`Disabled=True`). The console widget stays "Issues pending" offline; that's cosmetic. Removing the
  capability is only possible at creation (`--disable-cluster-capabilities Insights`).

---

## 15. Node Configuration: MachineConfig and Tuned

In a hosted cluster, `MachineConfig` and `Tuned` are **not** applied inside the cluster. Node
configuration is done from the management cluster:

1. Wrap the object in a **ConfigMap** in the HostedCluster namespace
2. Reference the ConfigMap in the **NodePool**
3. The NodePool rolls it out to all workers, including workers added later

### InPlace vs. Replace

| | **InPlace** (`hosted`) | **Replace** (`kubevirt` default) |
|---|---|---|
| What happens | The existing node is drained, reconfigured and rebooted | A new node is created, then the old one is removed |
| Extra capacity | None | One spare host/VM per node in rollout |
| Duration | One reboot per node | One full provisioning per node |
| Typical use | Bare metal | Cloud, KubeVirt |

`upgradeType` cannot be changed after the NodePool is created.

### Examples

| File | Effect | NodePool field |
|---|---|---|
| `17.hosted-machineconfig.yaml` | Test file `/var/tmp/testfile.txt` | `spec.config` |
| `21.hosted-chrony.yaml` | `/etc/chrony.conf` → `server 192.168.60.1` | `spec.config` |
| `20.hosted-tuned-hugepages.yaml` | 50 hugepages of 2 MB (kernel argument) | `spec.tuningConfig` |

```bash
oc --context mgmt apply -f 17.hosted-machineconfig.yaml -f 21.hosted-chrony.yaml -f 20.hosted-tuned-hugepages.yaml
oc --context mgmt patch nodepool hosted -n hosted --type=merge -p '{"spec":{
  "config":[{"name":"hosted-cluster-example-mc"},{"name":"hosted-chrony"}],
  "tuningConfig":[{"name":"hosted-cluster-example-tuned"}]}}'
watch -n 30 "oc --context mgmt get nodepool hosted -n hosted; oc --context hosted-bm get nodes"
```

`spec.config` and `spec.tuningConfig` are lists; a merge patch replaces the whole list.

The node `AGE` doesn't change after a reboot. Use `uptime` on the node.

<details>
<summary>Verify on every worker</summary>

```bash
for n in $(oc --context hosted-bm get nodes -o name); do
  echo "=== $n"
  oc --context hosted-bm debug $n -- chroot /host sh -c '
    ls -l /var/tmp/testfile.txt
    grep HugePages_Total /proc/meminfo
    chronyc sources | tail -1
    uptime -p' 2>/dev/null
done
```

Result: test file present, `HugePages_Total: 50`, chrony source `192.168.60.1`.

</details>

---

## 16. Scaling the Hosted Cluster

### Add a new worker to the inventory

| Step | Type |
|---|---|
| VM, host route, libvirt DNS entry, UUID in sushy | **[LAB]** |
| NMStateConfig (`18.nmstateconfig-worker2.yaml`) | **[ENTERPRISE]** with static IPs/bonds |
| BMC secret + BareMetalHost (`19.baremetalhost-worker2.yaml`) | **[ENTERPRISE]** |

```bash
oc --context mgmt apply -f 18.nmstateconfig-worker2.yaml
oc --context mgmt apply -f 19.baremetalhost-worker2.yaml
oc --context mgmt get agents -n hardware-inventory
```

The new agent appears as `auto-assign`. New workers automatically get the NodePool configuration.

### Manual scaling

```bash
oc --context mgmt scale nodepool hosted -n hosted --replicas 3
oc --context mgmt scale nodepool hosted -n hosted --replicas 2
```

On scale-down, the removed node's BareMetalHost boots back into the discovery ISO, and the agent
returns to the inventory as `auto-assign`.

**Which node is removed?** You can't choose it with `scale`. To influence it, annotate the `Machine`
in `hosted-hosted` with `cluster.x-k8s.io/delete-machine: "true"` before scaling down.

### Autoscaling

```bash
oc --context mgmt patch nodepool hosted -n hosted --type=json \
  -p '[{"op":"remove","path":"/spec/replicas"},{"op":"add","path":"/spec/autoScaling","value":{"min":2,"max":3}}]'
```

`replicas` and `autoScaling` are mutually exclusive. The autoscaler adds a free agent when pods stay
`Pending` and removes a node after ~10 minutes of low use.

Back to fixed replicas (e.g. for predictable maintenance windows):

```bash
oc --context mgmt patch nodepool hosted -n hosted --type=json \
  -p '[{"op":"remove","path":"/spec/autoScaling"},{"op":"add","path":"/spec/replicas","value":2}]'
```

### Multiple NodePools **[ENTERPRISE]**

Without labels, any free agent can be picked by any NodePool. For pools per site or hardware type, label
the agents via the BMH annotation `bmac.agent-install.openshift.io/agent-label.<key>: <value>` and use
`spec.platform.agent.agentLabelSelector` in each NodePool.

---

## 17. OpenShift on OpenShift (KubeVirt Hosted Cluster)

**[LAB]** A second hosted cluster whose workers are VMs on the management cluster's OpenShift
Virtualization. Working directory: `/var/poc-hcp/ocp-on-ocp`.

### How it differs from the Agent cluster

| | Agent (`hosted`) | KubeVirt (`kubevirt`) |
|---|---|---|
| Workers | Bare metal via Redfish + Assisted Installer | VMs created by OCP-V |
| InfraEnv / BMH / sushy | Needed | Not needed |
| Scaling | Needs free agents | NodePool creates VMs |
| Ingress | MetalLB inside the hosted cluster | Management ingress (wildcard passthrough route) |
| OAuth/Konnectivity/Ignition | NodePort (lab) | Route (default) |
| NodePool upgrade type | InPlace | Replace |

### Step 1: Prerequisites

- **Resources:** The worker VMs and the second control plane run on the 3 compact management nodes.
  We raised them from 8 vCPU / 32 GiB to 10 vCPU / 48 GiB (VMs shut down, values changed with
  `virsh setmaxmem/setmem/setvcpus --config`). Check **requests**, not only usage:
  `oc --context mgmt describe node <node> | grep -A6 'Allocated resources'`.
- **OCP-V healthy**, StorageProfile with `ReadWriteMany` (live migration of worker VMs).
- **Wildcard routes** on the management ingress:

```bash
oc --context mgmt patch ingresscontroller default -n openshift-ingress-operator --type=merge \
  -p '{"spec":{"routeAdmission":{"wildcardPolicy":"WildcardsAllowed"}}}'
```

### Step 2: Mirror the RHCOS KubeVirt boot image **[ENTERPRISE]**

The worker VMs boot from an RHCOS container disk. It's referenced in the boot image stream, **not** in
the release payload, so oc-mirror doesn't mirror it. We copied it into Quay with the digest preserved
(IDMS redirects digest pulls).

```bash
KV_IMG=$(oc --context mgmt get configmap coreos-bootimages -n openshift-machine-config-operator \
  -o jsonpath='{.data.stream}' | jq -r '.architectures.x86_64.images.kubevirt["digest-ref"]')
skopeo copy --all --preserve-digests --authfile /var/poc-berlin/auth.json --dest-tls-verify=false \
  docker://${KV_IMG} \
  docker://quay.ocp.berlin.test:8447/openshift/release/openshift/release:rhcos-kubevirt-4.22.22
```

Add it to the ImageSetConfiguration, so the next oc-mirror run includes it. The digest changes with
every OCP release.

```yaml
additionalImages:
  # RHCOS KubeVirt container disk (OCP 4.22.22), not part of the release payload
  - name: quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:b58ab40399abd1226f2647bcc2fbd3d65b2f7fa24fea2f145aff1bb62bafb038
```

### Step 3: API IP, route and DNS

File: `ocp-on-ocp/01.metallb-pool-kubevirt.yaml` (pool `192.168.60.42/32`). The apps ingress needs no
extra IP; only the API uses a LoadBalancer.

```bash
oc --context mgmt apply -f 01.metallb-pool-kubevirt.yaml
nmcli connection modify virbr1.40 +ipv4.routes "192.168.60.42/32" && nmcli device reapply virbr1.40   # [LAB]
```

### Step 4: Render, add the boot image, apply

The productized `hcp` has no flag for the boot image (`--containerdisk` is upstream only). We added it
to the rendered NodePool under `spec.platform.kubevirt.rootVolume.diskImage.containerDiskImage`.

<details>
<summary>Render and patch</summary>

```bash
hcp create cluster kubevirt \
  --name kubevirt --namespace kubevirt \
  --pull-secret /var/poc-hcp/pull-secret.json \
  --ssh-key ~/.ssh/id_ed25519.pub \
  --release-image quay.io/openshift-release-dev/ocp-release@sha256:03bc1715c33a8a6de571bb9845ac07f93eebcc03a5ff6182494fcbb6dfeb49a5 \
  --image-content-sources /var/poc-hcp/mirror/ics.yaml \
  --additional-trust-bundle /var/poc-hcp/mirror/ca-bundle.crt \
  --etcd-storage-class netapp-nfs \
  --control-plane-availability-policy SingleReplica \
  --infra-availability-policy SingleReplica \
  --node-pool-replicas 2 --cores 4 --memory 8Gi \
  --root-volume-size 32 --root-volume-storage-class netapp-nfs \
  --render --render-sensitive > 02.hostedcluster-kubevirt.yaml

cp 02.hostedcluster-kubevirt.yaml /tmp/02.bak
awk '
/^ *rootVolume:/ {inrv=1; print; next}
inrv && /^ *persistent:/ {
  match($0, /^ */); ind = substr($0, 1, RLENGTH)
  print ind "diskImage:"
  print ind "  containerDiskImage: quay.ocp.berlin.test:8447/openshift/release/openshift/release@sha256:b58ab40399abd1226f2647bcc2fbd3d65b2f7fa24fea2f145aff1bb62bafb038"
  inrv = 0
}
{print}' /tmp/02.bak > 02.hostedcluster-kubevirt.yaml
```

`02.hostedcluster-kubevirt.yaml` contains secrets and is excluded from Git.

</details>

**Lesson learned:** Add `disableAllDefaultSources`, `channel`, `updateService` and `proxy.trustedCA`
**before** applying (chapter 10). We added them afterwards, which caused two problems: the default
catalogs blocked `Available`, and the `trustedCA` change started a `Replace` rollout (see known issue).

```bash
oc --context mgmt apply -f 02.hostedcluster-kubevirt.yaml
oc --context mgmt get hostedcluster,nodepool -n kubevirt
oc --context mgmt get vm,vmi,dv -n kubevirt-kubevirt
```

Result: `4.22.22`, `Completed`. Routes for OAuth, Ignition, Konnectivity and the wildcard
`*.apps.kubevirt.apps.pb-poc.ocp.berlin.test` live on the management router.

### Step 5: Update service

File: `ocp-on-ocp/03.kubevirt-custom-ca.yaml` (copy of `custom-ca`), then the same patch and CVO restart
as in chapter 14, with namespace `kubevirt` / `kubevirt-kubevirt`.

### Access

```text
# Hosted cluster "kubevirt"
192.168.60.42  api.kubevirt.ocp.berlin.test
192.168.60.20  console-openshift-console.apps.kubevirt.apps.pb-poc.ocp.berlin.test
192.168.60.20  downloads-openshift-console.apps.kubevirt.apps.pb-poc.ocp.berlin.test
192.168.60.20  oauth-kubevirt-kubevirt.apps.pb-poc.ocp.berlin.test
```

### Known issue: Replace rollout stuck at 3 workers (MCE 5.0.0)

After the `trustedCA` patch, the NodePool created a third VM (`Replace` surge) but never removed the old
ones (`DESIRED 2`, `CURRENT 3`). The console flips between "Updating" and "Ready".

**Cause:** The KubeVirt CAPI provider (`capi-provider`, from MCE 5.0.0) writes status conditions with an
empty message. The `KubevirtMachine` CRD rejects every status update:

```text
failed to patch KubevirtMachine ... conditions[0].message in body should be at least 1 chars long
```

So no Machine ever becomes `Ready`, and CAPI never deletes an old VM. Both the provider and the CRD come
from MCE 5.0.0. All nodes are `Ready` and workloads are not affected.

**Workaround:** Don't change the KubeVirt NodePool or HostedCluster until a fixed MCE is installed.
MCE/ACM 5.0.1 exist upstream (chapter 19).

### Other notes

- `ValidKubeVirtInfraNetworkMTU`: MTU 9000 recommended on the management network (double OVN
  encapsulation). **[ENTERPRISE]** design note.
- `AutoNodeEnabled`: cloud feature, ignore.

### Further reading

- [Deploy hosted control planes with OpenShift Virtualization (Part 1)](https://developers.redhat.com/articles/2026/04/20/deploy-hosted-control-planes-openshift-virtualization)
- [Part 2: split hub](https://developers.redhat.com/articles/2026/04/27/deploy-hosted-control-planes-openshift-virtualization-split-hub)
- [Part 3: distributed hosting](https://developers.redhat.com/articles/2026/05/04/deploy-hosted-control-planes-openshift-virtualization-distributed-hosting)

---

## 18. Destroying a Hosted Cluster

Documented only, not executed in this lab.

```bash
oc --context mgmt delete managedcluster hosted
oc --context mgmt delete hostedcluster hosted -n hosted
```

Or in the console: **All Clusters → Infrastructure → Clusters → hosted → Actions → Destroy cluster**.

For the Agent platform, the workers return to the inventory as agents. For KubeVirt, the worker VMs and
their disks are deleted.

---

## 19. Troubleshooting and Lessons Learned

### 19.1 Version inventory: who runs which version?

OpenShift and the add-on operators have **independent version numbers**. MCE and ACM `5.0.x` are
**not** OpenShift 5.0. They are the operator releases that support OpenShift 4.22.

| Component | Where | Version (Dec 2026) |
|---|---|---|
| OpenShift (management cluster) | `mgmt` | 4.22.22 |
| OpenShift (hosted clusters `hosted`, `kubevirt`) | `hosted-bm`, `hosted-kubevirt` | 4.22.22 |
| Multicluster Engine (MCE) | `mgmt` | 5.0.0 |
| Advanced Cluster Management (ACM) | `mgmt` | 5.0.0 |
| HyperShift operator / `hcp` CLI | `mgmt` | from MCE 5.0.0, supports OCP 4.14 to 5.0 |

The ClusterImageSets `img5.0.x-*-appsub` are **OpenShift releases MCE knows about**, not installed
software. They are not in our mirror (see chapter 6).

<details>
<summary>Commands to collect the version inventory</summary>

```bash
for ctx in mgmt hosted-bm hosted-kubevirt; do
  echo "== $ctx: $(oc --context $ctx get clusterversion version -o jsonpath='{.status.desired.version}')"
done
oc --context mgmt get csv -n multicluster-engine | grep multicluster-engine
oc --context mgmt get csv -n open-cluster-management | grep advanced-cluster-management
oc --context mgmt get hostedcluster -A
hcp version
```

</details>

**What should be updated?**

| Option | Recommendation |
|---|---|
| Update OpenShift (mgmt or hosted) | **Not needed.** 4.22.22 is the latest release in `stable-4.22`. |
| Update MCE / ACM to 5.0.1 | **Yes, later.** Mirror the new bundles with oc-mirror, apply the new catalog source, then let OLM update. A newer z-stream may also fix the KubeVirt issue in 19.3. |
| Install OCP 5.0 hosted clusters | **No.** Not mirrored, and the support matrix must be checked first. |

### 19.2 What is in the Quay mirror?

<details>
<summary>Search repositories, list tags and read bundle versions</summary>

```bash
AUTH=/var/poc-berlin/auth.json
QUAY=quay.ocp.berlin.test:8447

# Find repositories
podman search --tls-verify=false --authfile /var/poc-berlin/auth.json --limit 100 $QUAY/hypershift
podman search --tls-verify=false --authfile /var/poc-berlin/auth.json --limit 100 $QUAY/mce-operator-bundle

# Mirrored OpenShift releases
skopeo list-tags --tls-verify=false --authfile /var/poc-berlin/auth.json \
  docker://$QUAY/openshift/release/openshift/release-images | jq -r '.Tags[]' | sort -V

# Operator bundle versions (oc-mirror often uses digest-based tags)
QUAY=quay.ocp.berlin.test:8447
AUTH=${XDG_RUNTIME_DIR}/containers/auth.json
REPO=$QUAY/openshift/release/multicluster-engine/mce-operator-bundle
skopeo list-tags --tls-verify=false --authfile "$AUTH" docker://$REPO

# Which channels and versions does the cluster catalog offer?
oc --context mgmt get packagemanifest multicluster-engine -n openshift-marketplace \
  -o jsonpath='{range .status.channels[*]}{.name}{"  "}{.currentCSV}{"\n"}{end}'
```

</details>

### 19.3 Problems we hit and how we fixed them

| # | Symptom | Cause | Fix | Type |
|---|---|---|---|---|
| 1 | Agents never register, log shows `A signature was required, but no signature exists` | RHCOS discovery ISO enforces Red Hat signatures for `registry.redhat.io`; signatures are not mirrored | `ignitionConfigOverride` in the InfraEnv with a relaxed `policy.json` (chapter 8). Better for production: mirror signatures. | ENTERPRISE |
| 2 | Hosted `ingress` degraded, canary check times out | Canary lookup goes through the Konnectivity tunnel via **TCP**. CoreDNS forwarded TCP queries to dnsmasq, which looped back via NetworkManager's dnsmasq on `127.0.0.1` until all 20 TCP slots hung. | Static `/etc/resolv.conf` with the real upstream, `dns=none` in **every** NetworkManager `conf.d` file (chapter 12) | LAB |
| 3 | DNS fix lost after some days | `localdns.conf` (read after `99-…` alphabetically) still set `dns=dnsmasq` | Change `dns=` in all files, verify with `NetworkManager --print-config` | LAB |
| 4 | dnsmasq does not start after manual restart (`interface not set`) | libvirt starts it with `VIR_BRIDGE_NAME` | Start with `VIR_BRIDGE_NAME=virbr1 …`, store wildcards in the network XML | LAB |
| 5 | `Not retrieving updates`, `x509: certificate signed by unknown authority` | CVO reads its trust bundle only at startup | Check `openshift-config-managed/trusted-ca-bundle`, then restart the CVO pod | ENTERPRISE |
| 6 | Hosted CVO still does not trust OSUS | `additionalTrustBundle` is for image pulls only | Set `spec.configuration.proxy.trustedCA` in the HostedCluster (chapter 14) | ENTERPRISE |
| 7 | Hosted cluster `Available=False`, waiting for `*-operators-catalog` | Default catalogs cannot be pulled offline | `spec.configuration.operatorhub.disableAllDefaultSources: true` | ENTERPRISE |
| 8 | Wizard shows only `5.0.x` / `*-multi` releases | MCE resets labels on its own ClusterImageSets | Own ClusterImageSets with `visible` **and** `releaseTag` labels (chapter 6) | ENTERPRISE |
| 9 | KubeVirt worker VMs cannot boot offline | RHCOS KubeVirt container disk is not in the release payload | Mirror it by digest (`additionalImages`), set `rootVolume.diskImage.containerDiskImage` in the NodePool | ENTERPRISE |
| 10 | `cluster-proxy` addon `Unknown` | No `*.apps` wildcard, hub route `cluster-proxy-anp` not resolvable | DNS wildcard for the hub `*.apps` domain | ENTERPRISE |
| 11 | `oc get subscription` returns `not found` after ACM install | ACM adds a second `Subscription` type | Use `subscriptions.operators.coreos.com` | ENTERPRISE |
| 12 | Rendered HostedCluster has no secrets | Newer `hcp` omits them by default | `hcp … --render --render-sensitive` (file must not go to Git) | ENTERPRISE |
| 13 | Console very slow after operator installs | Each new console plugin redeploys the console pods | Wait until the rollout is done, hard refresh the browser | LAB |
| 14 | Patch removed a MachineConfig from the NodePool | `spec.config` / `spec.tuningConfig` are lists; a merge patch replaces them | Always list all ConfigMaps in the patch | ENTERPRISE |
| 15 | NodePool `kubevirt` stuck at 3 of 2 nodes, console flips between Updating and Ready | **Known issue (MCE 5.0.0 + OCP 4.22.22):** `capi-provider` writes KubevirtMachine conditions with an empty message; the API server rejects every status update, so machines never become Ready and `Replace` rollouts never finish | Do not change the KubeVirt NodePool/HostedCluster; check a newer MCE z-stream; open a support case | LAB |

### 19.4 Lessons learned

- **Set everything at creation.** Several HostedCluster settings are immutable (see chapter 20). Day-2 patches also trigger NodePool rollouts.
- **Test DNS with TCP, not only UDP** (`dig +tcp`). Konnectivity tunnels DNS over TCP.
- **Check the effective trust bundle first**, then restart the consumer (CVO). The configuration is often already correct.
- **Know which object you look at:** a Node can be `Ready` while its CAPI Machine is not.
- **Node `AGE` is not uptime.** It does not change after a reboot. Use `uptime` on the node.
- **`InPlace` vs. `Replace`:** bare metal uses `InPlace` (reboot), KubeVirt defaults to `Replace` (new VMs, needs spare capacity).

---

## 20. References

### Red Hat documentation

- [Hosted control planes (OCP 4.22)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/index)
- [What are hosted control planes? (Red Hat topic page)](https://www.redhat.com/en/topics/containers/what-are-hosted-control-planes)

### Red Hat Developer articles

- [How hosted control planes are getting smarter about resource management](https://developers.redhat.com/articles/2026/02/26/how-hosted-control-planes-are-getting-smarter-about-resource-management)
- [Demystify the architecture of OpenShift hosted control planes](https://developers.redhat.com/articles/2026/07/08/demystify-architecture-openshift-hosted-control-planes)
- [Deploy hosted control planes with OpenShift Virtualization (Part 1)](https://developers.redhat.com/articles/2026/04/20/deploy-hosted-control-planes-openshift-virtualization)
- [Deploy hosted control planes with OpenShift Virtualization: split hub (Part 2)](https://developers.redhat.com/articles/2026/04/27/deploy-hosted-control-planes-openshift-virtualization-split-hub)
- [Deploy hosted control planes with OpenShift Virtualization: distributed hosting (Part 3)](https://developers.redhat.com/articles/2026/05/04/deploy-hosted-control-planes-openshift-virtualization-distributed-hosting)

### Lab guide and upstream

- [RHsyseng/hypershift-baremetal-lab (branch lab-4.18)](https://github.com/RHsyseng/hypershift-baremetal-lab), the lab we followed and adapted to OCP 4.22 and a disconnected setup
- [HyperShift upstream documentation](https://hypershift-docs.netlify.app), referenced by the lab guide

### Related repository

- [tux1980/poc-berlin](https://github.com/tux1980/poc-berlin): the disconnected management cluster used here (agent-based install, Quay mirror, OSUS, OpenShift Virtualization)

# OpenStack Study Guide & DevStack Setup
> Comprehensive reference for Platform Engineers — architecture, concepts, hands-on lab setup, and validation workflows.

---

## Table of Contents

1. [What is OpenStack?](#1-what-is-openstack)
2. [Core Architecture](#2-core-architecture)
3. [Key Services Deep Dive](#3-key-services-deep-dive)
4. [OpenStack Networking (Neutron) Concepts](#4-openstack-networking-neutron-concepts)
5. [Storage in OpenStack](#5-storage-in-openstack)
6. [Identity & RBAC (Keystone)](#6-identity--rbac-keystone)
7. [DevStack: Local Lab Setup](#7-devstack-local-lab-setup)
8. [Post-Install Validation Tests](#8-post-install-validation-tests)
9. [CLI Cheat Sheet](#9-cli-cheat-sheet)
10. [Common Troubleshooting](#10-common-troubleshooting)
11. [Architecture Patterns for Platform Engineers](#11-architecture-patterns-for-platform-engineers)
12. [Further Reading & Certifications](#12-further-reading--certifications)

---

## 1. What is OpenStack?

OpenStack is an **open-source cloud operating system** that controls large pools of compute, storage, and networking resources across a datacenter. It is managed through a dashboard (Horizon) or via API/CLI.

### Key Facts

| Property | Detail |
|---|---|
| License | Apache 2.0 |
| Governance | OpenInfra Foundation |
| Release cycle | 2x per year (named releases, e.g. Zed, Antelope, Bobcat, Caracal) |
| Primary use | Private cloud, hybrid cloud, telco NFVi, HPC |
| Language | Python |

### When to Use OpenStack

- You need a **private cloud** with full infrastructure control
- Running **regulated workloads** (PCI, SOX, HIPAA) that can't go public cloud
- You have **bare-metal at scale** (1,000s of servers) to virtualize
- Hybrid cloud scenarios alongside AWS/GCP

### When NOT to Use OpenStack

- Small-scale (< 10 nodes) — overhead is high
- Team lacks Linux/networking/Python depth
- Managed Kubernetes (EKS, GKE) meets all your needs

---

## 2. Core Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          OpenStack Cloud                            │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │ Horizon  │  │ Keystone │  │  Nova    │  │    Neutron       │   │
│  │(Dashboard│  │(Identity)│  │(Compute) │  │  (Networking)    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘   │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │  Glance  │  │  Cinder  │  │   Swift  │  │     Heat         │   │
│  │ (Images) │  │(Block St)│  │(Object St│  │  (Orchestration) │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘   │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │  Ironic  │  │  Magnum  │  │  Barbican│  │    Placement     │   │
│  │(Bare Mtl)│  │(Container│  │ (Secrets)│  │   (Resources)    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘   │
│                                                                     │
│                 ┌──────────────────────────────┐                   │
│                 │   RabbitMQ (Message Bus)      │                   │
│                 │   MariaDB / PostgreSQL (DB)   │                   │
│                 └──────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────────────┘
```

### Control Plane vs Data Plane

| Plane | Components | Role |
|---|---|---|
| **Control Plane** | Keystone, Nova-API, Neutron-Server, Glance, Cinder-API | API handling, scheduling, state management |
| **Data Plane** | Nova-Compute, Neutron-Agent, Cinder-Volume, Swift-Storage | Actual workload execution |
| **Message Bus** | RabbitMQ / Redis | Async communication between services |
| **Database** | MariaDB / PostgreSQL | State persistence |

---

## 3. Key Services Deep Dive

### 3.1 Nova — Compute Service

Nova manages the **lifecycle of virtual machines**.

**Core components:**

| Component | Function |
|---|---|
| `nova-api` | Handles REST API requests |
| `nova-scheduler` | Decides which compute host runs a VM (uses filters + weights) |
| `nova-conductor` | DB proxy; isolates nova-compute from direct DB access |
| `nova-compute` | Runs on hypervisor hosts; talks to libvirt/VMware/Hyper-V |
| `nova-placement` | Tracks resource inventory (vCPU, RAM, disk, custom) |

**VM lifecycle states:**
```
BUILD → ACTIVE → SHUTOFF → DELETED
         ↓
      SUSPENDED / PAUSED / RESIZE / MIGRATING / ERROR
```

**Scheduler filters (commonly used):**
- `AvailabilityZoneFilter` — respect AZ constraints
- `RamFilter` — only hosts with enough free RAM
- `ComputeFilter` — host must be enabled + running
- `ServerGroupAntiAffinityFilter` — spread VMs across hosts

---

### 3.2 Keystone — Identity Service

Keystone provides **authentication and authorization** for all OpenStack services.

**Core concepts:**

| Concept | Description |
|---|---|
| **Domain** | Top-level namespace (e.g., `Default`, your org name) |
| **Project (Tenant)** | Resource grouping; quota boundary |
| **User** | Human or service account |
| **Role** | Permission set (`admin`, `member`, `reader`) |
| **Token** | Scoped bearer token (UUID or Fernet) |
| **Endpoint** | URL of a service (public, internal, admin) |
| **Catalog** | Registry of all service endpoints |

**Authentication flow:**
```
Client → Keystone (credentials) → Token
Token  → Service API (Nova/Neutron/etc.) → Validates with Keystone → Action
```

---

### 3.3 Neutron — Networking Service

Neutron provides **networking as a service** (NaaS).

**Core objects:**

| Object | Description |
|---|---|
| **Network** | Isolated L2 broadcast domain |
| **Subnet** | IP range + DHCP config within a network |
| **Port** | Virtual NIC on a network |
| **Router** | L3 routing between subnets / to external |
| **Floating IP** | Public IP mapped 1:1 to a private port |
| **Security Group** | Stateful firewall rules per port |

**Network types:**
- `flat` — no VLAN; bridged directly to physical network
- `vlan` — IEEE 802.1Q VLAN tagging
- `vxlan` — L2 over UDP tunnel (most common for overlay)
- `gre` — GRE tunnel
- `geneve` — newer overlay (OVN default)

**Agents:**
- `neutron-openvswitch-agent` — OVS-based data plane
- `neutron-l3-agent` — routers + floating IPs
- `neutron-dhcp-agent` — DHCP per network
- `neutron-metadata-agent` — VM cloud-init metadata

---

### 3.4 Glance — Image Service

Stores and retrieves **VM disk images**.

**Supported formats:**
- `qcow2` — QEMU copy-on-write (most common)
- `raw` — bare disk image
- `vmdk` — VMware
- `vhd` — Hyper-V
- `iso` — bootable ISO

**Image visibility:**
- `public` — all tenants
- `private` — owner only
- `community` — shared
- `shared` — explicit tenant list

---

### 3.5 Cinder — Block Storage

Provides **persistent block volumes** (like AWS EBS).

**Key concepts:**

| Concept | Description |
|---|---|
| **Volume** | Persistent block device, attachable to instances |
| **Snapshot** | Point-in-time copy of a volume |
| **Backup** | Full/incremental backup to object store |
| **Volume Type** | Maps to backend (SSD, HDD, Ceph RBD, etc.) |
| **QoS Spec** | IOPS/throughput limits per volume type |

**Backend drivers:**
- `LVM` (default/dev) — local logical volumes
- `Ceph RBD` — distributed, recommended for production
- `NetApp`, `Pure Storage`, `Dell PowerStore` — vendor plugins

---

### 3.6 Heat — Orchestration

Heat is the **native IaC engine** for OpenStack (analogous to CloudFormation).

```yaml
# heat-template.yaml
heat_template_version: 2018-08-31

parameters:
  image:
    type: string
    default: cirros

resources:
  my_instance:
    type: OS::Nova::Server
    properties:
      image: { get_param: image }
      flavor: m1.small
      networks:
        - network: private

outputs:
  instance_ip:
    value: { get_attr: [my_instance, first_address] }
```

```bash
# Deploy a stack
openstack stack create -t heat-template.yaml my-stack

# List stacks
openstack stack list

# Delete stack
openstack stack delete my-stack
```

---

## 4. OpenStack Networking (Neutron) Concepts

### Provider vs Tenant Networks

| Type | Managed By | Use Case |
|---|---|---|
| **Provider network** | Admin/operator | Maps directly to physical infra, external access |
| **Tenant (project) network** | Project users | Isolated internal networks, routed via virtual router |

### Typical Network Topology

```
Internet
    │
    │ (External/Provider Network)
    │
┌───▼─────────────────┐
│   Virtual Router     │
│  (neutron-l3-agent)  │
│                      │
│  Floating IPs: NAT   │
└──┬──────────────────┘
   │ (Internal/Tenant Network: 192.168.100.0/24)
   │
┌──▼──────┐  ┌─────────┐  ┌─────────┐
│   VM1   │  │   VM2   │  │   VM3   │
│.100.10  │  │.100.11  │  │.100.12  │
└─────────┘  └─────────┘  └─────────┘
```

### Security Groups vs Network ACLs

| | Security Groups | Network ACL (FWaaS) |
|---|---|---|
| **Scope** | Per port/instance | Per network/subnet |
| **Statefulness** | Stateful | Stateless |
| **Direction** | Ingress + Egress | Ingress + Egress |
| **Default** | Deny all inbound | Varies |

---

## 5. Storage in OpenStack

### Storage Types Comparison

| Type | Service | Use Case | Protocol |
|---|---|---|---|
| **Block** | Cinder | VM root disks, databases | iSCSI, FC, RBD |
| **Object** | Swift / Ceph RadosGW | Backups, static assets, images | HTTP/S3/Swift API |
| **Shared filesystem** | Manila | NFS/CIFS shared across VMs | NFS, CIFS, CephFS |
| **Ephemeral** | Nova (local) | Temp disk, fast scratch | Local disk |

### Ceph Integration (Production Standard)

Ceph is the **de-facto storage backend** for production OpenStack:

```
OpenStack Services          Ceph Cluster
──────────────────          ──────────────────────────────
Nova (ephemeral)    ──RBD──► rbd pool: vms
Glance (images)     ──RBD──► rbd pool: images
Cinder (volumes)    ──RBD──► rbd pool: volumes
Swift (objects)     ──RGW──► Ceph Object Gateway
```

**Why Ceph?**
- No single point of failure
- Live migration without shared NFS
- Thin provisioning + snapshots at scale
- Unified storage for all OpenStack services

---

## 6. Identity & RBAC (Keystone)

### Role Hierarchy (Policy v3)

```
Domain Admin
  └── Project Admin
        └── Member (project user)
              └── Reader (read-only)
```

### Token Types

| Type | Size | Use |
|---|---|---|
| **Fernet** | ~255 bytes | Default; no DB storage needed |
| **UUID** | 32 chars | Legacy; requires DB validation |
| **JWT** | Variable | Newer; cryptographically signed |

### Application Credentials

Service accounts / automation should use **application credentials** (not user passwords):

```bash
# Create an application credential
openstack application credential create \
  --role member \
  --expiration 2026-12-31T00:00:00 \
  my-terraform-cred

# Use in clouds.yaml
clouds:
  mycloud:
    auth:
      auth_url: https://keystone.example.com:5000/v3
      application_credential_id: <id>
      application_credential_secret: <secret>
    auth_type: v3applicationcredential
```

---

## 7. DevStack: Local Lab Setup

DevStack is the **official all-in-one OpenStack installer** for development and learning. It runs on a single VM or bare-metal host.

### 7.1 System Requirements

| Resource | Minimum | Recommended |
|---|---|---|
| **OS** | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |
| **RAM** | 8 GB | 16 GB |
| **vCPU** | 4 | 8 |
| **Disk** | 40 GB | 80 GB SSD |
| **Network** | 1 NIC | 2 NICs (optional) |
| **Python** | 3.10+ | 3.10+ |

> ⚠️ **Do not run DevStack on your workstation directly.** Use a dedicated VM (VirtualBox, VMware, KVM, or a cloud VM).

---

### 7.2 VM Preparation

```bash
# --- On Ubuntu 22.04 fresh VM ---

# Update system
sudo apt-get update && sudo apt-get upgrade -y

# Install prerequisites
sudo apt-get install -y git curl wget vim net-tools

# Create a non-root user (DevStack requires this)
sudo useradd -s /bin/bash -d /opt/stack -m stack
sudo passwd stack           # set a password
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo chmod 0440 /etc/sudoers.d/stack

# Switch to stack user
sudo su - stack
```

---

### 7.3 Clone DevStack

```bash
# As 'stack' user
git clone https://opendev.org/openstack/devstack
cd devstack

# Check available stable branches
git branch -a | grep stable
# e.g. remotes/origin/stable/2024.1 (Caracal)

# Checkout a stable branch (recommended over main for learning)
git checkout stable/2024.1
```

---

### 7.4 Create local.conf

`local.conf` is the **single configuration file** for DevStack. Create it inside the `devstack/` directory:

```bash
cat > ~/devstack/local.conf << 'EOF'
[[local|localrc]]

# ── Passwords (change these!) ──────────────────────────────────────────
ADMIN_PASSWORD=SuperSecret123
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD

# ── Host IP (set to your VM's IP, not 127.0.0.1) ──────────────────────
HOST_IP=192.168.1.100     # <-- replace with your actual IP

# ── Services to enable ────────────────────────────────────────────────
# Core
enable_service rabbit mysql key

# Nova (Compute)
enable_service n-api n-cpu n-cond n-sch n-novnc n-api-meta

# Neutron (Networking) — recommended over nova-network
enable_service neutron q-svc q-agt q-dhcp q-l3 q-meta

# Glance (Images)
enable_service glance g-api

# Cinder (Block Storage)
enable_service cinder c-api c-vol c-sch

# Horizon (Dashboard)
enable_service horizon

# Heat (Orchestration) — optional but useful
enable_service heat h-api h-api-cfn h-eng

# ── Image settings ─────────────────────────────────────────────────────
# Use CirrOS (tiny test image, ~12MB — much faster to download)
IMAGE_URLS="https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img"

# ── Logging ────────────────────────────────────────────────────────────
LOGFILE=$DEST/logs/stack.sh.log
LOGDAYS=2
LOG_COLOR=True

# ── Branches (match your devstack checkout) ────────────────────────────
NOVA_BRANCH=stable/2024.1
KEYSTONE_BRANCH=stable/2024.1
GLANCE_BRANCH=stable/2024.1
CINDER_BRANCH=stable/2024.1
NEUTRON_BRANCH=stable/2024.1
HORIZON_BRANCH=stable/2024.1
HEAT_BRANCH=stable/2024.1

# ── Networking ─────────────────────────────────────────────────────────
# Neutron ML2 with OVS
Q_PLUGIN=ml2
Q_AGENT=openvswitch
ENABLE_TENANT_VLANS=False
Q_ML2_TENANT_NETWORK_TYPE=vxlan

# Public network for floating IPs
FLOATING_RANGE=192.168.1.224/27         # adjust to your LAN
Q_FLOATING_ALLOCATION_POOL=start=192.168.1.225,end=192.168.1.254
PUBLIC_NETWORK_GATEWAY=192.168.1.1
PUBLIC_INTERFACE=eth0

# Fixed (private) network
FIXED_RANGE=10.0.0.0/24
FIXED_NETWORK_SIZE=256
FLAT_INTERFACE=eth0

EOF
```

> 💡 **Tip:** Replace `HOST_IP`, `FLOATING_RANGE`, and `PUBLIC_INTERFACE` with values matching your actual VM network.

---

### 7.5 Run the Installer

```bash
cd ~/devstack
./stack.sh
```

**Expected duration:** 20–40 minutes (depending on download speed and hardware).

**What stack.sh does:**
1. Installs system packages
2. Clones all OpenStack service repos
3. Installs Python dependencies (virtualenv per service)
4. Configures databases, message queue
5. Starts all services via `systemd` or `screen`
6. Creates demo project, networks, and flavors

**Success output looks like:**
```
=========================
DevStack Component Timing
=========================
...
This is your host IP: 192.168.1.100
Horizon is now available at http://192.168.1.100/dashboard
Keystone is serving at http://192.168.1.100/identity/
The default users are: admin and demo
The password: SuperSecret123
```

---

### 7.6 Accessing the Environment

**Horizon Dashboard:**
```
URL:      http://<HOST_IP>/dashboard
Username: admin
Password: <ADMIN_PASSWORD from local.conf>
```

**CLI (sourcing credentials):**
```bash
# Admin credentials
source ~/devstack/openrc admin admin

# Demo user credentials
source ~/devstack/openrc demo demo

# Verify
openstack token issue
openstack service list
```

---

### 7.7 Stopping and Restarting

```bash
# Stop all services
cd ~/devstack && ./unstack.sh

# Restart after VM reboot (faster than full stack.sh)
cd ~/devstack && ./rejoin-stack.sh

# Full clean reinstall
cd ~/devstack && ./clean.sh && ./stack.sh
```

---

## 8. Post-Install Validation Tests

Run these tests after DevStack is up to verify all services are working correctly.

### 8.1 Service Health Check

```bash
source ~/devstack/openrc admin admin

# Check all services are UP
openstack service list

# Check all endpoints are registered
openstack endpoint list

# Check compute service is running
openstack compute service list

# Check network agents are UP
openstack network agent list

# Check block storage service
openstack volume service list
```

**Expected:** All services show `enabled` / `up` state.

---

### 8.2 Image (Glance) Test

```bash
# List images (CirrOS should be present)
openstack image list

# Download and upload a test image manually
wget https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img

openstack image create \
  --container-format bare \
  --disk-format qcow2 \
  --file cirros-0.6.2-x86_64-disk.img \
  --public \
  test-cirros

# Verify
openstack image show test-cirros
```

---

### 8.3 Network (Neutron) Test

```bash
# Check existing networks
openstack network list

# Create a private network
openstack network create test-private-net

# Create a subnet
openstack subnet create \
  --network test-private-net \
  --subnet-range 172.16.10.0/24 \
  --dns-nameserver 8.8.8.8 \
  test-private-subnet

# Create a router
openstack router create test-router

# Attach router to private subnet
openstack router add subnet test-router test-private-subnet

# Attach router to external/public network (enables floating IPs)
openstack router set --external-gateway public test-router

# Verify
openstack router show test-router
openstack network list
```

---

### 8.4 Security Group Test

```bash
# Create a security group
openstack security group create test-sg \
  --description "Test security group"

# Allow SSH (port 22)
openstack security group rule create \
  --protocol tcp \
  --dst-port 22 \
  --ingress \
  test-sg

# Allow ICMP (ping)
openstack security group rule create \
  --protocol icmp \
  --ingress \
  test-sg

# Verify rules
openstack security group rule list test-sg
```

---

### 8.5 Compute (Nova) Test — Launch an Instance

```bash
# Check available flavors
openstack flavor list

# Create a small flavor if m1.nano doesn't exist
openstack flavor create --vcpus 1 --ram 64 --disk 1 m1.nano

# Get image ID
IMAGE_ID=$(openstack image list --name cirros --format value -c ID | head -1)

# Get network ID
NET_ID=$(openstack network list --name test-private-net --format value -c ID)

# Create a key pair
openstack keypair create --save-private-key test-key > test-key.pem
chmod 600 test-key.pem

# Launch instance
openstack server create \
  --flavor m1.nano \
  --image $IMAGE_ID \
  --network $NET_ID \
  --security-group test-sg \
  --key-name test-key \
  test-vm-01

# Watch status
openstack server list
openstack server show test-vm-01

# Wait for ACTIVE state (~60 seconds)
watch openstack server list
```

---

### 8.6 Floating IP Test

```bash
# Allocate a floating IP from public network
openstack floating ip create public

# List floating IPs
openstack floating ip list

# Associate floating IP to instance
FLOAT_IP=$(openstack floating ip list --format value -c "Floating IP Address" | head -1)
openstack server add floating ip test-vm-01 $FLOAT_IP

# Test connectivity (from your host or another VM on same LAN)
ping $FLOAT_IP
ssh -i test-key.pem cirros@$FLOAT_IP

# CirrOS default credentials (password login):
# username: cirros
# password: gocubsgo
```

---

### 8.7 Block Storage (Cinder) Test

```bash
# Create a 1GB volume
openstack volume create \
  --size 1 \
  test-volume

# Check volume status (should become 'available')
openstack volume list
openstack volume show test-volume

# Attach volume to running instance
openstack server add volume test-vm-01 test-volume

# Check attachment
openstack volume show test-volume | grep attachments

# Inside the VM (via SSH/VNC), verify block device appears:
# lsblk
# Expected: /dev/vdb appears

# Detach
openstack server remove volume test-vm-01 test-volume

# Create volume snapshot
openstack volume snapshot create \
  --volume test-volume \
  test-volume-snap

openstack volume snapshot list

# Cleanup
openstack volume snapshot delete test-volume-snap
openstack volume delete test-volume
```

---

### 8.8 Heat Orchestration Test

```bash
# Create a test Heat template
cat > /tmp/test-stack.yaml << 'EOF'
heat_template_version: 2018-08-31
description: DevStack validation stack

parameters:
  flavor:
    type: string
    default: m1.nano
  image:
    type: string
    default: cirros-0.6.2-x86_64-disk

resources:
  test_server:
    type: OS::Nova::Server
    properties:
      flavor: { get_param: flavor }
      image: { get_param: image }
      networks:
        - network: private

outputs:
  server_ip:
    description: Private IP of the test server
    value: { get_attr: [test_server, first_address] }
EOF

# Deploy the stack
openstack stack create \
  -t /tmp/test-stack.yaml \
  heat-test-stack

# Monitor status
openstack stack list
openstack stack show heat-test-stack
openstack stack event list heat-test-stack

# Get output
openstack stack output show heat-test-stack server_ip

# Cleanup
openstack stack delete heat-test-stack --yes
```

---

### 8.9 End-to-End Cleanup

```bash
# Delete in reverse dependency order
openstack server delete test-vm-01
openstack floating ip delete $FLOAT_IP
openstack keypair delete test-key
openstack router remove subnet test-router test-private-subnet
openstack router unset --external-gateway test-router
openstack router delete test-router
openstack subnet delete test-private-subnet
openstack network delete test-private-net
openstack security group delete test-sg
openstack image delete test-cirros

# Verify clean state
openstack server list
openstack network list | grep test
openstack volume list
```

---

## 9. CLI Cheat Sheet

### Authentication & Config

```bash
# Source credentials
source openrc <user> <project>

# Create clouds.yaml (recommended over sourcing openrc)
mkdir -p ~/.config/openstack
cat > ~/.config/openstack/clouds.yaml << EOF
clouds:
  devstack-admin:
    auth:
      auth_url: http://localhost/identity
      username: admin
      password: SuperSecret123
      project_name: admin
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
EOF

# Use clouds.yaml
export OS_CLOUD=devstack-admin
openstack token issue
```

### Compute (Nova)

```bash
openstack server list                        # list all instances
openstack server list --all-projects         # admin: list all projects
openstack server create ...                  # launch instance
openstack server start/stop/reboot <name>    # power ops
openstack server shelve/unshelve <name>      # shelve (free compute, keep volume)
openstack server migrate <name>              # cold migrate
openstack server live-migrate <name>         # live migrate
openstack server resize <name> <flavor>      # resize
openstack server console-url --vnc <name>    # VNC console URL
openstack console log show <name>            # serial console log
openstack server show <name>                 # full details
openstack server delete <name>               # terminate
```

### Networking (Neutron)

```bash
openstack network list
openstack network create <name> [--external] [--provider-network-type flat]
openstack subnet create --network <net> --subnet-range <cidr> <name>
openstack router list
openstack router create <name>
openstack router add subnet <router> <subnet>
openstack router set --external-gateway <external-net> <router>
openstack floating ip create <external-net>
openstack floating ip list
openstack server add floating ip <server> <float-ip>
openstack security group list
openstack security group rule create --protocol tcp --dst-port 443 --ingress <sg>
openstack port list --server <server>
openstack port show <port-id>
openstack network agent list
```

### Storage (Cinder / Glance)

```bash
# Cinder
openstack volume list
openstack volume create --size <GB> <name>
openstack volume type list
openstack volume snapshot list
openstack volume backup list
openstack server add volume <server> <volume>

# Glance
openstack image list
openstack image create --disk-format qcow2 --container-format bare --file <img> <name>
openstack image set --public <image>
openstack image show <image>
```

### Identity (Keystone)

```bash
openstack project list
openstack project create --domain default <name>
openstack user list
openstack user create --project <proj> --password <pw> <name>
openstack role list
openstack role add --user <user> --project <proj> member
openstack endpoint list
openstack catalog list
```

### Heat

```bash
openstack stack list
openstack stack create -t <template.yaml> <stack-name>
openstack stack update -t <template.yaml> <stack-name>
openstack stack delete <stack-name>
openstack stack show <stack-name>
openstack stack output show <stack-name> <output-key>
openstack stack event list <stack-name>
```

---

## 10. Common Troubleshooting

### Service Won't Start

```bash
# Check systemd logs
sudo journalctl -u devstack@n-api -f
sudo journalctl -u devstack@q-svc -f

# Check screen sessions (DevStack uses screen)
screen -ls
screen -r stack

# Check log files
tail -f /opt/stack/logs/n-api.log
tail -f /opt/stack/logs/q-svc.log
tail -f /opt/stack/logs/c-api.log
```

### Instance Stuck in BUILD / ERROR

```bash
# Check nova-compute logs
tail -f /opt/stack/logs/n-cpu.log

# Check scheduler
openstack compute service list   # all must be 'up'

# Reset instance state
openstack server set --state active <server>

# Check available resources
openstack host list
openstack hypervisor list
openstack hypervisor stats show
```

### Network Connectivity Issues

```bash
# Check neutron agents
openstack network agent list   # all must be 'alive: True'

# Check OVS bridges
sudo ovs-vsctl show
sudo ovs-ofctl dump-flows br-int

# Check if router is on correct agent
openstack router list --long

# Check namespace
ip netns list
ip netns exec qrouter-<uuid> ip a
ip netns exec qdhcp-<uuid> ip a

# Test DHCP
ip netns exec qdhcp-<uuid> ping 8.8.8.8
```

### Volume Issues

```bash
# Check cinder services
openstack volume service list

# Check LVM (DevStack default)
sudo pvdisplay
sudo vgdisplay stack-volumes-lvmdriver-1
sudo lvdisplay

# Check cinder logs
tail -f /opt/stack/logs/c-vol.log
```

### Keystone / Auth Errors

```bash
# Token debug
openstack --debug token issue 2>&1 | grep -i error

# Check service endpoints are correct
openstack endpoint list --service identity

# Re-source credentials
source ~/devstack/openrc admin admin
env | grep OS_

# Test auth directly
curl -s http://localhost/identity/v3 | python3 -m json.tool
```

### DevStack Reinstall

```bash
# Clean unstack
cd ~/devstack
./unstack.sh
./clean.sh

# Remove leftover state
sudo rm -rf /opt/stack/data
sudo rm -rf /etc/cinder /etc/nova /etc/neutron /etc/glance /etc/keystone

# Re-run
./stack.sh
```

---

## 11. Architecture Patterns for Platform Engineers

### 11.1 OpenStack + Terraform (IaC)

```hcl
# providers.tf
terraform {
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54"
    }
  }
}

provider "openstack" {
  cloud = "devstack-admin"   # references clouds.yaml
}

# main.tf
resource "openstack_networking_network_v2" "app_net" {
  name           = "app-network"
  admin_state_up = true
}

resource "openstack_networking_subnet_v2" "app_subnet" {
  name            = "app-subnet"
  network_id      = openstack_networking_network_v2.app_net.id
  cidr            = "10.20.0.0/24"
  ip_version      = 4
  dns_nameservers = ["8.8.8.8"]
}

resource "openstack_compute_instance_v2" "app_server" {
  name            = "app-server-01"
  image_name      = "Ubuntu 22.04"
  flavor_name     = "m1.medium"
  key_pair        = "my-keypair"
  security_groups = ["default", "app-sg"]

  network {
    uuid = openstack_networking_network_v2.app_net.id
  }
}
```

### 11.2 CI/CD Pipeline Pattern

```
Developer push → GitLab CI → Terraform plan (OpenStack)
                           → Review gate (MR approval)
                           → Terraform apply
                           → Ansible configure
                           → Smoke tests (Nova/Neutron API)
                           → Update CMDB
```

### 11.3 HA Control Plane (Production)

```
                    ┌─────────────────────────┐
                    │    HAProxy / keepalived  │
                    │    VIP: 10.0.0.10        │
                    └──────┬────────┬──────────┘
                           │        │
              ┌────────────▼──┐  ┌──▼────────────┐
              │  Controller 1 │  │  Controller 2 │
              │  (Active)     │  │  (Standby)    │
              │  Nova-API     │  │  Nova-API     │
              │  Keystone     │  │  Keystone     │
              │  Neutron-svc  │  │  Neutron-svc  │
              └──────┬────────┘  └────────┬──────┘
                     │    Galera Cluster   │
                     └────────┬───────────┘
                              │
              ┌───────────────▼──────────────────┐
              │         Compute Hosts             │
              │  nova-compute + neutron-agent     │
              └──────────────────────────────────┘
```

### 11.4 Monitoring Stack for OpenStack

```
OpenStack APIs → Prometheus OpenStack Exporter
               → Grafana dashboards
               → Alertmanager → PagerDuty

Key metrics to monitor:
- nova_instances_total (by state)
- neutron_networks_total
- cinder_volume_total (by status)
- keystone_tokens_total
- rabbitmq_queue_depth (message lag)
- nova_scheduler_attempts_total vs nova_scheduler_failures_total
```

---

## 12. Further Reading & Certifications

### Official Docs

| Resource | URL |
|---|---|
| OpenStack Docs | https://docs.openstack.org |
| OpenStack API Reference | https://docs.openstack.org/api-ref |
| DevStack Docs | https://docs.openstack.org/devstack |
| OpenStack Security Guide | https://docs.openstack.org/security-guide |
| Neutron Admin Guide | https://docs.openstack.org/neutron/latest/admin |

### Certifications

| Cert | Provider | Level |
|---|---|---|
| **COA** — Certified OpenStack Administrator | OpenInfra Foundation | Practitioner |
| **CKA** — Certified Kubernetes Administrator | CNCF | Complement |
| **RHCSA on OpenStack** | Red Hat | Vendor-specific |

### COA Exam Topics (for reference)

- Identity management (Keystone, projects, users, roles)
- Image management (Glance, upload, properties)
- Block storage (Cinder, volumes, snapshots, backups)
- Object storage (Swift, containers, objects)
- Networking (Neutron, networks, routers, floating IPs, SGs)
- Compute (Nova, instances, flavors, key pairs, console)
- Orchestration (Heat, stacks, templates)
- Troubleshooting (log analysis, service restart)

### Recommended Books & Courses

- *OpenStack in Action* — Cody Bumgardner
- *Production OpenStack* — OpenInfra Foundation whitepaper
- Linux Foundation LFS152 — Introduction to OpenStack (free)
- edX: Introduction to OpenStack (OpenInfra + edX)

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│                  OPENSTACK QUICK REFERENCE                      │
├─────────────────┬───────────────────────────────────────────────┤
│ Nova            │ Compute / VMs                                 │
│ Keystone        │ Identity / Auth / Tokens                      │
│ Neutron         │ Networking / SDN                              │
│ Glance          │ VM Images                                     │
│ Cinder          │ Block Storage (persistent volumes)            │
│ Swift           │ Object Storage (S3-compatible)                │
│ Heat            │ Orchestration / IaC (like CloudFormation)     │
│ Horizon         │ Web Dashboard                                 │
│ Ironic          │ Bare Metal provisioning                       │
│ Magnum          │ Container Orchestration Engine (Kubernetes)   │
│ Barbican        │ Secrets / Key Management                      │
│ Manila          │ Shared Filesystem (NFS/CIFS)                  │
│ Placement       │ Resource tracking / scheduling                │
├─────────────────┴───────────────────────────────────────────────┤
│ source openrc admin admin          # auth as admin              │
│ openstack server list              # list VMs                   │
│ openstack network agent list       # check network health       │
│ openstack compute service list     # check compute health       │
│ openstack volume service list      # check storage health       │
│ tail -f /opt/stack/logs/*.log      # troubleshoot               │
└─────────────────────────────────────────────────────────────────┘
```

---

*Last updated: May 2026 · Maintained by Sumith K · Platform Engineering*

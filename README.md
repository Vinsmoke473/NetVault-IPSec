# NetVault-IPSec
# 🛡️ NetVault-IPSec: Containerized IPsec VPN Virtual Network Function (VNF)

**NetVault-IPSec** is a lightweight, containerized IPsec Virtual Network Function (VNF) built on **StrongSwan** and Alpine Linux. Designed for cloud-native networking, NFV (Network Functions Virtualization) environments, and cybersecurity research, it enables rapid deployment of encrypted site-to-site and host-to-host IPsec VPN tunnels without the overhead of traditional hardware appliances or heavy virtual machines.

---

## 📖 Project Overview & Problem Statement

### The Challenge
Traditional IPsec VPN deployments rely on dedicated hardware appliances or heavyweight virtual machines, making them slow to provision, hard to scale in microservices/Kubernetes environments, and complex to automate across dynamic cloud infrastructures.

### The Solution
**NetVault-IPSec** packages the StrongSwan IPsec daemon (`charon`) inside a portable Docker container. It bridges host kernel networking modules with automated environment-driven configuration, allowing network engineers and security researchers to spin up encrypted tunnels, Virtual Tunnel Interfaces (VTI), and custom routing topologies in seconds.

---

## 🏗️ System Architecture & How It Works

```text
+-------------------------------------------------------------------+

|                        Host Linux Kernel                          |
|         (XFRM Framework, ESP/AH Encryption, /lib/modules)         |
+---------------------------------+---------------------------------+
                                  | --privileged & Volume Mount
+---------------------------------v---------------------------------+

|                    NetVault-IPSec Container                       |
|  +-----------------------+     +-------------------------------+  |
|  |  Entrypoint Script    |---->|  StrongSwan Charon Daemon     |  |
|  | (Env Var Parser /     |     |  (IKEv1/IKEv2 Key Exchange &   |  |
|  |  Manual Config Loader)|     |   SA Management)              |  |
|  +-----------------------+     +---------------+---------------+  |
|                                                |                  |
|                                +---------------v---------------+  |
|                                |  Virtual Tunnel Interface     |  |
|                                |  (VTI / Route-Based VPN)      |  |
|                                +-------------------------------+  |
+-------------------------------------------------------------------+
```

1. **Kernel Integration:** The container mounts `/lib/modules` and runs with `--privileged` access to interact directly with the host Linux kernel's **XFRM** (transform) networking stack for hardware-accelerated packet encryption/decryption.
2. **Dynamic Configuration Engine:** On startup, the container parses environment variables (or an external `$ENVFILE`) to dynamically generate `ipsec.conf` and `ipsec.secrets`, or switches to manual mode for custom enterprise policies.
3. **IKE & ESP Tunneling:** StrongSwan's `charon` daemon negotiates Security Associations (SAs) via **IKEv1/IKEv2** and encrypts payload traffic using **ESP (Encapsulating Security Payload)**.
4. **Route-Based VTI Support:** Optionally creates Virtual Tunnel Interfaces (`vti0`) to support dynamic routing protocols and granular static route injection.

---

## ✨ Key Features

* **Zero-Touch Deployment:** Configure entire site-to-site VPN tunnels purely through Docker environment variables.
* **Dual Configuration Modes:** Supports automated environment-based generation as well as full manual overrides for complex `ipsec.conf` and `charon` plugin tuning.
* **Virtual Tunnel Interface (VTI) Routing:** Enables route-based VPN architectures with custom tunnel keys and multi-subnet static routing.
* **NAT Traversal (NAT-T) Ready:** Supports forced UDP encapsulation (`IPSEC_FORCEUDP`) for seamless operation behind NAT gateways and cloud load balancers.
* **Modular Plugin Control:** Dynamically enable or disable StrongSwan Charon plugins (e.g., `farp`, `dhcp`, `eap`) via volume mounts.
* **Reproducible Builds:** Includes package version freezing (`freeze_apk_versions`) to lock Alpine dependencies for deterministic security audits.

---

## 🛠️ Tech Stack

* **VPN Engine:** StrongSwan (`charon` IKE daemon)
* **Containerization:** Docker, Alpine Linux
* **Networking & Protocols:** IPsec (IKEv1, IKEv2, ESP), Linux XFRM, VTI (Virtual Tunnel Interface), UDP Encapsulation (NAT-T)
* **Scripting & Automation:** Bash / Shell Scripting

---

## 🚀 Quick Start

### Prerequisites
* Linux host with IPsec/XFRM kernel modules enabled (`af_key`, `esp4`, `xfrm_user`, `ip_vti`)
* Docker Engine installed (`20.10+`)

### Run with Environment File
```bash
docker run -d \
    --name netvault-ipsec \
    --privileged \
    --net=host \
    -v /lib/modules:/lib/modules \
    --env-file environment.sh \
    openvnf/vnf-ipsec
```

---

## ⚙️ Configuration Guide

Configuration can be managed via inline `-e` flags, `--env-file`, or a separate file referenced by `$ENVFILE`.

```bash
# Source configuration file before startup
ENVFILE=environment.sh
```

### 🌐 Core Environment Variables

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `SET_ROUTE_DEFAULT_TABLE` | No | `no` | Adds tunnel routes to the default routing table (essential for Calico CNI or host networking) |
| `IPSEC_LOCALIP` | Yes | `%any` | Local IP address bound to the tunnel (`%any` for dynamic IPs) |
| `IPSEC_LOCALID` | Yes | - | Local peer identifier (must match `IPSEC_REMOTEID` on the remote gateway) |
| `IPSEC_LOCALNET` | Yes | - | Local CIDR subnet exposed over the VPN (e.g., `10.1.0.0/24`) |
| `IPSEC_REMOTEIP` | Yes | - | Public IP address of the remote VPN peer |
| `IPSEC_REMOTENET` | Yes | - | Remote CIDR subnet reachable through the VPN (e.g., `10.2.0.0/24`) |
| `IPSEC_REMOTEID` | Yes | - | Remote peer identifier for authentication |
| `IPSEC_PSK` | Yes | - | Pre-Shared Key (use a high-entropy 32+ character string) |
| `IPSEC_KEYEXCHANGE` | No | `ikev2` | Key exchange protocol (`ike`, `ikev1`, `ikev2`) |
| `IPSEC_ESPCIPHER` | No | Auto | ESP encryption & integrity algorithms (e.g., `aes256-sha256-modp2048`) |
| `IPSEC_IKECIPHER` | No | Auto | IKE/ISAKMP cipher suite proposals |
| `IPSEC_LIFETIME` | No | `1h` | Child SA lifetime before rekeying (e.g., `1h`, `3h`, `24h`) |
| `IPSEC_IKELIFETIME` | No | `3h` | IKE SA lifetime before rekeying |
| `IPSEC_FORCEUDP` | No | `no` | Force UDP port 4500 encapsulation even without NAT (`yes` / `no`) |
| `IPSEC_IKEREAUTH` | No | `yes` | Force full reauthentication during IKE_SA rekey (`yes` / `no`) |
| `IPSEC_INTERFACES` | No | All | Comma-separated network interfaces to bind Charon to |
| `DEBUG` | No | `no` | Set to `yes` for verbose StrongSwan diagnostic logs |

> 🔒 **Security Note:** Pre-Shared Key (PSK) authentication is supported out of the box. For X.509 certificate or RSA public-key authentication, extend the container image to mount certificates into `/etc/ipsec.d/certs/` and `/etc/ipsec.d/private/`.

---

## 🧩 Manual Configuration Mode

For advanced policies not covered by environment variables, bypass automatic generation and mount native StrongSwan configuration files.

1. **Enable Manual Mode:**
   ```bash
   IPSEC_USE_MANUAL_CONFIG=TRUE
   ```
2. **Mount Required Files:**

   | Local File | Container Destination |
   | :--- | :--- |
   | `ipsec.conf` | `/etc/ipsec.config.d/ipsec.<connection-name>.conf` |
   | `ipsec.secrets` | `/etc/ipsec.secrets.de/ipsec.<connection-name>.secrets` |

3. **Optional Full Overrides:**
   You may directly override `/etc/ipsec.conf` and `/etc/ipsec.secrets`. To supply a custom `charon.conf`, set:
   ```bash
   IPSEC_MANUAL_CHARON=True
   ```

---

## 🧠 Managing StrongSwan Charon Plugins

StrongSwan’s modular architecture allows enabling or disabling individual plugins by mounting `.conf` files into `/etc/strongswan.d/charon/`.

### Example: Disabling the FARP Plugin
Create a local `farp.conf`:
```text
farp {
    load = no
}
```
Mount it at runtime:
```bash
-v $(pwd)/farp.conf:/etc/strongswan.d/charon/farp.conf
```

---

## 🔁 Virtual Tunnel Interface (VTI) Setup

VTI creates a dedicated virtual network interface (`vti0`) for IPsec traffic, simplifying firewall rules and enabling route-based VPN topologies.

### VTI Environment Variables

| Variable | Description |
| :--- | :--- |
| `IPSEC_LOCALIP` | Local IP address bound to the VTI tunnel |
| `IPSEC_VTI_KEY` | Unique integer mark/key matching XFRM policy and VTI interface |
| `IPSEC_VTI_STATICROUTES` | Comma-separated list of remote subnets routed through the VTI |
| `IPSEC_VTI_IPADDR_LOCAL` | Local virtual tunnel IP with CIDR mask (e.g., `192.168.100.1/30`) |
| `IPSEC_VTI_IPADDR_PEER` | Remote peer virtual tunnel IP with CIDR mask (e.g., `192.168.100.2/30`) |

### VTI Deployment Example
```bash
docker run -d \
    --name netvault-vti \
    --privileged \
    --net=host \
    -v /lib/modules:/lib/modules \
    -e IPSEC_LOCALIP=203.0.113.10 \
    -e IPSEC_REMOTEIP=198.51.100.20 \
    -e IPSEC_PSK="SuperSecretLongRandomKeyHere123!" \
    -e IPSEC_VTI_KEY=10 \
    -e IPSEC_VTI_IPADDR_LOCAL=192.168.100.1/30 \
    -e IPSEC_VTI_IPADDR_PEER=192.168.100.2/30 \
    -e IPSEC_VTI_STATICROUTES="192.168.1.0/24,10.10.0.0/16" \
    openvnf/vnf-ipsec
```

---

## 🔍 Verification & Troubleshooting

Once the container is running, inspect tunnel health using `docker exec`:

```bash
# Check active Security Associations (SAs) and tunnel status
docker exec netvault-ipsec ipsec statusall

Use code with caution.

Verify kernel XFRM policies and encryption states

docker exec netvault-ipsec ip xfrm state
docker exec netvault-ipsec ip xfrm policy

View real-time StrongSwan logs (if DEBUG=yes)

docker logs -f netvault-ipsec
```

🧪 Development & Version Freezing

To upgrade Alpine dependencies and lock package versions for deterministic builds:
bash apk update && apk upgrade freeze_apk_versions 
Copy the generated /root/MANIFEST file back into the repository and commit it.

🎯 Real-World Use Cases

• Hybrid Cloud & Multi-Cloud Interconnects: Securely link AWS/GCP/Azure VPCs with on-premise data centers.
• Kubernetes / CNI Overlay Security: Encrypt pod-to-pod and node-to-node traffic across untrusted networks (compatible with Calico).
• NFV & Edge Computing: Deploy lightweight virtual security gateways on resource-constrained edge nodes.
• Cybersecurity & Cryptography Labs: Test IKEv2 cipher suites, rekeying lifecycles, and NAT-T behavior in isolated Docker networks.

📜 License

This project is licensed for academic and research purposes only. Unauthorized commercial usage is strictly prohibited.
© 2025 K L Nithin
Department of Computer Science and Engineering
The Oxford College of Engineering, VTU, Bangalore, India
All rights reserved.

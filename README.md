# Virtualized Dual-NAT OPNsense Network Deployment

## 📌 Project Overview
This project demonstrates the deployment and configuration of a **virtualized dual-NAT OPNsense firewall environment** using Microsoft Hyper-V. 

The lab simulates a layered enterprise network architecture, utilizing multiple internal LAN segments, WAN uplinks, DHCP services, and NAT to provide secure internet connectivity across chained firewall devices.

---

## 🎯 Objectives
*   **Layered Security**: Implement a dual-router (double NAT) topology.
*   **Virtualization**: Deploy OPNsense firewalls using Microsoft Hyper-V.
*   **Network Segmentation**: Configure isolated WAN and LAN virtual networks.
*   **Service Management**: Implement DHCP and DNS resolution across multiple segments.
*   **Troubleshooting**: Resolve complex routing loops and connectivity issues.

---

## 🧱 Infrastructure Architecture

### 🖥️ Components
| Component | Specifications | Role |
| :--- | :--- | :--- |
| **OPNsense1** | 2096MB RAM, 6 vCPUs | Primary Edge Firewall (WAN Uplink) |
| **OPNsense2** | 2096MB RAM, 6 vCPUs | Downstream Firewall (Internal Segmentation) |
| **TEST-VM** | Windows 11 Enterprise | Client Validation & Connectivity Testing |

### 🌐 Network Configuration
| Network | Virtual Switch | IP Subnet |
| :--- | :--- | :--- |
| **WAN** | vSwitch-WAN (External) | 192.168.1.0/24 |
| **LAN 1** | LAN-OPN (Internal) | 192.168.10.0/24 |
| **LAN 2** | vSwitch-LAN2 (Internal) | 192.168.20.0/24 |

---

## 🔥 Key Features & Implementation
*   **Dual-NAT Topology**: OPNsense2 is chained behind OPNsense1, simulating complex downstream network environments.
*   **Hyper-V Integration**: Leverages Generation 2 VMs and isolated virtual switches for realistic network simulation.
*   **Automated Addressing**: DHCP services configured on both firewalls for seamless client connectivity.
*   **Connectivity Validation**: Verified end-to-end communication from the downstream client to the public internet.

---

## 🧪 Validation & Testing
The environment was validated using the following utilities:
*   `ping` / `ipconfig` / `nslookup`
*   OPNsense built-in diagnostic tools
*   Hyper-V Virtual Switch Manager

### Troubleshooting Highlight
Resolved a critical **routing loop (TTL expired in transit)** issue by migrating the primary WAN uplink from a NAT-conflicting Default Switch to a dedicated **External Virtual Switch**.

---

## 🖼️ Visual Documentation
*(Diagrams and screenshots to be added)*

---

## 👤 Author
**Zeyad Almahmoudi**
*May 2026*

---
*This project was completed as part of a network security and virtualization lab assignment.*

---

## ⚙️ Phase 10: Web GUI Configuration & Troubleshooting
**Date:** May 6, 2026

### 🛠️ Initial Setup & Validation
Successfully established HTTPS connections to both firewall interfaces:
*   **OPNsense1**: `https://192.168.10.1`
*   **OPNsense2**: `https://192.168.20.1`

### 🔧 Core System Configuration (OPNsense1)
The initial setup wizard was completed with the following parameters to ensure a standardized and predictable lab environment:
*   **Hostname**: `opnsense1`
*   **Domain**: `internal`
*   **DNS Server**: `8.8.8.8` (External)
*   **Timezone**: `America/Vancouver`
*   **DNS Override**: Disabled (to maintain manual control over DNS resolution).

### ✅ Results
*   Standardized firewall identification.
*   Predictable DNS resolution behavior.
*   Improved management consistency across the dual-NAT environment.

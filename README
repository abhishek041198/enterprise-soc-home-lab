# Enterprise Active Directory & SOC Detection Home Lab

## Overview
A segmented, multi-VM Security Operations Center (SOC) lab built in VirtualBox to simulate enterprise network architecture, endpoint telemetry collection, adversarial attack execution, and threat detection workflows.

## Lab Architecture & Network Segmentation
All lab endpoints operate inside an isolated VirtualBox Internal Network (`SOC-LAN` — `192.168.50.0/24`) to contain attack traffic, while the SIEM server utilizes a dual-homed adapter setup for isolated log ingestion and external management access.

| Hostname | Role | Operating System | IP Address (`SOC-LAN`) | Primary Function |
| :--- | :--- | :--- | :--- | :--- |
| `DC01` | Domain Controller | Windows Server 2022 | `192.168.50.10/24` | Active Directory (AD DS), DNS, Identity Management |
| `siem01` | SIEM / Log Collector | Ubuntu Server 24.04 LTS | `192.168.50.20/24` | Centralized Log Aggregation, Indexing & Threat Detection |
| `CLIENT01` | Enterprise Endpoint | Windows 10/11 Pro | `192.168.50.30/24` | Domain-Joined Workstation & Endpoint Telemetry Source |
| `kali` | Adversary / Red Team | Kali Linux | `192.168.50.40/24` | Reconnaissance, Exploitation & Attack Simulation |

## Phase 1: Infrastructure & Network Hardening (Completed)
* **Hypervisor Provisioning:** Allocated dedicated compute and storage across four concurrent VMs (24 GB host RAM / 1.5 TB NVMe storage) with clean baseline snapshots (`01-Clean-Network`).
* **Network Isolation:** Configured VirtualBox Internal Networking (`SOC-LAN`) to eliminate DHCP leakage and enforce static IP addressing across the `192.168.50.0/24` subnet.
* **Dual-Homed SIEM Routing:** Configured `NetworkManager` and Netplan on Ubuntu Server (`enp0s3` static internal interface + `enp0s8` NAT interface) and optimized boot latency by disabling blocking network-wait services.
* **Host Firewall Verification:** Validated Layer-2 ARP neighbor resolution and configured granular inbound ICMPv4 firewall rules across Windows Server and Windows Client endpoints.

## Project Roadmap
- [x] **Phase 1:** VirtualBox provisioning, `SOC-LAN` segmentation, static IP addressing, and baseline snapshots
- [ ] **Phase 2:** Active Directory Domain Services (`corp.local`) deployment, DNS configuration, and workstation domain join
- [ ] **Phase 3:** SIEM deployment on Ubuntu Server and Sysmon (`SwiftOnSecurity` config) + log forwarder deployment on Windows hosts
- [ ] **Phase 4:** Adversary simulations (Nmap enumeration, brute-force, credential dumping) and custom SOC detection/triage reports

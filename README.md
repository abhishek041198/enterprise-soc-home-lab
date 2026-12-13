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

a dedicated `Corp-Users` Organizational Unit and provisioned standard domain accounts (`jsmith`, `mlindstrom`,`sadam`) alongside a privileged IT administrator account (`aadmin` in `Domain Admins`) to generate realistic authentication telemetry.
* **Workstation Provisioning & Domain Join:** Upgraded `CLIENT01` (`192.168.50.30`) from Windows Home to Windows Pro via offline KMS edition upgrade, configured `DC01` as primary DNS, joined `corp.local`, and validated dynamic DNS Host (A) record registration.
* **Baseline Recovery Point:** Captured clean hypervisor snapshots (`02-Active-Directory-Ready`) across `DC01` and `CLIENT01` prior to SIEM agent deployment.

### Phase 2 Verification Evidence
| Active Directory Users (`Corp-Users` OU) | DNS Forward Lookup Zone (`corp.local`) |
| :---: | :---: |
| ![AD Users](diagrams/AD_Users.png) | ![DNS Records](diagrams/Domain_Confirmation.png) |

**Workstation Domain Join Confirmation (`CLIENT01`):**
![Client Domain Join](diagrams/Client_domain_join.png)

## Phase 3: Splunk SIEM Deployment & Endpoint Telemetry (Completed)
* **Central SIEM Deployment:** Installed Splunk Enterprise on `siem01` (`192.168.50.20`), registered `Splunkd` as a persistent `systemd` boot service, configured TCP receiving port `9997`, and created a dedicated `windows` index.
* **Sysmon Endpoint Instrumentation:** Deployed Microsoft Sysmon (`Sysmon64.exe`) with the `SwiftOnSecurity` configuration (`sysmonconfig-export.xml`) across both `DC01` and `CLIENT01` for granular process, network, and registry telemetry.
* **Log Ingestion Pipeline (`inputs.conf`):** Installed the Splunk Universal Forwarder on both Windows endpoints and configured custom `inputs.conf` rules to forward `Security`, `System`, `Application`, `PowerShell/Operational`, and `Sysmon/Operational` (`renderXml = true`) logs to `192.168.50.20:9997`.
* **Baseline Recovery Point:** Captured clean hypervisor snapshots (`03-SIEM-Telemetry-Active`) across all nodes to support repeatable incident response testing.

### Phase 3 Verification Evidence
| Splunk SIEM Service Active (`siem01`) | Receiving Port `9997` & `windows` Index |
| :---: | :---: |
| ![Splunk Service Active](diagrams/03-splunk-service-active.png) | ![Splunk Receiving and Index](diagrams/03-splunk-receiving-index.png) |

**Live Endpoint Telemetry Ingestion (`index=windows | stats count by host, source`):**
![Splunk Live Telemetry](diagrams/03-splunk-live-telemetry.png)

---

## Project Roadmap
- [x] **Phase 1:** VirtualBox provisioning, `SOC-LAN` segmentation, static IP addressing (`192.168.50.0/24`)
- [x] **Phase 2:** Active Directory Domain Services (`corp.local`) deployment, DNS configuration, domain join
- [x] **Phase 3:** SIEM deployment on Ubuntu Server and Sysmon (`SwiftOnSecurity` config) + Universal Forwarder ingestion
- [ ] **Phase 4:** Adversary simulation (Nmap enumeration, brute-force, credential dumping) and custom Splunk SPL detections


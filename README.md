# CCNA Learnings (Cisco Packet Tracer Labs)

A collection of hands-on CCNA networking labs built in **Cisco Packet Tracer 9.0.0**, organized chronologically from foundational two-router topologies and static routing to DHCP relay, TFTP backups, wireless access, Telnet, dynamic routing (RIPv2, OSPF), VLANs, NAT/PAT, and Extended ACLs.

---

## Lab Index & Guide

| # | Lab File | Original Save | Topic / Description | Key Technologies & Addressing |
|:-:|:---------|:--------------|:--------------------|:------------------------------|
| 01 | [01-basic-two-router-topology-starter.pkt](labs/01-basic-two-router-topology-starter.pkt) | `2-9-6.pkt` | **Two-Router Topology Starter** — Initial dual-router + end-device layout (`1941` × 2, `PC0`, `Laptop0`) with end-host addressing configured (`192.186.2.2/24`, `192.186.3.2/24`) and unconfigured router interfaces ready for CLI lab setup. | `Cisco 1941`, Dual-Router Layout, Host IP Setup |
| 02 | [02-static-routing-dhcp-two-office-rework.pkt](labs/02-static-routing-dhcp-two-office-rework.pkt) | `3-9-6 rework.pkt` | **Static Routing & DHCP (Two-Office Rework)** — Two branch offices (`office0`, `Router1`) with 2960 switches and 8 end hosts connected over a serial WAN link (`192.168.1.0/24`), configured with bidirectional static routes, router DHCP pools (`office0`, `office1`), and password/secret access control. | Static Routing (`ip route`), Router DHCP Pools, Serial WAN (`clock rate 64000`), Enable Secret |
| 03 | [03-static-routing-dhcp-two-lan.pkt](labs/03-static-routing-dhcp-two-lan.pkt) | `3-9-6.pkt` | **Static Routing & Router DHCP (Two LANs)** — Dual `2911` routers (`r0`, `Router3`) and `2960` switches linking `192.168.2.0/24` and `192.168.3.0/24` via `192.168.1.0/24` serial WAN with router-hosted DHCP (`r0`, `r1`), mixed static/DHCP PCs, and `enable secret`. | `Cisco 2911`, Static Routing, Router DHCP Pools, Serial Link |
| 04 | [04-static-routing-dhcp-home-lab.pkt](labs/04-static-routing-dhcp-home-lab.pkt) | `4-9-6.pkt` | **Static Routing & DHCP (Home Lab)** — Dual `2901` routers and `2960` switches connecting `192.168.2.0/24` and `192.168.3.0/24` across `192.168.1.0/24`, with bidirectional `ip route` entries, DHCP pools (`home0`, `home1`), and static + DHCP clients. | `Cisco 2901`, Static Routing, Router DHCP Pools (`home0`, `home1`) |
| 05 | [05-dhcp-relay-ip-helper-2901.pkt](labs/05-dhcp-relay-ip-helper-2901.pkt) | `15-9-6.pkt` | **Centralized DHCP Server & IP Helper Relay (`2901`)** — Centralized `Server0` (`192.168.2.254/24`) hosting `serverPool_1` (`192.168.1.0/24`) and `serverPool_2` (`192.168.2.0/24`); `Router0` (`Gi0/0`) relays DHCP broadcasts across subnets via `ip helper-address 192.168.2.254`. | DHCP Server (`Server-PT`), Multi-Subnet DHCP Pools, `ip helper-address` Relay |
| 06 | [06-dhcp-relay-ip-helper-isr4321.pkt](labs/06-dhcp-relay-ip-helper-isr4321.pkt) | `15-9-6 dhcp server.pkt` | **Centralized DHCP Server & IP Helper Relay (`ISR4321`)** — Upgraded hardware variant using an `ISR4321` router and `2950T-24` switches with `ip helper-address 192.168.2.254` on `Gi0/0/0` forwarding client requests to `Server0`. | `Cisco ISR4321`, `2950T-24`, Centralized DHCP, `ip helper-address` |
| 07 | [07-tftp-config-backup-restore.pkt](labs/07-tftp-config-backup-restore.pkt) | `15-9-6 tftp backup.pkt` | **TFTP Configuration Backup & Restore** — Direct link between router `naveen_tftp` (`192.168.1.1/24`) and `Server0` (`192.168.1.5/24`) practicing saving and restoring IOS running configurations via TFTP (`copy running-config tftp:` / `copy tftp: running-config`). | TFTP Server, IOS Config Backup & Restore |
| 08 | [08-wireless-ap-dhcp-static-routing.pkt](labs/08-wireless-ap-dhcp-static-routing.pkt) | `23-09-26.pkt` | **Wireless Access Point, DHCP & Static Routing** — Wired + wireless lab combining `Router2` (`2901`), `Router1` (`1941`), `Access Point0` (`SSID: naveen wifi`), `Server0`, PCs, `Tablet PC0`, and `Smartphone0` (`192.168.32.x`) with DHCP pools (`router_1`, `router_2`) and static routing. | Wireless Access Point (`naveen wifi`), Router DHCP, Serial WAN, Static Route |
| 09 | [09-telnet-remote-access-basic.pkt](labs/09-telnet-remote-access-basic.pkt) | `telnet.pkt` | **Basic Telnet Remote Access** — Minimal router-to-PC topology (`naveen` at `192.168.1.1/24`, `PC0` at `192.168.1.2/24`) configured with `enable secret` and line password login for remote CLI management. | Telnet, Line Authentication, `enable secret` |
| 10 | [10-telnet-and-router-dhcp-server.pkt](labs/10-telnet-and-router-dhcp-server.pkt) | `telnet and dhcp.pkt` | **Telnet Remote Access & Router DHCP** — `Router2` (`naveen1`) acting as DHCP server (`ip dhcp pool naveen`, `192.168.1.0/24`) for 3 PCs via `Switch0`, secured with `enable secret` and VTY line passwords (`line vty 5 7`). | VTY Telnet Authentication, Router DHCP Pool (`naveen`), `Cisco 2911` |
| 11 | [11-two-router-serial-static-routing-lab.pkt](labs/11-two-router-serial-static-routing-lab.pkt) | `6-10-6.pkt` | **Two-Router Serial & Static Routing Lab** — Dual `2901` routers connected via serial WAN (`192.168.1.0/24`, `clock rate 64000`) serving `192.168.2.0/24` and `192.168.3.0/24`, with static `ip route 192.168.2.0/24` configured on `Router1`. | `Cisco 2901`, Serial WAN, Static Routing |
| 12 | [12-ripv2-dynamic-routing.pkt](labs/12-ripv2-dynamic-routing.pkt) | `rip.pkt` | **RIPv2 Dynamic Routing** — Two `2901` routers advertising `192.168.1.0/24`, `192.168.2.0/24`, and `192.168.3.0/24` across a serial link using **RIP version 2** (`router rip`, `version 2`). | Dynamic Routing, `RIPv2`, Serial WAN |
| 13 | [13-eigrp-lab-baseline.pkt](labs/13-eigrp-lab-baseline.pkt) | `eigrp.pkt` | **EIGRP Lab Topology Baseline** — Two-router serial topology (`192.168.1.0/24`, LANs `192.168.2.0/24` & `192.168.3.0/24`) saved as `eigrp.pkt`; currently holds static `ip route` entries in running-config as a baseline for EIGRP configuration. | Dual-Router Serial Topology, Baseline Static Routes (EIGRP Practice) |
| 14 | [14-enterprise-multi-branch-wan-lab.pkt](labs/14-enterprise-multi-branch-wan-lab.pkt) | `Network lab.pkt` | **Enterprise Multi-Branch WAN Lab** — Full multi-site topology with HQ (`HQ-R1`), Branches (`Router2`, `Router3`), ISP (`Router1` w/ `Loopback0 8.8.8.8`), 3 switches (`Switch0`–`Switch2`), and 6 PCs. Implements **Router-on-a-Stick** (`VLAN 10 ADMIN`, `VLAN 20 IT`, `VLAN 30 SERVER`), **OSPF Area 0** (`default-information originate`), **NAT Overload (PAT)** to ISP, and **Extended ACL (`PROTECT-HQ`)** restricting `192.168.50.0/24` access to `192.168.10.0/24`. | VLANs & 802.1Q Trunking, Router-on-a-Stick, `OSPF Area 0`, NAT/PAT Overload, Extended ACL (`PROTECT-HQ`) |

---

## Detailed Breakdown by Category

### Switching, Routing & WAN
- **Static Routing & Starter Topologies:** `01`, `02`, `03`, `04`, `11`, `13`
- **Dynamic Routing (`RIPv2` & `OSPF`):** `12` (`RIPv2`), `14` (`OSPF Area 0` + default route origination)
- **Inter-VLAN Routing (802.1Q Router-on-a-Stick):** `14` (`VLAN 10 ADMIN`, `VLAN 20 IT`, `VLAN 30 SERVER`)

### Network Services & Security
- **DHCP (Router-based & Centralized Relay):** `02`, `03`, `04`, `05`, `06`, `08`, `10`
- **TFTP Configuration Management:** `07`
- **Wireless Networking (`AccessPoint-PT`):** `08` (`SSID: naveen wifi`)
- **Device Hardening, Telnet, NAT/PAT & Extended ACLs:** `09`, `10`, `14`

---

## How to Open

1. Install **Cisco Packet Tracer 9.0.0** (or newer).
2. Clone this repository:
   ```bash
   git clone https://github.com/naveenz31/ccna-learnings.git
   ```
3. Open any `.pkt` file inside the [`labs/`](labs/) directory directly in Cisco Packet Tracer.

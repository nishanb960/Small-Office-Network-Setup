# Small Office Network Design with Multiple Departments

A small office network built and tested in **Cisco Packet Tracer**. It connects three departments (Administration, IT and Accounts) using VLANs, trunk links, router-on-a-stick inter-VLAN routing, DHCP and an extended ACL.

> This is a **lab simulation** built to learn networking and IT support skills. It is not a production network.

## Objectives

- Separate the departments into three VLANs
- Configure access ports and trunk ports
- Enable inter-VLAN routing with router-on-a-stick
- Assign addresses statically, then with DHCP
- Add basic device security
- Block Administration from reaching Accounts with an extended ACL
- Test connectivity and document troubleshooting

## Network Topology

![Physical topology](screenshots/01-physical-topology.png)

Router0 connects to Switch1 (Gi0/0 to Gi0/1). Switch1 connects to Switch2 (Gi0/2 to Gi0/1). Both links are 802.1Q trunks. Each switch has one PC per department on Fa0/1 (Administration), Fa0/2 (IT) and Fa0/3 (Accounts).

## Device List

| Device | Model | Role |
|---|---|---|
| Router0 | Cisco 1941 | Inter-VLAN routing, DHCP server, ACL |
| Switch1 | Cisco 2960-24TT | Access switch, uplink to router |
| Switch2 | Cisco 2960-24TT | Access switch |
| PC1 to PC6 | PC-PT | End devices (2 per department) |

## VLANs and IP Addressing

| Department | VLAN | Network | Gateway | PCs |
|---|---|---|---|---|
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 | PC1, PC2 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 | PC3, PC4 |
| Accounts | 30 | 192.168.30.0/24 | 192.168.30.1 | PC5, PC6 |

Full table: [ip-addressing-table](ip-addressing-table/ip-addressing-table.md)

## Configuration Summary

**Switches**
- VLANs 10, 20 and 30 created on both switches
- Fa0/1 = VLAN 10, Fa0/2 = VLAN 20, Fa0/3 = VLAN 30 (access ports)
- Trunks (802.1Q, VLANs 10,20,30 allowed): Switch1 Gi0/1 and Gi0/2, Switch2 Gi0/1
- Unused ports shut down

**Router0**
- Subinterfaces Gi0/0.10, Gi0/0.20 and Gi0/0.30 using `encapsulation dot1Q`
- DHCP pools ADMIN, IT and ACCOUNTS, with .1 to .20 excluded on each network
- Extended ACL `BLOCK-ADMIN-TO-ACCOUNTS` applied inbound on Gi0/0.10

**Security**
- `enable secret`, console password, login banner
- `service password-encryption`
- Unused switch ports shut down

Full configs:
- [Router0](configurations/Router0-running-config.txt)
- [Switch1](configurations/Switch1-running-config.txt)
- [Switch2](configurations/Switch2-running-config.txt)

> Password hashes are redacted. Lab passwords were used for practice only.

## Testing Results

Only tests I actually ran are listed.

| Test | From | Destination | Result |
|---|---|---|---|
| Default gateway | PC1 | 192.168.10.1 | Pass |
| Same VLAN, across trunk | PC1 | PC2 (192.168.10.12) | **Failed at first** (100% loss), pass after fix |
| Gateway | PC2 | 192.168.10.1 | **Failed at first**, pass after fix |
| Same VLAN, across trunk | PC4 | PC3 (192.168.20.11) | Pass |
| Same VLAN, across trunk | PC6 | PC5 (192.168.30.11) | Pass |
| Admin to IT (routed) | PC1 | 192.168.20.11 | Pass |
| IT to Accounts (routed) | PC3 | 192.168.30.11 | Pass |
| `tracert` | PC1 | 192.168.20.11 | Pass (hop 1 = 192.168.10.1) |
| DHCP lease | PC1 | Router0 | Pass (received 192.168.10.21) |
| ACL: Admin to Accounts | PC1 | 192.168.30.11 | **Blocked as designed** (Destination host unreachable) |
| ACL: Admin to IT | PC1 | 192.168.20.11 | Pass (allowed) |

Screenshots:
- [Ping tests](screenshots/02-ping-tests.png)
- [DHCP on PC1](screenshots/04-dhcp-pc1.png)
- [ACL blocked](screenshots/05-acl-blocked.png)
- [ACL allowed](screenshots/06-acl-allowed.png)
- [ACL counters](screenshots/07-acl-counters.png)
- [Switch1 port security](screenshots/08-switch1-port-security.png)
- [Switch2 port security](screenshots/09-switch2-port-security.png)

Full results: [testing-results](testing-results/test-results.md)

## Troubleshooting

### Problem: PC1 could not ping PC2 (same VLAN)

| | |
|---|---|
| **Symptom** | PC1 to PC2 showed 100% loss. PC2 could not reach its gateway, although PC1 could |
| **Diagnosis** | `show vlan brief` on Switch2 showed no VLANs 10, 20 or 30, and Fa0/1 to Fa0/3 were in VLAN 1. The trunk showed `none` under "allowed and active" |
| **Cause** | VLANs and access ports had not been configured on Switch2. Each switch has its own VLAN database |
| **Fix** | Created VLANs 10, 20 and 30 on Switch2 and assigned Fa0/1, Fa0/2 and Fa0/3 |
| **Verification** | `show vlan brief` and `show interfaces trunk` showed the correct ports and VLANs. Pings then passed |

Before and after:

| Before fix | After fix |
|---|---|
| ![Before](screenshots/03a-switch2-before-fix.png) | ![After](screenshots/03b-switch2-after-fix.png) |

Details: [troubleshooting](troubleshooting/01-switch2-vlans-missing.md)

## Lessons Learned

> Rewrite these in your own words before publishing.

- Each switch keeps its own VLAN database, so VLANs must be created on every switch.
- `show vlan brief` and `show interfaces trunk` quickly show whether ports and trunks are correct.
- TTL in a ping reply shows whether traffic crossed the router (128 = same VLAN, 127 = one router hop).
- A deny ACL returns "Destination host unreachable" instead of timing out, which shows a device actively refused the traffic.
- Packet Tracer does not support every real Cisco command (for example `terminal length 0`).
- When a valid command gives "Invalid input", check the CLI mode (`>` or `#`) first.

## Possible Improvements

- Use SSH instead of console and VTY passwords
- Add port security on access ports
- Use a Layer 3 switch instead of router-on-a-stick for a larger network
- Use a dedicated DHCP server

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VS Code and Git for documentation

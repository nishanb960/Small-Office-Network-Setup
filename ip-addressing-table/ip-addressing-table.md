# IP Addressing Table

## VLANs

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Accounts | 192.168.30.0/24 | 192.168.30.1 |

## Devices

| Device | Interface | VLAN | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|---|
| Router0 | Gi0/0.10 | 10 | 192.168.10.1 | 255.255.255.0 | n/a |
| Router0 | Gi0/0.20 | 20 | 192.168.20.1 | 255.255.255.0 | n/a |
| Router0 | Gi0/0.30 | 30 | 192.168.30.1 | 255.255.255.0 | n/a |
| PC1 | Fa0 | 10 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | Fa0 | 10 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC3 | Fa0 | 20 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC4 | Fa0 | 20 | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |
| PC5 | Fa0 | 30 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| PC6 | Fa0 | 30 | 192.168.30.12 | 255.255.255.0 | 192.168.30.1 |

## Switch ports

| Switch | Port | Mode | VLAN | Connected to |
|---|---|---|---|---|
| Switch1 | Fa0/1 | Access | 10 | Administration PC |
| Switch1 | Fa0/2 | Access | 20 | IT PC |
| Switch1 | Fa0/3 | Access | 30 | Accounts PC |
| Switch1 | Gi0/1 | Trunk | 10,20,30 | Router0 Gi0/0 |
| Switch1 | Gi0/2 | Trunk | 10,20,30 | Switch2 Gi0/1 |
| Switch2 | Fa0/1 | Access | 10 | Administration PC |
| Switch2 | Fa0/2 | Access | 20 | IT PC |
| Switch2 | Fa0/3 | Access | 30 | Accounts PC |
| Switch2 | Gi0/1 | Trunk | 10,20,30 | Switch1 Gi0/2 |

## DHCP pools (Router0)

| Pool | Network | Gateway | Excluded |
|---|---|---|---|
| ADMIN | 192.168.10.0/24 | 192.168.10.1 | .1 to .20 |
| IT | 192.168.20.0/24 | 192.168.20.1 | .1 to .20 |
| ACCOUNTS | 192.168.30.0/24 | 192.168.30.1 | .1 to .20 |

## Notes

- PCs use static addresses. PC1 was temporarily set to DHCP to test it and received 192.168.10.21.
- [ ] Add which PC is plugged into which switch port.

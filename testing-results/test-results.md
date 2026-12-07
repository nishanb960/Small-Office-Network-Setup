# Testing Results

Only tests that were actually run are listed. Failures are recorded too.

## Connectivity (static addresses)

| # | Test | From | Command | Result | Notes |
|---|---|---|---|---|---|
| 1 | Default gateway | PC1 | `ping 192.168.10.1` | Pass | 0% loss, TTL 255 |
| 2 | Same VLAN | PC1 | `ping 192.168.10.12` | **Fail** | 100% loss before Switch2 fix |
| 3 | Default gateway | PC2 | `ping 192.168.10.1` | **Fail** | 100% loss before Switch2 fix |
| 4 | Admin to IT | PC1 | `tracert 192.168.20.11` | Pass | Hop 1 = 192.168.10.1, hop 2 = 192.168.20.11 |
| 5 | Admin to IT | PC1 | `ping 192.168.20.11` | Pass | TTL 127 (one router hop) |

## After the Switch2 fix

| # | Test | From | Destination | Result | Notes |
|---|---|---|---|---|---|
| 6 | Gateway | PC2 | 192.168.10.1 | Pass | TTL 255 |
| 7 | Same VLAN | PC1 | 192.168.10.12 | Pass | TTL 128, no router |
| 8 | Same VLAN (IT) | PC4 | 192.168.20.11 | Pass | TTL 128, across trunk |
| 9 | Same VLAN (Accounts) | PC6 | 192.168.30.11 | Pass | TTL 128, across trunk |
| 10 | IT to Accounts | PC3 | 192.168.30.11 | Pass | TTL 127 |
| 11 | Admin to IT | PC1 | 192.168.20.11 | Pass | TTL 127 |

## DHCP

| Test | Result | Notes |
|---|---|---|
| PC1 set to DHCP | Pass | Received 192.168.10.21, gateway 192.168.10.1 |
| `show ip dhcp binding` | Pass | 192.168.10.21 bound to 000C.CF3C.4754 |
| `show running-config \| include excluded` | Pass | .1 to .20 excluded on all three networks |

## ACL (BLOCK-ADMIN-TO-ACCOUNTS, inbound on Gi0/0.10)

| Test | From | Command | Result | Notes |
|---|---|---|---|---|
| Admin to Accounts | PC1 | `ping 192.168.30.11` | Blocked, as designed | Destination host unreachable from 192.168.10.1 |
| Admin to IT | PC1 | `ping 192.168.20.11` | Pass | Still allowed |
| Same VLAN | PC1 | `ping 192.168.10.12` | Pass | Never touches the router |
| IT to Accounts | PC3 | `ping 192.168.30.11` | Pass | Not affected by the ACL |
| ACL counters | Router0 | `show access-lists` | Pass | First check: 4 matches on deny, 8 on permit |

## Switch security

| Test | Result |
|---|---|
| Unused ports shut down (Switch1 and Switch2) | Pass: Fa0/4 and above show `disabled` |
| Switch1 trunks after shutdown | Pass: Gig0/1 and Gig0/2 `trunking` |

## Screenshots

- `screenshots/02-ping-tests.png`
- `screenshots/04-dhcp-pc1.png`
- `screenshots/05-acl-blocked.png`
- `screenshots/06-acl-allowed.png`
- `screenshots/07-acl-counters.png`

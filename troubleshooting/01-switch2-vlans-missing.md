# Troubleshooting 01: PC1 could not reach PC2

## Symptom

- PC1 (192.168.10.11) to PC2 (192.168.10.12): 100% packet loss.
- PC2 could not ping its own gateway (192.168.10.1).
- PC1 could reach its gateway and other VLANs.

## Diagnosis

1. PC2's `ipconfig` showed correct settings (192.168.10.12, mask 255.255.255.0, gateway 192.168.10.1), so the PC was not the problem.
2. Switch1 was correct: `show vlan brief` and `show interfaces trunk` looked right.
3. On Switch2, `show vlan brief` showed **no VLANs 10, 20 or 30**, and Fa0/1 to Fa0/3 sat in VLAN 1.
4. `show interfaces trunk` showed VLANs "allowed and active" as `none`.

![Before fix](../screenshots/03a-switch2-before-fix.png)

## Cause

VLANs and access-port settings had not been configured on Switch2. Each switch keeps its own VLAN database, so creating them on Switch1 did not create them on Switch2.

## Fix

Run on Switch2:

```
configure terminal
vlan 10
 name Administration
vlan 20
 name IT
vlan 30
 name Accounts
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 30
end
write memory
```

## Verification

`show vlan brief` now lists VLAN 10 on Fa0/1, VLAN 20 on Fa0/2 and VLAN 30 on Fa0/3. The trunk shows `10,20,30` as allowed and active.

![After fix](../screenshots/03b-switch2-after-fix.png)

After the fix, PC2 reached its gateway and PC1 reached PC2 with 0% loss.

## Lesson

Create VLANs on every switch. Use `show vlan brief` and `show interfaces trunk` first when devices in the same VLAN cannot talk.

# Lab 04: Create multiple VLANs

**Tool:** Cisco Packet Tracer · **Time:** 25 minutes · **Ladder level:** 4 (Segmentation, broadcast domains) · **Topic:** 3 (Sessions 4, 5 and 7)

## Baseline
1. Two switches (SW1, SW2) joined by one cable. Two PCs on each switch.
2. VLAN 10 on SW1 port Fa0/1 and SW2 port Fa0/1 (PC10-A, PC10-B). VLAN 20 on Fa0/2 on each (PC20-A, PC20-B).
3. Addresses: VLAN 10 uses 192.168.10.0/24, VLAN 20 uses 192.168.20.0/24.

```
vlan 10
 name Users
vlan 20
 name Engineering
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
```

## Step 1: one switch
On SW1 ping PC10-A to the other PC on SW1 in VLAN 20: it fails (different VLANs). The same-VLAN ping across switches fails until the trunk exists.

## Step 2: add the trunk
```
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```
Configure the same on SW2. Ping VLAN 10 across the trunk and VLAN 20 across the trunk: both succeed.

## Controlled failures
1. Remove VLAN 20 from the allowed list on one side (`switchport trunk allowed vlan 10`). Test VLAN 10 and VLAN 20.
2. Move PC10-A's port to VLAN 20 and ping PC10-B.
3. Set different native VLANs on the two ends and watch the console messages.

## Expected observations
- Different VLANs cannot talk at Layer 2, even on one switch.
- A trunk carries only the VLANs on its allowed list at both ends.
- Wrong VLAN on a port isolates the device from its normal peers.

## Verification
- `show vlan brief`, `show interfaces trunk`, `show interfaces status`, `show mac address-table`, `ping`.

## Discussion
Why can the VLANs not talk to each other, even though they share the switch? What would be needed to let them communicate? (Topic 4: inter-VLAN routing.)

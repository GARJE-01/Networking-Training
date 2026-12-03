# Lab 03: Configure a switch

**Tool:** Cisco Packet Tracer · **Time:** 20 minutes · **Ladder level:** 3 (Layer 2 communication) · **Topic:** 3 (Sessions 2, 3 and 7)

## Baseline
1. One switch, PC1 and PC2 connected with straight-through cables.
2. PC1 192.168.1.10/24 and PC2 192.168.1.20/24 (no gateway needed).
3. From PC1: `ping 192.168.1.20`. It should succeed.

## Observe
1. On the switch run `show mac address-table`. Note both MAC addresses and their ports.
2. On PC1 run `arp -a`. Find PC2's MAC address.
3. Compare the MACs on the PCs (`ipconfig /all`) with the switch table.

## Controlled failures
1. Change PC2's address to 192.168.2.20/24 and ping again. Record the result and why.
2. Restore the address and unplug PC2. Run `show mac address-table` after a minute. Note what happens.
3. Shut the switch port of PC1 (`interface fastEthernet 0/1`, `shutdown`) and ping.

## Expected observations
- The MAC table fills as soon as traffic flows; entries are learned from source addresses.
- Different subnets stop direct communication even though the link is up.
- A shut port gives no link light and no ping.

## Verification
- `show mac address-table`, `show interfaces status`, `arp -a`, `ping`.

## Discussion
Which address did the switch learn from? Which address does ARP map? Why did the ping fail with the wrong subnet although the cable and switch were fine?

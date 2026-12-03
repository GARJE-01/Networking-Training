# Lab 02: Configure IP addressing

**Tool:** Cisco Packet Tracer · **Time:** 15 minutes · **Topic:** 1 (Session 7)

## Baseline
Using the Lab 01 topology:

| PC | IP address | Mask |
|---|---|---|
| PC1 | 10.10.10.25 | 255.255.255.0 |
| PC2 | 10.10.10.40 | 255.255.255.0 |

From PC1 command prompt: `ipconfig` then `ping 10.10.10.40`.

## Expected observation
Replies from 10.10.10.40 (first ping may time out while ARP resolves).

## Controlled failure
Change PC2 to `10.10.20.40/24` and ping again from PC1.

## Expected observation
The ping fails: different networks and no gateway or router between them.

## Verification
`ipconfig` on both PCs; `arp -a` on PC1 shows the MAC of PC2 only in the working case.

## Discussion
Why is a router (or Layer 3 device) needed for different subnets? How does the mask decide local versus remote?

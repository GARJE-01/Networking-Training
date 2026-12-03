# Lab 01: Connect two endpoints

**Tool:** Cisco Packet Tracer · **Time:** 10 minutes · **Topic:** 1 (Session 7)

## Baseline
1. Add two PCs (PC1, PC2).
2. Connect them with a **copper cross-over cable** (Packet Tracer requires a cross-over cable for PC-to-PC).
3. Wait for the link lights to turn green.

## Expected observation
Link is up on both ends, but no communication is possible yet because neither PC has an IP address.

## Controlled failure
Remove the cable (or use a straight-through cable between two PCs). Observe the red or amber link lights.

## Verification
- Link lights green on both PCs.
- Adapter status shows connected.

## Discussion
Which layer did we just prove? (Layer 1, physical.) What is still missing before they can talk? (Layer 3 addressing.)

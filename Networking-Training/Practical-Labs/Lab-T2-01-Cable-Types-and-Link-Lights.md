# Lab T2-1: Cable types and link lights

**Tool:** Cisco Packet Tracer · **Time:** 15 minutes · **Topic:** 2 (Session 3 and 7)

## Baseline
1. Add two PCs and one switch.
2. Connect PC1 to the switch with a **straight-through** cable and PC2 to the switch with a **straight-through** cable.
3. Wait for the link lights to turn green.

## Expected observation
Both links go green (the switch ports show up). Straight-through is correct for unlike devices (PC to switch).

## Controlled failures
1. Replace PC1's cable with a **crossover** cable. Observe the light (in Packet Tracer, many switch ports auto-detect, so note what you see).
2. Connect PC1 directly to PC2 with a **straight-through** cable. Observe the red lights.
3. Replace it with a **crossover** cable. Observe green lights.
4. Disconnect one end of a cable and note the light state at both ends.

## Verification
- Link lights green on both ends for working links.
- Table of cable type against result completed by the group.

## Discussion
Which cable type connects unlike devices? Why do modern ports mostly not care (auto-MDIX)? Which layer did we just prove? (Layer 1.)

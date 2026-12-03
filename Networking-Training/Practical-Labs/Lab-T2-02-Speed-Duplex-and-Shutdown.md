# Lab T2-2: Speed, duplex and shutdown

**Tool:** Cisco Packet Tracer (or lab switch) · **Time:** 20 minutes · **Topic:** 2 (Session 2 and 7)

## Baseline
1. One switch, one PC connected to FastEthernet0/1.
2. On the switch, check the port: `show interfaces status`. Note speed and duplex (auto).

## Controlled failures
1. Fix the switch port speed and duplex:
```
interface fastEthernet 0/1
 speed 100
 duplex full
```
2. Run `show interfaces status` again. Note the changed speed and duplex.
3. Set the PC's NIC to a different speed or duplex setting and observe the link light.
4. Restore auto on both ends: `speed auto` and `duplex auto`.
5. Shut the port down and bring it back:
```
interface fastEthernet 0/1
 shutdown
 no shutdown
```
Observe the link light and the status each time with `show interfaces status`.

## Expected observations
- Matching fixed settings work; a mismatch can bring the link down or reduce performance.
- `shutdown` shows administratively down; `no shutdown` restores the link.

## Verification
- `show interfaces status` shows connected, the expected speed and duplex after restoring auto.

## Discussion
Why is leaving both ends on auto the safest option? Which counters would reveal a duplex mismatch on a real link (late collisions, CRC errors)?

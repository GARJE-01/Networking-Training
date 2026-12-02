# Session 7: Physical Troubleshooting in Action

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Physical Troubleshooting in Action

[~1 min] The last session of Topic 2 puts everything into practice. We use a repeatable method, read LEDs and interface counters, work through four classic faults, run two labs, and learn when and how to escalate. This session ends the topic with a recap.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 7 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Scenario: a PC at Office A has no connectivity

[~3 min] Present the ticket: 'My PC cannot reach anything.' Ask the group where they would start. The answer should be at the bottom: is the link up? The user's PC connects to an access switch in the reference network. Before touching any configuration, we check the physical path: PC NIC, patch cord, wall outlet, horizontal cable, patch panel, patch cord, switch port. Each hop is something we can look at, test or swap. Hold that picture while we build the method.

## Slide 5: A six-step Layer 1 method

[~4 min] Scope: who is affected: one user, one switch, one floor, everyone? That tells you the likely fault location: one user means the user's path; many users means a shared device. Look: LEDs on the NIC and the port, cable damage, unplugged. Test or swap: known-good cable, known-good port, another PC on the same cable. Read: interface status, speed, duplex, counters. Measure: cable tester or light meter when you need proof. Fix, verify and document: fix one thing, confirm with the user, record what you found.

## Slide 6: The language of LEDs

[~2 min] LED colours differ by vendor, so always confirm with the product manual. Generally green steady is a good link, blinking is activity, amber or orange is a warning or lower speed, and off means no link. On switches, a mode button can switch the LED meaning between status, speed, duplex and PoE. Do not rely on LEDs alone: they say nothing about errors.

## Slide 7: Interface counters decoded

[~4 min] Counters tell you what really happens on the wire. CRC or FCS errors: frames arrived damaged: classic bad cable, EMI, or duplex mismatch. Input errors: the total of receive-side errors. Runts: frames shorter than 64 bytes, often from collisions. Giants: oversized frames, often a configuration mismatch. Collisions and late collisions: duplex problem, or a cable too long on half-duplex. Output drops: congestion, not cable. Interface resets or link flaps: the link keeps dropping. Key habit: clear the counters, then check again after a few minutes: if the numbers keep rising, the fault is live.

## Slide 8: Reading show interfaces (illustrative)

[~4 min] This is an example of Cisco-style output, simplified and illustrative. Line one: the interface is up and the line protocol is up, so Layers 1 and 2 are fine. Duplex and speed: Full-duplex, 100 Mb/s on a port that should be 1 Gb/s: a clue to damaged pairs or a poor cable. Input errors and CRC: 4,892 CRC errors: damaged frames. Check whether it grows. Late collision on a full-duplex port: a duplex mismatch signal. Output drops zero: no congestion. Conclusion: replace the cable and verify the speed returns to 1000 Mb/s and the counters stop rising.

## Slide 9: Interface states

[~3 min] Cisco shows two states: the line status (Layer 1) and the line protocol (Layer 2). Up and up: working. Up and down: the physical link is there but Layer 2 is not working, often a keepalive or encapsulation mismatch. Down and down: no physical link: cable, power or far end. Administratively down: someone shut the port: use no shutdown. Err-disabled: the switch shut the port itself because of a violation, such as a security or loop protection feature: find the cause before re-enabling. Teach: do not just re-enable err-disabled, ask why.

## Slide 10: Four classic faults

[~5 min] Four stories to discuss. 1: Duplex mismatch: link up, ping works, file transfers crawl, late collisions on one end and CRC on the other. Fix: set both auto. 2: Dirty fibre: link flaps once a day; Rx power is -18 dBm against a sensitivity of -14 dBm; clean the connector, power returns to -9 dBm. 3: PoE budget exceeded: a new access point will not power up after a second one is added; the budget is spent; reduce load or change switch. 4: 100 Mbps from damaged pairs: PC negotiates only 100 Mbps on a Gig port; a wiremap shows an open on pair 4; re-terminate. Ask each time: what would you check first?

## Slide 11: Controlled-fault exercises

[~3 min] If a lab environment is available, inject one fault at a time and have the group diagnose it using the method. Because the evidence for each fault differs, participants practise reading, not guessing. Keep a note of the time to diagnose to track improvement. Use a spare switch or a simulator, not production.

## Slide 12: Topic 2 labs

[~3 min] Two labs ship with this topic in the Practical-Labs folder. Lab T2-1: in Cisco Packet Tracer, connect devices with the right cable types (straight-through for PC to switch, crossover for like devices) and watch the link lights turn green or red. Lab T2-2: on a switch, set a port to speed 100 and duplex full, check with show interfaces status, then shutdown and no shutdown to see link state change. Each lab has objectives, steps and a self-check list. Suggest running them in pairs.

## Slide 13: When to escalate, and with what

[~3 min] Escalate when the fault is outside your reach or your permission: carrier circuit, building cabling contractor, or hardware replacement. A good escalation has evidence: what is affected, when it started, what you checked, what you changed, and the readings (LED state, counters, light levels, test reports). 'It doesn't work' wastes time; 'Gi1/0/24 down since 09:10, cable tested OK, swapped port, ISP side light level -26 dBm' gets action.

## Slide 14: What we covered in Topic 2

[~3 min] Quick walk through all seven sessions: one idea each. Ask the group to say one thing they will now check differently. The artefacts from this topic: seven decks, speaker notes, a knowledge check and two labs. Next Saturday: Topic 3, Ethernet and Switching, builds directly on the interfaces and cables we just covered.

## Slide 15: Session 7 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) Scope: how many users or devices are affected.
2) Rising CRC errors (damaged frames): bad cable, EMI or duplex mismatch.
3) down / down: no physical link.
4) Late collisions and CRC errors with slow transfers while the link stays up.
5) What is affected, when it started, what you checked and changed, and your readings or test results.

## Slide 17: Next Saturday: Topic 3, Ethernet and Switching

[~1 min] This is the final session of Topic 2. Next Saturday we begin Topic 3, Ethernet and Switching: frames, MAC addresses, switching, VLANs and loop prevention. Thank everyone for presenting.

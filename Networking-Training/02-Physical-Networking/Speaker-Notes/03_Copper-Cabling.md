# Session 3: Copper Cabling

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Copper Cabling

[~1 min] Copper twisted pair is the cable you will touch most often. Today: how it is built, which category to choose, the T568 pinouts, the 100 m rule, PoE, and how copper faults are found.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 3 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Inside a twisted pair cable

[~3 min] An Ethernet cable has eight wires arranged as four pairs. Each pair is twisted: the twisting makes the two wires pick up the same interference, so the receiver can cancel it out, and reduces crosstalk between pairs. Colours are standard: orange, green, blue and brown pairs, each with a solid and a white-striped wire. Cat5e and above use all four pairs for gigabit; 10/100 Mbps use only two.

## Slide 5: Cable categories

[~4 min] Category defines the bandwidth the cable is tested for. Cat5e: 1 Gbps, 100 MHz, the minimum we install today. Cat6: 1 Gbps at 100 m, and 10 Gbps only up to about 55 m. Cat6a: 10 Gbps at the full 100 m, with 500 MHz, thicker and often shielded. Cat7 and Cat8 are shielded and less common in offices: Cat8 gives 25 or 40 Gbps but only to 30 m, suited to data-centre switch-to-server links. Rule of thumb: buy the category your cabling will need for its whole life, since pulling cable is the expensive part. Check the printed marking on the jacket.

## Slide 6: UTP or shielded?

[~2 min] UTP is unshielded twisted pair: cheaper, thinner, easier to terminate, and fine for most offices. Shielded cable (STP, FTP, S/FTP) adds foil or braid to resist interference but only works properly if the shield is grounded end to end, with shielded connectors and patch panels. A badly grounded shield can make things worse. Choose shielded where there is heavy electrical noise, such as near motors or lift shafts, or where the standard demands it, such as Cat6a.

## Slide 7: T568B pinout

[~4 min] Look at the RJ-45 plug with the clip facing away from you and pins on top, pin 1 on the left. T568B order: 1 white-orange, 2 orange, 3 white-green, 4 blue, 5 white-blue, 6 green, 7 white-brown, 8 brown. T568A swaps the orange and green pairs. Both work; what matters is that both ends use the same standard so the cable is straight-through. Pins 1,2,3,6 carry the 10/100 Mbps signals; gigabit uses all eight. A common mistake is a 'split pair' which pairs wires by colour order rather than by twisted pair, producing crosstalk errors that link lights will not reveal.

## Slide 8: Straight-through, crossover and rollover

[~3 min] Straight-through: same standard both ends. Connects unlike devices, such as PC to switch. Crossover: A at one end and B at the other, swapping transmit and receive pairs. Needed for like-to-like connections on old hardware. Today almost all ports support auto-MDIX, which detects and corrects the pairing, so a straight cable works nearly everywhere. Rollover (console) cable reverses all eight wires and connects a laptop to a switch's console port; many newer devices use USB-C console instead. Mention that these appear in certification exams even when daily use is mostly straight-through.

## Slide 9: The 100 metre rule

[~3 min] The Ethernet standard allows 100 m from switch port to end-device port. In structured cabling that is split: up to 90 m of solid cable in the walls (the permanent link) plus up to 10 m of flexible patch cords at both ends combined. Patch cords are stranded cable and lose more signal, so they are limited. Never extend a run by joining cables with a coupler and expect it to pass tests. Beyond 100 m, use a switch (for example in another closet) or fibre.

## Slide 10: Power over Ethernet (PoE)

[~4 min] PoE sends DC power over the same cable that carries data, so phones, cameras and access points need no separate power adapter. Standards: 802.3af (PoE) delivers 15.4 W from the switch, about 12.95 W at the device. 802.3at (PoE+) 30 W. 802.3bt Type 3 60 W and Type 4 90 W. Important: a switch has a total PoE budget, for example 370 W, shared by all ports. Plug in too many devices and some will not power up. We calculate a budget in Session 6.

## Slide 11: Installing copper well

[~3 min] Most copper faults are installation faults. Respect the bend radius, roughly four times the cable diameter; kinks change the twist and damage performance. Keep untwisted length at the connector as short as possible, under about 13 mm. Do not pull cable hard: stretching the pairs ruins it. Keep data cable away from mains power: cross at right angles, and separate in trays. Label both ends. Test every run after installing, and keep the report.

## Slide 12: Copper in our reference network

[~3 min] In the reference design the user-facing layer is copper: PCs, phones and access points plug into access switches. Because Wi-Fi 6 access points need 2.5 or 5 Gbps and PoE+, Cat6a or at least Cat6 is a sensible choice for ceiling runs. Server connections in a rack can be short patch cords or direct-attach copper. As before, the diagram does not state the cable type, so this is a typical-design discussion.

## Slide 13: Common copper faults

[~3 min] A wiremap test checks each of the eight conductors. Open: a wire is broken or not punched down. Short: two wires touch. Reversed: the wires of a pair are swapped. Crossed: pins are connected to the wrong pins. Split pair: pins are connected correctly, but the wrong wires form a pair, so a basic continuity tester passes it but performance fails. Too long: over 100 m. Each fault points to re-termination or replacement.

## Slide 14: Testing a copper link

[~3 min] There are three levels of testing. A simple tester or continuity tester shows if wires connect, good for quick checks but blind to split pairs. A cable certifier tests to a standard, such as Cat6, and produces a pass/fail report with length, attenuation and crosstalk: that is what you give a customer. A TDR (time-domain reflectometer) function, built into many testers and some switches, measures the distance to a fault. In software, the interface counters tell you if the cable is delivering errors in real use.

## Slide 15: Session 3 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) Four twisted pairs (eight wires); twisting cancels interference and reduces crosstalk.
2) Cat6a.
3) 90 m permanent link plus up to 10 m of patch cords.
4) 30 W (802.3at, PoE+).
5) A split pair: pins are right, but the wires are not paired correctly; it passes basic continuity tests.

## Slide 17: Next: Session 4, Fibre Optic Cabling

[~30 s] Hand over to Session 4: fibre optic cabling, for longer distances and higher speeds.

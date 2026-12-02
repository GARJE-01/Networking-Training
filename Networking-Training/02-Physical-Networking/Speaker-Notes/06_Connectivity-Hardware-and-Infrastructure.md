# Session 6: Connectivity Hardware & Infrastructure

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Connectivity Hardware & Infrastructure

[~1 min] Cables do not float in mid-air: they run through a planned physical infrastructure. Today: structured cabling subsystems, closets and racks, connectivity hardware, port roles, a PoE budget calculation, power and cooling, and labelling. This is the session that makes the earlier media sessions concrete.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 6 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Structured cabling: six subsystems

[~4 min] Structured cabling is a standard way to organise a building's cabling in six parts. Entrance facility: where the provider's service enters, with the demarcation point. Equipment room (MDF, main distribution frame): core switches and servers. Backbone cabling: links between the main room and the floor closets, usually fibre. Telecommunications room (IDF, intermediate distribution frame): the floor closet with access switches. Horizontal cabling: from the closet to each outlet, up to 90 m of copper. Work area: the outlet and patch cord to the device. Each part has its own limits and tests.

## Slide 5: MDF and IDF: how a building is wired

[~3 min] Picture a building. The MDF holds the heart of the network: core switches, the firewall, and servers. From it, backbone fibre runs up risers to an IDF on each floor. In each IDF, access switches connect to patch panels, and horizontal copper runs to wall outlets. This star topology means a failure on one floor does not affect another, and each IDF can be served by two backbone links for redundancy. Map this to the 3-tier design: MDF is core and distribution, IDF is access.

## Slide 6: Inside a 19-inch rack

[~3 min] Network equipment is mounted in standard 19-inch racks. Height is measured in rack units: 1U is 44.45 mm (1.75 inches). A typical rack is 42U. Good practice from top to bottom: patch panel, cable manager, switch, cable manager, and so on, so that patch cords are short and tidy; heavy items such as UPS at the bottom. Leave airflow clear: most switches pull air front to back or side to side, so check the direction and do not block it. Blanking panels fill gaps and keep hot and cold air apart.

## Slide 7: Connectivity hardware

[~3 min] The passive parts. A patch panel is a bank of ports where permanent horizontal cables end, so that you connect to the switch with short, replaceable patch cords rather than moving the permanent cable. Keystone jacks are the individual connectors. A wall outlet is the user end. Cable managers keep cords tidy and bend radius safe. Fibre has a similar part, the fibre enclosure or ODF, where trunk fibres are terminated and spliced. Media converters connect different media, such as copper to fibre. Replace patch cords, never disturb the permanent cabling.

## Slide 8: Switch port roles

[~3 min] Not all ports are the same. Access ports connect to end devices, usually copper. PoE ports are access ports that supply power. Uplink ports are higher speed, often SFP+ fibre, connecting up to distribution. Core interconnect ports link redundant pairs of switches. The console port is out-of-band management. Firewall interfaces are inside, outside and VPN-facing. In the reference design, each access switch has two uplinks to different distribution switches for redundancy: if you pull one cable, the network should survive. We study the protocols that make this safe in Topic 3.

## Slide 9: Worked PoE budget (illustrative)

[~4 min] Example: an access switch has a total PoE budget of 370 W. We plan to connect 6 access points at 30 W each: 180 W. 8 IP phones at 15.4 W: 123.2 W. 2 cameras at 30 W: 60 W. Total 363.2 W. The budget is 370 W so the margin is only 6.8 W: one more device and some ports will not power up. Note that switches allocate by class, not actual use: a device that is allocated 30 W reserves 30 W even if it draws 10 W. Fix: a bigger-budget switch, a second switch, or mid-span injectors. All numbers are illustrative: check your switch datasheet and show power inline.

## Slide 10: Power, cooling and protection

[~3 min] Network gear needs clean, continuous power and cooling. A UPS (uninterruptible power supply) bridges short outages and gives time to shut down cleanly or switch to a generator. Critical devices have dual power supplies on separate circuits. Rooms need cooling: typical recommended inlet temperature 18 to 27 degrees Celsius. Heat shortens equipment life and causes random crashes. Keep humidity moderate. Earthing and surge protection guard against faults. Closets are not storerooms: keep them locked and clear.

## Slide 11: Labelling and documentation

[~3 min] Good labels cut troubleshooting time. Label both ends of every cable, the patch panel ports, the outlets and the switch ports, using a consistent scheme. Example: A-IDF1-PP1-24 means building A, closet IDF1, patch panel 1, port 24, and the outlet plate shows the same code. Keep a record, such as a spreadsheet or a diagram, matching ports to rooms, VLANs and devices. Labels should be printed and durable, not handwritten on tape. Update the record every time something changes: stale documentation is worse than none.

## Slide 12: Infrastructure in our reference network

[~3 min] Map the diagram to the building. Each office has the 3-tier design: access switches in IDFs, distribution and core switches and the firewall in the MDF, or in a single room for a small branch. Servers sit in the MDF racks. The firewall connects the office to the provider through the entrance facility. A branch office like Office B may have a single closet that is both MDF and IDF. Redundant links between tiers need diverse cable paths where possible, so one cut does not remove both.

## Slide 13: Infrastructure problems

[~3 min] Many physical faults live in the infrastructure, not the cable. Wrong patch cord in the panel: user's port is not patched. Patch cord pulled out or damaged while moving gear. PoE budget exceeded: new devices will not power on. Overheating: random reboots and crashes. Power outage with no UPS. Unlabelled cables: long troubleshooting. Prevention is cheap: tidy racks, good labels and checks.

## Slide 14: Physical site-check routine

[~2 min] A routine you can run at any closet visit. Power: is the UPS healthy, any alarms? Environment: temperature, dust, airflow clear? Cabling: tidy, no strain, labels present? Ports: look for unusual LEDs and amber lights. Records: does the documentation match what you see? Fix small things at once and note anything that needs a change request.

## Slide 15: Session 6 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) MDF: main distribution frame (core and servers); IDF: floor closets with access switches.
2) 44.45 mm (1.75 inches).
3) 363.2 W out of 370 W; margin 6.8 W.
4) So you can change connections with short patch cords without disturbing permanent cabling.
5) Both ends of every cable, plus patch panel, outlet and switch ports.

## Slide 17: Next: Session 7, Physical Troubleshooting in Action

[~30 s] Hand over to Session 7, the final session of Topic 2: putting everything into practice with physical troubleshooting.

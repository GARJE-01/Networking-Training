# Topic 2 – Knowledge Check and Answer Key

Each session ends with a five-question check. Presenters read the questions aloud; the answers below are for the presenter and reviewers.


## Session 1: The Physical Layer Explained

**Q1. What kind of signal does each medium use: copper, fibre, wireless?**  
_Answer:_ Copper: electrical voltage; fibre: light; wireless: radio waves.

**Q2. What is the difference between half- and full-duplex?**  
_Answer:_ Half-duplex: both directions but taking turns; full-duplex: both directions at the same time.

**Q3. Which impairment is signal leaking between neighbouring pairs?**  
_Answer:_ Crosstalk.

**Q4. Which standards body defines the Ethernet physical layer?**  
_Answer:_ IEEE 802.3.

**Q5. Link is up but CRC errors keep rising. Name two physical causes.**  
_Answer:_ Poor signal quality: a cable that is too long or damaged, bad termination, electrical noise, or a duplex mismatch.


## Session 2: NICs & Ethernet Interfaces

**Q1. Name the main parts of a NIC.**  
_Answer:_ Port, MAC and PHY electronics, MAC address, and a driver.

**Q2. What does 10GBASE-T mean?**  
_Answer:_ 10 Gbps over twisted-pair copper (needs Cat6a for 100 m).

**Q3. What do two ends agree on during auto-negotiation?**  
_Answer:_ The best speed and duplex both ends support.

**Q4. Which symptoms suggest a duplex mismatch?**  
_Answer:_ Late collisions, CRC errors, slow transfers while the link stays up.

**Q5. Which Cisco command shows port speed and duplex per port?**  
_Answer:_ show interfaces status (or show interfaces).


## Session 3: Copper Cabling

**Q1. How many pairs are in Ethernet cable, and why are they twisted?**  
_Answer:_ Four twisted pairs (eight wires); twisting cancels interference and reduces crosstalk.

**Q2. Which category gives 10 Gbps for a full 100 m?**  
_Answer:_ Cat6a.

**Q3. How is the 100 m limit split in structured cabling?**  
_Answer:_ 90 m permanent link plus up to 10 m of patch cords.

**Q4. How much power does 802.3at (PoE+) deliver?**  
_Answer:_ 30 W (802.3at, PoE+).

**Q5. What is a split pair and why do basic testers miss it?**  
_Answer:_ A split pair: pins are right, but the wires are not paired correctly; it passes basic continuity tests.


## Session 4: Fibre Optic Cabling

**Q1. What keeps light inside the fibre core?**  
_Answer:_ Total internal reflection in the core.

**Q2. Which fibre type suits a 10 km link?**  
_Answer:_ Single-mode (9 µm core, 1310/1550 nm).

**Q3. Which small connector is on most SFP modules?**  
_Answer:_ LC.

**Q4. Tx is -3 dBm and total loss is 5.7 dB: what is the received power?**  
_Answer:_ -3 dBm minus 5.7 dB = -8.7 dBm; margin 5.3 dB over a -14 dBm sensitivity.

**Q5. Name the most common cause of fibre problems.**  
_Answer:_ Dirty connector (also bends or wrong optics).


## Session 5: Wireless Fundamentals

**Q1. Why is Wi-Fi speed shared among users?**  
_Answer:_ Because the air is shared: devices take turns (half-duplex) and share the speed.

**Q2. Which three 2.4 GHz channels do not overlap?**  
_Answer:_ Channels 1, 6 and 11.

**Q3. Which bands trade range for speed and capacity?**  
_Answer:_ 5 GHz or 6 GHz (higher speed, but shorter range).

**Q4. What RSSI is the usual target for voice and video?**  
_Answer:_ About -67 dBm.

**Q5. An AP stops working for everyone: what wired things do you check?**  
_Answer:_ Check the AP's cable, PoE power and VLAN; also check DHCP.


## Session 6: Connectivity Hardware & Infrastructure

**Q1. What is the difference between an MDF and an IDF?**  
_Answer:_ MDF: main distribution frame (core and servers); IDF: floor closets with access switches.

**Q2. How tall is 1U?**  
_Answer:_ 44.45 mm (1.75 inches).

**Q3. 6 APs at 30 W, 8 phones at 15.4 W, 2 cameras at 30 W: total PoE?**  
_Answer:_ 363.2 W out of 370 W; margin 6.8 W.

**Q4. Why use a patch panel instead of plugging straight into the switch?**  
_Answer:_ So you can change connections with short patch cords without disturbing permanent cabling.

**Q5. Which items should be labelled?**  
_Answer:_ Both ends of every cable, plus patch panel, outlet and switch ports.


## Session 7: Physical Troubleshooting in Action

**Q1. What is the first step in the Layer 1 method?**  
_Answer:_ Scope: how many users or devices are affected.

**Q2. What do rising CRC errors suggest?**  
_Answer:_ Rising CRC errors (damaged frames): bad cable, EMI or duplex mismatch.

**Q3. What does down / down mean?**  
_Answer:_ down / down: no physical link.

**Q4. Which symptoms suggest a duplex mismatch?**  
_Answer:_ Late collisions and CRC errors with slow transfers while the link stays up.

**Q5. What evidence should an escalation include?**  
_Answer:_ What is affected, when it started, what you checked and changed, and your readings or test results.

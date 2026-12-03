# Session 1: The Physical Layer Explained

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: The Physical Layer Explained

[~1 min] Welcome to Topic 2. In Topic 1 we saw the whole picture. Now we go to the very bottom: Layer 1, the physical layer. Every network problem we ever troubleshoot eventually rests on this layer working, so today sets the vocabulary for the whole topic: signals, media, duplex, what degrades a signal, and who writes the standards.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 1 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: What does the physical layer do?

[~3 min] Layer 1 has one job: carry raw bits between two devices over a medium. It defines the physical things: connectors, pin layouts, cable types, voltage levels, light wavelengths, radio frequencies, and the timing that tells the receiver when each bit starts. Importantly, Layer 1 is blind: it does not know about MAC addresses, IP addresses or applications. That is why a Layer 1 fault looks the same no matter what traffic is on the link. Ask: if a cable is cut, does the switch's VLAN configuration matter? (No.)

## Slide 5: From bits to signals

[~4 min] The same bit pattern, 1 0 1 1 0 1 0 0, is carried differently on each medium. On copper, bits become voltage levels: high for one, low for zero (real Ethernet uses cleverer encodings such as PAM-5 for 1000BASE-T, but the idea is the same). On fibre, bits become light: bright for one, dark for zero. On wireless, a radio wave called a carrier is modulated: here by changing its strength. Real Wi-Fi changes amplitude, phase and frequency together. The receiver reverses the process. What matters: whatever the medium, the same bits go in and come out.

## Slide 6: Simplex, half-duplex and full-duplex

[~3 min] Duplex describes who can talk when. Simplex: one direction only, such as a TV broadcast. Half-duplex: both directions but taking turns, like a walkie-talkie: old hubs and Wi-Fi work this way. Full-duplex: both directions at the same time, like a telephone call. Switched Ethernet over twisted pair or fibre is full-duplex, which is why collisions no longer exist on modern wired links. A duplex mismatch (one end half, one end full) is a classic cause of slow links, which we meet again in Session 2.

## Slide 7: What degrades a signal

[~4 min] These six words appear in every cable report. Attenuation: the signal gets weaker with distance, which is why Ethernet over copper has a 100 m limit. Noise or EMI: electrical interference from motors, fluorescent lights or power cables corrupts bits. Crosstalk: a signal leaks from one pair to its neighbour, worse when pairs are untwisted at the connector. Reflection: a signal bounces back when the cable impedance changes, for example at a bad connector. Dispersion affects fibre: light pulses spread out and blur together over distance. Wireless has interference from other radios on the same band. Each has a different remedy, so identifying the type of impairment tells you what to fix.

## Slide 8: Choosing a medium: the trade-offs

[~3 min] This is the 'which cable?' cheat sheet that we will refine in Sessions 3 to 5. Copper is cheap and good to 100 m. Shielded copper resists noise better. Multimode fibre suits runs inside a building. Single-mode fibre goes kilometres. Wi-Fi gives mobility but shares the air. Figures are typical, not guarantees. Ask: which medium would you use between two buildings 400 m apart? (Fibre, as it is immune to electrical noise and exceeds copper's 100 m.)

## Slide 9: Who writes the physical standards

[~2 min] Physical-layer interoperability comes from standards. IEEE 802.3 defines the Ethernet physical layer and names such as 1000BASE-T. IEEE 802.11 defines Wi-Fi. TIA and ISO/IEC define the cabling itself: categories, connectors, labelling. ITU-T covers fibre and telecom. Regulators such as the FCC, ETSI or India's WPC control which radio frequencies we may use and at what power, which is why Wi-Fi channel lists differ by country. When a vendor says a product is 'standards-compliant', these are the documents behind it.

## Slide 10: Physical links in our reference network

[~3 min] Every line in this diagram is a physical link. Users and servers connect to access switches over copper. Access, distribution and core switches connect with copper or fibre uplinks: fibre is typical for aggregation links. The firewall connects to the provider's hand-off. Wi-Fi clients connect over radio to the access points, which are cabled to access switches. Note that the diagram itself does not specify media, so these are typical design choices that the architecture owner can confirm. Over the next six sessions we examine each of these link types.

## Slide 11: Physical-layer symptoms

[~2 min] Learn to recognise the Layer 1 'fingerprints'. No link light: nothing is connected electrically or optically. Flapping: the link keeps going up and down, typically a loose connector or failing optic. Link up but slow with errors: signal quality is poor. A link negotiated at 100 Mbps instead of 1 Gbps almost always means damaged pairs in a copper cable. Wireless drops depend on distance, walls and interference. Each points you at what to check first.

## Slide 12: Layer 1 check routine

[~2 min] A five-step routine you can run on any physical fault. Look at the LEDs and the cable. Feel: is it seated, is there power? Swap in a known-good cable, port or device to isolate the part. Read the interface status and counters in software. Measure with a tester or light meter when you need proof. The callout is the principle: change one part at a time, so you know which one fixed it. Session 7 puts this routine to work.

## Slide 13: Session 1 in five lines

[~1 min] Recap and questions.

## Slide 14: Quick check: can you answer these?

ANSWERS:
1) Copper: electrical voltage; fibre: light; wireless: radio waves.
2) Half-duplex: both directions but taking turns; full-duplex: both directions at the same time.
3) Crosstalk.
4) IEEE 802.3.
5) Poor signal quality: a cable that is too long or damaged, bad termination, electrical noise, or a duplex mismatch.

## Slide 15: Next: Session 2, NICs & Ethernet Interfaces

[~30 s] Hand over to Session 2. We know what Layer 1 carries; the next presenter shows the device that puts signals on the wire: the network interface card, and how Ethernet standards are named.

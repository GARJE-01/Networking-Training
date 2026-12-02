# Session 4: Fibre Optic Cabling

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Fibre Optic Cabling

[~1 min] Fibre carries data as light. It goes further and faster than copper and is immune to electrical noise. Today: how it works, single-mode versus multimode, connectors and transceivers, a simple link-budget calculation, handling, and troubleshooting.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 4 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: How light travels in a fibre

[~4 min] A fibre has a glass core, surrounded by cladding of slightly different glass, and a plastic coating for protection. Light entering the core hits the boundary with the cladding at a shallow angle and is reflected back in, over and over: total internal reflection. So the light follows the fibre even around gentle bends. Because the signal is light, there is no electrical interference and nothing to short out. Fibre is also thin and light. The price: more delicate, and needs optics at each end.

## Slide 5: Single-mode vs multimode

[~4 min] Multimode fibre has a wider core, 50 or 62.5 micrometres, allowing many light paths (modes). It uses cheap short-wavelength light, 850 nm, and works up to a few hundred metres at 10 Gbps. The different paths arrive at slightly different times, which blurs the signal: this is modal dispersion and limits distance. Single-mode fibre has a core of only 9 micrometres, so light travels one path, at 1310 or 1550 nm. It reaches 10 km, 40 km or much more, with more expensive lasers. Rule: inside the building, multimode; between buildings or sites, single-mode. Never mix the two without a plan: a multimode fibre cannot carry a single-mode link properly.

## Slide 6: Fibre types and jacket colours

[~3 min] Types are standardised: OM1 to OM5 for multimode, OS1 and OS2 for single-mode. The jacket colour is a quick clue but not a guarantee, so check the printed marking. OM1 (62.5 µm, orange) is legacy. OM2 is 50 µm orange. OM3 and OM4 are aqua and laser-optimised, standard for 10 Gbps and above. OM5 is lime green, built for wavelength multiplexing. OS2 single-mode is yellow. Distances shown are for 10GBASE-SR and 10GBASE-LR respectively: figures change with speed.

## Slide 7: Fibre connectors

[~3 min] LC is the small connector that dominates today, used on SFP modules. SC is the larger push-pull connector, still common on patch panels and carrier gear. ST is an older bayonet type. MPO or MTP holds 12 or 24 fibres in one connector, used for 40 and 100 Gbps parallel optics and high-density trunks. Polish matters: UPC (blue) and APC (green, angled) are not interchangeable: mating them damages both and loses light. Always match colours.

## Slide 8: Transceivers: the optics in the port

[~3 min] Switches use pluggable modules, so the same port can take copper, multimode or single-mode optics. SFP is 1 Gbps. SFP+ is 10 Gbps, the same size. SFP28 is 25 Gbps. QSFP+ is 40 and QSFP28 is 100 Gbps, four lanes. Rules to remember: both ends must use the same standard and the same wavelength; check vendor compatibility, as some switches reject third-party modules; and read the module's label for its type, wavelength and reach. Direct-attach cables (DAC) are modules with a fixed copper cable for short links inside a rack.

## Slide 9: Transmit goes to receive

[~2 min] A fibre link uses two strands: one carries light in each direction. The transmitter (Tx) at one end must connect to the receiver (Rx) at the other, so the pair is crossed over somewhere along the path. If the polarity is wrong, there is no link even though everything is clean. Easy fix: swap the two connectors at one end. Some modules use a single strand with two wavelengths (BiDi), which have matching pairs at either end.

## Slide 10: Measuring light: dBm and dB

[~3 min] Optical power is measured in dBm, a logarithmic scale relative to 1 milliwatt. 0 dBm equals 1 mW. Every minus 3 dB is half the power; minus 10 dB is one tenth. Loss along a link is measured in dB, and losses simply add. This is why fibre engineers speak in dB. The receiver has a sensitivity: the weakest signal it can read, for example minus 14 dBm. Anything below that gives errors or no link.

## Slide 11: Worked link budget (illustrative)

[~4 min] Example for a 10 km single-mode link. Transmit power: minus 3 dBm. Fibre loss: 10 km at 0.35 dB per km is 3.5 dB. Four connectors at 0.5 dB is 2.0 dB. Two splices at 0.1 dB is 0.2 dB. Total loss 5.7 dB. Received power is minus 3 minus 5.7 which is minus 8.7 dBm. The receiver sensitivity is minus 14 dBm, so the margin is 5.3 dB. A margin of a few dB is wanted to cover ageing and repairs. If a dirty connector adds 6 dB, the margin disappears: that is the typical 'flapping fibre' fault. All numbers are illustrative; use the module datasheet for real values.

## Slide 12: Handling fibre safely and cleanly

[~3 min] Dirt is the number one cause of fibre problems: a speck on the connector face blocks or reflects light. Clean and inspect before every connection, using a scope. Keep dust caps on. Bend radius: do not bend below the manufacturer's limit, typically about 30 mm for patch cords. Never look into a fibre or port: invisible laser light can damage the eye; use a power meter or a visible light source instead. Do not pull on the jacket; pull the connector body.

## Slide 13: Fibre in our reference network

[~3 min] Where would fibre sit in this design? Between distribution and core, and between the core and the firewalls, where speeds are 10 Gbps and up, fibre or direct-attach cables are usual. Between floors or buildings in a campus, multimode or single-mode fibre. The connection to the Internet provider is often fibre. The site-to-site VPN rides on the Internet circuits, not on its own fibre. Again, media are typical choices to confirm with the architecture owner.

## Slide 14: Common fibre faults

[~3 min] Walk each row with the likely symptom. Dirty connector: low Rx power, errors, flapping. Excess bend or crush: sudden loss. Break: no light. Wrong polarity: no link on clean fibre. Mismatched optics: wrong wavelength or mode, no link or very low power. Unsupported module: the switch refuses it. Each can be diagnosed with the module's DOM readings and a power meter.

## Slide 15: Fibre test tools

[~3 min] Start with what the switch tells you: digital optical monitoring (DOM) shows transmit and receive power, temperature and voltage of each module: on Cisco, show interfaces transceiver detail. Visual fault locator, a red laser, shows breaks and bends in short patch cords. Power meter with a light source measures actual loss. OTDR draws a map of the fibre and finds the distance to events. Inspection scope shows the connector face. Always inspect before you test.

## Slide 16: Session 4 in five lines

[~1 min] Recap and questions.

## Slide 17: Quick check: can you answer these?

ANSWERS:
1) Total internal reflection in the core.
2) Single-mode (9 µm core, 1310/1550 nm).
3) LC.
4) -3 dBm minus 5.7 dB = -8.7 dBm; margin 5.3 dB over a -14 dBm sensitivity.
5) Dirty connector (also bends or wrong optics).

## Slide 18: Next: Session 5, Wireless Fundamentals

[~30 s] Hand over to Session 5: wireless, the medium without a cable.

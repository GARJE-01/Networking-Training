# Session 5: Wireless Fundamentals

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Wireless Fundamentals

[~1 min] Wireless is the third physical medium, and the one most affected by the environment. Today: how Wi-Fi differs from cable, the three bands, channels, generations, signal strength, how a client joins, how access points are built, and what to check when Wi-Fi is bad.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 5 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Wired vs wireless

[~3 min] On a switched cable, each device has its own dedicated link in full duplex. Wi-Fi is different: all devices on one channel share the air and take turns, so it is half-duplex and the speed is divided. Walls, distance and other radios affect it, and the signal can be received by anyone nearby, so it needs encryption. Wireless gives mobility and quick deployment. The consequence for design: use cable wherever you can, and Wi-Fi for mobility.

## Slide 5: The three Wi-Fi bands

[~4 min] Band is the radio frequency range. 2.4 GHz: longest range and best wall penetration, but only three usable channels, crowded, and shared with Bluetooth and microwaves. 5 GHz: many more channels, higher speeds, shorter range. 6 GHz (Wi-Fi 6E and 7): the newest, lots of clean wide channels, shortest range, only for newer devices. Design usually enables 5 GHz and 6 GHz for performance and 2.4 GHz for legacy and range. Allowed channels and power depend on country regulations.

## Slide 6: 2.4 GHz channels: why only 1, 6 and 11

[~4 min] The 2.4 GHz band has channels numbered 1 to 13 (14 in some places), but their centres are only 5 MHz apart while each Wi-Fi channel is about 22 MHz wide. So neighbouring channels overlap heavily. Only channels 1, 6 and 11 (and 1, 5, 9, 13 for narrower use in some countries) do not overlap. Using channel 3 would interfere with both 1 and 6. Therefore always pick 1, 6 or 11 for neighbouring access points. In the 5 GHz band channels are 20 MHz apart and do not overlap, so this problem largely disappears.

## Slide 7: Wi-Fi generations

[~3 min] Names were simplified: Wi-Fi 4 is 802.11n, Wi-Fi 5 is 802.11ac, Wi-Fi 6 is 802.11ax, Wi-Fi 6E adds the 6 GHz band, Wi-Fi 7 is 802.11be. The maximum rate is a theoretical number with many streams and wide channels. Real-world throughput is often a third to a half of the link rate and is shared among all devices. A newer generation helps when many devices are connected, thanks to features like OFDMA. Client and access point must both support the generation to benefit.

## Slide 8: How a client joins Wi-Fi

[~3 min] Walk through the steps. The client scans for networks, listening to beacons that access points broadcast, naming the SSID (network name). It authenticates, which proves who it is, for example with a passphrase or a certificate. It associates with one access point, identified by its BSSID, the AP's radio MAC address. It then requests an IP address through DHCP, like a wired client. As the user moves, the client roams to a stronger AP. Note: many Wi-Fi problems that look like 'no internet' are actually failures at the DHCP step.

## Slide 9: Reading signal strength: RSSI

[~4 min] Signal strength, RSSI, is shown in negative dBm: closer to zero is stronger. Minus 50 or better is excellent. Minus 67 is the usual design target for voice and video. Minus 70 is acceptable for web. Below minus 80 there are drops, and under minus 85 it is effectively unusable. But strength alone is not enough: what matters is the signal-to-noise ratio, SNR: the signal compared to the background noise. An SNR above 25 dB is good. A strong signal in a noisy channel can still perform badly.

## Slide 10: What affects Wi-Fi performance

[~3 min] Four families of causes. Distance and walls: concrete, metal and water absorb signal. Interference: neighbouring access points on the same channel (co-channel), microwave ovens and Bluetooth on 2.4 GHz. Capacity: too many clients on one AP, or old slow clients dragging down the shared airtime. Device limits: a laptop with one antenna cannot use the full rate. Fixes include better AP placement, channel planning, using 5 and 6 GHz, and limiting old data rates.

## Slide 11: Access point architectures

[~3 min] Access points can be run in several ways. Autonomous: each AP is configured on its own, fine for tiny sites. Controller-based: a wireless controller centrally manages all APs, handling channels, power and roaming. Cloud-managed: the management lives in a cloud service. Mesh: APs link to each other by radio where cabling is not possible. In all cases, an AP needs a wired uplink to an access switch and usually PoE. In our reference network, Wi-Fi appears as separate VLANs: Corporate Wi-Fi on VLAN 40 and Guest Wi-Fi on VLAN 50 at Office A: the AP maps each SSID to a VLAN and sends it over the wire.

## Slide 12: Wi-Fi in our reference network

[~2 min] Locate the access points in the diagram, at the bottom of each office. They are cabled to access switches, so a Wi-Fi fault can also be a cable, PoE or VLAN fault. Guest users are kept on their own VLAN and separated from corporate resources. The firewall decides what Guest can reach. A reminder: Wi-Fi extends the access layer; it does not replace the wired design beneath it.

## Slide 13: Wi-Fi symptoms and first checks

[~3 min] Link each symptom to a layer. Cannot see the SSID: AP off, radio disabled, or hidden network. Connects but no IP: DHCP or VLAN problem. Weak signal: distance, walls. Slow but strong signal: interference or too many clients. Frequent disconnects while moving: roaming settings or coverage gap. Always check whether it affects one device, one AP, or all, since this separates a client fault from an infrastructure fault.

## Slide 14: Checking Wi-Fi from a laptop

[~3 min] Demonstrate on Windows. netsh wlan show interfaces gives the current SSID, BSSID, channel, band, signal percentage and link speed. netsh wlan show networks mode=bssid lists nearby access points and their channels, which helps spot interference. A Wi-Fi analyser app shows channel utilisation. Also check the AP's own client list and a site survey for coverage maps. Mention that signal percentage on Windows is not the same as dBm but correlates.

## Slide 15: Session 5 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) Because the air is shared: devices take turns (half-duplex) and share the speed.
2) Channels 1, 6 and 11.
3) 5 GHz or 6 GHz (higher speed, but shorter range).
4) About -67 dBm.
5) Check the AP's cable, PoE power and VLAN; also check DHCP.

## Slide 17: Next: Session 6, Connectivity Hardware & Infrastructure

[~30 s] Hand over to Session 6: the hardware that holds all this together, from patch panels to racks, PoE budgets and power.

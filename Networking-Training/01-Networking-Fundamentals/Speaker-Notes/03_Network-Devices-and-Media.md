# Session 3: Network Devices & Media

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Network Devices & Media

[~1 min] We now know what networks are and how they are shaped. Today we meet the actual equipment: the devices that send, forward and protect traffic, and the media that carry it. This is a high-level tour: Topic 2 goes deep on cabling, Topic 3 on switching and Topic 4 on routing.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 3 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Meet the device families

[~3 min] Six families cover almost everything in our diagram. End devices create and consume data. A switch connects devices inside one network. A router connects different networks. A firewall decides what traffic is allowed. A wireless access point gives Wi-Fi clients a way onto the wired network. A modem or ONT links the site to the provider. Real products often combine roles: a Layer 3 switch switches and routes, and a firewall also routes and does NAT and VPN.

## Slide 5: From hub to switch: why hubs disappeared

[~3 min] A hub is a dumb repeater: whatever arrives on one port is copied to every other port, so every device hears everything and only one can talk at a time (collisions, half-duplex). A switch learns which MAC address lives on which port and sends each frame only where it needs to go, so many conversations can happen at once and each link is full-duplex. That single idea is why modern LANs scale. If you ever find a hub in production, replace it.

## Slide 6: Switch vs router at a high level

[~4 min] Keep this high-level: details come in Topics 3 and 4. A switch works inside one network and uses MAC addresses. A router works between networks and uses IP addresses; it also stops broadcasts at the boundary. A Layer 3 switch combines both, which is why our core and distribution switches can route between VLANs. Our firewalls route too, towards the Internet and the VPN. Ask: which device decides that traffic from VLAN 10 to VLAN 30 must be routed? (A Layer 3 device: the distribution or core switch.)

## Slide 7: Anatomy of an end device

[~3 min] Every end device needs four things before it can use the network. A NIC: the hardware port or Wi-Fi adapter, which carries the MAC address. A driver and the operating system's network stack: software that speaks the protocols. An IP configuration: address, mask, default gateway and DNS server, usually from DHCP. And the application that actually wants to talk. If any layer is missing, the device is 'connected' but not working. On the right: two quick Windows checks.

## Slide 8: Transmission media at a glance

[~3 min] Three families of media. Copper twisted pair (UTP) is the everyday choice for desktop and AP links, limited to about 100 m. Fibre carries light: multimode for shorter runs inside buildings, single-mode for long distances between buildings and sites; both need transceivers. Wireless uses radio, giving mobility but sharing the medium and suffering interference. Figures are typical values, so tell the audience that Topic 2 covers categories and standards in detail.

## Slide 9: Where each device sits in our network

[~3 min] Point at each tier. At the edge sit Firewall A and Firewall B. Each site has two core switches, two distribution switches and three access switches, with wireless access points providing Corporate and Guest Wi-Fi. End devices (users, engineering PCs, servers, Wi-Fi clients) hang off the access layer. Ask the audience to find the single points of failure in this picture (the firewall and each access switch) and the redundant ones (core and distribution pairs).

## Slide 10: A packet's trip through the devices

[~3 min] Trace our training scenario: a user at Office A reaching the application server at Office B. The NIC sends the frame to the access switch, which forwards it within the VLAN. The distribution switch routes between VLANs, the core carries it towards the edge, and Firewall A applies policy and hands it to the VPN. Inside the tunnel the packet is encrypted; Firewall B decrypts it and the Office B switches deliver it. Each device has one job. Session 7 repeats this with real tools.

## Slide 11: Device and media failures

[~2 min] Most 'network' outages start at the bottom: power, cables, optics and ports. Match each symptom to its usual cause so the audience recognises it later. PoE is worth a mention: an AP that keeps rebooting may be a power budget issue on the switch, not a Wi-Fi problem. Error counters (CRC) are the best clue for a damaged cable or dirty fibre.

## Slide 12: Physical checks first

[~2 min] A fixed order saves time. Power first, then LEDs, then swap in a known-good cable or optic, then read port status in software, then look at the counters. On a Cisco switch use 'show interfaces status' and 'show interfaces' for a port; on Windows use Get-NetAdapter. Stop at the first failing step.

## Slide 13: Session 3 in five lines

[~1 min] Recap and take questions.

## Slide 14: Quick check: can you answer these?

ANSWERS:
1) A switch sends frames only to the correct port (learned MACs) and gives full-duplex, collision-free links; a hub repeats to every port.
2) Switch: destination MAC, inside a network. Router: destination IP, between networks.
3) Copper for desktops and APs (to 100 m); multimode fibre inside buildings; single-mode fibre between buildings and sites; Wi-Fi for mobile devices.
4) The firewall (NAT, policy, VPN).
5) Check LEDs and link state, swap the cable, check port status and error counters; also confirm the NIC is enabled.

## Slide 15: Next: Session 4, Network Models: OSI & TCP/IP

[~30 s] Hand over to Session 4. We know the devices; the next presenter introduces the models (OSI and TCP/IP) that explain what each device actually does with the data.

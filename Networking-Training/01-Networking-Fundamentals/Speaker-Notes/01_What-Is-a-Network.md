# Session 1: What Is a Network?

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: What Is a Network?

[~1 min] Welcome everyone. This is the first of seven sessions that together build a shared foundation. Today we answer the most basic question: what is a network, why do we build them, and what is every network made of? Keep it simple: later sessions add the depth.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 1 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: What is a computer network?

[~2 min] Definition first: a network is two or more devices connected so they can exchange data and share resources. Then the three ingredients. Ask: 'If I remove any one of these three, does the network still work?' (No: devices without links cannot talk; links without rules produce noise.) Use the phone-call analogy: two phones (devices), the phone line (link), and a shared language (protocol).

## Slide 5: Why do networks exist?

[~2 min] Walk through the five reasons. Make it concrete with the NOC: monitoring tools, ticketing, shared drives and VoIP all depend on a network. Then the right-hand panel: imagine an office where every PC needs its own printer, its own Internet line and files moved by USB stick. That is the world before networks.

## Slide 6: The four building blocks of every network

[~3 min] Spend time here: this vocabulary is used in every later session. End devices are where data starts and finishes. Intermediate devices only move or control it. Media carry the signal. Services are the software that makes the network usable. Relate to the reference network: PCs, Wi-Fi clients and the app server are end devices; switches, routers, firewalls and APs are intermediate.

## Slide 7: How a message crosses a network

[~3 min] Walk left to right with one example: you open a web page. 1) You click. 2) Your computer splits the request into packets and adds addresses. 3) Signals leave through the cable or Wi-Fi. 4) Switches and routers forward each packet toward the destination. 5) The server receives them, reassembles them and replies. The same five steps happen in reverse for the reply. Detail on each step comes in Sessions 3 to 5.

## Slide 8: Roles: client-server vs peer-to-peer

[~2 min] Two ways devices relate to each other. Client-server: a dedicated server provides a service, clients ask for it. This is what enterprises use and what our reference network uses: users at Office A are clients, the application server is the server. Peer-to-peer: every device is both client and server. It is simple but hard to manage and secure beyond a handful of devices.

## Slide 9: Moving data: circuit vs packet switching

[~3 min] Why packets? Old telephone networks reserved a dedicated circuit for the whole call, even during silence. Data networks chop information into small packets that share links with everyone else. Benefits: efficient use of links, and if a path fails packets can take another route. Cost: delay can vary because packets queue. This is the reason latency, jitter and packet loss exist, which Session 6 covers.

## Slide 10: Eight terms you will hear every day

[~2 min] Quick glossary. Do not dwell: tell the audience these are repeated in later sessions. Host vs node trips people up: every host is a node, but not every node is a host (a switch is a node, not a host).

## Slide 11: Meet our reference network

[~3 min] This is the common scenario used in every session of this programme. Just recognise the pieces today: two offices, three tiers each (core, distribution, access), firewalls at the edge, the Internet, and a site-to-site VPN between the offices. Ask the audience to point out one end device, one intermediate device and one link. Every later topic zooms into one part of this picture.

## Slide 12: Ten Saturdays, one connected story

[~1 min] Show how today fits into the larger programme. Each topic depends on the one before it, so we climb from physical connectivity up to architecture and WAN. Today is the foundation: the ideas and vocabulary every later topic reuses.

## Slide 13: Failures at the most basic level

[~2 min] Preview of the troubleshooting mindset. Every network fault sits in one of five buckets. The symptom usually tells you which bucket. 'Ping by IP works but names fail' points straight at name resolution, not the cable. You do not need the fixes yet: only the habit of asking which bucket.

## Slide 14: First five checks: is it really the network?

[~2 min] A quick bottom-up habit. Start at the cable and work up, and stop at the first failure: that is where the fault is. Each step has a command or indicator. Session 7 shows these live on our reference network and Session 8 (Topic 8) turns them into a full methodology.

## Slide 15: Session 1 in five lines

[~1 min] Read the five points. Ask the audience for any question before the quick check.

## Slide 16: Quick check: can you answer these?

[~2 min] Ask for volunteers.
ANSWERS:
1) Devices, links (media) and rules (protocols).
2) Sharing resources, communication, central control/data, scalability, lower cost (any three).
3) In client-server a dedicated server provides services to clients; in peer-to-peer every device is both client and server.
4) Packet switching shares links and re-routes around failures; circuit switching reserves a dedicated path.
5) If the NIC and cable are fine, the next check is a valid IP address and default gateway (ipconfig).

## Slide 17: Next: Session 2, Network Types & Topologies

[~30 s] Hand over to the next presenter. They take the idea of 'a network' and show how networks are classified by size and by shape.

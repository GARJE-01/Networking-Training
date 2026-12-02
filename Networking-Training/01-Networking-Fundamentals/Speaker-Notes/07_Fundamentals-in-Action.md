# Session 7: Fundamentals in Action

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Fundamentals in Action

[~1 min] This is the capstone of Topic 1. We now use everything from Sessions 1-6 on one scenario: a user at Office A reaching an application server at Office B. We will trace the path, learn the basic toolbox, practise a troubleshooting method and set up the first two hands-on labs. This session also supports the common practical demonstration.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 7 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: A user at Office A reaches a server at Office B

[~3 min] Remind everyone of the picture they have seen all day. Our client is a PC in Office A's Users VLAN (10): 10.10.10.25 with gateway 10.10.10.1. Our server is app-b01 at 10.20.20.50. Important note: the diagram shows no server VLAN at Office B, so for training we assume the server sits in Office B's VLAN 20 (Operations). The architecture owner should confirm or add a servers VLAN before the labs. The goal is to follow one HTTPS request through every device.

## Slide 5: Eight steps from the practical demonstration

[~3 min] These are the eight demonstration steps from the training plan, mapped to the sessions that explained them. We do not run every step in full today: this is the map for the 45-minute common demonstration and for the later topics that go deeper. Step 8, the controlled fault, is where the troubleshooting habit pays off.

## Slide 6: The journey: what changes and what stays the same

[~5 min] Walk left to right along the path. The PC sends to its access switch; the switches at Office A carry the frame, and a Layer 3 device routes it toward Firewall A. Firewall A checks policy and encrypts it into the IPsec tunnel. Firewall B decrypts it, the Office B switches deliver it, and the server answers. Now the three cards, which are the key learning. Stays the same: source and destination IP and the TCP port. Changes at every routed hop: the MAC addresses and the TTL. Added inside the tunnel: an outer IPsec header between the two firewalls, removed by Firewall B.

## Slide 7: The basic toolbox

[~3 min] Eight tools, each proving something different. ipconfig proves our configuration. Ping to the gateway proves the local LAN, ping to the server IP proves routing and the VPN, nslookup proves DNS, tracert shows where a path stops, Test-NetConnection proves a TCP port, arp shows address resolution and Wireshark shows the real packets. Used in order they walk up the layers, which is exactly the bottom-up method from Session 4.

## Slide 8: Reading a traceroute (tracert)

[~3 min] Traceroute lists each routed hop with its round-trip time. The values here are illustrative. Hop 1 is the default gateway, under a millisecond: the local LAN is healthy. A jump in latency tells you where distance or congestion starts: here, across the VPN. If the output stops at a hop, the fault is at or just beyond it. Caution: some devices, especially firewalls, do not answer, which shows as asterisks. A silent hop is not always a fault.

## Slide 9: A troubleshooting method in seven steps

[~4 min] The long-term objective of this programme is structured troubleshooting, so give the method a name. 1) Define the problem exactly: who, what, since when. 2) Gather facts: what changed? 3) Scope it: one user, one VLAN, one site, both sites? 4) Hypothesise using layers. 5) Test one thing at a time. 6) Fix and verify with the same test that failed. 7) Document and share. The callout is the habit that matters most.

## Slide 10: Worked example: isolating a fault step by step

[~4 min] Scenario: the Office A user cannot open app-b01. Follow the ladder and stop at the first failure. 1) ipconfig: if there is a 169.254 address, the problem is DHCP, the VLAN or the cable. 2) Ping the gateway: if it fails, suspect the access switch, VLAN or gateway. 3) Ping the server by IP: if it fails, suspect routing, firewall policy or the VPN tunnel. 4) nslookup: if it fails, DNS. 5) Test port 443: if it fails, a firewall rule or a stopped service. If every step passes, the network is healthy and the application owner takes over.

## Slide 11: Controlled-fault exercises for the demo

[~3 min] Each lab follows the same pattern from the training plan: a baseline working state, a controlled failure, the expected observations and a verification. Pick one fault, break it live, and let the audience use the method to find it. Start from a working baseline so everyone can see the before and after. The point is not the fix: it is understanding why the configuration works and how to see why it fails.

## Slide 12: Labs 1 and 2: Packet Tracer

[~3 min] These are levels 1 and 2 of the progressive hands-on ladder in the plan. Lab 1: connect two endpoints. In Packet Tracer two PCs need a copper cross-over cable; watch the link lights turn green, but notice that no communication is possible yet because there are no addresses. Lab 2: assign addresses in the same /24 and ping. Then break it: put one PC in a different subnet and watch the ping fail, which shows why a gateway or router is needed. Each lab has a baseline, a fault, observations and a verification.

## Slide 13: Topic 1 on one page

[~3 min] Use this slide to close the whole topic. Ask each previous presenter to give a ten-second reminder of their big idea, then summarise: we now have a shared vocabulary and a shared picture, which is the foundation for the next nine topics.

## Slide 14: Session 7 in five lines

[~1 min] Recap and questions.

## Slide 15: Final check: Topic 1 in five questions

ANSWERS:
1) Ping to the gateway works but the server IP fails: routing, firewall policy or the VPN between the offices (Layer 3).
2) IP addresses stay the same end to end; MAC addresses and TTL change at every routed hop.
3) Test-NetConnection app-b01 -Port 443.
4) Define the problem, gather facts, scope it (then hypothesise, test, fix and verify, document).
5) DNS (Layer 7 service): check the DNS server setting or the DNS server itself.

## Slide 16: Next Saturday: Topic 2, Physical Networking

[~30 s] That completes Topic 1. Next Saturday we begin Topic 2, Physical Networking, where we go deep on NICs, Ethernet, copper, fibre and wireless: the bottom layer of everything we saw today. Thank the presenters and collect feedback.

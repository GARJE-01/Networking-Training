# Session 2: Network Types & Topologies

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Network Types & Topologies

[~1 min] In Session 1 we learned what a network is made of. Today we classify networks in two ways: by how far they reach (PAN, LAN, WAN…) and by how the devices are connected (topology). Then we place our two-office reference network in that picture.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 2 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Classifying networks by size and scope

[~3 min] Size is about reach, not about speed. Climb the ladder: a PAN is your own few metres (phone to headset). A LAN covers a building or floor and is owned by one organisation. A CAN joins several LANs across a campus. A MAN covers a city. A WAN spans cities or countries and usually uses carrier links. Land on the bottom note: each of our offices is a LAN; joining them makes a WAN. The boundaries are blurry, so do not argue over exact distances.

## Slide 5: Network types side by side

[~2 min] Use this as a reference table: do not read every cell. Highlight WLAN: it is a LAN that uses radio instead of cable, and in our design it carries Corporate (VLAN 40) and Guest (VLAN 50, Office A) traffic. Note that CAN is not used in our design because each site is a single building. The last column ties every type back to the reference network.

## Slide 6: Internet, intranet and extranet

[~2 min] Same technology, different audience. The Internet is public and open. An intranet is private to one organisation: our two offices together are an intranet. An extranet gives controlled access to outsiders such as vendors or partners, typically through a VPN or a portal. Ask: 'Which one is the support portal a vendor logs into?' (Extranet.)

## Slide 7: Physical topologies at a glance

[~4 min] Topology is the shape of the connections. Physical topology is how things are actually cabled; logical topology is how data flows. They can differ: a Wi-Fi network is physically spread out but logically a shared medium. Bus is mostly historic. Star is what you see in almost every LAN: every device connects to a central switch. Ring is found in some fibre and legacy designs. Mesh adds redundancy and is used between core devices and WAN sites. Ask which topology a home router uses (star).

## Slide 8: Hierarchical (three-tier) design

[~4 min] Real enterprise networks combine the shapes above into a hierarchy. Access switches connect end devices. Distribution switches aggregate access switches and apply policy, often including inter-VLAN routing. Core switches form the high-speed backbone. Note the redundancy: two core, two distribution, each access switch connected upward. Why it matters: it scales by adding blocks, it is predictable, and it makes faults easy to isolate because each layer has a clear job. This is exactly the design drawn at each of our offices.

## Slide 9: How separate LANs become a WAN

[~2 min] Quick tour only: Topic 10 goes deep. A leased line is a dedicated circuit from a carrier: predictable but expensive. MPLS or carrier WAN is a provider-managed private network with service levels. Internet VPN builds an encrypted tunnel over the public Internet: cheap and flexible, and it is what our two offices use. SD-WAN is software that steers traffic across several of these links. Ask: which would you choose for a small branch with a limited budget?

## Slide 10: Our reference network, classified

[~3 min] Walk the picture with the new vocabulary. Each office is a LAN built as a hierarchical three-tier star design with redundant links at core and distribution. The Corporate and Guest Wi-Fi are WLANs. The site-to-site VPN between the firewalls is the WAN link. Together the two offices form an intranet, and the firewalls connect that intranet to the Internet. Ask the audience to label one example of each term.

## Slide 11: What goes wrong, by design shape

[~2 min] Link failure patterns to the designs we just covered. Single points of failure explain why a whole floor can drop at once. Redundant links are good, but without loop prevention they create switching loops and broadcast storms (explained in Topic 3). WAN faults look different: the Internet works but the other office does not. Wi-Fi faults only show on wireless clients.

## Slide 12: Scope the fault: how big is the problem?

[~3 min] This is the key habit of the session. Before touching anything, ask how many users, VLANs or sites are affected. One user points at that device or port. One VLAN or switch points at the access layer. One site points at distribution, core, firewall or ISP. Site-to-site only points at the VPN or WAN path. Everyone points at the Internet provider or a shared service such as DNS or DHCP. The widest scope that is affected is where the fault lives.

## Slide 13: Session 2 in five lines

[~1 min] Read the lines and take a question or two.

## Slide 14: Quick check: can you answer these?

ANSWERS:
1) A LAN covers a building or floor owned by one organisation; a WAN spans cities or countries, usually over carrier links.
2) Star: easy to manage, cheap and each device fails independently; the switch is the single point of failure.
3) Intranet is private to the organisation; extranet gives controlled access to partners or vendors.
4) The IPsec VPN between the two firewalls is the WAN link.
5) One floor down while another works: scope is one VLAN or access switch; check that switch, its uplinks and VLAN configuration.

## Slide 15: Next: Session 3, Network Devices & Media

[~30 s] Hand over to Session 3. We have the shapes; the next presenter shows the actual devices and cables that form them.

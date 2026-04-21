**Zackery's tech journal**

Lab 1-1
(doc for picture link: https://docs.google.com/document/d/1CkvjqPeWvW-4dsI1NlnXSqvLyjlMCK5j6iSj0xeS3j0/edit?usp=sharing)
PC configs : 
i. IPv4 Address: 192.169.1.35
ii. Subnet Mask:255.255.255.0
iii. Default Gateway: 192.169.1.250

IPconfig /all:
i. PHYSICAL address: 08-00-27-EC-D4-15
ii. DNS servers: 192.168.4.5, 192.168.4.4, 192.168.4.3

Ping Test:
in google doc because github hates me

TRACERT commands:
30 hops to www.google.com
names to routers are in doc

NSlookup:
default server - DC4.cyber.local
address - 192.168.4.4

Bing & champlain addresses:
bing has 4 IP addresses
Champlain has 3 IP addresses

Partner ping:
different from google with faster ping

Lab 2-1
In today's lab we used CISCO packet tracer and had 2 switches, with those switches we connected them using a copper cross-over wire. Both of these switches were attached to 3 (on each side) PCs, then proceeding to ping different pcs using the command prompt.

Using Packet Tracer:
packet tracer has options on the bottom left of the application that can allow you to easily and freely choose if you want a workstation, pc, switches and more, all you need to do is drag and drop an item like a workstation, then connect them using one of the wire icons in the menu.

Connecting cables:
after connecting the copper cables, you can select which port you want to connect them through. once selected, you simply click on another object, I clicked on our switch, which allowed me to choose which of the many ports I could connect the PC to.

Cmd Prompt: 
to access Cmd line prompt within a PC, all that was needed was to click on one of the PCs and then navigate to the desktop tab, then select command prompt

lab 2-2


Default Gateway: 10.0.2.2

Summary: in this lab, we were to ping out default gateway and a separate website to find destination and source MAC addresses, describing what we see, the differences in between different pings
IP route to find the default gateway proved useful to find default gateway
A problem was the error I encountered in the lab computers making me reinstall kali and virtualbox on my laptop
A MAC address is a unique identifier for your device in the form of 6, 2 digit hexidecimal values
To find a MAC address you would ping a website or default gateway
Wireshark is used to capture and inspect network traffic
To find a protocol in wireshark, you would need to click on one of the pings, and it tells you the protocol on the right, but also on the first drop down, you can find the protocol in the frame

Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?
MAC address: 08:00:27:63:B0:05
gateway MAC address: 52:55:0a:00:02:02 

Answer: Compare the source/destination MAC address with the MAC addresses captured above.  Are they the same or different? Discuss why they are the same or different.
The screenshot where I pinged the default gateway, it was a request ping, meaning its sent out from me, same as the most recent screenshot where it was also a request, pinging [www.timeslive.co.za](http://www.timeslive.co.za/).
The difference is that the destination IP address is the same as the ping address from screenshot 1, however, the latest screenshot destination is different from the source address. However both MAC addresses are the same.

Lab 3-1

DNS 10.0.2.2

A brief (one sentence) summary describing what you did in the lab.
Any commands or instructions that you found useful and will need to use again in the future.
What happened was that I flushed all previous ARP requests, and pinged my gateway, the most prominent command used was sudo -s -s neigh flush all.


Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
	There weren’t any problems with the lab except for not having a partner.


Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document.
	
Make sure to document among other things, how to dump your ARP cache in Linux (see videos from module 2) in Linux.  Make sure to reflect on this exercise as well.
sudo ip -s -s neigh flush all to dump cache in linux 

LAB 3-2

A brief (one sentence) summary describing what you did in the lab.
Finding out why or how google isn’t showing a MAC address.
Any commands or instructions that you found useful and will need to use again in the future.
	Ping 8.8.8.8 or any ping command.
Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
	A loss of partner, and using a personal system to run VMs
Labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)
Deliverable 6: Add link to typed up tech journal notes. 
Make sure you understand ARP
Arp is a protocol to communicate between IPv4 Networks
Make sure you know how to capture a packet and how to look through network traffic. 
Going through wireshark and finding an ARP packet or an ICMP packet and seeing its network details

LAB 4-2

Summary: this lab, we connected both ireland, joyce and skiff routers with 2 PCs, one using the second available IP and one using the Last available. Each were connected with the proper wiring and we just sent PDUs to different PCs from different routers.
Problem occurred was just how the pings werent going through remote networks, and problem was solved by debugging layer by layer to identify the problem.
We used the second IPs instead of the first since we used them for the default gateway for the PCs and .0 for the network. PDUs just transport information from layer to layer, and in packet tracer, you just click the envelope button and select destination and sending location, and I really only used the ping command to test if the pings were actually going through.
screenshots were in the doc.

LAB 5-1

summary: this lab we used CISCO packet tracer again to see and show how to connect different networks, and ping PCs from those different networks through the router. Through router 0, we added ethernet modules to connect seperate switches that connected to their respective PCs and through that config tab on the router, the IP addresses for FastEth 0/0, 1/0, and 2/0, were set as the default gateways for switch 0-1-2.
Problems:none occurred
Commands used: show IP route, and netstat -r to show the IP route table
to connect to a router, give the router modules that then connects to a switch that then connects to PCs. Make sure the IP configuration for fast ethernet is the default gateway for each PC you want to connect. other than that, just make sure you have an IP for each device, including router0, and each PC, make sure the default gateway for each PC is the same as the IP address of the router, then just make sure you have a subnet mask for the ips (when using a /24 its 255.255.255.0).

Lab 6-1

Summary/reflection: in this lab, we used class data and discovered how to add and find different network/subnet using the increment, which increment = 256 - (subnet value in last intresting octet), to find the total amount of usable hosts, we need to 2^(32-CIDR value) = total amount of avalible hosts. so for example, if the CIDR value is 21, we do 2^(32-21) or 2^11. That means, we have 2048 available hosts. So, for example, if our network is 172.16.8.0 and we use the CIDR of /21, /21 is using the 3rd octet, while the last subnet value is 248. So, the increment is 256-248 = 8. That means the next network will be 172.16.16.0 and with this, we know the broadcast address for 172.16.8.0 network will be 172.16.16.0 - 1 ip address, which is 172.16.15.255, with the last available IP is the broadcast - 1. 


Using all the data gathered, we just configured PCs to the switches that then connected to each router, and using the correct data we collected, we could send PDUs to whichever PC we wanted.

lab 7-1

Summary: in this lab, we used wireshark to the record the tracert to a specific IP. We then used this data and analyzed the time to live packets, figured out how and why they work. More about Tracert: Tracert or Traceroute finds a path between two routers by sending packets with increasing TTL values (time to live). When the packet reaches the destination, it then returns with an unreachable/time exceeded request. This basically tells you at what point a connection is broken, or shows the latency between two points.

Lab 8-1

summary: in this lab, we configured static IPs in packet tracer. to do this, we simply added ips from each lan, since the routers doesn't know that certain PCs from other lans doesn't exist, we make it known by exposing that IP to the router, which was connected by the router inbetween.

Static route how-to: to make a static route, go to the routers CLI settings and type enable, then type config to go to config mode. After, add the default gateway of the LAN your router is directly connected to, then the subnet mask, then add the IPs of the PCs that you want to connect.

Lab 8-2

Summary: In this lab, we toyed around with more static IPs, basically the same as 8-1, though now, giving a realworld scenario and just establishing the connection between labs and routers

One little hiccup or troubleshooting step that I took was that I accedentally configured the static IP with the use of the ip of the router instead of the network ID.

Static Routing: simply, static routing is the use of having a PC detect another PC on a different LAN through the routers. Giving the information about the PC to the opposite router using first the network ID, the subnet, then the LAN gateway

LAB 9-1

Summary: in this lab, we did the same thing as lab 8, but this time, instead of configuring each static IP for each router, we used RIP routes. Using this, the whole thing was much more efficient and less time consuming.

How to configure ripv2: 
go to router
Cli
>enable>config terminal> router rip> version 2> ip add of router> hop for other routers> repeat


LAB 9-2

summary: in this lab, we essentially did the same thing, but instead of using rip routes, we are using ospfV2. Configuring and being able to ping each pc using these routes. 

how to configure ospfV2: enable>config terminal> router ospf 1> lan of router> connection to other router(s)

Lab 10-1

summary: in this lab, we simply configured a basic router with 3 different pcs connected, and observed the routing, that being what happens when you send a packet and how the destination/source IP of the packet changes as it reaches the router.

Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch? (3 point)

This is because when it arrives at the switch, it swaps it since its forwarding the packet to the switch makes the new destination IP the source IP since now it’s getting sent to the real destination, the next PC

How do you set the IP and subnet mask on different interfaces of a multilayer switch?

To set the IP and subnet mask on a multilayer switch, you need to see what port the pc is connected to (ie fasteth 1/0) and through that, simply make the ip of the port equal to the first ip after the network id you used for the pc

How do you enter simulation mode in Packet Tracer?

	To enter simulation mode in packet tracer, press the simulation button on the bottom right of the screen

How do you set which types of packets you want to see in Simulation Mode?

	To select the types of packets you want to view, use the filter button and only check the one you’d like to view

no troubleshooting steps (nothing to troubleshoot/no problem)

Lab 10-2

Summary: in this lab, we set up a basic LAN and simply observed the MAC address table

pre lab:
What is the MAC address of the ethernet adapter on PC0?
000c 85A4 812B
Is there an IP address?
Not yet set
Hold the mouse over the switch to see the configuration.
Are there IP addresses assigned?
no

nothing to troubleshoot...
LAB 10-3

summary: in this lab, we just set up the same thing except, here, we set up the network to view http packets, and saving configurations if the router turns off.

To use simulation mode: simply press the simulation button, to view what packet you want to view, click on the packet you want to see using the filter menu. After, just click on the packet to view the details.

To save configuration on routers, just press the save button next to NVRAM

USEFUL TIPS: to filter quicker, use show all/none then just click the one you want to view

nothing to troubleshoot...

LAB 11-1

summary: we used the packet tracer file as a build off to create VLANs or virtual LANs in order to ping pcs from the same VLAN.

- Why can't PC's on different VLANs ping one another? 
VLANS operate through layer 2, without a layer three device to send out information or make any routes, you can't ping through VLANs

to create a VLAN on a switch, you need to add each end device through the VLAN database and create trunk routes to ping through the VLAN

to config an access port, after adding to the VLAN database, just choose the specific end device for the port it's connected to

to config a Trunk port, you have to select all end devices within the VLAN database, connected though the gigabit eth ports

nothing to troubleshoot....

LAB 11-2

summary:in this lab we configured a wireless LAN using wireless connections configured using SSID wireless access. 

troubleshoot: overall, I needed to guess and shoot because for my packet tracer, most if not all of the GUI was not labeled, so i needed to spend alot of time trying to guess what was what (it worked after 30 minutes)

final notes:
OSI Model (Layers 1–4)
Layer 1 – Physical
Transmits raw bits over media (cables, signals)
Devices: hubs, cables
Layer 2 – Data Link
Frames, MAC addressing, error detection
Devices: switches
Layer 3 – Network
Logical addressing (IP), routing
Devices: routers
Layer 4 – Transport
End-to-end delivery, ports, TCP/UDP
Devices (Layer, Function, Config)
Hub (Layer 1)
Broadcasts data to all ports
No configuration, no intelligence
Switch (Layer 2)
Uses MAC table to forward frames
Config: VLANs, port settings
Multilayer Switch (Layer 3)
Switching + routing
Config: VLANs, inter-VLAN routing, IP interfaces
Router (Layer 3)
Routes packets between networks
Config: IP addresses, routing protocols, interfaces
Addresses & Configuration
MAC Address
Format: 6 pairs of hex (e.g., 00:1A:2B:3C:4D:5E)
First 3 bytes = OUI (vendor/manufacturer)
Last 3 bytes = UID (device-specific)
IPv4 Address
Format: 4 octets (e.g., 192.168.1.1)
Network ID vs Host ID
Determined by subnet mask
Network = identifies network
Host = identifies device
IP Addressing Concepts
Private IP Ranges
10.0.0.0 – 10.255.255.255
172.16.0.0 – 172.31.255.255
192.168.0.0 – 192.168.255.255
Subnet Mask / VLSM
Divides networks into smaller subnets
Allocates IPs efficiently based on need
Switches & Routers Concepts
Network Topologies
Star, bus, ring, mesh
MAC Address Table
Maps MAC → switch port
Routing Table
Stores paths to networks
Default Gateway
Router IP used to reach outside networks
Static vs Dynamic Routing
Static: manually configured
Dynamic: uses protocols (OSPF, RIP)
Wireless Routing
Combines routing + access point functions
VLANs
Segment network logically
Improve security and performance
Wireless Networking Terms
SSID – network name
Access Point (AP) – provides wireless access
Channel – frequency band used
WPA2 – wireless security protocol
DHCP – automatically assigns IP addresses
Commands
ipconfig
Shows IP info
ipconfig /all
Detailed config (MAC, DHCP, DNS)
ping
Tests connectivity (uses ICMP)
tracert
Shows path to destination
nslookup
Queries DNS for domain/IP
Protocols
ICMP – error reporting (ping)
ARP – maps IP → MAC
DHCP – assigns IPs
HTTP – web traffic
RIPv2 – distance-vector routing
OSPF – link-state routing
IGP vs EGP
IGP: within network (OSPF, RIP)
EGP: between networks (BGP)
Security
CIA Triad
Confidentiality, Integrity, Availability
Firewall
Filters traffic
IDS vs IPS
IDS: detects threats
IPS: detects + blocks
Packet Tracer Skills
Connect:
PCs ↔ switches
Switches ↔ routers
Routers ↔ routers
Configure Router Interfaces:
Enable port (no shutdown)
Assign IP + subnet mask
Configure PCs:
IP address
Subnet mask
Default gateway
PDU vs Ping
PDU: simulation tool
Ping: real connectivity test
VLAN Configuration:
Access port = single VLAN
Trunk port = multiple VLANs
Wireless Setup:
Configure router
Connect laptop via SSID
Troubleshooting Methodology
Identify problem
Establish theory
Test theory
Implement fix
Verify solution
Document results
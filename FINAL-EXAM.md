## Week 1:
    > Protocol Suite: Set of protocols designed to work together
    > Layering model: fundamental abstraction used to collect protocols
    > Benefits of layering models:
        > Assists in protocol design, because protocols that operate at a specific layer have defined information that they act upon and a  defined interface to the layers above and below.
        > Fosters competition because products from different vendors can work together.
        > Prevents technology or capability changes in one layer from affecting other layers above and below.
        > Provides a common language to describe networking functions and capabilities.
    > Protocol model: Matches the structure of a particular protocol suite
        > The TCP/IP model is a protocol model, it describes the functions that occur at each layer of protocols within the TCP/IP suite.
    > Reference model: describing what has to be done at a particular layer, but not prescribing how it should be accomplished
        > The primary purpose of a reference model is to aid in clearer understanding of the functions and processes involved.
        > The OSI Model is the most widely known internetwork reference mode
## OSI Model:

![image](https://user-images.githubusercontent.com/62860262/145882042-9d9f6ea5-cbc7-4268-9d54-10b27a0b2e3a.png)


![image](https://user-images.githubusercontent.com/62860262/145882091-5ba7de06-87af-40d7-89ef-2bb70e87c78c.png)

    > Layer 7 Application:
        > Closest to end-user
        > Protocols that are used by apps that users interact with directly(file transfer, web browsing, telephone)
    > Layer 6 Presentation:
        > Presents data for the application or the network (encryption and decryption of data for secure transmission) 
    > Layer 5 Session:
        > Functions involving setup, coordination, and termination between the applications at each end of the session
    > Layer 4 Transport:
        > Provide for communication from an application program on one computer to an application program on another
    > Layer 3 Network:
        > Specify communication across the internet 
        > Packet forwarding and routing
    > Layer 2 Data Link:
        > Provides node-to-node data transfer(between two directly connected nodes)
        > Media Access - how do systems deal with sendings 1's and 0's across a shared media 
    > Layer 1 Physical:
        > How the 1's and 0's are physically sent between nodes
        > Can include: cable type, radiofrequency, Fiber optic light pulses
### How data passes through Layers:
    > Protocol implementations follow the layering model 
        > passing the output from a protocol in one layer to the input of a protocol in the next
        > TO achieve efficiency
            > rather than copy an entire packet
            > a pair of protocols in adjacent layers pass a pointer to the packet 
## Week 2 Intro to switching:
    > What information do 2 network nodes need to communicate?
        > source and destination address
### Ethernet Frame format
    > Frame format refers to the way a packet is organized 

![image](https://user-images.githubusercontent.com/62860262/145884003-526c67fc-44a0-46e5-9ebe-fb924d0d1181.png)

    > In Ethernet header the MAC (Media Access Control) address are used
        > 6 bytes -hex 
        > First 3 bytes are the manufacturer address (aka the OUI)
        > Last 3 uniquely identify the device (vendor/address)
    > Organization Unit Identifier (OUI)
        > The first 24 bits of a MAC Address for a network-connected device which indicates the specific vendor for that device. 
        > Second 24 bits of MAC is the unique serial assigned to the device by the manufacturer
### Ethernet type field
    > The type field in an Ethernet frame allows a given computer to have multiple protocols operating simultaneously
    > It is the 2 Byte Field after the Destination and Source MAC Address

![image](https://user-images.githubusercontent.com/62860262/145884660-2c9454ee-a967-4490-913c-16721893986c.png)

    > The most common types, represent these protocols:

![image](https://user-images.githubusercontent.com/62860262/145884784-8d1e7784-a6da-4979-897d-812c5e71c214.png)

### Address Resolution 
    > Layer 2 addresses 
        > Used for local transmissions between hardware devices that can communicate direcly (NIC to NIC) 
    > Layer 3 addresses 
        > Allows for indirectly connected devices (on different networks)
    > When you send a request using IP, it is sent one hop at a time, from one physical network to the next
        > At each hop, an actual transmission occurs at the physical and data link layers using MAC addresses. 
        > The same happens for each hop, until finally, the router nearest the destination sends to the destination using its data link (MAC) address.
    > Translation from a computers IP address to an equivalent hardware address is known as address resolution
        > address resolution is local to a network
   
### ARP Order of Request
    >  An Address Resolution Protocol transaction begins when a source device on an IP network has an IP datagram to send. 
    > It must first decide whether the destination device is on the local network or a distant network.
    > If on local, it will broadcast asking for the MAC address of the destination’s IP.
    > If on distant network, it will broadcast asking for the MAC address of the default gateway’s (router) IP. 

    > When a host needs to communicate with a system on a different network; it needs the MAC of the Default gateway 
## Week 3 Layer 2 Services:

### Functions of a Switch
    > The three main functions of a switch
        > Address learning: Layer 2 switches use source MAC addresses and map them to the port the end device is connected to 
            > A switch builds a table that keeps track of which MAC Addresses are connected to which physical ports.
            > Allows the switch to be more selective in which packets it sends to which ports
            > MAC Address Table, CAM Table (Content Addressable), Switching table
            > A switch will look at the *SOURCE* MAC Address of packets and record the port it came on. 

![image](https://user-images.githubusercontent.com/62860262/145886578-a63501e7-32ec-4740-8ae3-b2134b27bfb3.png)
      
            > The MAC Address is stored in the table for 300 seconds and if the device communicates it will continue for another 300 seconds  
        > Forward/filter decision: The switch will look at the destination hardware address and send it out to the appropriate interface 
            > Switches inspect Destination MAC address of packets to see if they are in the table:
                > If so, forwards to appropriate port
                > If not, flood out all ports except the one it was sent on
            > What if switches are interconnected? 
                > It adds multiple MACs to the port that connects the other switch (aka uplink port) 
        > Loop avoidance: The nature of a switch is to forward frames. To prevent a broadcast storm due to a loop, it will use the Spanning Tree Protocol ( STP )
 
    > Collision Domains and Broadcast Domains:
        > Collisions:
            > More of a physical consideration
            > When 1's and 0's compete for media
        > Collision Domain: Denotes the boundaries of the shared media where a collision is possible.
            > On a switch every port is its own collision domain(20 port switch - 20 collision domains)
        > Broadcast Domain are a logical boundary:
            > Determined by the boundary in which a broadcast will not pass
            > Basically, where will a broadcast be dropped and not forwarded

## Week 4 STP:
    > A broadcast storm is an accumulation of broadcast traffic on a network.
        > Loops will cause broadcasts to continuously pass between switches
        > Eventually this will overwhelm the network!
    > The spanning-tree protocol (STP) is used in switched networks to create a loop-free logical topology from a physical topology with loops.
        > Works by blocking certain interfaces
    > Bridge Protocol Data Units (BPDUs)
        > With spanning tree enabled, all the switches will send a special frame to each other called a BPDU (Bridge Protocol Data Unit).
        > BPDUs are sent every 2 seconds by default
        > Two pieces of information the STP requires, MAC address and priority which defaults to 23768 on most switches.
        > The MAC address and the priority together make up the bridge ID (BID) 
        > Switches exchange BPDUs to determine who has the best bridge ID. This is designated as the root bridge. 
        > To find the best BPDU: 
            >  The switch with the lowest bridge priority is the best one.
            >  If multiple switches have the same priority, whichever one has the lowest MAC address will become the root switch
        > Once the root bridge is selected, all other switches need to find the shortest path to that switch
            > The port used for the path is called the root port
            > If the two paths are equal costs, the switch with the lowest bridge ID will be selected as its designated port
    > Every switched network will have:
        > One root bridge per network
        > One root port per non-root bridge
        > One designated port per network segment
        > Unused, non-designated ports
            > Root and designated ports forward traffic.
            > Non-designated ports discard traffic.
    > Port states: Blocking, Listening, Learning, Forwarding, Disabled 
## Weeb 5 Boot sequence see lab:
## Weeb 6 Virtual LANs:
    > A virtual LAN is a group of devices on one or more physical LANs that are configured to communicate as if they were on the same LAN.
    > VLANs define broadcast domains in a Layer 2 network.
        > Broadcast Domain: Set of all devices that will receive broadcast packets from any member of the set
        > These are typically bounded by routers, who do not forward broadcasts.
        > VLANs are extremely flexible!
        > They can split a single switch into several separate networks.
        > They can merge machines on different switches into a single network.
    > VLANs
        > Traffic cannot pass directly between different VLANs
        > To send packets between VLANs, a router or layer 3 switche is required
    > Configure VLANs:
        > Define the necessary VLANs on each switch.
            > Choose a unique VLAN ID for each VLAN
            > ID must be consistent across all switches involved
        > Configure the ports on each switch – 2 possible options:
            > Access Ports: Can only be assigned to/carry traffic from a single VLAN
                > Used to connect end devices to a switch
            > Trunk Ports: Carry traffic from multiple VLANs – used to connect switches
                > Will "tag" packets with the proper VLAN ID
    > VLAN tagging is used
        > As packets are sent from one switch to another over a trunk port
        > A “tag” is added to the Ethernet header with the VLAN ID
        > or if untagged, the switches assume it is on the “Native” VLAN
            > The Native VLAN is essentially a default VLAN 
            > Native VLAN can be defined by Admin
## Week 7 VLANs with VTP:
    >  VTP: VLAN Trunking Protocol
    > VLAN trunking protocol (VTP) allows a network administrator to manage VLANs on a central switch configured as a VTP server. 
    > The VTP server distributes and synchronizes VLAN information over trunk links to VTP-enabled switches throughout the switched network. 
    > This minimizes the problems caused by incorrect configurations and configuration inconsistencies when it done manually.
    > VTP Server, VTP Client, VTP Transparent
## Week 8 Port Security: 
    > What prevents someone from physically connecting to an open port in the network?
    > Cisco’s switchport security feature provides the option to restrict access to ports based on MAC address
        > Can be set Statically or dynamically
        > It is disabled by default 
    > Protect – data from unknown source MAC addresses are dropped; a security notification IS NOT presented by the switch
    > Restrict - data from unknown source MAC addresses are dropped; a security notification IS presented by the switch and the violation counter increments.
    > Shutdown – (default mode) interface becomes error-disabled and port LED turns off. The violation counter increments. Issues the shutdown and then the no shutdown command on the interface to bring it out of the error-disabled state.
    > Before configuring port-security features, place the port in access mode and use the switchport port-security interface configuration command to enable port security on an interface.
    > Switchport security cannot be used on Trunk Ports or Dynamic-Auto ports
## Week 9 Static Routing:
    > Routers are devices that transfer packets between different networks.
    > IP networks use the Net ID portion of the IP address to identify the specific network.
    > To determine where to send a packet, routers will consult a routing table that contains the forwarding guidelines that the router should follow.
        > Routing table entries require 4 pieces of information:
        > Network Address: The address of a network.
        > Subnet Mask: The subnet mask for the given network.
        > Next Hop: The IP address of a neighboring router it should send packets within the given network to.
        > Interface: The router's own physical interface that it can send the packet out of to reach the Next Hop.
    > Routing tables also have these: 
        > Distance (how many hops to the network)
        > Preference (if there are more than one entries for same route)  
    > Switching is Layer 2
        > Look at Layer 2 headers and monitor the MAC address
        > Switches keep track of MAC addresses and the ports they are on
        > Will forward packets to the appropriate port based on MAC
    > Routing is Layer 3
        > Builds table of Network IDs and the IP of the next router in that direction
        > Inspects packets for NetID of IP address and forwards to next router on the way
## Week 10 Multilayer Switching:
    > A multilayer switch is a network device that has the ability to operate at higher layers of the OSI reference model            
    > Not just Layer 2 (Data Link Layer) used by traditional switches. 
        > Inspects Layer 3 (IP addresses) in addition to Layer 2 (MAC) headers
    > A multilayer switch can perform the functions of a switch and that of a router at incredibly fast speeds. 
    > Multilayer switches use ASIC hardware circuits to perform routing functions. 
## Week 11 ACL And DHCP Snooping:
    > Access-list statements are packet filters that packets are 
        > compared against
        > categorized by
        > and acted upon accordingly. 
    > they can be applied to either inbound or outbound traffic on any interface
    > Router interfaces or Switched Virtual Interfaces (VLAN Interfaces) on MLS
        > Applying an access list causes the router to analyze every packet crossing that interface in the specified direction and take the appropriate action.
    > Access-lists provide basic firewall capabilities on Cisco Routers.
    > Two types: 
        > Standard: 
            > Apply to source IP address or Network Only. 
            > Layer 3 
        > Extended: 
            > Apply to source and destination IP address and/or network 
            > Can also create rule for TCP Ports
            > Layer 3 and  4
    > Rogue DHCP Server
        > If a malicious user sets up a DHCP server and it may respond faster than the legitimate DHCP server
        > Rogue server can set Default Gateway to a system controlled by the malicious user - and intercept traffic
            > Aka - Man-in-the Middle
    > DHCP Snooping:
        > Prevents Rogue DHCP Servers by specifying a trusted path to the official DHCP server
        > Protects against DHCP Starvation by limiting the # of Requests allowed to the server
        > Layer 2 Security Feature
        > Validates DHCP messages by acting like a firewall between untrusted hosts and trusted DHCP servers. 
        > Switch interfaces are configured as trusted or untrusted
        > Trusted interfaces allow all types of DHCP messages
        > untrusted interfaces allow only requests. 
        > Trusted interfaces are interfaces that connect to a DHCP server or are an uplink toward the DHCP server
## Week 12 SNMP & Syslog:
    > SNMP (Simple Network Management Protocol)
        > collecting/organizing information about managed devices on IP networks 
        > And also can modify that information to change device behavior.
        > SNMP is an application layer protocol that provides a message format for communication between what are termed, managers and agents
    > Components include
        > SNMP manager
        > SNMP agent
        > Management Information Base 
 
    > SYSLOG
        > Protocol for network devices to send event messages to a central logging server 
        > Syslog permits various Cisco devices (and some other non-Cisco devices) to send their system messages across the network to syslog servers


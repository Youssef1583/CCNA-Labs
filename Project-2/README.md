CCNA Lab 2 – Multi-Site Network Configuration, EIGRP, DHCP & Troubleshooting

📌 Description

This project is a practical Cisco Packet Tracer lab designed to apply and reinforce CCNA networking concepts through a multi-site network environment.

The lab focuses on router and switch configuration, IP addressing, Serial WAN connectivity, dynamic routing using EIGRP, DHCP configuration, ARP, connectivity testing, and network troubleshooting.

The project builds on the configuration and troubleshooting commands practiced in previous CCNA labs while introducing additional networking concepts and Cisco IOS commands.

---

🌐 Network Topology

The network consists of multiple sites connected through a central WAN environment.

Network Segments

- HQ Network: "172.16.1.0/24"
- Branch 1 Network: "192.168.1.0/24"
- Branch 2 Network: "192.168.2.0/24"
- Branch 3 Network: "192.168.3.0/24"

The routers are interconnected using Serial WAN connections.

Main Devices

- Cisco Routers
- Cisco 2960 Switches
- Multiple PCs / End Devices
- Serial WAN connections
- Central WAN Cloud (PT-Cloud)

---

🗺️ IP Addressing

Network| Gateway / Router IP| Purpose
"172.16.1.0/24"| "172.16.1.1"| HQ LAN
"192.168.1.0/24"| "192.168.1.1"| Branch 1 LAN
"192.168.2.0/24"| "192.168.2.1"| Branch 2 LAN
"192.168.3.0/24"| "192.168.3.1"| Branch 3 LAN
"10.1.1.0/24"| WAN addressing| Serial / WAN connectivity

---

⚙️ Basic Router Configuration

Basic Cisco IOS configurations were applied to the routers.

The configuration included:

- Entering Privileged EXEC mode
- Entering Global Configuration mode
- Configuring router hostnames
- Configuring enable secret
- Configuring VTY lines
- Setting VTY passwords
- Configuring router interface IP addresses
- Enabling interfaces using "no shutdown"
- Configuring Serial interfaces
- Configuring WAN connectivity

Basic Commands

enable
config t
hostname 

enable secret 

line vty 0 4

password ******

login

Interface Configuration

interface + (interface)

ip address + (ip-address) + (subnet-mask)

no shutdown

---

🔀 EIGRP Dynamic Routing

EIGRP was configured to provide dynamic routing between the different network segments.

The routers use EIGRP to exchange routing information and dynamically learn remote networks.

EIGRP Configuration

router eigrp 222

network + (network-address)

no auto-summary

The EIGRP process ID used in this lab is:

**** 222 ****

Removing a Network from EIGRP

The following command can be used to remove a previously configured network:

no network <network-address

---

🌐 DHCP Configuration

DHCP was configured to automatically assign IP addressing information to end devices.

The DHCP configuration provides:

- IP addresses
- Network / subnet information
- Default gateway
- DNS server

DHCP Configuration

ip dhcp pool <pool-name>
network <network-address> <subnet-mask>
default-router <gateway-ip>
dns-server 8.8.8.8

Example

ip dhcp pool HQ
network 172.16.1.0 255.255.255.0
default-router 172.16.1.1
dns-server 8.8.8.8

This allows devices in the network to receive their IP configuration automatically instead of being configured manually.

---

🔗 Serial & WAN Configuration

Serial interfaces were configured to establish communication between the routers through the WAN environment.

The lab also introduced Frame Relay encapsulation on the Serial interface.

Frame Relay Configuration

interface Serial <interface-number>
encapsulation frame-relay

Serial connectivity was tested using Ping to verify communication between the connected routers.

---

🔍 ARP & Address Resolution

ARP was used to examine the relationship between IP addresses and MAC addresses inside the local network.

Display ARP Table

show arp

The command displays the router's ARP table and helps identify the MAC address associated with a known IP address.

ARP information is useful when troubleshooting Layer 2 and Layer 3 connectivity problems.

---

📡 Broadcast Testing

Broadcast connectivity was also tested using the broadcast address of the local network.

Example

ping 172.16.1.255

Broadcast testing helps demonstrate how broadcast traffic behaves within a local network.

---

🔍 Troubleshooting & Verification

Several Cisco IOS commands were used throughout the lab to verify configurations and troubleshoot connectivity.

Check Interface Status

show ip interface brief

Used to quickly verify:

- Interface IP addresses
- Interface status
- Protocol status

Check CDP Neighbors

show cdp neighbors

Used to discover directly connected Cisco devices.

Display Detailed CDP Information

show cdp neighbors detail

Provides additional information about neighboring Cisco devices and their interfaces.

Check Routing Table

show ip route

Used to verify directly connected networks and dynamically learned routes.

Check Routing Protocols

show ip protocols

Used to verify routing protocol configuration and routing parameters.

Display ARP Table

show arp

Used to verify IP-to-MAC address mappings.

---

🧪 Connectivity Testing

Connectivity between routers and end devices was verified using several testing commands.

Ping

ping <IP-address>

Used to test reachability between network devices.

Telnet

telnet <IP-address>

Used to test remote access to configured routers.

Traceroute

traceroute <IP-address>

Used to identify the path taken by packets through the network.

Broadcast Ping

ping <broadcast-IP>

Used to test broadcast behavior within a local network.

---

💾 Configuration Saving

After completing the configuration and testing, the router configurations were saved using:

write

This ensures that the configured settings are preserved.

---

🎯 Skills Practiced

This lab helped me practice and strengthen the following CCNA skills:

- Cisco IOS
- Router Configuration
- Switch Configuration
- IP Addressing
- Subnetting
- Interface Configuration
- Serial WAN Connectivity
- Frame Relay Encapsulation
- EIGRP
- Dynamic Routing
- DHCP
- ARP
- Routing Tables
- CDP
- Telnet
- Ping
- Traceroute
- Broadcast Testing
- Network Troubleshooting
- Configuration Verification

---

🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS

---

📚 Project Level

Intermediate – CCNA Networking

This lab was created as a practical exercise to reinforce previously learned CCNA concepts and introduce additional networking technologies such as EIGRP, DHCP, ARP, and Frame Relay.

The project demonstrates the practical process of configuring, testing, verifying, and troubleshooting a multi-site Cisco network.

---

🚀 Learning Outcome

Through this lab, I gained more practical experience working with Cisco IOS and learned how different networking technologies work together in a multi-site environment.

The lab also improved my ability to:

- Configure routers and interfaces
- Establish WAN connectivity
- Configure dynamic routing
- Provide automatic IP addressing using DHCP
- Analyze ARP information
- Verify routing information
- Test end-to-end connectivity
- Troubleshoot network connectivity issues
- Verify and save Cisco configurations

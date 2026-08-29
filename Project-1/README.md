CCNA Lab 1 – Basic Router Configuration, RIPv2 & Troubleshooting

📌 Description :

This is a simple Cisco Packet Tracer lab created to practice fundamental CCNA networking concepts.

The project focuses on basic router configuration, interface configuration, IP addressing, RIPv2 dynamic routing, connectivity testing, and network troubleshooting.

The topology is intentionally simple to provide a practical environment for applying the concepts learned during CCNA studies.

---

🌐 Network Topology

The topology consists of:

- 3 Cisco Routers
- 2 Cisco Switches
- 2 Company Branches
- 1 Core Router
- Serial connections between routers
- End devices connected to the switches

---

⚙️ Router Configuration

Basic configurations were applied to all routers, including:

- Entering Privileged EXEC mode
- Configuring router hostnames
- Configuring "enable secret"
- Configuring VTY lines for Telnet access
- Setting VTY passwords
- Configuring IP addresses on router interfaces
- Activating interfaces using "no shutdown"
- Configuring the required Serial link speed/clock rate

Basic Commands

enable

configure terminal

hostname 

enable secret <password>

line vty 0 4

password 

login

---

🔀 RIPv2 Configuration

RIPv2 was configured on all routers to enable dynamic exchange of routing information between the networks.

router rip

version 2

no auto-summary

network + (network-address) 

---

🔍 Troubleshooting & Verification

Several Cisco IOS commands were used to verify the configuration and troubleshoot the network.

Check Interface Status

--> show ip interface brief

Used to verify interface IP addresses and their status.



Check Directly Connected Cisco Devices

--> show cdp neighbors


Display Detailed CDP Information

--> show cdp neighbors detail


Check Routing Table

--> show ip route

Used to verify the routes learned by the routers.


Check Routing Protocols

--> show ip protocols

Used to verify the RIPv2 configuration and routing parameters.

---

🧪 Connectivity Testing

Connectivity between devices was tested using:

Ping

---> ping + (IP-address)

Used to verify connectivity between network devices.

Telnet

---> telnet + (IP-address)

Used to test remote access and connectivity to the routers.

Traceroute

---> tracert + (IP-address)

Used to verify the path taken by packets through the network.

---

💾 Configuration Saving

After completing the configuration and testing the network, the router configurations were saved using:

---> wr

---

🎯 Skills Practiced

This lab helped me practice:

- Cisco IOS
- Router Configuration
- IP Addressing
- Interface Configuration
- Serial Links
- RIPv2
- Routing Tables
- CDP
- Telnet
- Ping
- Traceroute
- Network Troubleshooting
- Configuration Verification

---

🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS

---

📚 Project Level

Beginner – CCNA Fundamentals

                                ----->>>This project was created as a practical exercise to apply the networking concepts learned during CCNA studies.<<<-----

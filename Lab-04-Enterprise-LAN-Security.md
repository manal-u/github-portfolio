\# Lab 04: WBMUD Enterprise Network \& Security Lab



\*\*Course:\*\* IT 520  

\*\*Name:\*\* Manal Nasser M Alessa  

\*\*Date:\*\* 30-03-2026  



\---



\## Introduction



Winslow Bay Municipal Utility District (WBMUD) represents a critical infrastructure environment responsible for water distribution and wastewater treatment services. Because these systems directly affect public health and safety, they are attractive targets for cyberattacks. This lab focused on designing a segmented enterprise network that separates IT operations, OT systems, remote infrastructure, and a simulated external threat environment. The lab also evaluated the security implications of common protocols across the OSI model.



The lab objectives included building a functional routed network using OSI Layers 1 through 3 and analyzing protocol security at Layers 4 through 7 through comparisons of TCP vs UDP, HTTP vs HTTPS, and SSH vs Telnet.



\---



\## Part 1 – Network Architecture \& OSI Layers 1–3



The network was built using four separate environments:



\- \*\*IT Operations (10.1.10.0/24):\*\* Administrative workstations and user systems

\- \*\*OT Network (192.168.50.0/24):\*\* SCADA devices and web server

\- \*\*Remote Pump Station (172.16.5.0/24):\*\* Remote operational infrastructure

\- \*\*DMZ (203.0.113.0/24):\*\* Simulated external attacker environment



Routers were used to segment each network and maintain separation between security zones. Static routing enabled communication between the required segments while preserving the network boundaries between IT, OT, and remote operations.



\---



\## Physical Layer – OSI Layer 1



!\[Network Topology](Network Topology.png)



The Physical Layer represents how data moves across the physical medium, including cables, ports, interfaces, and the hardware connections between devices. In this topology, routers, switches, workstations, SCADA devices, the web server, and the remote pump controller were physically connected to establish communication paths. Without these physical links, no upper-layer communication would be possible.



\---



\## Data Link Layer – OSI Layer 2



\### Switch 1 MAC Address Table

!\[MAC Address Table S1](MAC Address Table S1.png)



\### Switch 2 MAC Address Table

!\[MAC Address Table S2](MAC Address Table S2.png)



\### Switch 3 MAC Address Table

!\[MAC Address Table S3](MAC Address Table S3.png)



OSI Layer 2 handles frame-based communication within a local network using MAC addresses. Switches learn MAC addresses dynamically by observing the source MAC addresses of incoming frames and storing them in a MAC address table. This allows the switch to forward traffic only to the correct port instead of broadcasting it to all ports, which improves network efficiency and reduces unnecessary traffic within the local segment.



\---



\## Network Layer – OSI Layer 3



\### Router R1 Interface and Routing Table

!\[IP Interface and IP Route R1](IP Interface and IP Route R1.png)



\### Router R2 Interface and Routing Table

!\[IP Interface and IP Route R2](IP Interface and IP Route R2.png)



\### Router R3 Interface and Routing Table

!\[IP Interface and IP Route R3](IP Interface and IP Route R3.png)



OSI Layer 3 is responsible for logical addressing and packet routing between networks. Routers use IP addresses, subnetting, and routing tables to determine the best path for packet delivery between the IT, OT, and remote network segments. Static routes were configured to allow controlled communication between these different zones while preserving segmentation and supporting defense-in-depth.



\---



\## Connectivity Verification



\### Ping Test 1

!\[Successful Ping Test 1](Successful Ping Test 1.png)



\### Ping Test 2

!\[Successful Ping Test 2](Successful Ping Test 2.png)



\### Ping Test 3

!\[Successful Ping Test 3](Successful Ping Test 3.png)



Connectivity testing showed successful communication between devices in the IT, OT, and remote networks with 0% packet loss. This confirmed that the IP addressing, subnet masks, default gateways, physical connections, and static routing were configured correctly.



Common causes of failure in this stage could include incorrect subnet masks, missing static routes, wrong default gateway settings, or administratively down router interfaces. In this lab, no major troubleshooting changes were required because the network configuration functioned correctly during validation.



\---



\## Part 2 – Protocol Security \& OSI Layers 4–7



The lab analyzed how transport and application protocols affect enterprise security. The OT web server was used to demonstrate HTTP over TCP port 80 and HTTPS over port 443, while secure remote administration was implemented through SSH on the routers.



\---



\## Transport Layer Security – OSI Layer 4



A TCP connectivity test was performed from an IT workstation to the OT web server using Telnet on port 80. The successful connection showed that the routed network allowed the establishment of a TCP session between the client and the server.



TCP provides greater security visibility than UDP because it uses a three-way handshake consisting of SYN, SYN-ACK, and ACK. This process creates a stateful connection that can be monitored by firewalls and intrusion detection systems. Security tools can log connection attempts, observe session states, and identify suspicious behavior more effectively.



UDP, by contrast, is connectionless and sends datagrams without establishing a formal session. Although UDP is faster and has lower overhead, it provides less session visibility for monitoring tools. This makes it more difficult to identify abnormal traffic patterns compared with TCP. In Packet Tracer, SNMP over UDP port 161 could not be fully demonstrated because the available server device did not provide complete SNMP configuration support, so UDP analysis was discussed conceptually.



OSI Layer 4 manages end-to-end communication using transport protocols such as TCP and UDP. TCP emphasizes reliability, sequencing, and state tracking, while UDP emphasizes speed and simplicity.



\---



\## Application Layer Security – HTTP vs HTTPS



\### Browser Showing HTTP Access

!\[Browser showing HTTP access](Browser showing HTTP access.png)



\### Browser Showing HTTPS Access

!\[Browser showing HTTPs access](Browser showing HTTPs access.png)



HTTP sends data in plaintext, which means an attacker could potentially intercept or read information exchanged between a client and server. This makes HTTP vulnerable to man-in-the-middle attacks, packet interception, and credential exposure if sensitive information is transmitted.



HTTPS protects web communication by using TLS/SSL encryption. This encryption protects confidentiality and integrity while also helping verify the identity of the server. As a result, HTTPS is much more secure than HTTP for enterprise and critical infrastructure environments.



HTTPS is generally treated as an Application Layer protocol because it secures HTTP traffic, but TLS conceptually spans the Presentation and Session functions while operating over TCP at the Transport Layer. In practical networking, HTTPS is understood as secure web communication at Layer 7 over Layer 4 transport.



\---



\## Secure Remote Management – SSH vs Telnet



!\[SSH Connection](SSH Connection.png)



SSH was configured on the routers to provide secure remote administrative access. The routers were set up with hostnames, domain names, local user credentials, RSA keys, and VTY settings that allowed SSH access only.



Telnet is insecure because it sends usernames, passwords, and session traffic in plaintext. An attacker monitoring the network could intercept credentials and gain unauthorized access. SSH replaces Telnet in enterprise environments because it encrypts authentication and management traffic, protecting both credentials and session data from eavesdropping and tampering.



This is especially important in environments such as water and wastewater infrastructure, where unauthorized administrative access could affect operational systems and public safety.



\---



\## OSI Model Mapping Summary



!\[OSI Mapping Table](OSI Mapping Table.png)



| Activity | OSI Layer | Explanation |

|----------|-----------|-------------|

| Physical topology and cabling | Layer 1 | Physical media, interfaces, and signal transmission |

| Switch MAC address tables | Layer 2 | MAC-based local forwarding of frames |

| IP addressing | Layer 3 | Logical addressing of hosts and interfaces |

| Static routing | Layer 3 | Packet forwarding between different networks |

| Ping verification | Layer 3 | Network reachability testing using IP |

| TCP communication | Layer 4 | Reliable, connection-oriented transport |

| UDP concept / SNMP | Layer 4 | Connectionless transport |

| HTTP access | Layer 7 | Standard web communication |

| HTTPS access | Layer 7 | Encrypted web communication using TLS |

| SSH remote management | Layer 7 | Secure remote administrative access |



\---



\## Reflection



The study demonstrated the exact connection between network architecture and cybersecurity through its application to research sites which included water and wastewater facilities that required high security standards. I observed that WBMUD developed higher security effectiveness through its decision to divide its IT and OT and remote operational systems into distinct components. The implementation of segmentation creates operational boundaries which restrict an attacker from moving across a compromised workstation to access vital SCADA and pump control system operations. The network operates better when treated as a network with multiple distinct segments.

The experiment proved that the OSI model remains relevant for modern applications. Layer 2 demonstrated how switches utilize MAC addresses to direct network traffic to specific destinations while Layer 1 provided instructions for building the network through correct cable and device placement. The company used IP addressing and routing in Layer 3 for secure communication between its commercial and operational systems. The protocol research discovered that different communication methods provide various levels of security protection at their most secure points. The stateful handshake of TCP enables easier network monitoring compared to UDP. HTTPS and SSH provide essential encryption protections which HTTP and Telnet lack.

The exercise demonstrates that security needs multiple protective measures because no single device or protocol can deliver complete protection. Multiple protective measures including segmentation and controlled routing and secure management protocols and encrypted communications create security solutions that protect systems from threats. The choices made within actual utility setups directly impact how the public perceives trustworthiness and safety and operational strength of the system. The laboratory experience enabled me to use theoretical networking knowledge to understand actual security practices employed by organizations which proved beneficial for my future engineering work and academic studies.






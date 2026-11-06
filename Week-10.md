## **Network** **Security**

* Common Networking Components:
 * Data: What is being sent
 * Host/Receiver: Where the data is sent from/goes
 * Medium: How the data is transmitted (wired/wireless)
 * Protocol: A set of rules that standardize device communication

* Common Network Topologies:
 * Bus: uses a single cable all data travels through
 * Ring: all network wraps around with a circular direction of traffic
 * Star: uses a single network device to centralize network traffic
* Other types of Network Topologies:
 * Mesh: a topology consisting of redundant connections
 * Hybrid: a combination of multiple topology types

* Common Network Types:
 * PAN (Personal Area Network): bluetooth
 * LAN (Local Area Network): PC1 to PC2
 * WAN (Wide Area Network): A connection of multiple LANs
 * MAN (Metropolitan Area Network): The entire city of Burlington

* OSI Model:
1. Physical layer
2. Data Link layer
3. Network layer
4. Transport layer
5. Session layer
6. Presentation layer
7. Application layer

Network threats:
* Internal: out of date security, employees
* External: nation state, cyber criminals

Common Terms:
* Vulnerability: any weakness in the network and devices (networking devices, security devices, protocols, weak policies, improper configuration)
* Threat: what can go wrong because of the exploit of vulnerabilities or attacks on assets
* Attack: unauthorized action with intent to cause damage, hinder, or breach security

* Protocols have:
1. Name (HTTP, HTTPS, DNS, SSH, SMTP, etc.)
2. RFC # (2616, 2818, 1035, 4253, 5321)
3. Default Port # (80, 443, 53, 22, 25)
4. TCP (guaranteed delivery) or UDP (faster)
5. Purpose

* TCP 3-Way Handshake:
 * PC-1: sends a SYN request, asking for permission to connect
 * PC-2: responds with a SYN/ACK if open for connection
 * PC-1: sends ACK to then begin the connection

* Networks are attacked with the following information: Network layout (topologies), hardware/software, configuration settings, open ports + service, vulnerabilities, but it begins with reconnaissance.
* Types of Network Attacks:
 * Denial of Service (DoS): One source is used to take down or slow services (difficult to do now) (Example: sending an IP packet larger than the limit of 65536 bytes, causing a system error)
 * Distributed Denial of Service (DDoS): Multiple sources are used to take down or slow services (Example: a massive group of botnet computers requesting a resources at once, past a network's limit)
 * _DDoS_ _and_ _the_ _3_ _Way_ _Handshake:_ SYN Floods: attacker sends a bunch of 'junk' SYNs (not meant for communication), but does consume network/system resources & blocks others from actual communications.
 * _DDoS_ _and_ _the_ _role_ _of_ _TTL:_ TTL Floods: time to live floods involve the attacker manipulating the IP headers TTL field which will aid in overwhelming the system. Attackers also may user shorter TTLs to force frequent routing updates.
 * Smurf Attacks: Lots of little ICMP packets with spoofed IP sent to multiple computers then all sent to a victim at once.
 * AITM/MITM (Adversary in the Middle/Man in the Middle): adversary takes advantage of weak encryption to insert themselves between a source and destination. This would intercept communications, allowing attackers to read, delete, or alter data before reaching its destination
 * Spoofing: a device on a network claims a fake source or destination address
 * Tunneling: bypassing network traffic control (SSH, VPN, etc)
 * Session Hijacking: attacker takes over a valid session between the user and the server.

### Implement Defense in Depth
* Firewalls
* Network segmentation
* Subnets
* VLANs
* Session Management
* Admin accounts = admin work only
* Change all default configurations!
* Create and enforce clear and appropriate security policies (ex: password requirements), User/employee training (ex: avoid phishing emails)

* [Nmap Lab](https://github.com/laylaswift-droid/SEC-250/blob/main/Nmap%20Lab.docx)
* [Network Security Lab](https://docs.google.com/document/d/1U5ik1BFJyQyqi_tL6rhHF_-Uc8TAIdtH/edit?usp=drive_link&ouid=105433708443993343912&rtpof=true&sd=true)




## **Firewalls** **and** **IDS/IPS**

* Some items affecting CIA in Network Security are Network Access attacks, DoS/DDoS Attacks, and reconnaissance attacks.

* Historically, networks were closed and limited to known machines.
 * Open networks add more flexible connections, but need better security.
 * Same controls applied in a different way:
1. Door, key, and lock = firewalls
2. Passwords & visa = access cards & biometrics
3. Surveillance & guards = IDS/IPS
4. Escorting guests = VPNs

### 3 Basic Firewall Functions
1. Packet Filtering: The firewall inspects every packet, then compares it to the filtering rules. Does not remember the network state, also known as a Stateless Firewall.
2. Stateful Packet Filtering: Tracks the network state for all entries and exits.
3. Application Level Gateways (proxy): Looks at packets for almost all transport layers, where the others look only at layers 2 and 3.

* How does packet filtering work?
1. Start
2. Read the header of the packet
3. Read filtering rule
4. Rule matches?
5. Decides whether to...
6. Log the packet details and forward, or drop the packet and deny

* Packet Filtering usually permits or denies network traffic based on:
 * Source and destination IP addresses
 * Protocols such as TCP, UDP, or ICMP
 * Source and destination TCP or UDP port addresses
 * IP fragmentation flag
 * Direction of packet (inbound or outbound)
 * Physical network interface

* IPv4 headers contain: IP Source Address, IP Destination Address, and IP Protocol
* TCP packet headers contain: Source port, Destination port, Flags Field

* Packet Filtering Firewall Rules examples:
1. Allow email and HTTP services, but block services formatted as TFTP and Telnet.
2. Block all incoming connections from outside systems except for SMTP connections.
3. Allow port 443 for all service destination addresses.

* Pros and Cons to Packet Filtering:
**Pros**
* Simple rules to create individually (allow or deny)
* Strategically placed packet filter firewalls can protect an entire network
* Packet filtering is widely available as Access Control Lists (ACL)
**Cons**
* Requires the right strategy to configure it right globally
* Once configured, it's difficult to test all rules work correctly
* Doesn't remember the network state of previous packets (vulnerable to spoofing attacks)

* Application Level Gateways (App Proxy)
 * Inspects packets from Data Link to the App Layer, then determines whether or not to let it through.
* Pros and Cons to App Level Gateways:
**Pros**
* Denies direct connections between internal and external
* User-level authentication
* Inspected up to Application Layer
**Cons**
* Takes more CPU + RAM
* Slower
* Doesn't support every application protocol
* New applications need new proxies

### Firewall Deployment Architectures:
1. Bastion Host: Single boundary, Firewall between networks
2. Staging Area (DMZ): Separates trusted network from internet, Filters DMZ traffic
3. Multiple Firewalls: Allows for further control and security

* Firewall Best Practices: (TEST all Rules multiple times!!)
1. Block: 
 * Inbound traffic from non-authenticated systems
 * Inbound ICMP
 * Inbound SNMP
 * Inbound and outbound traffic from private addresses
 * Traffic by default, then add services as needed
 * Logging and Monitoring
 
### Intrusion Detection/Prevention Systems (IDS/IPS)
* Intrusion Detection & Prevention Systems complete Firewall setups by inspecting traffic.
* IDS/IPS Terms (True Positives, True Negatives, False Positives, False Negatives)

* Types of IDS:
1. Host-Based: Single system, software-based (single point of failure (SPOF) and takes up resources
2. Network-Based: 
**Pros**
* Same set-up as Host-based
* Sensor devices alert for network attacks via central IDS device
**Cons**
* Far larger, greater visibility
* Takes more network bandwidth
* Longer time to get rid of False Positives

* Detection Methods:
1. Signature-Based: Only detects known threats, simplest detection method
2. Anomaly-Based: Based on normal network behaviour, looks for things that break the pattern
 * Qualities of Effective Anomaly-Based IDS: Include a robust baseline profile for the entire network and segments (Examples: web app remote logins by specific users, specific acceptable password design, traffic for peak and non-peak hours, connectivity patterns, mobile external networks, etc.)

* Types of Anomaly
1. Protocol Anomaly: Looks for unusual, incorrect, or illegal requests and formats in protocols and RFCs (Examples: Corrupt checksum, misuse of protocol and protocol service, unusual TCP segmentation and flags, protocol on non-standard port)
2. Statistical Anomaly: Works from a baseline profile for network traffic.

* Responses by IPS
 * Block/Deny the next packet
 * Terminate network session via reset
 * Drop packet from source
 * Re-configure the Firewall

* Deploying IDS/IPSs
 * Detective/Passive
 * SPAN mode: Watches via a switch SPAN port(s)
 * Tap Mode: Watches via Tap Device
 * In-line Mode: Placed in front of network traffic and watches (use two in-line devices)

[Firewall Lab](https://docs.google.com/document/d/1CumLQsdOkicXo__83RQg1kgX1cHp_TuwHoZ_AJ25Njc/edit?usp=drive_link)





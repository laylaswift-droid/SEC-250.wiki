## **VPNs**

* Securing Networks
 * Two main ways for organizations to connect their networks with outside partners/vendors and internal remote staff:
1. Dedicated Leased Lines: WAN connections that are non-shared and physically private, expensive, and not always the best option for an organization.
2. Shared network bandwidth (with existing lines): Public WAN connections. How do we ensure confidentiality on a public network?

* Virtual Private Networks: create a 'virtual' tunnel connection routed through the internet from a company's trusted network to the remote office/workstation.
1. VPN encrypts data before passing through the tunnel to ensure CONFIDENTIALITY
2. Data INTEGRITY and AUTHENTICITY are also maintained before creation of the tunnel.
3. VPN does not impact AVAILABILITY.
 * Advantages: cost savings, secure remote access, seamless integration, extranet connections, low maintenance.

* Types of VPN
1. Remote Access (host-to-site): Connections between the user and the LAN. Remote employees use their VPN client to connect to the corporate LAN once they connect to the internet.
2. Site-to-Site (Intranet and extranet): Connects one LAN to another LAN over the Internet. A tunnel is created between 2 VPN gateways. VPN gateways handle authentication, network traffic encryption, and integrity. Once a VPN gateway receives encrypted data, it strips headers, decrypts content, and relays unencrypted data toward the target host inside the trusted VPN.
 * Types of Site-to-Site VPN:
1. Intranet-based: Creates a 'single internal LAN' within an organization across different locations and LANs using VPNs.
2. Extranet-based: Multiple organizations create additional, but limited, network access between themselves to share certain resources and access.

* VPNs and Firewalls
 * Can be deployed separately, but combining VPNs and firewalls ensures only authorized apps and users can access information. 
1. Traffic comes through the firewall first
2. Only authenticated traffic enters the VPN tunnel
3. Proper policy and access control

* VPN Protocols (PPTP, L2TP, OpenVPN, IKEv2/IPsec, WireGuard, SSTP, SoftEther, SSL/TLS VPN)
 * VPNs support secure communication over public networks. Each party should know the following so it can transmit information securely.
1. How they securely communicate.
2. How they encrypt data
3. How they exchange decryption keys

 * A VPN Connection has two phases:
1. Both parties establish a secure connection by identifying themselves as genuine parties and exchanging keys to support data encryption/decryption and data integrity.
2. Data transfer happens with encrypted data, where only the two parties know the keys.

 * For a secure connection, VPN protocols should support tunneling, data authentication, data integrity, data encryption, and anti-replay services.

* Tunneling: Encapsulation of one type of data packet within another data packet. Ex: An IP packet is wrapped around PPTP & transmitted.
* Data Authentication guarantees the authenticity of the two parties communicating with each other. (Integrity and Availability)
* Anti-Replay Services: Prevent adversaries from intercepting and changing packets. It's usually done by assigning a unique sequence number to each encrypted packet.
19:15




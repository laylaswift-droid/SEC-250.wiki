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
* Network Data Encryption: Implementations of VPNs are based on one of the following products. 

1. Site-to-site: 
 * Internet Protocol Security (IPSec)
 * Generic Routing Encapsulation (GRE)
 * Multi-Protocol Label Switching (MPLS)
2. Remote Access:
 * Point-to-Point Tunneling Protocol (PPTP)
 * Layer Two Tunneling Protocol (L2TP)
 * Cisco L2F
 * SSL/TLS

* Point-to-Point Protocol (PPP): Full-duplex simulations and bidirectional operation mean two directly connected network nodes can transmit and receive packets simultaneously. Initially designed for ISPs to service dial-in lines. Needed to assign addresses and authenticate users. 
 * Delivered in order
 * Two separate channels
 * Common solution for easy connections
* Point-to-Point Tunneling Protocol (PPTP): allows PPP to be tunneled through IP networks. It provides congestion control and encryption to PPP packets.
* Death of PPTP: PPTP is considered an obsolete protocol due to unfixable vulnerabilities in its MS-CHAPv2 authentication and MPPE encryption, which can be cracked in hours.

* Layer Two Tunneling Protocol (L2TP) is an extension of PPTP. Connections consist of two items. While L2TP tunnels & connects, it does _NOT_ authenticate or encrypt data.
1. Tunnel
2. Session
* Adding IPSec to L2TP: L2TP is paired with Internet Protocol Security (IPSec), which runs on Layer 3 of the OSI model. IPSec is a Protocol Suite, or multiple protocols packaged together.
 * Main Functions: Authentication, Encryption, and Key Management. The IPSec architecture includes security protocols (AH and ESP), security associations (what they are, how they work, how they are managed, and associated processing), and Key management (manual and automated via the Internet Key Exchange (IKE).
 * Main Security protocols: Authentication Header (AH) and Encapsulating Security Payload (ESP). Together, AH and ESP provide the full set of IP security features, and they are configured in a data structure called a Security Association (SA).
 * AH and ESP both have main modes: Tunnel mode and Transport Mode (host-to-host)
 * Authentication Header (AH) provides authentication of the origin and integrity of the datagram transported between two systems. AH uses a special hashing algorithm and a unique key known only to the sender and receiver; this helps set up a Security Association (SA). Does _NOT_ encrypt!
 * Encapsulating Security Protocol (ESP) can be used alone or with AH. Encryption algorithms are specified by the SA during the negotiation phase. ESP is designed for use with symmetric encryption algorithms (DES, 3DES, RC5, RC4, & AES). ESP uses a shared key to encrypt and decrypt data, which the two parties exchange.
* IPSec - Internet Key Exchange (IKE): Before secure transmission can begin, both the sender and receiver need to negotiate keys, which are defined in a Security Association (SA). 
 * AH is used for authentication and integrity; ESP is used for privacy. Both parties exchange 'secret' keys.
 * Exchange of keys happens through a protocol called Internet Key Exchange (IKE). In summary, IKE uses asymmetric keys to establish a secure connection, which then exchanges a shared symmetric key for IPSec.
* Final: VPNs
1. Most medium- to large-sized organizations have VPNs, so it's extremely useful to know how they work.
2. VPNs are useful for working remotely, traveling, or for privacy.
3. VPNs can also be used inside another VPN to make the connection even more secure, but at the cost of network speed.

* [VPN Lab](https://docs.google.com/document/d/1GCd5t83DEV0vnE_Z65EodbZtfUDHJgqa6w1m2FQIoJU/edit?usp=drive_link)
* [WireGuard Survey](https://docs.google.com/document/d/1TdKhINBunzq-oDkGKEsgjLMrE5Oyj7sP8fTAVvogWqE/edit?usp=drive_link)






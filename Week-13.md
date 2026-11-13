## **Remote** **Access**

### Why Remote Access?
* Although remote access may seem insecure, it is often necessary for quick response time. _Remote_ _access_ _is_ _only_ _as_ _insecure_ _as_ _you_ _make_ _it_
* Two main protocols used for remote access:
1. SSH
2. RDP
* Authentication: Username, password, passphrase

### Telnet
* Text-based network protocol and application that connects a client and server between terminals.
* Telnet:
1. Does not include encryption
2. Is the predecessor for SSH
3. Requires Shell access
4. Runs from CLI
5. Connects by default to port 23

### SSH vs RDP
1. SSH: Default port TCP 22
 * Encryption: Asymmetric (key exchange) + Symmetric (session)
 * Interface: Command Line
 * Primary OS: Linux
 * Bandwidth: Low
 * Common Use: Server Admin
 * Attack Surface: Brute force
2. RDP: Default port TCP/UDP 3389
 * Encryption: Symmetric (RC4)
 * Interface: Graphical
 * Primary OS: Windows
 * Bandwidth: High
 * Common Use: Desktop support
 * Attack Surface: Bluekeep, weak passwords

### How SSH Works
* Shell Secure Protocol (SSH) runs on TCP/IP and utilizes asymmetric encryption to ensure the connection is secure. When network monitoring in Wireshark, the data remains encrypted due to being asymmetric. You need a private and public key, which Wireshark does not have.
### SSH Security Breakdown
* Common Attack Methods:
1. Brute Force Attacks: Use of automated tools such as Hydra to brute force and SSH connection.
2. Credential Stuffing: Using leaked credentials to gain access.
3. Default Credentials: Not changing or modify the default set-up credentials.
4. Man-in-the-Middle: An intercept of the SSH connection to capture session data or credentials.
5. Older SSH Versions: Out of date versions leaves vulnerabilities open within the system.
* Defense Measures:
1. Use SSH Key Authentication: Asymmetric, Symmetric, Hashes
2. Disabling Root Login: Prevent direct access to root account and force elevation of privileges via sudo.
3. Changing Default port from 22: Change to a higher non-standard port.
4. Implementing fail2ban: Python based intrusion prevention.
5. MFA and Stronger Passwords: Extra layer of security for connections.

### RDP Security Breakdown
* Historical Exploits and Vulnerabilities:
1. DejaBlue: A vulnerability found within certain Windows workstation/server versions.
2. Blue Keep: Another vulnerability in older Windows versions enabling malware to spread without user action.
3. General Credential Theft: Access to a users RDP login allows for complete remote access to machines and resources.
* Defense Measures:
1. Utilize RDP Gateway or VPN: Hides the RDP port via a required VPN.
2. Restrict by IP/User Groups: Create firewall rules only allowing RDP from specific IPs or defined Admin Groups.
3. Enable Network Level Authentication: Requires users to authenticate before a live RDP session is created.
* MFA and Zero Trust for RDP:
1. MFA
 * Adds extra layers of security onto login credentials.
 * Does not prevent lateral movement by threat actors.
 * Provides backup authentication.
2. Zero Trust
 * Verifies every device and user.
 * Assumes all devices and users are threats, acts accordingly.
 * Prevents lateral movement by threat actors.
 * Enforces on-site security for remote connections.

### Remote Access Tools
1. PuTTY: A GUI based SSH client. Used to remotely access and use workstations. Along with being free it also works with both Windows ande Linux based systems.
2. Remote Desktop Connection: Microsoft's remote access application. Can be used to remotely access Windows and Linux machines. The program was made to run on Windows.
3. Remmina: A Remote desktop client for use on Linux OS. Used to Remote Access into Windows machines. Specifically made for Linux users. Offers a lot of customization and flexibility.

### Network Traffic Analysis
* Importance of Network Analysis:
 * Identify suspicious traffic patterns
 * Recognize lateral attack movement
 * Timeline incident activity
 * Detect indicators of compromise (IOCs)
* Wireshark Objectives:
 * Identify ports 22 and 3389 in live traffic
 * Observe encrypted traffic and remote access patterns
 * Understand protocol handshakes
 * Practice display filters

### Wireshark Display Filters
* Use && for AND, || for OR, ! for NOT when combining filters.
1. Filter Operation (**All** traffic with a specific IP): Filter Syntax (ip.addr == 192.168.1.100)
2. Filter Operation (Traffic **from** specific IP): Filter Syntax (ip.src == 192.168.1.100)
3. Filter Operation (Traffic **to** a specific IP): Filter Syntax (ip.dst == 192.168.1.100)
4. Filter Operation (**All** SSH traffic): Filter Syntax (tcp.port == 22)
5. Filter Operation (**All** RDP traffic): Filter Syntax (tcp.port == 3389)

### Log Analysis
1. Windows
 * Saved to Event Logs: ID 1149 (RDP Connection Attempt), ID 4624 (Successful Logon)
 * 1149 always precedes 4624 for RDP. If 4624 does not follow 1149, then the connection failed.
2. Linux
 * Modern Systems save to: journalctl -u
 * Older systems save to: auth.log

### Career Applications
1. SOC Analysts
 * Monitor SIEM alerts and logs
 * Investigate suspicious access
 * Identify potential attacks live
2. Penetration Testers
 * Test security configurations
 * Attempt credential attacks
 * Exploit misconfigurations
3. Digital Forensics
 * Analyze network captures
 * Timeline connection
 * Extract Authentication logs
4. System Administrator
 * Manage remote servers
 * Configure Services and accounts
 * Implement access controls

### Lab Prep and Troubleshooting
1. No connection to PuTTY: Check SSH service running on Kali
2. Connection timeouts: Verify proper IP address
3. Host Key verification failed: Accept key fingerprint
4. Authentication fails: Double-check credentials
5. Remmina unable to connect: Verify RDP is enabled and firewall rule is made
6. Account Restrictions: Verify user has remote connection permission.

* [Remote Access Lab](
* [Controls]( 
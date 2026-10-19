## **Firewalls**

* Some items affecting CIA in Network Security are Network Access attacks, DoS/DDoS Attacks, and reconnaissance attacks.

* Historically, networks were closed and limited to known machines.
 * Open networks add more flexible connections, but need better security.
 * Same controls applied in a different way:
1. Door, key, and lock = firewalls
2. Passwords & visa = access cards & biometrics
3. Surveillance & guards = IDS/IPS
4. Escorting guests = VPNs

# 3 Basic Firewall Functions
1. Packet Filtering: The firewall inspects every packet, then compares it to the filtering rules. Does not remember the network state, also known as Stateless Firewall.
2. Stateful Packet Filtering: Tracks the network state for all entries and exits.
3. Application Level Gateways (proxy): Looks at packets for almost all transport layers, where the others look only at layers 2 and 3.



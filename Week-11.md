## **Data** **Backups** **&** **Cloud** **Computing**

### Backups
* First line of defense for crashed systems, lost data, e-discovery, and recovery efforts after breaches and malware attacks.

* Types of Backups
1. Category 1: Defined by the time delay between current and saved data (Online Backups, Near-line Backups, Offline Backups)
 * Offline backups can help ensure that online attacks targeting data have no loss.
2. Category 2: Defined by what data is saved (Full Backups, Incremental Backups, Differential Backups)
 * SEE SLIDE 4 FROM MOD 11 [Mod 11](https://docs.google.com/presentation/d/1liCByKUqJXd6VRgxxvJAJpdto9IgF9bLBmHqOvHJOMA/edit?slide=id.g3cb2af504d6_1_62#slide=id.g3cb2af504d6_1_62)
3. Category 3: Defined by the location of where these backups are stored (On-site storage, Off-site Storage)
 * Off-site backups can help ensure that data still exists if an incident involving the physical security occurs.
4. Category 4: Defined by the extent of automation of the backups (Highly Automated, Scheduled and Automated, Manual Backups)

* Backups ensure that a copy of data is always ready and accessible; with Randsomware attacks on the rise, backups become more important. 
* Backup Testing: 
 1. Ensures Data Integrity
 2. Assesses Disaster Readiness
 3. Identifies any issues within the system (bottlenecks, with the data, with the hardware)
 4. Ensures compliance standards

### RAID
* Provides redundancy against hardware failure but No protection from ransomware, accidental deletion, or corruption
1. RAID 0: Blocks, Striped, No mirror, No parity. 
 * Fastest RAID
 * No protection from disk failure
 * Best for scratch storage when editing digital video/photos/media
 * Requires 2 or more disks
2. RAID 1: Blocks Mirrored, No Stripe, No Parity
 * Safest RAID
 * Most disk failure protection
 * Best for critically important data where access speed is not an issue
 * Requires 2 or more disks
3. RAID 4: Blocks Striped and Dedicated Parity
 * Fast and safe
 * Best for general use on SSDs
 * Super-fast read/write of large files used for video, animation, photography, and graphics
 * Requires 3 or more disks
4. RAID 5: Blocks Striped, Distributed Parity
 * Fast and safe
 * Best for general use on HDDs
 * Super fast read/write of large files used for video, animation, photography, and graphics
 * Requires 3 or more disks
5. RAID 6: Blocks Striped, Two Distributed Parity
 * Similar to RAID 5 with an additional parity block of recovery information
 * Allows for the failure of 2 disks
 * Super fast read/write of large files used for video, animation, photography, and graphics
 * Requires 3 or more disks
6. RAID 1 + 0 (10): Blocks Mirrored and Striped
 * Fastest and safest RAID option
 * Best for businesses or those needing high performance with increased reliability
 * Requires 4 or more disks

* Popular Tolerance Mechanisms
1. Electronic Vaulting
2. Remote Journaling
3. Server Mirroring
4. Server Clustering

* Cloud Infrastructure Backup: a cloud infrastructure provides a low-cost, easy to use backup option for any organization size.

### Backup Strategy 
* Based on...(some organizations have no tolerance for data loss (banks, reservation booking, and city governments)
1. Systems in use
2. Criticality to business
3. Criticality to system function
4. Criticality for data stored
5. Tolerance for data loss

* 3-2-1 Backup
3. Three copies of the Data (including original data)
2. On two different storage medias (in case one media is lost, the other will be unaffected)
1. One copy stored off-site (one copy should be stored off-site, in the case that a physical breach or incident occurs on-site)

### Restoration Strategy
* Restoring from backups may not be the most effective if there's underlying issues with the backup devices
 * Or there may not be enough time to complete the backup
 * Restoration strategies help ensure backups are performing properly and under the requirements

### RPO and RTO
1. RPO: Recovery Point Objective (Maximum acceptable data a business can tolerate losing)
 * Example: RPO = 15 minutes: The company can lose 15 minutes worth of data transactions without major consequences
2. RTO: Recovery Time Objective (Maximum time core applications can be down without consequences, should be low!)
 * Example: RTO = 1 minute: The company has 1 minute to get the system online before there are major effects on running their servers.

### Concerns and Best Practices
1. Security Concerns:
 * Encrypted backups
 * Verifying backups integrity
 * Protecting from physical threats
 * Understanding media shelf life
 * Missing a backup
2. Best Practices:
 * Inventory backup media
 * Compliance + Auditing
 * Well thought out policy documentation
 * Having set time frames for backups and restoration as they can take a while to complete

### Cloud Computing
 * SEE SLIDE 18 + FROM MOD 11 [Mod 11](https://docs.google.com/presentation/d/1liCByKUqJXd6VRgxxvJAJpdto9IgF9bLBmHqOvHJOMA/edit?slide=id.g3cb2af504d6_1_62#slide=id.g3cb2af504d6_1_62)
 * Cloud Security: Cloud apps/data require lots of trust, privacy, and Service Level Agreements (SLAs) 
(patching & hardening, encryption, logging & auditing, access controls, internet facing apps)
[Intro to AWS Lab](https://docs.google.com/document/d/1l-rv9Q1tbXgMpsP808QifltTf38HXcMOMfd3N-HdlcM/edit?usp=drive_link)
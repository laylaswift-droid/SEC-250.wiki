## **Data** **Backups** **&** **Cloud** **Computing**

# Backups: first line of defense for crashed systems, lost data, e-discovery, and recovery efforts after breaches and malware attacks.

* Types of Backups
1. Category 1: Defined by the time delay between current and saved data (Online Backups, Near-line Backups, Offline Backups)
 * Offline backups can help ensure that online attacks targeting data have no loss.
2. Category 2: Defined by what data is saved (Full Backups, Incremental Backups, Differential Backups)
![alt](https://docs.google.com/presentation/d/1liCByKUqJXd6VRgxxvJAJpdto9IgF9bLBmHqOvHJOMA/edit?slide=id.g3cae5befc9e_0_252#slide=id.g3cae5befc9e_0_252)
3. Category 3: Defined by the location of where these backups are stored (On-site storage, Off-site Storage)
 * Off-site backups can help ensure that data still exists if an incident involving the physical security occurs.
4. Category 4: Defined by the extent of automation of the backups (Highly Automated, Scheduled and Automated, Manual Backups)

* Backups ensure that a copy of data is always ready and accessible; with Randsomware attacks on the rise, backups become more important. 
* Backup Testing: 
 1. Ensures Data Integrity
 2. Assesses Disaster Readiness
 3. Identifies any issues within the system (bottlenecks, with the data, with the hardware)
 4. Ensures compliance standards

* RAID: Provides redundancy against hardware failure but No protection from ransomware, accidental deletion, or corruption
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
# Backup Strategy: based on...(some organizations have no tolerance for data loss (banks, reservation booking, and city governments)
1. Systems in use
2. Criticality to business
3. Criticality to system function
4. Criticality for data stored
5. Tolerance for data loss

* 3-2-1 Backup
3. Three copies of the Data (including original data)
2. On two different storage medias (in case on media is lost, the other will be unaffected)
1. One copy stored off-site (one copy should be stored off-site, in the case that a physical breach or incident occurs on-site)

# Restoration Strategy

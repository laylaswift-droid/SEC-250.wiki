# **Access** **Controls**

## **How** **does** **Access** **Control** **work?**
1. How do we control access to computers?
2. How do we control access to data?
3. How do we control access to networks?

## **Access** **Control** **is** **Securing** **Against:**
1. Access to info by unauthorized persons/programs/devices
2. Modification to info by unauthorized persons/programs/devices
3. Destruction of info by unauthorized persons/programs/devices
 
THIS MEANS ANY TYPE OF ACCESS TO INFO NEEDS TO BE PROTECTED!

## **Implementation**
-Locking your stuff
-Logins and passwords
-Encryption
-Digital signatures
-Denial is a form of access control

## **Who** **can** **access** **the** **data?**
-Data Owner: owns the data
-Data Administrator: maintains the storage of data and who has access to the data
-Data Architect: designs the methods by which the data is stored and accessed
-Vendors(cloud providers, data brokers, etc.): sellers of data

## **How** **does** **this** **work** **with** **CIA?**
1. Confidentiality: Making sure only those who are intended to see that data can.
2. Integrity: For data administrators, this means ensuring that the data being entered is accurate and consistent. For a vendor, this means accuracy and consistency of the stored data.
-Methods for protecting data integrity:  checksums or hashes, alerts on files using monitoring software, encryption

## **Different** **items** **to** **AC**
1. Network Access: must be restricted, protected, and monitored.
2. System Access: servers, printers, or any other shared device on the network.
3. Data Access: accessing and modifying files, documents, and databases. Data should be restricted, protected, and monitored.

## **Layers** **of** **AC**
-Access must first be granted by administrative policies.
-Access is then applied through technical controls.
-Access is finally applied to physical controls.

***

## **Administrative** **AC**
-Main driver for AC in an organization
-Ensured through policies and procedures
-Requires appropriate and accurate descriptions of roles and responsibilities
-Separation of duties is necessary
-Various AC strategies support this

## _Access_ _Rights_
-Certain info must be **read-only**, so it can be seen but not changed
-Some people may need the ability to change or **modify** content
-Others may need to **create** new files or **delete** current ones
-**Individual** and **group** policies can be used

## _Policy_ _Examples_
-Hiring
-Disciplinary
-Termination
-Account setup

## **Technical** **Controls**
-Passwords
-Smart cards
-Encryption
-Network Access: routers, switches, and cables
-System Access: operating systems, applications, services, data

## **Physical** **Controls**
-Network segregation
-Perimeter security: security guards, badges, IDs, biometrics, electronic systems, CCTV, etc.

***
## **Access** **Control** **Strategies**
1. DAC(Discretionary Access Control): data owner controls access at their discretion
2. MAC(Mandatory Access Control): mostly governmental, based on security clearance
3. RBAC(Role-Based Access Control): common and based on job role or function
4. ABAC(Attribute-Based Access Control): who you are, what you are doing, where you are; policy-driven

## _Implementation_
-Access Control List (ACL): determines which users and processes are allowed access
-File System Permissions operate as an ACL (Read, Write, modify/execute)

## _Network_ _ACL_
-Acts as a network filter to filter out undesired traffic
-Not as sophisticated as a firewall or other network security devices
-As simple as permitting or denying hosts inside the organizational network
-Normally configured on routers or switches
-When a network packet arrives, the router checks the ACL
-ACL is implemented at the network layer of TCP/IP

## **AAA** **(Authentication,** **Authorization,** **Accounting)** ### **On** **Test**
-Framework for controlling access to computer resources, enforcing policies, auditing usage, and providing the information necessary to bill for services.
1. Authentication: implemented by names, passwords, phone numbers, digital signatures, and certificates
2. Authorization: implemented by time restrictions, resource access, restrictions, and single or multiple access
3. Accounting: implemented by the amount of system time, the amount of data sent/received, and logged usage information; uses protocols like RADIUS, TACACS+, and Kerberos.

## **Identity** **and** **Access** **Management** **(IDAM)**
-Framework containing processes, technologies, and policies for managing digital identities and providing authentication and authorization controls, ensuring data integrity.
1. Enables a single ID across organizations and networks
2. Helps protect resources from unauthorized access and comply with security regulations
3. Comprised of People, Processes & Tech to manage user ID and access
4. Provides correct info to the right user at the right time.

* [Access Control Lab 1](https://docs.google.com/document/d/1-Z-ZMHvcf0fNPzdaR3evxXT2nj8e2o4YsdqU_Rk5onI/edit?usp=sharing)
* [Access Control Lab 2](https://docs.google.com/document/d/1Lhqcd7ckRiSgByILlQ-kf4vr0ZsE4xBbAtelBlUy4bw/edit?usp=drive_link)



 
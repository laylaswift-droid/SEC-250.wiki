## **Software** **Security**

### **Countermeasures**
1. Completeness of Inputs: Ensures nothing important is missing 

2. Correctness of Inputs: Ensures present data is valid and safe

3. Completeness in Processing: Ensures the system performed all the steps

4. Correctness in Processing: Ensures the system performed the steps correctly

5. Completeness of Updates: Ensures all updates occurred everywhere they should

6. Correctness of Updates: Ensures update(s) applied the correct values

7. Preservation of Integrity of Data in Storage: Ensures that data remains accurate, unaltered, and consistent over time

8. Preservation of Integrity of Data in Transmission: Ensures data was not lost or altered

### **Web** **Browsers,** **Servers,** **&** **Apps**

Web client--->Firewall--->WWW.--->Firewall--->Web Server--->Web Application--->Database--->Operating System

### **Vulnerabilities** **in** **Web** **Applications**
* Misconfiguration
* Invalid Input(s)
* Not Patching Known Vulnerabilities
* Permissions
* Downloads
* Login/Logout Issues

### **Vulnerabilities** **in** **Web** **Browsers**
* Bad Configurations
* Unnecessary and/or Not Trusted Add-Ons
* Pop-ups: Ads or icons that cover the screen, preventing the user from using the web page until they interact with it.
* Scripts
* Malware/Executables can be run

### **Vulnerabilities** **in** **Web** **Servers**
* Default Users/Permissions not Changed
* Sample Files/Scripts not deleted
* Default Configurations not Changed
* Directory Permissions (Defaults and Bad Set-Ups)
* No Patches
* No Firewall Configurations

### **Common** **Attacks** **on** **Web** **Applications/Servers**
* SQL Command Injection: Structured Query Language, a very common language for databases (Examples of SQL: SELECT ROLE from USERS where login='jones' and password='123456', UPDATE USERS SET phone='1-234-567-8901' where name='smith', DELETE from USERS where name='smith'. SQL used to: Understand database structure and contents, Get data from database, Add/Modify/Drop data, Bypass Authentication, and Execute Commands Remotely. Happens between Web Application--->Database.
* Command Injection Attacks: An unsanitized input field allows for user data to enter into the system shell along with a legitimate prompt. (Example: Ping 168.12.0.28 && dir -lists all directory contents, Example: Ping 168.12.0.28; cat /etc/passwd - lists the contents of the passwd file/system account info)
* Buffer Overflows: Occur when an application writes more data to a memory location than what it can hold, overlapping data into the next adjacent memory space.
* Session Hijacking
* Cookie Poisoning: (Cookies are small files stored to maintain your data: settings/preferences, session utilization, authentication)
* Password Cracking
* Cross-Site Scripting (XSS): When inputs are not validated, attackers can embed a script into an input field. It can be stored by the server and then passed to another user, who then has it execute in their browser. JavaScript was one of the first languages providing interactive web functionality. Security was not a major concern at the time of implementation. XSS injections can perform many actions (Example: <script>alert('hi')</script> is a basic javascript popup alert)

### **Normal** **Program** **Operations**
Computer programs take inputs and does computations on them. Modern programs call functions to perform common tasks. Inputs, such as a return address for a function call, are stored in a stack.

### **Prevention**
* Validate all Inputs (memory bounds, acceptable values, etc.)
* Configure Web Applications appropriately
* Patch EVERYTHING! (Web Server, App Server, Database Server, Browsers, etc.)
* Don't save your credentials in a web browser
* Log off once done with a Web Application
* Authenticate and Encrypt (Digital Certificates and TLS)


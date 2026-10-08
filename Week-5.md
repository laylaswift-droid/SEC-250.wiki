## **Cryptography**

* Many terms and processes around Cryptography
1. Encryption: Mainly used to protect the confidentiality of data, but not only...
* Can be used for integrity and authentication

2. Cryptography through history
* Scytale
* Caesar Cipher
* Vegenere Cipher
* Jefferson Dicks
* Enigma
* Mid-East
* Japanese Crypto

### The Basics
* Cryptography is the process of converting plain readable text (plaintext) into a secret unreadable text, called ciphertext. The encryption & decryption process is performed using mathematical algorithms and digital keys.
* Most algorithm schemes work on either transposition (bit/bytes/characters moved to another location-ergo transported) or substitution (bits/bytes/characters substituted for other bits/bytes/characters) ciphers, or in most modern algorithms, a mix of both.

### Crypto Algorithms
* Symmetric cryptography: one key for both encryption and decryption (Caesar Cipher)
 * Two modes: 
  * Stream: encrypts bit by bit (RC4) 
  * Block: encrypts block by block (DES, 3DES, AES, IDEA, RC5, Blowfish)
 * Main Issues:
  * Key management, distribution, and authentication: if one key becomes compromised, then all data attached loses confidentiality
   * Solution: Key Distribution Center (KDC) (Kerberos)
* Asymmetric cryptography: one key for encryption and one key for decryption 
 * Two keys: Although mathematically similar, two separate keys are generated
  * Public: this key can be freely shared with anyone
  * Private: this key needs to be kept secret at all costs
   * When one key encrypts, then only the other key can decrypt & vice versa
 * In the scope of the CIA Triad: 
  * Confidentiality and authenticity can happen at the same time on the same piece of data. Encrypt the message with the recipient's public key (keep it confidential), sign it with their own private key (proves authenticity).
 * Popular Asymmetric Algorithms: Diffie-Hellman, RSA (Rivest, Shamir, Adleman), DSA (Digital Signature Algorithm)
  * Used on: SSL/TLS, SSH, PGP, Digitally Signed Documents, and everywhere you see that 'gold lock' on a browser.
 * Main Advantages of Public Keys:
   * There are only 2 different but mathematically related keys
   * It is impossible to reverse engineer or uncover the private key with the public key, so there is no fear in sharing public keys.
   * Public keys allow for Confidentiality and Authenticity
    * Public + Private Key Assurance
     * How are our keys assured?: Public Key Infrastructure (PKI) 
      * Certification Authorities (CA) issue digital certificates, which include information about the public key. 
       * Digital Certificates: Website digital certificates allow for guarantees of identity, and can be viewed on any website. (show identity of certificate owner, validity dates, identity of issuer)
      * Analogy: Think of the CAs as a DMV office, which can issue driver's licenses. 
       * We must verify DMV info to receive our license
       * DMV issues a license with our info + expiry date
       * We use our driver's licenses for access and authentication
       * A driver's license can be revoked, renewed, or lost, and digital certificates work the same way
* Hash functions or one-way cryptography: only encryption of plaintext
 * Uses similar terms: message digest, checksums + One Way Functions, ensuring data integrity.
 * Popular hashes: MD5 (Message Digest v5), SHA (Secure Hashing Algorithm), and MAC (Message Authentication Code)

### Crypto Attacks (Cryptanalysis)
* Cyphertext-only: attacker has only cipher-text and tries to obtain the key
* Known-plaintext: attacker has some plaintext and uses it to get the key
* Chosen plaintext: attacker uses their own plaintext, then encrypts it, then analyzes to determine the key from other ciphertext
* Brute Force: attacker has only cipher-text and will use every possible combo to crack the key
* Frequency Analysis: aims to find common patterns within cipher-text





* [Steganography Lab](https://github.com/laylaswift-droid/SEC-250/blob/main/LSwift%20Steganography_Lab001.docx)
* [Backdoor Lab](https://docs.google.com/document/d/1jLXmfEGO5e0TVULaaKL-p6evm2GJOlrPiBUfw_m7BI8/edit?usp=drive_link)
* [Crypto Lab](https://docs.google.com/document/d/154-cp5yz2NZvHv7imVlS_S_-Op4rcvbM6SCai7vdPXg/edit?usp=drive_link)
* [Asymmetric Keys](https://docs.google.com/document/d/1ku_vVVcilj-OWS2o6wDvoNSDzI-p-lUy/edit?usp=drive_link&ouid=105433708443993343912&rtpof=true&sd=true)

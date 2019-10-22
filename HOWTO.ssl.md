## SSL - Secure Sockets Layer
### Basics
* SSL - Developed by Netscape in mid-90s by to secure web traffic
  * TLS (Transport Layer Security), developed in the late 90s, has deprecated SSL
* SSL/TLS basically accomplishes two things:
  * Establishes trust
    * Proves that the server you're connecting to is who it claims to be.
    * SSL/TLS Certificates are used to establish trust between client and server
  * Encrypts all data
    * Once connection is trusted, alls data between the server and client/user is encrypted

### Encryption
* Data encoding/encryption is done with a key
* Private Key Encryption (Symmetric Key Encryption)
  * Same key is used on both ends - client and server
  * Key must be securely distributed and kept secure
* Public Key Encryption (Asymmetric Key Encryption)
  * Also called Public Key Infrastructure (PKI)
  * Two different keys are used.
  * Private key resides on server and must be secured
  * Public key is freely distributed and is mathematically related to Private key
  * Client encodes data with public key
  * Server decodes data with Private key 
    * Only Private key can decode data

### SSL/TLS Certificates (Certs)
* Certificates are the mechanism used to verify server authenticity/establish trust
  * Makes sure the server/computer you connect to is trusted
* What is a certificate ?
  * It's an electronic document (file with data) that contains:
    * Who issued the certificate
    * Who the certificate is issued to
    * Valid to (date)
    * Public key
    * Digital signature
      * Used to verify/check identity

* Certificates work off a "Trust Model"
* Certificates are issued by Trusted entities/companies called a Certificate Authority (CA)
  * VeriSign is an example CA
* To use SSL/TLS, a website needs to obtain a Certificate from a CA
* Website mysite.com wants to obtain a certificate (Cert) from a CA
  * mysite.com requests Cert from CA
  * CA verifies:
    * Who registered domain name
    * Other checks on business etc.
* Browsers are pre-installed with Certs issued by CAs (like VeriSign)
* When user/client visits mysite.com
  * Cert is sent to client (browser)
  * Client uses Digital Signature to validate Cert

* Certificate Hierarchy
  * Root CA - issues Certs to 2nd level/3rd level subordinate CAs
  * All Root certificates are self-signed
  * Sub CAs - issue Certs to Users and Computers

* Certificate Types
  * Trusted Certificate - Signed and issued by a CA (VeriSign, Digicert, Comodo, GoDaddy etc.)
  * Self-Signed Certificate 
    * Generated and signed by individual or business and installed on own web server 

### SSL Transactions
1. Clients sends SSL Hello
* Contains supported encryption types and random number  

2a. Server sends SSL Hello
* Contains sever supported encryption types and certificate (Cert)
* Certificate contains
  * Server domain name
  * Public key
  * Certificate owner
  * Certificate Issuer (Certificate Authority - CA)
  * Expiration date
  * Serial number

2b. Server encrypts random number with Private key and sends to client  
3a. Client decodes random number with Public key  
3b. If numbers match, Server "Challenge" passes  
3c. Client checks certificate status and signature  
* Submits OSCP request or checks CRL database  
* If certificate has been revoked, client returns error  

If valid certificate
* Unique session key pair is established
* Encryption tunnel is established with key
* All traffic is encrypted

### Resources
[Intro to Digital Certificates](https://www.youtube.com/watch?v=qXLD2UHq2vk)  
[Certificates](https://www.youtube.com/watch?v=LRMBZhdFjDI)  
[HTTPS Everywhere: Deep Dive Into Making the Switch](https://www.lullabot.com/articles/https-everywhere-deep-dive-into-making-the-switch)  

<!-- markdownlint-disable -->

# Network Security



# Virus:

- <Requirement-for-Propagation-and-infection-to-other-systems> : Human 
- <Hidden> : Yes, in computer code , software etc
- <Types> :
  - Boot sector virus
  - Firmware virus
  - Macro virus
  - Program virus
  - Script virus



# Network Attacks:

- <Reconnaissance-Attack>
  - Information gathering

- <Access-Attack>
  - Take advance of Vulnerabilities found in Reconnaissance


- <DoS-Attack>
  - Disruption of network 



# Concentrated Network Attacks:

- <IP-&-ICMP-ATTACK>



-----------------------------------------------------------

# TCP & UDP Vulnerabilities:


# Some Important stuff of TCP segment Control Bits :

- SYN  :  You already know
- ACK  :  You already know
- RST  :  Reset the connection
- FIN  :  No more data from sender
- PSH  :  Push function
- URG  :  Urgent pointer field significant

# TCP Services:

- Reliability ( needed in HTTP, FTP, SSL/TLS, DNS Zone transfers )
- Flow Control ( Single ACK can be used to send for acknowledgement for multiple packets )
- Stateful connection






# TCP Attacks:
--------------


# TCP SYN FLOOD ATTACK:
-----------------------

  - Attacker send lots of SYN packets from different IPs at a time
  - Server sends ACK in response
  - But attacker never send a SYN-ACK to complete the connection, rather the connection remains half open and the server keep waiting for handshake to complete
  - Like this the buffer of handling requests at a time increases
  - In result, server does not send SYN-ACK in response to valid request.
  - It is a DoS Attack


# TCP Reset Attack:
-------------------

  - How a normal TCP connection is being teared down in civilized manner
    - Host A sends a FIN
    - Host B responds with ACK
    - Host B sends a FIN
    - Host A responds with ACK


  - But here attacker sends a RST to one or both hosts which causes the TCP sessions to end abruptly.


# TCP Session Hijacking:

--------------------------------------------------------------------

# UDP Attacks:
--------------

- UDP us commonly used in connection-less / real time applications like video streaming, VoIP, SNMP, DNS, TFTP, NFS





# UDP Flood Attack:

- An attacker sends a flood of UDP packets
- This will sweep the server to find the closed ports where server will reply with <ICMP-Unreachable>
- But this will use most of BW, similar to DoS attack


----------------------------------------------------------------------------


# ARP Cache Poisoning:

- Attacker sends a Gratuitous ARP telling everyone that IP Address "A" belong to MAC Address "B"
- Here attacker convinces both client and server to be it self as a client / server respectively using it's own feature " Gratitious ARP "



# DNS Attack:

# DNS Shadowing :

- Compromise the parent Domain
- Create sub-domain to be used in attacks


# DNS Tunneling :

- Build botnets to bypass tradition security solutions


# Threats to DNS Resolvers:

- Cache Poisoning
- Amplification & Reflection
- Resource and utilization attack

-------------------------------------------------------------------------










# CRYPTOGRAPHY:
----------------



# Some Important concepts:

- Data Integrity : Data has not been changed
- Origin Authentication : Guarantees that the data does actually come from source whom it states. It uses HMAC
- Data Confidentiality : Encryption

----------------------------------------------
# Hashing :

- SHA1-1 
  - It was developed by NSA in 1995
  - Create 160 bit hash

- SHA-2
  - it contains SHA-224, SHA-256, SHA-384, SHA-512 

<Note:> Hashing only provides the detection of accidentally change to data, because the HASH of Data is appended with actually payload. So If some-one do change the data If they can have the hashing algo they can also append the changed hash along the payload.


# So for security , some thing more needed to be done.

--------------------------------------------------

# Use HMAC

- Here the payload and a <secret-key> is put into a Hashing function
- This creates a HMAC value.
- On receiver end the received payload and <secret-key> is put into Hashing function.
- If the calculated and received HMAC value matches, then it means the sender has been authenticated.


# Some HMAC is used by OSPF while sending an LSU , If HMAC value matches on receiving end then the update will be accepted other-wise, the payload will be discarded.


-----------------------------------------------

# Encryption:

# Symmetric Key Encryption ( based on each communicating peer know the key already ):
  
- Key length ( 40 - 256 bits )
- Commonly used for bulk data as in VPN traffic
- Faster than asymmetric encryption
- Uses less CPU 
- Examples:  
  - DES
  - 3DES
  - AES

# Categories of Symmetric Key Encryption:

- Block Ciphers:
  - Encrypt data in fixed-sized blocks
  - The blocks are usually of 64 bits or 128 bits.
  - If the length of payload in not a multiple of 8, then padding is added to make it complete block

- Stream Ciphers:
  - Encrypt each but one by one at a time in continuous string.
  - Examples : RCA, SEAL







# Asymmetric Key Encryption ()

- Use different key for encryption and different for decryption.
- Key length ( 512 - 4096 bits )
- slower than symmetric
- Commonly used for quick daa transactions such as accessing bank data via HTTPS
- Examples:
  - Diffie-Helmen
  - Rivest, Shamir & Adleman (RSA)
  - Public Key infrastructure (PKI)

# Usage Of Asymmetric Key Encryption:

- IKE
- SSL
- SSH
- 

# Examples:

- DSA : Used for digital signatures.


# How DH encryption works:

# ALICE                     &                       BOB

- Both Alice & Bob chooses a agreed-on color :   <YELLOW>
- Both Alice & Bob chooses their own secret colors :     <ALICE>:<RED>,   <BOB>:<BLUE>
- Both Alice & Bob mixes their secret color with agreed-on color to produce a public color : <ALICE:<ORANGE>    <BOB:<GREEN>>
- Both Alice & Bob sends each other their public color.
- Both Alice and Bob mixes their secret color with received public color to produce a shared secret color : <BROWN>


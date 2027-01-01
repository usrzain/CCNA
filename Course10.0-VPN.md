<!-- markdownlint-disable -->


# Virtual Private Network ( VPN ) :
-----------------------------------

- Site to Site VPN 
- Remote Access VPN

# Enterprise Managed VPNs:
--------------------------

- <Site-to-Site-VPN>
  - IPsec VPN 
  - GRE over IPsec
  - Cisco DMVPN
  - IPsec VTI

- <Remote-Access-VPN>
  - Client based IPsec VPN 
  - Clientless SSL connection


# Service Provider Managed VPNs:
---------------------------------

- L2 MPLS
- L3 MPLS

- Frame Relay
- ATM


# WHAT iS GRE and used for what :

- Point-to-Point Tunneling protocol
- Add a <GRE-Header> to <Original-Packet>.  <GRE-Header> + <Original-Packet>
- Now, add a new outer IP Header which will contain the new IPv4 source address <Result-Packet> = <New-Outer-IP-Header> + <GRE-Header> + <Original-Packet>
- It is non-secure Site-to-site VPN tunneling protocol as it does not provide encryption
- Support multicast & broadcast traffic needed by routing protocols especially and It can encapsulates various network protocol messages like OSPF or EIGRP


# WHAT is IPsec and used for what :

- Point-to-Point Tunneling protocol
- A site-to-site VPN tunneling protocol used only for unicast traffic
- Routing protocols cannot exchange routing info over IPsec VPN

<Problem> : Routing protocols does not work on IPsec and should not be used on GRE because of lack of encryption

<Solution> : Use GRE over IPsec VPN Tunnel


# Solution:

- Encapsulate a Routing protocol using a GRE packet
- Then encapsulate the GRE packet into IPsec packet 


<important-terms>

- <PASSANGER-PROTOCOL> : The data needs to be encapsulated . IPv4 or IPv6 protocol or routing protocol data
- <CARRIER-PROTOCOL>  :  GRE is carrier protocol which encapsulates the Passenger protocol.
- <TRANSPORT-PROTOCOL>  : IPsec is transport protocol which encapsulates the carrier protocol


--------------------------------------------------------------------------

# Dynamic Multipoint VPN:

- A single physical GRE enabled interface called as Multipoint GRE (mGRE) allows a single interface to dynamically support multiple IPsec VPNs


# IPsec VTI

- IPsec VTI config are applied to virtual interfaces instead of physical interfaces like DMVPN


# IPsec provide security to OSI Layers:

- Application
- Presentation
- Session
- Transport



# IPsec Provides Security:


- <Authentication-Header>:
  - used to identify data origin
  - integrity
  - used against replay attacks


- <ESP>:
  - Encryption
  - Authentication with Integrity check


- <Security-Associations>
  - negotiations of key (ISAKMP, IKE, DH)


# IPsec added into end device : Bump in Stack
# IPsec added into network device : Bump in Wire



# IPsec protocols:
------------------

- It is a suite of protocols:

  - AH  <Uses> : Authentication of data Origin, Integrity
  - ESP <Uses> : Confidentiality using Encryption, Integrity of Data 
  - SA  <Uses> : It defines, how security will be handled on both ends. SA work with <IKE>

  <IKE> uses policies defined in ISAKMP to set up SA


# ISAKMP :

- It is a set of policies defined in two parts:

  - <Phase-1> define policy-set for management of IPsec tunnel
  - <Phase-2> define transform-set for Data traffic. Two (2) <transform-set> are created, 1 for outbound and 1 for inbound  


# Phase 1 Negotiates the policy set:

- Encryption  : AES, 3DES
- Hashing     : MD5, SHA    &   HMAC ( keyed hash for data integrity ) 
- Auth-method : X-509 certificates, public keys , private keys
- DH Group    : 20, 21 etc ( for sharing of above keys )

# Phase 2 Negotiates the transform set:

- Encryption  : ESP-AES 256
- Hashing     : ESP-SHA-HMAC

---------------------------------------------------------------------------



<HEY 'WAIT-RIGHT-HERE'>

# Let us first understand the Phase 1 of IPsec process 

# IKEv1 (Main Mode)
-------------------

- Message 1 & Message 2 (Policy Messages) : Peers negotiate encryption, hashing, authentication method ( PSk or RSA ) & DH-Group

- Message 3 & Message 4 (Diffie-Hellman)  : Peer exchange DH Public values and nonces. Calculate DH-Shared secret. Session Keys <SKEYID_a> for auth and <SKEYID_e> for encryption

- Message 5 & Message 6 (Authentication)  : Peers calculate the Authentication hashes at their end and send on opposite end.
  - <Auth-Hash> = SHA( <SKEYID_a>, PSK/RSA )
  - Both peers will create the <Auth-Hash> and match with received one for authentication

# IKEv2 (Main Mode)
-------------------

- Message 1 & Message 2 (IKE_SA_INIT — Diffie-Hellman) : Peers negotiate encryption, hashing, authentication method ( PSk or RSA ) & DH-Group. In these messages, peers also exchange DH Public values and nonces. Then both DH-Shared secret. Session Keys <SKEYID_a> for auth and <SKEYID_e> for encryption
  
- Message 3 & Message 4 (IKE_AUTH — Authentication) : Peers calculate the Authentication hashes at their end and send on opposite end.
  - <Auth-Hash> = SHA( <SKEYID_a>, PSK/RSA )
  - Both peers will create the <Auth-Hash> and match with received one for authentication



# Authentication:

# With PSK / RSA 
  - For authentication Peer-1 create an <Auth-Hash> = SHA( <SKEYID_a>, PSK/RSA ).
  - Peer-2 get the <Auth-Hash> from Peer-1 and create it's own <Auth-Hash> and match with received one.
  - If both <Auth-Hash> match then the authentication has been done



---------------------------------------------------------------------------------

<HEY 'Now-See-Phase2' >

# Let us first understand the Phase 2 of IPsec process where negotiation will occur

# IKEv1:

- These Phase 2 messages will be encrypted and authenticated by using <SKEYID_e> & <SKEYID_a>

  - Message 1 & Message 2 (Proposal/Acceptance & Nonce): Both peers will negotiate 

    - Either use ESP or AH protocol
    - Which Encryption algorithm will be used
    - Which Integrity algorithm will be used
    - Which mode will be used <Tunnel> or <Transport>
    - Proxy IDs
    - New Nonce
    - DH Public Value ( If PFS is enabled )


    - During Message 2 Responder will create a new authentication HMAC Hash <HASH-2> and will send to initiator along response


  - Message 3 ( Final Acknowledgement): Initiator will 

    - Verify the <HASH-2> and will send a new <HASH-3> calculated with <SKEYID_a>, Ni, and Nr
    - This proves that Initiator has received the message from responder and is live

# Now both peers can calculate IPsec SAs and begin user data encryption

# IKEv2 only uses two messages

# Transport Mode:

- <Original-Packet> = <IPv4-Header> + <TCP-Header> + <TCP-Data>
- Detach <IPv4-Header>
- Create Encrypted data , <Encrypted-Data> = AES (<TCP-Header> + <TCP-Data>, <Encryption-Key> )
- Add <ESP-Header>, <ESP-Trailer> & <ESP-Auth-Data> to <Encrypted-Data>
- Encapsulate the resulting data into Original <IPv4-Header> along a field as <Protocol-50> to point that we are using ESP


- Original <IPv4-Header> says, now go to <ESP-Header>, it passes to <ESP-Trailer>
- <ESP-Trailer> says now decrypt the packet and go to <TCP-Header> + <TCP-Data>


# Tunnel Mode:

- <Original-Packet> = <IPv4-Header> + <TCP-Header> + <TCP-Data>
- Entire Original packet will be encrypted , <Encrypted-Data> = AES ( <Original-Packet>, <Encryption-Key> )
- Add <ESP-Header>, <ESP-Trailer> & <ESP-Auth-Data> to <Encrypted-Data>
- Encapsulate the resulting data into New <IPv4-Header> along a field as <Protocol-50> to point that we are using ESP. New <IPv4-Header> will contain new IPv4 source Address.
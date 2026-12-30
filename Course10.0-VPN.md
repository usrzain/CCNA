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

- It is non-secure Site-to-site VPN tunneling protocol
- It can encapsulates various network protocol 
- Support multicast & broadcast traffic needed by routing protocols especially
- But does not provide encryption

# WHAT is IPsec and used for what :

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



# IPsec Provides Security:


- <Authentication-Header>:
  - used to identify data origin
  - integrity
  - used against replay attacks


- <ESP>:
  - Encryption
  - Authentication with Intgrity check


- <Security-Associations>
  - negotiations of key (ISAKMP, IKE, DH)


# IPsec added into end device : Bump in Stack
# IPsec added into network device : Bump in Wire



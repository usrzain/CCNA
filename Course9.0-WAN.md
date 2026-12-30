<!-- markdownlint-disable -->


# WAN :

- A Telecommunication network that spans over a relatively large geographical area. 


# WAN Logical Topology Designs:
-------------------------------

- <Point-to-Point>              :       L2 leased connections
- <Hub-and-Spoke>
- <Dual-homed>                  :       HUB has two routers to provide redundancy, load balancing, distributed computing, and        processing
- <Fully-Meshed-Topology>       :       Multiple virtual circuits connect to all sites . This is most fault tolerant of five
- <Partially-Meshed-Topology>   :       Some sites are connected in fully meshed while some are connected in site-to-site


# How an Organizations connects to Internet:
-----------------------------------------

- Organizations do a Service Level Agreement ( SLA ) with service provider.

- This is done by " Carrier WAN Connection "

- <Single-Carrier-WAN-Connection> : Single ISP
- <Dual-Carrier-WAN-Connection>   : Dual ISP




# WAN Operations:
-----------------

<WAN-STANDARDS>: 

- These standards are managed by following authorities:

  - Telecommunication Industry Association ( TIA ) / Electronic Industries Alliance ( EIA )
  - International Organization for Standards ( ISO )
  - Institute of Electrical and Electronic Engineers ( IEEE )

# Layer 1 Protocols:
--------------------

- Synchronous Digital Hierarchy ( SDH )
- Synchronous Optical Networking ( SONET )
- Dense Wavelength Division Multiplexing ( DWDM )



<WAIT '!!!!!!!!!!!!!!!!' >

# Before moving forward, lets see what the <SDH> and <SONET> are

<SDH> : 

  - It is Layer 1 global standard for transporting data over fiber optic cable


<SONET> :

  - It is Layer 1 North American standard for transporting data over fiber optic cable works same like SDH


# WHAT IS Dense Wavelength Division Multiplexing ( DWDM ):

- It is a newer technology which allows to send multiple streams ( channels )of data at a same time using different wavelength of light
- It supports both SDH and SONET
- It can multiplex up-to 80 different channels of Data onto single fiber.
- These are Long Haul systems and used on modern submarine cable systems







# Layer 2 Protocols:
-------------------

- These protocols define how Data will be encapsulated:

  - Broadband
  - Wireless
  - Ethernet WAN
  - Multiprotocol Label Switching ( MPLS )
  - Point-to-Point (PPP)
  - High Level Data Link Control ( HLDC )
  - Frame Relay 
  - Asynchronous Transfer Mode ( ATM )


# WAN Terms Important to remember :
------------------------------------

- <Data-Terminal-Equipment 'DTE' >  

  - The Organization's device which connects LAN to WAN
  - Router


- <Data-Communications-Equipment 'DCE' >

  - The ISP device which connects the Organization's LAN to provider
  - DCE provide an interface to subscriber <customer> to connect on WAN link cloud


- <Customer-Premises-Equipment 'CPE' >

  - The premises of customer where DTE and DCE will be located on enterprise edge.
  - The subscriber owns the premises or leases from service provider


- <Point-Of-Presence 'POP' >

  - The point where subscriber connects to service provider


- <Demarcation-Point >

  - The physical location that officially separates the CPE from service provider equipment.


- <Last-Mile 'Local-Loop' >

  - The actual copper or fiber cable connecting the CPE to provider network



- <Central-Office 'CO' >
    
  - Local service provider facility that connects the CPE to provider network.


- <Toll-Network>

  - This includes all router , switches, fiber-optic cables present inside WAN provider's network

- <Backhaul-Network> 

  - The network which connects multiple access nodes of Service provider network
  - Can be spanned over regions, countries and municipalities
  - Back haul networks also connected to internet and Backbone network


- <Backbone-Network>

  - Tier - 1 Providers

------------------------------------------------------------

# Serial Communication       v/s          Parallel Communication


<Serial-Communication>

- Serial communication transmits bits sequentially over a single channel , one by one.


<Parallel-Communication>

- Parallel Communication transmits several bits at a same time over multiple channels.
- Although this communication seems fast but as the distance grows the synchronizations timing between channel become more sensitive. So it is used for short distances i.e: 8 meters ( 26 feet )


---------------------------------------

# Circuit Switched Communication:

- This network establishes a dedicated circuit between endpoints before user can communicate.

- When a telephone call is made using landline, the provider uses the number called to create a dedicated circuit from caller to called party.

- During transmission over cicuit switched network, same path is used 

- During the connection an entire fixed capacity allocated to circuit is available

<TYPES :>

- Public Switched Telephone Network ( PSTN )
- Integrated Services Digital Network ( ISDN )



# Packet Switched Communication:

- Packets are transferred
- Does not need a specific leased dedicated circuit
- <Types>
  - Ethernet
  - MPLS
  - ATM
  - Frame Relay



-------------------------------------------------------------------------------------------------------------------------------

# Traditional WAN Connectivity:

- Circuit Switched Communication
- Packet Switched Communication


# Modern WAN Connectivity:

- Dedicated
  - Broadband <DARK-FIBER>

- Switched
  - Packet-Switched <MPLS>

- Internet Based
  - Broadband VPN <Wired> <Wireless>

# Ethernet WAN:

- Ethernet was originally developed for LAN and could not be used for WAN because limited distance provided by copper media./
- However newer Ethernet standards use Fiber Optics have made it a viable WAN option
- Service Provider offer Ethernet WAN:
  - <Metro-Ethernet>
  - <Ethernet-Over-MPLS>
  - <Virtual-Private-LAN-Service>

# Multi-point Label Switching ( MPLS )

- Customer Edge ( CE ) router sends the packet to PE
- Provider Edge ( PE ) router adds a short fixed-length <LABEL> in between <Frame-Header> & <Packet-Header>
- Internal Provider ( P ) router determine the next hop on the basis of attached <LABEL>. One the basis of this <LABEL> the packet is switched within MPLS Internal provider routers. This <LABEL> is removed by egress PE router when packet leaves the MPLS network.

<MPLS> provides:

- VPNs
- redundancy
- Traffic Engineering
- QoS




# Internet Based Connectivity:
------------------------------

# Wired Connectivity:

  - DSL
  - Cable connections
  - Optical Fiber

# DSL :

- Uses twisted telephone lines
- Area in graph named as <POTS> shows the range of frequencies dedicated for Voice-grade telephone services
- Area in graph names as <ADSL> shows the range of frequencies allocated for Data traffic.

<POTS> + <ADSL> = <Total-BW>

<ADSL> : Asymmetric DSL where DSL offers different upload and download transmission rates
<SDSL> : Symmetric DSL where DSL offers same upload and download transmission rates


<Flow-Of-DSL-Working>

- Customer Data sends to DSL Modem
- DSL Modem converts the Ethernet signals to DSL signal and send to DSL access multiplexer ( DSLAM ) at provider location
- DSLAM is present in CO of Provider and concentrates multiple DSL connections and act as a aggregation router.
- Each customer has a separate cable to connect DSLAM 


# DSL & PPP:

- DSL uses PPP to
  - authenticate a subscriber
  - assign a public IPv4 to subscriber
  - provide link quality management features


# Ways to deploy or use PPP over Ethernet:


# Host uses PPPoE to get Public IP address from PPPoE server located at provider site

  - Host communicates with DSL modem using PPPoE
  - Then DSL modem communicates with PPPoE server on provider end using PPPoE
  - Only one client can use the connection


# Router uses PPPoE to get configurations from provider

  - It communicates same as a single host directly communicates with Provider site
  - Host can connect Router using Ethernet and Router can communicate with provider






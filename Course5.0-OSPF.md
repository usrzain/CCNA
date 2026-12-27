<!-- markdownlint-disable -->

# Open Shortest Path First (OSPF)


---------------------------------------------------------------------------------------------------------------------------------------
# Components of OSPF:
---------------------

# Protocol Messages:

- There are list of message exchanged between peers for neighbor discovery and also for route exchange.

    - HELLO Packet
    - Database Description Packet
    - Link-State request packet
    - Link-State update packet
    - Link-State acknowledgement packet



# Data Structures:

- Three (3) types of Databases are maintained and stored in RAM.


- Details:


-----
  - <Database-Name>: Adjacency DB
  - <Table-Name>: Neighbor Tables, separate table for separate neighbor Router with which bidirectional communication has been established
  - <CLI-Command>: show ip ospf neighbor 

-----
  - <Database-Name>: Link State DB
  - <Table-Name>: Topology table, 
  - <CLI-Command>: This DB represents the network topology, and all routers within area having identical LSDB

-----
  - <Database-Name>: Forwarding DB
  - <Table-Name>: Routing table, 
  - <CLI-Command>: This DB contains list of routes generated after running a algorithm on Link State DB, which will be shortest ones.



# Algorithm:

- SPF algorithm is used here


----------------------------------------

# Link State Operation:

- <Establish-Neighbor-Adjacencies>

- <Flooding-LSAs>   Create LSAs which will contain state(network and network mask ) and cost of each directly connected link. Then flood those LSAs with adjacent neighbors in same Area until all routers in area have those LSAs.

- <Create-LSDB> After receiving LSAs from routers in area, each router will create a LSDB which will hold the topology diagram of area.

- <Execute-SPF-Algorithm> 

- <Choose-Best-Route> After running SPF algorithm, an SPF tree will be made. Based on this SPF tree , best path to each network offered in IP routing table (LSDB) is calculated. 

- <Create-Forwarding-DB> After best paths have been selected, they are stored into Forwarding DB.



-----------------------

# Multi-Area OSPF:

- <Why-we-need-It>
  
  - Too many routers in an area
  - So many LSDB
  - Increase load on CPU

- <Solution-Using-Multi-Area-OSPF>

  - Smaller Routing tables
  - Lower CPU and memory usage
  - Reduce frequency of SPF calculations : If a change occurs in one area which will be learnt by routers when they will receive the LSAs which are advertised within area, only the routers in that area will re-run the SPF algorithm. Because those LSAs stop at area boundary


# OSPF v3:


- OSPF v3 is used for IPv6

- IPv4 Network          <---->      IPv6 Prefix
- IPv4 Subnet mask      <---->      IPv6 Prefix Length





---------------------------------------------------------------------------------------------------------------------------------------

# OSPF Packets:

- HELLO                 : Used for neighbor discovery and adjacency building

- Database Description  : Used for DB sync between routers

- Link-State Request    : Used to request for more information about an entry in Database Description Message

- Link-State Update     : Used to respond the LSR
                          Used to update other routers by LSAs about new Link-States

- Link-State Ack        : Used to acknowledge packets other than HELLO and other ACK packets 


# Types of LSAs:

- LSAs are send in response to a Link-State Request or advertising a new Link update.

- There are 11 types of LSAs
  - Router LSA
  - Network LSA
  - Summary LSA (3 or 4)
  - Autonomous System External LSAs
  - Multicast OSPF LSAs
  - Defined for Not-So-Stubby Areas
  - External attributes for Border Gateway protocols (BGPs)


# What does HELLO Packet contain:

- Packet Header 
  - Type of OSPF packet  (i.e : 1 for HELLO Packet )
  - Router ID
  - Area ID


- Packet Data:
  - Network Mask
  - Hello interval
  - Router Priority
  - Dead Interval
  - DR
  - BDR
  - List of it's neighbors

-----------------------------------------------------------------------------------------

# OSPF Operations:


# Example:

R1 ---------- R2

- Down : R1 is in Down state of OSPF, because not on any interface OSPF is initialized or port is shut

- Init : When OSPF is initialized on a port / port is unshut, the R1 will send a "HELLO" packet out if it to multicast address "224.0.0.5" and R1 will be in "Init" state. If for "Dead Timer Interval" it will not get any reply of sent HELLO, it will move back to Down state.

- 2-Way : When R1 gets a HELLO back from R2, in it's HELLO it will see it's own Router ID as a neighbor in R2's neighbor list. It will transition to 2 way State and add R2's Router ID in it's own neighbor list.

<In-2-Way-State-DR-&-BDR-will-be-selected-in-a-Multi-access-network>
# Above 3 states are needed to create adjacency between routers.


<Now-Both-Routers-Are-In-2-Way-State-Now-The-Synchronization-Process-for-their-OSPF-LSDB-TABLE-will-start>

- Ex-start State (Purely Negotiation State ): 
  - Now the point has reached that both routers should sync their LSDB.
  - But they need to choose who will send the DBD packet to other
  - This goes on by choosing a router as a "MASTER" and other as a "SLAVE" based on the Router ID. Highest RID will be "MASTER"
  - Master is the one who sends the first empty DBD packet and SLAVE will acknowledge it by sending it's empty DBD packet.

<IMPORTANT>

  - When both master and slave sends an empty DBD packet, they also send details of MTU of their interface.
  - If the MTU value matches, the move forward, other wise due to MTU mis-match the communication stops.
  - When both have received each other's empty DBD packets with no problems. Both MASTER and SLAVE will move into "Exchange" state.


- Exchange State :
  - In this state, MASTER( let say here is R1 ) will send the summary of it's LSDB in DBD packet to R2
  - R2 will send the "LSAck" for acknowledgement
  - R2 will send it's own DBD packets containing summary of LSDB
  - R1 will send the "LSAck" for acknowledgement


- Loading State :
  - In this state, If MASTER or SLAVE needs to some details about a specific network shared in DBD packets, it will send "LSR" packet to other
  - In response, other Router will send "LSU" containing further details about the network to requester.
  - For acknowledgement the requester will send "LSAck" in response for acknowledgement.

- Full State has reached as both router's LSDB's are in synchronization.

<In-This-Way-Both-Routers-are-in-full-convergence-,-as-their-LSDBs-are-in-synchronization>


# Final RAW STATES:

- Neighbor Router Adjacency
- Exchanging Router Information
- Calculating Best Routes & reaching convergence
  



===============================================================================================================================

# OSPF Configurations:



--------

# Router ID Configuration:
--------------------------

- Router ID is chosen in this order:

  - Router ID configured explicitly
  - If no RID is explicitly configured, then the highest IP address of Loopback interface configured
  - If no loopback interface is configured, then use highest active configured IPv4 address of physical interfaces.


# Network Configuration
-----------------------

- This tells that any interface on router matches the network address and wildcard mask defined must be included in OSPF process.
- And router will advertise those matching interfaces to other routers in the area defined in syntax.
- The router will send and receive <HELLO> packets on those interfaces

<network 'network-address' 'wildcard-mask' area 'area-id'>

- You can make an interface part of ospf process ID and advertise it's network without using network command.

<conf t>
<int g/0/0/0>
<ip ospf 'process'ID' area 'Area-ID'>


# Passive Interface:
--------------------

- Sometimes we want that the interface which we included into OSPF process and advertise it's network to other neighbors using <network> command or directly configuring the interface it self with respective OSPF process ID should not receive or sent out of it any OSPF <HELLO> packets.Because on those interfaces no other Router is connected & sending continuous <HELLO> packets will be just 
  - inefficient usage of BW
  - inefficient usage of Resources
  - Increased Risk of security

<router ospf 1>
<passive-interface GigabitEthernet 0/0/0>

<passive-interface default>  --> Makes all interfaces passive, so to allow "HELLO" packets on some interfaces, specific config will be done
<conf t>
<interface GigabitEthernet 0/0/1>
<no passive-interface>


# Point to Point Network:
-------------------------

- If two Routers are directly connected, then there is not need to select DR/BDR during Ex-start, which is necessary in multi-access network / Broadcast network .
- For this, use a point to point network command to disable DR/BDR election.

<ip ospf network point-to-point>

- When a loopback interface is included into the OSPF process, then only the /32 IP address of that interface will be advertised. But If we want to advertise the network of that loopback interface, use below command.

<conf t> 
<int loopback 1>
<ip ospf network point-to-point>


# Multi-Access Network:
-----------------------

- Router connect in a multi-access / broadcast network.
- This network will have DR and BDR
- All other routers will be DROTHER
- All DROTHERs will send OSPF packets to multiaccess address : 224.0.0.6
- Only DR and BDR will listen for OSPF packets from DROTHER for 224.0.0.6
- Then DR will flood the LSA to rest of DROTHERs on IP 224.0.0.5


<FULL/DROTHER : 'Router1' is having full adjacency will a router, the adjacent router is a DROther, so itself must be 'DR/BDR'>

<FULL/DR : 'Router1' is having full adjacency will a router, the adjacent router is a 'DR', so itself must be 'DROther'>

<FULL/BDR : 'Router1' is having full adjacency will a router, the adjacent router is a 'BDR', so itself must be 'DROther'>

<T2-WAY/DROTHER : 'Router1' is having 2-way neighborship with a router, the adjacent router is a 'DROther', so itself is also a 'DROther'>




# DR/BDR Election Process:

- Highest Priority (0-255), default is 1 in multi-access network.
- Highest Router ID


<IMPORTANT-------------------------->

# OSPF Elections are not Pre-emptive

<IMPORTANT-------------------------->

-----------------------------------------------------


# OSPF METRIC:
--------------


- OSPF uses <cost> as a metric to indicate better path.
- <cost = 'reference-BW/Interface-BW'>

- <cost = 100,000,000 / 'Interface-BW'>
- Any Interface having BW = 100 Mbps or greater gives cost = 1
- For creating a difference, a new reference BW will be used by router ( to be configured ) larger than 100,000,000.
- Use Below command
- <auto-cost reference-bandwidth 1000>
- Above command will increase the default 100,000,000 by 1000 times ( means it will multiply the 100,000,000 with 1000 to make it larger ).


- Set cost of an interface:
  - <conf t>
  - <ip ospf cost 'desired-cost'>



# Default Router Propogation:

- default-information originate
- Above commands allow the Router to advertises it's default route to 

# Check Hello interval:

- <show ip ospf interface>


# SPF does not chooses the path in which includes a fastest single BW link but rather choose the path which includes the fastest Cumulative link (Lowest cost)


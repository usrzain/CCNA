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


<!-- markdownlint-disable -->

# Open Shortest Path First (OSPF)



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
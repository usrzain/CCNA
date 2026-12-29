<!-- markdownlint-disable -->

# NAT:


# IPv4 Private IP Address Space:

<CLASS  -  A>    :   10.0.0.0/8              10.0.0.0 - 10.255.255.255
<CLASS  -  B>    :   172.16.0.0/12           172.16.0.0 - 172.31.255.255
<CLASS  -  C>    :   192.168.0.0/16          192.168.0.0 - 192.168.255.255



# <STUB-NETWORK> : Means a network which has only 1 interface to go out of the LAN

---------

# NAT has 4 types of Addresses:

- <Inside-Address> : The address of device which is being translated by NAT
- <Outside-Address> : The address to which the inside address is being translated to.

- <Local-Address> : Any address that appears on the inside portion of network
- <Global-Address> : Any address that appears on the outside portion of network


------------------------------

# Static NAT:

- Single Internal IP to single External IP
- The NAting will be bi-directional , means that the traffic from 192.168.10.254 going outside will be translated to 209.165.201.5
- And also traffic coming from 209.165.201.5 will be translated back to 192.168.10.254



- <Configuration>
  - ip nat inside source static 192.168.10.254 209.165.201.5
  - conf t
  - ip nat inside  <This-Config-is-Done-On-Internal-LAN-Interface-On-Which-the-traffic-from-192.168.10.254-will-come-&-wil-be-NAtted>
  - ip nat outside  <This-Config-is-Done-On-External-Interface-via-which-the-traffic-will-go-outside-after-being-NAtted>


- <show ip nat translations>
- <show ip nat statistics>
- <show ip nat translations verbose>






# Inside local    <------->    Inside Global

# But the Outside Local and Outside Global remains same


-------------------------------------------------------


# Dynamic NAT:

- Range of Internal IP to range of External IP address
- If the range exhaust then the device must wait for an available address before it can access outside network


<Configuration:>

  - Define a NAT POOL of IP address to use for NATing:
    - ip nat pool <name> 209.25.25.1 205.25.25.50 netmask 255.255.255.0

  - Create an Standard ACL where specific hosts will be allowed for NATing
    - access-list  1 permit 192.168.10.0 255.255.255.0

  - Bind the ACL with pool
    - ip nat inside source list <access-list-Number> pool <Name-OF-NAT-POOL>

  - Identify which interfaces will be connected to internal network
    - int g0/0/0
    - ip nat inside

  - Identify which interfaces will be connected to external network
    - int g0/0/1
    - ip nat outside


# By default translation entries time out on 24 Hours but can be changed by using below command:

- <ip nat translation timeout <time-out seconds> >

# IP NAT translations can be cleared from table also:

- <clear ip nat translations *>


# Only dynamic translations can be cleared from table but static translations cannot be cleared from the table.




----------------------------


# Port Address Translation ( NAT Overload ):

- Multiple address mapped to same External IP address differentiated by TCP / UDP Source Port.


# Next Available Port:

- SRC : 192.168.10.10 : 1555
- NAT : 209.168.200.226 : 1555

- SRC : 192.168.10.11 : 1331
- NAT : 209.168.200.226 : 1331

<PAT Preserves original SRC Port>

- If Original SRC port is already in use, then Router will use a range of ports for assignment:
  - 0 - 511
  - 512 - 1023
  - 1024 - 65535 

- If those above range of ports already in use, then Router will move to other external IP address to be defined in range for NATting.


<Configuration>

  - Create ACL for NATing
    - access-list 1 permit 192.168.100.0 0.0.0.255


  - Do Config for ACL
    - ip nat inside source list <ACL-No> interface <Inside-Interface-No> <overload>


  - Select interfaces as outside and inside with respective of NAT
    - ip nat inside
    - ip nat outside


# If for PAT a range of public Addresses are available, then first create a POOL for the address and then ACL

  - Create Pool
    - ip nat pool <name> 202.25.25.1 202.25.25.3 netmask 255.255.255.252


  - Create ACL
    - access-list 2 permit 192.168.10.0 0.0.0.255


  - Use the pool alongside the ACL
    - ip nat inside source list <ACL-List-No> pool <NAT-POOL-Name> overload



  - Define Inside and Outside Interfaces
    - ip nat inside
    - ip nat outside



------------

# Dis-advantages Of NAT:

- NAT it-self causes delay in process.

- When NAT is done at Router , then NAT is again done at ISP end before sending to Internet. So 2 layers of NATing is done called as "Carrier Grade NAT" 










-----------------------------------------------


# IPv6 NAT


- IPv6 has created it's own private address space  : <Unique-Local-Addresses> <ULAs>
- ULA is only meant for local communications.


# Dual Stack:

- Means using both IPv4 & IPv6 at a time


# Tunneling:

- Encapsulating an IPv6 packet into IPv4 packet
- This allows an IPv6 to be transmitted over IPv4 network


# 
<!-- markdownlint-disable -->

# ACL:

- Permit & Deny Statements are called as Access Control Entries

# Types Of ACLs:

- Standard ACL      :  Only check the Source IP Address of traffic and make decision either to allow or deny based on source IP address.If no ACL match with the SOURCE IP then it will deny the traffic due to implicit deny present.

- Extended ACL      :  It checks both the SRC / DST & Layer 4 Destination port to allow or deny traffic



# Keyword For ACL:

- Description: 
- eq : Destination ports
- remark : comment
- Established : Those ACLs which only allow traffic which has already established sessions

# Reason For Wild-Card Mask:

- Subnet Mask: 
  - "1" means match 
  - "0" means Ignore


- Wildcard Mask:
  - "0" means match
  - "1" means Ignore


# 255.255.255.255  -  subnet mask           =           Wildcard Mask

# Network Address = 10.0.32.0
# Wildcard mask   = 0.0.31.255

# network length = 10.0.32.0  - (10.0.32.0  +  0.0.31.255)
                 = 10.0.32.0  - 10.0.63.255


# ACL Limits:

- A single router interface can apply up-to 4 ACLs ( 2 IPv4  &   2 IPv6 )



# Standard ACLs must be close to Destination otherwise traffic will be filtered based on source.

- 1 - 99        -->    is used

- 1300  -  1999     -->    expanded version of standard



# Extended ACLs must be placed close to source. In this way filtering happens close to source

- 100 - 199      -->   is used 

- 2000  -  2699     -->    expanded version of Extended 

----------------------------------------------------------------------------------------------------

# ACL Configuration:

- access-list number
- deny  |  Permit
- remark <text>
- <source>
- <source-wildcard>
- <log> either to create logs when the ACL hits
- ip access-list standard <List-Name>
- ip access-group <access-list-number>|<access-list-name>


# ACL Sequence Thing:

# let suppose we have an ACL:

Standard IP access list NO-ACCESS
    10 deny   192.168.10.10
    20 permit 192.168.10.0, wildcard bits 0.0.0.255
 
# We create a new ACE

15 deny 192.168.10.5

# Now see the ACL 

Standard IP access list NO-ACCESS
    15 deny   192.168.10.5
    10 deny   192.168.10.10
    20 permit 192.168.10.0, wildcard bits 0.0.0.255


# Here ACE 15 is added after ACE 20 , so it should have been present after ACE 20

# But as seen above, it is present in start.

<REASON>

# The reason is that IOS use a special hashing function which order the ACEs in order that "host" entries comes first then the network entries.


------------------

# Clear ACL sessions

- clear access-list counters 





--------------------------------------------------------------------------------------------------------

# Secure VTY Lines by using Standard IPv4 ACLs

- Normally ACLs for VTY lines should be inbound <in> 
- Create local username & password :
  - username <username> secret <password>
- Create ip access list
  - ip access-list standard <NAME_OF_ACL>
  - remark <ADD-REMARK-FOR-DESC>
  - permit <enter-THE-TRUSTED-HOST>
  - deny any <THIS-WILL-SHOW-HOW-MANY-TIMES-THE-ACL-HAVE-BEEN-DENIED>
  - exit

- line vty 0 4
  - login local
  - transport input telnet ssh
  - access-class <NAME-OF-ACCESS-LIST> in
  - end


# Extended ACLs

- should be placed close to source.
  
- access-list <access-list-Number> <permit|deny> remark <remark-text> <ip|tcp|udp|icmp> <source-address> <wildcard-mask> <destination> <destination-wildcard> <destination-port> <log>


- ip access-group {access-list-number | access-list-name } {in | out}

- access-list 100 permit tcp any any eq 





# Extended ACL are commonly used for filtering traffic based on Destination , so must be applied close to source

# Standard ACLs are commonly used for filtering traffic based on Source , so must be applied close to Destination
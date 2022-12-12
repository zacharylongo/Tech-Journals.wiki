# Lab 3-3 Important Notes
**Creating pools for a DHCP server in PT:**
1. Move to the Services tab and select DHCP
2. Turn the service on

***

**Pool creation**
1. Fill in "Pool Name", "Default Gateway", "Start IP Address", "Subnet Mask", and "Maximum Number of Users"
2. *Remember to save!*
**serverPool**
***

**serverPool**
1. serverPool is the default DHCP address pool. In this lab, I used this for VLAN 1 (MGMT)
2. You can Update the details if you click on the entry for serverPool.

***
**DHCP Relay in PT**
1. On each VLAN interface on the MLS, you have to run **ip helper-address**
2. _Router(conf-int)# ip helper-address (IP of DHCP server)_

***
**Issues during lab:**
* None, but it's important to remember that "ip helper-address" must be ran on every VLAN interface.


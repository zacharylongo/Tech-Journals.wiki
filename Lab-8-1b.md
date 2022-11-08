# **Lab Summary / Goal:**
A "group work" lab. Each router has a corresponding group.

Goal: As a class, we built a network according to the topology diagram provided by the professor. Using hardware, each group was responsible for an assigned router.S

# **Topology**
![image](https://user-images.githubusercontent.com/71234688/200626769-96e88cd9-8ebd-44f2-b423-d3e48b31da71.png)

# **IP Assignments**
![image](https://user-images.githubusercontent.com/71234688/200626927-90b07f9f-1313-450f-aef4-7034d6d8311c.png)

# **Initial Config**
* Set appropriate Hostname and IP Addresses

*` West to Datacenter: 10.17.1.34.30 (2 hosts router to router) `

*` West to WestSwitch 10.17.40.2./24`

* `Linux (Kali linux) box: 10.17.40.2/24`


# Create Address Pool

`CC-Border(config)#ip nat pool test 219.93.144.120 219.93.144.120 netmask 255.255.255.0`

* Create access-list

>`CC-Border(config)#access-list 1 permit 192.168.1.0 0.0.0.255`
>`CC-Border(config)#access-list 1 permit 192.168.3.0 0.0.0.255`
>`CC-Border(config)#access-list 1 permit 192.168.7.0 0.0.0.255`

* Use assign pool and access rule commands from Lab 6-2

>`CC-Border(config)#ip nat inside source list 1 pool test overload`

# Config NAT so BT server can access Ireland

* `CC-Border(config)#ip route 192.168.7.0 255.255.255.0 219.93.144.2`
* `CC-Border(config)#ip nat inside source static 192.168.7.11 219.93.144.120`

**Final Test**

![image](https://user-images.githubusercontent.com/71234688/197078152-83c22229-acd8-4350-b14f-cb007d7c3f94.png)


***
**Commands:**
*  `R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
>Creates Nat Pool
*   `R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`
>creates an access list outlining whom may use the IP pool
*  `sh ip nat translations`
>shows the NAT table
*   `R1(config#ip nat inside source list 1 pool test overload`
> Says that access-list 1 (Local addresses / 192.168) are able to be translated to the PAT IP from the pool defined earlier when connections go from the "inside" to "outside"
***
Issues/Struggles: _No major issues_
***
Lab Questions:
_N/A_
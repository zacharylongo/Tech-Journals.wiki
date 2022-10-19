**Lab Summary / Goal:**

**Initial Config**

**Configure PAT (Port Address Translation) on R1**


**Final Test**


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
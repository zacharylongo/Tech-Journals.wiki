**Lab Summary / Goal:**
![image](https://user-images.githubusercontent.com/71234688/196726151-0d20f052-9fe8-4190-bbd4-648faf215352.png)
**Initial Setup**
![image](https://user-images.githubusercontent.com/71234688/196726334-f24e0dc7-0489-41c6-8fdd-320bdf7ff9ae.png)
**Initial Config**
**Configure Router Intefaces**
* Commands are identical to Lab 6-1, for convenience they are as follows:
![image](https://user-images.githubusercontent.com/71234688/196727255-0cbe04dc-ab1c-402b-bd20-4952c4354147.png)
**Routing Configuration**
* On R1, set the default route to the second router.
* ip route 0.0.0.0 0.0.0.0 30.0.0.2
**Configure PAT (Port Address Translation) on R1**

* Define Inside / Outside interfaces using the ip nat inside/outside commands from Lab 6-1
* Create a test Address Pool
![image](https://user-images.githubusercontent.com/71234688/196728559-fe8c81de-e7ca-4463-a19f-36dc42f64564.png)
* Assign access and pool rule to properly interface with NAT
![image](https://user-images.githubusercontent.com/71234688/196728778-b81024f5-0fe2-4b2e-98ad-4f56b21efc51.png)
**Final Test**
* Attempt to access 20.0.0.2 from the web browser.
* Access the webpage on several devices on the log.
* Use the command `sh ip nat translations` to show the NAT table.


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
Issues/Struggles: I was unable to connect the switches to routers for a long while.
***
Lab Questions:
N/A
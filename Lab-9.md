# **Lab Summary / Goal:**
A "group work" lab. Each router has a corresponding group.

Goal: As a class, we built a network according to the topology diagram provided by the professor. Using hardware, each group was responsible for an assigned router.

# **Topology**
![image](https://user-images.githubusercontent.com/71234688/200633544-fc35deeb-2689-47a5-a67f-4d9e150e92b3.png)

# **IP Assignments**
![image](https://user-images.githubusercontent.com/71234688/200633602-43e83a18-985f-4a04-8d8d-5cc3fe41456f.png)

# **Initial Config**

* `write erase` to reset previous configuration

* Set appropriate Hostname and IP Addresses

* ` (fast ethernet) FE 0/0: 192.168.1.2/30`
* ` FE 0/1: 192.168.3.2/30`


# BGP Configuration

* Enable BGP
* Define Router Instance
* Identify neighbors
* Configure advertisement

# Test Pings

* Ping 10.15.6.1 (Partner Company)
![image](https://user-images.githubusercontent.com/71234688/200634374-ee2b9398-0c49-4271-8082-14fe129a199b.png)

* Ping 192.168.1.1 (Vermont ISP)
![image](https://user-images.githubusercontent.com/71234688/200634485-fff8b92c-7499-40cd-92db-5b85459e0e63.png)

# Config 2
 * MLS
![image](https://user-images.githubusercontent.com/71234688/200634732-b8e6cd99-15d2-49f7-bd5d-058860b2e4e4.png)

* Vermont BGP
![image](https://user-images.githubusercontent.com/71234688/200634812-0f24ed66-e7b0-4878-97ad-5215d2c0191c.png)

* Vermont ISP
![image](https://user-images.githubusercontent.com/71234688/200634894-96fa79ee-a891-4e67-b796-c932ddb608f9.png)

* Partner Company
![image](https://user-images.githubusercontent.com/71234688/200635010-20e05c64-2a4b-4ad1-99ea-ac7330a18f1e.png)

* Partner Company BGP
![image](https://user-images.githubusercontent.com/71234688/200635090-eedce0fd-bfa1-461c-ac39-45d953e21921.png)

# Show BGP and Show Run
![image](https://user-images.githubusercontent.com/71234688/200635225-2d2b1640-d47a-4a61-9c1a-2d29ff993d5d.png)
![image](https://user-images.githubusercontent.com/71234688/200635309-e621b744-b3f3-4fb9-b57b-e3009e292c2e.png)

***
**Commands:**
*  `router bgp _AS-ROUTER-NUMBER_`
> Defines router instance
*   `(config-router)neighbor "ip-of-peer" remote-as "peer-as-number"`
> Enables OSPF routing
* `(config-router) network "net address" mask "net mask"`
> Advertise Network

***
Issues/Struggles: _No major issues_
***
Lab Questions:
_N/A_
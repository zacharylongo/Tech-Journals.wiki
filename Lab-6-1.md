**Lab Assignment:**
![image](https://user-images.githubusercontent.com/71234688/196717809-90719318-526e-40be-898d-550ee0c1845a.png)

***
**Commands/Config **
R1:
![image](https://user-images.githubusercontent.com/71234688/196718144-edce0dd2-1fb3-45a1-9e9f-63bb55622474.png)
R0:
![image](https://user-images.githubusercontent.com/71234688/196718224-9dc686e2-de5f-47b4-9882-64122d7d35d8.png)
***
**Routing configuration:**
 * R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
* R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2

** Static Nat on R1 **
* First, we must define the "outside" and "inside" for the NAT interface
![image](https://user-images.githubusercontent.com/71234688/196721834-68bf95f8-3a11-4779-9554-8a04230c55ab.png)

* Create a static rule (as the lab explains)
![image](https://user-images.githubusercontent.com/71234688/196722128-6be9b600-59bf-4cb6-9e74-96edebc57e6e.png)

**Functionality Test**
* Connect to 50.0.0.1 on the web browser on any of your desktops, the following should appear:

![image](https://user-images.githubusercontent.com/71234688/196722538-8517e8f0-5af4-483a-850b-6e30bf7fc5c3.png)

**Relevant Commands**

* config t  (Configure terminal in shorthand)
Puts terminal into config mode
* no shutdown
Keeps port open
* Interface fastethernet 0/0
interface is used to access the individual interface of each connection. In this example it was fastethernet 0/0
* ip route 30.0.0.0 255.0.0.0 20.0.0.1
Enables routing between two routers. Syntax is Switch Address + subnet mask + router address.
* ip nat inside/outside
Dictates what the Inside / Outside would be for a NAT interface
* ip nat inside source static 10.0.0.2 50.0.1
Sets a static rule for desired NAT connection.



***
Issues/Struggles: I had no issues.
***
Lab Questions:
N/A
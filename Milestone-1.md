
## Important info:

* Management console: 192.168.7.19

* Password = p@ssw0rd

* MAKE SURE THAT BOTH DRIVES ARE WIPED. If larger drive has an install, it will prioritze its information due to the boot order.


# Milestone 1

## ESXI Config 

***
* My first step was to access the IPMI of the server. My Ip for my IPMI is/was `102.168.7.52`

* The menu looks like this....


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9452ff58-7c45-40b2-815f-98e54e05a87f)

Next, I navigated to "Remote Control" and clicked the "ikVM/HTML5" tab

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/2345815b-fbbc-43e2-8790-821354047120)

This should cause a pop-up. After restarting the server with the "Power Control" option you should be able to press f11 to get the following boot menu:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/abb81fd1-49e5-4be7-b6d8-825772ee2c6c)

* _When this appears make sure to select General UDisk5.00"_
* _After this, select the ESXI installer to get the ball rolling_



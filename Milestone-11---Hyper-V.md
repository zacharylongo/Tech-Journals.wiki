* This Journal details my experience and steps taken for Milestone 11 of Hyper V


## Windows 2019 Install

* Firstly, I followed the lab's instructions and used rufus to flash server-2019 onto a USB drive in the class

* I then signed into my IPMI, navigated to the "Remote Control" tab, selected "iKVM/HTML5" and then pressed the relevant button:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/231cc0c8-d75f-4b83-8954-b025523ea096)


* After opening my existing super micro server, I pressed f12.

* Provided my root login:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/cf8882c0-176f-48d0-8341-ba1edc7bc0c0)


* Terminated my old VM's:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/064400ff-9e5a-46c0-859b-75414068137e)

* I **MASHED** f11 when this menu came up:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/d8a9377b-9280-4036-9bd7-b71e1577860a)


* Booted from general UDisk 5.00

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/af2c3cc3-c7fa-44c3-a4c6-fa2cac30a222)

* When windows is ready, this should appear:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/aa623210-791b-4c52-9a8d-87b2ddc2e802)

* Went through the install normally,  making sure to select the 2019 desktop experience.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ed64e3c5-02aa-4892-9aac-04d9c292ae80)


* Did custom install: 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9c691d1f-b027-4a8b-81df-b70da2422066)


* Deleted old drive partitions. (This could be done by highlighting each partition and selecting delete)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/60bed227-2464-4aa3-a51e-972f05daccb7)

* Installed windows on Drive 1


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/f6dc6e37-2a3f-4ad1-8c23-06a5d6a2b2f2)

* Configured credentials. (Save them)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/813b3590-c48c-4ce6-846e-64e7570c72db)

* With a CTRL-ALT-DELETE macro (Top of screen), we are now into our windows server 2019 box:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9683a824-15c4-4106-b676-6dee1b2e408a)

## Post Install 

* Said yes to discovery:

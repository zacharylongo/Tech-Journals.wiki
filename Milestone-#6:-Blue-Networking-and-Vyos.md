## Milestone 6:

### 6.1

* This portion of the lab focused primarly on Network utility; IE: create a new network and assign switches.

_I used the following to create my first new virtual network:_

```
New-Network -NetworkName "insert network name here" -defaultJSON ./x.json

```

### 6.2: Clone/Network

* In the first steps I created a linked clone of my firewall and then created a linked clone. I would make sure to save a base snapshot beforehand.

```

Deploy-Clone -LinkedClone -VMName server.vyos.base -CloneVMName fwblue -defaultJSON ./x.json

Deploy-Clone -FullClone -VMName 480-fw -CloneVMName VYOSfw -defaultJSON ./x.json

```

* I would next configure the VYOS firewall to use DHCP and listen for SSH on 0.0.0.0

```
set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0

```
* **Remember to commit and save your changes as you go!**

After this, I fully deployed my Blue Firewall.

### 6.3 (The real start to this journal entry)

My banner for 480.utils

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/faa8acb2-8337-4632-bece-f425b3e3bbc6)

* I would first take a snapshot:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/7503cd01-f258-4057-912b-875cf7a0d0de)

* Would then use 480 utils to assign a new network adapter / address

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0112a0f9-75ec-4316-b0a2-f3341b8a0b6c)

* I next would start the Ansible install process on my management box (xubuntu WAN) making sure to implement the highlighted portion:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/53c737eb-f55a-4cad-863b-a463fc053c57)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/dd2ba2b9-955b-4b22-aafa-e8022e812520)

* I would then attempt to execute the ansible ping:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a94d6a1d-3d0d-4abc-b265-b45ee169087b)

* After this, I would run my ansible playbook to:

1. Set a password

2. Load my VYOS config (IP's, Forwarding addresses, labeling connections etc..)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c8c6014a-10cc-469d-92f5-809e93374d62)

* The new "fw-blue1" coming online:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/f0894046-295f-4eae-9e79-1050e5b4d1dd)

* Successful implementation of config on target (fw-blue1)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9653547d-170f-4ec8-aabb-3bf62750b904)

## Reflection:

The first steps of this lab were extremely easy. I only encountered a small issue regarding the pathing for powershell modules. I mean how hard could it be to change network settings via powershell/python?

_The next steps however; those were a different story_

For about a week I saw the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/cdbfdaad-84b5-4022-af7c-634c58e2c11b)

Regrettably as I am writing this documentation post-humorously I forget exactly what the issue was. However I can say that host_checking was labeled as false in all ansible config files.

From my memory, the issue stemmed from a mispathing involving the config files. We were not positive how this happened, but with several hours of troubleshooting I and my instructor were able to remedy it.








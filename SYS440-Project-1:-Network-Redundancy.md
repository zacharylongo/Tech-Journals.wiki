## Base Configurations: Xubuntu-WAN and LAN

### Set Hostname / Initial User creation:

* This is assumed you know how to set a hostname on Xubuntu. `Advanced network settings` tab should give you what you need.

**Change champuser Passwd and add zach user:**

```markdown
adduser zach
passwd zach
usermod -aG wheel zach
```

###  WAN Networking Settings:
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/67701270-f7a8-4a82-9ba8-196c2184aa83)

###  LAN Networking Settings:
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0a4ae9eb-9b0c-4637-a2d4-ce89ebe2bab8)

### Web01 Setup:

* Insert NMtui Screenshot here

* **Add Zach user**
```
adduser zach
passwd zach
usermod -aG wheel zach

```
Permit SSH and HTTP:
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/6a11bf8d-6c44-46f8-93ce-2ec9d8c33076)

### Vyos Boxes: Vyos1 and Vyos2

Set Hostname:

`set system host-name **Insert Hostname here**`

Change password on default Vyos user:

`set sytem login user vyos authentication plaintext-password`

Make new user:

`set sytem login user *Insert user here* full name "*Insert name as string here*" `

* Ensure to use quotation marks.

Set Interfaces:

### Vyos 1:

```
set interfaces ethernet eth0 address 10.0.17.21/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth2 address 10.0.6.2/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

### Vyos 2:

```
set interfaces ethernet eth0 address 10.0.17.81/24
set interfaces ethernet eth1 address 10.0.5.3/24
set interfaces ethernet eth2 address 10.0.6.3/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

### Both (Vyos1 and Vyos2)

```
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 description OPT

```






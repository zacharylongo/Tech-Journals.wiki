Lab Summary: As a class, three groups used 3 routers and two Kali Linux boots each to create a network. Two Vlans were utilized per group, with a third Vlan acting as a Vlan to connect the groups together.
***
Commands: 
* (config)interface range FastEthernet 0/x-y (allows multi-port configuration) 
* (config-if-range)switchport access vlan x ( "defines the vlan for all ports in the range")
* COPY RUN START (updates config)
* show ip int br (Shows current connection and VLAN data)
* (config)ip routing ("turns on routing on multilayer switches")

***
Lab 'struggles'

* "switchport trunk encapsulation dotlq" Command did not actually change port to Trunk which caused issues.
* Vlan 310 would not turn on, this was because we did not run "Copy Run Start"
* No other major issues (2 mins or longer)

***
Lab Questions/Response

![](https://cdn.discordapp.com/attachments/750598074405093417/1025076527328657488/IMG_2385.jpg)

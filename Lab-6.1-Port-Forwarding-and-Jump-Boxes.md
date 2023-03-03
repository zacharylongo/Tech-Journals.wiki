Lab 6.1: Port Forwarding and Jump Boxes
This journal documents the steps taken during Lab 6.1: Port Forwarding and Jump Boxes.

RW01:
Configuring Default Routes:
To delete the default route, the following command was used:

bash
Copy code
sudo ip route delete 172.16.50.0/29
Making SSH Key w/ Comment:
The SSH key was created and moved to the specified location with the following commands:

bash
Copy code
ssh-keygen -C "RW01"
mv ~/.ssh/id_rsa.pub /home/zach/keys/RW01.pub
FW01:
Web Server:
The following commands were used to set up port forwarding for the web server:

bash
Copy code
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 10 description HTTP->WEB01
SSH Listen Address:
The SSH listen address was set using the following commands:

bash
Copy code
set service ssh listen-address 172.16.150.2
del service ssh listen-address 0.0.0.0
SSH for WAN to JUMP:
The following commands were used to set up port forwarding for SSH traffic from the WAN to the jump box:

bash
Copy code
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
set nat destination rule 20 description WAN->JUMP
SSH Edit WAN-to-DMZ
The following commands were used to allow SSH traffic from the WAN to the DMZ:

bash
Copy code
set firewall name WAN-to-DMZ rule 20 action 'accept'
set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'
set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 20 destination port 22
set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
Jump:
Base Setup:
The jump box was set up with the following commands:

bash
Copy code
sudo nano /etc/hostname 
make: jump-zach
sudo nano /etc/netplan/00-installer-config.yaml
To enable and apply netplan:

bash
Copy code
sudo netplan try
Create Zach User:
The Zach user was created with the following commands:

bash
Copy code
sudo adduser zach
sudo usermod -aG sudo zach
sudo reboot
sudo deluser champuser
sudo useradd -mk /etc/skel -s /bin/bash -d /home/zach-jump zach-jump
sudo -i
cd /home/zach-jump
mkdir .ssh
Copy SSH Public Key from RW01 to Jump
The SSH public key was copied from RW01 to the jump box with the following commands:

bash
Copy code
sftp zach@10.0.17.27:/home/zach/keys/RW01.pub RW01.pub
scp ./RW01.pub zach@172.16.50.4:
Set Up SSH Public Key Authentication for Jump User
The SSH public key authentication was set up for the jump user with the following commands:

bash
Copy code
sudo -i
cd /home



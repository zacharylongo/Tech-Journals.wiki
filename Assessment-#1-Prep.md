## Network 
![image](https://user-images.githubusercontent.com/71234688/223623211-12c0e1e4-b733-40f9-b0f9-4a3bc023a236.png)
## Edge01-Zach (10.0.17.130/24, 172.16.50.2/29, 172.16.150.2/24)

### Adapters / Wiring 
* Net adapter 1: WAN
* Net adapter 2: DMZ
* Net adapter 3: Lan

### Initial Setup
```
set service ssh listen-address '0.0.0.0'

set interfaces ethernet eth0 address '10.0.17.130/24'

```
### Pull down config on travel

``` 

wget - 0 edgeconf "https://raw.githubusercontent.com/zacharylongo/Tech-Journals/main/config"


configure
load edgeconf
commit 
save

```

### Load necessary config

```
configure

load vyos_config

commit

save

```

### Hostname, Route, Server name and SSH

```
set system host-name 'edge01-zach'
set system name-server '10.0.17.2'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service ssh listen-address '0.0.0.0'

set system login user vyos authentication plaintext-password <Password>

# Leave out this line till the end...
del service ssh listen-address '0.0.0.0'
set service ssh listen-address '172.16.150.2'

```
### Set Interfaces

```

set interfaces ethernet eth0 address '10.0.17.130/24'
set interfaces ethernet eth0 description 'SEC350-WAN'

set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'ZACH-DMZ'

set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'ZACH-LAN'

```

```
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone DMZ interface 'eth1'

set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
set zone-policy zone LAN interface 'eth2'

set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone WAN interface 'eth0'

```


### DNS

```
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set service dns forwarding allow-from '172.16.50.0/29'

```

### RIP

```
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'

```

## NAT Rules

### NAT Source from DMZ to WAN

```

set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

```

### NAT from MGMT to WAN

```
set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'

```
### NAT Source from LAN to WAN

```
set nat source rule 20 description 'NAT FROM LAN to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'

```
### NAT Destination from WAN HTTP to NGINX

```
set nat destination rule 10 description 'WAN HTTP to NGINX'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

```
### NAT Destination from WAN to Jump

```
set nat destination rule 20 description 'WAN to JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'

```
## Firewall Rules

### DMZ-to-LAN

```
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
ash
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'

set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'

```

## DMZ-to-WAN

```
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'

# Only use line below if NGINX needs network
set firewall name DMZ-to-WAN rule 999 action 'accept'
set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'

```

## LAN-to-DMZ

```
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log

set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'

set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from LAN to NGINX'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 10 destination port '80'
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'

set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 description 'ssh from mgmt01 to DMZ'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'

```

### LAN-To-WAN

```
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log

set firewall name LAN-to-WAN rule 1 action 'accept'

```
### WAN-to-LAN

```
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log

set firewall name WAN-to-LAN rule 1 action 'accept'
set firewall name WAN-to-LAN rule 1 state established 'enable'

```
### WAN-to-DMZ

```
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log

set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'

set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'

set firewall name WAN-to-DMZ rule 20 action 'accept'
set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'
set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 20 destination port '22'
set firewall name WAN-to-DMZ rule 20 protocol 'tcp'

```

## Traveler (10.0.17.30/24)

### IP/Config/Hostname:


* _IP: 10.0.17.30_
* _GATEWAY: 10.0.17.2_
* _SUBNET: 255.255.255.0_
* _DNS: 10.0.17.2_


```
$Password = Read-Host -AsSecureString
New-LocalUser "zach" -Password $Password -FullName "zach" -Description "Wow"
Add-LocalGroupMember -Group "Administrators" -Member "zach"

Rename-Computer -NewName "traveler-zach" -Restart

```
### Run as Admin:

```
# Install OpenSSH , does not install if "ssh" folder exists
if (!(Test-Path "C:\ProgramData\ssh\ssh_host_rsa_key")) {
    Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
}

# Start now and on startup
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

```
### Run as User:

```
# Generate Keys
ssh-keygen.exe -f .\ssh-keys 

```
### SFTP

```
sftp zach@10.0.17.30:ssh-keys.pub
scp ssh-keys.pub zach@172.16.50.4:travel.pub

ssh zach@172.16.50.4 
sudo -i
cat /home/zach/travel.pub >> /home/jump-zach/.ssh/authorized_keys
END
```
## NGINIX (172.16.50.3/29)

### User and hostname setup:

```
Sudo adduser zach
sudo usermod -aG zach
sudo hostnamectl set-hostname nginx-zach

sudo reboot
sudo deluser champuser

```

### Network Setup:

* IP: 172.16.50.3
* GATEWAY: 172.16.50.2
* SUBNNET: 255.255.255.0
* DNS: 172.16.50.2
### Example from (DT)
![image](https://user-images.githubusercontent.com/71234688/223871679-c988663a-3a0a-47ce-bf32-75980b212ab2.png)


### Username/hostname 

```
sudo adduser zach
sudo usermod -aG sudo zach
sudo hostnamectl set-hostname nginx-zach

sudo reboot
sudo deluser champuser

```

### NGINX

```
sudo apt install nginx -y

cd /var/www/html
vim index.html

The coolest page known to man
:wq

sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx

```

### DHCP
```
sudo apt install isc-dhcp-server -y

#backup
cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.backup

vim /etc/dhcp/dhcpd.conf

subnet 172.16.150.0 netmask 255.255.255.0 {
    option routers 172.16.150.2;
    option subnet-mask 255.255.255.0;
    option domain-name-servers 172.16.150.2;
    range 172.16.150.100 172.16.150.150;
    default-lease-time 3600;
    max-lease-time 14400;
    }


systemctl enable dhcpd
systemctl start dhcpd
```

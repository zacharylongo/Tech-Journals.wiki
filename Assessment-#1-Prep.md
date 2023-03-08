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

Insert Traveler config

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

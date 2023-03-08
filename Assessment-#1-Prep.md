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
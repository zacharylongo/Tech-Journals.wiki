# Setting up WireGuard VPN
## Edge01 / Firewall Rule additions
 
``` 

To allow traffic from the WAN interface to the DMZ interface, a new rule must be created as follows:

set firewall name WAN-to-DMZ rule 30 action 'accept
set firewall name WAN-to-DMZ rule 30 description 'Port Forward Wireguard from jump'
set firewall name WAN-to-DMZ rule 30 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 30 destination port '51820
set firewall name WAN-to-DMZ rule 30 protocol 'udp' ```

To set up port forwarding from the WAN interface to the WireGuard in the DMZ, NAT destination rules must be set:


set nat destination rule 30 destination port 51820
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol udp
set nat destination rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 51820
set nat destination rule 30 description 'Port Forward Wireguard from jump


Next, A rule needs to be added to allow machines within the DMZ to communicate with the internet:

set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4
```

### MAKE SURE TO DELETE RULE 999, IT WOULD BE POOR PRACTICE TO NOT DO SO

## WireGuard installation

To install WireGuard

```shell
sudo apt update

sudo apt install wireguard -y

#Changes necessary file permissions
sudo umask 077

#Creates WireGuard directory
sudo mkdir -p /etc/wireguard/

```

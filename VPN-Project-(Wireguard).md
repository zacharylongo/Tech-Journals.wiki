# Setting up WireGuard VPN
## Edge01 / Firewall Rule additions

To allow traffic from the WAN interface to the DMZ interface, a new rule must be created as follows:

`set firewall name WAN-to-DMZ rule 30 action 'accept'`
`set firewall name WAN-to-DMZ rule 30 description 'Port Forward Wireguard from jump'`
`set firewall name WAN-to-DMZ rule 30 destination address '172.16.50.4'`
`set firewall name WAN-to-DMZ rule 30 destination port '51820'`
`set firewall name WAN-to-DMZ rule 30 protocol 'udp'`

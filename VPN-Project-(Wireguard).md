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
sudo apt install wireguard``` done after adding rule 999 to DMZ-to-WAN

Before continuing: sudo -i elevates us to root on jump, necessary for next steps.

wg genkey | tee /etc/wireguard/private.key | wg pubkey > /etc/wireguard/server_public_key writes the private key to the file "/etc/wireguard/private.key", and writes the corresponding public key to the file "/etc/wireguard/server_public_key".

The next step in the guide asks me to decide between PIv4 or IPv6 peers. I went with IPv4 addressing block because our network is utilizing IPv4 strictly as of now. I will use the: 192.168.0.0 to 192.168.255.255 (192.168/16 prefix). 192.168.0.1 will be my servers IP.

sudo nano /etc/wireguard/wg0.conf creates a WireGuard configuration file (replace PrivateKey with server private key, replace PublicKey with clients publickey).




Changes explained:

PreUp = sysctl -w net.ipv4.ip_forward=1 enables IP forwarding on the server, which allows packets to be forwarded between different networks.
PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389 sets up a destination NAT rule that forwards incoming TCP traffic on port 3389 (RDP) from the VPN client to the target machine's IP address (172.16.200.11) and port number (also 3389).
PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389 removes the PREROUTING NAT rule after the VPN connection is terminated.
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE sets up a source NAT rule that masquerades the VPN client's IP address with the VPN server's IP address (192.168.0.1) when traffic is forwarded from the VPN server to the target machine.
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE removes the POSTROUTING NAT rule after the VPN connection is terminated.
Now time to create the client configuration file (/etc/wireguard/). Source: ClientConfiguration

vim client.conf creates a new file in /etc/wireguard/ directory (Like I said for wg0.conf, replace the PrivateKey w/ the client priv key, and the PublicKey should be the servers public key).


























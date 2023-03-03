
# Lab 6.1: Port Forwarding and Jump Boxes

## Summary:
During this lab we setup our jumpbox and configured port forwarding. No large issues were present.


## RW01:
### Configuring Default Routes: (RW01)

`sudo ip route delete 172.16.50.0/29`

## Making SSH Key w/ Comment: (RW01)
<img width="276" alt="image" src="https://user-images.githubusercontent.com/71234688/222785937-1a34b14d-7877-468c-a9a8-41324c47b1ab.png">

* _**Make sure to specify where the key is to be stored, in this case I stored it at /home/zach/keys/jump-zach**_

# FW01:
## Web Server 
> `set nat destination rule 10 destination port 80`
> `set nat destination rule 10 inbound-interface eth0`
> `set nat destination rule 10 protocol tcp`
> `set nat destination rule 10 translation address 172.16.50.3`
> `set nat destination rule 10 translation port 80`
> `set nat destination rule 10 description HTTP->WEB01`

## SSH Listen Address:

`set service ssh listen-address 172.16.150.2`
`del service ssh listen-address 0.0.0.0`

## SSH for WAN to JUMP:

`set nat destination rule 20 destination port 22`
`set nat destination rule 20 inbound-interface eth0`
`set nat destination rule 20 protocol tcp`
`set nat destination rule 20 translation address 172.16.50.4`
`set nat destination rule 20 translation port 22`
`set nat destination rule 20 description WAN->JUMP`

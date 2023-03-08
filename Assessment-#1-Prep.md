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

set interfaces ethernet eth0 address '10.0.17.127/24'

```
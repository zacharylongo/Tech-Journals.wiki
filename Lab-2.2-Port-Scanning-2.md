## Commands and Overview

* **The main goals of the assignment were to create enhanced Nmap scanning scripts (and analyze the outputs in WireShark).**

### Script example from lab:
```
nmap -p 135,139,445,3389 -A -sV --script=default,discovery -T4 --traceroute 10.0.17.97

```

* The above script runs an Nmap scan on ports 135,139,445,3389, displays all given information `-A` , shows version data `-sV` , runs Nmap scripts and performs a 4-hop traceroute on the target IP.



***

## Reflection:

* Overall I had little issue with this lab outside of `10.0.5.31` being down. (which impacted my results in two deliverables)

* A key takeaway is that `/dev/tcp/thehostip/thetcpport` is not an actual file/directory and is a placeholder for bash to be able to interact with network connections.
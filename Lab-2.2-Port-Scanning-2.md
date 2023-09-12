## Commands and Overview

* **The main goals of the assignment were to create enhanced Nmap scanning scripts (and analyze the outputs in WireShark).**

### Script example from lab:
```
nmap -p 135,139,445,3389 -A -sV --script=default,discovery -T4 --traceroute 10.0.17.97

```

* The above script runs an Nmap scan on ports 135,139,445,3389, displays all given information `-A` , shows version data `-sV` , runs Nmap scripts and performs a 4-hop traceroute on the target IP.

* [There are a lot of Nmap flags](https://github.com/zacharylongo/Tech-Journals/wiki/Nmap-cheat-sheet)


***

## Reflection:

* Overall I encountered zero errors in this lab and was able to develop my skills in scripting (Now specifically [Nmap and its flags](https://github.com/zacharylongo/Tech-Journals/wiki/Nmap-cheat-sheet))

* Before this lab I was unaware that Nmap had built in scripts (or that the --script flag existed for that matter)
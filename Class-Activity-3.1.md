## Goal: Create DNS enumeration scripts


### Deliverable #1 Script

```
for i in {1..254}; do nmap -p 53 -Pn 10.0.5.$i; done
```
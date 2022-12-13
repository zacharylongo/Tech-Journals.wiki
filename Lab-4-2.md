# 4-2: Small Enterprise Class Lab (notes)

* All connections between switches need to be trunkports, including all VLANS; as if multiple streams of VLAN's need to use a switch it must be truncated.

* **ALWAYS USE NO SHUT** otherwise you may have errors.


***
Relevant troubleshooting commands (via Micah)
* show run
* show ip int br
* show ip int
* show vlan br
* show vlan
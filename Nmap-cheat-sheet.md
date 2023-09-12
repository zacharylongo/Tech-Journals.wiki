## Nmap Flags

Here is a list of some common Nmap flags and their descriptions:

| Flag                | Description                                           |
|---------------------|-------------------------------------------------------|
| `-sS`               | TCP SYN scan: This scan sends SYN packets to target ports. It's the default scan type if none is specified. |
| `-sT`               | TCP Connect scan: Establishes a full connection to the target port. |
| `-sU`               | UDP scan: Used to scan UDP ports.                     |
| `-sV`               | Version detection: Attempts to determine the version of services running on open ports. |
| `-A`                | Aggressive scan: Enables OS detection, version detection, script scanning, and traceroute. |
| `-O`                | OS detection: Tries to determine the operating system of the target. |
| `-p`                | Port specification: Specifies ports or port ranges to scan. Example: `-p 22,80-100`. |
| `-oN`               | Normal output: Saves scan results to a normal format text file. Example: `-oN output.txt`. |
| `-oX`               | XML output: Saves scan results to an XML format file.  Example: `-oX output.xml`. |
| `--script`          | Script scanning: Executes Nmap scripts against target hosts. Example: `--script vuln`. |
| `--traceroute`      | Traceroute: Performs a traceroute to the target.      |
| `-T`                | Timing template: Specifies timing and performance options. Example: `-T4`. |
| `-iL`               | Input from list: Reads target IP addresses or hostnames from a file. Example: `-iL targets.txt`. |
| `-exclude`          | Excludes hosts: Excludes specified hosts from the scan. Example: `--exclude 192.168.1.1`. |

Please refer to the [Nmap documentation](https://nmap.org/book/man-briefoptions.html) for a complete list of Nmap flags and their descriptions.


Lab Summary: I look at ARP requests and replies in order to understand how they function.
***
Commands: "Windows+R" then I typed "cmd", "ipconfig/all", "netsh interface ip delete arpcache", "Ping"
***
Issues/Struggles: I was unable to see the replies on the last question of the assignment. Whether that is due to my own system or an error on my part I am unsure. I additionally struggled to get replies on the first portion of the assignment but was able to eventually get them out of trial and error.
***
Lab Questions:
* How to open an Admin Command Prompt
* How to clear the ARP cache
* How can you filter a packet capture in Wireshark to view just ARP packets?
* Any other Wireshark info that is useful
* Any issues you ran into and how they were resolved
***
* To open Admin command prompt, one must search CMD in the search bar or find it themselves. When opening CMD, right click to open the drop down menu where one should select "Run as administrator*
* To clear the ARP cache one must firstly open command prompt as an administrator. Secondly, one must type the command "netsh interface ip delete arpcache"
*To filter a packet capture to just contain ARP packets, one must simply type "arp" in the flter box above the packet listings.
* Useful Wiresharkl Info: "Who has [ IP ADDRESS ] tell ___" is a request, while "[IP ADDRESS] is at ____" represents a reply.
* I encountered an issue finding the replies from my pings, I was able to get the replies back after redoing the steps provided and restarting wireshark somewhere between five or six times. On the last step however I was unable to get the replies at all after roughly 8-10 restarts/retries. I was unable to resolve the issue and had to leave the question incomplete as I had spent over an hour attempting to fix the issue.
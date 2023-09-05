## Commands and Overview

* **The main goals of the assignment were to create simple scripts to ping hosts (and analyze the outputs in WireShark).**

### Example 1

* The following script pings the IP range and if a response is received it will pipe the IP address to a text file titled "sweep.txt"
```
for i in {2..50}; do
    if response=$(ping -c 1 -W 1 10.0.5.$i | grep -oE 'from [0-9.]+' | awk '{print $2}'); then
        echo "$response" >> sweep.txt
    fi
done
```
![Tech journal #1](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a5b1957f-f7b1-40d0-a403-967af0b3c36d)


### Example 2
* The following script does something similar utilizing the `fping` command. (Whilst also piping to a new document called "sweep2.txt"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/f09b1d64-b687-436a-8cc4-d1e93248092e)


***

## Reflection:

* Overall I encountered little to no errors in the completion of this assignment. In the future I should spend more time looking into regular expressions as I have been chronically underexposed to them.
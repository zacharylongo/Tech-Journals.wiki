# Tech Journal: Changing Root Password in Single User Mode

## Assignment Overview
In this assignment, the task was to enter single-user mode and change the root password within it.

### Notes
- Rebooted the system and accessed boot options by pressing a specific key sequence.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c68103a0-f14a-47f7-ba6f-6847f6326823)
  
- Selected the "OS Name" option and appended the following parameters:

[image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b2cccffa-82ba-4006-a337-b8910aa967b0)

- Entered the root prompt and executed the following commands:
 `mount -rw -o remount /`
Mount the slash (/) directory
`passwd`
Set roots password
 
* I then rebooted the system

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/6748d499-2e23-4241-824b-a060a8d31771)


### Conclusion
Upon completion, executed the following commands:
```bash
command_three
```
Restarted the system, enabling login as root if needed.

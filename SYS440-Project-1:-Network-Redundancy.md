## Base Configurations: Xubuntu-WAN and LAN

### Set Hostname:

*This is assumed you know how to set a hostname on Xubuntu. `Advanced network settings` tab should give you what you need.

Change champuser Passwd and add zach user:

```markdown
adduser zach
passwd zach
usermod -aG wheel zach

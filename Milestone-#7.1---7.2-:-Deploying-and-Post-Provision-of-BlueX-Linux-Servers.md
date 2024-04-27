## Deploying and Post Provisioning of BlueX Linux Servers

### 7.1

The first thing I did for this milestone was download the Rocky Linux ISO to start creating the Rocky boxes.

* Download it here: [Rocky Linux ISO](https://rockylinux.org/download/)

After sending the ISO over to my ESXI instance, I created a new VM with the following config:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ecaba66c-e27a-4a6c-b46b-225682245057)

Once the VM was created, I followed along the config for Rocky, making sure to create an administrator user and setting the root password:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0cfbeb72-7cde-40b6-96b8-7168335a7963)

I now needed to prep the box to be turned into a template/clone. I had trouble pulling [this script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) so I ended up recreating the file on my machine.

Here it is in case the issue replicates itself:

```
#!/usr/bin/env bash
 
 #
 # This is the sys_prep script
 # It will clear out all non-revelent information for a new VM
 #
 # some software
 yum update -y
 yum install open-vm-tools -y
 echo > /etc/machine-id
 
 # 1. Force logs to rotate and clear old.
 /usr/sbin/logrotate -f /etc/logrotate.conf
 /bin/rm -f /var/log/*-20* /var/log/*.gz
 #
 # 2. Clear the audit log & wtmp.
 /bin/cat /dev/null > /var/log/audit/audit.log
 /bin/cat /dev/null > /var/log/wtmp
 #
 # 3. Remove the udev device rules.
 /bin/rm -f /etc/udev/rules.d/70*
 #
 # 4. Remove the traces of the template MAC address and UUIDs.
 /bin/sed -i '/^\(HWADDR\|UUID\|IPADDR\|NETMASK\|GATEWAY\)=/d' /etc/sysconfig/network-scripts/ifcfg-e*
 #
 # 5. Clean /tmp out.
 /bin/rm -rf /tmp/*
 /bin/rm -rf /var/tmp/*
 #
 # 6. Remove the SSH host keys.
 /bin/rm -f /etc/ssh/*key*
 #
 # 7. Remove the root user's shell history.
 /bin/rm -f /root/.bash_history
 unset HISTFILE
 #
 # 8. Set hostname to localhost
 /bin/sed -i "s/HOSTNAME=.*/HOSTNAME=localhost.localdomain/g" /etc/sysconfig/network
 /bin/hostnamectl set-hostname localhost.localdomain
 
 #
 # 9. Remove rsyslog.conf remote log server IP.
 /bin/sed -i '/1.1.1.1.1/'d /etc/rsyslog.conf
 
 
 rm -v /root/.ssh/known_hosts
 
 #misc cleanup
 yum clean all
 
 #
 # 11. Shutdown the VM. Poweron required to scan new HW addresses.
 poweroff
 #
```
* After the box was correctly staged, I'd go to my 480-firewall (Vyos) and make a static route to the new network using the following:


```
#use "conf" to open configuration menu

set protocols static route 10.0.5.0/24 next-hop 10.0.17.200

```
* I would then configure DHCP on my Blue Firewall using [fw-blue_vars.yml](https://github.com/zacharylongo/Tech-Journals/blob/main/480-DevOps/ansible/inventories/fw-blue1-vars.yaml)  and [vyos-blue.yml](https://github.com/zacharylongo/Tech-Journals/blob/main/480-DevOps/ansible/inventories/vyos-blue.yml)

This is the expected output of `show service` after running the playbook:
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/8be4c8e2-8a0c-42d9-ad8e-362db87266cf)



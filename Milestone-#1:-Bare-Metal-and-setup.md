This page relays the content and steps of Milestone #1 of NET/SEC/SYS480 milestone #1.

### Table of Contents:

* Milestone #1: Bare Metal and setup
* 

## **VM'S created**

* xubuntu-wan
* 480-fw (firewall)

# ESXI Install

* _As a note, installation steps will be largely the same for everyone, however depending on what this is hosted on, there will be variation. For instance, my original server was having issues during installation. This required the use of Rufus to format USB's and the use of GParted to clean/reformat partitions. This will likely not be the case for you, however these are items to consider._

* DNS Server: 192.168.4.4 (and/or .5)

* Hostname (Unique to you): "super27"

My first step was to access IPMI (connected to 192.168.7.161) and logged in to a screen similar to the screenshot below. I logged in using user "ADMIN" (Others will have cncs-sysadmin) followed by their instructor provided password.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/72c39982-39f2-4bb0-a4be-0abb9182ea3f)

From the "Remote Control" tab I selected iKVM

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/01082099-9180-42a7-b8e5-7095b3dc15da)

I then used the power control setting "Set power reset" to reboot. During the boot of supermicro two screens will appear, on the second screen, I pressed F11 to enter setup.

I selected my first disk as my second was having issues. Utilize the larger of the two.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/86e9b1ec-bcfc-4eaa-bc74-2770804c574b)

Install in progress:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/103cbafe-9385-4d79-bf85-a1c0a3a0d3e0)

After successful install I would press enter to reboot. After reboot, I hit F2 to login using my root password. Hitting F2 should bring you to this config menu:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0be72b25-9c79-4165-8025-8250c35dfe4b)

Under "Configure Management Network" ---> "Network Adapters" I changed the selection to vmnic1 which was my connected cable.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ce888c3f-8053-4b05-9105-aa0264266ba6)

After this, I accessed IPv4 configuration and set my IP's. I made sure that my default gateway was the room gateway: 192.168.7.250.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/80092a02-3750-410e-9dd3-8db7e053f3dd)

Under the DNS configuration tab, I did the following. Which you should use your own hostname for.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b035f06d-fbcd-45d7-89a9-67301ca3f415)

Under Custom DNS Suffixes:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5fbb9f65-dc26-4dbf-a087-0291563fa12f)

* This concludes the basic ESXI setup. Pressing esc allows you to exit which then prompts you to apply your new changes and restart the management network. _(Which you absolutely should do)_

* Navigating to my ESXI (192.168.7.37), I logged in with my credentials defined earlier.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ae173210-9850-4006-b155-75cb48e44a1b)

**Reflection:** While others seem to not have had issues with this portion, I certainly did. The last person to utilize my server did not properly delete the contents of their partitions causing massive delays in the installation process. Additionally, a USB labelled "ESXI8" actually had ESXI 7 on it, which meant I needed to begin the process anew. Overall, this was extremely simple and non-labor intensive and serves as a good intro into baseline hardware configuration for ESXI. The class took quite awhile to figure out correct IP's and remediate hardware issues, however with a new professor teaching the class for the first time, this was expected.

# ISOS and Networking

*_Another note: I ended up installing all of the ISOS without the utilization of the jump server. It can be accessed at 192.168.3.120:8000_

 * The first thing I did was rename my data store to "datastore1-super27". This can be done by clicking the storage menu on the sidebar and right clicking the datastore you wish to rename.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/436dc2a8-2344-43e3-b4b1-af09dcf06d16)

On my newly created datastore, I would create an "isos" directory. From the same storage menu, open the datastore browser and select the create directory option.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ba673520-0e4c-4112-8654-2e6963fbede3)

After this, I would enable SSH under the actions tab.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/73d4bf5c-0c57-4522-a76a-a81a3dc4bba0)

Next, I used the "upload" button within the datastore browser to add over the Xubuntu and VyOS Iso's.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/8a793aa4-ee36-4b7b-804e-ffea0536e8c2)

Under the "Networking" tab on the sidebar ---> "Virtual Switches" I added a standard virtual switch named "480-WAN" (Making sure to remove the uplink)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9e5492bd-9237-41d6-900a-7f6d5ee66953)

Also under the "Networking" tab, I added a port group for the new virtual switch.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ab4297ec-7623-45fb-a7c9-ec752c42b3c0)

After this, you should now be able to see the newly created item under "virtual switches"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/dc392a02-5646-4b42-b8d5-e41c17341b1a)


* **Reflection** These steps were extremely similar to the ones I've taken in SYS-350 Enterprise Virtualization. Overall this went smoothly and I encountered no massive errors. In general, a lot of the actions I used can be accessed via right click on the box/networking tabs; this is vastly more efficient.

# 480-fw

***

From the "Virtual Machines" menu, I click "Create / Register VM" using the default creation type. I named the new view "480-fw" and set the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e479ca4b-9376-4a2d-820e-91831c0c0d80)

**IMPORTANT NOTE:** _It's recommended that you use the lowest common denominator in ESXI environments to ensure compatibility. This means choosing ESXI6/7 if those are present in your environment._

I would then select datastore 1 as I only have one at the moment. I would highly suggest utilizing your second datastore.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b2f18f9b-0bba-4cec-bc40-251023ea4ad8)

I would also make sure to add a second network adapter in the customization menu. My final settings were as follows:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/715016f8-049e-4383-b2a6-74d358dd9b30)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ad8cd563-ed48-42ac-9cc7-45185dc5bb6f)


**Note**

* _Make sure to thin provision your storage. We do not want to waste space_

I would then see the newly created VM and would power it on.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ce8a5cb5-73e1-4fef-a670-2f3a8563d600)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/10687cc0-808a-4375-a31f-aa5d580fa4db)

* _Default creds should be vyos & vyos_

After boot, I used the ```Install image``` command

I utilized all defaults except confirming the destruction of data.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5bd2797e-95a6-42ae-bf78-8444e5f40ae0)

Follow along with VyOS, making sure to set your user/pass to something you will remember. Making sure to use ```reboot``` when finished.

After reboot, I utilized the following string of commands to remove hardware (MAC) addresses.

```
configure
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit
save

```
Result of `show interfaces`

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/cbd4447a-4ae0-42ed-a0c6-3b70e5ec50f2)

I then used the following commands to enable ssh and set eth0 to dhcp. (Make sure you are in configure mode. Type `conf` to enter it.)

```

configure
set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0
commit
save

```
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/cf396a4b-ffeb-4999-9003-6d9d49b59809)

Finally, I used `exit` and `poweroff` to prep the VM for template creation.

From the VM settings menu, I removed the ISO from the diskdrive by selecting "host device" under the CD/DCD drive 1 menu.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e241e65f-96cd-4247-84f5-0c3f2d6d945b)

Then I right clicked the VM and created a screenshot named "base"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a98f3cb4-9bed-4d1c-a584-fd48f037d047)

After successful template creation, I then changed the second network adapter to "480-WAN" (As created beforehand)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5d7f748e-3bf8-47d0-a31e-c291549e4a1f)

I'd then boot up, login, and do the following:

```

configure
set system login user vyos authentication plaintext-password {SECURE_PASS}
commit
save

```

I then ran the following to define the IP's on both eth's with descriptions, gateway, dns, and NAT forwarding.

```

# Interface setup for eth0
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 192.168.7.161/24
set interfaces ethernet eth0 description CYBERLAB
# Interface setup for eth1
set interfaces ethernet eth1 address 10.0.17.2/24
set interfaces ethernet eth0 description 480-WAN
# Gateway and DNS setup
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set system name-server 192.168.4.4
set system name-server 192.168.4.5
# DNS forwarding setup
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding system
# NAT forwarding setup
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 translation address masquerade
# Setting system hostname
set system host-name 480-fw
commit

```

**Reflection:** Again, this was all review from past classes (Mainly SYS & SEC 350 where we've used VyOS) However this process really gives context to the setup of functioning virtual environments. The only key difference is that this process is not automated (Hmmmmm. I wonder what will happen in the following milestones....) Overall, great review of my prior knowledge that has further enhanced my comfort in such matters.

# Xubuntu and proof

Back in the "Virtual Machines" tab, we will now create our Xubuntu VM. _(Use the same storage that you did for the Firewall VM.)_

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fb5fccaa-2bf5-4fde-a6e2-fe9cc98890af)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/4731a73d-e18c-4aff-b7c9-9d240cb8d095)


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/878870a8-53f8-4f76-925d-9d2f1170cb11)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/849491cd-a03e-435d-b399-8132d64c7bf4)

After success, I accessed the console for the new VM in order to complete install.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fcf87d68-cc52-4e4d-9c06-2a417b1e8e0b)

* I used the defaults! Until the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/8f9d1fdf-d905-469c-ab78-27f6fea7b88e)

I then would make a user named "zach", make this unique and give it a "good" password. (Not p@ssw0rd....)

I hit restart after the install completed:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c15cd9f7-fdb2-4686-b775-bc8879711554)

The next time you boot, you should see a login like this. (I forgot to take a screenshot, so here's what it would look like on one of the Champlain Xubuntu boxes you've likely been given at some point)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/091a19ea-065d-493f-9044-2cef18c219b8)

First thing I did after logging in was run the following script provided by the instructor: (Go to the link if you'd like to see what it does 😄 )

```
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh
chmod +x ubuntu-desktop.sh
./ubuntu-desktop.sh

```

Cleaned my trail and shutdown for template creation:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/4568a351-699c-4696-9c36-cb1043218767)


 Before template creation, change the following like I did on my last box.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/1ef7df33-6a85-4005-b621-7c05bcc0a0f1)


Under the "Actions" tab there will be an option to take a snapshot just like you did before:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c5070736-c0ca-45c4-8f54-839c9983c6bc)

Before booting, change the network adapter just like we did before:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/305cbb3c-d7e4-45b1-a439-8af76c2ab9f0)

First thing after logging in, I created a new user:

```

adduser zach
usermod -aG sudo zach

```
You should then restart the box and delete the first user you created. (Unless it was already secure rather than default)

I then accessed network connections > wire connection 1 (on Xubuntu of course) and set the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/50f532dd-de7b-4bc5-a08b-0ae872a0c842)

Right after this, I set the hostname with the following

```
sudo hostnamectl set-hostname xubuntu-wan

```
* **I was now ready to video my demo.**

**Reflection:** Overall I had quite an easy time on this config. This process was easy, but extremely tedious; automation of this process is very necessary. This is a perfect experiment to teach the automation of VM creation in Vsphere and shows proper creation of templates (specifically changing network adapters and removing ISO's from the cd room.) As this course progresses, the core knowledge learned here will be quite important.




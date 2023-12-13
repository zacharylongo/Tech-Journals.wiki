* This journal details our process in completing deliverables involved with SYS-350 Milestone 10.

## Setting up QEMU KVM

We first started by installing the necessary software:

```sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager -y```

We then added ourselves (mutual user) to the libvirt group.

```sudo usermod -aG libvirt [insert user]```

After this, we started KVM with ```sudo virt-manager```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a3b8a1fc-679b-4a9e-a0ff-47be6fa6ce3d)

## Setting up Windows Image

### Windows PreInstall:

First order of business is getting both a VirtIO ISO and Windows (Server 19) ISO. We used an ISO's storage folder proprietary to the college, howevever VirtIO is publically accessible.

```
wget https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
wget http://192.168.7.240/isos/SERVER_19_x64_FA23.iso

```

Creating the new VM (Using "File" --> "New Virtual Machine")

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/16bd5aae-bc56-4e97-890c-70d8ffc4ed01)

Local Install Media (then pressed forward, which means next)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5c3bb427-d0c3-4790-a40c-4710df968c0d)

Clicked "Browse Local" to get to the following Menu

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/afa5deaa-ba77-4325-a800-134a0630a65a)

Select your new Server ISO and press forward to get to this page:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/f9955eae-d812-4e02-8584-1bd33c278cd9)

* _If there is a permissions error notification, click yes to correct it._

Used the following settings:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/04523c55-607d-42a3-951d-3adc10d60808)

Selected "Select or create custom storage" ---> "Manage"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0017b01a-8089-4418-b024-89d6ff90aa6e)

Selected Green arrow (Which says "Create New Volume" when hovered over)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5f860d61-74d0-41f6-8198-b9eeb044ef91)

 * In the "Create Storage Volume" menu, we named ours zullioserver2019.raw (using raw format from the dropdown)

 * When then went back to the menu, pressed "Finish" 

 * We then made sure our storage volume was selected and click "Choose Volume"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c141fa16-da59-43b0-a985-0c5ead79bd66)

* "Customize configuration before install"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c709216e-2ba2-46fe-9ae4-b695a309e82d)

* Pointed cdrom 1 to our windows server. (Might need to use "Add Hardware button")

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fbdd76d2-9324-4338-89d2-6773a58528d8)

* Pressed "Add Hardware" --> "Storage" --> Made "Device type" "CDROM device" through the dropdown. We selected "Selec or create custom storage" and then "Manage"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9c8e0416-8a0e-44ab-8e21-f40dfdf5c3ae)

* After this, we set the NIC under "Device model" 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/402fed02-56b6-4d11-98cd-96c45634ca26)

* In "SATA DISK" we used the dropdown again, making sure to click "Apply"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c562010e-fe48-45ad-98c1-5a46d4f78eeb)

* We then clicked "Begin Installation". After which we chose to use the desktop experience and custom configure our boot.

* When loaded drivers:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/3457e788-f914-4656-84fb-3469cd75b989)

* We chose these 2019 drivers:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fe847fd4-25e6-40e9-88e1-31c8e7bd7988)

* We then continued normally through the rest of the install.

* Once logged in for the first time, we opened the server configurator in powershell:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e0d05d96-0415-457b-a894-d52160498112)


* Set time/date

* **UNDER OPTION 5 MAKE SURE TO SET UPPDATES TO MANUAL**

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/df279127-928a-45ce-9741-d620975cbbe1)

* Typed in the following commands to ensure proper execution / connection:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/2f9fd737-9e25-46c3-b54f-b309185b848b)

* Enabled RDP:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0aa707ae-8a6c-4032-897a-e6cc647a6f26)

* After moving virtIO onto our machine we started the install:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/60af5a4c-1516-4675-a524-f2875c7c37a3)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a47b92da-886b-425a-a562-bd2c4d0d39cb)

* We then ran the following in an elevated powershell session in order to install chrome:

```

(New-Object System.Net.WebClient).DownloadFile('https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi','chrome.msi')
.\chrome.msi

```
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/77345af2-0b14-4b56-bb9f-31d6060b9992)

* We then utilized the following command to install Cloud Base:

```
(New-Object System.Net.WebClient).DownloadFile('https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi','cloud.msi')
.\cloud.msi

```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/296eaf09-020e-4d14-a7b3-03d6d9b25f9a)

* Clicked next for default settings

* Using the dropdown, we selected COM1 as the serial port. We also checked the bottonm box "Run Cloudbase-init server as LocalSystem"

* We had no issues after checking the box, however other student's mentioned some sort of issue with it.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e080e465-953b-4f7b-b803-08276b30305c)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/349e3603-f6df-4049-bb4b-47f05cb557f6)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/6e9f5f7f-95b4-4b4e-92ff-12f0d5b081e1)

Post install we ran the following:

```

source ~/openstack/bin/activate
source ~/Downloads/zulliodomain_oadmin.sh

```

and ran the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ca198d70-d9d7-4543-97b7-444368c6efef)

* We then created a floating IP from external:

```

openstack --insecure floating ip create external

```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/94ba1f7b-97fc-450f-987f-c4aec95d2380)


* Created security policy to allow SSH and RDP:

```

openstack --insecure security group create rdpallow
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress rdpallow
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 3389:3389 --protocol tcp --ingress rdpallow

```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5d83f5a5-085f-49ea-b82f-8a438b89a264)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c2c65bd7-90f4-425f-ad7a-df4f1a89c69e)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/dd0916cc-39a4-4d6a-b456-04dacf30af37)

* Generated a new keypair

```

openstack --insecure keypair create --private-key ./oadminkeypair.pem --type ssh oadminkeypair
chmod 0400 oadminkeypair.pem

```

* Imported the image to openstack and created an instance:

```
openstack --insecure image create --disk-format raw --min-disk 20 --min-ram 4 --file ~/zullioserver2019.raw --private zullio-windowsserver2019-image
openstack --insecure server create --flavor m1.medium --image zullio-windowsserver2019-image --network zullionetwork --key-name oadminkeypair --min 1 --max 1 --config-drive true zullio-windowsserver2019-vm

```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/4b010864-0273-4945-9097-94cb719e0d48)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/229ecd02-af0e-4149-9391-0e03eb5533c8)

* We then waited a significant portion of time for the VM to fully build.

* We also made sure to associate the floating IP to the instance as follows:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/d771c68e-a489-4ebe-a6c1-0e7df67dd6d7)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/80e63161-e832-4dbf-8df2-204ade244bf4)

* Opening up the instance console:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/6cec1237-78b5-464d-95fc-9830a9eef7eb)

* We then set the box up as you would with any windows server '19 boot.

* Going back to our Ubuntu box, we set up remmina: 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0f6e4b02-9964-4c10-a26d-9ee5bd40fb8d)

* With that done, we produced our final deliverable!!!!!

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5739600d-2692-4449-b7a8-4a18d539907b)



***
## Reflection:

Overall, we had very little difficulty with this lab. We had done all 10 of the Open-stack tutorials right before completing this lab, so Openstack was fresh in our minds. The only ~important~ issue we encountered was an issue with our keypairs and floating IP's, likely due to improper deletion at the end of the OpenStack tutorials. This caused us to have issue pulling over the necessary files, starting our instance, and connecting via the floating IP. In the end, we recreated these assets and simply recompleted the steps necessary and were met with immediate success.

Having now used ESXI/Vsphere, Openstack, and HyperV; I can say that the time required to reach the stage would have been far less utilizing these other services (particularly ESXI/Vsphere). I cannot see a scenario where'd I'd prefer these methods over those used in ESXI/Vsphere however I do think that there are many features I didn't fully explore; meaning there is likely some sort of use-case that OpenStack would be better suited for. Overall this lab was a great first experience in OpenStack and I'm glad that it was completed with very little incident.



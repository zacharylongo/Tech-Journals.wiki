
## Important info for Zach:

* Management console: 192.168.7.19

* Password = p@ssw0rd (Wow! So creative...)

* MAKE SURE THAT BOTH DRIVES ARE WIPED. If larger drive has an install, it will prioritze its information due to the boot order.


# Milestone 1

## ESXI Config 

***
* My first step was to access the IPMI of the server. My Ip for my IPMI is/was `102.168.7.52`

* The menu looks like this....


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9452ff58-7c45-40b2-815f-98e54e05a87f)

Next, I navigated to "Remote Control" and clicked the "ikVM/HTML5" tab

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/2345815b-fbbc-43e2-8790-821354047120)

This should cause a pop-up. After restarting the server with the "Power Control" option you should be able to press f11 to get the following boot menu:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/abb81fd1-49e5-4be7-b6d8-825772ee2c6c)

* _When this appears make sure to select General UDisk5.00"_
* _After this, select the ESXI installer to get the ball rolling_
 
After this, make sure to select the smallest drive. Which in this case was the MICRON 1300:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/97aeb82a-62ae-4e16-9d47-118c8e9f5973)


* _Make sure to overwrite the prior VMFS datastore_ 

* This can be done using the "Install ESXI, overwrite VMFS datastore option

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/91790f20-d9a2-4bd3-a5b6-0391efa43b15)

* After pressing enter and establishing a root passwd (and then hitting enter again) the install should begin. When it's finished the following will pop-up:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5c9fb717-23d6-4ac6-9e97-2de05823923c)
 
* Next, I physically removed the USB with the boot onit and pressed F11. 
* You must then select the drive which you installed ESXI on.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/02af20b8-1369-43ea-8b4c-1faebe3cebf7)

* **Press F2 before doing anything at this screen**

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b97b1c9f-30a4-47b0-bc5a-39d25dee6509)

* From the "Configure Management Network" ---> "Network Adapter" you can set the adapter to whatever interface you have connected. (In our case it was vmnic1)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9d74608b-7f4e-495f-8da5-01ea7cc43f37)

* Next go to "IPv4 Configuration" and input your IP info. In my case this was `192.168.7.19` with a /24 subnet and a gateway of `192.168.7.250`

* Then go into "DNS Configuration" and set your DNS server. In my case it was `192.168.4.4` for my primary DNS Server and '192.168.4.5` as the alternate.

* Finally, create a DNS suffix. Mine was `cyber.local` Press ESC, apply changes and restart the box (Saying yes to the prompts you get)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/32e09553-919a-4474-939b-f6f0b93757db)

* Now you should be able to access your ESXI! (By typing in its IP address)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e55291cc-740e-4579-9700-e038ed024add)


## Datastore and Virtual Switching:

* In "Storage" select the "Devices" tab and select a space drive (the larger one we didn't select earlier). Use the "Actions" tab and clear the partition table.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fa8ef6a3-794d-4407-9330-adc0aa8d8cd0)


* Next, navigate to "Datastores", press "New datastore" and utilize the following configuration when you get to it:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/bca27071-a3a5-4ee5-a7bb-f9d67c0a5de7)

* Make sure to select the erase data option on the drive before completion.

* Navigate to the "Datastore browser". Upload the required ISOs to an "ISOs" folder on datastore2. 


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5de950ae-b6c3-4ef5-b724-f7350e6cfb73)

* After this is done, navigate to "Networking" ----> "Virtual Switches" ----> "Add standard virtual switch" and fill in the info it asks for.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b643fee7-46de-4178-be6e-be5fbf47b371)

* Next, go to port groups and click "Add port group"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fef80943-26b8-4747-8ddb-9e692f3585f9)

* Virtual Switch after creation:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/91e3a527-209e-432c-8050-b9350b447ab4)

## GW01 Setup

* Navigate to "Virtual Machines" then to "Create/Register VM". Copy the following configuration (Making sure to Thin Provision your disk, which I forgot to include in my screenshots)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0c16ce73-283e-41a0-b303-3c6fbfcb3f6c)


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5bfb4639-685d-4958-8a40-04946fdd50f2)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/fe145f1d-2164-43c6-8222-bcc434be4992)

* After this is complete, go to the "Virtual Machines" tab and select your newly created device. While there, go to "edit' and apply the pfSense iso, save, and reboot the machine...

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c30abf2e-a100-4799-acf6-f3d39a9eafad)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/3576d0a8-d1e1-4f29-b44e-19387fc7174d)

* Accept and install. Making sure to set "Auto (UFS)" and "Entire Disk"
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0c757575-707b-48b3-85e4-833be1dd287e)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0a922628-aee7-4b62-badc-2918f983f09a)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ffa41f49-f6c8-4e17-85b3-348c2d2a3dcb)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/21440ed1-1fdc-410e-970f-17e7f8d0a341)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c3533603-bcae-448c-98f1-3981b8756ff6)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ee1f99aa-8390-49a2-bca7-9bac982745d4)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/295bbf5e-2421-449a-b370-527502d8b435)

* Now reboot. After the reboot finishes, set the WAN interfaces and LAN interfaces.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/212eef55-b986-4aa8-87a3-db3c5fc8c512)
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/d5b53cbd-34be-4551-830d-e178a10aa104)

* When the following options appear, choose "2" to configure your interfaces using your assigned IP addresses.
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b22fc0a7-6e99-4dd6-9c34-65a2a0105946)

* _Optional:_ Ping google.com to verify connection and DNS.

## Xubuntu

* Using the same process as before, create a new virtual machine. (This time with some beefier stats and using the Xubuntu ISO.)
* After opening the VM's remote console via ESXI, you should get a menu like this: 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/8ddaf1eb-04e7-48db-a928-cf864218898f)

*Utilize minimal installation:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b8f264f8-6d37-484d-b445-5a69b0f914b1)

* Make sure to select "Erase disk and install Xubuntu" saying yes to all prompts. This should start your install!

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/963e9d98-dc19-447f-aaa1-1fce294bd2c8)

* Now, restart your new box. When the restart is done, you should see the default xubuntu login portal appear!

* As always, go to "advanced network settings" and begin configuring your device to your designated addresses.

* When this is done (correctly), you should be able to navigate to your PfSense main page (mine was at `10.0.17.2`)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e8751356-dd39-4bd2-87ea-e3dc098ef095)

* Login using your default credentials and start using the pfSense wizard:
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e9c5b920-0459-4c7a-a6f8-c38efa79316a)

* Feel free to use 1.1.1.1 as a DNS for now. This will likely be changed later.

* The only changes you will make are unchecking the box labeled "Block RF1918 Private Networks" and check "Block bogon networks" if they aren't set that way already.

* Assuming you've set an admin password and followed instructions thus far, you should get a completion notice like this:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/84325e74-3987-42d0-8eb7-3cc67828efcb)

* Our final step is to go into ESXI and create snapshots for all of our boxes. This ensures that if we run into problems later we have a stable point to fall back on. This can be done by clicking "Take a snapshot" and saving it as an appropriate name. For my case, I named it "Base".









* This Journal details my experience and steps taken for Milestone 11 of Hyper V


## Windows 2019 Install

* Firstly, I followed the lab's instructions and used rufus to flash server-2019 onto a USB drive in the class

* I then signed into my IPMI, navigated to the "Remote Control" tab, selected "iKVM/HTML5" and then pressed the relevant button:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/231cc0c8-d75f-4b83-8954-b025523ea096)


* After opening my existing super micro server, I pressed f12.

* Provided my root login:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/cf8882c0-176f-48d0-8341-ba1edc7bc0c0)


* Terminated my old VM's:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/064400ff-9e5a-46c0-859b-75414068137e)

* I **MASHED** f11 when this menu came up:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/d8a9377b-9280-4036-9bd7-b71e1577860a)


* Booted from general UDisk 5.00

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/af2c3cc3-c7fa-44c3-a4c6-fa2cac30a222)

* When windows is ready, this should appear:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/aa623210-791b-4c52-9a8d-87b2ddc2e802)

* Went through the install normally,  making sure to select the 2019 desktop experience.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ed64e3c5-02aa-4892-9aac-04d9c292ae80)


* Did custom install: 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9c691d1f-b027-4a8b-81df-b70da2422066)


* Deleted old drive partitions. (This could be done by highlighting each partition and selecting delete)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/60bed227-2464-4aa3-a51e-972f05daccb7)

* Installed windows on Drive 1


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/f6dc6e37-2a3f-4ad1-8c23-06a5d6a2b2f2)

* Configured credentials. (Save them)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/813b3590-c48c-4ce6-846e-64e7570c72db)

* With a CTRL-ALT-DELETE macro (Top of screen), we are now into our windows server 2019 box:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9683a824-15c4-4106-b676-6dee1b2e408a)

## Post Install 

* Said yes to discovery:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/620e00e6-03dd-41d7-98f1-10a127699ed9)

* Opened Server Manager. Then went to Network and Adapter Settings:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/34817788-4276-4c73-830f-4f40eb7327df)

* Went to Network Connections, then edited the properties of Ethernet 8:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ecef15b1-903f-456c-a1c8-88281c58e459)

* Selected IPV4 in the dropdown:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/236f17bd-9ccc-430f-8c08-abde406efa08)

* Set my IP's and gateway accordingly (This will be different for you)

* Pressed Ok to confirm.

* Attempt a `ping google.com` to verify your connectivity

* If successful, install google chrome (and then chrome remote desktop after)

Powershell command to install chrome:

```

(New-Object System.Net.WebClient).DownloadFile('https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi','chrome.msi')
.\chrome.msi

```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/af7226c1-7047-41f2-94cd-3b0c7ee690a4)


*  Chrome should now appear in your search bar:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c1693a82-6003-467a-9ee9-348a0c4755e5)

* I highly advise that you download chrome remote desktop. It can be found at ``` remotedesktop.google.com ```

* Clicked the following boxes to add / install CRD:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/15eedc82-a7c1-491f-b175-e4f3161cf9e5)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e3384619-da6b-4c28-a81e-44897cf7ab58)

* Hit add extension

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/766f8504-8b50-4cd4-81f4-6811e9a561bd)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/769362a1-2c2e-41d2-8fda-8213b90ad22e)

* The installer should be in your downloads folder. Click to install, this is all you need to do to get it working.

## Hyper-V install

* Installed Hyper-V with the following

``` Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart ```

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5e367b43-819d-4dad-9f91-01bf6871833e)

* After install, navigate to  Hyper-V using the bottom left search bar behind the windows button. 

* Back in Powershell, set the hostname:

``` Rename-Computer -NewName "Super9" -Restart ```

* Once logged back in, go to Hyper-V. From there, select your new machine (Super 9 in my case), right click for the dropdown and click "Virtual Switch Manager"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0aff96e6-5943-451c-ad6f-6bbee28b8b41)

* Select "New Virtual Network Switch" and click Create new virtual switch while "external" is selected.

* The following is my config:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/433b1e7a-80f5-4bc5-90c4-c3ed7ceb0e71)

* This is ok:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/01369fc7-a5c1-40e5-8a52-772331dbd4b4)

* Repeat the process, this time selecting internal:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/2a2ff147-1c03-45bf-9329-62f3299d9120)

My config. Make sure to click "apply"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/39fbf82e-9a61-41b7-bd19-8fe4b8c3f988)

* Back in server manager, click remote desktop and enable it.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/af073d67-1d56-4cf9-8920-7fa3b5b669e6)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b4c8766d-b969-4343-9ac6-b5220e779d17)

* Apply and Ok

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5b03ece0-5cc9-461d-ab35-e24fe9a55fac)


## Nat Switch

* Repeating the same process as earlier (Through Virtual Switch Manager), Create a new internal switch

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/49a4ea42-6192-46cd-ae3f-8ab3fa5f2c14)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a05950e3-b17b-4562-97c4-abcf581fa308)

* Refresh Server Manager and select nat "IPv4 address assinged by DHCP...." under the vEthernet entry for "nat"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/acf11b5f-ab7e-4111-af89-76afdf1c141e)

* Back in network connections, select the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/94289e7e-b822-4f9e-a4c5-56856e1acd13)

* IPV4 settings as we did earlier, Making sure to set and apply the appropriate addresses.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/404ac15a-1bb1-4253-b1a8-144775ad4de0)

## Windows Admin Center

* Navigate to the install at https://aka.ms/WACDownload

* Run the following to start it (or just find and click the .exe)

```
.\Downloads\WindowsAdminCenter2306.msi

```


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/81dc79e0-22b9-464b-888a-f714c111a837)


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/44d113d4-56ff-445f-99b7-96c45a100538)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/d567db23-5026-4a98-8078-ab815ec081d3)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/1d15ca1f-8023-49f5-a3d0-3a51a343b82a)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/6ad4d815-42ee-4ca5-ad51-80e83c416313)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/b1a2f5e0-5743-426c-8f7e-80692f926ec8)

* Navigated to "https://super9" and logged in.

* Navigate to Virtual machines. (settings icon, "extensions" , "Virtual machines and switches"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/84487699-2508-44b9-9d9b-1f392f1dc1fe)

* Go to all connections and select your box.

* Navigate to the virtual machines tab:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ae2b9da2-91d4-47fc-9533-0d1f56d6deeb)

## Format an extra drive!

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c0f05145-11ea-4715-8013-17346c7308a9)


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/60c54849-b996-4d87-b488-920020bff39d)


* I changed mine to Z: for ease of remembrance

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/cc670ffe-1eaa-4b17-8b2a-7b3a2c9f6334)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/ebb35183-5177-4571-815e-a96cb686db49)

* I made mine 75% of the drive and assigned Z

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/3a563517-273d-4697-a340-ce7c839288b8)

# Attempting to create Windows 11

* I encountered massive issues when duplicating this step for windows 11 (not the firewall). I would get alternating errors saying my system did not meet the standards for windows 11 AND that my drive was corrupted. (Neither were true and I had someone verify this) My steps seemed to work just fine for other environments, just not my own. Therefore I will include my commands!

* Use admin shell

* Creating folder structure

```
mkdir "Z:\ISO"
mkdir "Z:\VM_FILES"
(New-Object System.Net.WebClient).DownloadFile('http://192.168.7.241/isos/pfSense-CE-2.7.0-RELEASE-amd64.iso','F:\ISO\pfsense.iso')

```

* Created VM
 
```

New-VM -Name "fw-super9" -MemoryStartupBytes 2GB -Path "Z:\VM_FILES\fw-super9" -NewVHDPath "Z:\VM_FILES\fw-super10\fw-super9.vhdx" -NewVHDSizeBytes 16GB -Generation 2 -SwitchName "HyperV-WAN"

 ```

* Processor Count:

```

Set-VMProcessor "fw-super9" -Count 2

```

* Network adapter and its connection to switch:

```

Add-VMNetworkAdapter -VMName "fw-super9" -Name "LAN-INTERNAL"
Connect-VMNetworkAdapter -VMName "fw-super9" -Name "LAN-INTERNAL" -SwitchName "LAN-INTERNAL"

```
* PF sense (Firewall) ISO to VM:

```

Add-VMDvdDrive -VMName "fw-super9" -Path "F:\ISO\pfsense.iso"

```
* Turning off Secure boot:

```

Set-VMFirmware -VMName "{VM_NAME}" -EnableSecureBoot Off

```

* Dictating boot order:

```

Set-VMFirmware -VMName "fw-super9" -BootOrder $(Get-VMHardDiskDrive -VMName "fw-super9"), $(Get-VMDvdDrive -VMName "fw-super9")

```

## FW Config

* Start the VM by highlighting it and clicking "start" in hyper-v.

* Right click it and hit "Connect" 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e16df993-6943-414d-b193-0c08cb324e26)

* From here, follow defaults until the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/72087018-ebf5-4036-8ad3-f19a4ccda3af)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/19d64d6c-e361-4211-b954-d031caf0eff0)

* Make sure to select GPT

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/874d2a2d-ed2c-4dac-a2d9-faf5e3186b06)

* Commit


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/6796ea52-0952-43ce-8af6-3dd83f48b2c1)


* When Setup begins:

Say no to vlan setup

Select hn0 as WAN

Select hn1 as LAN

Proceed.

* Enter Option 2 then Option 1 and N to DHCP

* Set IP

* Subnet should be 24 bits

* Set an appropriate Upstream gateway

* It will be your default gateway

* Skip IPV6 Setup.

* Attempt to ping an outside website using the shell (Option 8)


***

* Select Option 2 to setup the LAN

* Say no to DHCP

* enter your address

* 24 bits

*  Skip Ipv4 upstream for LAN and WAN

* Say yes to "Configure IPV6 address LAN Interface via DHCP6"

* No to enable DHCP server on LAN

* Yes to configure LAN interface via DHCP6

# Creating windows 11 VM 

* As stated before, this did not work for me; but easily worked for my colleague who was also working on the assignment at the same time. Be careful to install things in the right directory and follow system standards. More details in submission doc.

* On windows server download iso from: https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/: (Select hyper-V gen 2 option)

* Extract:

```

Add-Type -Assembly "System.IO.Compression.Filesystem"
[System.IO.Compression.ZipFile]::ExtractToDirectory("C:\Users\Administrator\Downloads\WinDev2311Eval.HyperV.zip","Z:\VM_FILES\WinDev2311Eval")

```

* Extract Hardrive file from zip:

```

New-VM -Name "WinDev2311Eval" -MemoryStartupBytes 8GB -Path "Z:\VM_FILES\WinDev2311Eval" -VHDPath "Z:\VM_FILES\WinDev2311Eval\WinDev2311Eval.vhdx" -Generation 2 -SwitchName "LAN-INTERNAL"
Set-VMProcessor "WinDev2311Eval" -Count 2

```

* Start the VM (where the problems began)

```

Start-VM "WinDev2311Eval"

```

* You should be able to access it through the connect tab as you did before.

## Alternate Steps

* Instead, I did this with a windows 7 VM (Yeah I know)

* Network the box as you would with anything else. Routing its default gateway through your new firewall,

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a39a3fca-7f7a-41c5-a097-9c6f9a3e609e)


##DHCP

* From your newly created VM, navigate to 10.0.5.2 (our PFsense)

* Configure it through the wizard (making sure to name your newly created domain)

* Go to services and click "DHCP server" From there just fill in the fields.

* **REMEMBER TO HIT SAVE OR YOU WILL LOSE PROGRESS**

* Go back and set your adapter to DHCP <3



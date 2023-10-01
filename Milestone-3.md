# Milestone 3: Nested Virtualization and Templates

## Preliminary Steps

Use AD350 to assign DNS records for the following:

* nested1: 10.0.17.20

* nested2: 10.0.17.30

* nested3: 10.0.17.40

Powershell commands (if you don't use the GUI)

```
Add-DnsServerResourceRecordA -CreatePtr -Name "nested1" -ZoneName "zachary.longo.local" -AllowUpdateAny -IPv4Address "10.0.17.20"
Add-DnsServerResourceRecordA -CreatePtr -Name "nested2" -ZoneName "zachary.longo.local" -AllowUpdateAny -IPv4Address "10.0.17.30"
Add-DnsServerResourceRecordA -CreatePtr -Name "nested3" -ZoneName "zachary.longo.local" -AllowUpdateAny -IPv4Address "10.0.17.40

```

## Autostart

Enable auto start for your VM's using the following drop-down:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c37fa4e2-5539-47bd-a51d-1b0590787f4a)

Do this (in order) for mgmt1, ad and vcenter. You should see what the boot order next to the machines in Vsphere.

## Nested ESXI

* After selecting your datacenter (In my case it was SYS-350) under actions you should see the following:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a62ffcda-d422-4a51-897a-29c97ab6d975)

* Provide the following address for your OVF Template. `http://192.168.7.241/ovas/Nested_ESXI7_Template.ova`

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c61c898f-1ad2-4331-97b4-6ab17a25afdc)

* Follow as normal, using datastore2 and making your hard-disk thin provisioned. (We do not want big VM's)

* Make sure to select 350-WAN as your network.

* Do the same for the other two VM's making sure to set their corresponding hostnames appropriately.

## Templates:

* First configure DHCP on ad350 using the following commands:

```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name "zach-scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain zachary.longo.local -DnsServer 10.0.17.4 -Router 10.0.17.2
Add-DhcpServerInDC -DnsName "ad350-zach.zachary.longo.local" -IpAddress 10.0.17.4
Restart-service dhcpserver
```
* Next, go into "Configure" ---> "System" ---> "Services" ---> enable SSH.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/4170df12-efe9-4f71-8be7-6e3dd79262b5)

* On your ESXI box, use wget to get the Ubuntu ISO. (The following is what I did, making sure to put the ISO in the "ISOs" folder!)


```

cd vmfs/volumes/datastore2-super10/ISOs/
wget http://192.168.7.241/isos/ubuntu-22.04-live-server-amd64.iso

```
* Next, In VCENTER create a new ubuntu VM using the file you just dropped in your datastore. (I named mine ubuntu.base.template as it will be the template for my base versions of Ubuntu. (Please make sure you thin provision this as always)

* Follow along with the OS's instructions for setup once the machine has booted.

* After successful boot, use the following to update, install open-vm-tools and perl.

```
sudo apt update -y
sudo apt install open-vm-tools -y
sudo apt install perl -y

```
* After the installs finish, remove the ISO from the machine's cd-drive.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/78f219bf-73af-4e2f-b192-29df62be4cfe)

* Then, take a snapshot of your new base Ubuntu box! 

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c115871c-762a-4aae-8dc6-3294325152bf)

* Under the same menu that you right-clicked to access earlier, there should be an option to convert the VM to a template.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0ee4c46b-0c06-4216-a8ef-550f446b541e)

* After this, navigate to "VM Customization Specifications". Make a specification for this Ubuntu distribution:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/5429b4ce-d806-4855-a8d2-6222f7735364)

* Make sure to configure time for your local timezone <3

* Additionally, make sure you specify your network settings:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c1aa8c91-f60e-4e2a-9840-5a4b11e0f621)

* For DNS, I used `10.0.17.4` but this won't be the case for everyone.

* Back in the main menu, right click on your template and use the option "New VM from This Template"

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/f552e6b9-071b-4109-96a6-4d84f34f37f7)

* When making your new VM, make sure to select "Customize the operating system" this will allow you to use your specification from earlier.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/34e6873c-80d5-4343-90e8-d70d2bafdd08)

## Rocky

* The process for the Rocky template is identical to that of ubuntu. (IE moving the ISO to your datastore, creating a template and specification.)

* The only difference is are the commands to install per and open-vm-tools:

```
sudo dnf update -y
sudo dnf install perl -y
sudo dnf install open-vm-tools -y

```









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


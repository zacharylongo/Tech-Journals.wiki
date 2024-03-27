# Certificate Authority and SSO
 
First I would SSH into my domain controller as my administrator account on my Xubuntu-wan / management machine:

<img width="461" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/72103140-8035-45b5-8ffd-410eeb2eb369">

* I would then attempt to install the CA using the following commands whilst _using the GUI to configure_. 

**(Do not use the GUI to configure, this was a critical error that cost me hours trying to correctly install / remediate)**

Commands:

```

Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -CACommonName "zach-dc1-CA" -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -credential (get-credential) -HashAlgorithmName SHA512

```
Under the administration tab in Vsphere, select SSO → Configuration. From there, Identity Sources --> Active Directory Domain and select "Join AD":

<img width="438" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/f4571c43-2825-4fee-ace1-19f17988acad">

I would then reboot the node to apply changes (Can be found under Administration --> Deployment --> System Configuration --> Reboot Node)

<img width="467" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/6ac8a3c0-2a30-4fdf-8dde-2d352796a831">

<img width="463" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/67e611e7-2177-42a9-bc11-cd27e552bad9">

After the node successfully rebooted, I used the following commands to create my OU and the required user:

```
New-ADOrganizationalUnit -Name "480" -Path "DC=zach,DC=local"
New-ADOrganizationalUnit -Name "Accounts" -Path "OU=480,DC=zach,DC=local"
New-ADOrganizationalUnit -Name "Services" -Path "OU=Accounts,OU=480,DC=zach,DC=local"
$password = Read-Host "Enter a password for the user" -AsSecureString
New-ADUser -Name vcenterldap -GivenName vcenterldap -AccountPassword $password -description "ldap binding for vcenter active directory sso" -DisplayName vcenterldap -Passwordneverexpires $true -Enabled $true -path "OU=Services,OU=Accounts,OU=480,DC=zacn,DC=local"

```

<img width="461" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/339ab5c9-2c08-4199-b2f6-a0d877d90b91">


Initiated a reboot (like you should after all major changes... I won't say this again)

Used the following command through my ubuntu box in order to get the SSL certificate:

openssl s_client -connect dc1:636 -showcerts


<img width="455" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/964eddb7-8c3d-4ca9-87f2-045be5a3df5f">

* I had a slew of issues revolving around copying the cert. When copying it, use Shift + Insert and drop it in a document with a .crt extension. To this point, make sure that once this file is on your windows box; that is is in "PEM Format" in file explorer. Even though a checksum said that my .crt files were identical, one had the PEM description and worked while the other did not.

Certs on Xubuntu Box:

<img width="455" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/06d3ad96-7d59-42e4-ae66-0f51016cd739">


After moving the cert over, I moved zach-adm to the OU visible by Vsphere and created a new group for my domain admin account. I chose to do this step using the GUI, however this could easily be done using the commands I utilized earlier.

Once this is complete, go to Administration --> Single Sign On --> Configuration --> Identity Sources --> Click "Add" 

Forgot to take a screenshot, but your info should be similar to the following:

* Identity Source Type: Active Directory over LDAP

* Identity source name "zach-ad"

* Lease distinguished name for users: OU=Accounts,OU=480,DC=zach,DC=local

* Lease distinguished name for groups: OU=Accounts,OU=480,DC=zach,DC=local

* Primary server URL ldaps://dc1.zach.local 

* MAKE SURE TO ADD CERTIFICATE AT THE BOTTOM (the one from before)

Should look like this when done:

<img width="430" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/3be40233-7e53-4ddd-95c6-e06b16214afb">

After this, go to Users and Groups within the SSO menu ---> Groups 

* Under the administrators group, select "Add Members"

* Use "vcenter-admins" (Create if you did not earlier <3)

After reboot, I was good to go:

<img width="241" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/071427a5-c7df-4869-8c9a-e141e7fed2e2">

# Powershell, PowerCLI, cloning:

Used the provided code to install ansible on our Xubuntu box

```

sudo apt update
sudo apt install sshpass python3-paramiko git -y
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible -y

```
Installed powershell using Gmcyber's method

```
sudo snap install powershell --classic

```
Additionally installed all the dependencies for Powercli (Once again provided by Gmcyber)

```

Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false

```
Up and running:

<img width="467" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/582edbb2-d8da-489d-a1af-04c5d8ffdd39">

I'd then use the following commands to select a VM, it's most recent snapshot, its datastore, and prep for a linked clone.

```

$vm = Get-VM -Name AD-Zach
$snapshot = Get-Snapshot -VM $vm -Name "Base -> Milestone #4"
$vmhost=Get-VMHost -Name "192.168.7.37"
$ds = Get-DataStore -Name “datastore1-super27”
$linkedClone = “{0}.linked” -f $vm.name

```
I'd then use the following commands to create a new Linked Clone 

```
$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

```


<img width="591" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/c66c83b5-1b6c-427a-9be3-5064039d2b8d">

I'd then make it a real VM:

```
$newvm = New-VM -Name “insert_name_here” -VM $linkedvm -VMHost $vmhost -Datastore $ds

```

I'd make a new snapshot named "Base"

```

$newvm | New-Snapshot -Name “Base”

```
I'd then send the linked clone to the dark depths of the ether:


<img width="467" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/c07a2a7d-4c18-4720-b104-d6f48be924fc">

I would then repeat these steps for my firewall, AD, and Xubuntu:

<img width="153" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/8bde092c-0ce7-43ed-bb64-4ed48c253ccc">

A note about cloning: Xubuntu Clone had duplicate IP to original xubuntu-wan box which caused chrome remote desktop to break. (Switched between the boxes on each connect and subsequently crashed)


<img width="469" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/6ca2fd6d-c545-4a3a-a0c7-b3c6bb7b230b">

# Licensing 

* About half-way through completing my Ubuntu Server base machine, my licenses went bad:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/58b83606-4d62-4b62-b836-402d4fe3c345)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/e357fe77-6581-4b92-9134-d959a58dbc8f)




## NFS Setup

* In Vsphere: right click your domain for the drop down menu and select ("Storage" ---> "New Datastore")

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c19dc69d-3a32-4157-a4b8-17f0e6c88ee1)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/7ed936c0-ff56-4856-b017-ccb1c9d1e074)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/78c54b44-86ef-42e8-81f1-907071016195)


***

* _Remember to click add in the next step_

* _Do not use Kerberos authentication_


***


![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/9ef7a3f2-e966-4cdf-90c9-c49b9fc70431)

* After this, navigate to the "files" tab. 

* Create a simple txt file on your machine

* Back to the "files" tab, select the "Upload Files" option.

***

## Creating VM on NFS Datastore:

* Utilize the same process as earlier to create another datastore:

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/a15807dc-a6a6-477a-bedc-43cc92cc6e24)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0ff4ac7b-8a15-4af6-a6d9-4aad95162a3e)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/d29f40d7-ae6a-4e84-a0c3-31f61de55713)

* In the VM's tab, create a new VM from template

*  When selecting storage, make sure to select your newly created VM NFS.

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/bb7ab185-08ac-4039-94ef-619a40faea1b)


***
## RBAC setup and demo

* Create an rbac folder (domain tab in Vsphere)

![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/c317f545-245d-457d-8fcf-253555cee56f)

* Create folders for users Alice, Bob, & Charlie

* Use the following commands to create the associated users on your AD machine:

```
New-ADGroup -Name "sys350-power-user" -SamAccountName sys350-power-user -GroupCategory Security -GroupScope Global -DisplayName "sys350-power-user" -Path "OU=Accounts,OU=350,DC=zach,DC=local" -Description "sys350-power-user"
```
```
New-ADGroup -Name "sys350-restricted-user" -SamAccountName sys350-restricted-user -GroupCategory Security -GroupScope Global -DisplayName "sys350-restricted-user" -Path "OU=Accounts,OU=350,DC=zachDC=local" -Description "sys350-restricted-user"
```

```
New-ADUser -Name alice -AccountPassword $password -Passwordneverexpires $true -Enabled $true -Path "OU=Accounts,OU=350,DC=zach,DC=local"
$password = Read-Host -AsSecureString

New-ADUser -Name bob -AccountPassword $password -Passwordneverexpires $true -Enabled $true -Path "OU=Accounts,OU=350,DC=zach,DC=local"
$password = Read-Host -AsSecureString

New-ADUser -Name charlie -AccountPassword $password -Passwordneverexpires $true -Enabled $true -Path "OU=Accounts,OU=350,DC=zach,DC=local"
$restricted = @("bob","charlie")
Add-ADGroupMember -Identity "sys350-power-user" -Members alice
Add-ADGroupMember -Identity "sys350-restricted-user" -Members $restricted

```
* On your newly created "Alice" folder, click the add permission tab:

[image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/61c7c91a-acb3-41f8-a392-05ab35fc2888)

***
* Make sure to correctly input your domain *

***
![image](https://github.com/zacharylongo/Tech-Journals/assets/71234688/0f8cb554-7434-4480-a15d-18330f7b3566)

* After this, move a VM into the folder. You should be able to login as Alice.

* Create a shared-vms folder if you haven't already (Using the same config as before)  Drop a VM in the aforementioned folder.

* Bob should not be able to take snapshots as he is a restricted user.

***






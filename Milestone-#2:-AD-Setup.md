## AD-Setup Summary:

💡In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

### Initial Steps

As per usual, I first established direct remote connection so that I can both copy and paste. My go-to for this is Chrome Remote Desktop. The following commands are a simple way to install both Google Chrome (which is a prerequisite) and Chrome Remote Desktop.

* _It's possible to install both manually through your default browser, however this is far faster._

```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install --assume-yes ./google-chrome-stable_current_amd64.deb
wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb
sudo apt install --assume-yes ./chrome-remote-desktop_current_amd64.deb

```
* From here, I'd google "Chrome Remote Desktop" and click the official link. Once on the website I clicked the button to use my current system on CRD. (Blue button)

<img width="1168" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/9e21581f-646c-452a-9745-5aeb15532350">

* You should now be able to access your box remotely with the ability to copy/paste.

* _Make sure to close your IKVM/ESXI session on the desired box or CRD will not work properly._

## Sysprep "prep"

First, under your host ---> Actions: Enable SSH 

* _says "disable" because I've already enabled it._

<img width="902" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/7850a234-9ec3-4bd1-bb22-41c071cac272">

Before trying to install your new VM (Windows server), you first need to get the ISO onto your machine. This is as simple as opening the Datastore browser in ESXI, selecting your "ISOS" folder (created last lab) and pressing "Upload".

<img width="739" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/e4538d5b-ba9c-4063-9256-22a25df58c2a">


Using the newly uploaded ISO, create a new Virtual Machine by right clicking on the lefthand tool bar in ESXI.

<img width="323" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/30c21643-1c2b-47cb-8917-df2c1143ceff">

My config for the new box:

<img width="353" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/56e9f0d1-c9fa-4ea9-a7b0-dbfd50cb17bf">

* Additionally, make sure to apply the new ISO to the CD/ROM drive so that the box boots off it. 

* You should know this already, **THIN PROVISION YOUR BOX** under "storage" tab.

Slam that power on Button:

<img width="252" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/1ea1dd48-b46f-4c30-b536-ed5360de7203">

* Booting up the box you'll be met with an installation screen. Boot Normally.

Select the following to install:

<img width="434" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/08e97eec-a3af-4379-b609-d32b4cc723d3">

* Accept terms / defaults. Then select custom install and pick the drive you'd like windows to be installed onto. (I only have one so this didn't matter)

<img width="473" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/06bf1abe-eb07-4499-b030-7371631700e5">


## Sysprep

* After install, boot into the box as normal (Setting a password) and say "Yes" to network discovery.

* Next, we need to change date/time, ip addresses (Static, DNS, DHCP Etc). This can be done using sconfig. (Open an administrator powershell session and type "sconfig"

* In the sconfig menu, use the options to set the proper date/time and disable automatic updates. After this, continually update the box until no more updates are available.

<img width="467" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/ab4d7a6f-523e-40c0-ab33-4f8e0e2b0eb8">

* Next install VMware Tools under "Guest OS" tab after right clicking target VM. _(It's greyed out because I've already installed it)_

<img width="423" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/ed8dbe61-4785-44ea-8d6e-3eca58a51053">

* The downloader should be available in the "disk drive" section of file explorer on the new box. Open the installer and let it run.

Now is the time to actually install the script provided by the course instructor:

https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 

**(Use wget or another method to install)**

Also make the following edits:

<img width="440" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/de369fdd-9109-4616-9618-7629b37fe56b">

After this is complete, we need to make the script executable:

```
Unblock-File .\windows-prep.ps1
Set-ExecutionPolicy RemoteSigned
```

<img width="467" alt="image" src="https://github.com/zacharylongo/Tech-Journals/assets/71234688/f881d0d7-6381-4109-a1dd-9671bc48d3a7">


* You can now run the script. After it has ran, restart the machine.


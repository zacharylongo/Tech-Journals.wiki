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

## Sysprep 


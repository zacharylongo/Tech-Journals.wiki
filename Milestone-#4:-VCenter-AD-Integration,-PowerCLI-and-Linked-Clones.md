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




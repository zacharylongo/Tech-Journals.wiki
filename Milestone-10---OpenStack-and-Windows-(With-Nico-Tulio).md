This journal details our process in completing deliverables involved with SYS-350 Milestone 10.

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


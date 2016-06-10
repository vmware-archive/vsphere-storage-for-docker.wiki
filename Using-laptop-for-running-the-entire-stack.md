# Setup ESX on Fusion

In addition to other blobs online [Knowledge Base](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2009580) has a write up for how to that.

The following guide is run on Fusion version 8.1.1 with ESX 6.0u2 release.

## Get Fusion.
Visit [VMware Fusion](https://www.vmware.com/products/fusion) to get a trial version if you do not already have a copy.
If you are within VMware firewall use [Build Web Download + Serial](http://build-squid.eng.vmware.com/build/mts/release/bora-3771013/publish/VMware-Fusion-8.1.1-3771013.dmg)

## Download ESXi to Install on Fusion.
Download the ESX image from [My Vmware](https://my.vmware.com/web/vmware/details?productId=491&downloadGroup=ESXI60U2), if you are behind VMware firewall you can use [Build Web](http://build-squid.eng.vmware.com/build/mts/release/bora-3620759/publish/VMware-VMvisor-Installer-6.0.0-3620759.x86_64.iso)

### Create a new VM for ESX

* Start up Fusion and Select File -> New
* Select ESX 6 

[[images/new-esx-vm.png]]

* Default setting for disk should be ok, customize if you wish a different configuration.

[[images/choose-virt-disk.png]]

* Customize the VM, you will have to save the VM before you get the option to customize. This can be changed afterwards as well by going into the settings for the VM. Make sure you have enough RAM, for running 2 photon VMs to test the plugin, 8 GB should be sufficient.

[[images/vm-ram.png]] 

* To install the ISO, the CD/DVD ROM for the image needs to be set to use the iso image you downloaded earlier for ESX 6.0 u2

[[images/select-iso.png]]

* Power on the VM using the ESX ISO in the CD/DVD ROM drive attached to VM. You will see the boot prompt, select the ESX image.

[[images/boot-iso.png]]

* The image will start to boot.

[[images/install-boot.png]]

[[images/install-boot-2.png]]

* Select continue

[[images/enter-continue-install.png]]

* Accept EULA. On Mac one option is to use the "Send Key" menu

[[[images/enter-eula-f11.png]]

*  Select the disk to install, default should be ok, if you have followed the defaults so far. Select keyboard.
Set the password when prompted to set the password, this will be used to login to the UI and for SSH access.

[[images/install-select-disk.png]]

[[images/us-keyboard.png]]

* Confirm install one last time.

[[images/confirm-install-f11.png]]

*  Post installation, make sure to remove the ISO image from the CD/DVD ROM drive.

[[images/remove-iso.png]]

[[images/remove-iso-reboot.png]]

* Proceed to restart the VM and the boot screen should pop up.

[[images/first-boot.png]]

[[images/bootup-screen.png]]

* Make sure to enable SSH access to the ESX 

[[images/esx-ssh-login.png]]

[[images/esx-ssh-enable.png]]

[[images/esx-ssh-enable-2.png]]

# Create Photon VM inside the ESX VM

* [Download the Photon OVA](https://vmware.github.io/photon/)

[[images/photon-web.png]]

* Login to the ESX UI and create a new VM. Chrome seems to work better than Safari.

[[images/login.png]]
 
[[images/new-ova.png]]

* Drag and drop the Photon OVA into the create dialogue box. Most default selection should be fine, unless a specific configuration is needed.

[[images/new-ova-2.png]]

[[images/new-ova-datastore.png]]

[[images/new-ova-thin-network.png]]

[[images/new-ova-finish.png]]

* The new Photon VM will power on, the default password is ```changeme```. After you login you will be prompted to reset the password.

[[images/photon-login.png]]

[[images/photon-password.png]]

* You can get the IP for the Photon VM either from the UI or from the terminal.

[[images/photon-ip.png]]

* Enable docker and start docker up in Photon

```
systemctl enable docker
systemctl start docker
systemctl status docker
```

* Now install either the master by building it yourself or pick a [release](https://github.com/vmware/docker-volume-vsphere/releases). [README.md](https://github.com/vmware/docker-volume-vsphere/blob/master/README.md) covers the installation and next steps. To build the code you need docker installed on the box where you clone the repo and ```make```, more details at [CONTRIBUTING.md](https://github.com/vmware/docker-volume-vsphere/blob/master/CONTRIBUTING.md)
# VMware Docker Volume Driver for vSphere

We are enabling containerized app running on a VM under ESX to have native access to VMware-provided storage.

Storage allocated and assigned to individual containers or container scheduling systems is allocated from the same pool(s) as VM storage using native to Docker management surface (API/CmdLine). Yes. we are scoping to Docker (and docker placement apps like Kubernetes) only - no Rocket and other fun at this phase.

## FAQ

* **Where do I get the binaries ? What about the source ?**
 * Please look at [GitHub Releases](https://github.com/vmware/docker-volume-vsphere/releases) for binaries. For source, use [0.1.0.tp](https://github.com/vmware/docker-volume-vsphere/releases/tag/0.1.0.tp) tag in github.
* **How to install and use the driver?**
 * Please see README.md in the TP branch, e.g. https://github.com/vmware/docker-volume-vsphere/blob/0.1.0.tp/README.md. The same file has known issues for the release.
* **How do I run the setup on my laptop?**
   * Follow the [guide](https://github.com/vmware/docker-volume-vsphere/wiki/Using-laptop-for-running-the-entire-stack)



## Contact us

Please let us know what you think! Contact us at

* [cna-storage@vmware.com](cna-storage <cna-storage@vmware.com>)
* [Slack] (https://vmware.slack.com/archives/docker-volume-vsphere)
* [Telegram] (https://telegram.me/cnastorage)
* [Issues] (https://github.com/vmware/docker-volume-vsphere/issues)
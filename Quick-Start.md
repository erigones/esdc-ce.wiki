Danube Cloud quick start guide: Head node installation
======================================================

This tutorial should get you from zero, to running your own Danube Cloud Community Edition head node.

> Head node is the first server in your Danube Cloud data center, every other server is a compute node.

You might have already checked out our [GitHub repository](https://github.com/erigones/esdc-ce/wiki) and found out that the Danube Cloud consists of [many components](https://github.com/erigones/esdc-ce/wiki/Project-Overview).
DON'T PANIC :) you don't need to assemble the components by yourself, unless you are interested in [contributing or extending Danube Cloud](https://github.com/erigones/esdc-ce/wiki/Contribution-Guide) with your own 
To set up Danube Cloud Head node you will need the following items:

1. One free range physical server (you need to be able to plug in prepared USB installation media)
2. USB drive with at least 8GB capacity
3. Head node image
4. Configuration information for your new Head node (see list below)

Physical server
===============

Before you start you should check your hardware against our [requirements](https://docs.danubecloud.org/user-guide/install/requirements.html) and [HW compatibility list](https://docs.danubecloud.org/user-guide/_downloads/hcl.html).
However, any reasonably new server should work.

- **CPU**: Intel with VT-x and EPT support
- **RAM**: minimum of 4GB
- **Hard drives**: SSD, SAS, SATA. Preferably without any hardware RAID (ZFS likes to have direct access to disks).


USB drive preparation
=====================

_We assume you are using a Linux machine to prepare the bootable USB drive. To prepare the bootable USB drive on different operating systems check our [USB preparation guide](https://docs.danubecloud.org/user-guide/install/before.html#creating-a-bootable-usb-flash-drive)._  

First download the latest Head node image from <http://download.erigones.org/esdc/usb/stable/>. 
Note that Head node images have a `esdc-ce-hn-*` prefix as opposed to Compute nodes, which are denoted by `esdc-ce-cn-*`.

```
$ wget http://download.erigones.org/esdc/usb/stable/esdc-ce-hn-latest.img.gz
$ sha1sum esdc-ce-hn-latest.img.gz
ea0efd822302816d1f6690898870cf2fd985951f  esdc-ce-hn-latest.img.gz
```

Check the SHA1 of your `.img.gz` against corresponding `.notes` file <http://download.erigones.org/esdc/usb/stable/esdc-ce-hn-latest.notes>.

Copy the image to your USB
```
# dd bs=1MB if=esdc-ee-hn-2.3.0.img of=/dev/sdX
```
This may take a while.  


Installation
============

Once the `dd` command has finished copying the image, take the USB to your server, plug it in and start/restart the server.
You will be greeted with a GRUB boot menu. Select the first option. Next you will enter the configuration dialog, where you will be asked to provide Head node configuration information.

>In case you are re-installing a server with Danube Cloud or SmartOS, you should read the [re-installation section in our User Guide](https://docs.danubecloud.org/user-guide/install/before.html#head-or-compute-node-factory-reset).


Configuration
-------------

- **Data Center name**: name of your data center
- **Network card**: which interface will be used for [admin network](https://docs.danubecloud.org/user-guide/install/before.html#preparing-your-network-infrastructure)
- **Admin Network IP**: IP of the Head Node on admin network
- **Admin Network mask**: size of you admin network
- **Default gateway**: default gateway on your admin network  
- **DNS servers**: your DNS servers (e.g.: 8.8.8.8)
- **Domain name**: the domain name of your compute node
- **Default DNS search domain**: usually the same as your domain name  
- **Management IP**: IP address of the management VM
- **Configuration master password**: will be required during compute node installation
- **Disk pool configuration**: [Configuration of the mail zpool](https://docs.danubecloud.org/user-guide/storage/storage_redundancy.html) (called *zones*)
- **Administrator's email address**:



> During installation you will be asked whether to install to HDD or not. The HDD configuration is out of the scope of this quick-start guide. Please consult the official [User Guide for more information](https://docs.danubecloud.org/user-guide/install/head-node.html).


Post-installation
=================

At the end of the installation, information about your current Danube Cloud configuration will be displayed.
The important information, that you need to save for future use, is the monitoring username/password.  
Navigate your web browser to the management IP address that you entered during installation and start [using Danube Cloud](https://docs.danubecloud.org/user-guide/install/first_steps.html).


# How to build Danube Cloud platform and boot images?

Building of platform and boot images might seem tricky (but only at the first sight.) It can be built either on **SmartOS** or on **Danube Cloud** node.

## What you will need?
You will need **base-multiarch-lts** zone version **14.4.2** (UUID _e69a0918-055d-11e5-8912-e3ceb6df4cf8_) and development tools inside the zone.

## The process

### Create build zone
Danube Cloud (and SmartOS) is built inside a zone. How to create the zone? It is easy.

**Verify that you have Joyent package source configured in imgadm**:
    imgadm sources

You should see the output similar to following:

    [root@smartos-dev ~]# imgadm sources
    https://images.joyent.com

If you do not have _images.joyent.com_ source configured, just add it (at this step you will need to have working Internet connection):

    [root@smartos-dev ~]# imgadm sources -a https://images.joyent.com/


Then you can create a _joyent_-branded VM inside your node (as mentioned above, either SmartOS or Danube Cloud) like following:

	{
	  "autoboot": true,
	  "brand": "joyent",
	  "fs_allowed": "ufs,pcfs,tmpfs,lofs",
	  "image_uuid": "e69a0918-055d-11e5-8912-e3ceb6df4cf8",
	  "tmpfs": 8192,
	  "hostname": "dc-build",
	  "dns_domain": "in.example.com",
	  "resolvers": [
		"8.8.8.8"
	  ],
	  "alias": "dc",
	  "nics": [
		{
		  "interface": "net0",
		  "mac": "42:06:df:4b:de:74",
		  "nic_tag": "admin",
		  "gateway": "172.18.0.1",
		  "gateways": [
			"172.18.0.1"
		  ],
		  "netmask": "255.255.255.0",
		  "ip": "172.18.0.111",
		  "ips": [
			"172.18.0.111/24"
		  ],
		  "allow_ip_spoofing": true,
		  "primary": true
		}
	  ]
	}

Once you have the VM ready, you can either **zlogin** or **ssh** to it.

Useful hints:

- Use machine with at least 4 cores
- Build zone should have at least 8G RAM
- Build zone should have at least 40G virtual disk (you can resize using **zfs set ...** later)
- Build zone should have working Internet connection

### Customize zone settings

When you successfully deployed your build zone and logged into it, you are advised to:

Create build user (non-root)


    groupadd builder
    useradd -d /home/builder -m -s /bin/bash -c 'Builder' -g builder builder
    passwd builder


Make the user "Primary Administrator" (to allow **pfexec su -** work)


    usermod -P "Primary Administrator" builder


Install bootstrap tools


    pkgin up
    pkgin in git

## Getting the source code

Danube Cloud working directory (you will need at least 40G of disk space (see above.)

You will need to manually fetch source code for the following components:

- erigones/smartos-live
- erigones/esdc-erigonos-overlay



## Build process


Build process is quite straightforward: You just need to run several **gmake** commands according to the target you want to achieve. In order to build Danube Cloud platform and boot images, following steps are to be taken:


    gmake world
    gmake live



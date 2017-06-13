# Danube Cloud Containers Workshop

## Part 0: Orientation

<pre>
node-01          10.100.200.61          login: root/root
node-02          10.100.200.71          login: root/root
node-03          10.100.200.81          login: root/root
node-04          10.100.200.91          login: root/root
node-05          10.100.200.101         login: root/root
node-06          10.100.200.111         login: root/root
node-07          10.100.200.121         login: root/root
node-08          10.100.200.131         login: root/root
node-09          10.100.200.141         login: root/root
node-10          10.100.200.151         login: root/root
node-11          10.100.200.161         login: root/root
node-12          10.100.200.171         login: root/root
node-13          10.100.200.181         login: root/root
node-14          10.100.200.191         login: root/root
node-15          10.100.200.201         login: root/root
</pre>

## Part 1: Container Images

- list all local OS images (empty at first)
  - `imgadm list`
- list remote OS images
  - `imgadm avail`
- import remote image
  - `imgadm import <image_uuid>`
- get info about local image
  - `imgadm get <image_uuid>`

## Part 2: Containers Management

### Creating containers
- create json manifest
  - Basic example: ######
  - Extended example: ######
- run vmadm
  - `vmadm create -f my_container.json`

### Listing containers
- list all containers (with vm uuid)
  - `vmadm list`
- start/stop/reboot container
  - `vmadm start <vm_uuid>`
  - `vmadm stop <vm_uuid>`
  - `vmadm stop -f <vm_uuid>`
  - `vmadm reboot <vm_uuid>`
- get container properties (json definition)
  - `vmadm get <vm_uuid>`
- get container network setting
  - `vmadm get <vm_uuid> | json nics`
  - `vmadm get <vm_uuid> | json nics.0.ip`

### Changing containers
- delete a container
  - `vmadm delete <vm_uuid>`
- update container properties
  - `vmadm update <vm_uuid> -f <update.json>`
  - Example update.json: #####

## Part 3: Inside Containers

- log into the container
  - `zlogin <vm_uuid>`
  - `zlogin -C <vm_uuid>`
  - `ssh root@$(vmadm get <vm_uuid> | json nics.0.ip)`

- package management
  - pkgin 

## Part 4: ZFS and snapshots

### Snapshots of containers
- create container snapshot
  - `vmadm create-snapshot <vm_uuid> <snapshot_name>`
- rollback to snapshot
  - `vmadm rollback-snapshot <vm_uuid> <snapshot_name>`

### General ZFS listing
- list all zfs filesystems
  - `zfs list`
- list all snapshots in system
  - `zfs list -t snapshots`
- list filesystems and snapshots of a container
  - `zfs list -t all | grep <vm_uuid>`
- access to files of specific container snapshot
  - `######`

## Part 5: Goodies

### Image creation
- create image from container
  - `imgadm create <vm_uuid> name=<new_image_name> version=<version>`
  - `imgadm create b7c38d98-c15c-4416-b42b-5dd74ea6907f name=mycontainer version=1.0.0`
- create image from container with clean script before snapshotting
  - `imgadm create -s <local_clean_script> <vm_uuid> name=<new_image_name> version=<version>`
  - `imgadm create -s imgprep.sh b7c38d98-c15c-4416-b42b-5dd74ea6907f name=mycontainer version=1.0.0`
  - Example imgprep.sh: #######
- import created image to local imgadm store (manifest and file)
  - `imgadm install -m mycontainer-1.0.0.imgmanifest -f mycontainer-1.0.0.zfs`

### Internal virtual network switch
- create a virtual switch (=etherstub)
  - `dladm create-etherstub myswitch0`
- assign etherstub into vm
  - `vmadm update <vm_uuid> -f addnic.json`
  - Example addnic.json: #####
  - `vmadm reboot <vm_uuid>`

### Metadata

### Danube Cloud :)



## Terminology

- node = compute node = physical server with SmartOS installed
- container = zone = virtualized environment created using `vmadm`
- VM = virtual machine (means zone/container or full KVM virtual machine)
- image = preinstalled OS
- pool = storage = zpool = a group of disks (with RAID or single disk) managed by ZFS filesystem
- etherstub = internal virtual switch without access to physical network that can interconnect containers

## Links

- Danube Cloud User Guide: https://docs.danubecloud.org
- Danube Cloud Quick Start Guide: https://github.com/erigones/esdc-ce/wiki/Quick-Start
- Danube Cloud Community Edition homepage: https://danubecloud.org/
- Danube Cloud Enterprise Edition homepage: https://danubecloud.com/
- Danube Cloud Development and Contributing: https://github.com/erigones/esdc-ce/wiki/Development
- Danube Cloud compute node (ErigonOS/SmartOS) Troubleshooting: https://docs.danubecloud.org/user-guide/erigonos/index.html
- SmartOS vmadm examples: https://wiki.smartos.org/display/DOC/Using+vmadm+to+manage+virtual+machines

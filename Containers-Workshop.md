# Danube Cloud Containers Workshop

## Part 0: Orientation

blabla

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
- get container properties (json definition)
  - 
- get container nic setting
  - `vmadm get <vm_uuid> | json nics`
  - `vmadm get <vm_uuid> | json nics.0.ip`

## Part 3: Inside Containers

- login into container
  - `zlogin <vm_uuid>`
  - `zlogin `

## Part 4: ZFS
### General ZFS listing
- list all zfs filesystems
  - `zfs list`
- list all snapshots in system
  - `zfs list -t snapshots`
- list filesystem and snapshots for specific container
  - `zfs list -t all | grep <vm_uuid>`

### Snapshots of containers
- create container snapshot
  - `imgadm create <vm_uuid> name=<new_image_name> version=<version>`
  - `imgadm create b7c38d98-c15c-4416-b42b-5dd74ea6907f name=mycontainer version=1.0.0`
- create container snapshot with clean script
  - `imgadm create -s <local_clean_script> <vm_uuid> name=<new_image_name> version=<version>`
  - `imgadm create -s imgprep.sh b7c38d98-c15c-4416-b42b-5dd74ea6907f name=mycontainer version=1.0.0`
  - Example imgprep.sh: #######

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

### Metadata

### Danube Cloud :)



## Terminology


- node = compute node
- compute node: 
- container = zone
- zone:
- VM:
- image:
- pool = storage = zpool
- zpool:


## Links

- Danube Cloud compute node (ErigonOS/SmartOS) Troubleshooting: https://docs.danubecloud.org/user-guide/erigonos/index.html
- Danube Cloud User Guide: https://docs.danubecloud.org
- Danube Cloud Quick Start Guide: https://github.com/erigones/esdc-ce/wiki/Quick-Start
- Danube Cloud Community Edition homepage: https://danubecloud.org/
- Danube Cloud Enterprise Edition homepage: https://danubecloud.com/
- Danube Cloud Development and Contributing: https://github.com/erigones/esdc-ce/wiki/Development

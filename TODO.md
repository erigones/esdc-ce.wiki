## Small issues

- More information (i) help texts near input fields (e.g. one can use "G" for gigabytes in disk size input) (janci)
- Rename "offline" status (-status 1) to "maintenance" (janci)
- Refocus the form on checkbox when there is an error with form (observed when creating SuperAdmin and leaving DC bound checked) (miro)
- Zabbix templates suggestions (janci)
- Default values are wrong after pressing `no` in the confirmation dialog installer for `mgmt_admin_ip` and `admin_email` (palo)
- esdc-docs: quick start guide + why should you use Danube Cloud (janci)
- Document usbkey/config (janci)
- Fix blank page on 403 (Forbidden) (palo)
- Replace raw SQL with [Django Query Expressions](https://docs.djangoproject.com/en/1.8/ref/models/expressions/) (palo)
- A better explanation of the ACL/permission system or change names of permissions and distinguish between roles and permissions. Add some user stories (miro)
- Create image from snapshot: compression options (level, type) (janci)
- User editable user notes for VM and node (wiki?) - can be stored in existing json fields (dano)
- Add Twilio as SMS provider (ricco)
- Add 428 HTTP status code into sphinxcontrib-httpdomain (dano)

## Big issues

- Fix/Add node zpool VFS metrics (IO count) (dano, janci)
- Upgrade our zones to 2016Q4 (dano)
- Simple virtual datacenter wizard (ricco)
- Simple virtual datacenter removal (detaching shouldn't be done piece by piece) (?)
- GUI: /system/{Overview|Maintenance (Update/SSLcert)|Configuration} (dano)
- Force Shutdown VM from VM list (janci)
- Restore backup to new VM (janci) https://github.com/erigones/esdc-ce/issues/59
- NEW qemu / KVM branch
- Switch Django AutoField to BigAutoField in some models (dano) 
- Authentication using client SSL certificate (otis)
- Support for a graceful shutdown from UPS (NetworkUPSTools, APCUPSD, ...) (?)
- Node IPMI configuration (?)
- VM configuration cloning (dano)
- Clone snapshot into new/other VM (dano)
- In GUI the VM filter in secondary menu should support server names as well as tags (current behavior) (miro)
- Two Factor Authentication (ricco)
- VM template management (dano)
- Upload ISO images via GUI (dano)
- Upload VM images via GUI (janci); Bonus: auto convert of vmdk or vdi images after upload
- PXE support (service/zone on headnode) (otis)
- Add Gmail-like keyboard shortcuts to GUI (miro)
- Debug data collector (collect anonymized information from log files and command output) (otis)
- INSTALLER: allow creating multiple networks and aggregations at install time (janci)
- Flat GUI design, sharp corners, etc... (dano)
- Create VM snapshots from the server list, so they can be synchronized.. e.g: app+db consistency (janci)
- Replace hostnames with UUIDs in GUI HTML IDs (dano)
- Switch to vmadm `nics.*.ips` and `nics.*.gateways` attributes (dano, miro)

## Unidentifed/NEW issues
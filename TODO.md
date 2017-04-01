## Small issues

- Add Twilio as SMS provider (ricco)
- Add 428 HTTP status code into sphinxcontrib-httpdomain (dano)
- Add AD/LDAP auth support (janci)
- Improve Sphinx documentation search (palo)
- Improve VM import (create import script and update user guide) (janci)
   - include image conversion script directly to image server (janci)

## Big issues

- Add progress bar for image import (into image server, onto compute node) (janci)
- Add progress bar for VM migration (janci) 
- Add support for VM user groups (janci)
- Flot chart is misleading when there are no data for some time range (line should be not approximate but invisible when there are no data (palo)
- Add metadata column to bulk VM import using xls file (janci)
- Upgrade our zones to 2016Q4 (dano)
- Simple virtual datacenter wizard (ricco)
- Simple virtual datacenter removal (detaching shouldn't be done piece by piece) (?)
- GUI: /system/{Overview|Maintenance (Update/SSLcert)|Configuration} (dano)
- Force Shutdown VM from VM list (janci)
- Restore backup to new VM (janci) https://github.com/erigones/esdc-ce/issues/59
- NEW qemu / KVM2 branch (dano)
- Live migration (janci)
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
- Upload VM images via GUI/API (janci); Bonus: auto convert of vmdk or vdi images after upload
- PXE support (service/zone on headnode) (otis)
- Add Gmail-like keyboard shortcuts to GUI (miro)
- Debug data collector (collect anonymized information from log files and command output) (otis)
- INSTALLER: allow creating multiple networks and aggregations at install time (janci)
- Flat GUI design, sharp corners, etc... (dano)
- Create VM snapshots from the server list, so they can be synchronized.. e.g: app+db consistency (janci)
- Replace hostnames with UUIDs in GUI HTML IDs (dano)
- Switch to vmadm `nics.*.ips` and `nics.*.gateways` attributes (dano, miro)
- Zabbix webcheck integration (dano)

## Unidentified/NEW issues

- Allow multiple VM replicas (EE, janci, dano)
- Remove headnode concept from user guide (janci)
- Document disaster recovery procedure (script) for failed headnode scenario (janci)
  - Restore mgmt VM first (should update itself in DB)
- Remove settings.VMS_INTERNAL (dano)
   - How to migrate mgmt VM to another node?
- Improve installer (janci, TBD)
- Safe node colors (dano)
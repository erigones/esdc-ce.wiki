# [2.6](Download#267)

- Codename: **Tuttlingen**
- Platform: 20170624T192838Z (upstream/release-20170622)
- **2.6.7** released on: **2017-11-06**
- 2.6.6 released on: 2017-10-17
- 2.6.5 released on: 2017-10-04
- 2.6.4 released on: 2017-09-11
- 2.6.3 released on: 2017-08-21
- 2.6.2 released on: 2017-08-09
- 2.6.1 released on: 2017-08-07
- 2.6.0 released on: 2017-07-21 - **This version introduced a serious bug [#219](https://github.com/erigones/esdc-ce/issues/219) -> please update to 2.6.1 or later**

The 2.6 release includes an updated SmartOS platform image, which has many new features: new installer (NTP server option, admin vlan ID, configuration of other NIC tags), new PXE network boot/install options and updated pkgsrc release (2016Q4). Our changes to the SmartOS platform were refactored in a way that should allow us to merge upstream releases more easily. 

The Danube Cloud web management portal received new interesting features such as: comparative VM graphs per compute node (CPU, memory, disk), customizable shutdown timeout for KVM guests, user editable notes of VMs and nodes (with markdown support), ability to disable reservation of replicated VM resources, as well as experimental support for Linux zones.

The monitoring (Zabbix) synchronization code was completely refactored for potential future support of another monitoring backends. The Zabbix backend now synchronizes users and user groups from the Danube Cloud management to the Zabbix server, which is a necessary precondition for future integration of alerting configuration.

> **NOTE:** After updating the mgmt software (`es set /system/update`) all compute nodes must be updated to the *2.6.x* version (`es set /system/node/<hostname>/update`).

### [Download](Download#267)

### Changelogs

- [esdc-ce - 2.6 changes of Danube Cloud Management](https://github.com/erigones/esdc-ce/blob/master/doc/changelog.rst#267-released-on-2017-11-06)
- [USB image 2.6 changes](https://github.com/erigones/esdc-factory/blob/master/docs/usb-image.rst#267-released-on-2017-11-06)
- [USB VM appliances](https://github.com/erigones/esdc-factory/blob/master/docs/appliances.rst)


# [2.5](Download#253)

- Codename: **Donaueschingen**
- Platform: 20161207T144343Z
- **2.5.3** released on: **2017-05-16**
- 2.5.2 released on: 2017-04-11
- 2.5.1 released on: 2017-03-07
- 2.5.0 released on: 2017-03-03

This release adds compute node monitoring graphs into the API and GUI. CPU, Memory & swap, storage and network graphs are available per each compute node and can be used to determine usage and performance problems on physical servers. There are also several smaller bug fixes and features, including support for Windows 2016. The 2.5.2 minor release fixes many small bugs mostly related to monitoring and graphs. The 2.5.3 release has added support for restoring service VMs, which is important for a complete disaster recovery of a Danube Cloud installation (assuming that all VMs are backed up).

### [Download](Download#253)

### Changelogs

- [esdc-ce - 2.5 changes of Danube Cloud Management](https://github.com/erigones/esdc-ce/blob/master/doc/changelog.rst#253-released-on-2017-05-16)
- [USB image 2.5 changes](https://github.com/erigones/esdc-factory/blob/master/docs/usb-image.rst#253-released-on-2017-05-16)
- [USB VM appliances](https://github.com/erigones/esdc-factory/blob/master/docs/appliances.rst)


# [2.4](Download#240)

- Codename: **Schwarzwald**
- Platform: 20161207T144343Z
- **2.4.0** released on: **2017-02-22**

This is the first release, which was fully developed as an open source project.  
The most visible changes are improvements of the UX in the GUI (UI elements are used consistently across the web interface). Furthermore, API now supports SmartOS' `nics.*.allowed_ips` feature. And of course, we released lots of small features and fixes - see changelogs for details.

### [Download](Download#240)

### Changelogs

- [esdc-ce - 2.4 changes of Danube Cloud Management](https://github.com/erigones/esdc-ce/blob/master/doc/changelog.rst#240-released-on-2017-02-22)
- [USB image 2.4 changes](https://github.com/erigones/esdc-factory/blob/master/docs/usb-image.rst#240-released-on-2017-02-22)
- [USB VM appliances](https://github.com/erigones/esdc-factory/blob/master/docs/appliances.rst)


# [2.3](Download#233)

- Codename: **Erigones SDDC -> Danube Cloud**
- Platform: 20161111T125226Z
- **2.3.3** released on: **2017-02-04**
- 2.3.2 released on: 2016-12-17
- 2.3.1 released on: 2016-12-15
- 2.3.0 released on: 2016-11-17

Initial open source release. 

### [Download](Download#233)

### Changelogs

- [esdc-ce - 2.3 changes of Danube Cloud Management](https://github.com/erigones/esdc-ce/blob/master/doc/changelog.rst#233-released-on-2017-02-04)
- [USB image 2.3 changes](https://github.com/erigones/esdc-factory/blob/master/docs/usb-image.rst#233-released-on-2017-02-04)
- [USB VM appliances](https://github.com/erigones/esdc-factory/blob/master/docs/appliances.rst)
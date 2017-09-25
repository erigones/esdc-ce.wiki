## Network down in VMs after update of cloud-init or CentOS

After updating the cloud-init package to version >=0.7.7, which is used in our official CentOS images, the **network interface name in your VMs may change**. 

**WARNING: This may lead to network interfaces being down after reboot!** Please be aware, that this may also affect correct operation of your **firewall** and **applications**.

### Cause

The new cloud-init package reads the interface name from the VM configuration on SmartOS. The default name of network interfaces in KVM virtual machines in Danube Cloud is **`net<id>`**. However, the old cloud-init ignored this and usually the NICs were named **`eth<id>`** in your Linux guest OS. Our old CentOS images have a network auto-configuration in `/etc/rc.d/rc.local`, which expects only interfaces named **`eth<id>`**.

### Affected Danube Cloud appliances

- [esdc-mgmt](https://github.com/erigones/esdc-factory/blob/master/docs/appliances.rst#esdc-mgmt) <= 2.6.4
- [esdc-mon](https://github.com/erigones/esdc-factory/blob/master/docs/appliances.rst#esdc-mon) <= 2.6.4
- [centos-7](https://github.com/erigones/esdc-factory/blob/master/docs/contrib/centos-7.rst) <= 20170724
- [centos7-desktop](https://github.com/erigones/esdc-factory/blob/master/docs/contrib/centos7-desktop.rst) <= 20170724
- [gitlab-ce](https://github.com/erigones/esdc-factory/blob/master/docs/contrib/gitlab-ce.rst) <= 20170724

### Fix

The fix is simple and visible in the commit [erigones/esdc-factory#a94130d6](https://github.com/erigones/esdc-factory/commit/a94130d6226708abb2cdde7e756f74dfe9536429).
After updating to cloud-init >= 0.7.7, just edit the `/etc/rc.d/rc.local` around line 7, so that the grep also includes `^net`. After the change, the affected line should look like this:

```bash
interfaces="$(ifconfig -a | grep -E '^eth|^net' | awk -F: '{print $1}')"
```

Also don't forget to add the executable flag to `/etc/rc.d/rc.local`:

```bash
chmod +x /etc/rc.d/rc.local
````

**After a reboot, expect that your network interfaces will be renamed to `net<id>`**.

If you've already rebooted and cannot access your VM, you can log in via the Danube Cloud HTML console and perform the fix there.
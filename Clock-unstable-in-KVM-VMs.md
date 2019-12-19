There's an issue in SmartOS `kvm-clock` implementation that sometimes causes an OS clock to jump forward and then quickly backwards.

One workaround is to set OS clocksource inside VM to `HPET`.

### Quick example:
```
echo hpet > /sys/devices/system/clocksource/clocksource0/current_clocksource
```

### How to persist it across reboots
```
sudo apt-get install sysfsutils
echo devices/system/clocksource/clocksource0/current_clocksource = hpet >> /etc/sysfs.d/clocksource.conf
sudo systemctl enable sysfsutils.service
sudo systemctl start sysfsutils.service
```
Enabling IPSec on SmartOS is similar for both zone and Global zone. However, when enabling IPSec in Global zone, you have to make sure that your changes persist between the reboots. Files that are not persistent across reboots.

To enable IPSec communication between the two SmartOS systems you need to create/edit following files:
* /etc/inet/ike/config
* /etc/inet/secret/ike.preshared
* /etc/inet/secret/ipsecinit.conf

## IKE - Internet Key Exchange
### Debugging IKE configuration

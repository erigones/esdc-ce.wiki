Enabling IPSec on SmartOS is similar for both zone and Global zone. However, when enabling IPSec in Global zone, you have to ensure that changes persist between reboots.

To enable IPSec communication between the two SmartOS systems you need to create/edit following files:
* /etc/inet/ike/config
* /etc/inet/secret/ike.preshared
* /etc/inet/secret/ipsecinit.conf

Tools that you will encounter during setup:
* `in.iked` - managed by SMF service svc:/network/ipsec/ike:default  
** reads /etc/inet/ike/config, /etc/inet/secret/ike.preshared  
* `ikeadm` - used for inspecting and administration of the `in.iked`  
** ikeadm set debug 0x3ff -> will enable all debug flags


## IKE - Internet Key Exchange





### Debugging IKE configuration
## `ikeadm`

> ikeadm set debug <flag>

Following <flags> are available:
>                Description          Flag    Nickname
>           -------------------------------------------
>           Certificate management   0x0001   cert
>           Key management           0x0002   key
>           Operational              0x0004   op
>           Phase 1 SA creation      0x0008   phase1
>           Phase 2 SA creation      0x0010   phase2
>           PF_KEY interface         0x0020   pfkey
>           Policy management        0x0040   policy
>           Proposal construction    0x0080   prop
>           Door interface           0x0100   door
>           Config file processing   0x0200   config
>           All debug flags          0x3ff    all

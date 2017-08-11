# WORK IN PROGRESS

# Overlays
Definition from overlay man page:

     Overlay devices are a GLDv3 device that allows users to create overlay
     networks that can be used to form the basis of network virtualization and
     software defined networking.  Overlay networks allow a single physical
     network, often called an underlay network, to provide the means for
     creating multiple logical, isolated, and discrete layer two and layer
     three networks on top of it.

To put it simply, overalys are used to create isolated network at the software level. You then assign your VMs with these virtual network devices. VMs don't know that NICs they are using are virtual, and they don't care :)
The advantage is that even though all VMs are using the same hardware network device, they don't see each other's traffic.

# Working with overlays

## Creating overlays

Overlays can be created manually with `dladm create-overlay` and then create VNIC on top of them and use them with your VMs. However, overlays will be created automagically, if you do some preparation before you use `vmadm create -f vm_properties.json`. As it happens, `vmadm` is smart little cookie and it can create overlays during VM creation, you just have to give it some incentive :) 

{
"my_overlay1": "-e vxlan -p vxlan/listen_ip=138.201.97.120,vxlan/listen_port=4790 -s files -p files/config=/var/run/smartdc/networking/my_overlay1.json -p mtu=1400",
"my_overlay2": "-e vxlan -p vxlan/listen_ip=138.201.97.120,vxlan/listen_port=4790 -s files -p files/config=/var/run/smartdc/networking/my_overlay2.json -p mtu=1400",
"my_overlay3": "-e vxlan -p vxlan/listen_ip=138.201.97.120,vxlan/listen_port=4790 -s files -p files/config=/var/run/smartdc/networking/my_overlay3.json -p mtu=1400"
}





# 
Welcome to the orabuntu-lxc wiki!

Orabuntu-lxc is container deployment automation software that has the following features:

* Creates pre-requisites-ready Oracle Enterprise Linux (OEL) Versions OEL5, OEL6 and OEL7 LXC Containers
* Creates an OpenvSwitch networking backbone and puts LXC Containers on the OpenvSwitch VLAN-tagged networks
* Used DHCP integrated with BIND9 to deliver DHCP public addresses
* Optionally adds in additional networks for Oracle RAC private networks and ASM Flex Cluster private networks
* Includes an optional automated deployment of SCST Linux SAN for full 4K and 512-byte native storage block formats
* Integrates to physical network host interfaces using simple iptables rules
* Supports running Oracle 12c RAC ASM GNS Flex Clusters in OEL containers ontop of Ubuntu 15.x host OS
* Is a pure networking add-on and does not require any changes to Ubuntu-default NetworkManager (dnsmasq) 
* Is fully automated and can be packaged up into a .deb package if desired for easy deployment


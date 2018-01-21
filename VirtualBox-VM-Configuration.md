Configure a VirtualBox VM so that it gets DHCP provided IP address from Orabuntu-LXC DNS/DHCP container.  Orabuntu-LXC must first have been configured on the host on which the VirtualBox VM is running.This configuration will provide full networking between the VM and the LXC and Docker containers.  This will put the VirtualBox VM on the same OpenvSwitch networks as the containers and will allow full networking service out-of-the-box between all VMs, LXC containers, Docker containers, and Orabuntu-LXC GRE-connected physical hosts.

Orabuntu-LXC uses two separate networks so two adapters are configured as shown below.  

Note that "Allow All" promiscuous mode must be selected if you plan to Install Orabuntu-LXC inside the VirtualBox VM and run LXC and Docker containers inside the VM.

For the first adapter, choose any of the "s" {s2, s3, s4, s5} except do NOT use s1.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-1.png)

For the second adapter, choose any of the "a" {a2, a3, a4, a5} except do NOT use a1.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-2.png)

Start the VM.  Login to the VM using it's hostname (because it will already be in Orabuntu-LXC DNS/DHCP).  In this example the hostname of the VM is "ol74b-server" which is an Oracle Linux 7.4 server edition minimal install VM.

If the VM is on a GRE-connected Orabuntu-LXC host, the MTU must to be set to a non-default value (1420 as shown below) manually before the install.  Orabuntu-LXC creates services that on reboot will set the interfaces to MTU 1420, but for the initial install the interfaces must be set to 1420 manually.  This step is shown below. 

```
ubuntu@santorini:~$ ssh ol74b-server
ubuntu@ol74b-server's password: 
Last login: Sun Jan 21 13:54:37 2018
[ubuntu@ol74b-server ~]$ clear
[ubuntu@ol74b-server ~]$ ifconfig
enp0s8: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.29.108.14  netmask 255.255.255.0  broadcast 172.29.108.255
        inet6 fe80::2dd0:58a2:33b8:c6e5  prefixlen 64  scopeid 0x20<link>
        ether 08:00:27:4a:57:ed  txqueuelen 1000  (Ethernet)
        RX packets 51  bytes 8216 (8.0 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 59  bytes 5066 (4.9 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

enp0s17: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.209.53.18  netmask 255.255.255.0  broadcast 10.209.53.255
        inet6 fe80::abef:a2c5:887b:c001  prefixlen 64  scopeid 0x20<link>
        ether 08:00:27:3c:97:12  txqueuelen 1000  (Ethernet)
        RX packets 117  bytes 12821 (12.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 94  bytes 11691 (11.4 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 0  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[ubuntu@ol74b-server ~]$ sudo ifconfig enp0s8 mtu 1420
[sudo] password for ubuntu: 
[ubuntu@ol74b-server ~]$ sudo ifconfig enp0s17 mtu 1420
[ubuntu@ol74b-server ~]$ ifconfig
enp0s8: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1420
        inet 172.29.108.14  netmask 255.255.255.0  broadcast 172.29.108.255
        inet6 fe80::2dd0:58a2:33b8:c6e5  prefixlen 64  scopeid 0x20<link>
        ether 08:00:27:4a:57:ed  txqueuelen 1000  (Ethernet)
        RX packets 53  bytes 8618 (8.4 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 62  bytes 5838 (5.7 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

enp0s17: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1420
        inet 10.209.53.18  netmask 255.255.255.0  broadcast 10.209.53.255
        inet6 fe80::abef:a2c5:887b:c001  prefixlen 64  scopeid 0x20<link>
        ether 08:00:27:3c:97:12  txqueuelen 1000  (Ethernet)
        RX packets 290  bytes 27497 (26.8 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 186  bytes 24481 (23.9 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 0  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[ubuntu@ol74b-server ~]$ 
```
Download the Orabuntu-LXC software from here:  https://github.com/gstanden/orabuntu-lxc.

```
[ubuntu@ol74b-server Downloads]$ pwd
/home/ubuntu/Downloads
[ubuntu@ol74b-server Downloads]$ wget https://github.com/gstanden/orabuntu-lxc/archive/master.zip
--2018-01-21 14:52:45--  https://github.com/gstanden/orabuntu-lxc/archive/master.zip
Resolving github.com (github.com)... 192.30.253.112, 192.30.253.113
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/master [following]
--2018-01-21 14:52:45--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/master
Resolving codeload.github.com (codeload.github.com)... 192.30.253.120, 192.30.253.121
Connecting to codeload.github.com (codeload.github.com)|192.30.253.120|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 642913 (628K) [application/zip]
Saving to: ‘master.zip’

100%[=================================================================>] 642,913     2.46MB/s   in 0.2s   

2018-01-21 14:52:46 (2.46 MB/s) - ‘master.zip’ saved [642913/642913]

[ubuntu@ol74b-server Downloads]$ tar -tvf
tar: option requires an argument -- 'f'
Try `tar --help' or `tar --usage' for more information.
[ubuntu@ol74b-server Downloads]$ tar -tvf master.zip 
tar: This does not look like a tar archive
tar: Skipping to next header
tar: Exiting with failure status due to previous errors
[ubuntu@ol74b-server Downloads]$ unzip master.zip
Archive:  master.zip
456e0071da022d7f21ff45eee05804ac7419b7bc
   creating: orabuntu-lxc-master/
... (unzip output redacted for brevity)  
  inflating: orabuntu-lxc-master/uekulele/uekulele-services-5.sh 
```
 
[ubuntu@ol74b-server Downloads]$ cd orabuntu-lxc-master/uekulele/
[ubuntu@ol74b-server uekulele]$ cat uekulele-services-0.sh
#!/bin/bash

#    Copyright 2015-2018 Gilbert Standen
#    This file is part of Orabuntu-LXC.

#    Orabuntu-LXC is free software: you can redistribute it and/or modify
#    it under the terms of the GNU General Public License as published by
#    the Free Software Foundation, either version 3 of the License, or
#    (at your option) any later version.

#    Orabuntu-LXC is distributed in the hope that it will be useful,
#    but WITHOUT ANY WARRANTY; without even the implied warranty of
#    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
#    GNU General Public License for more details.

#    You should have received a copy of the GNU General Public License
#    along with Orabuntu-LXC.  If not, see <http://www.gnu.org/licenses/>.

#    v2.4 		GLS 20151224
#    v2.8 		GLS 20151231
#    v3.0 		GLS 20160710 Updates for Ubuntu 16.04
#    v4.0 		GLS 20161025 DNS DHCP services moved into an LXC container
#    v5.0 		GLS 20170909 Orabuntu-LXC Multi-Host
#    v6.0-AMIDE-beta	GLS 20180106 Orabuntu-LXC AmazonS3 Multi-Host Docker Enterprise Edition (AMIDE)

#    Note that this software builds a containerized DNS DHCP solution (bind9 / isc-dhcp-server).
#    The nameserver should NOT be the name of an EXISTING nameserver but an arbitrary name because this software is CREATING a new LXC-containerized nameserver.
#    The domain names can be arbitrary fictional names or they can be a domain that you actually own and operate.
#    There are two domains and two networks because the "seed" LXC containers are on a separate network from the production LXC containers.
#    If the domain is an actual domain, you will need to change the subnet using the subnets feature of Orabuntu-LXC
#
#    You can change the name of the username in this script from 'ubuntu' to whatever username is preferred.

USERNAME=orabuntu
PASSWORD=balihigh
sudo useradd -m -p $(openssl passwd -1 ${PASSWORD}) -s /bin/bash -G wheel ${USERNAME}
sudo mkdir -p  /home/${USERNAME}/Downloads
sudo chown orabuntu:orabuntu /home/${USERNAME}/Downloads

[ubuntu@ol74b-server uekulele]$ 
If the current user has SUDO ALL privileges then that user can be used for the install.  Alternatively, Orabuntu-LXC includes a script to create a user to own the Orabuntu-LXC install.  The "uekulele" code tree is used for RedHat-family linux distributions supported by Orabuntu-LXC (Redhat 7, CentOS 7, Fedora 27, Oracle Linux 7).  Optionally configure and run the "uekulele-services-0.sh" script to create the user account for the Orabuntu-LXC install as shown below.
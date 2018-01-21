Configure a VirtualBox VM so that it gets DHCP provided IP address from Orabuntu-LXC DNS/DHCP container.  Orabuntu-LXC must first have been configured on the host on which the VirtualBox VM is running.This configuration will provide full networking between the VM and the LXC and Docker containers.  This will put the VirtualBox VM on the same OpenvSwitch networks as the containers and will allow full networking service out-of-the-box between all VMs, LXC containers, Docker containers, and Orabuntu-LXC GRE-connected physical hosts.

Orabuntu-LXC uses two separate networks so two adapters are configured as shown below.  

Note that "Allow All" promiscuous mode must be selected if you plan to Install Orabuntu-LXC inside the VirtualBox VM and run LXC and Docker containers inside the VM.

For the first adapter, choose any of the "s" {s2, s3, s4, s5} except do NOT use s1.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-1.png)

For the second adapter, choose any of the "a" {a2, a3, a4, a5} except do NOT use a1.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-2.png)

Start the VM.  Login to the VM using it's hostname (because it will already be in Orabuntu-LXC DNS/DHCP).  In this example the hostname of the VM is "ol74b-server" which is an Oracle Linux 7.4 server edition minimal install VM.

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
Configure a VirtualBox VM so that it gets DHCP provided IP address from Orabuntu-LXC DNS/DHCP container.  This configuration will provide full networking between the VM and the LXC and Docker containers.  This will put the VirtualBox VM on the same OpenvSwitch networks as the containers and will allow full networking service out-of-the-box between all VMs, LXC containers, Docker containers, and Orabuntu-LXC GRE-connected physical hosts.

Orabuntu-LXC must first have been configured on the host on which the VirtualBox VM is running.

Orabuntu-LXC uses two separate networks so two adapters are configured as shown below.  

Note that "Allow All" promiscuous mode must be selected if you plan to Install Orabuntu-LXC inside the VirtualBox VM and run LXC and Docker containers inside the VM.

For the first adapter, choose any of the "s" {s2, s3, s4, s5} except do NOT use s1.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-1.png)

For the second adapter, choose any of the "a" {a2, a3, a4, a5} except do NOT use a1.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-2.png)
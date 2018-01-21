Configure a VirtualBox VM so that it gets DHCP provided IP address from Orabuntu-LXC DNS/DHCP container.  This configuration will provide full networking between the VM and the LXC and Docker containers.  Orabuntu-LXC uses two separate networks so two adapters are configured as shown below.  Note that "Allow All" promiscuous mode must be selected if you plan to Install Orabuntu-LXC inside the VirtualBox VM and run LXC and Docker containers inside the VM.

![](https://orabuntu.files.wordpress.com/2018/01/adapter-1.png)

![](https://orabuntu.files.wordpress.com/2018/01/adapter-2.png)
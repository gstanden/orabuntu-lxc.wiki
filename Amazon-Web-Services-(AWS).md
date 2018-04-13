# Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types. Orabuntu-LXC "full support" means:
* Orabuntu-LXC container networks can be spanned across multiple EC2 host instances
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances

The fully-supported AMI are listed below.
* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-43a15f3e
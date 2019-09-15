### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:

* Orabuntu-LXC OpenvSwitch networks can be spanned across multiple EC2 LXC hosts
* Docker and LXC containers and all hosts and VMs are fully networked to each other.
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances
* The LXC containerized DNS/DHCP replication interval is user-settable
* The LXC containerized DNS/DHCP on any host provides DNS/DHCP for all hosts

#### Orabuntu-LXC fully-supported AMI types are listed below.

* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type (free-tier t2.micro)

This is supported as of [Orabuntu-LXC release 6.12.7-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases).

#### AWS Knowledge Level Requirements

This installation requires only a very basic knowledge of how to launch an AWS EC2 instance from the console or CLI, and then how to connect to the AWS instance over ssh using a private key file.  No other advanced knowledge of AWS is required.

#### AWS System Requirements

The AWS EC2 instances that will belong to the Orabuntu-LXC federation of EC2 instances must be able to ping each other and must be able to pass traffic over port 22 SSH among themselves.  One way to achieve this is to create a VPC and install all EC2 instances in this VPC.

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

Note that in what follows below, [an Orabuntu-LXC release](https://github.com/gstanden/orabuntu-lxc/archive/6.11.1-beta.zip) can be used instead of the master branch.  If using a release, substitute the name of the release for "orabuntu-lxc-master" in the instructions below.

#### Connect to the EC2 host

```
orabuntu@pasadena1:~/Downloads$ ssh -i "gilkey1.pem" ubuntu@ec2-54-92-249-189.compute-1.amazonaws.com

The authenticity of host 'ec2-54-92-249-189.compute-1.amazonaws.com (54.92.249.189)' can't be established.
ECDSA key fingerprint is SHA256:U8mals1+duA0W/FJd0RfIE0GDbSIJQ49TrKG6OMLYOk.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'ec2-54-92-249-189.compute-1.amazonaws.com,54.92.249.189' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.4.0-1052-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

0 packages can be updated.
0 updates are security updates.



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ubuntu@ip-10-0-131-213:~$ 
```
#### Update Ubuntu EC2 instance
```
ubuntu@ip-10-0-131-213:~$ sudo apt-get -y update

Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates InRelease [102 kB]
(redacted for brevity)
.
.
.
Get:38 http://security.ubuntu.com/ubuntu xenial-security/multiverse Translation-en [1,408 B]
Fetched 25.1 MB in 4s (5,472 kB/s)             
Reading package lists... Done
ubuntu@ip-10-0-131-213:~$ 
```
#### Upgrade Ubuntu EC2 instance
```
ubuntu@ip-10-0-131-213:~$ sudo apt-get -y upgrade

Reading package lists... Done
Building dependency tree       
Reading state information... Done
Calculating upgrade... Done
The following packages have been kept back:
  linux-aws linux-headers-aws linux-image-aws
The following packages will be upgraded:
  apparmor apport apt apt-transport-https apt-utils curl dpkg friendly-recovery hdparm initramfs-tools initramfs-tools-bin initramfs-tools-core isc-dhcp-client isc-dhcp-common libapparmor-perl libapparmor1 libapt-inst2.0 libapt-pkg5.0
  libcurl3-gnutls libgcrypt20 libicu55 libpam-systemd libpci3 libplymouth4 libssl1.0.0 libsystemd0 libudev1 lshw openssl patch pciutils plymouth plymouth-theme-ubuntu-text python3-apport python3-distupgrade python3-problem-report
  systemd systemd-sysv ubuntu-release-upgrader-core udev update-notifier-common xdg-user-dirs
42 upgraded, 0 newly installed, 0 to remove and 3 not upgraded.
.
.
.
(output redacted for brevity)
.
.
.
Setting up apport (2.20.1-0ubuntu2.16) ...
Processing triggers for libc-bin (2.23-0ubuntu10) ...
Processing triggers for initramfs-tools (0.122ubuntu8.11) ...
update-initramfs: Generating /boot/initrd.img-4.4.0-1052-aws
W: mdadm: /etc/mdadm/mdadm.conf defines no arrays.
ubuntu@ip-10-0-131-213:~$ 
```
#### Install packages
```
ubuntu@ip-10-0-131-213:~$ sudo apt-get -y install wget unzip net-tools bind9utils

Reading package lists... Done
Building dependency tree       
Reading state information... Done
(output redacted for brevity)
.
.
.
Setting up bind9utils (1:9.10.3.dfsg.P4-8ubuntu1.10) ...
Setting up unzip (6.0-20ubuntu1) ...
ubuntu@ip-10-0-131-213:~$ 
```
#### Download Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-138-77:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip

--2019-09-15 19:25:39--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
Resolving github.com (github.com)... 140.82.113.3
Connecting to github.com (github.com)|140.82.113.3|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta [following]
--2019-09-15 19:25:39--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta
Resolving codeload.github.com (codeload.github.com)... 192.30.253.120
Connecting to codeload.github.com (codeload.github.com)|192.30.253.120|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.8-beta.zip’

6.12.8-beta.zip                                          [ <=>                                                                                                                  ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 19:25:39 (5.02 MB/s) - ‘6.12.8-beta.zip’ saved [680828]

ubuntu@ip-10-0-143-135:~$ 


ubuntu@ip-10-0-138-77:~$
```
#### Unzip Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-138-77:~$ unzip 6.12.7-beta.zip 

Archive:  6.12.7-beta.zip
5644534c6b1964870ffe01932d0d730b0b64523c
   creating: orabuntu-lxc-6.12.7-beta/
  inflating: orabuntu-lxc-6.12.7-beta/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/README.md  
  inflating: orabuntu-lxc-6.12.7-beta/_config.yml  
   creating: orabuntu-lxc-6.12.7-beta/anylinux/
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.7-beta/description  
   creating: orabuntu-lxc-6.12.7-beta/linuxsan/
   creating: orabuntu-lxc-6.12.7-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.7-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.7-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.7-beta/products/
   creating: orabuntu-lxc-6.12.7-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.7-beta/uekulele/
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-5.sh  
ubuntu@ip-10-0-138-77:~$ 
```
#### Create Orabuntu-LXC User
```
ubuntu@ip-10-0-138-77:~/orabuntu-lxc-6.12.7-beta/orabuntu$ ./orabuntu-services-0.sh

ubuntu@ip-10-0-138-77:~/orabuntu-lxc-6.12.7-beta/orabuntu$ 
```
#### Verify Orabuntu-LXC User
```
ubuntu@ip-10-0-131-213:~/orabuntu-lxc-master/orabuntu$ id orabuntu

uid=1001(orabuntu) gid=1001(orabuntu) groups=1001(orabuntu),27(sudo)

ubuntu@ip-10-0-131-213:~/orabuntu-lxc-master/orabuntu$
```
#### Reboot Ubuntu EC2 Instance
```
ubuntu@ip-10-0-131-213:~/orabuntu-lxc-master/orabuntu$ sudo reboot

Connection to ec2-54-92-249-189.compute-1.amazonaws.com closed by remote host.
Connection to ec2-54-92-249-189.compute-1.amazonaws.com closed.
orabuntu@pasadena1:~/Downloads$ 
```
#### Login Ubuntu EC2 Instance
```
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ ssh -i "gilkey1.pem" ubuntu@ec2-54-164-28-45.compute-1.amazonaws.com

Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

7 packages can be updated.
7 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sun Sep 15 16:33:45 2019 from 172.58.136.36
ubuntu@ip-10-0-138-77:~$
```
#### Delete Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-138-77:~$ ls -lrt
total 672
-rw-rw-r-- 1 ubuntu ubuntu 680825 Sep 15 16:37 6.12.7-beta.zip
drwxrwxr-x 8 ubuntu ubuntu   4096 Sep 15 16:40 orabuntu-lxc-6.12.7-beta

ubuntu@ip-10-0-138-77:~$ rm -rf *

ubuntu@ip-10-0-138-77:~$ ls -lrt
total 0
ubuntu@ip-10-0-138-77:~$
```
#### Connect to orabuntu user
```
ubuntu@ip-10-0-138-77:~$ su - orabuntu
Password: (password is "orabuntu" by default)

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-138-77:~$ cd Downloads

orabuntu@ip-10-0-138-77:~/Downloads$
```
#### Download Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-138-77:~/Downloads$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.7-beta.zip

--2019-09-15 16:49:11--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.7-beta.zip
Resolving github.com (github.com)... 192.30.253.112
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.7-beta [following]
--2019-09-15 16:49:11--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.7-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.113.10
Connecting to codeload.github.com (codeload.github.com)|140.82.113.10|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.7-beta.zip’

6.12.7-beta.zip                                          [ <=>                                                                                                                  ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 16:49:11 (6.05 MB/s) - ‘6.12.7-beta.zip’ saved [680825]

orabuntu@ip-10-0-138-77:~/Downloads$
```
#### Unzip Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-138-77:~/Downloads$ unzip 6.12.7-beta.zip 

Archive:  6.12.7-beta.zip
5644534c6b1964870ffe01932d0d730b0b64523c
   creating: orabuntu-lxc-6.12.7-beta/
  inflating: orabuntu-lxc-6.12.7-beta/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/README.md  
  inflating: orabuntu-lxc-6.12.7-beta/_config.yml  
   creating: orabuntu-lxc-6.12.7-beta/anylinux/
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.7-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.7-beta/description  
   creating: orabuntu-lxc-6.12.7-beta/linuxsan/
   creating: orabuntu-lxc-6.12.7-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.7-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.7-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.7-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.7-beta/products/
   creating: orabuntu-lxc-6.12.7-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.7-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.7-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.7-beta/uekulele/
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.7-beta/uekulele/uekulele-services-5.sh  
orabuntu@ip-10-0-138-77:~/Downloads$ 
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-138-77:~/Downloads$ cd orabuntu-lxc-6.12.7-beta/anylinux/

orabuntu@ip-10-0-138-77:~/Downloads/orabuntu-lxc-6.12.7-beta/anylinux$
#### Create Orabuntu User RSA key

##### Be sure to connect as the "orabuntu" linux user before doing this step.

```
orabuntu@ip-10-0-131-213:~$ pwd
/home/orabuntu
orabuntu@ip-10-0-131-213:~$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/orabuntu/.ssh/id_rsa): 
Created directory '/home/orabuntu/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/orabuntu/.ssh/id_rsa.
Your public key has been saved in /home/orabuntu/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:VEeECBgDepvTN9xiSnxcDGDeBO0kgof5wrv0gLCH8aE orabuntu@ip-10-0-131-213
The key's randomart image is:
+---[RSA 2048]----+
| +..**+. ..++    |
|+.ooo+oo....     |
|oo...+. +        |
|+oo= o.+         |
|oB=.+ O S        |
|E+oo = o         |
|..+ .            |
| . .             |
|                 |
+----[SHA256]-----+
orabuntu@ip-10-0-131-213:~$ 

```
#### Copy Public Key from GRE Host

##### Be sure to connect as the "orabuntu" user before doing this step.
```
orabuntu@ip-10-0-131-213:~$ cd .ssh
orabuntu@ip-10-0-131-213:~/.ssh$ cat id_rsa.pub 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDcFcs3WFODU2vkkUAOFJ/xO/C5saZk8U3d35YVFEkJ9u+na8YIyfDidO8Hlrw3nLv7zixNowmwFgsRtHCQ4Bv5mYU2enzICt7YYBJQfeDT+1rYG4MkZs/4z5pMXj2G8aUMpY3vpwD+KeP4ig+hWsIW44LainZE/RA2UyxVkFey8JBg1DRULHSX2XbDrvXfGvd1jIoU8GzGEQJW+9A5gYTHNqJ2aYvkMfemm9hrt1KhC4HhfwjxV0i3oyO9IdWzn7DgrCWUJQFYEILDz+SsQqoEd0WUFT7SOR8PvcG88A/zkqwwKdPLlkpESILTKX2Uu8oLzk0zYPgYwJYipLyM7ge5 orabuntu@ip-10-0-131-213
orabuntu@ip-10-0-131-213:~/.ssh$ 
```
#### Create Authorized Keys File on HUB host

##### Be sure to connect as the "orabuntu" user before doing this step.

Ensure that the /home/orabuntu/.ssh/authorized_keys file on the Orabuntu-LXC HUB host contains the public key of the new Orabuntu-LXC GRE host as shown below.  The authorized_keys file on the HUB host can simply be copied to the authorized_keys file on the GRE host.  Be sure to preserve any existing keys in the authorized_keys file, if any, that were created prior to deploying Orabuntu-LXC if these are not brand new EC2 instances.  In this example, ip-10-0-130-73 is the Orabuntu-LXC HUB host, and ip-10-0-139-79 is another Orabuntu-LXC GRE host that has already been installed, and ip-10-0-131-213 is the Orabuntu-LXC GRE host that we are configuring now.

The /home/orabuntu/.ssh/authorized_keys file should look like this on the Orabuntu-LXC HUB host in this example.  
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDXr3kmB8Zju1wACl4tGTYTQKHBr0VfuBlFBin6AfROfP4WRN/4B1NUn3L676L9EuAL8/G+sw8xr0J1zg0whBVUPJ06e8VVoCKoOJfkIiE+dc2qR5bwNTc/kVuzzSgdC9bJnf07Pdetf9x6a9gzBsMrn4fIiil7SqhDaLoaAdC4hbrXCsgDL2JE9P3FyWgArVEel8XmXcDVUl/n9Bbxo3F8Yv0TPx++jQZutjYa126EFAF/Eejfo5Qsa7q9zg2/zBe1uSoP5/MgncQkQP7ZV2SDG2KKzNAtUSHZsKUibn0+POlB/ZQzE3Gj0nm0T8sIKEZs7PCprO/ri+925z4x8E+b orabuntu@ip-10-0-130-73
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDHlWvEGL5Nr5sVMTrZfxsyOC6jwNmHvOJW5xq5cvcE7eV+9iRxhyRruT99LnIERXycB52Cmbr37aOD4gQfNrcMGMV5VKQiqbFUVKtZPXFy+AGWPs/HLJxSS5PLW45fcRgR5sOnQNv7GYApUKGLWfc0cxDbmcduJdoJUUUoNZjla/gKMReqtjMtXzh0x+I2TyCH2pBZX658RR3jw9SCziCbqKavPanSPl0U0d/IbbYUYugpgwD/dRWQR0r7o1pZQgBXAfpVHckanjxlH/okz6mksjmf6IMTaqX74fvLrtg5t99d47oHMG9VGvrQlBiyUEGQDhKLENz7wFOR8E/k5vfD orabuntu@ip-10-0-139-79
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDcFcs3WFODU2vkkUAOFJ/xO/C5saZk8U3d35YVFEkJ9u+na8YIyfDidO8Hlrw3nLv7zixNowmwFgsRtHCQ4Bv5mYU2enzICt7YYBJQfeDT+1rYG4MkZs/4z5pMXj2G8aUMpY3vpwD+KeP4ig+hWsIW44LainZE/RA2UyxVkFey8JBg1DRULHSX2XbDrvXfGvd1jIoU8GzGEQJW+9A5gYTHNqJ2aYvkMfemm9hrt1KhC4HhfwjxV0i3oyO9IdWzn7DgrCWUJQFYEILDz+SsQqoEd0WUFT7SOR8PvcG88A/zkqwwKdPLlkpESILTKX2Uu8oLzk0zYPgYwJYipLyM7ge5 orabuntu@ip-10-0-131-213
```
#### Create Authorized Keys File on GRE host

##### Be sure to connect as the "orabuntu" user before doing this step.

Copy the authorized_keys file from the HUB host to the new GRE host.  The /home/orabuntu/.ssh/authorized_keys file should look like this on the Orabuntu-LXC HUB host in this example. The keys can just be manually cut and pasted from the authorized_keys file in one terminal window (HUB host) to the authorized_keys file in another terminal window (GRE host) open in a text editor.

#### Test No-Password SSH between HUB and GRE hosts

##### Be sure to connect as the "orabuntu" user before doing this step.

Run the "sudo lxc-ls -f" command on each host to help verify the current status of each host.  On the Orabuntu-LXC HUB host there will be an existing install of LXC containers, while on the new GRE host LXC will not yet be installed.  This helps to verify that the roles of the hosts are correct.
```
orabuntu@ip-10-0-131-213:~$ sudo lxc-ls -f
sudo: lxc-ls: command not found
orabuntu@ip-10-0-131-213:~$ ssh 10.0.130.73
Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.4.0-1052-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

0 packages can be updated.
0 updates are security updates.


*** System restart required ***
Last login: Fri Apr 13 15:21:51 2018 from 10.0.131.213
orabuntu@ip-10-0-130-73:~$ sudo lxc-ls -f
[sudo] password for orabuntu: 
NAME       STATE   AUTOSTART GROUPS IPV4                      IPV6 
afns1      RUNNING 0         -      10.209.53.2, 172.29.108.2 -    
afns1-base STOPPED 0         -      -                         -    
oel66c10   RUNNING 0         -      172.29.108.10             -    
ora66c10   RUNNING 0         -      10.209.53.10              -    
ora66c11   RUNNING 0         -      10.209.53.11              -    
ora66c12   RUNNING 0         -      10.209.53.12              -    
orabuntu@ip-10-0-130-73:~$ ssh 10.0.131.213
Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.4.0-1052-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

6 packages can be updated.
6 updates are security updates.



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

orabuntu@ip-10-0-131-213:~$ sudo lxc-ls -f
[sudo] password for orabuntu: 
sudo: lxc-ls: command not found
orabuntu@ip-10-0-131-213:~$ exit
logout
Connection to 10.0.131.213 closed.
orabuntu@ip-10-0-130-73:~$ exit
logout
Connection to 10.0.130.73 closed.
orabuntu@ip-10-0-131-213:~$ 
```

#### Navigate to anylinux directory
```
orabuntu@ip-10-0-131-213:~$ cd orabuntu-lxc-master/anylinux/

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ 

```
#### Edit the anylinux-services.GRE.HOST.sh file

```
orabuntu@ip-10-0-131-213:~$ cd orabuntu-lxc-master/anylinux/

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ vi anylinux-services.GRE.HOST.sh
```

The edits required in the anylinux-services.GRE.HOST file are the SPOKEIP and the HUBIP.  In this example, the values to be put in the file are as shown below.  Side note also that by default, this file sets the "orabuntu" user password to "orabuntu".  This is also configurable.  If changing the "orabuntu" user password to a non-default value, be sure to change it here in this file, and on both hosts, to literally change it using the "passwd" linux utility on the HUB host and the GRE host before running the GRE host installer.

```
if [ -z $2 ]
then
        SPOKEIP='lan.ip.this.host'
        SPOKEIP=10.0.131.213
else
        SPOKEIP=$2
fi

if [ -z $3 ]
then
        HUBIP='lan.ip.hub.host'
        HUBIP=10.0.130.73
else
        HUBIP=$3
fi
```

#### Install Orabuntu-LXC GRE host

As many Orabuntu-LXC GRE hosts as needed can be added to the deployment. 

##### Be sure to include the "new" parameter when running anylinux-service.GRE.HOST.sh script. 
```
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ 
./anylinux-services.HUB.HOST.sh new
```
The Orabuntu-LXC installer runs a fully automated GRE host install.

#### Validate First Few Steps of Install

The Orabuntu-LXC installer runs a few checks in the first step to be sure that the SPOKEIP and HUBIP settings are correct and other settings.  Watch the first few install screens carefully to be sure the installer has been provided all the correct IP addresses and usernames for the install as shown below.

When the installer is launched it may prompt for the "orabuntu" user password for sudo.  It should only prompt once for this for the entire install.  Type in the "orabuntu" user sudo password (for the default install the password is "orabuntu").
```
==============================================
Script: anylinux-services.GRE.HOST.sh         
==============================================

[sudo] password for orabuntu: 

```
The installer will test the connection to the Orabuntu-LXC HUB host.  The output should look similar to that shown below, except that the HUB host will be the values of your HUB host.
```
==============================================
Test sshpass to HUB Host 10.0.130.73               
==============================================

# Host 10.0.130.73 found: line 1
/home/orabuntu/.ssh/known_hosts updated.
Original contents retained as /home/orabuntu/.ssh/known_hosts.old

[sudo] password for orabuntu: (Do NOT enter password...Wait...)

Linux ip-10-0-130-73 4.4.0-1052-aws #61-Ubuntu SMP Mon Feb 12 23:05:58 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux

NAME       STATE   AUTOSTART GROUPS IPV4                      IPV6 
afns1      RUNNING 0         -      10.209.53.2, 172.29.108.2 -    
afns1-base STOPPED 0         -      -                         -    
oel66c10   RUNNING 0         -      172.29.108.10             -    
ora66c10   RUNNING 0         -      10.209.53.10              -    
ora66c11   RUNNING 0         -      10.209.53.11              -    
ora66c12   RUNNING 0         -      10.209.53.12              -    

==============================================
Done: Test sshpass to HUB Host 10.0.130.73         
==============================================
```
The Orabuntu-LXC installer will show the parameters of the GRE host install.  Parameters displayed to pay close attention to are the:

* Switch IP (sx1)
* Switch IP (sw1)

parameters.  The OpenvSwitches sx1 and sw1 are assigned IP addresses by Orabuntu-LXC installer from a pool of FIXED non-DHCP addresses in the range 201-254 that is reserved for GRE host switch IP addresses.  The first Orabuntu-LXC GRE host added to an Orabuntu-LXC HUB host will have sx1 and sw1 switches ending in IP address "201" and additional Orabuntu-LXC GRE hosts added will increment up by one monotonically in the sequence {202, 203, 204,...}.  Check to be sure if adding additional GRE hosts that the next value in that sequence has been properly acquired by Orabuntu-LXC installer.  If the value is not as expected, ctrl+C to exit the installer and diagnose and fix the issue preventing acquisition of the correct next-available IP address for the OpenvSwitches, and then re-run the installer.

```
==============================================
Display Installation Parameters ...           
==============================================

Linux Host Flavor         = Ubuntu
Linux Host Release        = 16.04
Linux Host Base Release   = 16
Oracle Container Version  = 6.6
Oracle Container Count    = 3
Domain1                   = urdomain1.com
Domain2                   = urdomain2.com
NameServer                = afns1
OSMemRes                  = 1024
MultiHost                 = new:Y:X:X:10.0.130.73:10.0.131.213:1420:orabuntu:orabuntu:Y:workspaces
LxcOvsVersion             = Latest Canonical Repository Version (via apt-get)
GRE                       = Y
StorNet1                  = 10.210.107
StorNet2                  = 10.211.107
ExtrNet1                  = 172.26.11
ExtrNet2                  = 172.27.11
ExtrNet3                  = 192.168.19
ExtrNet4                  = 192.168.20
ExtrNet5                  = 192.168.21
ExtrNet6                  = 192.168.22
SeedNet1                  = 172.29.108
Switch IP (sx1)           = 172.29.108.202
BaseNet1                  = 10.209.53
Switch IP (sw1)           = 10.209.53.202
DistDir                   = /home/orabuntu/orabuntu-lxc-master
SubDirName                = orabuntu
Product                   = workspaces

==============================================
Display Installation Parameters complete.     
==============================================
```
#### The Orabuntu-LXC installer runs fully automated until completion.

The install will take 15-20 minutes.  It will run fully-automated.  NO user interactive input is required. 

#### Post-Install Checks

When the install is completed, the LXC containers on the new GRE EC2 host will be fully-networked to the LXC containers on the HUB EC2 host and on other GRE EC2 hosts, and to all the other GRE and HUB hosts themselves, and to all the Docker containers on all the hosts, which means that you can ssh into any LXC container on any EC2 host using the default password "root" and then, once logged in to the LXC container, ssh as root to any other LXC container, or host, and access any Docker container on the relevant port, on any other HUB or GRE EC2 host in the cluster.

For example, after the install described in this guide:

```
==============================================
Orabuntu-LXC Ubuntu Linux 16.04 complete.         
==============================================
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ sudo lxc-ls -f

NAME       STATE   AUTOSTART GROUPS IPV4          IPV6 
afns1      STOPPED 0         -      -             -    
afns1-base STOPPED 0         -      -             -    
oel66c12   RUNNING 0         -      172.29.108.12 -    
ora66c16   RUNNING 0         -      10.209.53.16  -    
ora66c17   RUNNING 0         -      10.209.53.18  -    
ora66c18   RUNNING 0         -      10.209.53.17  -   
 
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ ssh root@ora66c18

Warning: Permanently added the RSA host key for IP address '10.209.53.17' to the list of known hosts.
root@ora66c18's password: 
Last login: Fri Apr 13 12:13:25 2018 from 10.209.53.202

[root@ora66c18 ~]# ssh ora66c15

The authenticity of host 'ora66c15 (10.209.53.15)' can't be established.
RSA key fingerprint is e9:5a:43:81:dc:5e:a2:65:1a:7e:9f:5f:22:d7:3d:17.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'ora66c15,10.209.53.15' (RSA) to the list of known hosts.
root@ora66c15's password: 
Last login: Thu Apr 12 15:57:27 2018 from 10.209.53.201

[root@ora66c15 ~]# ssh ora66c10

root@ora66c10's password: 
Last login: Fri Apr 13 00:52:23 2018 from 10.209.53.15

[root@ora66c10 ~]# exit

logout
Connection to ora66c10 closed.

[root@ora66c15 ~]# exit

logout
Connection to ora66c15 closed.

[root@ora66c18 ~]# exit

logout
Connection to ora66c18 closed.

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$
```
##### Replicated Containerized LXC DNS/DHCP

Also, the LXC containerized DNS/DHCP is replicated every 5 minutes from the EC2 HUB host to all the EC2 GRE hosts.  The replicas of the LXC DNS/DHCP container are updated in the shutdown state.  If it is desired to have DNS/DHCP services provided by a replica of the DNS/DHCP on the HUB host, all that is required is to start the LXC DNS/DHCP container on one of the GRE EC2 hosts and it will automatically be updated instantaneously with the most up-to-date DNS Zone and DHCP lease information, current within 5 minutes by default, of the HUB host LXC DNS/DHCP container.  The 5-minute lag is user-settable and can be set by logging in to the LXC DNS/DHCP container on the HUB EC2 host, and editing the root crontab to change it from 5 minutes to the desired setting.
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
ubuntu@ip-10-0-138-77:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.7-beta.zip

--2019-09-15 16:37:57--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.7-beta.zip
Resolving github.com (github.com)... 192.30.253.112
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.7-beta [following]
--2019-09-15 16:37:57--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.7-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.113.10
Connecting to codeload.github.com (codeload.github.com)|140.82.113.10|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.7-beta.zip’

6.12.7-beta.zip                                          [ <=>                                                                                                                  ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 16:37:57 (4.38 MB/s) - ‘6.12.7-beta.zip’ saved [680825]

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
#### Copy the orabuntu-password.txt File 
```
ubuntu@ip-10-0-138-77:~$ sudo su -
root@ip-10-0-138-77:~# cd /home/ubuntu/orabuntu-lxc-6.12.7-beta/installs/logs/

root@ip-10-0-138-77:/home/ubuntu/orabuntu-lxc-6.12.7-beta/installs/logs# cp orabuntu-password.txt /home/orabuntu/.

root@ip-10-0-138-77:/home/ubuntu/orabuntu-lxc-6.12.7-beta/installs/logs# cd /home/orabuntu

root@ip-10-0-138-77:/home/orabuntu# chown orabuntu:orabuntu orabuntu-password.txt 

root@ip-10-0-138-77:/home/orabuntu# exit
logout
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
#### Move orabuntu-password.txt file
```
orabuntu@ip-10-0-138-77:~/Downloads/orabuntu-lxc-6.12.7-beta$ sudo chown -R orabuntu:orabuntu installs/logs
[sudo] password for orabuntu: 
orabuntu@ip-10-0-138-77:~/Downloads/orabuntu-lxc-6.12.7-beta$ cd
orabuntu@ip-10-0-138-77:~$ mv orabuntu-password.txt ./Downloads/orabuntu-lxc-6.12.7-beta/installs/logs/.
orabuntu@ip-10-0-138-77:~$
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-138-77:~/Downloads$ cd orabuntu-lxc-6.12.7-beta/anylinux/

orabuntu@ip-10-0-138-77:~/Downloads/orabuntu-lxc-6.12.7-beta/anylinux$
```
#### Install Orabuntu-LXC HUB host

The Orabuntu-LXC HUB host is the first install in any Orabuntu-LXC deployment. 
```
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ ./anylinux-services.HUB.HOST.sh new

type in the orabuntu sudo password if prompted (by default password is "orabuntu").
```
The Orabuntu-LXC installer runs a fully automated install.

#### Add Additional EC2 Hosts to Orabuntu-LXC Federation

Now the an Orabuntu-LXC HUB host is active, additional Orabuntu-LXC EC2 GRE hosts can be added [using these instructions.](https://github.com/gstanden/orabuntu-lxc/wiki/Amazon-(AWS)-GRE-EC2-Host)
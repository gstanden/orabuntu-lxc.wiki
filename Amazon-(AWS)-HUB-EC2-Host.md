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
#### Edit /etc/hosts

The /etc/hosts file on Ubuntu needs an additional entry for the host itself or else it causes the warnings as shown below when using the "sudo" command.

```
ubuntu@ip-10-0-131-213:~$ sudo su -
sudo: unable to resolve host ip-10-0-131-213: Connection timed out
root@ip-10-0-131-213:~# 
```

Edit the /etc/hosts to include the hostname and ip address of the host as shown below.  Here is the how the default /etc/hosts should look after the edit.

```
ubuntu@ip-10-0-131-213:~$ sudo vi /etc/hosts

sudo: unable to resolve host ip-10-0-131-213: Connection timed out
ubuntu@ip-10-0-131-213:~$ cat /etc/hosts
127.0.0.1 localhost
10.0.131.213	ip-10-0-131-213     <-- This line has been added
# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
ubuntu@ip-10-0-131-213:~$ 
```
#### Retest the "sudo" command to verify warning gone
```
ubuntu@ip-10-0-131-213:~$ sudo su -

root@ip-10-0-131-213:~# exit
logout
ubuntu@ip-10-0-131-213:~$ 
```
#### Update Ubuntu EC2 instance
```
ubuntu@ip-10-0-131-213:~$ sudo apt-get update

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
ubuntu@ip-10-0-131-213:~$ sudo apt-get upgrade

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
Need to get 21.3 MB of archives.
After this operation, 33.8 kB disk space will be freed.
Do you want to continue? [Y/n] Y
Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 dpkg amd64 1.18.4ubuntu1.4 [2,088 kB]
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
ubuntu@ip-10-0-131-213:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/master.zip

--2018-04-13 14:35:46--  https://github.com/gstanden/orabuntu-lxc/archive/master.zip
Resolving github.com (github.com)... 192.30.253.112, 192.30.253.113
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/master [following]
--2018-04-13 14:35:47--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/master
Resolving codeload.github.com (codeload.github.com)... 192.30.253.120, 192.30.253.121
Connecting to codeload.github.com (codeload.github.com)|192.30.253.120|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘master.zip’

master.zip                                                      [ <=>                                                                                                                                      ] 563.86K  --.-KB/s    in 0.03s   

2018-04-13 14:35:47 (18.8 MB/s) - ‘master.zip’ saved [577395]
```
#### Unzip Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-131-213:~$ unzip master.zip 

Archive:  master.zip
691038a8638729278b56248dc5ad7972e61b4374
   creating: orabuntu-lxc-master/
  inflating: orabuntu-lxc-master/COPYING  
(output redacted for brevity)
.
.
.
  inflating: orabuntu-lxc-master/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-master/uekulele/uekulele-services-5.sh  
ubuntu@ip-10-0-131-213:~$ cd orabuntu-lxc-master/orabuntu/
```
#### Create Orabuntu-LXC User
```
ubuntu@ip-10-0-131-213:~/orabuntu-lxc-master/orabuntu$ ./orabuntu-services-0.sh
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
orabuntu@pasadena1:~/Downloads$ ssh -i "gilkey1.pem" ubuntu@ec2-54-92-249-189.compute-1.amazonaws.com

Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.4.0-1052-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

6 packages can be updated.
6 updates are security updates.


Last login: Fri Apr 13 14:08:23 2018 from 24.178.248.3
ubuntu@ip-10-0-131-213:~$ 
```
#### Delete Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-131-213:~$ ls -lrt

total 568
drwxrwxr-x 7 ubuntu ubuntu   4096 Apr 12 18:52 orabuntu-lxc-master
-rw-rw-r-- 1 ubuntu ubuntu 577395 Apr 13 14:35 master.zip

ubuntu@ip-10-0-131-213:~$ rm -rf orabuntu-lxc-master master.zip

ubuntu@ip-10-0-131-213:~$ ls -lrt
total 0
ubuntu@ip-10-0-131-213:~$
```
#### Connect to orabuntu user
```
ubuntu@ip-10-0-131-213:~$ sudo su - orabuntu

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-131-213:~$ 
```
#### Download Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-131-213:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/master.zip

--2018-04-13 14:51:31--  https://github.com/gstanden/orabuntu-lxc/archive/master.zip
Resolving github.com (github.com)... 192.30.253.112, 192.30.253.113
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/master [following]
--2018-04-13 14:51:31--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/master
Resolving codeload.github.com (codeload.github.com)... 192.30.253.120, 192.30.253.121
Connecting to codeload.github.com (codeload.github.com)|192.30.253.120|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 577395 (564K) [application/zip]
Saving to: ‘master.zip’

master.zip                                                  100%[=========================================================================================================================================>] 563.86K  --.-KB/s    in 0.04s   

2018-04-13 14:51:31 (13.6 MB/s) - ‘master.zip’ saved [577395/577395]

orabuntu@ip-10-0-131-213:~$ 
```
#### Unzip Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-131-213:~$ unzip master.zip

Archive:  master.zip
691038a8638729278b56248dc5ad7972e61b4374
   creating: orabuntu-lxc-master/
  inflating: orabuntu-lxc-master/COPYING  
(redacted for brevity)
.
.
.
  inflating: orabuntu-lxc-master/uekulele/uekulele-services-5.sh  
orabuntu@ip-10-0-131-213:~$ 
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-131-213:~$ cd orabuntu-lxc-master/anylinux/

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ 

```
#### Install Orabuntu-LXC HUB host

The Orabuntu-LXC HUB host is the first install in any Orabuntu-LXC deployment. 
```
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ ./anylinux-services.HUB.HOST.sh new
```
The Orabuntu-LXC installer runs a fully automated install.

#### Add Additional EC2 Hosts to Orabuntu-LXC Federation

Now the an Orabuntu-LXC HUB host is active, additional Orabuntu-LXC EC2 GRE hosts can be added [using these instructions.](https://github.com/gstanden/orabuntu-lxc/wiki/Amazon-(AWS)-GRE-EC2-Host)
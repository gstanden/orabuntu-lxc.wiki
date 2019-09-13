### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:

* Orabuntu-LXC OpenvSwitch networks can be spanned across multiple EC2 LXC hosts
* Docker and LXC containers and all hosts and VMs are fully networked to each other.
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances
* The LXC containerized DNS/DHCP replication interval is user-settable
* The LXC containerized DNS/DHCP on any host provides DNS/DHCP for all hosts

#### Orabuntu-LXC fully-supported AMI types are listed below.

* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-43a15f3e (free-tier t2.micro)

This is supported as of [Orabuntu-LXC release 6.12.2-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases).

#### AWS Knowledge Level Requirements

This installation requires only a very basic knowledge of how to launch an AWS EC2 instance from the console or CLI, and then how to connect to the AWS instance over ssh using a private key file.  No other advanced knowledge of AWS is required.

#### AWS System Requirements

The AWS EC2 instances that will belong to the Orabuntu-LXC federation of EC2 instances must be able to ping each other and must be able to pass traffic over port 22 SSH among themselves.

An Orabuntu-LXC HUB host must already be installed and running on EC2 before installing additional EC2 GRE hosts.

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or an Orabuntu-LXC "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 which will eliminate some of these steps, but it is not yet available so these manual steps still need to be done.

Note that in what follows below, an [an Orabuntu-LXC release](https://github.com/gstanden/orabuntu-lxc/archive/6.11.1-beta.zip) can be used instead of the master branch.  If using a release, substitute the name of the release for "orabuntu-lxc-master" in the instructions below.

#### Install an Orabuntu-LXC HUB host

First install an Orabuntu-LXC HUB host following [the instructions here](https://github.com/gstanden/orabuntu-lxc/wiki/Amazon-(AWS)-HUB-EC2-Host).

#### Connect to the new GRE EC2 host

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
### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:

* Orabuntu-LXC OpenvSwitch networks can be spanned across multiple EC2 LXC hosts
* Docker and LXC containers and all hosts and VMs are fully networked to each other.
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances
* The LXC containerized DNS/DHCP replication interval is user-settable
* The LXC containerized DNS/DHCP on any host provides DNS/DHCP for all hosts

#### Orabuntu-LXC fully-supported AMI types are listed below.

* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type (free-tier t2.micro)

This is supported as of [Orabuntu-LXC release 6.12.9-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases).  It is recommended to use the latest highest release.

#### AWS Knowledge Level Requirements

This installation requires only a very basic knowledge of how to launch an AWS EC2 instance from the console or CLI, and then how to connect to the AWS instance over ssh using a private key file.  No other advanced knowledge of AWS is required.

#### AWS System Requirements

The AWS EC2 instances that will belong to the Orabuntu-LXC federation of EC2 instances must be able to ping each other and must be able to pass traffic over port 22 SSH among themselves.  One way to achieve this is to create a VPC and install all EC2 instances in this VPC.

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

Note that in what follows below, [Orabuntu-LXC 6.12.9-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases) or higher version must be used for multi-host federations of a HUB EC2 host with one or more GRE SPOKE EC2 hosts.  It is recommended to use the latest highest release.

#### Connect to the EC2 host

```
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ ssh -i "gilkey1.pem" ubuntu@ec2-54-88-176-2.compute-1.amazonaws.com
The authenticity of host 'ec2-54-88-176-2.compute-1.amazonaws.com (54.88.176.2)' can't be established.
ECDSA key fingerprint is SHA256:og5Rw57VaUHatbGIOLhcffPrDvHNSb5rI5LhJV16nEM.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'ec2-54-88-176-2.compute-1.amazonaws.com,54.88.176.2' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ubuntu@ip-10-0-134-46:~$
```
#### Update Ubuntu EC2 instance
```
ubuntu@ip-10-0-134-46:~$ sudo apt-get -y update
Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe amd64 Packages [7,532 kB]        
Get:5 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]                                       
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe Translation-en [4,354 kB]                   
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse amd64 Packages [144 kB]                             
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse Translation-en [106 kB]                 
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages [1,033 kB]                   
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main Translation-en [402 kB]                
Get:11 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 Packages [764 kB]                 
Get:12 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe Translation-en [320 kB]           
Get:13 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse amd64 Packages [16.7 kB]             
Get:14 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse Translation-en [8,440 B]        
Get:15 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main amd64 Packages [7,280 B]                  
Get:16 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main Translation-en [4,456 B]
Get:17 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe amd64 Packages [8,064 B]
Get:18 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe Translation-en [4,328 B]
Get:19 http://security.ubuntu.com/ubuntu xenial-security/main amd64 Packages [748 kB]
Get:20 http://security.ubuntu.com/ubuntu xenial-security/main Translation-en [291 kB]
Get:21 http://security.ubuntu.com/ubuntu xenial-security/universe amd64 Packages [458 kB]
Get:22 http://security.ubuntu.com/ubuntu xenial-security/universe Translation-en [187 kB]
Get:23 http://security.ubuntu.com/ubuntu xenial-security/multiverse amd64 Packages [5,596 B]
Get:24 http://security.ubuntu.com/ubuntu xenial-security/multiverse Translation-en [2,676 B]
Fetched 16.7 MB in 3s (4,371 kB/s)                      
Reading package lists... Done
ubuntu@ip-10-0-134-46:~$ 
```
#### Upgrade Ubuntu EC2 instance
```
ubuntu@ip-10-0-134-46:~$ sudo apt-get -y upgrade
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Calculating upgrade... Done
The following packages have been kept back:
  linux-aws linux-headers-aws linux-image-aws
The following packages will be upgraded:
  apport bash bind9-host bsdutils btrfs-tools bzip2 cloud-init curl dh-python dnsutils dpkg friendly-recovery grub-legacy-ec2 libbind9-140 libblkid1 libbz2-1.0 libcurl3-gnutls libdns-export162 libdns162
  libexpat1 libfdisk1 libfreetype6 libglib2.0-0 libglib2.0-data libisc-export160 libisc160 libisccc140 libisccfg140 libldap-2.4-2 liblwres141 libmount1 libmspack0 libpam-systemd libpython3.5
  libpython3.5-minimal libpython3.5-stdlib libsmartcols1 libsystemd0 libudev1 libuuid1 mount patch psmisc python3-apport python3-problem-report python3-software-properties python3.5 python3.5-minimal snapd
  software-properties-common sosreport systemd systemd-sysv tzdata ubuntu-core-launcher ubuntu-minimal ubuntu-server ubuntu-standard udev util-linux uuid-runtime
61 upgraded, 0 newly installed, 0 to remove and 3 not upgraded.
Need to get 34.2 MB of archives.
After this operation, 1,067 kB of additional disk space will be used.
Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bash amd64 4.3-14ubuntu1.4 [583 kB]
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bsdutils amd64 1:2.27.1-6ubuntu3.8 [50.4 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 dpkg amd64 1.18.4ubuntu1.6 [2,085 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 util-linux amd64 2.27.1-6ubuntu3.8 [849 kB]
Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mount amd64 2.27.1-6ubuntu3.8 [121 kB]
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 systemd-sysv amd64 229-4ubuntu21.22 [11.5 kB]
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpam-systemd amd64 229-4ubuntu21.22 [115 kB]
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libsystemd0 amd64 229-4ubuntu21.22 [204 kB]
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 systemd amd64 229-4ubuntu21.22 [3,652 kB]
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 udev amd64 229-4ubuntu21.22 [994 kB]
Get:11 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libudev1 amd64 229-4ubuntu21.22 [53.9 kB]
Get:12 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libuuid1 amd64 2.27.1-6ubuntu3.8 [14.4 kB]
Get:13 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libblkid1 amd64 2.27.1-6ubuntu3.8 [107 kB]
Get:14 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libmount1 amd64 2.27.1-6ubuntu3.8 [114 kB]
Get:15 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libexpat1 amd64 2.1.0-7ubuntu0.16.04.5 [71.5 kB]
Get:16 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpython3.5 amd64 3.5.2-2ubuntu0~16.04.8 [1,360 kB]
Get:17 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python3.5 amd64 3.5.2-2ubuntu0~16.04.8 [165 kB]
Get:18 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpython3.5-stdlib amd64 3.5.2-2ubuntu0~16.04.8 [2,137 kB]
Get:19 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python3.5-minimal amd64 3.5.2-2ubuntu0~16.04.8 [1,598 kB]
Get:20 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpython3.5-minimal amd64 3.5.2-2ubuntu0~16.04.8 [525 kB]
Get:21 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bzip2 amd64 1.0.6-8ubuntu0.2 [32.5 kB]
Get:22 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libbz2-1.0 amd64 1.0.6-8ubuntu0.2 [30.7 kB]
Get:23 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libglib2.0-0 amd64 2.48.2-0ubuntu4.4 [1,120 kB]
Get:24 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 uuid-runtime amd64 2.27.1-6ubuntu3.8 [25.2 kB]
Get:25 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-core-launcher amd64 2.40 [1,562 B]
Get:26 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 snapd amd64 2.40 [13.1 MB]
Get:27 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libfdisk1 amd64 2.27.1-6ubuntu3.8 [139 kB]
Get:28 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libsmartcols1 amd64 2.27.1-6ubuntu3.8 [62.0 kB]
Get:29 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 tzdata all 2019b-0ubuntu0.16.04 [168 kB]
Get:30 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 dh-python all 2.20151103ubuntu1.2 [73.9 kB]
Get:31 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisc-export160 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [153 kB]
Get:32 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libdns-export162 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [665 kB]
Get:33 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-minimal amd64 1.361.4 [2,770 B]
Get:34 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 dnsutils amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [88.9 kB]
Get:35 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bind9-host amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [38.2 kB]
Get:36 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisc160 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [215 kB]
Get:37 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libdns162 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [882 kB]
Get:38 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisccc140 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [16.3 kB]
Get:39 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisccfg140 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [40.5 kB]
Get:40 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 liblwres141 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [34.1 kB]
Get:41 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libbind9-140 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [23.6 kB]
Get:42 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 friendly-recovery all 0.2.31ubuntu2.1 [9,732 B]
Get:43 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 curl amd64 7.47.0-1ubuntu2.14 [139 kB]
Get:44 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libldap-2.4-2 amd64 2.4.42+dfsg-2ubuntu3.7 [160 kB]
Get:45 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libcurl3-gnutls amd64 7.47.0-1ubuntu2.14 [184 kB]
Get:46 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libglib2.0-data all 2.48.2-0ubuntu4.4 [131 kB]
Get:47 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 psmisc amd64 22.21-2.1ubuntu0.1 [48.1 kB]
Get:48 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-standard amd64 1.361.4 [2,826 B]
Get:49 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python3-problem-report all 2.20.1-0ubuntu2.19 [9,916 B]
Get:50 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python3-apport all 2.20.1-0ubuntu2.19 [79.6 kB]
Get:51 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apport all 2.20.1-0ubuntu2.19 [121 kB]
Get:52 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 btrfs-tools amd64 4.4-1ubuntu1.1 [521 kB]
Get:53 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libfreetype6 amd64 2.6.1-0.1ubuntu2.4 [315 kB]
Get:54 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libmspack0 amd64 0.5-1ubuntu0.16.04.4 [37.4 kB]
Get:55 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 patch amd64 2.7.5-1ubuntu0.16.04.2 [90.8 kB]
Get:56 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 software-properties-common all 0.96.20.9 [9,452 B]
Get:57 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python3-software-properties all 0.96.20.9 [20.1 kB]
Get:58 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 sosreport amd64 3.6-1ubuntu0.16.04.3 [138 kB]
Get:59 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 grub-legacy-ec2 all 19.2-24-ge7881d5c-0ubuntu1~16.04.1 [27.5 kB]
Get:60 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-server amd64 1.361.4 [2,674 B]
Get:61 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 cloud-init all 19.2-24-ge7881d5c-0ubuntu1~16.04.1 [406 kB]
Fetched 34.2 MB in 0s (54.2 MB/s)
Extracting templates from packages: 100%
Preconfiguring packages ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../bash_4.3-14ubuntu1.4_amd64.deb ...
Unpacking bash (4.3-14ubuntu1.4) over (4.3-14ubuntu1.3) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for install-info (6.1.0.dfsg.1-5) ...
Setting up bash (4.3-14ubuntu1.4) ...
update-alternatives: using /usr/share/man/man7/bash-builtins.7.gz to provide /usr/share/man/man7/builtins.7.gz (builtins.7.gz) in auto mode
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../bsdutils_1%3a2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking bsdutils (1:2.27.1-6ubuntu3.8) over (1:2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up bsdutils (1:2.27.1-6ubuntu3.8) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../dpkg_1.18.4ubuntu1.6_amd64.deb ...
Unpacking dpkg (1.18.4ubuntu1.6) over (1.18.4ubuntu1.5) ...
Setting up dpkg (1.18.4ubuntu1.6) ...
Processing triggers for man-db (2.7.5-1) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../util-linux_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking util-linux (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Setting up util-linux (2.27.1-6ubuntu3.8) ...
Installing new version of config file /etc/cron.weekly/fstrim ...
Processing triggers for systemd (229-4ubuntu21.21) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../mount_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking mount (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up mount (2.27.1-6ubuntu3.8) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../systemd-sysv_229-4ubuntu21.22_amd64.deb ...
Unpacking systemd-sysv (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up systemd-sysv (229-4ubuntu21.22) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libpam-systemd_229-4ubuntu21.22_amd64.deb ...
Unpacking libpam-systemd:amd64 (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Preparing to unpack .../libsystemd0_229-4ubuntu21.22_amd64.deb ...
Unpacking libsystemd0:amd64 (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libsystemd0:amd64 (229-4ubuntu21.22) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../systemd_229-4ubuntu21.22_amd64.deb ...
Unpacking systemd (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for dbus (1.10.6-1ubuntu3.4) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Setting up systemd (229-4ubuntu21.22) ...
addgroup: The group `systemd-journal' already exists as a system group. Exiting.
[/usr/lib/tmpfiles.d/var.conf:14] Duplicate line for path "/var/log", ignoring.
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../udev_229-4ubuntu21.22_amd64.deb ...
Unpacking udev (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Preparing to unpack .../libudev1_229-4ubuntu21.22_amd64.deb ...
Unpacking libudev1:amd64 (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Processing triggers for systemd (229-4ubuntu21.22) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libudev1:amd64 (229-4ubuntu21.22) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libuuid1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libuuid1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libuuid1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libblkid1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libblkid1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libblkid1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libmount1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libmount1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libmount1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libexpat1_2.1.0-7ubuntu0.16.04.5_amd64.deb ...
Unpacking libexpat1:amd64 (2.1.0-7ubuntu0.16.04.5) over (2.1.0-7ubuntu0.16.04.4) ...
Preparing to unpack .../libpython3.5_3.5.2-2ubuntu0~16.04.8_amd64.deb ...
Unpacking libpython3.5:amd64 (3.5.2-2ubuntu0~16.04.8) over (3.5.2-2ubuntu0~16.04.5) ...
Preparing to unpack .../python3.5_3.5.2-2ubuntu0~16.04.8_amd64.deb ...
Unpacking python3.5 (3.5.2-2ubuntu0~16.04.8) over (3.5.2-2ubuntu0~16.04.5) ...
Preparing to unpack .../libpython3.5-stdlib_3.5.2-2ubuntu0~16.04.8_amd64.deb ...
Unpacking libpython3.5-stdlib:amd64 (3.5.2-2ubuntu0~16.04.8) over (3.5.2-2ubuntu0~16.04.5) ...
Preparing to unpack .../python3.5-minimal_3.5.2-2ubuntu0~16.04.8_amd64.deb ...
Unpacking python3.5-minimal (3.5.2-2ubuntu0~16.04.8) over (3.5.2-2ubuntu0~16.04.5) ...
Preparing to unpack .../libpython3.5-minimal_3.5.2-2ubuntu0~16.04.8_amd64.deb ...
Unpacking libpython3.5-minimal:amd64 (3.5.2-2ubuntu0~16.04.8) over (3.5.2-2ubuntu0~16.04.5) ...
Preparing to unpack .../bzip2_1.0.6-8ubuntu0.2_amd64.deb ...
Unpacking bzip2 (1.0.6-8ubuntu0.2) over (1.0.6-8ubuntu0.1) ...
Preparing to unpack .../libbz2-1.0_1.0.6-8ubuntu0.2_amd64.deb ...
Unpacking libbz2-1.0:amd64 (1.0.6-8ubuntu0.2) over (1.0.6-8ubuntu0.1) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up libbz2-1.0:amd64 (1.0.6-8ubuntu0.2) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libglib2.0-0_2.48.2-0ubuntu4.4_amd64.deb ...
Unpacking libglib2.0-0:amd64 (2.48.2-0ubuntu4.4) over (2.48.2-0ubuntu4.2) ...
Preparing to unpack .../uuid-runtime_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking uuid-runtime (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Preparing to unpack .../ubuntu-core-launcher_2.40_amd64.deb ...
Unpacking ubuntu-core-launcher (2.40) over (2.39.2ubuntu0.2) ...
Preparing to unpack .../archives/snapd_2.40_amd64.deb ...
Unpacking snapd (2.40) over (2.39.2ubuntu0.2) ...
Preparing to unpack .../libfdisk1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libfdisk1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for systemd (229-4ubuntu21.22) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Setting up libfdisk1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../libsmartcols1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libsmartcols1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libsmartcols1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 51363 files and directories currently installed.)
Preparing to unpack .../tzdata_2019b-0ubuntu0.16.04_all.deb ...
Unpacking tzdata (2019b-0ubuntu0.16.04) over (2019a-0ubuntu0.16.04) ...
Preparing to unpack .../dh-python_2.20151103ubuntu1.2_all.deb ...
Unpacking dh-python (2.20151103ubuntu1.2) over (2.20151103ubuntu1.1) ...
Preparing to unpack .../libisc-export160_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libisc-export160 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../libdns-export162_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libdns-export162 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../ubuntu-minimal_1.361.4_amd64.deb ...
Unpacking ubuntu-minimal (1.361.4) over (1.361.3) ...
Preparing to unpack .../dnsutils_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking dnsutils (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../bind9-host_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking bind9-host (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../libisc160_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libisc160:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../libdns162_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libdns162:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../libisccc140_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libisccc140:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../libisccfg140_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libisccfg140:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../liblwres141_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking liblwres141:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../libbind9-140_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking libbind9-140:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) over (1:9.10.3.dfsg.P4-8ubuntu1.14) ...
Preparing to unpack .../friendly-recovery_0.2.31ubuntu2.1_all.deb ...
Unpacking friendly-recovery (0.2.31ubuntu2.1) over (0.2.31ubuntu2) ...
Preparing to unpack .../curl_7.47.0-1ubuntu2.14_amd64.deb ...
Unpacking curl (7.47.0-1ubuntu2.14) over (7.47.0-1ubuntu2.13) ...
Preparing to unpack .../libldap-2.4-2_2.4.42+dfsg-2ubuntu3.7_amd64.deb ...
Unpacking libldap-2.4-2:amd64 (2.4.42+dfsg-2ubuntu3.7) over (2.4.42+dfsg-2ubuntu3.5) ...
Preparing to unpack .../libcurl3-gnutls_7.47.0-1ubuntu2.14_amd64.deb ...
Unpacking libcurl3-gnutls:amd64 (7.47.0-1ubuntu2.14) over (7.47.0-1ubuntu2.13) ...
Preparing to unpack .../libglib2.0-data_2.48.2-0ubuntu4.4_all.deb ...
Unpacking libglib2.0-data (2.48.2-0ubuntu4.4) over (2.48.2-0ubuntu4.2) ...
Preparing to unpack .../psmisc_22.21-2.1ubuntu0.1_amd64.deb ...
Unpacking psmisc (22.21-2.1ubuntu0.1) over (22.21-2.1build1) ...
Preparing to unpack .../ubuntu-standard_1.361.4_amd64.deb ...
Unpacking ubuntu-standard (1.361.4) over (1.361.3) ...
Preparing to unpack .../python3-problem-report_2.20.1-0ubuntu2.19_all.deb ...
Unpacking python3-problem-report (2.20.1-0ubuntu2.19) over (2.20.1-0ubuntu2.18) ...
Preparing to unpack .../python3-apport_2.20.1-0ubuntu2.19_all.deb ...
Unpacking python3-apport (2.20.1-0ubuntu2.19) over (2.20.1-0ubuntu2.18) ...
Preparing to unpack .../apport_2.20.1-0ubuntu2.19_all.deb ...
Unpacking apport (2.20.1-0ubuntu2.19) over (2.20.1-0ubuntu2.18) ...
Preparing to unpack .../btrfs-tools_4.4-1ubuntu1.1_amd64.deb ...
Unpacking btrfs-tools (4.4-1ubuntu1.1) over (4.4-1ubuntu1) ...
Preparing to unpack .../libfreetype6_2.6.1-0.1ubuntu2.4_amd64.deb ...
Unpacking libfreetype6:amd64 (2.6.1-0.1ubuntu2.4) over (2.6.1-0.1ubuntu2.3) ...
Preparing to unpack .../libmspack0_0.5-1ubuntu0.16.04.4_amd64.deb ...
Unpacking libmspack0:amd64 (0.5-1ubuntu0.16.04.4) over (0.5-1ubuntu0.16.04.3) ...
Preparing to unpack .../patch_2.7.5-1ubuntu0.16.04.2_amd64.deb ...
Unpacking patch (2.7.5-1ubuntu0.16.04.2) over (2.7.5-1ubuntu0.16.04.1) ...
Preparing to unpack .../software-properties-common_0.96.20.9_all.deb ...
Unpacking software-properties-common (0.96.20.9) over (0.96.20.8) ...
Preparing to unpack .../python3-software-properties_0.96.20.9_all.deb ...
Unpacking python3-software-properties (0.96.20.9) over (0.96.20.8) ...
Preparing to unpack .../sosreport_3.6-1ubuntu0.16.04.3_amd64.deb ...
Unpacking sosreport (3.6-1ubuntu0.16.04.3) over (3.6-1ubuntu0.16.04.2) ...
Preparing to unpack .../grub-legacy-ec2_19.2-24-ge7881d5c-0ubuntu1~16.04.1_all.deb ...
Leaving 'diversion of /usr/sbin/grub-set-default to /usr/sbin/grub-set-default.real by grub-legacy-ec2'
Unpacking grub-legacy-ec2 (19.2-24-ge7881d5c-0ubuntu1~16.04.1) over (19.1-1-gbaa47854-0ubuntu1~16.04.1) ...
Preparing to unpack .../ubuntu-server_1.361.4_amd64.deb ...
Unpacking ubuntu-server (1.361.4) over (1.361.3) ...
Preparing to unpack .../cloud-init_19.2-24-ge7881d5c-0ubuntu1~16.04.1_all.deb ...
Unpacking cloud-init (19.2-24-ge7881d5c-0ubuntu1~16.04.1) over (19.1-1-gbaa47854-0ubuntu1~16.04.1) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Processing triggers for systemd (229-4ubuntu21.22) ...
Setting up libpam-systemd:amd64 (229-4ubuntu21.22) ...
Setting up udev (229-4ubuntu21.22) ...
addgroup: The group `input' already exists as a system group. Exiting.
update-initramfs: deferring update (trigger activated)
Setting up libexpat1:amd64 (2.1.0-7ubuntu0.16.04.5) ...
Setting up libpython3.5-minimal:amd64 (3.5.2-2ubuntu0~16.04.8) ...
Setting up libpython3.5-stdlib:amd64 (3.5.2-2ubuntu0~16.04.8) ...
Setting up libpython3.5:amd64 (3.5.2-2ubuntu0~16.04.8) ...
Setting up python3.5-minimal (3.5.2-2ubuntu0~16.04.8) ...
Setting up python3.5 (3.5.2-2ubuntu0~16.04.8) ...
Setting up bzip2 (1.0.6-8ubuntu0.2) ...
Setting up libglib2.0-0:amd64 (2.48.2-0ubuntu4.4) ...
No schema files found: doing nothing.
Setting up uuid-runtime (2.27.1-6ubuntu3.8) ...
Setting up snapd (2.40) ...
Installing new version of config file /etc/apparmor.d/usr.lib.snapd.snap-confine.real ...
md5sum: /etc/apparmor.d/usr.lib.snapd.snap-confine: No such file or directory
snapd.failure.service is a disabled or a static unit, not starting it.
snapd.snap-repair.service is a disabled or a static unit, not starting it.
Setting up ubuntu-core-launcher (2.40) ...
Setting up tzdata (2019b-0ubuntu0.16.04) ...

Current default time zone: 'Etc/UTC'
Local time is now:      Fri Sep 20 13:03:51 UTC 2019.
Universal Time is now:  Fri Sep 20 13:03:51 UTC 2019.
Run 'dpkg-reconfigure tzdata' if you wish to change it.

Setting up dh-python (2.20151103ubuntu1.2) ...
Setting up libisc-export160 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up libdns-export162 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up ubuntu-minimal (1.361.4) ...
Setting up libisc160:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up libdns162:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up libisccc140:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up libisccfg140:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up libbind9-140:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up liblwres141:amd64 (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up bind9-host (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up dnsutils (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up friendly-recovery (0.2.31ubuntu2.1) ...
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-4.4.0-1087-aws
Found initrd image: /boot/initrd.img-4.4.0-1087-aws
done
Setting up libldap-2.4-2:amd64 (2.4.42+dfsg-2ubuntu3.7) ...
Setting up libcurl3-gnutls:amd64 (7.47.0-1ubuntu2.14) ...
Setting up curl (7.47.0-1ubuntu2.14) ...
Setting up libglib2.0-data (2.48.2-0ubuntu4.4) ...
Setting up psmisc (22.21-2.1ubuntu0.1) ...
Setting up ubuntu-standard (1.361.4) ...
Setting up python3-problem-report (2.20.1-0ubuntu2.19) ...
Setting up python3-apport (2.20.1-0ubuntu2.19) ...
Setting up apport (2.20.1-0ubuntu2.19) ...
Setting up btrfs-tools (4.4-1ubuntu1.1) ...
update-initramfs: deferring update (trigger activated)
Setting up libfreetype6:amd64 (2.6.1-0.1ubuntu2.4) ...
Setting up libmspack0:amd64 (0.5-1ubuntu0.16.04.4) ...
Setting up patch (2.7.5-1ubuntu0.16.04.2) ...
Setting up python3-software-properties (0.96.20.9) ...
Setting up software-properties-common (0.96.20.9) ...
Setting up sosreport (3.6-1ubuntu0.16.04.3) ...
Setting up grub-legacy-ec2 (19.2-24-ge7881d5c-0ubuntu1~16.04.1) ...
Searching for GRUB installation directory ... found: /boot/grub
Searching for default file ... found: /boot/grub/default
Testing for an existing GRUB menu.lst file ... found: /boot/grub/menu.lst
Searching for splash image ... none found, skipping ...
Found kernel: /boot/vmlinuz-4.4.0-1087-aws
Found kernel: /boot/vmlinuz-4.4.0-1087-aws
Updating /boot/grub/menu.lst ... done

Setting up ubuntu-server (1.361.4) ...
Setting up cloud-init (19.2-24-ge7881d5c-0ubuntu1~16.04.1) ...
Installing new version of config file /etc/cloud/templates/ntp.conf.debian.tmpl ...
Leaving 'diversion of /etc/init/ureadahead.conf to /etc/init/ureadahead.conf.disabled by cloud-init'
Processing triggers for dbus (1.10.6-1ubuntu3.4) ...
Processing triggers for initramfs-tools (0.122ubuntu8.14) ...
update-initramfs: Generating /boot/initrd.img-4.4.0-1087-aws
W: mdadm: /etc/mdadm/mdadm.conf defines no arrays.
Processing triggers for libc-bin (2.23-0ubuntu11) ...
ubuntu@ip-10-0-134-46:~$ 
```
#### Install packages
```
ubuntu@ip-10-0-134-46:~$ sudo apt-get -y install wget unzip net-tools bind9utils
Reading package lists... Done
Building dependency tree       
Reading state information... Done
net-tools is already the newest version (1.60-26ubuntu1).
wget is already the newest version (1.17.1-1ubuntu1.5).
The following additional packages will be installed:
  libpython-stdlib libpython2.7-minimal libpython2.7-stdlib python python-minimal python2.7 python2.7-minimal
Suggested packages:
  python-doc python-tk python2.7-doc binutils binfmt-support zip
The following NEW packages will be installed:
  bind9utils libpython-stdlib libpython2.7-minimal libpython2.7-stdlib python python-minimal python2.7 python2.7-minimal unzip
0 upgraded, 9 newly installed, 0 to remove and 3 not upgraded.
Need to get 4,241 kB of archives.
After this operation, 18.3 MB of additional disk space will be used.
Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpython2.7-minimal amd64 2.7.12-1ubuntu0~16.04.8 [339 kB]
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python2.7-minimal amd64 2.7.12-1ubuntu0~16.04.8 [1,261 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python-minimal amd64 2.7.12-1~16.04 [28.1 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpython2.7-stdlib amd64 2.7.12-1ubuntu0~16.04.8 [1,885 kB]
Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python2.7 amd64 2.7.12-1ubuntu0~16.04.8 [224 kB]
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpython-stdlib amd64 2.7.12-1~16.04 [7,768 B]
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python amd64 2.7.12-1~16.04 [137 kB]
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bind9utils amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [201 kB]
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/main amd64 unzip amd64 6.0-20ubuntu1 [158 kB]
Fetched 4,241 kB in 0s (35.7 MB/s)
Selecting previously unselected package libpython2.7-minimal:amd64.
(Reading database ... 51364 files and directories currently installed.)
Preparing to unpack .../libpython2.7-minimal_2.7.12-1ubuntu0~16.04.8_amd64.deb ...
Unpacking libpython2.7-minimal:amd64 (2.7.12-1ubuntu0~16.04.8) ...
Selecting previously unselected package python2.7-minimal.
Preparing to unpack .../python2.7-minimal_2.7.12-1ubuntu0~16.04.8_amd64.deb ...
Unpacking python2.7-minimal (2.7.12-1ubuntu0~16.04.8) ...
Selecting previously unselected package python-minimal.
Preparing to unpack .../python-minimal_2.7.12-1~16.04_amd64.deb ...
Unpacking python-minimal (2.7.12-1~16.04) ...
Selecting previously unselected package libpython2.7-stdlib:amd64.
Preparing to unpack .../libpython2.7-stdlib_2.7.12-1ubuntu0~16.04.8_amd64.deb ...
Unpacking libpython2.7-stdlib:amd64 (2.7.12-1ubuntu0~16.04.8) ...
Selecting previously unselected package python2.7.
Preparing to unpack .../python2.7_2.7.12-1ubuntu0~16.04.8_amd64.deb ...
Unpacking python2.7 (2.7.12-1ubuntu0~16.04.8) ...
Selecting previously unselected package libpython-stdlib:amd64.
Preparing to unpack .../libpython-stdlib_2.7.12-1~16.04_amd64.deb ...
Unpacking libpython-stdlib:amd64 (2.7.12-1~16.04) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Setting up libpython2.7-minimal:amd64 (2.7.12-1ubuntu0~16.04.8) ...
Setting up python2.7-minimal (2.7.12-1ubuntu0~16.04.8) ...
Linking and byte-compiling packages for runtime python2.7...
Setting up python-minimal (2.7.12-1~16.04) ...
Selecting previously unselected package python.
(Reading database ... 52110 files and directories currently installed.)
Preparing to unpack .../python_2.7.12-1~16.04_amd64.deb ...
Unpacking python (2.7.12-1~16.04) ...
Selecting previously unselected package bind9utils.
Preparing to unpack .../bind9utils_1%3a9.10.3.dfsg.P4-8ubuntu1.15_amd64.deb ...
Unpacking bind9utils (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Selecting previously unselected package unzip.
Preparing to unpack .../unzip_6.0-20ubuntu1_amd64.deb ...
Unpacking unzip (6.0-20ubuntu1) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Setting up libpython2.7-stdlib:amd64 (2.7.12-1ubuntu0~16.04.8) ...
Setting up python2.7 (2.7.12-1ubuntu0~16.04.8) ...
Setting up libpython-stdlib:amd64 (2.7.12-1~16.04) ...
Setting up python (2.7.12-1~16.04) ...
Setting up bind9utils (1:9.10.3.dfsg.P4-8ubuntu1.15) ...
Setting up unzip (6.0-20ubuntu1) ...
ubuntu@ip-10-0-134-46:~$ 
```
#### Download Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-134-46:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
--2019-09-20 13:34:54--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
Resolving github.com (github.com)... 192.30.253.113
Connecting to github.com (github.com)|192.30.253.113|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta [following]
--2019-09-20 13:34:54--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.114.10
Connecting to codeload.github.com (codeload.github.com)|140.82.114.10|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.9-beta.zip’

6.12.9-beta.zip                                          [ <=>                                                                                                                  ] 665.01K  --.-KB/s    in 0.1s    

2019-09-20 13:34:54 (5.94 MB/s) - ‘6.12.9-beta.zip’ saved [680967]

ubuntu@ip-10-0-134-46:~$
```
#### Unzip Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-134-46:~$ unzip 6.12.9-beta.zip 
Archive:  6.12.9-beta.zip
6ad3d116aa3ff49d63c7947cc5b55323fdc29d95
   creating: orabuntu-lxc-6.12.9-beta/
  inflating: orabuntu-lxc-6.12.9-beta/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/README.md  
  inflating: orabuntu-lxc-6.12.9-beta/_config.yml  
   creating: orabuntu-lxc-6.12.9-beta/anylinux/
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.9-beta/description  
   creating: orabuntu-lxc-6.12.9-beta/linuxsan/
   creating: orabuntu-lxc-6.12.9-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.9-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.9-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.9-beta/products/
   creating: orabuntu-lxc-6.12.9-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.9-beta/uekulele/
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-5.sh  
ubuntu@ip-10-0-134-46:~$  
```
#### Create Orabuntu-LXC User
```
ubuntu@ip-10-0-134-46:~$ cd orabuntu-lxc-6.12.9-beta/orabuntu/
ubuntu@ip-10-0-134-46:~/orabuntu-lxc-6.12.9-beta/orabuntu$ ./orabuntu-services-0.sh
ubuntu@ip-10-0-134-46:~/orabuntu-lxc-6.12.9-beta/orabuntu$
```
#### Verify Orabuntu-LXC User
```
ubuntu@ip-10-0-134-46:~$ cd orabuntu-lxc-6.12.9-beta/orabuntu/
ubuntu@ip-10-0-134-46:~/orabuntu-lxc-6.12.9-beta/orabuntu$ id orabuntu
uid=1001(orabuntu) gid=1001(orabuntu) groups=1001(orabuntu),27(sudo)
ubuntu@ip-10-0-134-46:~/orabuntu-lxc-6.12.9-beta/orabuntu$
```
#### Reboot Ubuntu EC2 Instance
```
ubuntu@ip-10-0-134-46:~/orabuntu-lxc-6.12.8-beta/orabuntu$ sudo reboot
Connection to ec2-54-88-176-2.compute-1.amazonaws.com closed by remote host.
Connection to ec2-54-88-176-2.compute-1.amazonaws.com closed.
ubuntu@ubuntu-ThinkPad-P72:~/Keys$  
```
#### Login Ubuntu EC2 Instance
```
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ ssh -i "gilkey1.pem" ubuntu@ec2-54-88-176-2.compute-1.amazonaws.com
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

7 packages can be updated.
7 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Fri Sep 20 13:01:47 2019 from 172.58.139.100
ubuntu@ip-10-0-134-46:~$
```
#### Delete Orabuntu-LXC Git Archive
```
Last login: Fri Sep 20 13:01:47 2019 from 172.58.139.100
ubuntu@ip-10-0-134-46:~$ ls -lrt
total 672
-rw-rw-r-- 1 ubuntu ubuntu 680828 Sep 20 13:07 6.12.8-beta.zip
drwxrwxr-x 8 ubuntu ubuntu   4096 Sep 20 13:09 orabuntu-lxc-6.12.8-beta
ubuntu@ip-10-0-134-46:~$ rm -rf *
ubuntu@ip-10-0-134-46:~$ ls -lrt
total 0
ubuntu@ip-10-0-134-46:~$
```
#### Connect to orabuntu user
```
ubuntu@ip-10-0-134-46:~$ su - orabuntu
Password: 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-134-46:~$ cd Downloads/
orabuntu@ip-10-0-134-46:~/Downloads$
```
#### Download Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-134-46:~/Downloads$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
--2019-09-20 13:41:13--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
Resolving github.com (github.com)... 192.30.253.112
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta [following]
--2019-09-20 13:41:13--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.114.9
Connecting to codeload.github.com (codeload.github.com)|140.82.114.9|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.9-beta.zip’

6.12.9-beta.zip                                          [ <=>                                                                                                                  ] 665.01K  --.-KB/s    in 0.03s   

2019-09-20 13:41:14 (19.5 MB/s) - ‘6.12.9-beta.zip’ saved [680967]

orabuntu@ip-10-0-134-46:~/Downloads$
```
#### Unzip Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-134-46:~/Downloads$ unzip 6.12.9-beta.zip 
Archive:  6.12.9-beta.zip
6ad3d116aa3ff49d63c7947cc5b55323fdc29d95
   creating: orabuntu-lxc-6.12.9-beta/
  inflating: orabuntu-lxc-6.12.9-beta/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/README.md  
  inflating: orabuntu-lxc-6.12.9-beta/_config.yml  
   creating: orabuntu-lxc-6.12.9-beta/anylinux/
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.9-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.9-beta/description  
   creating: orabuntu-lxc-6.12.9-beta/linuxsan/
   creating: orabuntu-lxc-6.12.9-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.9-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.9-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.9-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.9-beta/products/
   creating: orabuntu-lxc-6.12.9-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.9-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.9-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.9-beta/uekulele/
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.9-beta/uekulele/uekulele-services-5.sh  
orabuntu@ip-10-0-134-46:~/Downloads$ 
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-134-46:~/Downloads$ cd orabuntu-lxc-6.12.9-beta/anylinux/
orabuntu@ip-10-0-134-46:~/Downloads/orabuntu-lxc-6.12.9-beta/anylinux$
```
#### Install Orabuntu-LXC HUB host

The Orabuntu-LXC HUB host is the first install in any Orabuntu-LXC deployment. 
```
orabuntu@ip-10-0-134-46:~/Downloads/orabuntu-lxc-6.12.9-beta/anylinux$ ./anylinux-services.HUB.HOST.sh new

type in the orabuntu sudo password if prompted (by default password is "orabuntu").

==============================================
Script: anylinux-services.HUB.HOST.sh         
==============================================

[sudo] password for orabuntu:
```
The Orabuntu-LXC installer runs a fully automated install.

#### Add Additional EC2 Hosts to Orabuntu-LXC Federation

Now the an Orabuntu-LXC HUB host is active, additional Orabuntu-LXC EC2 GRE hosts can be added [using these instructions.](https://github.com/gstanden/orabuntu-lxc/wiki/Amazon-(AWS)-GRE-EC2-Host)
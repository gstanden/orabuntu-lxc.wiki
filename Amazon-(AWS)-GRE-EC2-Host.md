### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:

* Orabuntu-LXC OpenvSwitch networks can be spanned across multiple EC2 LXC hosts
* Docker and LXC containers and all hosts and VMs are fully networked to each other.
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances
* The LXC containerized DNS/DHCP replication interval is user-settable
* The LXC containerized DNS/DHCP on any host provides DNS/DHCP for all hosts

#### Orabuntu-LXC fully-supported AMI types are listed below.

* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type (free-tier t2.micro)

This is supported as of [Orabuntu-LXC release 6.12.9-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases).

#### AWS Knowledge Level Requirements

This installation requires only a very basic knowledge of how to launch an AWS EC2 instance from the console or CLI, and then how to connect to the AWS instance over ssh using a private key file.  No other advanced knowledge of AWS is required.

#### AWS System Requirements

The AWS EC2 instances that will belong to the Orabuntu-LXC federation of EC2 instances must be able to ping each other and must be able to pass traffic over port 22 SSH among themselves.  One way to achieve this is to create a VPC and install all EC2 instances in this VPC.

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

Note that in what follows below, [Orabuntu-LXC 6.12.9-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases) or higher version must be used for multi-host federations of a HUB EC2 host with one or more GRE SPOKE EC2 hosts.

#### Connect to the EC2 host

```
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ ssh -i "gilkey1.pem" ubuntu@ec2-54-167-198-6.compute-1.amazonaws.com
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

38 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


*** System restart required ***
Last login: Sat Sep 21 07:49:03 2019 from 172.58.139.100
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ubuntu@ip-10-0-134-214:~$
```
#### Update Ubuntu EC2 instance
```
ubuntu@ip-10-0-134-214:~$ sudo apt-get -y update
Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]
Get:4 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]
Fetched 325 kB in 0s (1,109 kB/s)                            
Reading package lists... Done
ubuntu@ip-10-0-134-214:~$  
```
#### Upgrade Ubuntu EC2 instance
```
ubuntu@ip-10-0-134-214:~$ sudo apt-get -y upgrade
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Calculating upgrade... Done
The following packages will be upgraded:
  bind9-host bsdutils btrfs-tools cloud-init dnsutils dpkg friendly-recovery grub-legacy-ec2 libbind9-140 libblkid1 libdns-export162 libdns162 libfdisk1 libisc-export160 libisc160 libisccc140 libisccfg140
  libldap-2.4-2 liblwres141 libmount1 libpam-systemd libsmartcols1 libsystemd0 libudev1 libuuid1 mount psmisc python3-software-properties snapd software-properties-common sosreport systemd systemd-sysv
  ubuntu-core-launcher ubuntu-minimal ubuntu-server ubuntu-standard udev util-linux uuid-runtime
40 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
Need to get 25.2 MB of archives.
After this operation, 1,066 kB of additional disk space will be used.
Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bsdutils amd64 1:2.27.1-6ubuntu3.8 [50.4 kB]
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 dpkg amd64 1.18.4ubuntu1.6 [2,085 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 util-linux amd64 2.27.1-6ubuntu3.8 [849 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mount amd64 2.27.1-6ubuntu3.8 [121 kB]
Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 systemd-sysv amd64 229-4ubuntu21.22 [11.5 kB]
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpam-systemd amd64 229-4ubuntu21.22 [115 kB]
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libsystemd0 amd64 229-4ubuntu21.22 [204 kB]
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 systemd amd64 229-4ubuntu21.22 [3,652 kB]
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 udev amd64 229-4ubuntu21.22 [994 kB]
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libudev1 amd64 229-4ubuntu21.22 [53.9 kB]
Get:11 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libuuid1 amd64 2.27.1-6ubuntu3.8 [14.4 kB]
Get:12 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libblkid1 amd64 2.27.1-6ubuntu3.8 [107 kB]
Get:13 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libmount1 amd64 2.27.1-6ubuntu3.8 [114 kB]
Get:14 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 uuid-runtime amd64 2.27.1-6ubuntu3.8 [25.2 kB]
Get:15 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-core-launcher amd64 2.40 [1,562 B]
Get:16 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 snapd amd64 2.40 [13.1 MB]
Get:17 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libfdisk1 amd64 2.27.1-6ubuntu3.8 [139 kB]
Get:18 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libsmartcols1 amd64 2.27.1-6ubuntu3.8 [62.0 kB]
Get:19 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisc-export160 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [153 kB]
Get:20 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libdns-export162 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [665 kB]
Get:21 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-minimal amd64 1.361.4 [2,770 B]
Get:22 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 dnsutils amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [88.9 kB]
Get:23 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 bind9-host amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [38.2 kB]
Get:24 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisc160 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [215 kB]
Get:25 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libdns162 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [882 kB]
Get:26 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisccc140 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [16.3 kB]
Get:27 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libisccfg140 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [40.5 kB]
Get:28 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 liblwres141 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [34.1 kB]
Get:29 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libbind9-140 amd64 1:9.10.3.dfsg.P4-8ubuntu1.15 [23.6 kB]
Get:30 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 friendly-recovery all 0.2.31ubuntu2.1 [9,732 B]
Get:31 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libldap-2.4-2 amd64 2.4.42+dfsg-2ubuntu3.7 [160 kB]
Get:32 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 psmisc amd64 22.21-2.1ubuntu0.1 [48.1 kB]
Get:33 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-standard amd64 1.361.4 [2,826 B]
Get:34 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 btrfs-tools amd64 4.4-1ubuntu1.1 [521 kB]
Get:35 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 software-properties-common all 0.96.20.9 [9,452 B]
Get:36 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 python3-software-properties all 0.96.20.9 [20.1 kB]
Get:37 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 sosreport amd64 3.6-1ubuntu0.16.04.3 [138 kB]
Get:38 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 grub-legacy-ec2 all 19.2-24-ge7881d5c-0ubuntu1~16.04.1 [27.5 kB]
Get:39 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-server amd64 1.361.4 [2,674 B]
Get:40 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 cloud-init all 19.2-24-ge7881d5c-0ubuntu1~16.04.1 [406 kB]
Fetched 25.2 MB in 0s (44.8 MB/s)
Extracting templates from packages: 100%
Preconfiguring packages ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../bsdutils_1%3a2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking bsdutils (1:2.27.1-6ubuntu3.8) over (1:2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up bsdutils (1:2.27.1-6ubuntu3.8) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../dpkg_1.18.4ubuntu1.6_amd64.deb ...
Unpacking dpkg (1.18.4ubuntu1.6) over (1.18.4ubuntu1.5) ...
Setting up dpkg (1.18.4ubuntu1.6) ...
Processing triggers for man-db (2.7.5-1) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../util-linux_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking util-linux (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Setting up util-linux (2.27.1-6ubuntu3.8) ...
Installing new version of config file /etc/cron.weekly/fstrim ...
Processing triggers for systemd (229-4ubuntu21.21) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../mount_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking mount (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up mount (2.27.1-6ubuntu3.8) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../systemd-sysv_229-4ubuntu21.22_amd64.deb ...
Unpacking systemd-sysv (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up systemd-sysv (229-4ubuntu21.22) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../libpam-systemd_229-4ubuntu21.22_amd64.deb ...
Unpacking libpam-systemd:amd64 (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Preparing to unpack .../libsystemd0_229-4ubuntu21.22_amd64.deb ...
Unpacking libsystemd0:amd64 (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libsystemd0:amd64 (229-4ubuntu21.22) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../systemd_229-4ubuntu21.22_amd64.deb ...
Unpacking systemd (229-4ubuntu21.22) over (229-4ubuntu21.21) ...
Processing triggers for dbus (1.10.6-1ubuntu3.4) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Setting up systemd (229-4ubuntu21.22) ...
addgroup: The group `systemd-journal' already exists as a system group. Exiting.
[/usr/lib/tmpfiles.d/var.conf:14] Duplicate line for path "/var/log", ignoring.
(Reading database ... 76518 files and directories currently installed.)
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
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../libuuid1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libuuid1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libuuid1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../libblkid1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libblkid1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libblkid1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../libmount1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libmount1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libmount1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../uuid-runtime_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking uuid-runtime (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Preparing to unpack .../ubuntu-core-launcher_2.40_amd64.deb ...
Unpacking ubuntu-core-launcher (2.40) over (2.39.2ubuntu0.2) ...
Preparing to unpack .../archives/snapd_2.40_amd64.deb ...
Unpacking snapd (2.40) over (2.39.2ubuntu0.2) ...
Preparing to unpack .../libfdisk1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libfdisk1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for systemd (229-4ubuntu21.22) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Processing triggers for mime-support (3.59ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libfdisk1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 76518 files and directories currently installed.)
Preparing to unpack .../libsmartcols1_2.27.1-6ubuntu3.8_amd64.deb ...
Unpacking libsmartcols1:amd64 (2.27.1-6ubuntu3.8) over (2.27.1-6ubuntu3.7) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Setting up libsmartcols1:amd64 (2.27.1-6ubuntu3.8) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
(Reading database ... 76518 files and directories currently installed.)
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
Preparing to unpack .../libldap-2.4-2_2.4.42+dfsg-2ubuntu3.7_amd64.deb ...
Unpacking libldap-2.4-2:amd64 (2.4.42+dfsg-2ubuntu3.7) over (2.4.42+dfsg-2ubuntu3.6) ...
Preparing to unpack .../psmisc_22.21-2.1ubuntu0.1_amd64.deb ...
Unpacking psmisc (22.21-2.1ubuntu0.1) over (22.21-2.1build1) ...
Preparing to unpack .../ubuntu-standard_1.361.4_amd64.deb ...
Unpacking ubuntu-standard (1.361.4) over (1.361.3) ...
Preparing to unpack .../btrfs-tools_4.4-1ubuntu1.1_amd64.deb ...
Unpacking btrfs-tools (4.4-1ubuntu1.1) over (4.4-1ubuntu1) ...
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
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for ureadahead (0.100.0-19.1) ...
Processing triggers for dbus (1.10.6-1ubuntu3.4) ...
Setting up libpam-systemd:amd64 (229-4ubuntu21.22) ...
Setting up udev (229-4ubuntu21.22) ...
addgroup: The group `input' already exists as a system group. Exiting.
update-initramfs: deferring update (trigger activated)
Setting up uuid-runtime (2.27.1-6ubuntu3.8) ...
Setting up snapd (2.40) ...
Installing new version of config file /etc/apparmor.d/usr.lib.snapd.snap-confine.real ...
md5sum: /etc/apparmor.d/usr.lib.snapd.snap-confine: No such file or directory
snapd.failure.service is a disabled or a static unit, not starting it.
snapd.snap-repair.service is a disabled or a static unit, not starting it.
Setting up ubuntu-core-launcher (2.40) ...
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
Found linux image: /boot/vmlinuz-4.4.0-1094-aws
Found initrd image: /boot/initrd.img-4.4.0-1094-aws
Found linux image: /boot/vmlinuz-4.4.0-1087-aws
Found initrd image: /boot/initrd.img-4.4.0-1087-aws
done
Setting up libldap-2.4-2:amd64 (2.4.42+dfsg-2ubuntu3.7) ...
Setting up psmisc (22.21-2.1ubuntu0.1) ...
Setting up ubuntu-standard (1.361.4) ...
Setting up btrfs-tools (4.4-1ubuntu1.1) ...
update-initramfs: deferring update (trigger activated)
Setting up python3-software-properties (0.96.20.9) ...
Setting up software-properties-common (0.96.20.9) ...
Setting up sosreport (3.6-1ubuntu0.16.04.3) ...
Setting up grub-legacy-ec2 (19.2-24-ge7881d5c-0ubuntu1~16.04.1) ...
Searching for GRUB installation directory ... found: /boot/grub
Searching for default file ... found: /boot/grub/default
Testing for an existing GRUB menu.lst file ... found: /boot/grub/menu.lst
Searching for splash image ... none found, skipping ...
Found kernel: /boot/vmlinuz-4.4.0-1094-aws
Found kernel: /boot/vmlinuz-4.4.0-1087-aws
Found kernel: /boot/vmlinuz-4.4.0-1094-aws
Found kernel: /boot/vmlinuz-4.4.0-1087-aws
Updating /boot/grub/menu.lst ... done

Setting up ubuntu-server (1.361.4) ...
Setting up cloud-init (19.2-24-ge7881d5c-0ubuntu1~16.04.1) ...
Installing new version of config file /etc/cloud/templates/ntp.conf.debian.tmpl ...
Leaving 'diversion of /etc/init/ureadahead.conf to /etc/init/ureadahead.conf.disabled by cloud-init'
Processing triggers for initramfs-tools (0.122ubuntu8.14) ...
update-initramfs: Generating /boot/initrd.img-4.4.0-1094-aws
W: mdadm: /etc/mdadm/mdadm.conf defines no arrays.
Processing triggers for libc-bin (2.23-0ubuntu11) ...
ubuntu@ip-10-0-134-214:~$
```
#### Install packages
```
ubuntu@ip-10-0-134-214:~$ sudo apt-get -y install wget unzip net-tools bind9utils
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
0 upgraded, 9 newly installed, 0 to remove and 0 not upgraded.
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
Fetched 4,241 kB in 0s (41.9 MB/s)
Selecting previously unselected package libpython2.7-minimal:amd64.
(Reading database ... 76519 files and directories currently installed.)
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
(Reading database ... 77265 files and directories currently installed.)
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
ubuntu@ip-10-0-134-214:~$
```
#### Download Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-134-214:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
--2019-09-21 07:54:30--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
Resolving github.com (github.com)... 192.30.253.112
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta [following]
--2019-09-21 07:54:30--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.114.9
Connecting to codeload.github.com (codeload.github.com)|140.82.114.9|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.9-beta.zip’

6.12.9-beta.zip                                          [ <=>                                                                                                                  ] 665.01K  --.-KB/s    in 0.1s    

2019-09-21 07:54:30 (5.63 MB/s) - ‘6.12.9-beta.zip’ saved [680967]

ubuntu@ip-10-0-134-214:~$
```
#### Unzip Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-134-214:~$ unzip 6.12.9-beta.zip 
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
ubuntu@ip-10-0-134-214:~$  
```
#### Create Orabuntu-LXC User
```
ubuntu@ip-10-0-134-214:~$ cd orabuntu-lxc-6.12.9-beta/orabuntu/
ubuntu@ip-10-0-134-214:~/orabuntu-lxc-6.12.9-beta/orabuntu$ ./orabuntu-services-0.sh
ubuntu@ip-10-0-134-214:~/orabuntu-lxc-6.12.9-beta/orabuntu$
```
#### Verify Orabuntu-LXC User
```
ubuntu@ip-10-0-134-214:~/orabuntu-lxc-6.12.9-beta/orabuntu$ id orabuntu
uid=1001(orabuntu) gid=1001(orabuntu) groups=1001(orabuntu),27(sudo)
ubuntu@ip-10-0-134-214:~/orabuntu-lxc-6.12.9-beta/orabuntu$
```
#### Reboot Ubuntu EC2 Instance
```
ubuntu@ip-10-0-134-214:~/orabuntu-lxc-6.12.9-beta/orabuntu$ Connection to ec2-54-167-198-6.compute-1.amazonaws.com closed by remote host.
Connection to ec2-54-167-198-6.compute-1.amazonaws.com closed.
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ 
```
#### Login Ubuntu EC2 Instance
```
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ ssh -i "gilkey1.pem" ubuntu@ec2-54-167-198-6.compute-1.amazonaws.com
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1094-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sat Sep 21 07:51:19 2019 from 172.58.139.100
ubuntu@ip-10-0-134-214:~$
```
#### Delete Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-134-214:~$ ls -lrt
total 672
-rw-rw-r-- 1 ubuntu ubuntu 680967 Sep 21 07:54 6.12.9-beta.zip
drwxrwxr-x 8 ubuntu ubuntu   4096 Sep 21 07:55 orabuntu-lxc-6.12.9-beta
ubuntu@ip-10-0-134-214:~$ rm -rf *
ubuntu@ip-10-0-134-214:~$ ls -lrt
total 0
ubuntu@ip-10-0-134-214:~$
```
#### Connect to orabuntu user
```
ubuntu@ip-10-0-134-214:~$ su - orabuntu
Password: (default password is "orabuntu")
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-134-214:~$ cd Downloads
orabuntu@ip-10-0-134-214:~/Downloads$ 
```
#### Download Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-134-214:~/Downloads$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
--2019-09-21 07:59:34--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.9-beta.zip
Resolving github.com (github.com)... 140.82.113.4
Connecting to github.com (github.com)|140.82.113.4|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta [following]
--2019-09-21 07:59:34--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.9-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.114.9
Connecting to codeload.github.com (codeload.github.com)|140.82.114.9|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.9-beta.zip’

6.12.9-beta.zip                                          [ <=>                                                                                                                  ] 665.01K  --.-KB/s    in 0.03s   

2019-09-21 07:59:34 (21.0 MB/s) - ‘6.12.9-beta.zip’ saved [680967]

orabuntu@ip-10-0-134-214:~/Downloads$
```
#### Unzip Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-134-214:~/Downloads$ unzip 6.12.9-beta.zip 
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
orabuntu@ip-10-0-134-214:~/Downloads$  
```
#### Create Orabuntu User RSA key
```
Be sure to connect as the "orabuntu" linux user before doing this step.

orabuntu@ip-10-0-134-214:~$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/orabuntu/.ssh/id_rsa): 
Created directory '/home/orabuntu/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/orabuntu/.ssh/id_rsa.
Your public key has been saved in /home/orabuntu/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:XPjHis/ffcKLbTvkHutBTSiZotqoUo8AYZM55gl/8vY orabuntu@ip-10-0-134-214
The key's randomart image is:
+---[RSA 2048]----+
|  o              |
|oB       .   o . |
|=o+     . o + . .|
|.oo .  . + o . o |
| . +    S . o . .|
|  . +  + . o ..  |
|   + +o o .  +o  |
|  . ..E  o   +*=.|
|   ..     o.o+O=o|
+----[SHA256]-----+
orabuntu@ip-10-0-134-214:~$ 

```
#### Copy Public Key from GRE Host

##### Be sure to connect as the "orabuntu" user before doing this step.
```
orabuntu@ip-10-0-134-214:~$ cd .ssh
orabuntu@ip-10-0-134-214:~/.ssh$ ls -lrt
total 8
-rw-r--r-- 1 orabuntu orabuntu  406 Sep 21 08:08 id_rsa.pub
-rw------- 1 orabuntu orabuntu 1679 Sep 21 08:08 id_rsa
orabuntu@ip-10-0-134-214:~/.ssh$ cat id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDSEgdhlPrDiujq/ilDZF+b7xgnuljcPtXFUyY16AQwK1S6BWZWFv+Ct7aaMQ6m49s5p3iJUL4w+x6FRqLA6r/6wu04zIOQU5KQWBBbTKSoRbXjOuJb66ODg4brzxXboA+lbAw3EdeAdRUtXij/ZkIwMWNitT799ey5Mp8mBu0sUe2tv09gHWvnF3T52vb6otsEENHOoCSu0z+DibZuD2KJgUhn6Prnrdz2zNrW3V2l8Uwi3X5BAhoQl8QkNV2Aj5VJSwiJqnIR5Hn8oiAsLl21Mt3gkpaUA9aMUz7RqLdZT1FIlTCy0Zp+5BOACCS2KGkgRJ+qFmyWbvtFCVPy+iiL orabuntu@ip-10-0-134-214
orabuntu@ip-10-0-134-214:~/.ssh$ 
```
#### Create Authorized Keys File on HUB host

##### Be sure to connect as the "orabuntu" user before doing this step.

Ensure that the /home/orabuntu/.ssh/authorized_keys file on the Orabuntu-LXC HUB host contains the public key of the new Orabuntu-LXC GRE host as shown below and also contains the public key of the Orabuntu-LXC HUB host.

The /home/orabuntu/.ssh/authorized_keys file should look like this on the Orabuntu-LXC HUB host in this example.  
```
rabuntu@ip-10-0-134-46:~$ cd .ssh
orabuntu@ip-10-0-134-46:~/.ssh$ ls -lrt
total 16
-rw-r--r-- 1 orabuntu orabuntu  405 Sep 20 13:17 id_rsa.pub
-rw------- 1 orabuntu orabuntu 1679 Sep 20 13:17 id_rsa
-rw-rw-r-- 1 orabuntu orabuntu  405 Sep 20 13:49 authorized_keys
-rw-r--r-- 1 orabuntu orabuntu 2878 Sep 21 08:01 known_hosts
orabuntu@ip-10-0-134-46:~/.ssh$ vi authorized_keys 
orabuntu@ip-10-0-134-46:~/.ssh$ cat authorized_keys 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDCJ97hVZLvlbHxPvWfFY+SKCryqbyn7FweH3hEXHYGFhTBX1MukE3C0ZsxnkIR2Pdp4sDbuFhqwOAAmNZTd70qIzAZAcTZtT2eVy2o3Dmyej73wlBTu52vH2Pu15ybSXJPp9E17KgchRpkl7jkIKB7ANeHEb8dLmHPkUSxBbt82AwNpa9FyPmThkkgybLD+75MX8BUz1QXQtzMKdTgCYhMN6kALc3OvR/+TgeHuj8e3eXdYLkyg8iy/WAc9CDziiOpzX//Z0wnPMraoD3GOH24qp8BzFYjjPbEiq4xEzyc9L0Q0WOcp6zglWDZ6SA5s6PMH74d3lSzhsLAJCx9ZeLB orabuntu@ip-10-0-134-46
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDSEgdhlPrDiujq/ilDZF+b7xgnuljcPtXFUyY16AQwK1S6BWZWFv+Ct7aaMQ6m49s5p3iJUL4w+x6FRqLA6r/6wu04zIOQU5KQWBBbTKSoRbXjOuJb66ODg4brzxXboA+lbAw3EdeAdRUtXij/ZkIwMWNitT799ey5Mp8mBu0sUe2tv09gHWvnF3T52vb6otsEENHOoCSu0z+DibZuD2KJgUhn6Prnrdz2zNrW3V2l8Uwi3X5BAhoQl8QkNV2Aj5VJSwiJqnIR5Hn8oiAsLl21Mt3gkpaUA9aMUz7RqLdZT1FIlTCy0Zp+5BOACCS2KGkgRJ+qFmyWbvtFCVPy+iiL orabuntu@ip-10-0-134-214
orabuntu@ip-10-0-134-46:~/.ssh$
```
#### Create Authorized Keys File on GRE host

##### Be sure to connect as the "orabuntu" user before doing this step.
```
orabuntu@ip-10-0-134-214:~$ cd .ssh
orabuntu@ip-10-0-134-214:~/.ssh$ ls -lrt
total 8
-rw-r--r-- 1 orabuntu orabuntu  406 Sep 21 08:08 id_rsa.pub
-rw------- 1 orabuntu orabuntu 1679 Sep 21 08:08 id_rsa
orabuntu@ip-10-0-134-214:~/.ssh$ cat id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDSEgdhlPrDiujq/ilDZF+b7xgnuljcPtXFUyY16AQwK1S6BWZWFv+Ct7aaMQ6m49s5p3iJUL4w+x6FRqLA6r/6wu04zIOQU5KQWBBbTKSoRbXjOuJb66ODg4brzxXboA+lbAw3EdeAdRUtXij/ZkIwMWNitT799ey5Mp8mBu0sUe2tv09gHWvnF3T52vb6otsEENHOoCSu0z+DibZuD2KJgUhn6Prnrdz2zNrW3V2l8Uwi3X5BAhoQl8QkNV2Aj5VJSwiJqnIR5Hn8oiAsLl21Mt3gkpaUA9aMUz7RqLdZT1FIlTCy0Zp+5BOACCS2KGkgRJ+qFmyWbvtFCVPy+iiL orabuntu@ip-10-0-134-214
orabuntu@ip-10-0-134-214:~/.ssh$ 
orabuntu@ip-10-0-134-214:~/.ssh$ cat id_rsa.pub > authorized_keys
orabuntu@ip-10-0-134-214:~/.ssh$ chmod 644 authorized_keys 
orabuntu@ip-10-0-134-214:~/.ssh$ ls -lrt
total 12
-rw-r--r-- 1 orabuntu orabuntu  406 Sep 21 08:08 id_rsa.pub
-rw------- 1 orabuntu orabuntu 1679 Sep 21 08:08 id_rsa
-rw-r--r-- 1 orabuntu orabuntu  406 Sep 21 08:12 authorized_keys
orabuntu@ip-10-0-134-214:~/.ssh$ vi authorized_keys 
orabuntu@ip-10-0-134-214:~/.ssh$ cat authorized_keys 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDSEgdhlPrDiujq/ilDZF+b7xgnuljcPtXFUyY16AQwK1S6BWZWFv+Ct7aaMQ6m49s5p3iJUL4w+x6FRqLA6r/6wu04zIOQU5KQWBBbTKSoRbXjOuJb66ODg4brzxXboA+lbAw3EdeAdRUtXij/ZkIwMWNitT799ey5Mp8mBu0sUe2tv09gHWvnF3T52vb6otsEENHOoCSu0z+DibZuD2KJgUhn6Prnrdz2zNrW3V2l8Uwi3X5BAhoQl8QkNV2Aj5VJSwiJqnIR5Hn8oiAsLl21Mt3gkpaUA9aMUz7RqLdZT1FIlTCy0Zp+5BOACCS2KGkgRJ+qFmyWbvtFCVPy+iiL orabuntu@ip-10-0-134-214
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDCJ97hVZLvlbHxPvWfFY+SKCryqbyn7FweH3hEXHYGFhTBX1MukE3C0ZsxnkIR2Pdp4sDbuFhqwOAAmNZTd70qIzAZAcTZtT2eVy2o3Dmyej73wlBTu52vH2Pu15ybSXJPp9E17KgchRpkl7jkIKB7ANeHEb8dLmHPkUSxBbt82AwNpa9FyPmThkkgybLD+75MX8BUz1QXQtzMKdTgCYhMN6kALc3OvR/+TgeHuj8e3eXdYLkyg8iy/WAc9CDziiOpzX//Z0wnPMraoD3GOH24qp8BzFYjjPbEiq4xEzyc9L0Q0WOcp6zglWDZ6SA5s6PMH74d3lSzhsLAJCx9ZeLB orabuntu@ip-10-0-134-46
orabuntu@ip-10-0-134-214:~/.ssh$
```
#### Test No-Password SSH between HUB and GRE hosts
```
ubuntu@ubuntu-ThinkPad-P72:~/Keys$ ssh -i "gilkey1.pem" ubuntu@ec2-54-167-198-6.compute-1.amazonaws.com
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1094-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sat Sep 21 08:15:28 2019 from 172.58.139.100
ubuntu@ip-10-0-134-214:~$ su - orabuntu
Password: 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-134-214:~$ ssh 10.0.134.46
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


*** System restart required ***
Last login: Sat Sep 21 08:14:58 2019 from 10.0.134.46
orabuntu@ip-10-0-134-46:~$ ssh 10.0.134.214
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1094-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sat Sep 21 08:14:27 2019 from 10.0.134.46
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-134-214:~$ exit
logout
Connection to 10.0.134.214 closed.
orabuntu@ip-10-0-134-46:~$ exit
logout
Connection to 10.0.134.46 closed.
orabuntu@ip-10-0-134-214:~$ ssh ip-10-0-134-46
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


*** System restart required ***
Last login: Sat Sep 21 08:16:26 2019 from 10.0.134.214
orabuntu@ip-10-0-134-46:~$ ssh ip-10-0-134-214
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1094-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sat Sep 21 08:16:32 2019 from 10.0.134.46
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-134-214:~$ exit
logout
Connection to ip-10-0-134-214 closed.
orabuntu@ip-10-0-134-46:~$ exit
logout
Connection to ip-10-0-134-46 closed.
orabuntu@ip-10-0-134-214:~$
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-134-214:~$ cd Downloads/orabuntu-lxc-6.12.9-beta/anylinux/
orabuntu@ip-10-0-134-214:~/Downloads/orabuntu-lxc-6.12.9-beta/anylinux$ vi anylinux-services.GRE.HOST.sh 
orabuntu@ip-10-0-134-214:~/Downloads/orabuntu-lxc-6.12.9-beta/anylinux$ 

```
#### Edit the anylinux-services.GRE.HOST.sh file

```
orabuntu@ip-10-0-134-214:~/Downloads/orabuntu-lxc-6.12.9-beta/anylinux$ vi anylinux-services.GRE.HOST.sh 
orabuntu@ip-10-0-134-214:~/Downloads/orabuntu-lxc-6.12.9-beta/anylinux$
```
The edits required in the anylinux-services.GRE.HOST file are the SPOKEIP and the HUBIP.  In this example, the values to be put in the file are as shown below.  Side note also that by default, this file sets the "orabuntu" user password to "orabuntu".  This is also configurable.  If changing the "orabuntu" user password to a non-default value, be sure to change it here in this file, and on both hosts, to literally change it using the "passwd" linux utility on the HUB host and the GRE host before running the GRE host installer.

```
if [ -z $2 ]
then
	SPOKEIP='lan.ip.this.host'
 	SPOKEIP=10.0.134.214
else
	SPOKEIP=$2
fi

if [ -z $3 ]
then
	HUBIP='lan.ip.hub.host'
 	HUBIP=10.0.134.46
else
	HUBIP=$3
fi

if [ -z $4 ]
then
	HubUserAct=username
 	HubUserAct=orabuntu
else
	HubUserAct=$4
fi

if [ -z $5 ]
then
	HubSudoPwd=password
 	HubSudoPwd=orabuntu
else
	HubSudoPwd=$5
fi
```

#### Install Orabuntu-LXC GRE host

As many Orabuntu-LXC GRE hosts as needed can be added to the deployment. 

##### Be sure to include the "new" parameter when running anylinux-service.GRE.HOST.sh script. 
```
orabuntu@ip-10-0-134-214:~/orabuntu-lxc-master/anylinux$ ./anylinux-services.HUB.HOST.sh new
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
Script: anylinux-services.GRE.HOST.sh         
==============================================
==============================================
Install sshpass package...                    
==============================================

Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  sshpass
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 10.5 kB of archives.
After this operation, 56.3 kB of additional disk space will be used.
Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe amd64 sshpass amd64 1.05-1 [10.5 kB]
Fetched 10.5 kB in 0s (0 B/s)
Selecting previously unselected package sshpass.
(Reading database ... 77384 files and directories currently installed.)
Preparing to unpack .../sshpass_1.05-1_amd64.deb ...
Unpacking sshpass (1.05-1) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up sshpass (1.05-1) ...

==============================================
Done: Install sshpass package.                
==============================================

==============================================
Test sshpass to HUB Host 10.0.134.46               
==============================================

[sudo] password for orabuntu: (Do NOT enter password...Wait...)

Linux ip-10-0-134-46 4.4.0-1087-aws #98-Ubuntu SMP Wed Jun 26 05:50:53 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux

NAME       STATE   AUTOSTART GROUPS IPV4                      IPV6 
afns1      RUNNING 0         -      10.209.53.2, 172.29.108.2 -    
afns1-base STOPPED 0         -      -                         -    
oel73c10   STOPPED 0         -      -                         -    
ora73c10   RUNNING 0         -      10.209.53.10              -    
ora73c11   RUNNING 0         -      10.209.53.11              -    
ora73c12   RUNNING 0         -      10.209.53.12              -    
ora73c13   RUNNING 0         -      10.209.53.13              -    

==============================================
Done: Test sshpass to HUB Host 10.0.134.46         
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
MultiHost                 = new:Y:X:X:10.0.134.46:10.0.134.214:1420:orabuntu:orabuntu:Y:workspaces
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
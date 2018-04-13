### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:
* Orabuntu-LXC container networks can be spanned across multiple EC2 host instances
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances

The fully-supported AMI are listed below.
* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-43a15f3e

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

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
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libapt-pkg5.0 amd64 1.2.26 [706 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libapt-inst2.0 amd64 1.2.26 [55.4 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apt amd64 1.2.26 [1,043 kB]
Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apt-utils amd64 1.2.26 [197 kB]
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libsystemd0 amd64 229-4ubuntu21.2 [205 kB]
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpam-systemd amd64 229-4ubuntu21.2 [115 kB]
(output redacted for brevity)
.
.
.
update-initramfs: deferring update (trigger activated)
Setting up python3-distupgrade (1:16.04.25) ...
Setting up ubuntu-release-upgrader-core (1:16.04.25) ...
Setting up xdg-user-dirs (0.15-2ubuntu6.16.04.1) ...
Setting up python3-problem-report (2.20.1-0ubuntu2.16) ...
Setting up python3-apport (2.20.1-0ubuntu2.16) ...
Setting up apport (2.20.1-0ubuntu2.16) ...
Processing triggers for libc-bin (2.23-0ubuntu10) ...
Processing triggers for initramfs-tools (0.122ubuntu8.11) ...
update-initramfs: Generating /boot/initrd.img-4.4.0-1052-aws
W: mdadm: /etc/mdadm/mdadm.conf defines no arrays.
ubuntu@ip-10-0-131-213:~$ 
```
```

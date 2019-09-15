### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:

* Orabuntu-LXC OpenvSwitch networks can be spanned across multiple EC2 LXC hosts
* Docker and LXC containers and all hosts and VMs are fully networked to each other.
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances
* The LXC containerized DNS/DHCP replication interval is user-settable
* The LXC containerized DNS/DHCP on any host provides DNS/DHCP for all hosts

#### Orabuntu-LXC fully-supported AMI types are listed below.

* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type (free-tier t2.micro)

This is supported as of [Orabuntu-LXC release 6.12.8-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases).

#### AWS Knowledge Level Requirements

This installation requires only a very basic knowledge of how to launch an AWS EC2 instance from the console or CLI, and then how to connect to the AWS instance over ssh using a private key file.  No other advanced knowledge of AWS is required.

#### AWS System Requirements

The AWS EC2 instances that will belong to the Orabuntu-LXC federation of EC2 instances must be able to ping each other and must be able to pass traffic over port 22 SSH among themselves.  One way to achieve this is to create a VPC and install all EC2 instances in this VPC.

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

Note that in what follows below, [Orabuntu-LXC 6.12.8-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases) or higher version must be used for multi-host federations of a HUB EC2 host with one or more GRE SPOKE EC2 hosts.

#### Connect to the EC2 host

```
### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:

* Orabuntu-LXC OpenvSwitch networks can be spanned across multiple EC2 LXC hosts
* Docker and LXC containers and all hosts and VMs are fully networked to each other.
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances
* The LXC containerized DNS/DHCP replication interval is user-settable
* The LXC containerized DNS/DHCP on any host provides DNS/DHCP for all hosts

#### Orabuntu-LXC fully-supported AMI types are listed below.

* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type (free-tier t2.micro)

This is supported as of [Orabuntu-LXC release 6.12.8-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases).

#### AWS Knowledge Level Requirements

This installation requires only a very basic knowledge of how to launch an AWS EC2 instance from the console or CLI, and then how to connect to the AWS instance over ssh using a private key file.  No other advanced knowledge of AWS is required.

#### AWS System Requirements

The AWS EC2 instances that will belong to the Orabuntu-LXC federation of EC2 instances must be able to ping each other and must be able to pass traffic over port 22 SSH among themselves.  One way to achieve this is to create a VPC and install all EC2 instances in this VPC.

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

Note that in what follows below, [Orabuntu-LXC 6.12.8-beta AMIDE](https://github.com/gstanden/orabuntu-lxc/releases) or higher version must be used for multi-host federations of a HUB EC2 host with one or more GRE SPOKE EC2 hosts.

#### Connect to the EC2 host

```
ubuntu@slideshow1:~/Downloads$ ssh -i "gilkey1.pem" ubuntu@ec2-3-82-47-118.compute-1.amazonaws.com
The authenticity of host 'ec2-3-82-47-118.compute-1.amazonaws.com (3.82.47.118)' can't be established.
ECDSA key fingerprint is SHA256:QJs9MEl3Fbx3DZtnI9+Q8Syvd5a1OUzM6raNDfUe2I0.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'ec2-3-82-47-118.compute-1.amazonaws.com,3.82.47.118' (ECDSA) to the list of known hosts.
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

ubuntu@ip-10-0-128-124:~$
```
#### Update Ubuntu EC2 instance
```
ubuntu@ip-10-0-139-51:~$ sudo apt-get -y update
Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe amd64 Packages [7,532 kB]
Get:5 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]         
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe Translation-en [4,354 kB] 
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse amd64 Packages [144 kB]                            
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse Translation-en [106 kB]                
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages [1,024 kB]                  
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main Translation-en [399 kB]               
Get:11 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 Packages [763 kB]
Get:12 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe Translation-en [319 kB]
Get:13 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse amd64 Packages [16.7 kB]
Get:14 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse Translation-en [8,440 B]
Get:15 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main amd64 Packages [7,280 B]
Get:16 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main Translation-en [4,456 B]
Get:17 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe amd64 Packages [8,064 B]
Get:18 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe Translation-en [4,328 B]
Get:19 http://security.ubuntu.com/ubuntu xenial-security/main amd64 Packages [737 kB]
Get:20 http://security.ubuntu.com/ubuntu xenial-security/main Translation-en [288 kB]
Get:21 http://security.ubuntu.com/ubuntu xenial-security/universe amd64 Packages [457 kB]
Get:22 http://security.ubuntu.com/ubuntu xenial-security/universe Translation-en [187 kB]
Get:23 http://security.ubuntu.com/ubuntu xenial-security/multiverse amd64 Packages [5,596 B]
Get:24 http://security.ubuntu.com/ubuntu xenial-security/multiverse Translation-en [2,676 B]
Fetched 16.7 MB in 3s (4,308 kB/s)                      
Reading package lists... Done
ubuntu@ip-10-0-139-51:~$
```
#### Upgrade Ubuntu EC2 instance
```
ubuntu@ip-10-0-139-51:~$ sudo apt-get -y update
Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe amd64 Packages [7,532 kB]
Get:5 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]         
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe Translation-en [4,354 kB] 
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse amd64 Packages [144 kB]                            
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse Translation-en [106 kB]                
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages [1,024 kB]                  
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main Translation-en [399 kB]               
Get:11 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 Packages [763 kB]
Get:12 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe Translation-en [319 kB]
Get:13 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse amd64 Packages [16.7 kB]
Get:14 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse Translation-en [8,440 B]
Get:15 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main amd64 Packages [7,280 B]
Get:16 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main Translation-en [4,456 B]
Get:17 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe amd64 Packages [8,064 B]
Get:18 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe Translation-en [4,328 B]
Get:19 http://security.ubuntu.com/ubuntu xenial-security/main amd64 Packages [737 kB]
Get:20 http://security.ubuntu.com/ubuntu xenial-security/main Translation-en [288 kB]
Get:21 http://security.ubuntu.com/ubuntu xenial-security/universe amd64 Packages [457 kB]
Get:22 http://security.ubuntu.com/ubuntu xenial-security/universe Translation-en [187 kB]
Get:23 http://security.ubuntu.com/ubuntu xenial-security/multiverse amd64 Packages [5,596 B]
Get:24 http://security.ubuntu.com/ubuntu xenial-security/multiverse Translation-en [2,676 B]
Fetched 16.7 MB in 3s (4,308 kB/s)                      
Reading package lists... Done
ubuntu@ip-10-0-139-51:~$
```
#### Install packages
```
ubuntu@ip-10-0-139-51:~$ sudo apt-get -y install wget unzip net-tools bind9utils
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
Fetched 4,241 kB in 0s (47.5 MB/s)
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
ubuntu@ip-10-0-139-51:~$
```
#### Download Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-139-51:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
--2019-09-15 23:36:10--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
Resolving github.com (github.com)... 140.82.113.3
Connecting to github.com (github.com)|140.82.113.3|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta [following]
--2019-09-15 23:36:10--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta
Resolving codeload.github.com (codeload.github.com)... 140.82.113.9
Connecting to codeload.github.com (codeload.github.com)|140.82.113.9|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.8-beta.zip’

6.12.8-beta.zip                                        [ <=>                                                                                                             ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 23:36:10 (6.03 MB/s) - ‘6.12.8-beta.zip’ saved [680828]

ubuntu@ip-10-0-139-51:~$
```
#### Unzip Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-139-51:~$ unzip 6.12.8-beta.zip 
Archive:  6.12.8-beta.zip
d4d667ad34413a1aa1f2f5f4a7ece2ec4da51abe
   creating: orabuntu-lxc-6.12.8-beta/
  inflating: orabuntu-lxc-6.12.8-beta/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/README.md  
  inflating: orabuntu-lxc-6.12.8-beta/_config.yml  
   creating: orabuntu-lxc-6.12.8-beta/anylinux/
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.8-beta/description  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.8-beta/products/
   creating: orabuntu-lxc-6.12.8-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-5.sh  
ubuntu@ip-10-0-139-51:~$  
```
#### Create Orabuntu-LXC User
```
ubuntu@ip-10-0-139-51:~$ cd orabuntu-lxc-6.12.8-beta/orabuntu/
ubuntu@ip-10-0-139-51:~/orabuntu-lxc-6.12.8-beta/orabuntu$ ./orabuntu-services-0.sh
ubuntu@ip-10-0-139-51:~/orabuntu-lxc-6.12.8-beta/orabuntu$
```
#### Verify Orabuntu-LXC User
```
ubuntu@ip-10-0-139-51:~$ cd orabuntu-lxc-6.12.8-beta/orabuntu/
ubuntu@ip-10-0-139-51:~/orabuntu-lxc-6.12.8-beta/orabuntu$ ./orabuntu-services-0.sh
ubuntu@ip-10-0-139-51:~/orabuntu-lxc-6.12.8-beta/orabuntu$
```
#### Reboot Ubuntu EC2 Instance
```
ubuntu@ip-10-0-128-124:~$ sudo reboot
Connection to ec2-3-82-47-118.compute-1.amazonaws.com closed by remote host.
Connection to ec2-3-82-47-118.compute-1.amazonaws.com closed.
ubuntu@slideshow1:~/Downloads$ 
```
#### Login Ubuntu EC2 Instance
```
ubuntu@slideshow1:~/Downloads$ ssh -i "gilkey1.pem" ubuntu@ec2-3-82-47-118.compute-1.amazonaws.com
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

7 packages can be updated.
7 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sun Sep 15 22:58:52 2019 from 12.247.12.130
ubuntu@ip-10-0-128-124:~$
```
#### Delete Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-128-124:~$ ls -lrt
total 672
-rw-rw-r-- 1 ubuntu ubuntu 680828 Sep 15 22:52 6.12.8-beta.zip
drwxrwxr-x 8 ubuntu ubuntu   4096 Sep 15 22:52 orabuntu-lxc-6.12.8-beta
ubuntu@ip-10-0-128-124:~$ rm -rf *
ubuntu@ip-10-0-128-124:~$
```
#### Connect to orabuntu user
```
ubuntu@ip-10-0-128-124:~$ su - orabuntu
Password: 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-128-124:~$ cd Downloads/
orabuntu@ip-10-0-128-124:~/Downloads$
```
#### Download Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-128-124:~/Downloads$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
--2019-09-15 23:02:58--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
Resolving github.com (github.com)... 140.82.114.3
Connecting to github.com (github.com)|140.82.114.3|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta [following]
--2019-09-15 23:02:58--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta
Resolving codeload.github.com (codeload.github.com)... 192.30.253.121
Connecting to codeload.github.com (codeload.github.com)|192.30.253.121|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.8-beta.zip’

6.12.8-beta.zip                                        [ <=>                                                                                                             ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 23:02:58 (5.58 MB/s) - ‘6.12.8-beta.zip’ saved [680828]

orabuntu@ip-10-0-128-124:~/Downloads$
```
#### Unzip Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-128-124:~/Downloads$ unzip 6.12.8-beta.zip 
Archive:  6.12.8-beta.zip
d4d667ad34413a1aa1f2f5f4a7ece2ec4da51abe
   creating: orabuntu-lxc-6.12.8-beta/
  inflating: orabuntu-lxc-6.12.8-beta/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/README.md  
  inflating: orabuntu-lxc-6.12.8-beta/_config.yml  
   creating: orabuntu-lxc-6.12.8-beta/anylinux/
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.8-beta/description  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.8-beta/products/
   creating: orabuntu-lxc-6.12.8-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-5.sh  
orabuntu@ip-10-0-128-124:~/Downloads$ 
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-128-124:~/Downloads$ cd orabuntu-lxc-6.12.8-beta/anylinux/
orabuntu@ip-10-0-128-124:~/Downloads/orabuntu-lxc-6.12.8-beta/anylinux$
```
#### Install Orabuntu-LXC HUB host

The Orabuntu-LXC HUB host is the first install in any Orabuntu-LXC deployment. 
```
orabuntu@ip-10-0-128-124:~/Downloads/orabuntu-lxc-6.12.8-beta/anylinux$ ./anylinux-services.HUB.HOST.sh new

type in the orabuntu sudo password if prompted (by default password is "orabuntu").

==============================================
Script: anylinux-services.HUB.HOST.sh         
==============================================

[sudo] password for orabuntu:
```
The Orabuntu-LXC installer runs a fully automated install.
```
#### Update Ubuntu EC2 instance
```
ubuntu@ip-10-0-128-124:~$ sudo apt-get -y update
Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe amd64 Packages [7,532 kB]
Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/universe Translation-en [4,354 kB]                              
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse amd64 Packages [144 kB]                                               
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial/multiverse Translation-en [106 kB]                                   
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages [1,024 kB]                                     
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main Translation-en [399 kB]                                   
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 Packages [763 kB]                                  
Get:11 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/universe Translation-en [319 kB]                             
Get:12 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse amd64 Packages [16.7 kB]                                
Get:13 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/multiverse Translation-en [8,440 B]                           
Get:14 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main amd64 Packages [7,280 B]                                     
Get:15 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/main Translation-en [4,456 B]
Get:16 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe amd64 Packages [8,064 B]
Get:17 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-backports/universe Translation-en [4,328 B]
Get:18 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]                       
Get:19 http://security.ubuntu.com/ubuntu xenial-security/main amd64 Packages [737 kB]
Get:20 http://security.ubuntu.com/ubuntu xenial-security/main Translation-en [288 kB]
Get:21 http://security.ubuntu.com/ubuntu xenial-security/universe amd64 Packages [457 kB]
Get:22 http://security.ubuntu.com/ubuntu xenial-security/universe Translation-en [187 kB]
Get:23 http://security.ubuntu.com/ubuntu xenial-security/multiverse amd64 Packages [5,596 B]
Get:24 http://security.ubuntu.com/ubuntu xenial-security/multiverse Translation-en [2,676 B]
Fetched 16.7 MB in 4s (3,665 kB/s)                     
Reading package lists... Done
ubuntu@ip-10-0-128-124:~$ 
```
#### Upgrade Ubuntu EC2 instance
```
ubuntu@ip-10-0-128-124:~$ sudo apt-get -y upgrade
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Calculating upgrade... Done
The following packages have been kept back:
  linux-aws linux-headers-aws linux-image-aws
The following packages will be upgraded:
  apport bash bind9-host bsdutils btrfs-tools bzip2 cloud-init curl dh-python dnsutils dpkg friendly-recovery grub-legacy-ec2 libbind9-140 libblkid1 libbz2-1.0 libcurl3-gnutls libdns-export162 libdns162
  libexpat1 libfdisk1 libfreetype6 libglib2.0-0 libglib2.0-data libisc-export160 libisc160 libisccc140 libisccfg140 libldap-2.4-2 liblwres141 libmount1 libmspack0 libpam-systemd libpython3.5
  libpython3.5-minimal libpython3.5-stdlib libsmartcols1 libsystemd0 libudev1 libuuid1 mount patch psmisc python3-apport python3-problem-report python3-software-properties python3.5 python3.5-minimal
  snapd software-properties-common systemd systemd-sysv tzdata ubuntu-core-launcher ubuntu-minimal ubuntu-server ubuntu-standard udev util-linux uuid-runtime
60 upgraded, 0 newly installed, 0 to remove and 3 not upgraded.
Need to get 34.1 MB of archives.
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
Get:58 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 grub-legacy-ec2 all 19.2-24-ge7881d5c-0ubuntu1~16.04.1 [27.5 kB]
Get:59 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ubuntu-server amd64 1.361.4 [2,674 B]
Get:60 http://us-east-1.ec2.archive.ubuntu.com/ubuntu xenial-updates/main amd64 cloud-init all 19.2-24-ge7881d5c-0ubuntu1~16.04.1 [406 kB]
Fetched 34.1 MB in 0s (58.1 MB/s)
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
Local time is now:      Sun Sep 15 22:50:56 UTC 2019.
Universal Time is now:  Sun Sep 15 22:50:56 UTC 2019.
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
ubuntu@ip-10-0-128-124:~$ 
```
#### Install packages
```
ubuntu@ip-10-0-128-124:~$ sudo apt-get -y install wget unzip net-tools bind9utils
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
Fetched 4,241 kB in 0s (43.4 MB/s)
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
ubuntu@ip-10-0-128-124:~$ 
```
#### Download Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-128-124:~$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
--2019-09-15 22:52:07--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
Resolving github.com (github.com)... 140.82.114.4
Connecting to github.com (github.com)|140.82.114.4|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta [following]
--2019-09-15 22:52:07--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta
Resolving codeload.github.com (codeload.github.com)... 192.30.253.121
Connecting to codeload.github.com (codeload.github.com)|192.30.253.121|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.8-beta.zip’

6.12.8-beta.zip                                        [ <=>                                                                                                             ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 22:52:08 (5.76 MB/s) - ‘6.12.8-beta.zip’ saved [680828]

ubuntu@ip-10-0-128-124:~$
```
#### Unzip Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-128-124:~$ unzip 6.12.8-beta.zip 
Archive:  6.12.8-beta.zip
d4d667ad34413a1aa1f2f5f4a7ece2ec4da51abe
   creating: orabuntu-lxc-6.12.8-beta/
  inflating: orabuntu-lxc-6.12.8-beta/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/README.md  
  inflating: orabuntu-lxc-6.12.8-beta/_config.yml  
   creating: orabuntu-lxc-6.12.8-beta/anylinux/
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.8-beta/description  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.8-beta/products/
   creating: orabuntu-lxc-6.12.8-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-5.sh  
ubuntu@ip-10-0-128-124:~$  
```
#### Create Orabuntu-LXC User
```
ubuntu@ip-10-0-128-124:~$ cd orabuntu-lxc-6.12.8-beta/orabuntu/
ubuntu@ip-10-0-128-124:~/orabuntu-lxc-6.12.8-beta/orabuntu$ ./orabuntu-services-0.sh
ubuntu@ip-10-0-128-124:~/orabuntu-lxc-6.12.8-beta/orabuntu$
```
#### Verify Orabuntu-LXC User
```
ubuntu@ip-10-0-128-124:~/orabuntu-lxc-6.12.8-beta/orabuntu$ id orabuntu
uid=1001(orabuntu) gid=1001(orabuntu) groups=1001(orabuntu),27(sudo)
ubuntu@ip-10-0-128-124:~/orabuntu-lxc-6.12.8-beta/orabuntu$
```
#### Reboot Ubuntu EC2 Instance
```
ubuntu@ip-10-0-128-124:~$ sudo reboot
Connection to ec2-3-82-47-118.compute-1.amazonaws.com closed by remote host.
Connection to ec2-3-82-47-118.compute-1.amazonaws.com closed.
ubuntu@slideshow1:~/Downloads$ 
```
#### Login Ubuntu EC2 Instance
```
ubuntu@slideshow1:~/Downloads$ ssh -i "gilkey1.pem" ubuntu@ec2-3-82-47-118.compute-1.amazonaws.com
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.4.0-1087-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

7 packages can be updated.
7 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Sun Sep 15 22:58:52 2019 from 12.247.12.130
ubuntu@ip-10-0-128-124:~$
```
#### Delete Orabuntu-LXC Git Archive
```
ubuntu@ip-10-0-128-124:~$ ls -lrt
total 672
-rw-rw-r-- 1 ubuntu ubuntu 680828 Sep 15 22:52 6.12.8-beta.zip
drwxrwxr-x 8 ubuntu ubuntu   4096 Sep 15 22:52 orabuntu-lxc-6.12.8-beta
ubuntu@ip-10-0-128-124:~$ rm -rf *
ubuntu@ip-10-0-128-124:~$
```
#### Connect to orabuntu user
```
ubuntu@ip-10-0-128-124:~$ su - orabuntu
Password: 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

orabuntu@ip-10-0-128-124:~$ cd Downloads/
orabuntu@ip-10-0-128-124:~/Downloads$
```
#### Download Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-128-124:~/Downloads$ wget https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
--2019-09-15 23:02:58--  https://github.com/gstanden/orabuntu-lxc/archive/6.12.8-beta.zip
Resolving github.com (github.com)... 140.82.114.3
Connecting to github.com (github.com)|140.82.114.3|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta [following]
--2019-09-15 23:02:58--  https://codeload.github.com/gstanden/orabuntu-lxc/zip/6.12.8-beta
Resolving codeload.github.com (codeload.github.com)... 192.30.253.121
Connecting to codeload.github.com (codeload.github.com)|192.30.253.121|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘6.12.8-beta.zip’

6.12.8-beta.zip                                        [ <=>                                                                                                             ] 664.87K  --.-KB/s    in 0.1s    

2019-09-15 23:02:58 (5.58 MB/s) - ‘6.12.8-beta.zip’ saved [680828]

orabuntu@ip-10-0-128-124:~/Downloads$
```
#### Unzip Orabuntu-LXC Git Archive
```
orabuntu@ip-10-0-128-124:~/Downloads$ unzip 6.12.8-beta.zip 
Archive:  6.12.8-beta.zip
d4d667ad34413a1aa1f2f5f4a7ece2ec4da51abe
   creating: orabuntu-lxc-6.12.8-beta/
  inflating: orabuntu-lxc-6.12.8-beta/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/README.md  
  inflating: orabuntu-lxc-6.12.8-beta/_config.yml  
   creating: orabuntu-lxc-6.12.8-beta/anylinux/
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.CLONES.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.ADD.RELEASE.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.GRE.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.HUB.HOST.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.GRE.HOST.1420.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.VM.ON.HUB.HOST.1500.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux-services.sh  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/anylinux.lst  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/dnf2yum  
  inflating: orabuntu-lxc-6.12.8-beta/anylinux/vercomp  
  inflating: orabuntu-lxc-6.12.8-beta/description  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/scst/scst-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/linuxsan/tgt/tgt-files.tar  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/docker_install_orabuntu.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/nameserver_copy.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/orabuntu/orabuntu-services-5.sh  
   creating: orabuntu-lxc-6.12.8-beta/products/
   creating: orabuntu-lxc-6.12.8-beta/products/no-product/
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/no-product/no-product.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-db/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-db/oracle-db.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-18c/oracle-gi-18c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/oracle-gi-19c/oracle-gi-19c.tar  
   creating: orabuntu-lxc-6.12.8-beta/products/workspaces/
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.cnf  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.lst  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.net  
  inflating: orabuntu-lxc-6.12.8-beta/products/workspaces/workspaces.tar  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/GNU3  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/COPYING  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/GNU3  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-cont.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/dns-dhcp-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/docker_install_uekulele.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/file-exceptions.txt  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/lxc-oracle-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/nameserver_copy.sh  
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/
   creating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/rootfs/etc/dhcp/dhclient.conf  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/scst-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/tgt-files.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.lst  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/archives/ubuntu-host.tar  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-0.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-1.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-2.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-3.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-4.sh  
  inflating: orabuntu-lxc-6.12.8-beta/uekulele/uekulele-services-5.sh  
orabuntu@ip-10-0-128-124:~/Downloads$ 
```
#### Navigate to anylinux directory
```
orabuntu@ip-10-0-128-124:~/Downloads$ cd orabuntu-lxc-6.12.8-beta/anylinux/
orabuntu@ip-10-0-128-124:~/Downloads/orabuntu-lxc-6.12.8-beta/anylinux$
```
#### Install Orabuntu-LXC HUB host

The Orabuntu-LXC HUB host is the first install in any Orabuntu-LXC deployment. 
```
orabuntu@ip-10-0-128-124:~/Downloads/orabuntu-lxc-6.12.8-beta/anylinux$ ./anylinux-services.HUB.HOST.sh new

type in the orabuntu sudo password if prompted (by default password is "orabuntu").

==============================================
Script: anylinux-services.HUB.HOST.sh         
==============================================

[sudo] password for orabuntu:
```
The Orabuntu-LXC installer runs a fully automated install.

```
#### Create Orabuntu User RSA key
```
Be sure to connect as the "orabuntu" linux user before doing this step.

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
SHA256:bCm3zq4IVTy3c/ygAfUY2JbZOcdO6bqXVHhQ7IP8bVI orabuntu@ip-10-0-143-135
The key's randomart image is:
+---[RSA 2048]----+
|       oo+ o +.  |
|     ...=++ * .  |
|      =.o .B =   |
|     . = +  * = E|
|    . . S +. + + |
|   .   + *.o. o o|
|  .     o  o.. o |
|   . . o  . o    |
|    . .o+  .     |
+----[SHA256]-----+
orabuntu@ip-10-0-143-135:~$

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
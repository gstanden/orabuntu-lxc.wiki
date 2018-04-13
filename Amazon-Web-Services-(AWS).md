### Orabuntu-LXC on AWS

Orabuntu-LXC currently has full support for some Amazon AMI types; "full support" means:
* Orabuntu-LXC container networks can be spanned across multiple EC2 host instances
* The LXC containerized DNS/DHCP is replicated every x minutes across all EC2 host instances

The fully-supported AMI are listed below.
* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-43a15f3e

### Installing Orabuntu-LXC on AWS

Currently the installation of Orabuntu-LXC on AWS is almost totally automated but there are a few steps required to prepare the Ubuntu 16.04 AMI for Orabuntu-LXC installation.  These preparation steps apply whether the AMI will be an Orabuntu-LXC "HUB" host or a "SPOKE" host.

Orabuntu-LXC has a custom AMI on the roadmap for 2018 but it is not yet available so these manual steps still need to be done.

* Connect to the EC2 host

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
* Edit /etc/hosts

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
10.0.131.213	ip-10-0-131-213                     <-- This line has been added
# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
ubuntu@ip-10-0-131-213:~$ 
```
* Retest the "sudo" command to verify warning gone
```
ubuntu@ip-10-0-131-213:~$ sudo su -
root@ip-10-0-131-213:~# exit
logout
ubuntu@ip-10-0-131-213:~$ 
```


### Orabuntu-LXC Containerized DNS/DHCP Replication

Orabuntu-LXC includes an LXC containerized DNS/DHCP.  The LXC containerized DNS/DHCP is installed on the Orabuntu-LXC HUB host.  When Orabuntu-LXC GRE hosts are added, the LXC containerized DNS/DHCP is replicated to the Orabuntu-LXC GRE host, and then an update job runs every x minutes (the default is 5 minutes) which pushes zone and lease updates every 5 minutes to all the GRE host replicas. These updates are pushed to the LXC DNS/DHCP replicas while the replicas are in the DOWN state.

When a replica LXC DNS/DHCP container is needed, such as when a host is detached from the network of the Orabuntu-LXC cluster, or when the HUB host LXC DNS/DHCP container is shutdown, it can be started and will be up-to-date as of the last x minutes (default is 5 minutes) with the latest zone and lease updates.  The replication interval is set in the cronjob owned by root inside the LXC DNS/DHCP container on the HUB host.

#### Replication Cronjob in LXC DNS/DHCP Container

The replication interval is set to 5 minutes by default, but can be dialed down to any value which is not lower than the time it takes to execute the replication (to avoid replication jobs "stepping on each other").  The replication job occurs in a few seconds, so this job can probably be dialed down to 1 minute or even 30 seconds or possible lower in very dynamic DNS/DHCP environments.

```
# m h  dom mon dow   command
*/5 * * * * /root/ns_backup.start.sh > /tmp/ns_backup.log 2>&1
root@afns1:/# 
```
In this sense it is a master-master type replication, except that at any given time, only one LXC DNS/DHCP container should be running in the Orabuntu-LXC cluster.

An example of the replicated LXC DNS/DHCP container is shown below.

#### LXC Containerized DNS/DHCP on AWS EC2 HUB Host

This example shows the LXC containerized DNS/DHCP running on the Orabuntu-LXC HUB host.  An example lookup is displayed.  Then the LXC DNS/DHCP container "afns1" is stopped and now the lookup fails as shown below.

```
orabuntu@ip-10-0-130-73:~/.ssh$ sudo lxc-ls -f
[sudo] password for orabuntu: 
NAME       STATE   AUTOSTART GROUPS IPV4                      IPV6 
afns1      RUNNING 0         -      10.209.53.2, 172.29.108.2 -    
afns1-base STOPPED 0         -      -                         -    
oel66c10   RUNNING 0         -      172.29.108.10             -    
ora66c10   RUNNING 0         -      10.209.53.10              -    
ora66c11   RUNNING 0         -      10.209.53.11              -    
ora66c12   RUNNING 0         -      10.209.53.12              -    
orabuntu@ip-10-0-130-73:~/.ssh$ nslookup ora66c18
Server:		127.0.0.1
Address:	127.0.0.1#53

Name:	ora66c18.urdomain1.com
Address: 10.209.53.17

#### Stop LXC Containerized DNS/DHCP on AWS EC2 HUB Host

orabuntu@ip-10-0-130-73:~/.ssh$ sudo lxc-stop -n afns1

#### Test LXC Containerized DNS/DHCP on AWS EC2 HUB Host

orabuntu@ip-10-0-130-73:~/.ssh$ nslookup ora66c18
;; connection timed out; no servers could be reached

orabuntu@ip-10-0-130-73:~/.ssh$ 
```
#### Test DNS/DHCP Replica on a GRE Host

In the example below, we see how once the LXC DNS/DHCP container "afns1" was stopped on the HUB host, all Orabuntu-LXC GRE hosts lose DNS resolution services.  The replication is accomplished by cronjobs which run in the LXC containerized DNS/DHCP "afns1" and also two systemd serivces, "dns-sync" and "dns-thaw" as shown below.

```
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ nslookup ora66c18

;; connection timed out; no servers could be reached

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ 
```
#### Start LXC DNS/DHCP Replica on Orabuntu-LXC GRE Host

```
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ sudo lxc-start -n afns1

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ nslookup ora66c18
Server:		127.0.0.1
Address:	127.0.0.1#53

Name:	ora66c18.urdomain1.com
Address: 10.209.53.17

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ sudo lxc-attach -n afns1

root@afns1:/# service dns-sync status

● dns-sync.service
   Loaded: loaded (/etc/systemd/system/dns-sync.service; enabled; vendor preset: enabled)
   Active: active (exited) since Fri 2018-04-13 18:18:36 UTC; 17s ago
 Main PID: 83 (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/dns-sync.service

Apr 13 18:18:36 afns1 systemd[1]: Starting dns-sync.service...
Apr 13 18:18:36 afns1 systemd[1]: Started dns-sync.service.
Apr 13 18:18:36 afns1 systemd[1]: Started dns-sync.service.

root@afns1:/# service dns-thaw status

● dns-thaw.service
   Loaded: loaded (/etc/systemd/system/dns-thaw.service; enabled; vendor preset: enabled)
   Active: active (exited) since Fri 2018-04-13 18:18:36 UTC; 22s ago
 Main PID: 88 (code=exited, status=0/SUCCESS)

Apr 13 18:18:36 afns1 systemd[1]: Started dns-thaw.service.
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: zone reload up-to-date
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: zone reload up-to-date
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: The zone reload and thaw was successful.
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: The zone reload and thaw was successful.

root@afns1:/# exit
exit
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$
```
#### Check DNS Resolution on Orabuntu-LXC HUB Host

The DNS/DHCP container on the GRE host is now providing DNS/DHCP services to the entire Orabuntu-LXC multi-host federation of EC2 hosts as shown below.
```
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ sudo lxc-start -n afns1

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ nslookup ora66c18
Server:		127.0.0.1
Address:	127.0.0.1#53

Name:	ora66c18.urdomain1.com
Address: 10.209.53.17

orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$ sudo lxc-attach -n afns1

root@afns1:/# service dns-sync status

● dns-sync.service
   Loaded: loaded (/etc/systemd/system/dns-sync.service; enabled; vendor preset: enabled)
   Active: active (exited) since Fri 2018-04-13 18:18:36 UTC; 17s ago
 Main PID: 83 (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/dns-sync.service

Apr 13 18:18:36 afns1 systemd[1]: Starting dns-sync.service...
Apr 13 18:18:36 afns1 systemd[1]: Started dns-sync.service.
Apr 13 18:18:36 afns1 systemd[1]: Started dns-sync.service.
root@afns1:/# service dns-thaw status

● dns-thaw.service
   Loaded: loaded (/etc/systemd/system/dns-thaw.service; enabled; vendor preset: enabled)
   Active: active (exited) since Fri 2018-04-13 18:18:36 UTC; 22s ago
 Main PID: 88 (code=exited, status=0/SUCCESS)

Apr 13 18:18:36 afns1 systemd[1]: Started dns-thaw.service.
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: zone reload up-to-date
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: zone reload up-to-date
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: The zone reload and thaw was successful.
Apr 13 18:18:52 afns1 dns-thaw.sh[88]: The zone reload and thaw was successful.
root@afns1:/# exit
exit
orabuntu@ip-10-0-131-213:~/orabuntu-lxc-master/anylinux$
```
#### Verify Orabuntu-LXC HUB Host DNS Resolution

The Orabuntu-LXC HUB host also is now getting DNS resolution over the OpenvSwitch network from the LXC containerized DNS/DHCP replica on the GRE host via the GRE tunnel.

```
orabuntu@ip-10-0-130-73:~/.ssh$ nslookup ora66c18
Server:		127.0.0.1
Address:	127.0.0.1#53

Name:	ora66c18.urdomain1.com
Address: 10.209.53.17

orabuntu@ip-10-0-130-73:~/.ssh$ 

```


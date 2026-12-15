# 102. AWS resources: security groups, NFS instance and volumes

In this module I use private IPs (`172.31.x.x`) and server names in the screenshots on purpose, to make it easier to see who talks to whom. They are not reachable from the Internet. Public IPs, my own IP, my account number and resource IDs are hidden.

## Security groups (one per role)

A security group is a firewall around an instance. Instead of giving IP addresses, I allow a **source security group**: "anything that belongs to the web servers". If the web servers change IP, the rules still work.

| Group | Inbound rules | Why |
|---|---|---|
| `tooling-web-sg` | SSH 22 from My IP, HTTP 80 from anywhere | the only group open to the Internet, and only on the web port |
| `tooling-nfs-sg` | SSH 22 from My IP, NFS TCP 2049, UDP 2049, TCP 111, UDP 111 from `tooling-web-sg` | only the web servers can talk to the file server |
| `tooling-db-sg` | SSH 22 from My IP, MySQL 3306 from `tooling-web-sg` | only the web servers can talk to the database |

![web security group](images/sg-web.png)

![nfs security group](images/sg-nfs.png)

![db security group](images/sg-db.png)

The three groups in the list.

![security groups list](images/sg-list.png)

## NFS instance and its three volumes

| Resource | Choice |
|---|---|
| Name | `Tooling Nfs` |
| AMI | Red Hat Enterprise Linux 9 |
| Type | `t3.micro` (free tier) |
| Root volume | **10 GiB** (the RHEL 9 image needs at least 10 GiB) |
| Security group | `tooling-nfs-sg` |
| Extra volumes | `nfs-vol1`, `nfs-vol2`, `nfs-vol3`, 2 GiB each, gp3, same Availability Zone as the instance (`eu-north-1b`) |

My first launch failed because I kept the default 8 GiB root volume.

![launch failed, 8GB](images/err-root-size.png)

After setting 10 GiB the instance started.

![nfs instance running](images/nfs-instance.png)

Creating a volume. The Availability Zone must be the same as the instance, a volume cannot be attached across zones. I repeated this three times with the tag `Name` = `nfs-vol1`, `nfs-vol2`, `nfs-vol3`.

![create volume](images/vol-create.png)

![volumes list](images/vol-list.png)

Attaching each volume to the instance as `/dev/sdb`, `/dev/sdc`, `/dev/sdd`. Inside Linux they appear as `nvme1n1`, `nvme2n1`, `nvme3n1`.

![attach volume](images/vol-attach.png)

## Swap file

A `t3.micro` has 1 GiB of RAM and `dnf` was killed during installs, so I added a 1 GiB swap file (not permanent after a reboot, enough for this lab).

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=1024
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
free -h
```

![swap file](images/swap.png)

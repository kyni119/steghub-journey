# 102. Two EC2 instances, their security groups and the extra volumes

Goal: create the two servers of the project, `wp-web` (web tier) and `wp-db` (database tier), and the six small disks I will use for LVM.

## 1. Security groups

| Group | Inbound rules |
|---|---|
| `wp-web-sg` | SSH (22) from **my IP only**, HTTP (80) from anywhere |
| `wp-db-sg` | SSH (22) from **my IP only**, MySQL/Aurora (3306) from the **security group** `wp-web-sg` |

The source of the port 3306 rule is a group, not an IP address, so the rule still works if the private IP of the web server changes. The outbound rule is left as it is (all traffic).

I created `wp-web-sg` first, because `wp-db-sg` needs it as a source.

![wp-web-sg](images/sg-1.png)

![wp-db-sg, source of port 3306 is wp-web-sg](images/sg-2.png)

## 2. Instances

| Setting | `wp-web` | `wp-db` |
|---|---|---|
| Image | Red Hat Enterprise Linux 9 (free tier eligible) | same |
| Type | `t3.micro` | `t3.micro` |
| Security group | `wp-web-sg` | `wp-db-sg` |
| Storage | 1 root volume of 10 GiB | same |
| Region and zone | Stockholm (`eu-north-1`), zone `eu-north-1b` | same zone |

![Launch summary of wp-web](images/ec2-1.png)

![Launch summary of wp-db](images/ec2-2.png)

![The two instances running](images/ec2-3.png)

## 3. Six EBS volumes

Three volumes of 1 GiB for each server. They must be in the **same availability zone** as the instance, otherwise they cannot be attached. I gave each one a `Name` tag (`wp-web-vol1` ... `wp-db-vol3`) so I do not attach one to the wrong server.

![Create a volume: gp3, 1 GiB, same zone](images/vol-1.png)

![The tag has the key Name](images/vol-2.png)

![The six volumes, available](images/vol-3.png)

## 4. Attach the volumes

For each volume: Actions, Attach volume, choose the instance and a device name. Device names must be different on the same server (`/dev/sdb`, `/dev/sdc`, `/dev/sdd`), the other server can reuse them.

![Device name choices](images/attach-1.png)

![Attach wp-web-vol1 to wp-web as /dev/sdb](images/attach-2.png)

## Free tier check

EBS storage is billed, and counted in the 30 GiB of the free tier, **even when the instance is stopped**. My old instances from projects 01 to 05 still had their disks (5 x 8 GiB and 1 x 15 GiB), so I would have been over the limit. I terminated them, which deleted their disks.

| Storage | Size |
|---|---|
| 2 root volumes | 2 x 10 GiB |
| 6 extra volumes | 6 x 1 GiB |
| Total | 26 GiB |

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| `us-east-1`, `t2.micro` | `eu-north-1`, `t3.micro` | same as my other projects |
| SSH open to any IP | SSH from my IP only | smaller attack surface |
| Port 3306 allowed from an IP address | allowed from a security group | no dependency on a private IP |
| Ports 80 and 443 open | port 80 only | no certificate yet |
| 3 volumes of 10 GiB per server | 3 volumes of 1 GiB per server | free tier limit of 30 GiB |

## Errors and fixes

| Error | Fix |
|---|---|
| The volume tag had the same text in Key and Value | the key must be `Name`, only the value changes. With another key, the "Name" column stays empty |
| The old instances were stopped but I was still over the free tier | stopped instances keep their EBS disks. I terminated the old ones |

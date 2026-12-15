# 07. DevOps Tooling Website Solution

- [x] 101
- [x] 102
- [x] 103  (assignment)

## What I built

A three-tier website on five servers: one NFS file server, one MySQL database server and three identical web servers that share the same files and logs.

```
                   Internet (HTTP 80)
                          |
      +-------------+-------------+-------------+
      |             |             |
 tooling-web1  tooling-web2  tooling-web3     RHEL 9, Apache + PHP 8.2
      |             |             |
      +------+------+------+------+
             |                    |
   NFS (2049, 111)           MySQL (3306)
             |                    |
      Tooling Nfs            tooling-db
 RHEL 9, LVM + XFS         Ubuntu 24.04, MySQL 8
 /mnt/apps -> /var/www
 /mnt/logs -> /var/log/httpd
```

Proof: a file created on `tooling-web1` is read on `tooling-web2` and `tooling-web3`, and lives on the NFS server. The three Apache servers write their logs in the same `/mnt/logs`. The site is the same on the three public addresses, with the same accounts from the database.

## Limits of this design

Three identical web servers share the same files and the same database, so the site is consistent and can serve more visitors. It is not highly available yet: the NFS server and the database server are single points of failure (if one stops, all three web servers stop), and nothing spreads the visitors across the web servers, since each one has its own public address. A load balancer comes in the next module, and replicas of the database and of the shared storage would be the next step.

## Notes

- Self study (NFS, SAN/NAS, three tiers, plan): [101-self-study.md](101-self-study.md)
- Security groups, NFS instance, EBS volumes, swap: [102-aws-resources.md](102-aws-resources.md)
- NFS server: partitions, LVM, XFS, `fstab`, exports: [103-nfs-storage.md](103-nfs-storage.md)
- Database server: MySQL, restricted user: [104-db-server.md](104-db-server.md)
- Web servers: NFS client, Apache, PHP, SELinux enforcing: [105-web-servers.md](105-web-servers.md)
- Application deployment, browser tests, proof of sharing: [106-application-and-proof.md](106-application-and-proof.md)

## What is different from the course guide

| Guide | Mine |
|---|---|
| RedHat 8 | RedHat 9, root volume of 10 GiB (the image needs it) |
| disks of 20 GiB, `lvcreate -L 14G` | disks of 2 GiB, `-L 2G` and `-l 100%FREE` to save credits |
| SELinux disabled | SELinux kept **Enforcing**, three booleans: `httpd_use_nfs`, `httpd_can_network_connect_db`, `httpd_execmem` |
| database user open to the subnet or `%` | `'webaccess'@'172.31.32.0/255.255.240.0'` (the `/20` subnet), plus security group 3306 only from `tooling-web-sg` |
| `bind-address` not changed | set to the private IP of the database server |
| security groups by IP | security groups by source group (`tooling-web-sg`) |
| password in the guide | passwords typed hidden (`read -s`), never in a file or in this repository |
| sample `admin` account kept | deleted, I use my own admin |
| HTTP | HTTP only, HTTPS later |

## Errors and fixes

| Error | Fix |
|---|---|
| `Volume of size 8GB is smaller than snapshot` | the RHEL 9 root volume must be at least 10 GiB |
| Wrong ports in a security group (`0-65535`, UDP `11`) | corrected to TCP/UDP 2049 and 111 |
| `dnf` printed `Killed` on a 1 GiB server | added a 1 GiB swap file |
| `No match for argument: disableplugin=...` | the option needs two dashes, `--disableplugin` |
| Duplicate `/var/www` line in `fstab` | removed the second line, `mount -a` returned `0` |
| `ERROR 1064` on `GRAND ALL PRIVILEGES` | typo, the command is `GRANT` |
| A database password appeared in a screenshot | changed it with `ALTER USER` and did not use that screenshot |
| Files created by root on a web server are owned by `root` on the NFS server (I expected `nobody`) | normal, it is the effect of `no_root_squash` |
| SSH `Connection reset` or timeout | reconnected, the public IP changes after a stop and start |

## AWS cleanup

- [x] 5 instances terminated
- [x] 3 `nfs-vol` volumes deleted

# 06. Web Solution With WordPress

- [ ] 101
- [ ] 102
- [ ] 103  (assignment)

## What I built

WordPress on two separate RedHat 9 servers: a web server (Apache, PHP, WordPress) and a database server (MySQL), each with its own LVM storage.

```
Browser  -->  wp-web (Apache + PHP + WordPress)  -->  wp-db (MySQL 8.0)
              files on LVM volume /var/www/html       data on LVM volume /db
```

Proof of the three tiers: the themes are files on `wp-web`, while the tables and my post "Noel au Nigeria" are rows in MySQL on `wp-db`.

## Notes

- Self study (three-tier architecture, disks, LVM, plan of the module): [101-self-study.md](101-self-study.md)
- Two EC2 instances, security groups and the six extra volumes: [102-ec2-instances.md](102-ec2-instances.md)
- Web server storage: partitions, LVM, mounts, `/etc/fstab`: [103-web-storage.md](103-web-storage.md)
- Database server storage (same method, `db-lv` on `/db`): [104-db-storage.md](104-db-storage.md)
- Apache, PHP and WordPress files on the web server, with SELinux: [105-web-wordpress.md](105-web-wordpress.md)
- MySQL on the database server, remote access and limited user: [106-db-mysql.md](106-db-mysql.md)
- Connecting WordPress to the remote database, installation and proof: [107-connect-and-install.md](107-connect-and-install.md)

## What is different from the course guide

| Guide | Mine |
|---|---|
| disks of 10 GiB, `lvcreate -L 14G` | disks of 1 GiB, `-L 1500M` and `-l 100%FREE` (free tier) |
| same volume group name on both servers | `webdata-vg` on the web server, `dbdata-vg` on the database server |
| restore logs from `/home/recovery/logs/log/.` | `/home/recovery/logs/.` (the guide has a typo) |
| no swap | 1 GiB swap file, because `dnf` was killed on 1 GiB of RAM |
| MySQL user opened to the web server by IP | same, plus the security group only accepts port 3306 from `wp-web-sg` |
| HTTP | HTTP only, HTTPS comes in a later module |

## Errors and fixes

| Error | Fix |
|---|---|
| Volume name empty in the console list | the tag key must be `Name` |
| Old stopped instances still counted in the free tier | terminated them, their EBS volumes were counted |
| `dnf install` printed `Killed`, SSH reset | added a 1 GiB swap file |
| `No match for argument: disableplugin=...` | two dashes were missing, harmless |
| `ERROR 1045 ... using password: NO` | forgot `-p` in the `mysql` command |
| `ERROR 1064 near 'USING wordpress'` | the command is `USE wordpress;` |

## AWS cleanup

- [ ] Instances terminated
- [ ] Extra EBS volumes deleted

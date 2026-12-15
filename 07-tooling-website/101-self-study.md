# 101. Self study: storage protocols, NFS, and the plan of the module

## What I will build

A website for a team of developers (the "tooling" website), served by **three web servers** that share the **same files** and the **same database**.

```
                      Browser
                         |
        +----------------+----------------+
        |                |                |
      web1             web2             web3        (RedHat 9, Apache + PHP)
        |                |                |
        +--------+-------+--------+-------+
                 |                         |
        NFS mount (files)           MySQL (data)
                 |                         |
               nfs server                 db server
           (RedHat 9, LVM, XFS)       (Ubuntu 24.04)
```

| Server | System | Role |
|---|---|---|
| `nfs` | RedHat 9 | keeps the website files and the Apache logs, and shares them on the network |
| `db` | Ubuntu 24.04 | MySQL with the `tooling` database |
| `web1`, `web2`, `web3` | RedHat 9 | Apache and PHP, no local copy of the site: they mount the folder of the NFS server |

## Expected result

A file created from `web1` appears at once on `web2` and `web3`, because all three read the same folder on the NFS server. The three websites use the same MySQL database, so I can log in on any of them with the same user.

## Why it matters

If each web server had its own copy of the site, I would have to update every one of them after each change, and they could drift apart. With a shared folder, I change it once. This is how real teams run several web servers behind a load balancer (the next module).

## Words to remember

| Word | Simple meaning |
|---|---|
| **Block storage** | a raw disk cut in blocks, used by one server (an AWS EBS volume) |
| **File storage (NAS)** | a shared folder reachable on the network, used by many servers (NFS, SMB, AWS EFS) |
| **Object storage** | files stored as objects with an identifier, reached by an API (AWS S3) |
| **SAN** | a network that gives servers access to block storage (iSCSI, Fibre Channel) |
| **NFS** | Network File System: the protocol Linux uses to share a folder |
| **SMB** | the same idea, mostly used by Windows |
| **(S)FTP** | a protocol to transfer files, not to share a live folder |
| **iSCSI** | a protocol that carries block storage over an IP network |
| **XFS** | the file system used on the NFS server in this module (ext4 in module 06) |
| **Export** | a folder the NFS server offers to clients, listed in `/etc/exports` |

## Plan

| # | Part | What I do |
|---|---|---|
| 1 | AWS | security groups and the five instances |
| 2 | NFS server | three volumes, LVM, XFS, three mounts, NFS service, exports, ports |
| 3 | Database server | MySQL, `tooling` database, user `webaccess` |
| 4 | Web servers | NFS client, mount `/var/www`, Apache, PHP, SELinux |
| 5 | Application | clone the tooling code, connect it to the database, log in |

## Differences from the course guide

| Guide | Mine |
|---|---|
| RedHat 8 | RedHat 9 (the version available on AWS) |
| disks of 20 GiB, `lvcreate -L 14G` | smaller disks to keep the cost low (decided when I create them) |
| SELinux disabled to fix a 403 | I keep SELinux enabled and set the right context and booleans |
| password written in the guide | a password of my own, never written in the repository |

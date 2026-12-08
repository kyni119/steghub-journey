# 101. Self study: three-tier architecture, disks and LVM

## Three-tier architecture

| Layer | Role | In this project |
|---|---|---|
| Presentation | what the user sees | my browser |
| Business (application) | runs the logic | `wp-web`: Apache + PHP + WordPress |
| Data | stores the data | `wp-db`: MySQL |

Each layer is on its own machine, so each one can be secured, resized and backed up separately. Project 05 was the "web to database" link, here I build the whole chain.

## Disk management: the vocabulary

| Word | Meaning |
|---|---|
| Block device | a disk seen by Linux (`/dev/xvdb`, `/dev/nvme1n1` on newer instances) |
| Partition | a slice of a disk (`/dev/xvdb1`) |
| Filesystem | the way files are stored on a partition (`ext4`, `xfs`) |
| Mount | attach a filesystem to a folder (`/var/www/html`) |
| `/etc/fstab` | the list of mounts done at every boot |

Commands to remember:

| Command | What it does |
|---|---|
| `lsblk` | list disks and partitions as a tree |
| `df -h` | free space of every mounted filesystem |
| `du -sh <dir>` | size of a folder |
| `gdisk /dev/xvdb` | create a GPT partition (`n`, Enter x4, `w`, `y`) |
| `mkfs -t ext4 <device>` | create the filesystem (erases the device) |
| `mount <device> <dir>` / `umount <dir>` | attach / detach |
| `blkid` | show the UUID of each device (stable name, used in fstab) |
| `mount -a` | test `/etc/fstab` before a reboot |

## LVM (Logical Volume Manager)

LVM sits between the disks and the filesystems. It lets me glue several disks together and cut the result freely.

```
disk /dev/xvdb  --> partition xvdb1 --> PV  \
disk /dev/xvdc  --> partition xvdc1 --> PV   >--> VG (webdata-vg) --> LV apps-lv  --> /var/www/html
disk /dev/xvdd  --> partition xvdd1 --> PV  /                     --> LV logs-lv  --> /var/log
```

| Layer | Create | Check |
|---|---|---|
| PV (physical volume) | `pvcreate /dev/xvdb1` | `pvs` |
| VG (volume group) | `vgcreate webdata-vg /dev/xvdb1 ...` | `vgs` |
| LV (logical volume) | `lvcreate -n apps-lv -L <size> webdata-vg` | `lvs` |

Why LVM: if `apps-lv` is full, I add a disk to the VG and grow the LV without stopping the server.

## The `/var/log` trick (rsync)

Mounting a volume on a folder **hides** what was in it. So for `/var/log`:

1. `rsync -av /var/log/. /home/recovery/logs/` (backup)
2. `mount <logs-lv> /var/log` (the folder looks empty)
3. `rsync -av /home/recovery/logs/. /var/log` (restore)

## Plan: course guide vs what I plan

| Course guide | What I plan | Why |
|---|---|---|
| 3 volumes of 10 GiB per server | 3 volumes of 1 GiB per server | the free tier gives 30 GB of EBS **in total**, root disks included. The commands are identical, only the size changes |
| `lvcreate -L 14G` | sizes adapted to the VG (about half and half) | 14G does not fit in my small VG |
| `us-east-1`, `t2.micro` | Stockholm (`eu-north-1`), `t3.micro` | same as my other projects |
| SSH open to any IP | SSH from my IP only | smaller attack surface |
| MySQL user `'user'@'<web-private-ip>'`, port 3306 allowed from an IP | port 3306 allowed from the **web security group** | same idea as project 05 |
| `GRANT ALL ON wordpress.*` | same, only on the `wordpress` database | least privilege |
| Passwords written in the guide | `<my-password>`, never in a file of the repo | no secret in the repository |
| Ports 80 and 443 open to the world | port 80 only (no certificate yet) | I open only what I use |

Open points to decide before launching anything:

- RedHat (guide) or Ubuntu? RedHat gives me `dnf`, `httpd`, SELinux and `ec2-user`, which are the Red Hat family tools recruiters ask for. I must check the "Free tier eligible" label on the AMI before launching.
- Region and instance type: `eu-north-1`, `t3.micro`.

## What I will build

A real WordPress site on two separate servers, with storage that I prepare myself.

**1. Create 2 servers**
- `wp-web` serves the site.
- `wp-db` stores the data.
- Each one has its own security group, like in project 05.

**2. Prepare the storage of each server** (the new part)
- Add 3 small virtual disks (EBS) to each server.
- Partition them, then join them into one big volume with LVM.
- Cut that volume in two:
  - on the web server: one volume for the site (`/var/www/html`) and one for the logs (`/var/log`);
  - on the database server: one volume for the data (`/db`) and one for the logs (`/var/log`).
- Format, mount, and make the mounts permanent in `/etc/fstab`.
- Check with `df -h` and `lsblk`.

**3. Install the site on `wp-web`**
- Apache, PHP, then download WordPress.
- Set the SELinux rules so Apache can read the files and talk to the database.

**4. Install the database on `wp-db`**
- MySQL, a database called `wordpress` and a user limited to that database (same idea as project 05).

**5. Connect the two**
- Test the connection from the web server to the database with the `mysql` client.
- Configure `wp-config.php` so WordPress uses the remote database.
- Open port 80 and finish the install in the browser.

**6. Clean up**
- Terminate the servers **and delete the EBS volumes**, so nothing is billed.

## Expected result

A WordPress page that opens in my browser at `http://<web-public-ip>/wordpress/`. The content is stored on the other server, on a volume managed by LVM.

## Why it matters

- I design an application in layers (presentation, application, data).
- I manage storage on Linux (LVM, fstab), which is a real sysadmin task.
- I secure access between servers with security groups and a user with limited rights.

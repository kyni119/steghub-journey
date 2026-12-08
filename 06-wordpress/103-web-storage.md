# 103. Web server: storage with LVM

Goal: give the web server two separate storage areas, one for the website (`/var/www/html`) and one for the logs (`/var/log`), built from three small extra disks.

## The idea in one picture

```
3 disks of 1 GiB        1 partition each        LVM                       2 volumes          Mounted on
nvme1n1  ------------>  nvme1n1p1  ---> PV \
nvme2n1  ------------>  nvme2n1p1  ---> PV  >--> VG webdata-vg (3 GiB) -->  apps-lv (1.5 GiB) --> /var/www/html
nvme3n1  ------------>  nvme3n1p1  ---> PV /                         -->  logs-lv (1.5 GiB) --> /var/log
```

## Steps

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Created 6 EBS volumes of 1 GiB in the same zone as the servers, attached 3 to each | AWS console | a volume can only be attached in the zone of its instance |
| 2 | Connected as `ec2-user` (RedHat) | `ssh -i <key>.pem ec2-user@<public-ip>` | RedHat uses `ec2-user`, not `ubuntu` |
| 3 | Looked at the disks | `lsblk`, `df -h` | on this instance type the new disks are `nvme1n1`, `nvme2n1`, `nvme3n1`, not `xvdb`... |
| 4 | Added a 1 GiB swap file | `dd`, `chmod 600`, `mkswap`, `swapon` | 1 GiB of RAM was not enough for `dnf`, it got `Killed` |
| 5 | Created one partition on each disk | `sudo gdisk /dev/nvme1n1` then `n`, Enter x4, `w`, `y` | LVM works on partitions |
| 6 | Marked the 3 partitions as physical volumes | `sudo pvcreate /dev/nvme1n1p1` (and `2`, `3`), `sudo pvs` | prepares them for LVM |
| 7 | Grouped them in one volume group | `sudo vgcreate webdata-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1`, `sudo vgs` | one big pool of about 3 GiB |
| 8 | Cut two logical volumes | `sudo lvcreate -n apps-lv -L 1500M webdata-vg`, `sudo lvcreate -n logs-lv -l 100%FREE webdata-vg`, `sudo lvs` | one for the site, one for the logs |
| 9 | Formatted them | `sudo mkfs -t ext4 /dev/webdata-vg/apps-lv` (and `logs-lv`) | a volume needs a filesystem before it can hold files |
| 10 | Created the folders | `sudo mkdir -p /var/www/html /home/recovery/logs` | mount point and backup place |
| 11 | Mounted the site volume | `sudo mount /dev/webdata-vg/apps-lv /var/www/html` | |
| 12 | Backed up the logs, mounted the log volume, restored | `sudo rsync -av /var/log/. /home/recovery/logs/`, `sudo mount /dev/webdata-vg/logs-lv /var/log`, `sudo rsync -av /home/recovery/logs/. /var/log`, `sudo restorecon -R /var/log` | mounting hides what was in the folder, so I copy it first |
| 13 | Made the mounts permanent | two lines added to `/etc/fstab` with the UUID of each volume | otherwise the mounts disappear at reboot |
| 14 | Tested | `sudo mount -a` (no output = OK), `sudo systemctl daemon-reload`, `df -h` | an error in `fstab` could stop the server from booting |

## Screenshots

The six volumes and their attachment are in [102-ec2-instances.md](102-ec2-instances.md). Here, everything is done in the terminal of `wp-web`. The host name of the server and my IP are hidden.

**Look at the disks (step 3).** `nvme0n1` is the system disk. `nvme1n1`, `nvme2n1` and `nvme3n1` are my three new disks, with no partition and no mount point.

![lsblk and df -h](images/web-1.png)

**Swap (step 4).** The first `dnf install` ended with `Killed` and the SSH connection dropped: not enough RAM.

![dnf killed, connection reset](images/web-swap-err.png)

I added a 1 GiB swap file, then ran `dnf` again. `free -h` shows `Swap: 1.0Gi`.

![swap file created](images/web-swap.png)

**Partition (step 5).** One partition on each disk with `gdisk`.

![gdisk on nvme1n1](images/web-gdisk.png)

![lsblk after the three partitions](images/web-parts.png)

**LVM (steps 6 to 8).** Install `lvm2`, create the physical volumes and the volume group, then the two logical volumes.

![lvm2 installed](images/web-lvm-1.png)

![pvcreate, pvs, vgcreate, vgs](images/web-lvm-2.png)

![lvcreate and lvs](images/web-lv.png)

**Format (step 9).**

![mkfs ext4 on the two logical volumes](images/web-mkfs.png)

**Mount (steps 10 to 12).**

![apps-lv mounted on /var/www/html](images/web-mount-1.png)

![rsync backup of /var/log, mount of logs-lv, restore](images/web-rsync.png)

![restorecon and df -h with both mounts](images/web-mount-2.png)

**Permanent mounts (steps 13 and 14).** The two new lines are at the bottom of `/etc/fstab`. `sudo mount -a` printed nothing, so the file is correct.

![/etc/fstab, mount -a and df -h](images/web-fstab.png)

## Words to remember

| Word | Meaning |
|---|---|
| PV (physical volume) | a partition prepared for LVM |
| VG (volume group) | the pool made of several PV |
| LV (logical volume) | a slice cut from the VG, this is what I format and mount |
| UUID | unique and stable identifier of a volume, used in `fstab` |
| swap | a file on disk used as extra memory when the RAM is full |

## Differences from the course guide

| Guide | Mine |
|---|---|
| `/dev/xvdb`, `xvdc`, `xvdd` | `/dev/nvme1n1`, `nvme2n1`, `nvme3n1` |
| disks of 10 GiB, `lvcreate -L 14G` | disks of 1 GiB, `-L 1500M` and `-l 100%FREE` |
| UUID copied by hand into `fstab` | UUID read by `blkid -s UUID -o value` inside the command |
| no `restorecon` | `restorecon -R /var/log` after the restore (SELinux labels) |
| no swap | 1 GiB swap file |

## Result

`df -h` shows `/var/www/html` on `webdata--vg-apps--lv` and `/var/log` on `webdata--vg-logs--lv`, each about 1.5 GiB.

## Errors and fixes

| Error | Fix |
|---|---|
| `dnf install` ended with `Killed` and the SSH session dropped | not enough RAM on a `t3.micro`. I added a 1 GiB swap file and ran `dnf` with `--disableplugin=subscription-manager` |
| `Unable to read consumer identity` | only a warning, RedHat is not registered. Packages come from the AWS repository, nothing to do |

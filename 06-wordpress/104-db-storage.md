# 104. Database server: storage with LVM

Same method as the web server ([103-web-storage.md](103-web-storage.md)), with two differences: the data volume is called `db-lv` and is mounted on `/db`, and the volume group is called `dbdata-vg` so I do not mix up the two servers.

```
3 disks of 1 GiB      1 partition each      LVM                        2 volumes           Mounted on
nvme1n1  --------->   nvme1n1p1  ---> PV \
nvme2n1  --------->   nvme2n1p1  ---> PV  >--> VG dbdata-vg (3 GiB) --> db-lv (1.5 GiB)   --> /db
nvme3n1  --------->   nvme3n1p1  ---> PV /                         --> logs-lv (1.5 GiB) --> /var/log
```

## Steps

| # | What I did | Command |
|---|---|---|
| 1 | Connected to `wp-db` (its public IP had changed after the stop and start) | `ssh -i <key>.pem ec2-user@<public-ip>` |
| 2 | Added a 1 GiB swap file | `sudo dd if=/dev/zero of=/swapfile bs=1M count=1024`, `chmod 600`, `mkswap`, `swapon`, `free -h` |
| 3 | Looked at the disks | `lsblk` |
| 4 | Created one partition on each disk | `sudo gdisk /dev/nvme1n1` then `n`, Enter x4, `w`, `y` (same for `nvme2n1`, `nvme3n1`) |
| 5 | Created the physical volumes and the volume group | `sudo pvcreate /dev/nvme1n1p1` (and `2`, `3`), `sudo vgcreate dbdata-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1` |
| 6 | Cut the two logical volumes | `sudo lvcreate -n db-lv -L 1500M dbdata-vg`, `sudo lvcreate -n logs-lv -l 100%FREE dbdata-vg` |
| 7 | Formatted them | `sudo mkfs -t ext4 /dev/dbdata-vg/db-lv` (and `logs-lv`) |
| 8 | Mounted `db-lv` on `/db` | `sudo mkdir -p /db /home/recovery/logs`, `sudo mount /dev/dbdata-vg/db-lv /db` |
| 9 | Backed up the logs, mounted `logs-lv`, restored | `rsync -av /var/log/. /home/recovery/logs/`, `mount /dev/dbdata-vg/logs-lv /var/log`, `rsync -av /home/recovery/logs/. /var/log`, `restorecon -R /var/log` |
| 10 | Made the mounts permanent | two lines in `/etc/fstab` with the UUIDs read by `blkid` |
| 11 | Tested | `sudo mount -a` printed nothing and its exit code was `0` |

## Screenshots

**Swap and disks.** `free -h` shows `Swap: 1.0Gi`. The three new disks have the same names as on the web server.

![swap](images/db-swap.png)

![lsblk before partitioning](images/db-lsblk.png)

**Partitions.**

![gdisk on nvme1n1](images/db-gdisk.png)

![lsblk after the three partitions](images/db-parts.png)

**LVM.** The partitions show `1023M` in `lsblk` because the first 1 MiB of a disk is kept for the GPT partition table and its alignment (the first sector is 2048), and a few KiB at the end hold a backup copy of the table. LVM then shows about 1022 MiB per physical volume.

![physical volumes](images/db-pvs.png)

![volume group dbdata-vg](images/db-vgs.png)

![logical volumes db-lv and logs-lv](images/db-lvs.png)

**Format.**

![mkfs ext4](images/db-mkfs.png)

**Mount.**

![db-lv mounted on /db](images/db-mount-1.png)

![restorecon and df -h with both mounts](images/db-mount-2.png)

**Permanent mounts.**

![lines added to /etc/fstab](images/db-fstab-1.png)

![/etc/fstab](images/db-fstab-2.png)

![mount -a, exit code 0](images/db-mount-a.png)

## Differences from the course guide

| Guide | Mine |
|---|---|
| volume group `webdata-vg` on both servers | `dbdata-vg` on the database server, to tell them apart |
| `lvcreate -L 14G`, disks of 10 GiB | `-L 1500M` and `-l 100%FREE`, disks of 1 GiB |
| restore with `rsync -av /home/recovery/logs/log/. /var/log` | `rsync -av /home/recovery/logs/. /var/log` (the `log` folder does not exist, the guide has a typo) |
| UUIDs copied by hand | UUIDs read by `blkid -s UUID -o value` inside the command |

## Errors and fixes

| Error | Fix |
|---|---|
| `No match for argument: disableplugin=subscription-manager` | the two dashes were missing: the option is `--disableplugin`. It did not matter, `gdisk` was already installed |

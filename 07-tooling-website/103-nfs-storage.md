# 103. NFS server: LVM storage and exports

Everything in this note is done on `Tooling Nfs`.

## Storage steps

Analogy: the disk is a field. A partition fences a plot, a physical volume (PV) is the label on the plot, the volume group (VG) is one big common reserve made of all plots, and a logical volume (LV) is a slice cut from the reserve, whatever the size of each disk. XFS puts shelves in the slice, and mounting is the door to enter it.

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Saw the three new disks | `lsblk` | they are `nvme1n1`, `nvme2n1`, `nvme3n1`, 2 GiB each, without mount point |
| 2 | Made one partition on each disk | `sudo gdisk /dev/nvme1n1` then `n`, Enter x4, `w`, `y` (same for the other two) | one clean GPT partition per disk |
| 3 | Marked them as physical volumes | `sudo pvcreate /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1`, `sudo pvs` | LVM can now use them |
| 4 | Grouped them | `sudo vgcreate webdata-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1`, `sudo vgs` | one pool of about 6 GiB |
| 5 | Cut three logical volumes | `sudo lvcreate -n lv-apps -L 2G webdata-vg`, `lv-logs -L 2G`, `lv-opt -l 100%FREE`, `sudo lvs` | `apps` for the site, `logs` for Apache logs, `opt` for later use |
| 6 | Formatted them in XFS | `sudo mkfs.xfs /dev/webdata-vg/lv-apps` (and `lv-logs`, `lv-opt`) | RHEL default file system |
| 7 | Mounted them | `sudo mkdir /mnt/apps /mnt/logs /mnt/opt`, `sudo mount /dev/webdata-vg/lv-apps /mnt/apps` ... , `df -h` | to use them |
| 8 | Made the mounts permanent | `echo "UUID=$(sudo blkid -s UUID -o value /dev/webdata-vg/lv-apps) /mnt/apps xfs defaults 0 0" \| sudo tee -a /etc/fstab` (same for logs and opt) | survive a reboot, by UUID |
| 9 | Checked the fstab | `sudo systemctl daemon-reload`, `sudo mount -a ; echo $?` | `0` means no error |

![lsblk, three new disks](images/lsblk-1.png)

![gdisk and partitions](images/gdisk.png)

![physical volumes](images/pvs.png)

![volume group](images/vgs.png)

![logical volumes](images/lvs.png)

![mkfs.xfs](images/mkfs.png)

![mounts](images/mount.png)

![fstab](images/fstab.png)

## NFS server

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Installed and started NFS | `sudo dnf install nfs-utils -y --disableplugin=subscription-manager`, `sudo systemctl enable --now nfs-server`, `sudo systemctl status nfs-server` | the file server |
| 2 | Opened the folders to every user | `sudo chown -R nobody:nobody /mnt/apps /mnt/logs /mnt/opt`, `sudo chmod -R 777 ...` | the web servers write here |
| 3 | Exported to the subnet | `/etc/exports` with `/mnt/apps 172.31.32.0/20(rw,sync,no_all_squash,no_root_squash)` (same for logs and opt) | only machines of the subnet can mount |
| 4 | Applied | `sudo exportfs -arv`, `rpcinfo -p \| grep nfs` | NFS listens on port 2049 |

The subnet `172.31.32.0/20` is the range of my default VPC subnet, I read it in the VPC console.

![nfs server running](images/nfs-service.png)

![owner and permissions](images/nfs-perms.png)

![exports and rpcinfo](images/exports.png)

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| RHEL 8, disks of 20 GiB, `lvcreate -L 14G` | RHEL 9, disks of 2 GiB, `-L 2G` and `-l 100%FREE` | free tier credits |
| exports to the subnet CIDR, security group open on all NFS ports | exports to the subnet, security group only from `tooling-web-sg` on 2049 and 111 | two protections instead of one |

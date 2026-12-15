# 105. Web servers: NFS client, Apache, PHP and SELinux

I did this fully on `tooling-web1`, then repeated the same commands on `tooling-web2` and `tooling-web3`. Three identical RHEL 9 `t3.micro` instances with `tooling-web-sg`, user `ec2-user`.

## Steps

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Added a 1 GiB swap file | same four commands as in note 102 | `dnf` was killed on 1 GiB of RAM |
| 2 | Installed the NFS client | `sudo dnf install nfs-utils nfs4-acl-tools -y --disableplugin=subscription-manager` | to mount the file server |
| 3 | Mounted the site folder | `sudo mkdir /var/www`, `sudo mount -t nfs -o rw,nosuid 172.31.32.180:/mnt/apps /var/www`, `df -h` | `/var/www` is now on the NFS server |
| 4 | Mounted the logs folder | `sudo mkdir -p /var/log/httpd`, `sudo mount -t nfs ... 172.31.32.180:/mnt/logs /var/log/httpd` | all Apache logs in one place |
| 5 | Made both mounts permanent | two lines in `/etc/fstab`: `172.31.32.180:/mnt/apps /var/www nfs defaults 0 0` and `172.31.32.180:/mnt/logs /var/log/httpd nfs defaults 0 0`, then `sudo systemctl daemon-reload` and `sudo mount -a ; echo $?` | survive a reboot |
| 6 | Installed PHP 8.2 and Apache | `sudo dnf module reset php -y`, `sudo dnf module enable php:8.2 -y`, `sudo dnf install httpd php php-fpm php-mysqlnd php-gd php-curl php-opcache -y` | the web tier |
| 7 | Allowed what the site needs, with SELinux still **Enforcing** | `sudo setsebool -P httpd_use_nfs 1`, `httpd_can_network_connect_db 1`, `httpd_execmem 1` | Apache may read NFS, reach the database and run PHP |
| 8 | Started the services | `sudo systemctl enable --now httpd php-fpm`, `getenforce`, `systemctl is-active httpd php-fpm` | `Enforcing`, `active`, `active` |
| 9 | Tested the NFS link | `sudo touch /var/www/test.txt` on web1, `ls -l /mnt/apps` on the NFS server | the file created on a web server is on the NFS server |

![web1 instance](images/web1-launch.png)

![web1 swap](images/web1-swap.png)

![web1 NFS mount](images/web1-mount.png)

![web1 fstab](images/web1-fstab.png)

![web1 PHP and Apache](images/web1-php.png)

![web1 SELinux and Apache](images/web1-selinux.png)

The test file created on `web1` appears on the NFS server.

![file seen on the NFS server](images/nfs-share-test.png)

`web2` and `web3`: same result, mounts at `0`, swap, SELinux `Enforcing`, services `active`, and the site files already visible in `/var/www/html` without copying anything.

![web2 NFS and swap](images/web2-mount.png)

![web3 services and files](images/web3-apache.png)

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| `setenforce 0` and SELinux disabled to remove the 403 | SELinux stays **Enforcing**, 3 booleans set | a security feature is not removed to make a site work |
| RHEL 8 | RHEL 9, PHP 8.2 from the module stream | the version offered by AWS |
| one mount line | both `/var/www` and `/var/log/httpd` in `fstab` | after a reboot the web server works alone |

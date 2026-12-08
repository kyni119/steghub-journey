# 105. Web server: Apache, PHP and WordPress files

Everything in this note is done on `wp-web`.

## Steps

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Chose the PHP version from the Red Hat repository | `sudo dnf module reset php -y`, `sudo dnf module enable php:8.2 -y` | RedHat 9 provides PHP 8.2 as a module, so no third-party repository is needed |
| 2 | Installed Apache and PHP | `sudo dnf install httpd php php-mysqlnd php-fpm php-json wget -y` | `php-mysqlnd` lets PHP talk to MySQL |
| 3 | Started them and enabled them at boot | `sudo systemctl enable --now httpd`, `sudo systemctl enable --now php-fpm` | `--now` starts the service immediately |
| 4 | Checked Apache | `sudo systemctl status httpd`, `curl -I http://localhost`, then the public IP in a browser | port 80 is already open in `wp-web-sg` |
| 5 | Downloaded WordPress and checked it | `wget https://wordpress.org/latest.tar.gz`, `wget .../latest.tar.gz.sha1`, `echo "$(cat latest.tar.gz.sha1)  latest.tar.gz" \| sha1sum -c -` | the checksum proves the file is the one published by WordPress |
| 6 | Copied it into the web root | `tar xzf latest.tar.gz`, `sudo cp -R wordpress /var/www/html/` | the site is served at `/wordpress/` |
| 7 | Gave the files to Apache | `sudo chown -R apache:apache /var/www/html/wordpress` | Apache runs as the user `apache` |
| 8 | Set the SELinux label (permanent) | `sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/wordpress(/.*)?"`, `sudo restorecon -R /var/www/html/wordpress` | SELinux only lets Apache write where the label allows it |
| 9 | Allowed Apache to connect to a database | `sudo setsebool -P httpd_can_network_connect_db 1` | needed for the remote MySQL server. `-P` makes it permanent |

## Screenshots

PHP 8.2 and Apache are installed.

![php -v and httpd -v](images/httpd-1.png)

Apache is running and listens on port 80.

![systemctl status httpd](images/httpd-2.png)

`403 Forbidden` is normal here: the web root has no `index.html` yet.

![curl -I http://localhost](images/httpd-3.png)

The default Red Hat page, from my browser: the port 80 rule works.

![Red Hat test page](images/httpd-4.png)

WordPress downloaded, checksum `OK`, files in `/var/www/html/wordpress`.

![wget, sha1sum and ls](images/wp-1.png)

SELinux is `Enforcing` and the files have the `httpd_sys_rw_content_t` label.

![chown, semanage, restorecon, setsebool, ls -Z](images/wp-2.png)

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| `yum update` of the whole system | skipped | heavy for 1 GiB of RAM, and not needed here |
| EPEL and Remi repositories for PHP 8.2 | `dnf module enable php:8.2` | official Red Hat repository, nothing third-party on the server |
| WordPress downloaded in the home folder, `rm -rf` of the archive | downloaded in `/tmp`, checksum verified | the file is checked and nothing is left behind |
| `chcon` for the SELinux label | `semanage fcontext` + `restorecon` | `chcon` can be undone by a relabel, this is permanent |
| `setsebool -P httpd_can_network_connect=1` | `httpd_can_network_connect_db` | allows only database connections, not every outgoing connection |

## Errors and fixes

| Error | Fix |
|---|---|
| `No match for argument: disableplugin=subscription-manager` | two dashes are needed: `--disableplugin`. Harmless here, the package was already installed |
| `curl` returns `403 Forbidden` | not an error: the web root is empty, Apache has nothing to show except its default page |

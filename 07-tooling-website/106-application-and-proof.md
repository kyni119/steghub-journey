# 106. The application and the proof that it is shared

## Deploy the site once

I did this only on `tooling-web1`, because `/var/www` is the NFS folder: all web servers see the result.

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Cloned the site | `cd ~ && git clone https://github.com/darey-io/tooling.git` | the PHP application used for this project |
| 2 | Copied the web files | `sudo cp -R tooling/html/. /var/www/html/`, `ls /var/www/html` | lands on the NFS server, so on all three servers |
| 3 | Pointed the code to my database | `read -s -p "Mot de passe webaccess : " DBPASS` then `sudo sed -i` on line 5 of `/var/www/html/functions.php`, then `unset DBPASS` | the file originally points to a database host that does not exist here. The password is typed hidden, never written in a command, I displayed the line with `***` instead of the password |
| 4 | Loaded the tables | `mysql -h 172.31.37.220 -u webaccess -p -D tooling < ~/tooling/tooling-db.sql`, `SHOW TABLES;` | creates the table `users` |
| 5 | Looked at the table | `DESCRIBE users;`, `SELECT id, username, user_type FROM users;` | the file contained one default `admin` user |
| 6 | Created my own admin | `INSERT INTO users (username, password, email, user_type, status) VALUES ('siteadmin', MD5('...'), ...)` using `read -s` for the password | I log in with my own account |

![clone and copy](images/web1-clone.png)

![line 5 of functions.php, password hidden](images/web1-config.png)

![database import and users table](images/web1-import.png)

## Test in the browser

`http://<public-ip>/login.php` on each server, signed in as my own admin. The same page and the same account on all three servers.

![web1 login](images/site-web1-login.png)

![web1 admin page](images/site-web1-admin.png)

![web2](images/site-web2.png)

![web3](images/site-web3.png)

The five instances running together.

![five instances](images/instances-5.png)

## Proof that the three servers share the same files and logs

1. On `web1`: `echo "created on web1" | sudo tee /var/www/html/shared-test.txt`.
2. On `web2` and `web3`: `cat /var/www/html/shared-test.txt` shows `created on web1`.
3. On the NFS server: `ls -l /mnt/apps/html/shared-test.txt`, the file really lives there. The owner is `root`, not `nobody`, because of `no_root_squash` (root on a web server stays root on the NFS server).
4. On the NFS server: `ls -l /mnt/logs` shows `access_log` and `error_log`, written by the three Apache servers together.

![created on web1](images/proof-create.png)

![read on web2](images/proof-web2.png)

![read on web3](images/proof-web3.png)

![stored on the NFS server](images/proof-nfs.png)

![shared logs](images/proof-logs.png)

## Cleaning the default account

The `admin` user of the sample database has a password that is public on GitHub, so I deleted it once my own admin worked:

```sql
DELETE FROM users WHERE username='admin';
SELECT id, username, user_type FROM users;
```

![only my admin is left](images/cleanup-admin.png)

I also removed the test file with `sudo rm /var/www/html/shared-test.txt`.

## Limits I know about

- The site runs on HTTP only. A certificate comes in a later module.
- Passwords in this sample application are stored as MD5, which is weak. It is a training application, not something to expose with real users.

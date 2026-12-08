# 106. Database server: MySQL, database and user

Everything in this note is done on `wp-db`.

## Steps

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Installed MySQL 8.0 and started it | `sudo dnf install mysql-server -y`, `sudo systemctl enable --now mysqld`, `sudo systemctl status mysqld` | the database tier |
| 2 | Saw where it listens | `sudo ss -ltnp \| grep 3306` | by default it listens on every address (`*:3306`) |
| 3 | Limited it to the private IP of the server | added `bind-address=<db-private-ip>` and `mysqlx-bind-address=127.0.0.1` to `/etc/my.cnf.d/mysql-server.cnf`, then `sudo systemctl restart mysqld` | second protection after the security group: MySQL is never reachable from the Internet |
| 4 | Created the database | `CREATE DATABASE wordpress CHARACTER SET utf8mb4;` | where WordPress stores its data |
| 5 | Created a user that can only connect from the web server | `CREATE USER 'wp_user'@'<web-private-ip>' IDENTIFIED BY '<my-password>';` | least privilege |
| 6 | Gave it rights on this database only | `GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'<web-private-ip>';`, `FLUSH PRIVILEGES;`, `SHOW GRANTS FOR ...;` | WordPress must create its tables, so `ALL`, but only on `wordpress` |

## Screenshots

MySQL 8.0 is running. Before the change, it listens on all addresses.

![mysqld status and ss](images/mysql-1.png)

After `bind-address`, port 3306 only listens on the private IP and port 33060 on `127.0.0.1`.

![bind-address and ss](images/mysql-2.png)

The database, the user and its grants. `USAGE ON *.*` means no global right.

![database and user](images/mysql-3.png)

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| MySQL listens everywhere | `bind-address` set to the private IP | not reachable from the Internet even if a security group is wrong |
| Rule of port 3306 from the `/32` of the web server | rule from the security group `wp-web-sg` | the rule does not depend on a private IP |
| Password written in the guide | `<my-password>`, chosen by me, never written in the repository | no secret in GitHub |

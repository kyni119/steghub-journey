# 104. Database server: MySQL on Ubuntu

Everything in this note is done on `tooling-db` (Ubuntu 24.04, `t3.micro`, security group `tooling-db-sg`, user `ubuntu`).

## Steps

| # | What I did | Command | Why |
|---|---|---|---|
| 1 | Launched the instance with `tooling-db-sg` | console | port 3306 only from the web servers |
| 2 | Installed and checked MySQL | `sudo apt update`, `sudo apt install mysql-server -y`, `sudo systemctl status mysql --no-pager` | the database tier |
| 3 | Limited MySQL to the private IP | `sudo sed -i "s/^bind-address.*/bind-address = $IP/" /etc/mysql/mysql.conf.d/mysqld.cnf` (with `IP=$(hostname -I \| awk '{print $1}')`), `sudo systemctl restart mysql` | by default it listens on `127.0.0.1` only, the web servers could not reach it |
| 4 | Checked the ports | `sudo ss -ltnp \| grep -E '3306\|33060'` | 3306 on the private IP, 33060 (X protocol) stays on `127.0.0.1` |
| 5 | Created the database | `CREATE DATABASE tooling;` | where the site stores its users |
| 6 | Created a user for the web servers only | `CREATE USER 'webaccess'@'172.31.32.0/255.255.240.0' IDENTIFIED BY '<my-password>';` | the subnet `/20` written as address plus netmask |
| 7 | Gave it rights on this database only | `GRANT ALL PRIVILEGES ON tooling.* TO 'webaccess'@'172.31.32.0/255.255.240.0'; FLUSH PRIVILEGES;` | least privilege |

![db instance](images/db-launch.png)

![mysql running](images/db-status.png)

![bind-address and listening ports](images/db-bind.png)

Why `172.31.32.0`? My default subnet is `172.31.32.0/20`. MySQL does not accept the `/20` notation in a host name, so the same range is written with its netmask `255.255.240.0`. Any server of the subnet can use the account, nobody else.

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| user `'webaccess'@'%'`-style or an IP of the subnet | `'webaccess'@'172.31.32.0/255.255.240.0'` | not reachable from outside the subnet |
| MySQL listens on every address | `bind-address` set to the private IP | second protection after the security group |
| password written in the guide | `<my-password>`, chosen by me | no secret in GitHub |

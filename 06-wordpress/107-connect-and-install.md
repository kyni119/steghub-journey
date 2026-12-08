# 107. Connect WordPress to the remote database and install the site

## Steps

| # | Where | What I did | Command |
|---|---|---|---|
| 1 | `wp-web` | installed the MySQL client | `sudo dnf install mysql -y` (the package is `mysql`, the command is `mysql`) |
| 2 | `wp-web` | tested the connection to the database server | `mysql -u wp_user -p -h <db-private-ip>`, then `SHOW DATABASES;` |
| 3 | `wp-web` | created the WordPress configuration file | `sudo cp wp-config-sample.php wp-config.php`, `sudo chown apache:apache`, `sudo chmod 640` |
| 4 | `wp-web` | set the four database settings | `sudo nano /var/www/html/wordpress/wp-config.php`: `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` |
| 5 | browser | opened `http://<public-ip>/wordpress/` and ran the installer | site title, admin account, strong password |
| 6 | browser | logged in, published a first post | |
| 7 | `wp-web` and `wp-db` | proved where each thing is stored | `ls .../wp-content/themes`, `SHOW TABLES FROM wordpress;`, `SELECT ... FROM wordpress.wp_posts;` |

## Screenshots

From the web server, `wp_user` connects to the database server and sees only the `wordpress` database (plus two information schemas): its rights are limited.

![mysql client from the web server](images/conn-1.png)

The four database settings in `wp-config.php` (the password is not shown).

![wp-config.php](images/conn-2.png)

The WordPress dashboard after the installation.

![dashboard](images/site-1.png)

My first post, published, on the home page.

![home page with my post](images/site-2.png)

## Proof of the three tiers

The **files** (code and themes, from the downloaded archive) are on the web server:

![themes folder on wp-web](images/proof-1.png)

The **data** (tables, pages, posts, created by the installer) are in MySQL on the database server:

![tables of the wordpress database](images/proof-2.png)

My post is in the database, on the other server:

![post stored in wp_posts](images/proof-3.png)

## Errors and fixes

| Error | Fix |
|---|---|
| `ERROR 1045 (28000): Access denied for user ... (using password: NO)` | I forgot `-p`, so no password was sent |
| `ERROR 1064 ... near 'USING wordpress'` | the command is `USE wordpress;` |

## Security notes

- `wp_user` has rights only on `wordpress`, and only from the web server.
- The password is in `wp-config.php` on the server (`chmod 640`, owner `apache`), never in the repository.
- The site runs over HTTP: the admin password is not encrypted on the network. HTTPS is for a later project.

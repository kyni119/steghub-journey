# 105. HTTPS with Certbot and Let's Encrypt

## Install Certbot

```bash
sudo systemctl status snapd --no-pager | head -n 4
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
certbot --version
```

![Certbot installed](images/certbot-install.png)

## Ask the certificate

```bash
sudo certbot --nginx -d kadioload.abrdns.com -d www.kadioload.abrdns.com
```

Certbot asked for my e-mail (for the expiry alerts), the terms of service, and whether to share the address with a foundation. Let's Encrypt then checks that I control the domain: it calls `http://<domain>/...` on port 80, which my security group leaves open. Certbot then edits `lb.conf` itself.

Result: `Successfully received certificate`, then `Successfully deployed certificate` for both names. The certificate expires after 90 days, and Certbot set up a scheduled task to renew it.

![Certificate issued](images/certbot-cert.png)

## Redirect from HTTP to HTTPS

```bash
curl -I http://kadioload.abrdns.com
```

The answer is `301 Moved Permanently` with `Location: https://kadioload.abrdns.com/`: whoever opens the site with `http://` is sent to `https://`.

![Redirect](images/redirect.png)

## The padlock

In the browser, `https://kadioload.abrdns.com` shows the padlock and "Connection is secure". The certificate viewer shows: issued to `kadioload.abrdns.com`, issued by Let's Encrypt, valid from 21 December 2026 to 21 March 2027.

![Padlock](images/padlock.png)

![Certificate](images/certificate.png)

## Automatic renewal

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep -i certbot
```

- `--dry-run` simulates a renewal without changing anything: `all simulated renewals succeeded`.
- The snap version of Certbot installs its own timer, `snap.certbot.renew.timer`. It runs twice a day and renews the certificate only when it is close to its end.

![Dry run and timer](images/renew-dry-run.png)

The guide also adds a cron line. It is not needed with the timer, and the line of the guide is wrong:

```
* */12 * * *   root /usr/bin/certbot renew > /dev/null 2>&1
```

- A crontab line has five time fields: minute, hour, day of the month, month, day of the week. `* */12` means "every minute, during hours 0 and 12": 120 runs a day.
- `root` belongs to the system file `/etc/cron.d`, not to the crontab of a user.

The correct line for a user crontab would be `0 */12 * * * /usr/bin/certbot renew -q` (at minute 0, every 12 hours).

## SSL termination

The traffic is encrypted between the visitor and `nginx-lb`. Nginx decrypts it, and talks plain HTTP to the web servers, over the private network. The certificate is in one place only, and the web servers know nothing about HTTPS.

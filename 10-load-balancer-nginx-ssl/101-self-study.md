# 101. Self study: Nginx load balancer, DNS records, SSL/TLS

## What I will build

The same idea as module 08 (one address in front of two web servers), with **Nginx** instead of Apache, and with two additions: a **real domain name** and **HTTPS** (the padlock).

```
   Browser  --https://<my-domain>-->  nginx-lb   (Ubuntu 24.04, Nginx, Elastic IP)
                                         |  port 443 -> decrypts -> plain HTTP
                              +----------+----------+
                              |                     |
                            web1                  web2     (Ubuntu 24.04, Apache)
```

| Server | System | Role |
|---|---|---|
| `nginx-lb` | Ubuntu 24.04 | load balancer, holds the certificate, has a fixed public address (Elastic IP) |
| `ng-web1`, `ng-web2` | Ubuntu 24.04 | two web servers, each with a page showing its own name |

## Expected result

- `http://<my-domain>` answers, and the page alternates between `web1` and `web2`.
- `https://<my-domain>` shows a padlock and a valid certificate from Let's Encrypt.
- `http://` is redirected to `https://`.
- `certbot renew --dry-run` succeeds, so the certificate renews by itself.

## Why it matters

A site without HTTPS is shown as "Not secure" by the browsers, and everything (passwords, forms) travels in clear text. With a certificate, the traffic between the visitor and the load balancer is encrypted, and the visitor knows he talks to the real server. The load balancer does the encryption work in one place (**SSL/TLS termination**), so the web servers stay simple.

## Words to remember

| Word | Simple meaning |
|---|---|
| **Nginx** | a web server that is very often used as a load balancer or reverse proxy |
| **upstream** | in Nginx, the group of backend servers |
| **proxy_pass** | send the request to the upstream |
| **Domain name** | a readable name (`site.example.net`) that points to an IP address |
| **DNS** | the phone book of the Internet: name to IP address |
| **Elastic IP** | a public IP address of AWS that does not change when the instance is stopped and started |
| **TLS / SSL** | the encryption of HTTP, which gives HTTPS. TLS is the modern name, people still say SSL |
| **Certificate** | a file that proves "this key belongs to this domain", signed by an authority |
| **Let's Encrypt** | a free certificate authority |
| **Certbot** | the tool that asks Let's Encrypt for a certificate and installs it in Nginx |
| **SSL termination** | the load balancer decrypts HTTPS, then talks plain HTTP to the backends |

## DNS records (self study)

| Record | What it does | Example |
|---|---|---|
| **A** | name to an IPv4 address | `site.example.net -> 203.0.113.10` |
| **AAAA** | name to an IPv6 address | |
| **CNAME** | a name that is an alias of another name | `www -> site` |
| **MX** | where to deliver the mail of the domain | |
| **TXT** | free text, used for checks (SPF, domain verification) | |
| **NS** | which servers answer for the domain | |
| **SOA** | administrative data of the zone | |
| **PTR** | IP address to name (reverse lookup) | |
| **CAA** | which authorities may issue certificates for the domain | |
| **SRV** | where a given service is (SIP, XMPP) | |
| **DNSKEY, DS, RRSIG** | DNSSEC: signatures that prove the answers are authentic | |

Each record has a **type**, a **name**, a **value** and a **TTL** (how long the answer may be kept in cache). In this project I only need one **A record**.

## Load balancing methods of Nginx (self study)

| Method | Directive | Use |
|---|---|---|
| Round robin (default) | nothing | each server in turn |
| Weight | `server web1 weight=5;` | a bigger server gets more requests |
| Least connections | `least_conn;` | the server with the fewest active connections |
| IP hash | `ip_hash;` | the same visitor always reaches the same server (sessions kept locally) |
| Generic hash | `hash $request_uri consistent;` | choose the server from any value (URL, header, cookie) |

Other features: passive health checks (`proxy_next_upstream`, `max_fails`, `fail_timeout`), `down` to remove a server, sticky sessions, and SSL termination.

## Plan

| # | Part | What I do |
|---|---|---|
| 1 | AWS | security groups, 3 instances |
| 2 | Web servers | Apache on `ng-web1` and `ng-web2`, one page each |
| 3 | Load balancer | Nginx with an `upstream`, test with `curl` |
| 4 | Domain | a free domain, Elastic IP, A record |
| 5 | HTTPS | Certbot, certificate, redirect, padlock |
| 6 | Renewal | `certbot renew --dry-run` |

## Differences from the course guide

| Guide | Mine |
|---|---|
| backends from module 07 or 08 (tooling) | two small Ubuntu web servers with Apache: the old servers are deleted, and I want a page that shows which server answers |
| edit `nginx.conf` directly and comment out `include sites-enabled` | a separate file in `conf.d`, and I remove the default site, so the main file stays as it is |
| SSH from anywhere | SSH only from my IP |
| web servers open to the Internet | web servers accept HTTP only from the security group of the load balancer |
| `* */12 * * * root /usr/bin/certbot renew` in `crontab -e` | the snap version of Certbot already installs a timer. If I add a cron line, it must be `0 */12 * * * /usr/bin/certbot renew -q` (no `root` column in a user crontab, and `* */12` would run every minute during two hours) |

# 10. Load Balancer Solution With Nginx and SSL/TLS

- [x] 101
- [x] 102
- [x] 103  (assignment)

## What I built

An Nginx load balancer in front of two web servers, with a real domain name and a valid HTTPS certificate from Let's Encrypt.

```
 Browser --https://kadioload.abrdns.com--> nginx-lb   (Ubuntu 24.04, Nginx, Elastic IP)
         <-- http is redirected to https --   |  port 443: decrypts, then plain HTTP
                                    +---------+---------+
                                    |                   |
                                 ng-web1             ng-web2     (Ubuntu 24.04, Apache)
                              "Hello from web1"   "Hello from web2"
```

Proof: the page alternates between `web1` and `web2` (10 and 10 on 20 requests, and the access log alternates too), `http://` answers `301` to `https://`, the browser shows the padlock with a certificate issued by Let's Encrypt, and `certbot renew --dry-run` succeeds.

## Notes

- Self study (DNS record types, Nginx load balancing methods, TLS): [101-self-study.md](101-self-study.md)
- Security groups, instances, one page per web server: [102-aws-and-web-servers.md](102-aws-and-web-servers.md)
- Nginx as a load balancer, tests: [103-nginx-load-balancer.md](103-nginx-load-balancer.md)
- Elastic IP, free domain, DNS records: [104-domain-and-dns.md](104-domain-and-dns.md)
- Certbot, HTTPS, redirect, renewal: [105-https-certbot.md](105-https-certbot.md)

## Differences from the course guide

| Guide | Mine |
|---|---|
| backends from module 07 or 08 | two small Ubuntu servers with Apache, each with its own page, because the old servers are deleted |
| edit `nginx.conf`, comment out `include sites-enabled` | a separate file `conf.d/lb.conf`, the default site removed |
| SSH from anywhere | SSH only from my IP |
| web servers open to the Internet | web servers accept HTTP only from the load balancer's security group |
| cron line `* */12 * * * root ...` | not needed: the snap version of Certbot has its own timer. The guide's line is also wrong (see `105`) |
| domain `dns-dynamic.net` | `abrdns.com`: the one proposed by ClouDNS now |

The guide also has typos in the configuration (`ww.domain.com`, `/ete/nginx/sites-enabled/`).

## Errors and fixes

| Error | Fix |
|---|---|
| SSH `Connection timed out` after associating the Elastic IP | the Elastic IP replaces the old public IP. I connect to the Elastic IP |
| `Hello from world` on the second web server | a typo, found with `curl`. Rewrote the page with `web2` |
| `sed: unterminated 's' command` | the first `sed` was mistyped. Retyped it, and checked with `grep server_name` |
| 6 test requests gave 4 for web1 and 2 for web2 | with 20 requests: 10 and 10, and the log alternates. I could not find the reason for the first result |
| `https://www...` "site can't be reached" | normal before Certbot: nothing listened on port 443 yet |

## What I keep

- Let's Encrypt gives certificates to domain names only, and checks the domain through port 80.
- One A record per name; the Elastic IP is the stable address behind it.
- SSL termination: the load balancer holds the certificate, and the web servers stay in plain HTTP on the private network.
- A security group can accept traffic from another group, so the web servers are only reachable through the load balancer.
- In a cron line, one character (`*` or `0` in the minute field) changes 1 run into 60.

## AWS cleanup

- [x] 3 instances terminated (`nginx-lb`, `ng-web1`, `ng-web2`)
- [x] Elastic IP released (it is billed as long as it exists)
- [x] A records deleted in ClouDNS (the zone stays, with only the NS records that ClouDNS creates), so that the name does not point to an address that someone else could get

![Three instances terminated](images/instances-terminated.png)

![Elastic IP released](images/eip-released.png)

![No A record left in the zone](images/dns-cleaned.png)

# 104. Elastic IP, domain name and DNS

A certificate is only given to a **domain name**, not to an IP address. So I need a name, and an address that does not change.

## Elastic IP

The public IP of an instance changes when it is stopped and started. An **Elastic IP** is a fixed public address. EC2, Elastic IP addresses: Allocate (Amazon's pool, default settings), then Actions, Associate, Instance `nginx-lb`.

![Allocate](images/eip-allocate.png)

![Associate with nginx-lb](images/eip-associate.png)

![nginx-lb with its Elastic IP](images/eip-list.png)

The Elastic IP **replaces** the old public IP of the instance. When I tried to connect with the old address, SSH answered `Connection timed out`: I had to use the Elastic IP. The instance was also rebooted once, and the address stayed the same.

An Elastic IP costs about 0.005 USD per hour (about 3 USD a month) as long as it exists, even when it is not associated. It has to be **released** at the cleanup.

## Free domain (ClouDNS)

The guide uses a free domain from ClouDNS. I created the account myself, then **Create zone**, **Free zone**. The free domains proposed now are `.abrdns.com` and `.cloud-ip.cc` (the `dns-dynamic.net` of the guide is not proposed anymore). I took `kadioload.abrdns.com`. I left "Activate Dynamic DNS" unchecked: it is only for addresses that change.

![Zone types](images/cloudns-free-zone.png)

![Free domain](images/cloudns-domain.png)

![Zone created](images/zone-created.png)

The zone starts with the NS records of ClouDNS (the servers that answer for the domain).

## DNS records

I added two **A records** (name to IPv4 address), both to the Elastic IP:

| Host | Type | Points to |
|---|---|---|
| (empty) = `kadioload.abrdns.com` | A | Elastic IP |
| `www` = `www.kadioload.abrdns.com` | A | Elastic IP |

TTL stays 1 hour (changing it is a premium option).

![Adding the www record](images/record-www.png)

![The two A records](images/records.png)

An AAAA record is the same for an IPv6 address. I do not need one: the server has no public IPv6 address.

## Check

```
nslookup kadioload.abrdns.com
```

The answer has the Elastic IP. The line "Non-authoritative answer" only means that it comes from the cache of my box. The IPv6 address that also appears is made up by my Internet provider (DNS64), not a record of my zone.

![nslookup](images/nslookup.png)

## Give the name to Nginx

```bash
sudo sed -i 's/server_name _;/server_name kadioload.abrdns.com www.kadioload.abrdns.com;/' /etc/nginx/conf.d/lb.conf
grep server_name /etc/nginx/conf.d/lb.conf
sudo nginx -t
sudo systemctl reload nginx
```

Certbot reads this `server_name` to know for which names to ask the certificate.

![server_name](images/nginx-servername.png)

In the browser, `http://kadioload.abrdns.com` answers, and the page alternates between web2 and web1 when I refresh. It shows "Not secure", as there is no certificate yet.

![web2](images/browser-web2.png)

![web1](images/browser-web1.png)

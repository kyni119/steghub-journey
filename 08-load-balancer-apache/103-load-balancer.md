# 103. The load balancer: Apache with mod_proxy_balancer

Everything in this note is done on `apache-lb` (Ubuntu 24.04, user `ubuntu`, security group `lb-sg`).

![apache-lb launch summary](images/lb-launch.png)

## Install Apache and enable the modules

```bash
sudo apt update
sudo apt install apache2 -y
sudo a2enmod proxy proxy_balancer proxy_http headers lbmethod_byrequests lbmethod_bytraffic rewrite
sudo systemctl restart apache2
systemctl is-active apache2
apache2ctl -M | grep -E "proxy|lbmethod"
```

| Module | Role |
|---|---|
| `proxy` | the base: forward a request to another server |
| `proxy_http` | do it over HTTP |
| `proxy_balancer` | spread the requests over several servers |
| `lbmethod_byrequests`, `lbmethod_bytraffic` | the two ways to spread: by number of requests, by amount of data |
| `headers`, `rewrite` | useful later |

`a2enmod` also enabled the dependencies by itself (`alias`, `slotmem_shm`).

![modules enabled and Apache running](images/lb-modules.png)

## Configure the balancer

I made a copy of the original file, then replaced `000-default.conf`:

```apache
<VirtualHost *:80>
    <Proxy "balancer://mycluster">
        BalancerMember http://172.31.37.94:80 loadfactor=5 timeout=5
        BalancerMember http://172.31.40.245:80 loadfactor=5 timeout=5
        ProxySet lbmethod=byrequests
    </Proxy>
    ProxyPreserveHost On
    ProxyPass / balancer://mycluster/
    ProxyPassReverse / balancer://mycluster/
</VirtualHost>
```

| Line | Meaning |
|---|---|
| `BalancerMember ... loadfactor=5` | a web server of the pool, with its weight. Same weight, so half of the requests each |
| `timeout=5` | wait 5 seconds for an answer before giving up on this server |
| `ProxySet lbmethod=byrequests` | one request after the other, each server in turn |
| `ProxyPreserveHost On` | the web server receives the original `Host` header |
| `ProxyPass` and `ProxyPassReverse` | send everything to the pool, and rewrite the answers' addresses |

`sudo apache2ctl configtest` printed `Syntax OK` before the restart.

![balancer configuration](images/lb-config.png)

## Local names (optional step of the guide)

To avoid remembering IPs, I gave a name to each web server in `/etc/hosts` **of the load balancer only**, then used the names in the configuration:

```bash
echo "172.31.37.94 web1" | sudo tee -a /etc/hosts
echo "172.31.40.245 web2" | sudo tee -a /etc/hosts
sudo sed -i 's#http://172.31.37.94:80#http://web1:80#; s#http://172.31.40.245:80#http://web2:80#' /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
curl http://web1
curl http://web2
```

The names exist only on this server. The other servers and the Internet do not know them.

![names and test](images/hosts.png)

## Differences from the course guide

| Guide | Mine | Why |
|---|---|---|
| uses the tooling website of module 07 behind the balancer | two simple pages that show the server name | I deleted the NFS and database servers to save credits |
| `lbmethod=bytraffic` | `byrequests` | the alternation is easier to see when testing |
| `timeout=1` | `timeout=5` | one second is too short on a small instance |
| installs `libxml2-dev` | not needed | nothing in this setup uses it |
| SSH open to anywhere on the load balancer | SSH only from my IP | less exposed |
| web servers reachable from the Internet | web servers accept HTTP only from `lb-sg` | the only door is the load balancer |
| edit the file with `vi` | copy of the original, then the whole file in one command | no typing error in an editor |

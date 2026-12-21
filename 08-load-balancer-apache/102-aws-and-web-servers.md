# 102. AWS resources and the two web servers

In this module the private IPs (`172.31.x.x`) and the server names stay visible in the screenshots, because they show who talks to whom. Public IPs, my own IP, resource IDs and my account name are hidden.

## Security groups

The load balancer is the only server that must be reachable from the Internet. The web servers accept HTTP only from the load balancer, by **source security group** and not by IP.

| Group | Inbound rules | Why |
|---|---|---|
| `lb-sg` | SSH 22 from My IP, HTTP 80 and HTTPS 443 from anywhere | the public entry |
| `lb-web-sg` | SSH 22 from My IP, HTTP 80 from `lb-sg` | nobody can reach a web server directly, only through the load balancer |

![lb-sg](images/sg-lb.png)

![lb-web-sg](images/sg-web.png)

![security groups list](images/sg-list.png)

## Instances

| Name | System | Type | Security group | Root volume |
|---|---|---|---|---|
| `lb-web1` | Red Hat Enterprise Linux 9 | `t3.micro` | `lb-web-sg` | 10 GiB (RHEL 9 needs at least 10 GiB) |
| `lb-web2` | Red Hat Enterprise Linux 9 | `t3.micro` | `lb-web-sg` | 10 GiB |
| `apache-lb` | Ubuntu Server 24.04 | `t3.micro` | `lb-sg` | 8 GiB |

![lb-web1 launch summary](images/web1-launch.png)

![lb-web2 launch summary](images/web2-launch.png)

![two web servers running](images/instances-2.png)

The three instances running at the end of the module.

![three instances](images/instances-3.png)

## Web servers

The same steps on `lb-web1` and on `lb-web2`. The page shows the name of the server, so I can see which one answers.

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=1024 && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
sudo dnf install httpd -y --disableplugin=subscription-manager
sudo systemctl enable --now httpd
echo "<h1>Server: lb-web1</h1>" | sudo tee /var/www/html/index.html
curl http://localhost
systemctl is-active httpd
hostname -I
```

| Step | Why |
|---|---|
| swap file | 1 GiB of RAM was not enough for `dnf` in the previous modules |
| `systemctl enable --now httpd` | start Apache now and at every boot |
| `curl http://localhost` | test from the server itself, because `lb-web-sg` blocks the Internet |
| `hostname -I` | the private IP, needed in the load balancer configuration |

| Server | Private IP |
|---|---|
| `lb-web1` | `172.31.37.94` |
| `lb-web2` | `172.31.40.245` |

![lb-web1 ready](images/web1-setup.png)

![lb-web2 ready](images/web2-setup.png)

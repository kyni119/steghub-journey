# 102. AWS resources and the two web servers

Three Ubuntu 24.04 servers in the same VPC (`eu-north-1`): the load balancer `nginx-lb` and two web servers `ng-web1` and `ng-web2`.

## Security groups

| Group | Rule | Source | Why |
|---|---|---|---|
| `ng-lb-sg` | SSH 22 | my IP | administration |
| `ng-lb-sg` | HTTP 80 | anywhere IPv4 | visitors, and the Let's Encrypt check |
| `ng-lb-sg` | HTTPS 443 | anywhere IPv4 | visitors, encrypted |
| `ng-web-sg` | SSH 22 | my IP | administration |
| `ng-web-sg` | HTTP 80 | `ng-lb-sg` | only the load balancer can reach the web servers |

"Anywhere" (`0.0.0.0/0`) on port 80 only lets visitors read the web page. SSH, which gives full control, stays limited to my IP. The web servers are not reachable from the Internet at all: the visitors always go through the load balancer.

![ng-lb-sg](images/sg-lb-form.png)

![ng-web-sg](images/sg-web-form.png)

## The instances

| Name | Group | Role |
|---|---|---|
| `ng-web1`, `ng-web2` | `ng-web-sg` | web servers |
| `nginx-lb` | `ng-lb-sg` | load balancer |

All three: Ubuntu Server 24.04 LTS, `t3.micro`, 8 GiB. I launched the two web servers together (number of instances 2) and renamed them.

![Web servers launch](images/web-launch.png)

![Load balancer launch](images/lb-launch.png)

![The three instances running](images/instances.png)

## A page per web server

On each web server:

```bash
sudo apt update && sudo apt install -y apache2
echo "<h1>Hello from web1</h1>" | sudo tee /var/www/html/index.html
curl http://localhost
systemctl is-active apache2
```

On `ng-web2` the text is `Hello from web2`. The page shows which server answers, so I can see the load balancer at work.

![web1 Apache active](images/web1-apache.png)

On `ng-web2` I first typed `world` instead of `web2`, and noticed it with `curl`. After the fix:

![web2 fixed](images/web2-fixed.png)

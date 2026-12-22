# 103. The load balancer: Nginx

On `nginx-lb` (Ubuntu 24.04, user `ubuntu`).

## Local names

The configuration uses names instead of IP addresses. I added them to `/etc/hosts` (`tee -a` appends, it does not erase the file):

```bash
sudo apt update && sudo apt install -y nginx
echo "172.31.40.56 web1" | sudo tee -a /etc/hosts
echo "172.31.35.68 web2" | sudo tee -a /etc/hosts
tail -n 3 /etc/hosts
```

These are the private IPs of the web servers.

![/etc/hosts](images/hosts.png)

## Configuration

The guide edits `nginx.conf` and comments out `include sites-enabled`. I did differently: a separate file in `conf.d`, and I removed the default site, which would take the same port 80. The main file stays untouched.

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo tee /etc/nginx/conf.d/lb.conf > /dev/null <<'EOT'
upstream myproject {
    server web1 weight=5;
    server web2 weight=5;
}

server {
    listen 80 default_server;
    server_name _;

    location / {
        proxy_pass http://myproject;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOT
sudo nginx -t
sudo systemctl reload nginx
```

| Line | Meaning |
|---|---|
| `upstream myproject` | the pool of backend servers |
| `weight=5` on both | same weight, so the same share of requests |
| `proxy_pass http://myproject` | send each request to the pool |
| `proxy_set_header ...` | give the backend the real visitor address and protocol |

`nginx -t` answered `syntax is ok` and `test is successful`.

![Nginx configuration](images/nginx-config.png)

## Test

```bash
for i in 1 2 3 4 5 6; do curl -s http://localhost; done
for i in $(seq 1 20); do curl -s http://localhost; done | sort | uniq -c
sudo tail -n 15 /var/log/nginx/access.log
```

With 6 requests I got 4 for web1 and 2 for web2, which I did not expect with equal weights. With 20 requests the split is exactly **10 and 10**, and the access log alternates between 26 bytes (page of web1) and 25 bytes (page of web2). I had guessed that Internet scanners took some turns, but the last lines of the log only contain my own requests, so I cannot explain the first result.

![First test](images/curl-alternate.png)

![20 requests and the log](images/curl-20.png)

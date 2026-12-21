# 104. Tests: distribution, logs and failover

## The load balancer shares the requests

With the public address of `apache-lb`, each refresh of the browser changes the answer from one web server to the other.

![answer from lb-web2](images/test-web2.png)

![answer from lb-web1](images/test-web1.png)

## The logs of both web servers

On each web server: `sudo tail -f /var/log/httpd/access_log`.

- Both servers receive requests: the six `curl` requests I sent from the load balancer were split three and three.
- The address at the start of every line is the **private IP of the load balancer** (`172.31.37.196`), never mine. A web server only sees the load balancer.

![access_log of lb-web2](images/logs-web2.png)

![access_log of lb-web1](images/logs-web1.png)

On `lb-web1` there is also a line `GET /boaform/admin/formLogout ... 404`. It is not me: it is an automatic scanner of the Internet that tests public addresses. It arrived minutes after I opened port 80. A 404 means the page does not exist, so nothing happened, but it shows that every public server is scanned all the time, and why the web servers stay behind `lb-web-sg`.

## Failover: one web server stops

1. On `lb-web1`: `sudo systemctl stop httpd`, then `systemctl is-active httpd` printed `inactive`.
2. In the browser, many refreshes: only `lb-web2` answered, with no error.

![lb-web1 stopped](images/failover-stop.png)

![only lb-web2 answers](images/failover-browser.png)

## Recovery: the server comes back

1. On `lb-web1`: `sudo systemctl start httpd`, then `active`.
2. After about a minute (the balancer waits before trying a failed server again, option `retry`, 60 seconds by default), `lb-web1` answers again and the two servers alternate.

![lb-web1 started](images/back-start.png)

![lb-web1 answers again](images/back-browser.png)

## Limits I know about

- The load balancer is now the single point of failure: if `apache-lb` stops, the site stops. AWS solves this with a managed load balancer (ALB or NLB) that runs on several machines.
- Sticky sessions are not configured. This is fine for static pages, but an application that keeps the session on the server would need `stickysession` or a shared session store.
- HTTP only. HTTPS comes in module 10.

# 101. Self study: load balancing, L4 and L7, Apache mod_proxy_balancer

## What I will build

One public address in front of two web servers. A visitor talks to the **load balancer**, and the load balancer forwards each request to one of the two web servers.

```
                    Browser
                       |
                 http://<lb-ip>
                       |
              +-----------------+
              |   apache-lb     |     Ubuntu 24.04, Apache with mod_proxy_balancer
              +--------+--------+
                       |
            +----------+----------+
            |                     |
          web1                  web2            RedHat 9, Apache (httpd)
```

| Server | System | Role |
|---|---|---|
| `apache-lb` | Ubuntu 24.04 | receives all visitors and spreads them over the web servers |
| `lb-web1`, `lb-web2` | RedHat 9 | two web servers, each with a page that shows its own name |

## Expected result

When I refresh the page of the load balancer, the name on the page changes from `web1` to `web2` and back. If I stop one web server, the site still answers from the other one. In the access logs of each web server I see the requests coming from the load balancer.

## Why it matters

In module 07 the site ran on three servers, but each had its own public address, and a visitor had to pick one. If it was down, the visitor lost. A load balancer gives **one address**, shares the traffic, and can skip a server that does not answer. It is the first step towards high availability. It also lets me add servers without changing the address.

## Words to remember

| Word | Simple meaning |
|---|---|
| **Load balancer** | a server that receives the visitors and sends each one to a backend server |
| **Backend / balancer member** | one of the web servers behind the load balancer |
| **Reverse proxy** | a server that talks to the backend on behalf of the visitor (`ProxyPass`) |
| **Round robin** | send the requests one by one to each server in turn |
| **Weighted** | give more requests to a bigger server (`loadfactor` in Apache) |
| **Health check** | the load balancer stops sending requests to a server that does not answer |
| **Sticky session** | the same visitor always goes to the same server (needed when the session is stored on the server) |
| **Single point of failure** | one element whose failure stops everything (here the load balancer itself) |

## L4 and L7 load balancers

| | L4 (network) | L7 (application) |
|---|---|---|
| Looks at | IP address and port | the HTTP request: URL, host, cookies |
| Speed | faster | a bit slower, but smarter |
| Can do | spread TCP/UDP traffic | route `/api` and `/images` to different servers, SSL termination |
| AWS service | Network Load Balancer | Application Load Balancer |
| Apache here | no | **yes**, `mod_proxy_balancer` works on HTTP |

## Apache methods and options I read about

| Option | What it does |
|---|---|
| `lbmethod=byrequests` | same number of requests for each server |
| `lbmethod=bytraffic` | balance by the amount of data sent (used in the guide) |
| `lbmethod=bybusyness` | send to the server with the fewest active requests |
| `loadfactor=5` | the weight of a member |
| `status=+H` | hot standby: used only if the others are down |
| `retry=60` | seconds to wait before trying again a server that failed |
| `stickysession=` | keep a visitor on the same server with a cookie |
| `balancer-manager` | a web page to watch and change the balancer |

## Plan

| # | Part | What I do |
|---|---|---|
| 1 | AWS | security groups and three instances (two web servers, one load balancer) |
| 2 | Web servers | Apache on each, a page with the server name |
| 3 | Load balancer | Apache, enable the proxy modules, `BalancerMember` for each web server |
| 4 | Test | refresh the page, watch both access logs |
| 5 | Failover | stop one web server, the site still answers |
| 6 | Optional | local names with `/etc/hosts`, `balancer-manager` |

## Differences from the course guide

| Guide | Mine |
|---|---|
| reuses the tooling website of module 07 (NFS, database, two web servers) | I deleted that infrastructure to save credits, so two simple web servers with a page that shows their name |
| each web server has its own log folder, so unmount the NFS logs | no NFS here, each server has its own logs from the start |
| security group of the load balancer: SSH from anywhere | SSH only from my IP, HTTP and HTTPS from anywhere |
| web servers reachable from anywhere | web servers accept HTTP only from the load balancer security group (and SSH from my IP) |
| Ubuntu 20.04 in the screenshots | Ubuntu 24.04 |

# 08. Load Balancer Solution With Apache

- [x] 101
- [x] 102
- [x] 103  (assignment)

## What I built

One public address in front of two web servers, with an Apache load balancer (`mod_proxy_balancer`).

```
 Browser  -->  apache-lb (Ubuntu 24.04, public)  -->  lb-web1 (RedHat 9, Apache)
                                                  -->  lb-web2 (RedHat 9, Apache)
```

Proof: each refresh shows `lb-web1` or `lb-web2`. Both access logs receive requests and the source is always the load balancer. When I stop Apache on `lb-web1`, the site keeps answering from `lb-web2`, and `lb-web1` comes back into the pool when I restart it.

## Notes

- Self study (load balancing, L4 and L7, Apache options, sticky sessions): [101-self-study.md](101-self-study.md)
- Security groups, the two web servers: [102-aws-and-web-servers.md](102-aws-and-web-servers.md)
- The load balancer: modules, `BalancerMember`, local names: [103-load-balancer.md](103-load-balancer.md)
- Tests, logs, failover and recovery: [104-tests-and-failover.md](104-tests-and-failover.md)

## What is different from the course guide

| Guide | Mine |
|---|---|
| reuses the tooling website (NFS, database, web servers) of module 07 | two simple pages that show the server name, because I deleted that infrastructure to save credits |
| `lbmethod=bytraffic`, `timeout=1` | `byrequests` (clearer alternation), `timeout=5` |
| SSH open to anywhere on the load balancer | SSH only from my IP |
| web servers open to the Internet | web servers accept HTTP only from the load balancer's security group |
| edit `000-default.conf` with `vi` | backup copy, then the whole file written in one command |
| `libxml2-dev` installed | not needed |

## Errors and fixes

| Error | Fix |
|---|---|
| none blocking in this module | I prepared the known problems from module 07: 10 GiB root volume for RHEL 9, swap file before `dnf`, `--disableplugin` with two dashes |

## Limits

The load balancer is a single point of failure: if `apache-lb` stops, the site stops. A managed AWS load balancer runs on several machines. HTTP only, HTTPS comes in module 10.

## AWS cleanup

- [x] 3 instances terminated (`lb-web1`, `lb-web2`, `apache-lb`)

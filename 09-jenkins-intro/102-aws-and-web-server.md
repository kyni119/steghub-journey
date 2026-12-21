# 102. AWS resources and the web server

Two servers in the same VPC (region `eu-north-1`): `jenkins` builds and deploys, `ci-web` receives the website.

## Fork the repository

I forked `darey-io/tooling` to my own GitHub account (only the `master` branch), so that I can push changes without touching the original.

![Fork of the tooling repository](images/fork.png)

## Security groups

| Group | Rule | Source | Why |
|---|---|---|---|
| `ci-jenkins-sg` | SSH 22 | my IP | administration |
| `ci-jenkins-sg` | TCP 8080 | anywhere IPv4 | Jenkins web page, and GitHub must be able to call the webhook |
| `ci-web-sg` | HTTP 80 | anywhere | see the website |
| `ci-web-sg` | SSH 22 | my IP | administration |
| `ci-web-sg` | SSH 22 | `ci-jenkins-sg` | Jenkins copies the files over SSH |

The last rule uses the other security group as the source, not an IP address. It says "any server wearing `ci-jenkins-sg` may connect", so it keeps working even if the IP of Jenkins changes.

![ci-jenkins-sg creation form](images/sg-jenkins-form.png)

![ci-web-sg created](images/sg-ci-web.png)

## The two instances

| Name | OS | Type | Disk | Group |
|---|---|---|---|---|
| `ci-web` | RHEL 9 | `t3.micro` | 10 GiB | `ci-web-sg` |
| `jenkins` | Ubuntu 24.04 | `t3.small` | 8 GiB | `ci-jenkins-sg` |

Jenkins is a Java application: 1 GiB of RAM is too small, so I took a `t3.small` (2 GiB). The default Ubuntu image in the launch form is now 26.04, I switched it to **24.04**. The RHEL image needs 10 GiB because its snapshot is 10 GiB.

![ci-web launch summary](images/ci-web-launch.png)

![jenkins launch summary](images/jenkins-launch.png)

## Apache on `ci-web`

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=1024 && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
sudo dnf install httpd -y --disableplugin=subscription-manager
sudo systemctl enable --now httpd
sudo chown -R ec2-user:ec2-user /var/www/html
echo "<h1>ci-web: waiting for Jenkins</h1>" > /var/www/html/index.html
curl http://localhost
systemctl is-active httpd
```

- The swap file avoids that `dnf` is killed with 1 GiB of RAM.
- `chown` gives the web folder to `ec2-user`, the user Jenkins will use to write the files.
- The waiting page is replaced by the repository content when the pipeline works.

![Apache installed and active on ci-web](images/ci-web-httpd.png)

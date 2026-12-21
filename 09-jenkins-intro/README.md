# 09. Tooling Website Deployment Automation with CI (Jenkins)

- [x] 101
- [x] 102
- [x] 103
- [x] 104  (assignment)

## What I built

A small CI/CD chain: when I push a change to my GitHub repository, Jenkins builds it and copies the files to a web server, with no manual step.

```
 me --push--> GitHub (fork of tooling)
                 |
                 | webhook (HTTP POST, port 8080)
                 v
          Jenkins  (Ubuntu 24.04, t3.small)
          job "tooling_github": fetch code, archive artifacts
                 |
                 | SSH, dedicated key (Publish Over SSH)
                 v
          ci-web  (RHEL 9, Apache)  -->  /var/www/html  -->  browser
```

Proof: I edited `README.md` on GitHub. Build `#3` started by itself ("Started by GitHub push"), transferred 25 files, and the new line appeared in the browser on `ci-web`.

## Notes

- Self study (CI/CD, Jenkins, webhook, plan): [101-self-study.md](101-self-study.md)
- Fork, security groups, instances, Apache on `ci-web`: [102-aws-and-web-server.md](102-aws-and-web-server.md)
- Java and Jenkins install, first setup: [103-install-jenkins.md](103-install-jenkins.md)
- Freestyle job, GitHub webhook, automatic builds: [104-job-and-webhook.md](104-job-and-webhook.md)
- Dedicated SSH key, Publish Over SSH, final test: [105-deploy-over-ssh.md](105-deploy-over-ssh.md)

## Differences from the course guide

| Guide | Mine |
|---|---|
| deploys to the NFS server of module 08 | one RHEL 9 web server (`ci-web`), because I had deleted the NFS, database and web servers to save credits. The result is visible in a browser |
| `t2.micro` for Jenkins | `t3.small` (2 GiB of RAM) |
| `apt-key add` for the Jenkins repository | key in `/etc/apt/keyrings` (`apt-key` is deprecated), Java 21 |
| `.pem` of the server pasted in Jenkins | a key pair created only for Jenkins, my own `.pem` stays on my PC |
| repository of another student | my own fork |
| SSH open to anywhere | SSH only from my IP, and from the Jenkins group to `ci-web` |

## Errors and fixes

| Error | Fix |
|---|---|
| The launch form proposed Ubuntu 26.04 | chose Ubuntu 24.04 |
| `java -v`: Unrecognized option | the option is `java -version` |
| After a Wi-Fi change, SSH: `connect timeout` | my public IP had changed. In both security groups, the SSH rule "My IP" has to be refreshed. The servers were fine |
| Webhook created with `application/x-www-form-urlencoded` | changed to `application/json` before saving |
| Jenkins: "Please enter Git repository" in red | the Repository URL was empty, I filled it in |
| `/var/www/html` owned by `root` | `sudo chown -R ec2-user:ec2-user /var/www/html`, found by testing the SSH connection as the `jenkins` user before configuring the plugin |
| Path to key: "No matching file" | the browser had added `ci-web` at the end of the path. Retyped `/var/lib/jenkins/.ssh/id_ed25519` |

## What I keep

- A webhook is just an HTTP call: GitHub tells Jenkins, Jenkins does not have to ask (push, not pull).
- Never give a personal key to a tool: create a key only for that job and give its public part to the server.
- Test each link of the chain alone (SSH from the `jenkins` user, then the plugin, then the whole pipeline).
- The security group of the web server accepts SSH from the Jenkins group, not from an IP address that may change.

## AWS cleanup

- [x] 2 instances terminated (`jenkins`, `ci-web`). The two security groups stay, they are free.

![Both instances terminated](images/instances-terminated.png)

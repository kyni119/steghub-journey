# 101. Self study: CI/CD and the plan of the module

## What I will build

A first Continuous Integration pipeline. When I push a change to my GitHub repository, GitHub warns Jenkins, Jenkins fetches the code, and sends the files to a web server. I change a file on GitHub, and a few seconds later the change is live on the server, without any manual copy.

```
 GitHub repo  --(webhook)-->  Jenkins server  --(SSH, Publish over SSH)-->  web server
 (my fork of tooling)         builds, archives                              /var/www/html
```

| Server | System | Role |
|---|---|---|
| `jenkins` | Ubuntu 24.04 | Jenkins on port 8080, receives the webhook, runs the job |
| `ci-web` | RedHat 9 | Apache, receives the files from Jenkins |

## Expected result

I edit `README.md` (or a page) in my GitHub repository. A new build starts by itself in Jenkins, the console says `SSH: Transferred ... file(s)` and `Finished: SUCCESS`, and the file on the web server has the new content.

## Why it matters

Without CI, every change means: connect to the server, copy the files, check. This is slow and each manual step is a chance to forget something. With a pipeline, every change takes the same path, so it is faster and always done the same way.

## Words to remember

| Word | Simple meaning |
|---|---|
| **CI (Continuous Integration)** | developers push small changes often, and each push is built and tested automatically |
| **Continuous Delivery** | after CI, the code is always ready to be released, with a manual approval before production |
| **Continuous Deployment** | same, but every change that passes the tests goes to production by itself |
| **Jenkins** | a free automation server, one of the most used CI/CD tools |
| **Job / project** | a task that Jenkins runs (here a Freestyle project) |
| **Build** | one run of a job |
| **Webhook** | GitHub calls a URL when something happens (a push), so Jenkins does not have to ask |
| **Artifact** | a file produced by a build, kept by Jenkins |
| **Plugin** | an add-on of Jenkins (there are more than 1400), here `Publish over SSH` |
| **Push vs pull** | push: GitHub tells Jenkins. Pull: Jenkins asks GitHub regularly |

## Plan

| # | Part | What I do |
|---|---|---|
| 1 | AWS | two security groups, two instances |
| 2 | Web server | Apache on `ci-web`, a folder Jenkins can write to |
| 3 | Jenkins | install Java and Jenkins, open the setup page, admin user |
| 4 | Job from GitHub | fork the tooling repository, create a Freestyle job, webhook, archive artifacts |
| 5 | Deploy | `Publish over SSH` plugin, a dedicated SSH key, copy the files to the web server |
| 6 | Test | change a file on GitHub and watch the build and the web server |

## Differences from the course guide

| Guide | Mine |
|---|---|
| deploys to the NFS server of module 08 | one web server, because I deleted NFS, database and web servers to save credits. I can also see the change in the browser |
| `t2.micro` for Jenkins | `t3.small` (2 GiB of RAM): Jenkins is a Java application and 1 GiB is too small |
| `apt-key add` to trust the Jenkins repository | the key in `/etc/apt/keyrings`, because `apt-key` is deprecated on Ubuntu 24.04 |
| the `.pem` file of the server pasted into Jenkins | a dedicated key pair created on the Jenkins server, only its public key goes to `ci-web`. My own `.pem` never leaves my PC |
| repository of another student | my own fork on GitHub |
| SSH open to anywhere | SSH only from my IP |

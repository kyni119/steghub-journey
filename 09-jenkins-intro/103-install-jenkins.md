# 103. Install Jenkins

All commands on the `jenkins` server (Ubuntu 24.04, user `ubuntu`).

## Java

Jenkins needs Java. The official documentation now uses Java 21:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

`java -version` shows `openjdk version "21..."`. (With one dash, `java -v` is an unrecognized option: the option has a single dash and the full word.)

![Java 21 installed](images/java.png)

## Jenkins

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
systemctl is-active jenkins
```

| Line | Role |
|---|---|
| `wget ... jenkins.io-2026.key` | the key that lets Ubuntu check that the packages really come from Jenkins |
| `echo "deb [signed-by=...]" ...` | adds the Jenkins repository to the list of sources |
| `apt install jenkins` | installs it |
| `enable --now` | starts it, and restarts it after every reboot |

The guide of the course uses `apt-key add` and an old key. `apt-key` is deprecated on Ubuntu 24.04, so I used a key in `/etc/apt/keyrings`. I checked the key name in the official Jenkins page (the current one ends with `2026`).

![Jenkins active](images/jenkins-active.png)

## First connection

Jenkins listens on port 8080: `http://<public IP of jenkins>:8080`. The first page asks for the initial admin password, stored in a file on the server:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

I pasted it in the page (and it is not written anywhere in this repository). Then:

1. **Install suggested plugins** (Git, Pipeline and others).
2. Create the first admin user (a strong password I invented, kept in a password manager).
3. Jenkins URL: I kept the proposed one. It uses the public IP of the server, which changes if the instance is stopped and started. For a lab I delete at the end, that is fine.

![Customize Jenkins](images/jenkins-customize.png)

![Instance configuration](images/jenkins-url.png)

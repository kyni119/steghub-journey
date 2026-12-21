# 105. Deploy to the web server over SSH

Goal: after each build, Jenkins copies the files to `ci-web`.

## A dedicated SSH key (not my own)

The guide pastes the `.pem` file of the server into Jenkins. I did not: my personal key must never go inside a tool. Instead, I created a key pair only for this job, on the `jenkins` server, for the `jenkins` user:

```bash
sudo -u jenkins mkdir -p /var/lib/jenkins/.ssh
sudo -u jenkins chmod 700 /var/lib/jenkins/.ssh
sudo -u jenkins ssh-keygen -t ed25519 -N "" -C "jenkins-deploy" -f /var/lib/jenkins/.ssh/id_ed25519
sudo cat /var/lib/jenkins/.ssh/id_ed25519.pub
```

- `sudo -u jenkins`: the key belongs to the user that runs Jenkins.
- `-N ""`: no passphrase, because nobody types it during a build.
- The `.pub` file is the public key (the padlock). The private key stays on the Jenkins server.

![Key created](images/ssh-keygen.png)

## Give the public key to `ci-web`

On `ci-web`, I appended the public key (`>>`, with two arrows, otherwise my own key would be erased) and checked with `tail`:

```bash
echo "ssh-ed25519 AAAA... jenkins-deploy" >> ~/.ssh/authorized_keys
tail -n 2 ~/.ssh/authorized_keys
```

I copied the key with the mouse: one wrong character makes it useless.

![authorized_keys](images/authorized-keys.png)

## Test from Jenkins to `ci-web`

```bash
sudo -u jenkins ssh -i /var/lib/jenkins/.ssh/id_ed25519 -o StrictHostKeyChecking=accept-new ec2-user@172.31.41.74 'hostname; whoami; ls -ld /var/www/html'
```

It connects without any password, with the **private IP** of `ci-web` (both servers are in the same network). The test was run as the `jenkins` user, like the plugin will do.

![SSH test](images/ssh-test.png)

The test showed that `/var/www/html` belonged to `root`: my first `chown` had not worked. Jenkins connects as `ec2-user`, so it would have failed with "Permission denied". Fixed:

```bash
sudo chown -R ec2-user:ec2-user /var/www/html
ls -ld /var/www/html
```

![chown](images/chown.png)

## The plugin Publish Over SSH

Manage Jenkins, Plugins, Available plugins: **Publish Over SSH**, install, restart.

![Search](images/plugin-search.png)

![Installed](images/plugin-installed.png)

Manage Jenkins, System, section **Publish over SSH**:

| Field | Value |
|---|---|
| Path to key | `/var/lib/jenkins/.ssh/id_ed25519` (a path on the Jenkins server) |
| Key | empty |
| Name | `ci-web` |
| Hostname | private IP of `ci-web` |
| Username | `ec2-user` |
| Remote Directory | `/var/www/html` |

`ls -l /var/lib/jenkins/.ssh/` shows the files and their rights: the private key is `-rw-------` (only `jenkins` can read it).

![Server configuration](images/ssh-server.png)

![Files and rights](images/key-files.png)

**Test Configuration** answers `Success`.

![Success](images/ssh-success.png)

## Add the step to the job

In `tooling_github`, Post-build Actions, **Send build artifacts over SSH**: server `ci-web`, Source files `**`, Remote directory empty (the files go to `/var/www/html`).

![Send build artifacts over SSH](images/send-artifacts.png)

## Final proof

I edited `README.md` on GitHub again. Build `#3` started by itself, and the console shows `SSH: Transferred 25 file(s)` and `Finished: SUCCESS`.

![Build 3](images/build3.png)

![Console of build 3](images/console-build3.png)

The file is now served by `ci-web`, with my last line at the bottom.

![README on ci-web](images/site-readme.png)

So the whole chain works: **GitHub, then Jenkins, then `ci-web`**, without any manual step after my push.

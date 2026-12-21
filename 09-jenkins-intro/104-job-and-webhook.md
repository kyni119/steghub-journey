# 104. The job and the GitHub webhook

## Create the Freestyle job

New Item, name `tooling_github`, type **Freestyle project**. Settings:

| Section | Setting |
|---|---|
| General | GitHub project, URL of my fork |
| Source Code Management | **Git**, repository URL of my fork, no credentials (public repository), branch `*/master` |
| Triggers | **GitHub hook trigger for GITScm polling** |
| Post-build Actions | **Archive the artifacts**, files `**` |

The branch is `master` because that is the only branch of my fork.

![General](images/job-general.png)

![Git section](images/job-git.png)

![Trigger](images/job-triggers.png)

![Archive artifacts](images/job-archive.png)

Source Code Management showed a red error "Please enter Git repository" until the URL was filled in.

## First build by hand

I clicked **Build Now**. Build `#1` is green: Jenkins fetched my repository (revision on `master`) and archived the files. "No changes" is normal for a first build.

![Build 1](images/build1.png)

## The webhook

Without a webhook, Jenkins would not know that I pushed. On GitHub, in the fork: Settings, Webhooks, Add webhook.

| Field | Value |
|---|---|
| Payload URL | `http://<public IP of jenkins>:8080/github-webhook/` (the final slash matters) |
| Content type | `application/json` |
| Secret | empty |
| Events | Just the push event |
| Active | yes |

The default content type is `application/x-www-form-urlencoded`, I changed it to `application/json`.

![Webhook form](images/webhook-form.png)

After a few seconds and a refresh, the point next to the webhook is a green check: "Last delivery was successful". GitHub reaches Jenkins on port 8080.

![Webhook green](images/webhook-green.png)

## Test: a push starts a build by itself

I edited `README.md` on GitHub and committed. Without any click in Jenkins, build `#2` appeared, with "Started by GitHub push by kyni119".

![The commit](images/commit.png)

![Build 2 started by the push](images/build2.png)

The page **Changes** of Jenkins shows the commit message of my push.

![Changes](images/changes.png)

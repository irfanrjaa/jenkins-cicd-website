# Jenkins CI/CD Pipeline on AWS EC2

When code is pushed to GitHub, a Jenkins pipeline runs automatically and deploys the website to an Nginx server on AWS EC2.

## Workflow
Push to GitHub -> GitHub webhook -> Jenkins pipeline -> Website updated on Nginx

## Tools Used
- AWS EC2 (Ubuntu, t3.small)
- Jenkins (declarative pipeline, GitHub webhook)
- Nginx
- Git and GitHub

## Pipeline Stages (Jenkinsfile)
1. **Checkout**: gets the latest code from GitHub
2. **Validate**: checks that `index.html` exists
3. **Deploy**: copies `index.html` to `/var/www/html`

## How I Built It
1. Launched an EC2 instance with ports 22, 80 and 8080 open
2. Installed Nginx and checked the default page
3. Installed Java 21 and Jenkins and finished the setup wizard
4. Created this repo with `index.html` and a `Jenkinsfile`
5. Created a Pipeline job in Jenkins (Pipeline script from SCM)
6. Turned on "GitHub hook trigger for GITScm polling" in the job
7. Added a webhook in GitHub that points to `http://<server-ip>:8080/github-webhook/`
8. Pushed a change and the pipeline started by itself

## Screenshots
Repo files:

![Repo](1-github-repo.png)

Webhook delivery (response 200):

![Webhook](2-github-webhook-200.png)

Pipeline stages:

![Stages](3-jenkins-stages.png)

Build started by a GitHub push:

![Build](4-build-started-by-github-push.png)

Website before the push:

![Before](5-website-before.png)

Website after the push:

![After](6-website-after-webhook.png)

## Problems I Fixed
- Build failed with `protocol '[https' is not supported`: I had put the repository URL inside square brackets
- Build failed with `couldn't find remote ref refs/heads/master`: the repo uses `main`, so the branch had to be `*/main`
- The pipeline could not find the file: it must be named `Jenkinsfile` with a capital J
- The webhook returned 200 but no build started: the repository URL in Jenkins had a different letter case than the GitHub repo name
- Jenkins node went offline: `/tmp` was too small for Jenkins's disk space check, so I increased it

## What I Learned
- CI/CD means code changes are built and deployed automatically
- A webhook lets GitHub tell Jenkins about a push, so Jenkins does not need to keep checking
- The Jenkinsfile keeps the pipeline as code inside the repo
- Public ports like 8080 should be closed or the server removed when the work is done

# Lab 11: Publish and Run Docker Images with Docker Hub

| | |
|---|---|
| **Student** | [YOUR FULL NAME] |
| **Registration No.** | [YOUR REGISTRATION NUMBER] |
| **GitHub Username** | sadia612 |
| **Docker Hub Username** | sadia612 |
| **Execution environment** | Ubuntu server (`sadia612@ubuntu`, IP `192.168.72.129`) |
| **Submission directory** | `DevOps/Labs/Lab11` |

## Objective

Build the Node.js image from the `staging` branch and publish it to Docker Hub. Run the app, MongoDB and Mongo Express with Docker Compose using the published image, push the same image to a Nexus Docker hosted registry, and log out of both registries.

## Directory structure

```
Lab11/
├── README.md
├── Lab11_Solution.pdf
├── assets/
└── screenshots/
    ├── task1_image_build.png
    ├── task1_push_denied.png
    ├── task1_docker_login.png
    ├── task1_image_push.png
    ├── task1_dockerhub_tag.png
    ├── task1_local_image_removed.png
    ├── task2_registry_compose.png
    ├── task2_compose_pull.png
    ├── task2_compose_ps.png
    ├── task2_mongo_express_webpage.png
    ├── task2_profile_webpage.png
    ├── task3_nexus_login.png
    ├── task3_nexus_push.png
    ├── task3_nexus_tag.png
    └── task4_registry_logout.png
```

## Prerequisites

- Git, Docker and Docker Compose on the Ubuntu server.
- A Docker Hub account with a verified email.
- Ports 3000, 8080 and 27017 free (stop any Lab 10 stack first).
- Nexus on ports 8006 (web UI) and 8007 (Docker registry).

---

## Task 1: Build and Push an Image to Docker Hub

```bash
mkdir -p ~/DevOps/Labs/Lab11/screenshots
git clone --branch staging --single-branch https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
cd ~/nodejs-app-staging
docker build -t sadia612/my-app:1.0 .
```
Screenshot: `task1_image_build.png`

Create a **public** repository named `my-app` on Docker Hub (My Hub, Repositories, Create repository). Then try to push while logged out:

```bash
docker logout
docker push sadia612/my-app:1.0
```
Screenshot: `task1_push_denied.png` (authentication / access denied)

Generate a personal access token with **Repo Read & Write** (Account settings, Personal access tokens, Generate new token), then log in using the token as the password:

```bash
docker login -u sadia612
```
Screenshot: `task1_docker_login.png` (token not visible)

```bash
docker push sadia612/my-app:1.0
```
Screenshot: `task1_image_push.png`

Open the `my-app` repository on Docker Hub, Tags tab, and confirm tag `1.0`.
Screenshot: `task1_dockerhub_tag.png` (address bar and terminal visible)

Remove the local copy:

```bash
docker rmi sadia612/my-app:1.0
```
Screenshot: `task1_local_image_removed.png`

## Task 2: Run the Docker Hub Image with Compose

In `~/nodejs-app-staging/compose.yaml`, remove `build: .` from the `my-app` service and use the published image:

```yaml
services:
  my-app:
    image: docker.io/sadia612/my-app:1.0
```
Screenshot: `task2_registry_compose.png`

```bash
docker compose up -d
```
Screenshot: `task2_compose_pull.png` (image pulled from Docker Hub, stack started)

```bash
docker compose ps
```
Screenshot: `task2_compose_ps.png` (ports 3000 and 8080 visible)

- `http://192.168.72.129:8080` : Mongo Express, sign in with `admin` / `pass`. Screenshot: `task2_mongo_express_webpage.png`
- `http://192.168.72.129:3000` : Node.js User profile page. Screenshot: `task2_profile_webpage.png`

## Task 3: Push an Image to the Nexus Registry

Start Nexus (reuse it if it already exists):

```bash
docker run -d --name nexus --restart unless-stopped \
  -p 8006:8081 -p 8007:8007 -v nexus-data:/nexus-data sonatype/nexus3:latest
```

Initial setup in the Nexus web UI at `http://192.168.72.129:8006`:

1. Get the first admin password: `docker exec nexus cat /nexus-data/admin.password`
2. Sign in as `admin` and complete the setup wizard (set a new password).
3. Settings, Repository, Repositories, Create repository, **docker (hosted)**: name `docker-hosted`, HTTP port `8007`.
4. Settings, Security, Realms: move **Docker Bearer Token Realm** to Active and save.

Allow the HTTP lab registry in Docker:

```bash
sudo mkdir -p /etc/docker
echo '{ "insecure-registries": ["192.168.72.129:8007"] }' | sudo tee /etc/docker/daemon.json
sudo systemctl reload docker
```

Log in, tag and push:

```bash
docker login 192.168.72.129:8007
```
Screenshot: `task3_nexus_login.png`

```bash
docker tag sadia612/my-app:1.0 192.168.72.129:8007/my-app:1.0
docker push 192.168.72.129:8007/my-app:1.0
```
Screenshot: `task3_nexus_push.png`

In Nexus, Browse, `docker-hosted`, `v2`, `my-app`, `tags`, confirm `1.0`.
Screenshot: `task3_nexus_tag.png` (address bar with port 8006 and terminal visible)

## Task 4: Log Out of Docker Hub and Nexus

Check the config privately (do **not** screenshot or submit its contents):

```bash
cat ~/.docker/config.json
clear
```

Log out of both registries:

```bash
docker logout
docker logout 192.168.72.129:8007
```
Screenshot: `task4_registry_logout.png`

Check the config again and confirm both entries are gone:

```bash
cat ~/.docker/config.json
```

## Security notes

- The personal access token and the Nexus password are never shown in screenshots or committed to the repository.
- The Docker Hub token was deleted after the lab (Account settings, Personal access tokens).

## Submission

```bash
cd ~/DevOps
git add Labs/Lab11
git add -f Labs/Lab11/Lab11_Solution.pdf
git commit -m "Add Lab 11"
git push
```

Submit the URL of `DevOps/Labs/Lab11` on GitHub.

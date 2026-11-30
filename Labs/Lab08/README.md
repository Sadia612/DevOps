# Lab 8: Building, Networking, and Publishing Docker Applications

![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-App-339933?logo=nodedotjs&logoColor=white)
![Screenshots](https://img.shields.io/badge/Screenshots-33%2F33-success)
![Bonus](https://img.shields.io/badge/Bonus%20(ECR)-Not%20attempted-lightgrey)

| | |
|---|---|
| **Student** | Sadia (`sadia612`) |
| **Environment** | Ubuntu server (VMware), Docker |
| **Course** | DevOps, Section A |
| **Submission** | `Labs/Lab08` in the `DevOps` repository |

## Overview

This lab builds Docker images from Ubuntu, compares `CMD` and `ENTRYPOINT`, connects containers over user-defined networks, runs MongoDB with mongo-express, and runs a Node.js app first on the host and then inside Docker.

## Contents

- [Folder structure](#folder-structure)
- [Summary of tasks](#summary-of-tasks)
- [Task 1: Image that prints a file](#task-1-image-that-prints-a-file)
- [Task 2: HTML page on port 3000](#task-2-html-page-on-port-3000)
- [Task 3: CMD vs ENTRYPOINT](#task-3-cmd-vs-entrypoint)
- [Task 4: Container networking](#task-4-container-networking)
- [Task 5: MongoDB and mongo-express](#task-5-mongodb-and-mongo-express)
- [Task 6: Node.js app on the host and in Docker](#task-6-nodejs-app-on-the-host-and-in-docker)
- [Troubleshooting notes](#troubleshooting-notes)
- [Cleanup](#cleanup)

## Folder structure

```
Lab08/
├── README.md
├── task1/
│   ├── Dockerfile
│   └── myfile
├── task2/
│   └── Dockerfile
├── task3/
│   ├── cmd/
│   │   └── Dockerfile
│   └── entrypoint/
│       └── Dockerfile
└── screenshots/          # 33 screenshots, task1_* to task6_*
```

## Summary of tasks

| Task | Goal | Key image / container | Port |
|------|------|-----------------------|------|
| 1 | Print a file from a container | `my-ubuntu:1.0`, `my-ubuntu-demo` | - |
| 2 | Serve an HTML page | `my-ubuntu:1.1`, `my-ubuntu-web` | 3000 |
| 3 | Compare `CMD` and `ENTRYPOINT` | `my-image:cmd`, `my-image:entrypoint` | - |
| 4 | Name-based networking on `app-net` | `nginx:alpine`, `alpine`, `ubuntu` | - |
| 5 | MongoDB with mongo-express | `mongodb`, `mongo-express` | 8081 |
| 6 | Node.js app on host and in Docker | `my-app:1.0`, `my-app` | 3000, 27017 |

---

## Task 1: Image that prints a file

**Dockerfile** (`task1/Dockerfile`)

```dockerfile
FROM ubuntu
LABEL maintainer="you@gmail.com"
COPY myfile /app/
RUN echo "my text" >> /app/myfile
ADD https://www.python.org/static/community_logos/python-logo.png /app/
WORKDIR /app
CMD ["cat", "myfile"]
```

| Instruction | Purpose |
|-------------|---------|
| `COPY` | Copies `myfile` into `/app/` |
| `RUN` | Appends a line while the image is built |
| `ADD` | Downloads the Python logo from a URL |
| `WORKDIR` | Sets `/app` as the working directory |
| `CMD` | Prints `myfile` when the container starts |

**Commands**

```bash
docker build -t my-ubuntu:1.0 .
docker images
docker run --name my-ubuntu-demo my-ubuntu:1.0
docker logs my-ubuntu-demo
```

**Result:** the container prints `Hello from myfile` and `my text`, then exits. The logs show the same two lines.

<details>
<summary>Screenshots for Task 1</summary>

**Dockerfile**

![Dockerfile](screenshots/task1_dockerfile.png)

**Image build**

![Image build](screenshots/task1_image_build.png)

**Images list and container run**

![Images list and container run](screenshots/task1_image_run.png)

**Container logs**

![Container logs](screenshots/task1_container_logs.png)

</details>

---

## Task 2: HTML page on port 3000

**Dockerfile** (`task2/Dockerfile`)

```dockerfile
FROM ubuntu
LABEL maintainer="you@gmail.com"
RUN apt-get update && apt-get install -y python3
ENV PAGE_TITLE="DevOps"
WORKDIR /app
RUN echo "<title>$PAGE_TITLE</title><h1>I am a DevOps engineer</h1>" > index.html
EXPOSE 3000
CMD ["python3", "-m", "http.server", "3000", "--bind", "0.0.0.0"]
```

**Commands**

```bash
docker build -t my-ubuntu:1.1 .
docker run -d --name my-ubuntu-web -p 3000:3000 my-ubuntu:1.1
docker ps
```

**Result:** opening `http://<server-ip>:3000` shows the tab title **DevOps** and the heading **I am a DevOps engineer**.

> `EXPOSE` only documents the port. The `-p 3000:3000` option is what publishes it on the host.

<details>
<summary>Screenshots for Task 2</summary>

**Dockerfile**

![Dockerfile](screenshots/task2_web_files.png)

**Image build**

![Image build](screenshots/task2_image_build.png)

**Container running on port 3000**

![Container running on port 3000](screenshots/task2_container_running.png)

**Web page in the browser**

![Web page in the browser](screenshots/task2_webpage.png)

</details>

---

## Task 3: CMD vs ENTRYPOINT

**`task3/cmd/Dockerfile`**

```dockerfile
FROM ubuntu
CMD ["echo", "Hello from CMD"]
```

**`task3/entrypoint/Dockerfile`**

```dockerfile
FROM ubuntu
ENTRYPOINT ["echo", "Hello from ENTRYPOINT"]
```

**Commands**

```bash
docker build -t my-image:cmd .
docker run my-image:cmd
docker run my-image:cmd ls -l

docker build -t my-image:entrypoint .
docker run my-image:entrypoint
docker run my-image:entrypoint goodbye
```

| Command | Output | Why |
|---------|--------|-----|
| `docker run my-image:cmd` | `Hello from CMD` | Default `CMD` runs |
| `docker run my-image:cmd ls -l` | Directory listing | Argument **replaces** `CMD` |
| `docker run my-image:entrypoint` | `Hello from ENTRYPOINT` | `ENTRYPOINT` runs |
| `docker run my-image:entrypoint goodbye` | `Hello from ENTRYPOINT goodbye` | Argument is **appended** |

<details>
<summary>Screenshots for Task 3</summary>

**CMD Dockerfile**

![CMD Dockerfile](screenshots/task3_cmd_dockerfile.png)

**CMD image build**

![CMD image build](screenshots/task3_cmd_build.png)

**CMD default vs replaced**

![CMD default vs replaced](screenshots/task3_cmd_run.png)

**ENTRYPOINT Dockerfile**

![ENTRYPOINT Dockerfile](screenshots/task3_entrypoint_dockerfile.png)

**ENTRYPOINT image build**

![ENTRYPOINT image build](screenshots/task3_entrypoint_build.png)

**ENTRYPOINT with and without argument**

![ENTRYPOINT with and without argument](screenshots/task3_entrypoint_run.png)

</details>

---

## Task 4: Container networking

Containers on a user-defined bridge network can find each other by name.

```mermaid
flowchart LR
    subgraph app-net [app-net bridge network]
        N[nginx]
        A[alpine - temporary]
        U[ubuntu-app-net]
    end
    A -->|ping / wget nginx| N
    U -->|ping / curl nginx| N
```

**Commands**

```bash
docker network ls
docker network create app-net
docker network ls
docker run -d --name nginx --network app-net nginx:alpine

docker run --rm --network app-net alpine ping -c 3 nginx
docker run --rm --network app-net alpine wget -qO- http://nginx

docker run -it --network app-net --name ubuntu-app-net ubuntu /bin/bash
# inside the container
apt update && apt install -y iputils-ping curl
curl http://nginx
ping nginx
# detach with Ctrl+P then Ctrl+Q

docker network inspect app-net
docker network disconnect app-net nginx
docker network connect app-net nginx
docker rm -f nginx
docker rm -f ubuntu-app-net
docker network rm app-net
```

**Result:** the name `nginx` resolves to the container's IP, so ping and HTTP requests work without any host port mapping.

<details>
<summary>Screenshots for Task 4</summary>

**Network setup and NGINX start**

![Network setup and NGINX start](screenshots/task4_network_setup.png)

**Alpine ping by name**

![Alpine ping by name](screenshots/task4_alpine_ping.png)

**Alpine HTTP request**

![Alpine HTTP request](screenshots/task4_alpine_http.png)

**Ubuntu tools installed**

![Ubuntu tools installed](screenshots/task4_ubuntu_packages.png)

**Ubuntu curl**

![Ubuntu curl](screenshots/task4_ubuntu_http.png)

**Ubuntu ping**

![Ubuntu ping](screenshots/task4_ubuntu_ping.png)

**Network inspect**

![Network inspect](screenshots/task4_network_inspect.png)

**Cleanup**

![Cleanup](screenshots/task4_network_cleanup.png)

</details>

---

## Task 5: MongoDB and mongo-express

```mermaid
flowchart LR
    B[Browser :8081] --> ME[mongo-express]
    subgraph mongo-network
        ME -->|mongodb:27017| DB[(mongodb)]
    end
```

**Commands**

```bash
docker pull mongo
docker pull mongo-express
docker images
docker network create mongo-network
docker network ls

docker run -d \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb \
  --network mongo-network \
  mongo

docker run -d \
  -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  --network mongo-network \
  --name mongo-express \
  mongo-express
```

| Credentials | Username | Password |
|-------------|----------|----------|
| MongoDB (database) | `admin` | `password` |
| mongo-express (web login) | `admin` | `pass` |

> These are demo values for this exercise only.

<details>
<summary>Screenshots for Task 5</summary>

**Pull mongo**

![Pull mongo](screenshots/task5_mongo_pull.png)

**Pull mongo-express**

![Pull mongo-express](screenshots/task5_mongo_express_pull.png)

**Images and mongo-network**

![Images and mongo-network](screenshots/task5_images_network.png)

**Start both containers**

![Start both containers](screenshots/task5_containers_run.png)

**mongo-express page**

![mongo-express page](screenshots/task5_mongo_express_webpage.png)

</details>

---

## Task 6: Node.js app on the host and in Docker

```mermaid
flowchart TD
    subgraph Host run
        H[node server.js] -->|localhost:27017| M1[(mongodb)]
    end
    subgraph Docker run
        C[my-app container] -->|mongodb:27017| M2[(mongodb)]
    end
```

**1. Recreate MongoDB with a published port, free port 3000**

```bash
docker stop mongodb
docker rm mongodb
docker run -d \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb \
  --network mongo-network \
  mongo
docker restart mongo-express
docker stop my-ubuntu-web
```

**2. Run on the host** (`server.js` uses `localhost`)

```bash
cd ~
git clone https://github.com/WaqasSaleem97/nodejs-app.git
cd nodejs-app/app
# server.js: let mongoUrlLocal = "mongodb://admin:password@localhost:27017";
npm install
node server.js
```

**3. Build and run in Docker** (`server.js` uses `mongodb`)

```bash
# server.js: let mongoUrlLocal = "mongodb://admin:password@mongodb:27017";
cd ~/nodejs-app
docker build -t my-app:1.0 .
docker run -d \
  -p 3000:3000 \
  --network mongo-network \
  --name my-app \
  my-app:1.0
```

| Where the app runs | Database host in the URL | Why |
|--------------------|--------------------------|-----|
| Ubuntu host | `localhost` | MongoDB's port 27017 is published to the host |
| Docker container | `mongodb` | Container name resolves on `mongo-network` |

<details>
<summary>Screenshots for Task 6</summary>

**localhost connection line**

![localhost connection line](screenshots/task6_server_js.png)

**App running on the host**

![App running on the host](screenshots/task6_app_running.png)

**App in the browser (host)**

![App in the browser (host)](screenshots/task6_webpage.png)

**mongodb connection line**

![mongodb connection line](screenshots/task6_container_server_js.png)

**Build my-app:1.0**

![Build my-app:1.0](screenshots/task6_image_build.png)

**App in the browser (Docker)**

![App in the browser (Docker)](screenshots/task6_container_webpage.png)

</details>

---

## Troubleshooting notes

| Problem | Cause | Fix |
|---------|-------|-----|
| `apt` hangs with "Network is unreachable" (IPv6) | `apt` tried IPv6 first | `echo 'Acquire::ForceIPv4 "true";' \| sudo tee /etc/apt/apt.conf.d/99force-ipv4` |
| Port 8081 refused | mongo-express started before MongoDB was ready | Wait, then `docker restart mongo-express` |
| `npm install` shows warnings and vulnerabilities | Older app and lockfile | Expected; do not run `npm audit fix` |
| Port 3000 already in use | Another container or `node` still running | `docker stop my-ubuntu-web` and stop `node server.js` with Ctrl+C |

## Cleanup

```bash
docker rm -f my-app mongo-express mongodb my-ubuntu-web my-ubuntu-demo
docker network rm mongo-network
```

## Screenshots checklist

All 33 required screenshots are saved in `screenshots/`: Task 1 (4), Task 2 (4), Task 3 (6), Task 4 (8), Task 5 (5), Task 6 (6).

The bonus task (publishing an image to AWS ECR) was not attempted.

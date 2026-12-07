# Lab 09: Docker Volumes and Data Persistence

**GitHub Username:** sadia612
**Environment:** Ubuntu server (`sadia612@ubuntu`)
**Repository:** DevOps | **Directory:** `Labs/Lab09`

## Overview

This lab covers how Docker keeps data outside a container's lifecycle: volumes declared in an image, anonymous volumes, bind mounts, named volumes, MongoDB persistence, and volume cleanup.

## Directory Structure

```
Lab09/
├── README.md
├── Lab9_Solution.pdf
├── task1/
│   └── Dockerfile
└── screenshots/
    └── (13 screenshots)
```

## Tasks

### Task 1: Share a Docker Volume Between Containers
- `task1/Dockerfile` declares `VOLUME ["/myvolume1"]`.
- Built the image: `docker build -t volume-demo .`
- `container1` wrote `Data` to `/myvolume1/myfile`.
- `docker inspect container1 --format '{{json .Mounts}}'` showed `Type: volume` and `Destination: /myvolume1`.
- `container2` used `--volumes-from container1` and read `Data` from the same file.

### Task 2: Anonymous Volume
- `docker run -it --name anonymous -v /data --privileged ubuntu /bin/bash` created an anonymous volume.
- Wrote `anonymous.txt`; `container3` read it using `--volumes-from anonymous`.

### Task 3: Bind Mount
- Mounted `~/host` to `/data` in container `hc` with `-v ~/host:/data`.
- A file created in the container (`test.txt`, containing `Test Data`) appeared on the host in `~/host`.

### Task 4: Named Volume
- Created `shared-data`; one `--rm` container wrote `hello` to `message.txt`, another read it back.

### Task 5: MongoDB Persistence
- Started `mongodb` with `-v mongo-data:/data/db` and inserted `{course: "Docker"}`.
- Removed the container, started `mongodb-new` with the same volume, and the document was still there.

### Task 6: Inspect and Clean Up
- Inspected `shared-data` and `mongo-data` with `docker volume inspect` and listed their files under `/var/lib/docker/volumes/<name>/_data`.
- Checked dependent containers with `docker ps -a --filter volume=shared-data`, then ran `docker volume rm shared-data`.
- Listed unused volumes with `docker volume ls --filter dangling=true` and ran `docker volume prune`.

## Key Commands

| Purpose | Command |
|---|---|
| Build image | `docker build -t volume-demo .` |
| Inspect mounts | `docker inspect <container> --format '{{json .Mounts}}'` |
| Reuse a volume | `docker run --volumes-from <container> ubuntu` |
| Anonymous volume | `docker run -v /data ubuntu` |
| Bind mount | `docker run -v ~/host:/data ubuntu` |
| Named volume | `docker volume create <name>` / `docker run -v <name>:/data ubuntu` |
| Inspect volume | `docker volume inspect <name>` |
| Remove volume | `docker volume rm <name>` |
| Remove unused volumes | `docker volume prune` |

## Screenshots

| Task | File |
|---|---|
| 1 | `task1_image_build.png`, `task1_container1_write.png`, `task1_volume_inspect.png`, `task1_container2_read.png` |
| 2 | `task2_anonymous_volume.png` |
| 3 | `task3_bind_mount.png` |
| 4 | `task4_named_volume.png` |
| 5 | `task5_mongodb_insert.png`, `task5_mongodb_persistence.png` |
| 6 | `task6_shared_data_inspect.png`, `task6_mongo_data_inspect.png`, `task6_volume_remove.png`, `task6_volume_prune.png` |

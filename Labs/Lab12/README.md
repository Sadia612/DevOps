# Lab 12: Jenkins Freestyle CI — Maven Builds and Docker Image Publishing

**Name:** Sadia
**Registration No.:** 2023-BCS-075
**GitHub Username:** sadia612

## Overview

In this lab I ran Jenkins LTS in Docker, completed the setup wizard, configured Maven and Node.js, and used Freestyle jobs to build a Java application with Maven and publish its Docker image to Docker Hub and Nexus.

## Tasks Completed

1. **Install Jenkins and complete initial setup:** Jenkins container on host port 8000 with the `jenkins_home` named volume; located the initial admin password file and finished the setup wizard.
2. **Configure Maven and Node.js:** `maven-3` and `my-nodejs` tool installations, NodeJS plugin, and Node.js/npm installed inside the container.
3. **Create and chain Freestyle jobs:** `1st-Job` (Maven and npm versions) automatically triggers `2nd-Job` (Node.js version).
4. **Check out a Git repository:** `Pull-Repo` job checks out `java-maven-app`; build records and workspace inspected inside the container.
5. **Run a script and build with Maven:** ran `freestyle-build.sh`, Maven `test` and `package`, and located the packaged JAR.
6. **Build and push a Docker image:** mounted the host Docker socket, built `java-maven-app:1.0`, and pushed it to Docker Hub using bound credentials.
7. **Push the image to Nexus:** tagged and pushed `java-maven-app:1.0` to the Nexus `docker-hosted` registry on port 8007.

## Files

```
Lab12/
├── README.md
├── Lab12_Solution.pdf
└── screenshots/   (25 screenshots)
```

No passwords or tokens are included in any screenshot.

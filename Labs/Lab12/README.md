# Lab 12: Jenkins Freestyle CI — Maven Builds and Docker Image Publishing

**Student:** YourName
**GitHub username:** YourGitHubUsername
**Server:** Ubuntu lab server (`192.168.255.130`)

## Overview

This lab runs Jenkins LTS in Docker, completes the setup wizard, configures Maven and Node.js, and uses Freestyle jobs to:

- check tool versions
- trigger a second job automatically
- check out a Git repository
- build a Java application with Maven
- publish the Docker image to Docker Hub and Nexus

## Repository Structure

```
DevOps/
└── Labs/
    └── Lab12/
        ├── README.md
        ├── Lab12_Solution.pdf
        ├── assets/
        └── screenshots/
```

---

## Task 1: Install Jenkins and Complete Initial Setup

Started Jenkins LTS with host port 8000 mapped to Jenkins' web port 8080, port 50000 for agents, and the named volume `jenkins_home`.

```bash
docker run -d --name jenkins \
  -p 8000:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --restart unless-stopped \
  jenkins/jenkins:lts

docker ps | grep jenkins
docker volume inspect jenkins_home
sudo ls /var/lib/docker/volumes/jenkins_home/_data
sudo ls /var/lib/docker/volumes/jenkins_home/_data/secrets
```

The initial admin password was read from `/var/jenkins_home/secrets/initialAdminPassword` inside the container. The same file exists on the host under the volume mount point. The wizard was finished with the suggested plugins and an administrator account.

| Screenshot | File |
|---|---|
| Jenkins container running | ![task1_jenkins_running](screenshots/task1_jenkins_running.png) |
| Volume mount point and secrets directory | ![task1_jenkins_volume](screenshots/task1_jenkins_volume.png) |
| Jenkins dashboard | ![task1_jenkins_dashboard](screenshots/task1_jenkins_dashboard.png) |

---

## Task 2: Configure Maven and Node.js in Jenkins

- **Manage Jenkins → Tools:** added Maven installation `maven-3` (Install automatically, Maven 3.9.x).
- **Manage Jenkins → Plugins:** installed the NodeJS plugin.
- **Manage Jenkins → Tools:** added NodeJS installation `my-nodejs` (Install automatically, Node.js 26.x).
- Installed Node.js and npm directly in the Jenkins container:

```bash
docker exec -u 0 -it jenkins bash
apt update && apt install -y curl gnupg
curl -fsSL https://deb.nodesource.com/setup_26.x -o nodesource_setup.sh
bash nodesource_setup.sh
apt install -y nodejs
node --version
npm --version
```

| Screenshot | File |
|---|---|
| Maven installation | ![task2_jenkins_maven](screenshots/task2_jenkins_maven.png) |
| NodeJS plugin installed | ![task2_jenkins_nodejs_plugin](screenshots/task2_jenkins_nodejs_plugin.png) |
| NodeJS installation | ![task2_jenkins_nodejs_tool](screenshots/task2_jenkins_nodejs_tool.png) |
| Node.js and npm versions | ![task2_nodejs_versions](screenshots/task2_nodejs_versions.png) |

---

## Task 3: Create and Chain Freestyle Jobs

- **1st-Job:** an *Invoke top-level Maven targets* step (`maven-3`, goal `--version`), then an *Execute shell* step running `npm --version`.
- **2nd-Job:** an *Execute shell* step running `node --version`.
- **Post-build action** on 1st-Job: *Build other projects* → `2nd-Job`, *Trigger only if build is stable*.
- Running 1st-Job started 2nd-Job automatically (`Started by upstream project "1st-Job"`).

| Screenshot | File |
|---|---|
| Maven console output | ![task3_maven_console](screenshots/task3_maven_console.png) |
| npm console output | ![task3_npm_console](screenshots/task3_npm_console.png) |
| Downstream trigger setting | ![task3_downstream_trigger](screenshots/task3_downstream_trigger.png) |
| 2nd-Job console output | ![task3_nodejs_console](screenshots/task3_nodejs_console.png) |

---

## Task 4: Check Out a Git Repository in Jenkins

Created the Freestyle job `Pull-Repo` with:

- **Repository URL:** `https://github.com/WaqasSaleem47/java-maven-app.git`
- **Credentials:** none (public repository)
- **Branch Specifier:** `*/main`

Inspected the build records and workspace inside the container:

```bash
docker exec -it jenkins bash
ls /var/jenkins_home
ls /var/jenkins_home/jobs/
ls /var/jenkins_home/jobs/Pull-Repo/
ls /var/jenkins_home/jobs/Pull-Repo/builds/
ls /var/jenkins_home/jobs/Pull-Repo/builds/1/
ls /var/jenkins_home/workspace/
ls /var/jenkins_home/workspace/Pull-Repo/
ls /var/jenkins_home/workspace/Pull-Repo@tmp
```

| Screenshot | File |
|---|---|
| Git configuration | ![task4_pull_repo_git_config](screenshots/task4_pull_repo_git_config.png) |
| Build console output | ![task4_pull_repo_console](screenshots/task4_pull_repo_console.png) |
| Job and build files | ![task4_pull_repo_build_files](screenshots/task4_pull_repo_build_files.png) |
| Workspace contents | ![task4_pull_repo_workspace](screenshots/task4_pull_repo_workspace.png) |

---

## Task 5: Run a Script and Build with Maven

- Changed **Branch Specifier** to `*/jenkins-jobs`.
- Added an *Execute shell* step:

```bash
chmod +x freestyle-build.sh
./freestyle-build.sh
```

- Added a Maven step with goal `test` (runs `AppTest.java`).
- Added a second Maven step with goal `package` to build the JAR.
- Verified the JAR in the workspace:

```bash
ls /var/jenkins_home/workspace/Pull-Repo/
ls /var/jenkins_home/workspace/Pull-Repo/target
```

| Screenshot | File |
|---|---|
| Script console output | ![task5_freestyle_script_console](screenshots/task5_freestyle_script_console.png) |
| Maven test output | ![task5_maven_test_console](screenshots/task5_maven_test_console.png) |
| Maven package output | ![task5_maven_package_console](screenshots/task5_maven_package_console.png) |
| JAR in `target/` | ![task5_maven_jar](screenshots/task5_maven_jar.png) |

---

## Task 6: Build and Push a Docker Image from Jenkins

Recreated the Jenkins container with the Docker socket and CLI mounted (the `jenkins_home` volume keeps all jobs and settings):

```bash
docker stop jenkins
docker rm jenkins
which docker

docker run -d --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(which docker):/usr/bin/docker:ro" \
  --restart unless-stopped \
  jenkins/jenkins:lts
```

The socket permissions were changed temporarily (isolated lab only) so the Jenkins user could run Docker:

```bash
docker exec -u 0 -it jenkins bash
chmod 666 /var/run/docker.sock
exit
```

Verified with `docker pull redis` and `docker images | grep redis`.

In `Pull-Repo`, the shell step from Task 5 was removed. The Maven `test` and `package` steps were kept, and an *Execute shell* step was added:

```bash
docker build -t java-maven-app:1.0 .
```

Created the public Docker Hub repository `java-maven-app`, then bound the Docker Hub credential with *Use secret text(s) or file(s)* (variables `USERNAME` and `PASSWORD`) and replaced the shell step with:

```bash
docker build -t <docker-username>/java-maven-app:1.0 .
echo $PASSWORD | docker login -u $USERNAME --password-stdin
docker push <docker-username>/java-maven-app:1.0
```

| Screenshot | File |
|---|---|
| Redis image | ![task6_redis_image](screenshots/task6_redis_image.png) |
| Docker build console | ![task6_docker_build_console](screenshots/task6_docker_build_console.png) |
| `java-maven-app:1.0` image | ![task6_java_maven_image](screenshots/task6_java_maven_image.png) |
| Docker Hub tag | ![task6_dockerhub_tag](screenshots/task6_dockerhub_tag.png) |

---

## Task 7: Push the Docker Image to Nexus Repository

- Started the existing `nexus` container (web UI on port 8006, Docker registry on port 8007) and checked that `docker-hosted` is online with Docker Bearer Token Realm active.
- Added the lab registry to `/etc/docker/daemon.json` and reloaded Docker:

```json
{
  "insecure-registries": [
    "<NEXUS_URL>:8007"
  ]
}
```

```bash
sudo systemctl reload docker
```

- Added a second credential binding in `Pull-Repo` (`NEXUS_USERNAME`, `NEXUS_PASSWORD`) and updated the shell step:

```bash
docker build -t <docker-username>/java-maven-app:1.0 -t java-maven-app:1.0 .
echo $PASSWORD | docker login -u $USERNAME --password-stdin
docker push <docker-username>/java-maven-app:1.0

docker tag java-maven-app:1.0 <NEXUS_URL>:8007/java-maven-app:1.0
echo $NEXUS_PASSWORD | docker login -u $NEXUS_USERNAME --password-stdin <NEXUS_URL>:8007
docker push <NEXUS_URL>:8007/java-maven-app:1.0
```

| Screenshot | File |
|---|---|
| Nexus push console | ![task7_nexus_push_console](screenshots/task7_nexus_push_console.png) |
| Image and tag in Nexus | ![task7_nexus_image_tag](screenshots/task7_nexus_image_tag.png) |

---

## Troubleshooting Notes

- **Missing plugin dependencies after the wizard:** the Manage Jenkins page showed dependency errors for `workflow-durable-task-step` and `pipeline-build-step`. They were fixed with:
  ```bash
  docker exec -u 0 -it jenkins jenkins-plugin-cli --plugins workflow-durable-task-step pipeline-build-step nodejs
  docker restart jenkins
  ```
- **`apt` could not connect to the proxy during the Node.js install:** `apt` failed with *Connection refused* on the lab proxy and `gnupg` could not be installed. After the proxy became reachable, `apt update` and the NodeSource install succeeded.

## Security Notes

- The initial admin password, the Jenkins admin password, and the Docker Hub and Nexus tokens are not included in any screenshot or file in this submission.
- Registry credentials are passed to the jobs through Jenkins credential bindings, not typed into the shell commands.
- The Docker socket permission change (`chmod 666`) and the HTTP insecure registry were used only on the isolated lab server.

## Submission

```bash
cd ~/DevOps
git add Labs/Lab12
git commit -m "Add Lab 12 solution"
git push
```

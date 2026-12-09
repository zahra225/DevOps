# Lab 11: Publish and Run Docker Images with Docker Hub

**Student:** zahra225
**Server:** zahra225@ubuntu (192.168.255.130)
**Docker Hub image:** `zahra225/my-app:1.0`
**Submission directory:** `Labs/Lab11`

## Lab Objective

- Build and tag an image for a repository in my Docker Hub namespace.
- Use a personal access token to sign in to Docker CLI and push the image.
- Update Compose to pull the published app image, then verify the full stack in the terminal and the browser.
- Tag and push the app image to a Nexus Docker hosted repository.
- Log out of both registries and verify that their saved logins are removed.

## Directory Structure

```
Labs/Lab11/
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

---

## Task 1: Build and Push an Image to Docker Hub

### 1. Build the image

```bash
cd ~/nodejs-app-staging
docker build -t zahra225/my-app:1.0 .
```

![Image build](screenshots/task1_image_build.png)

### 2. Push while signed out (denied)

```bash
docker logout
docker push zahra225/my-app:1.0
```

The push was denied because the CLI had no Docker Hub credentials.

![Push denied](screenshots/task1_push_denied.png)

### 3. Log in with a personal access token

A token with **Repo Read & Write** permission was generated in Docker Hub and used as the password.

```bash
docker login -u zahra225
```

![Docker login](screenshots/task1_docker_login.png)

### 4. Push the image

```bash
docker push zahra225/my-app:1.0
```

![Image push](screenshots/task1_image_push.png)

### 5. Verify the tag on Docker Hub

Tag `1.0` is listed under the Tags tab of the `my-app` repository.

![Docker Hub tag](screenshots/task1_dockerhub_tag.png)

### 6. Remove the local image

```bash
docker rmi zahra225/my-app:1.0
```

![Local image removed](screenshots/task1_local_image_removed.png)

---

## Task 2: Run the Docker Hub Image with Compose

### 1. Update `compose.yaml`

`build: .` was removed from the `my-app` service and the image was set to the published Docker Hub image.

```yaml
services:
  my-app:
    image: docker.io/zahra225/my-app:1.0
```

![Compose file](screenshots/task2_registry_compose.png)

### 2. Start the stack

```bash
docker compose up -d
```

Compose pulled the app image from Docker Hub because the local copy was removed in Task 1.

![Compose pull](screenshots/task2_compose_pull.png)

### 3. Check the services

```bash
docker compose ps
```

![Compose ps](screenshots/task2_compose_ps.png)

### 4. Mongo Express

Opened `http://192.168.255.130:8080` and signed in with `admin` / `pass`.

![Mongo Express](screenshots/task2_mongo_express_webpage.png)

### 5. Node.js profile page

Opened `http://192.168.255.130:3000`. The User profile page loads.

![Profile page](screenshots/task2_profile_webpage.png)

---

## Task 3: Push an Image to the Nexus Registry

Nexus web interface runs on port `8006` and the Docker registry (`docker-hosted`) on port `8007`.
`/etc/docker/daemon.json` was configured to allow the HTTP registry:

```json
{
  "insecure-registries": [
    "192.168.255.130:8007"
  ]
}
```

### 1. Log in to Nexus

```bash
docker login 192.168.255.130:8007
```

![Nexus login](screenshots/task3_nexus_login.png)

### 2. Tag and push the image

```bash
docker tag zahra225/my-app:1.0 192.168.255.130:8007/my-app:1.0
docker push 192.168.255.130:8007/my-app:1.0
```

![Nexus push](screenshots/task3_nexus_push.png)

### 3. Verify the tag in Nexus

Browse → `docker-hosted` → `v2` → `my-app` → `tags` shows `1.0`.

![Nexus tag](screenshots/task3_nexus_tag.png)

---

## Task 4: Log Out of Docker Hub and Nexus

The Docker config (`~/.docker/config.json`) was checked privately before and after logout. It is not included in the screenshots.

```bash
docker logout
docker logout 192.168.255.130:8007
```

![Registry logout](screenshots/task4_registry_logout.png)

---

## Summary

I built and published a Docker image, authenticated using a personal access token, and used Compose to pull and run the same image from Docker Hub. I also tagged and pushed the image to Nexus, then logged out of both registries.

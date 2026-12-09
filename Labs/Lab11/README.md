# Lab 11: Publish and Run Docker Images with Docker Hub

- **Execution environment:** Your assigned Ubuntu server
- **Submission repository:** DevOps
- **Submission directory:** `Labs/Lab11`
- **Screenshot directory:** `Labs/Lab11/screenshots`

Build the Node.js image from the staging branch and publish it to Docker Hub. Then run the app, MongoDB, and Mongo Express with Docker Compose using the published image, and push the same image to your Nexus registry.

```
DevOps/
└── Labs/
    └── Lab11/
        ├── README.md
        ├── Lab11_Solution.pdf
        ├── assets/                  # Instructor registry examples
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

The instructor supplies this README and the example images in `assets/`. Keep the Node.js clone at `~/nodejs-app-staging` and save your own screenshots in the lab submission folder.

## Lab Objective

- Build and tag an image for a repository in your Docker Hub namespace.
- Use a personal access token to sign in to Docker CLI and push the image.
- Update Compose to pull the published app image, then verify the full stack in the terminal and the browser.
- Tag and push the app image to a Nexus Docker hosted repository.
- Log out of both registries and verify that their saved logins are removed.

## Prerequisites

- Git, Docker, and Docker Compose installed on your assigned Ubuntu server.
- A Docker Hub account with a verified email address.
- Ports 3000, 8080, and 27017 free on the Ubuntu server. Finish Lab 10 Task 7 cleanup first if that stack is still running.
- For Task 3, use your Lab 06 Nexus instance with ports 8006 and 8007. If it was deleted, Task 3 shows how to recreate it.

## Task List

1. Task 1: Build and Push an Image to Docker Hub
2. Task 2: Run the Docker Hub Image with Compose
3. Task 3: Push an Image to the Nexus Registry
4. Task 4: Log Out of Docker Hub and Nexus
5. Final Submission Checklist

## Submission

### Screenshot Rules

Read these rules before starting.

- Exam evaluation screenshots are not graded. They are for practice only and do not count toward the lab marks.
- Use an Ubuntu account whose terminal prompt shows your registered GitHub username before `@` and `ubuntu` as the hostname: `YourGitHubUsername@ubuntu:~$`. The comparison is case-insensitive, but the spelling must match the `user_name` registered in the Student Marks Portal.
- For terminal evidence, show your `YourGitHubUsername@ubuntu` prompt, the required commands and their output. For browser evidence, show the page and its address bar with your Ubuntu terminal prompt visible beside it.
- Follow the screenshot instruction directly below each step. When a step asks for multiple commands in one screenshot, keep those commands and their relevant outputs together.
- Save your screenshots inside `Labs/Lab11/screenshots/`.
- Use the exact filenames and capitalization given below.
- Keep the terminal text clear and readable.
- Keep your screenshots unedited, with the required commands and their relevant output visible.
- Do not expose real passwords, access tokens, private keys or other secrets.
- Capture your own work. Do not copy or reuse another student's screenshots.
- Commit and push your complete `Labs/Lab11` directory to your DevOps repository before the deadline.

### Required Screenshot Filenames

Lab 11 requires these 15 guided-task screenshots:

```
task1_image_build.png
task1_push_denied.png
task1_docker_login.png
task1_image_push.png
task1_dockerhub_tag.png
task1_local_image_removed.png
task2_registry_compose.png
task2_compose_pull.png
task2_compose_ps.png
task2_mongo_express_webpage.png
task2_profile_webpage.png
task3_nexus_login.png
task3_nexus_push.png
task3_nexus_tag.png
task4_registry_logout.png
```

## Getting Started

In your existing DevOps repository, create the Lab 11 screenshot directory:

```bash
mkdir -p ~/DevOps/Labs/Lab11/screenshots
```

Replace `DOCKERHUB_USERNAME` in the commands and YAML with your Docker Hub username. For example, the Docker Hub user `studentdemo` would use `studentdemo/my-app:1.0` as the image tag.

## Task 1: Build and Push an Image to Docker Hub

1. On your assigned Ubuntu server, clone the staging branch into `~/nodejs-app-staging`:

   ```bash
   git clone --branch staging --single-branch https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
   ```

   If you already cloned staging for Lab 10, reuse the existing folder once it is up to date. Open the cloned repository:

   ```bash
   cd ~/nodejs-app-staging
   ```

2. Build the image and tag it for your own Docker Hub repository:

   ```bash
   docker build -t DOCKERHUB_USERNAME/my-app:1.0 .
   ```

   **Screenshot as `task1_image_build.png`**, showing the build command and the successful tag for your Docker Hub namespace.

3. Sign in to Docker Hub. If you start on Docker Home, open the app menu and choose Docker Hub. Under **My Hub → Repositories**, choose **Create repository**. Select your own namespace, enter `my-app` as the repository name, choose **Public** for this lab, and select **Create**.

4. Try to push while signed out of Docker CLI. If this lab account is already signed in to Docker Hub on the Ubuntu terminal, run `docker logout` first. Signing in to the website does not sign in the CLI.

   ```bash
   docker push DOCKERHUB_USERNAME/my-app:1.0
   ```

   The CLI should report an authentication or access error because it has no Docker Hub credentials.

   **Screenshot as `task1_push_denied.png`**, showing the first push command and the authentication or access denial.

5. In Docker Home, open your avatar menu and choose **Account settings → Personal access tokens → Generate new token**. Give the token a description, set an expiration that covers the lab, and select **Repo Read & Write**. Select **Generate** and copy the token when Docker displays it. Keep the token out of screenshots and the submission.

6. Back in the same Ubuntu terminal, sign in using your Docker Hub username:

   ```bash
   docker login -u DOCKERHUB_USERNAME
   ```

   When the CLI asks for the password, paste the token and press Enter. Wait for `Login Succeeded`.

   **Screenshot as `task1_docker_login.png`**, showing the login command and `Login Succeeded`, with the token out of view.

7. Push the same image again:

   ```bash
   docker push DOCKERHUB_USERNAME/my-app:1.0
   ```

   **Screenshot as `task1_image_push.png`**, showing the successful push of tag `1.0`.

8. Reopen your `my-app` repository in Docker Hub and look for the `1.0` tag on the Tags tab.

   **Screenshot as `task1_dockerhub_tag.png`**, showing your `my-app` repository with tag `1.0`, the Docker Hub address bar, and your Ubuntu terminal beside the browser.

9. After verifying the tag in Docker Hub, remove the local copy by its tag:

   ```bash
   docker rmi DOCKERHUB_USERNAME/my-app:1.0
   ```

   The tag remains available on Docker Hub for Task 2.

   **Screenshot as `task1_local_image_removed.png`**, showing the `docker rmi` command and the local tag being removed.

**Screenshots required:** `task1_image_build.png`, `task1_push_denied.png`, `task1_docker_login.png`, `task1_image_push.png`, `task1_dockerhub_tag.png`, `task1_local_image_removed.png`

## Task 2: Run the Docker Hub Image with Compose

1. In `~/nodejs-app-staging/compose.yaml`, find the `my-app` service. Remove `build: .` and replace `image: my-app:1.0` with the published image reference. For Docker Hub, the registry is `docker.io` and the namespace is your Docker Hub username.

   ```yaml
   services:
     my-app:
       image: docker.io/DOCKERHUB_USERNAME/my-app:1.0
   ```

   The snippet shows the changed portion only. Keep the rest of the `my-app` settings, the MongoDB and Mongo Express services, and the volume definition.

   **Screenshot as `task2_registry_compose.png`**, showing the updated `my-app` service using the Docker Hub image, with no `build: .` in that service.

2. From `~/nodejs-app-staging`, start the stack:

   ```bash
   docker compose up -d
   ```

   Compose pulls the app image from Docker Hub because you removed the local tag in Task 1.

   **Screenshot as `task2_compose_pull.png`**, showing `docker compose up -d` pulling the Hub image and starting the stack.

3. Check the services:

   ```bash
   docker compose ps
   ```

   **Screenshot as `task2_compose_ps.png`**, showing `my-app`, `mongodb`, and `mongo-express` running, with the 3000 and 8080 mappings visible.

4. Open `http://<server-ip>:8080` in your browser and sign in to Mongo Express with username `admin` and password `pass`. Use your assigned Ubuntu server's IP address.

   **Screenshot as `task2_mongo_express_webpage.png`**, showing the Mongo Express page after sign-in, the address bar with port 8080, and your Ubuntu terminal beside the browser.

5. Open `http://<server-ip>:3000`. Confirm that the Node.js User profile page loads.

   **Screenshot as `task2_profile_webpage.png`**, showing the Node.js profile page, the address bar with port 3000, and your Ubuntu terminal beside the browser.

**Screenshots required:** `task2_registry_compose.png`, `task2_compose_pull.png`, `task2_compose_ps.png`, `task2_mongo_express_webpage.png`, `task2_profile_webpage.png`

## Task 3: Push an Image to the Nexus Registry

Use the Nexus instance from Lab 06. Replace `NEXUS_HOST` below with your assigned Ubuntu server's IP address. Port 8006 is for the Nexus web interface; port 8007 is for Docker commands.

1. If the `nexus` container is already running, reuse it. If it exists but is stopped, run `docker start nexus`. If it was deleted, recreate it:

   ```bash
   docker run -d \
     --name nexus \
     --restart unless-stopped \
     -p 8006:8081 \
     -p 8007:8007 \
     -v nexus-data:/nexus-data \
     sonatype/nexus3:latest
   ```

2. Wait for Nexus to open at `http://NEXUS_HOST:8006`. If this is a fresh Nexus instance, finish the initial setup in Lab 06, Task 1.

3. If the `docker-hosted` repository does not exist, follow Lab 06, Task 6 to create it. Check that it is online and its HTTP connector is 8007. In Nexus settings, open Realms and make sure **Docker Bearer Token Realm** is active.

4. On Ubuntu, configure Docker to allow HTTP for your lab registry:

   ```bash
   sudo mkdir -p /etc/docker
   sudo nano /etc/docker/daemon.json
   ```

   Add the entry below with your Ubuntu server's IP. If the file already contains settings, keep them and add the endpoint to the existing `insecure-registries` list or add that key if it is missing.

   ```json
   {
     "insecure-registries": [
       "NEXUS_HOST:8007"
     ]
   }
   ```

   Save the file and reload Docker so it applies the change:

   ```bash
   sudo systemctl reload docker
   ```

5. Sign in with a Nexus account that can push to `docker-hosted`:

   ```bash
   docker login NEXUS_HOST:8007
   ```

   **Screenshot as `task3_nexus_login.png`**, showing the registry address and `Login Succeeded` without any credentials.

6. Tag the Docker Hub image that Compose pulled in Task 2 for the Nexus registry:

   ```bash
   docker tag DOCKERHUB_USERNAME/my-app:1.0 \
     NEXUS_HOST:8007/my-app:1.0
   ```

7. Push that tag to Nexus:

   ```bash
   docker push NEXUS_HOST:8007/my-app:1.0
   ```

   **Screenshot as `task3_nexus_push.png`**, showing the push command and its successful result.

8. Open `http://NEXUS_HOST:8006` and select **Browse → docker-hosted**. Expand **v2 → my-app → tags** and check that `1.0` is listed.

   **Screenshot as `task3_nexus_tag.png`**, showing tag `1.0` in Nexus, the address bar with port 8006, and your Ubuntu terminal beside the browser.

**Screenshots required:** `task3_nexus_login.png`, `task3_nexus_push.png`, `task3_nexus_tag.png`

## Task 4: Log Out of Docker Hub and Nexus

Use the same Ubuntu account as in Tasks 1 and 3. Replace `NEXUS_HOST` with the IP address you used for the Nexus login in Task 3.

1. Check the Docker CLI configuration before logging out:

   ```bash
   cat ~/.docker/config.json
   ```

   Under `auths`, look for Docker Hub (usually `https://index.docker.io/v1/`) and your Nexus address (`NEXUS_HOST:8007`). If Docker uses a credential helper, it can store the credentials separately. View both config checks in this task privately; the file can contain encoded credentials. Do not screenshot or submit its contents.

2. Clear the config output from view and log out of Docker Hub:

   ```bash
   docker logout
   ```

3. Log out of Nexus:

   ```bash
   docker logout NEXUS_HOST:8007
   ```

   **Screenshot as `task4_registry_logout.png`**, showing both logout commands and their output in one terminal view. Keep the config file output out of the screenshot.

4. Check the Docker CLI configuration again:

   ```bash
   cat ~/.docker/config.json
   ```

   If the two registry entries were listed in `auths`, confirm they are gone. `auths` may be empty or absent if there are no other registry logins.

**Screenshot required:** `task4_registry_logout.png`

## Summary

You built and published a Docker image, authenticated using a personal access token, and used Compose to pull and run the same image from Docker Hub. You also tagged and pushed the image to Nexus, then logged out of both registries.

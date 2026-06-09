# Docker Container Security: Hands-On Lab

![Docker](https://img.shields.io/badge/Docker-Container%20Security-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner%20to%20Intermediate-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

This repository is a hands-on self-study lab for learning Docker container security from first principles.

The goal is not just to run Docker commands, but to understand what each command does, why each security issue matters, and how each improvement reduces risk.

By the end of the lab, you will build five progressively more secure versions of the same Node.js application:

1. Insecure default container
2. Container running as a non-root user
3. Container protected with `.dockerignore`
4. Multi-stage runtime image
5. Runtime-hardened container

---

## What You Will Learn

- How Docker images and containers work
- Why running containers as root is risky
- How secrets accidentally get copied into images
- How `.dockerignore` prevents sensitive files from entering the build context
- Why multi-stage builds reduce image size and attack surface
- How Docker runtime flags add kernel-level protection
- How to verify each security improvement with real commands

---

## Prerequisites

This lab assumes you are using Ubuntu or Debian with Docker installed.

Check Docker:

```bash
docker --version
```

If Docker is not installed:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

After running `usermod`, log out and log back in.

Confirm Docker works:

```bash
docker run hello-world
```

---

## Repository Structure

```text
docker-labs/
├── app.js
├── package.json
├── .env
├── .dockerignore
├── Dockerfile
├── Dockerfile.nonroot
└── Dockerfile.multistage
```

---

## Sample Application

The application is intentionally small. It starts an HTTP server and prints the user ID running inside the container.

This makes it easy to see whether the container is running as root or as a restricted user.

```js
const http = require('http');
const os = require('os');

const PORT = 3000;
const uid = process.getuid();
const username = uid === 0 ? 'root -- DANGER' : `non-root (uid: ${uid})`;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end(
    `App is running\n` +
    `User ID : ${uid}\n` +
    `Running as : ${username}\n` +
    `Hostname : ${os.hostname()}\n`
  );
});

server.listen(PORT, () => {
  console.log(`Server started on port ${PORT}`);
  console.log(`User ID inside container : ${uid}`);
  console.log(`Running as : ${username}`);
});
```

---

## Scenario 1: Insecure Default

The first Dockerfile uses Docker defaults.

```dockerfile
FROM node:20

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 3000

CMD ["npm", "start"]
```

Build and run:

```bash
docker build -f Dockerfile -t insecure-app .
docker run -p 3000:3000 insecure-app
```

Test the app:

```bash
curl http://localhost:3000
```

Expected output:

```text
App is running
User ID : 0
Running as : root -- DANGER
```

Inspect the leaked `.env` file:

```bash
docker exec -it $(docker ps -q) sh
cat /app/.env
```

Problem discovered:

- App runs as root
- `.env` is copied into the image
- Build tools remain in the final image
- No runtime restrictions are applied

---

## Scenario 2: Run as a Non-Root User

This version creates a dedicated system user and runs the app as that user.

```dockerfile
FROM node:20

WORKDIR /app

RUN groupadd -r appuser && useradd -r -g appuser appuser

COPY . .

RUN npm install
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 3000

CMD ["npm", "start"]
```

Build and run:

```bash
docker build -f Dockerfile.nonroot -t nonroot-app .
docker run -p 3000:3000 nonroot-app
```

Test:

```bash
curl http://localhost:3000
```

Expected output:

```text
App is running
User ID : 999
Running as : non-root (uid: 999)
```

Verify restricted permissions:

```bash
docker exec -it $(docker ps -q) sh
echo "test" > /etc/passwd
touch /bin/backdoor
```

Expected result:

```text
Permission denied
```

Improvement:

- The application no longer runs as root
- A compromised app has fewer permissions

Remaining issue:

- Secrets are still present in the image

---

## Scenario 3: Protect Secrets with `.dockerignore`

The `.dockerignore` file prevents sensitive files from entering the Docker build context.

```dockerignore
.git
.gitignore

node_modules

.env
.env.local
.env.production
.env.*
*.pem
*.key
*.cert
*.p12

Dockerfile*
docker-compose*
.dockerignore
```

Rebuild:

```bash
docker build -f Dockerfile.nonroot -t secure-copy-app .
```

Inspect files inside the image:

```bash
docker run --rm secure-copy-app find /app -type f
```

Confirm `.env` is gone:

```bash
docker run --rm secure-copy-app cat /app/.env
```

Expected result:

```text
cat: /app/.env: No such file or directory
```

Improvement:

- Secrets are excluded before the image is built
- Sensitive files never enter an image layer

Remaining issue:

- The image still contains build tools and is larger than necessary

---

## Scenario 4: Multi-Stage Build

Multi-stage builds separate the build environment from the runtime environment.

```dockerfile
FROM node:20 AS builder

WORKDIR /build

COPY package.json ./
RUN npm install
COPY app.js .

FROM node:20-slim

WORKDIR /app

RUN groupadd -r appuser && useradd -r -g appuser appuser

COPY --from=builder /build/app.js ./app.js
COPY --from=builder /build/node_modules ./node_modules

RUN chown -R appuser:appuser /app
USER appuser

EXPOSE 3000

CMD ["node", "app.js"]
```

Build all versions:

```bash
docker build -f Dockerfile -t insecure-app .
docker build -f Dockerfile.nonroot -t nonroot-app .
docker build -f Dockerfile.multistage -t multistage-app .
```

Compare image sizes:

```bash
docker images insecure-app nonroot-app multistage-app
```

Example result:

```text
REPOSITORY       SIZE
insecure-app     1.10GB
nonroot-app      1.10GB
multistage-app   240MB
```

Test missing runtime tools:

```bash
docker run -d -p 3000:3000 multistage-app
docker exec -it $(docker ps -q) sh
npm --version
curl --version
git --version
```

Expected result:

```text
not found
```

Improvement:

- Final image is much smaller
- Build tools are removed from runtime
- Attack surface is reduced

Remaining issue:

- Runtime permissions still need hardening

---

## Scenario 5: Runtime Hardening

The final step applies security controls when the container runs.

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  --memory="128m" \
  --cpus="0.5" \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  -p 3000:3000 \
  multistage-app
```

Test read-only filesystem:

```bash
docker exec -it $(docker ps -q) sh -c "echo test > /app/hacked.txt"
```

Expected result:

```text
Read-only file system
```

Verify resource limits:

```bash
docker inspect $(docker ps -q) | grep -E '"Memory"|"NanoCpus"'
```

Expected output:

```text
"Memory": 134217728,
"NanoCpus": 500000000,
```

Final test:

```bash
curl http://localhost:3000
```

Expected output:

```text
App is running
User ID : 999
Running as : non-root (uid: 999)
```

Improvement:

- Root filesystem is read-only
- Temporary writes are isolated to `/tmp`
- CPU and memory are limited
- Linux capabilities are dropped
- Privilege escalation is blocked

---

## Security Progression

| Scenario | Security Improvement | Status |
|---|---|---|
| 1. Insecure default | Baseline app runs | Insecure |
| 2. Non-root user | Reduces privilege if exploited | Better |
| 3. `.dockerignore` | Prevents secrets from entering image | Safer |
| 4. Multi-stage build | Removes build tools from runtime | Smaller and safer |
| 5. Runtime hardening | Adds kernel-level restrictions | Hardened |

---

## Docker Security Checklist

Use this checklist before pushing an image to a registry.

| Check | How to Verify |
|---|---|
| App does not run as root | `docker run --rm your-image whoami` |
| Secrets are excluded | `docker run --rm your-image find /app -type f` |
| `.env` is not present | `docker run --rm your-image cat /app/.env` should fail |
| Build context is controlled | `.dockerignore` exists |
| Build and runtime are separated | Dockerfile uses multiple `FROM` stages |
| Image is minimal | Use `slim`, `alpine`, or distroless base images where appropriate |
| Filesystem is read-only | Run with `--read-only` |
| Temporary writes are isolated | Use `--tmpfs /tmp` |
| Memory is limited | Use `--memory` |
| CPU is limited | Use `--cpus` |
| Capabilities are dropped | Use `--cap-drop=ALL` |
| Privilege escalation is blocked | Use `--security-opt no-new-privileges:true` |

---

## Useful Cleanup Commands

Stop running containers:

```bash
docker stop $(docker ps -q)
```

Remove unused Docker objects and build cache:

```bash
docker system prune -af
```

List images:

```bash
docker images
```

List containers:

```bash
docker ps -a
```

---

## Key Takeaways

- Docker defaults are convenient, but not production-secure.
- Running as non-root reduces the damage an attacker can do.
- `.dockerignore` is essential for keeping secrets out of images.
- Multi-stage builds reduce size and remove unnecessary tools.
- Runtime flags add protection beyond the Dockerfile.
- Every security improvement should be verified with commands, not assumed.

---

## License

This project is licensed under the MIT License.


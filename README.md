<div align="center">

# 🐳 Docker + AWS EC2 + CI/CD
### Production Deployment Guide — Real World Experience

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/)
[![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)

<p>A battle-tested, A to Z deployment guide built from real production experience.<br/>
Covers Dockerizing locally, deploying to AWS EC2, and automating everything with GitHub Actions CI/CD.</p>

</div>

---

## Table of Contents

- [Project Overview](#-project-overview)
- [The 3-Phase Procedure](#-the-3-phase-procedure)
- [Phase 1 — Dockerize Locally](#-phase-1--dockerize-locally)
- [Phase 2 — AWS EC2 Deploy](#-phase-2--aws-ec2-deploy)
- [Phase 3 — GitHub Actions CI/CD](#-phase-3--github-actions-cicd)
- [Production docker-compose.prod.yml](#-production-docker-composeprodyml)
- [VPS vs EC2 — Key Differences](#-vps-vs-ec2--key-differences)
- [Real Issues and Fixes](#-real-issues-and-fixes)
- [Quick Reference](#-quick-reference)
- [DevOps Roadmap](#-devops-roadmap)

---

## Project Overview

3 separate repositories, each independently dockerized and deployed to a single AWS EC2 instance:

| Repo | Tech | Port | Docker Hub Image |
|---|---|---|---|
| `project-backend` | NestJS + TypeScript + MongoDB (Atlas) + BullMQ Worker + Redis | 5000 | `username/your-backend` |
| `project-dashboard` | Next.js Admin Dashboard | 3001 | `username/your-dashboard` |
| `project-website` | Next.js Client Website | 3000 | `username/your-client` |

Media (audio/images) is stored on **S3**, not on the EC2 instance itself — the instance only runs the app containers, so it stays lightweight.

### How Everything Connects

```
Push to main branch
        │
        ▼
GitHub Actions
  ├── Builds Docker image (NEXT_PUBLIC_ vars baked in at build time)
  ├── Pushes image to Docker Hub
  └── SSHs into EC2
              │
              ▼
            EC2
  ├── Pulls new image from Docker Hub
  ├── Restarts only that container
  └── Nginx reverse proxies to container port
```

### EC2 File Structure

```
/home/ubuntu/
├── deploy-api.sh       ← CI/CD deploy script — called by GitHub Actions on every push to main
├── deploy-admin.sh     ← CI/CD deploy script — called by GitHub Actions on every push to main
└── deploy-client.sh    ← CI/CD deploy script — called by GitHub Actions on every push to main

/var/www/
├── docker-compose.prod.yml   ← ONE file manages all containers (api, worker, redis, admin, client)
├── api/
│   ├── .env                  ← api environment variables
│   └── uploads/               ← temp file staging before S3 upload (persistent across deploys)
├── admin/
│   └── .env                  ← admin environment variables
└── client/
    └── .env                  ← client environment variables
```

> **Key Rule:** No application code lives on EC2. Only `.env` files, `uploads/`, and `docker-compose.prod.yml`. Everything else is in Docker images on Docker Hub.

---

## The 3-Phase Procedure

```
PHASE 1                    PHASE 2                    PHASE 3
───────────────            ───────────────            ───────────────
Dockerize locally    →     AWS EC2 Deploy       →     GitHub Actions CI/CD

• Dockerfile               • Launch EC2 instance      • Read .pem key (no new key)
• .dockerignore             • Elastic IP               • GitHub secrets (SSH_USER=ubuntu)
• docker-compose.yml       • Security Group            • deploy scripts (/home/ubuntu)
• Test locally             • Install Docker            • workflow files (repo) — unchanged
• Build and push           • .env files + compose
  to Docker Hub            • Nginx + SSL + Cron
```

This phase is **identical** to any other target — dockerizing your app doesn't care whether it ends up on a VPS or EC2. Only Phase 2 and Phase 3 differ.

---

## Phase 1 — Dockerize Locally

> All commands run on your **local machine**. This phase is exactly the same regardless of where you deploy.

---

### NestJS API (+ BullMQ Worker)

<details>
<summary><b>📄 Dockerfile</b></summary>

```dockerfile
# ---- Stage 1: Build ----
FROM node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---- Stage 2: Production ----
FROM node:22-alpine AS production
WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

# Create uploads folder for multer disk storage (temp staging before S3)
RUN mkdir -p uploads

EXPOSE 5000
CMD ["node", "dist/src/main.js"]
```

> Entry point is `dist/src/main.js`, confirmed from `"start:prod": "node dist/src/main.js"` in package.json.
> The same image also contains `dist/src/worker.js` — the worker container just overrides the `CMD` at runtime.
> Verify with: `docker exec -it api sh` then `ls dist/src/`

</details>

<details>
<summary><b>🚫 .dockerignore</b></summary>

```
node_modules
dist
uploads
.env
.env.*
.git
.gitignore
README.md
*.md
.eslintrc*
.prettierrc
eslint.config.mjs
nest-cli.json
test
coverage
```

</details>

<details>
<summary><b>🐙 docker-compose.yml — local dev only</b></summary>

```yaml
services:
  api:
    build: .
    container_name: backend-api
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "5000:5000"
    volumes:
      - ./uploads:/app/uploads
```

</details>

#### Test Locally

```bash
docker compose up --build
docker ps
docker logs backend-api
# should see: Application is running on: http://localhost:5000
```

#### Build and Push to Docker Hub

```bash
docker login
docker build -t username/your-backend:latest .
docker push username/your-backend:latest
```

---

### Next.js Admin Dashboard

> **Before creating the Dockerfile** — add `output: 'standalone'` to `next.config.ts`. Without this the Docker image will fail to start:

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone',   // REQUIRED for Docker
  // ...your other config
};

export default nextConfig;
```

<details>
<summary><b>📄 Dockerfile</b></summary>

```dockerfile
# Stage 1 — install dependencies
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# Stage 2 — build
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# NEXT_PUBLIC_ vars MUST be baked in at BUILD time — not runtime
ARG NEXT_PUBLIC_BACKEND_API_URL
ENV NEXT_PUBLIC_BACKEND_API_URL=$NEXT_PUBLIC_BACKEND_API_URL

ARG NEXTAUTH_URL
ENV NEXTAUTH_URL=$NEXTAUTH_URL

ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# Stage 3 — production (small final image)
FROM node:22-alpine AS production
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3001

RUN addgroup --system --gid 1001 nodejs
RUN adduser  --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3001
CMD ["node", "server.js"]
```

</details>

<details>
<summary><b>🚫 .dockerignore</b></summary>

```
node_modules
.next
.env
.env.*
.env.local
.git
.gitignore
README.md
*.md
.eslintrc*
```

</details>

<details>
<summary><b>🐙 docker-compose.yml — local dev only</b></summary>

```yaml
services:
  admin:
    build:
      context: .
      args:
        NEXT_PUBLIC_BACKEND_API_URL: http://localhost:5000/api/v1
        NEXTAUTH_URL: http://localhost:3001
    container_name: admin-dashboard
    restart: unless-stopped
    env_file:
      - .env.local
    ports:
      - "3001:3001"
```

</details>

#### Build and Push to Docker Hub

```bash
docker build \
  --build-arg NEXT_PUBLIC_BACKEND_API_URL=https://api.yourdomain.com/api/v1 \
  --build-arg NEXTAUTH_URL=https://admin.yourdomain.com \
  -t username/your-dashboard:latest .

docker push username/your-dashboard:latest
```

---

### Next.js Client Website

> **Before creating the Dockerfile** — add `output: 'standalone'` to `next.config.ts`. Without this the Docker image will fail to start:

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone',   // REQUIRED for Docker
  // ...your other config
};

export default nextConfig;
```

<details>
<summary><b>📄 Dockerfile</b></summary>

```dockerfile
# Stage 1 — install dependencies
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# Stage 2 — build
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# NEXT_PUBLIC_ vars MUST be baked in at BUILD time — not runtime
ARG NEXT_PUBLIC_API_BASE_URL
ENV NEXT_PUBLIC_API_BASE_URL=$NEXT_PUBLIC_API_BASE_URL

ARG NEXTAUTH_URL
ENV NEXTAUTH_URL=$NEXTAUTH_URL

ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# Stage 3 — production (small final image)
FROM node:22-alpine AS production
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000

RUN addgroup --system --gid 1001 nodejs
RUN adduser  --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

</details>

<details>
<summary><b>🚫 .dockerignore</b></summary>

```
node_modules
.next
.env
.env.*
.env.local
.git
.gitignore
README.md
*.md
.eslintrc*
```

</details>

<details>
<summary><b>🐙 docker-compose.yml — local dev only</b></summary>

```yaml
services:
  client:
    build:
      context: .
      args:
        NEXT_PUBLIC_API_BASE_URL: http://localhost:5000/api/v1
        NEXTAUTH_URL: http://localhost:3000
    container_name: client
    restart: unless-stopped
    env_file:
      - .env.local
    ports:
      - "3000:3000"
```

</details>

#### Build and Push to Docker Hub

```bash
docker build \
  --build-arg NEXT_PUBLIC_API_BASE_URL=https://api.yourdomain.com/api/v1 \
  --build-arg NEXTAUTH_URL=https://yourdomain.com \
  -t username/your-client:latest .

docker push username/your-client:latest
```

---

## Phase 2 — AWS EC2 Deploy

> All commands run on your **EC2 instance** unless marked LOCAL.

### Step 1 — Choose Your Instance Type

For a low-traffic launch (50–100 initial users) where media lives on S3 and the database is MongoDB Atlas (both external to EC2), the instance only has to run: NestJS API + BullMQ Worker + Redis. That's roughly 320–400MB RAM combined.

| Instance | vCPU | RAM | Verdict |
|---|---|---|---|
| `t3.micro` | 2 | 1 GB | ❌ Too tight — Redis + 2 Node processes can hit the ceiling during bulk uploads |
| **`t3.small`** | 2 | 2 GB | ✅ **Recommended** — comfortable headroom for launch traffic |
| `t3.medium` | 2 | 4 GB | Overkill for now — upgrade later once real traffic arrives |

**EBS volume:** the default 8GB root volume is enough — audio files land in `/uploads` only briefly before being pushed to S3, then deleted. Bump the root volume to **20GB gp3** at launch just for comfortable headroom (Docker images, logs) — no separate/extra volume needed.

**Scaling path for later:** once traffic grows, resize the instance, then move to multiple instances behind an Application Load Balancer with an Auto Scaling Group. No architecture changes needed to get there — S3 and Atlas are already externalized.

### Step 2 — Create EC2 Instance

AWS Console → EC2 → Launch Instance

| Setting | Value |
|---|---|
| Name | `your-project-name` |
| AMI | Ubuntu Server 24.04 LTS (or 22.04 LTS) |
| Architecture | 64-bit (x86) |
| Instance type | `t3.small` |
| Storage | 20 GB, **gp3** |

### Step 3 — Create Key Pair (SSH Access)

```
Key pair name:  your-project-key
Key pair type:  ED25519 (or RSA)
File format:    .pem
```

Click **Create key pair** → downloads `your-project-key.pem` automatically. **You cannot download it again** — save it somewhere safe.

```bash
# Move it to your SSH folder (local machine)
mv ~/Downloads/your-project-key.pem ~/.ssh/
chmod 400 ~/.ssh/your-project-key.pem
```

### Step 4 — Configure Security Group

This is the firewall for your EC2. Create a new security group:

```
Security group name: your-project-sg
```

Inbound Rules:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | SSH access — your IP only |
| HTTP | TCP | 80 | Anywhere (0.0.0.0/0) | Nginx web traffic |
| HTTPS | TCP | 443 | Anywhere (0.0.0.0/0) | SSL traffic |

> ⚠️ Port 22 → select **My IP**, never Anywhere. Do **not** expose ports 5000, 3000, 3001, or 6379 — Nginx handles all public traffic, and Redis must never be publicly reachable.

Click **Launch instance**. Wait 1–2 minutes until status shows **Running**.

### Step 5 — Allocate Elastic IP

A static IP that never changes on reboot.

```
EC2 → Elastic IPs → Allocate Elastic IP address
Network border group: your region (e.g. ap-south-1)
→ Allocate
```

Then associate it:

```
Actions → Associate Elastic IP address
Instance: select your instance
→ Associate
```

Note this IP — it's your permanent server address for DNS and GitHub Secrets.

### Step 6 — Point Your Domain to EC2

In your DNS provider (Namecheap, GoDaddy, Cloudflare, etc.):

| Type | Name | Value |
|---|---|---|
| A | `@` | Your Elastic IP |
| A | `www` | Your Elastic IP |
| A | `api` | Your Elastic IP |
| A | `admin` | Your Elastic IP |

Wait 5–30 minutes for propagation.

### Step 7 — SSH Into EC2

```bash
ssh -i ~/.ssh/your-project-key.pem ubuntu@YOUR_ELASTIC_IP
```

> **EC2's default user is `ubuntu`** — not `root` like a typical VPS. This matters later for CI/CD secrets.

### Step 8 — Update Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl git -y
```

### Step 9 — Install Docker

```bash
curl -fsSL https://get.docker.com | sh

# Add ubuntu user to docker group (so you don't need sudo every time)
sudo usermod -aG docker ubuntu

# Install Docker Compose plugin
sudo apt install docker-compose-plugin -y

# Apply group change
newgrp docker

# Verify
docker -v
docker compose version
```

### Step 10 — Create Directory Structure

```bash
sudo mkdir -p /var/www/api/uploads
sudo mkdir -p /var/www/admin
sudo mkdir -p /var/www/client
sudo chown -R ubuntu:ubuntu /var/www
```

### Step 11 — Create .env Files

> `.env` files are never in git and never inside Docker images. Created manually once, stay permanently.
> `NEXT_PUBLIC_` vars are already baked into the image at build time — no need to add them here.

<details>
<summary><b>🔑 /var/www/api/.env — example</b></summary>

```bash
nano /var/www/api/.env
```

```env
PORT=5000
NODE_ENV=production
MONGO_URI=your_mongo_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
FRONTEND_URL=https://yourdomain.com
ADMIN_URL=https://admin.yourdomain.com
# S3 vars
AWS_S3_BUCKET=your-bucket-name
AWS_REGION=your-region
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
# Redis — keep as "redis", Docker network handles it
REDIS_HOST=redis
REDIS_PORT=6379
# add all your other env vars here
```

</details>

<details>
<summary><b>🔑 /var/www/admin/.env — example</b></summary>

```bash
nano /var/www/admin/.env
```

```env
NEXTAUTH_SECRET=your_secret
NEXTAUTH_URL=https://admin.yourdomain.com
# add all your other env vars here
```

</details>

<details>
<summary><b>🔑 /var/www/client/.env — example</b></summary>

```bash
nano /var/www/client/.env
```

```env
NEXTAUTH_SECRET=your_secret
NEXTAUTH_URL=https://yourdomain.com
# add all your other env vars here
```

</details>

### Step 12 — Login to Docker Hub on EC2

```bash
docker login
# enter Docker Hub username and PAT
```

### Step 13 — Place docker-compose.prod.yml on EC2

```bash
nano /var/www/docker-compose.prod.yml
# paste content from the Production section below → Ctrl+X → Y → Enter
```

### Step 14 — Pull Images and Start All Containers

```bash
cd /var/www

# Pull all images from Docker Hub
docker compose -f docker-compose.prod.yml pull

# Start all containers in background
docker compose -f docker-compose.prod.yml up -d

# Verify all are running
docker ps

# Check logs
docker logs api
docker logs worker
docker logs admin
docker logs client
```

> From this point forward, containers restart automatically on crash or instance reboot — no manual intervention needed.

### Step 15 — Configure Nginx

```bash
sudo apt install nginx -y
```

<details>
<summary><b>⚙️ Nginx config for API</b></summary>

```bash
sudo nano /etc/nginx/sites-available/api
```

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;
    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

</details>

<details>
<summary><b>⚙️ Nginx config for Admin</b></summary>

```bash
sudo nano /etc/nginx/sites-available/admin
```

```nginx
server {
    listen 80;
    server_name admin.yourdomain.com;
    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

</details>

<details>
<summary><b>⚙️ Nginx config for Client</b></summary>

```bash
sudo nano /etc/nginx/sites-available/client
```

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

</details>

```bash
sudo ln -s /etc/nginx/sites-available/api    /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/admin  /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/client /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl restart nginx
```

### Step 16 — SSL + Auto-Renew

```bash
sudo apt install certbot python3-certbot-nginx -y

sudo certbot --nginx -d api.yourdomain.com
sudo certbot --nginx -d admin.yourdomain.com
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

sudo apt install cron -y
sudo systemctl enable cron && sudo systemctl start cron
crontab -e
# Add this line:
0 3 * * * certbot renew --quiet
```

### Step 17 — Verify Everything

```bash
docker ps                    # all containers running
curl http://localhost:5000   # api responding
sudo nginx -t                # nginx config valid
sudo systemctl status nginx  # nginx running
```

---

## Phase 3 — GitHub Actions CI/CD

> After this phase, every `git push` to `main` automatically builds, pushes, and deploys. This is where EC2 differs from a standard VPS — mainly around SSH key handling and file paths.

### Step 1 — SSH Key (LOCAL)

On a VPS you'd generate a brand-new SSH key. **On EC2 you already have one** — the `.pem` file AWS gave you at launch. Just read its contents:

```bash
cat ~/.ssh/your-project-key.pem
```

Copy the **entire output** — from `-----BEGIN RSA PRIVATE KEY-----` (or `OPENSSH PRIVATE KEY`) to the matching `END` line, including those lines. This is your `SSH_KEY` secret.

### Step 2 — Add Public Key to EC2

On a VPS you manually paste your public key into `~/.ssh/authorized_keys`. **On EC2 this is already done automatically** by AWS when you launched the instance with your key pair.

✅ Nothing to do here — skip this step entirely.

### Step 3 — Add GitHub Secrets (do for all 3 repos)

Go to: **GitHub repo → Settings → Secrets and variables → Actions → New repository secret**

| Secret | Value | How to get it |
|---|---|---|
| `SSH_HOST` | Your Elastic IP | Already noted from Phase 2 Step 5 (or run `curl -4 ifconfig.me` on EC2) |
| `SSH_USER` | `ubuntu` | Fixed — EC2 Ubuntu default user (⚠️ not `root`) |
| `SSH_KEY` | Full contents of your `.pem` file | `cat ~/.ssh/your-project-key.pem` on LOCAL |
| `DOCKER_USERNAME` | Your Docker Hub username | Docker Hub account |
| `DOCKER_PASSWORD` | Docker Hub PAT | Docker Hub → Account Settings → Personal access tokens |

> Use `curl -4 ifconfig.me` not `curl ifconfig.me` if you need to re-verify the IP — some environments return IPv6 by default, which causes SSH timeouts in GitHub Actions. Your Elastic IP is IPv4, so this is generally a non-issue on EC2.

### Step 4 — Create Deploy Scripts on EC2

On a VPS these scripts live in `/root/`. **On EC2 they live in `/home/ubuntu/`** since that's the default user's home directory. That's the only difference — the script contents are otherwise the same, plus the API script also restarts the `worker` container since it shares the same image.

SSH into your EC2 first:

```bash
ssh -i ~/.ssh/your-project-key.pem ubuntu@YOUR_ELASTIC_IP
```

<details>
<summary><b>📜 ~/deploy-api.sh</b></summary>

```bash
nano ~/deploy-api.sh
```

```bash
set -e
echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
docker pull username/your-backend:latest
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps api
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps worker
docker image prune -f
```

</details>

<details>
<summary><b>📜 ~/deploy-admin.sh</b></summary>

```bash
nano ~/deploy-admin.sh
```

```bash
set -e
echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
docker pull username/your-dashboard:latest
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps admin
docker image prune -f
```

</details>

<details>
<summary><b>📜 ~/deploy-client.sh</b></summary>

```bash
nano ~/deploy-client.sh
```

```bash
set -e
echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
docker pull username/your-client:latest
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps client
docker image prune -f
```

</details>

```bash
chmod +x ~/deploy-api.sh ~/deploy-admin.sh ~/deploy-client.sh
```

### Step 5 — Create Workflow Files in Each Repo

These live inside each repo on your **local machine**, then get pushed to GitHub. Path: `.github/workflows/deploy.yml` in each repo.

The workflow files themselves are **identical to a VPS setup** — GitHub Actions doesn't know or care whether the target is a VPS or EC2, it just SSHs in with whatever secrets you've stored. The only thing that changed is the *value* of `SSH_USER` (now `ubuntu`), which lives in the secret, not the workflow file.

<details>
<summary><b>⚡ api-repo — .github/workflows/deploy.yml</b></summary>

```yaml
name: Deploy API

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: username/your-backend:latest

      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          envs: DOCKER_USERNAME,DOCKER_PASSWORD
          script: bash ~/deploy-api.sh
        env:
          DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
          DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
```

</details>

<details>
<summary><b>⚡ admin-repo — .github/workflows/deploy.yml</b></summary>

```yaml
name: Deploy Admin

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          build-args: |
            NEXT_PUBLIC_BACKEND_API_URL=https://api.yourdomain.com/api/v1
            NEXTAUTH_URL=https://admin.yourdomain.com
          tags: username/your-dashboard:latest

      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          envs: DOCKER_USERNAME,DOCKER_PASSWORD
          script: bash ~/deploy-admin.sh
        env:
          DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
          DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
```

</details>

<details>
<summary><b>⚡ client-repo — .github/workflows/deploy.yml</b></summary>

```yaml
name: Deploy Client

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          build-args: |
            NEXT_PUBLIC_API_BASE_URL=https://api.yourdomain.com/api/v1
            NEXTAUTH_URL=https://yourdomain.com
          tags: username/your-client:latest

      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          envs: DOCKER_USERNAME,DOCKER_PASSWORD
          script: bash ~/deploy-client.sh
        env:
          DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
          DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
```

</details>

---

## Production docker-compose.prod.yml

Lives at `/var/www/docker-compose.prod.yml` on EC2 — never in any repo:

```yaml
services:
  api:
    image: username/your-backend:latest
    container_name: api
    restart: always
    env_file: /var/www/api/.env
    ports:
      - "5000:5000"
    volumes:
      - /var/www/api/uploads:/app/uploads
    networks:
      - app-network

  worker:
    image: username/your-backend:latest
    container_name: worker
    restart: always
    env_file: /var/www/api/.env
    command: ["node", "dist/src/worker.js"]
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    container_name: redis
    restart: always
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - app-network

  admin:
    image: username/your-dashboard:latest
    container_name: admin
    restart: always
    env_file: /var/www/admin/.env
    ports:
      - "3001:3001"
    networks:
      - app-network

  client:
    image: username/your-client:latest
    container_name: client
    restart: always
    env_file: /var/www/client/.env
    ports:
      - "3000:3000"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  redis_data:
```

> `worker` and `redis` are **not** exposed on any port — they never need to be reached from outside the Docker network. Only `api`, `admin`, and `client` are proxied by Nginx.

---

## VPS vs EC2 — Key Differences

| Thing | VPS | EC2 |
|---|---|---|
| Default user | `root` | `ubuntu` |
| SSH login | `ssh root@ip` | `ssh -i key.pem ubuntu@ip` |
| Static IP | included | need Elastic IP separately |
| Firewall | `ufw` | Security Groups (AWS console) |
| Key auth | generate your own SSH key | AWS creates a `.pem` key for you |
| Storage default | varies | 8GB — increase to 20GB at launch |
| CI/CD Step 1 (SSH key) | generate new `ed25519` key | just `cat` the existing `.pem` |
| CI/CD Step 2 (public key) | manually paste into `authorized_keys` | already done by AWS — skip |
| CI/CD `SSH_USER` secret | `root` | `ubuntu` |
| CI/CD deploy script path | `/root/` | `/home/ubuntu/` |
| CI/CD workflow files | — | identical, no changes |

---

## Real Issues and Fixes

Real issues encountered and solved during this production deployment:

### 1. NEXT_PUBLIC_ variables showing as undefined

**Symptom:** API calls hitting `https://yourdomain.com/undefined/endpoint`

**Cause:** `NEXT_PUBLIC_` vars are baked at build time, not runtime. Passing via `env_file` on the server does nothing for these vars.

**Fix:** Use `ARG` and `ENV` in the Dockerfile builder stage:
```dockerfile
ARG NEXT_PUBLIC_API_BASE_URL
ENV NEXT_PUBLIC_API_BASE_URL=$NEXT_PUBLIC_API_BASE_URL
```
```bash
docker build --build-arg NEXT_PUBLIC_API_BASE_URL=https://api.yourdomain.com/api/v1 .
```

---

### 2. CORS error for admin but not client

**Cause:** Backend CORS only allowed `FRONTEND_URL`. Admin domain had no access.

**Fix — app.config.ts:**
```ts
adminUrl: process.env.ADMIN_URL || '*',
```

**Fix — main.ts:**
```ts
app.enableCors({
  origin: [
    configService.get<string>('app.frontendUrl'),
    configService.get<string>('app.adminUrl'),
  ],
  credentials: true,
});
```

**Fix — /var/www/api/.env:**
```env
FRONTEND_URL=https://yourdomain.com
ADMIN_URL=https://admin.yourdomain.com
```

---

### 3. Certbot failing — no valid A records

**Symptom:** `no valid A records found for yourdomain.com`

**Cause:** DNS A records for the root domain not added — only subdomains were configured.

**Fix:** Add the missing records in your DNS panel (see Phase 2, Step 6), wait 5–30 minutes, then re-run certbot.

---

### 4. Redis or worker hitting memory limits on undersized instance

**Symptom:** Containers randomly restarting or OOM-killed during bulk uploads.

**Cause:** Instance too small (`t3.micro`, 1GB RAM) for Redis + API + Worker running simultaneously.

**Fix:** Use `t3.small` (2GB RAM) minimum — see instance sizing guidance in Phase 2, Step 1.

---

### 5. NEXTAUTH_URL wrong in production

**Symptom:** Login redirects going to localhost instead of the real domain.

**Cause:** `NEXTAUTH_URL=http://localhost:3000` copied from local dev into the server `.env`.

**Fix:** Bake `NEXTAUTH_URL` at build time like `NEXT_PUBLIC_` vars:
```dockerfile
ARG NEXTAUTH_URL
ENV NEXTAUTH_URL=$NEXTAUTH_URL
```
```bash
docker build --build-arg NEXTAUTH_URL=https://yourdomain.com .
```

---

### 6. GitHub Actions SSH permission denied on EC2

**Symptom:** `Permission denied (publickey)` in the GitHub Actions log.

**Cause:** Wrong `SSH_USER` secret — EC2 defaults to `ubuntu`, not `root`. Also check that the full `.pem` contents (including `BEGIN`/`END` lines) were pasted into `SSH_KEY` without extra whitespace.

**Fix:** Set `SSH_USER=ubuntu` and re-copy the `.pem` file exactly with `cat ~/.ssh/your-project-key.pem`.

---

### 7. version attribute warning in compose

**Symptom:** `the attribute version is obsolete, it will be ignored`

**Fix:** Remove the `version: '3.9'` line from all compose files. Modern Docker Compose does not need it.

---

## Quick Reference

### Changing ENV Variables

| Var type | Where to change | Action needed |
|---|---|---|
| Regular vars (MONGO_URI, JWT_SECRET) | Edit `/var/www/api/.env` on EC2 | Restart container only |
| `NEXT_PUBLIC_` vars | Update `build-args` in workflow file | Push to main — CI/CD rebuilds automatically |
| `NEXTAUTH_URL` | Update `build-args` in workflow file | Push to main — CI/CD rebuilds automatically |

### Container Management

```bash
# Start or restart all containers
docker compose -f /var/www/docker-compose.prod.yml up -d

# Restart a single container
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps api
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps worker
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps admin
docker compose -f /var/www/docker-compose.prod.yml up -d --no-deps client

# Quick restart without pulling new image
docker compose -f /var/www/docker-compose.prod.yml restart
```

### Check Logs

```bash
docker logs api --tail 50
docker logs worker --tail 50
docker logs admin --tail 50
docker logs client --tail 50
docker logs api -f        # live logs
```

### Daily Development (no Docker needed)

```bash
npm run start:dev    # NestJS hot reload
npm run dev          # Next.js hot reload
```

> Use Docker only for testing the production build or deploying — not for daily development.

---

## DevOps Roadmap

```
Done:    Docker + Docker Compose locally
Done:    AWS EC2 Deploy + Nginx + SSL + Cron
Done:    GitHub Actions CI/CD + Docker Hub

Next:    Health checks in docker-compose.prod.yml
Next:    Build caching in GitHub Actions (faster CI builds)
Then:    Application Load Balancer + Auto Scaling Group (once traffic grows)
Then:    Kubernetes (EKS) — orchestrate containers at scale
Then:    Helm Charts — K8s package manager
Then:    ArgoCD / Jenkins — advanced CD pipelines with rollback
Later:   Prometheus + Grafana — monitoring and alerting
```

---

<div align="center">

### Built from real production experience — every issue documented, every fix included.

*From local Docker setup to live production on AWS EC2 with automated CI/CD.*

</div>

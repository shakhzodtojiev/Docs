# Deployment Guide for yangizamon.uz

This guide explains how to deploy the `yangizamon.uz` application to a Contabo VPS using Docker and Nginx with SSL support.

## Prerequisites

1.  **Contabo VPS**: You have access to your server (IP: `173.249.41.65`) via SSH.
2.  **Domain**: Your domain `yangizamon.uz` is pointed to the VPS IP address.
3.  **Local Machine**: You have the code on your local machine.

## 1. Server Setup (Contabo VPS)

Connect to your server:
```bash
ssh root@173.249.41.65
# Enter your password when prompted
```

### Install Docker and Docker Compose
Run the following commands on the server to install necessary tools:

```bash
# Update packages
apt-get update
apt-get install -y ca-certificates curl gnupg

# Add Docker's official GPG key:
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Verify installation:
```bash
docker compose version
```

## 2. Transfer Code to Server

You have a few options. The easiest is using `git` if your code is on GitHub/GitLab.

### Option A: Using Git (Recommended)

1.  Generate an SSH key on the server (if you haven't already) and add it to your GitHub/GitLab deployment keys.
    ```bash
    ssh-keygen -t ed25519 -C "server@yangizamon.uz"
    cat ~/.ssh/id_ed25519.pub
    ```
2.  Clone the repository:
    ```bash
    cd /var/www
    git clone <your-repo-url> yangizamon.uz
    cd yangizamon.uz
    ```

### Option B: Using SCP
From your **local machine**:
```bash
scp -r . root@173.249.41.65:/var/www/yangizamon.uz
```

## 3. Configuration

1.  Navigate to the project directory on the server:
    ```bash
    cd /var/www/yangizamon.uz
    ```

2.  Create the production `.env` file:
    ```bash
    cp .env.prod.example .env
    ```

3.  Edit the `.env` file and set real values:
    ```bash
    nano .env
    ```
    - **IMPORTANT**: Set a strong `SECRET_KEY`.
    - Set `DB_PASSWORD` and `POSTGRES_PASSWORD` to the same secure password.
    - Add your AWS and Telegram credentials.

## 4. Deployment

1.  Build and start the containers:
    ```bash
    docker compose -f docker-compose.prod.yml up -d --build
    ```

2.  Check status:
    ```bash
    docker compose -f docker-compose.prod.yml ps
    ```

3.  View logs if something goes wrong:
    ```bash
    docker compose -f docker-compose.prod.yml logs -f
    ```

## 5. SSL Certificate (HTTPS)

We use a script to obtain Let's Encrypt certificates.

1.  Make sure Nginx is running (step 4).
2.  Run the initialization script:
    ```bash
    chmod +x init-letsencrypt.sh
    ./init-letsencrypt.sh
    ```
    - This will request certificates for `yangizamon.uz` and `www.yangizamon.uz`.

## 6. Updates

When you have new code changes:

1.  Pull the changes:
    ```bash
    git pull
    ```
2.  Rebuild and restart:
    ```bash
    docker compose -f docker-compose.prod.yml up -d --build
    ```

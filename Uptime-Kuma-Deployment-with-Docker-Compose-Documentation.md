Here’s a polished version of your documentation tailored for a GitHub Wiki. I’ve kept the technical accuracy intact but improved readability, structure, and formatting to make it wiki-friendly.

---

# Uptime Kuma Deployment with Docker Compose

## Overview

[[Uptime Kuma](https://github.com/louislam/uptime-kuma)](https://github.com/louislam/uptime-kuma) is a self-hosted monitoring tool that allows you to track uptime, response time, and service availability for websites, APIs, servers, and other networked resources.

This guide demonstrates how to deploy **Uptime Kuma** on **TestServer – 10.1.1.221** using Docker Compose.

---

## Prerequisites

Before deployment, ensure you have the following:

* A Linux server or VM (e.g., **Ubuntu Server**)
* **Docker** installed
* **Docker Compose** installed

---

## Directory Setup

Create a directory to store Uptime Kuma’s persistent data:

```bash
sudo mkdir -p /srv/uptime-kuma/data
sudo chown -R $USER:$USER /srv/uptime-kuma/data
```

This ensures monitoring data (settings, logs, databases) are stored outside the container and remain persistent across restarts or updates.

**Directory structure:**

```
/srv/
└── uptime-kuma/
    ├── data/
    └── docker-compose.yml
```

---

## Docker Compose Configuration

Create a `docker-compose.yml` file in `/srv/uptime-kuma/` with the following content:

```yaml
version: '3.8'

services:
  uptime-kuma:
    image: louislam/uptime-kuma
    container_name: uptime-kuma
    volumes:
      - /srv/uptime-kuma/data:/app/data
    ports:
      - "82:3001"
    restart: always
```

---

## Configuration Explanation

* **version: '3.8'** → Docker Compose file format version.
* **image: louislam/uptime-kuma** → Official Uptime Kuma Docker image.
* **container_name: uptime-kuma** → Assigns a fixed name for easy reference.
* **volumes** → Maps host path `/srv/uptime-kuma/data` to container path `/app/data` for persistent storage.
* **ports: "82:3001"** → Maps host port `82` to container port `3001` (default Kuma web UI).
* **restart: always** → Automatically restarts the container on failure or reboot.

---

## Deploying Uptime Kuma

From the `/srv/uptime-kuma/` directory, run:

```bash
docker-compose up -d
```

Check container status:

```bash
docker ps
```

View logs:

```bash
docker logs -f uptime-kuma
```

---

## Accessing the Dashboard

Once the container is running, open a browser and go to:

```
http://10.1.1.221:82
```

On first launch, you’ll be prompted to create an **admin account**.

---

## Managing Uptime Kuma

* **Start service:**

  ```bash
  docker-compose up -d
  ```

* **Stop service:**

  ```bash
  docker-compose down
  ```

* **Update to latest version:**

  ```bash
  docker-compose pull
  docker-compose up -d
  ```

---

## Best Practices

* Regularly **back up** `/srv/uptime-kuma/data` to prevent data loss.
* If exposed to the internet, **restrict firewall access** or place Kuma behind the **Esoko VPN**, allowing only VPN subnet connections.

---

 You now have **Uptime Kuma** deployed with Docker Compose, ready to monitor your infrastructure and services!

---
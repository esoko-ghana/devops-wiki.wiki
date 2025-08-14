# TRAEFIK Reverse Proxy Setup Documentation

## 1. Overview
This guide documents the setup of an **TRAEFIK reverse proxy** to route traffic to internal services using **domain names**, with support for **Docker integration**.

- **TRAEFIK** runs inside a Docker container.
- Configuration is handled dynamically via **Docker labels**.
- Service access is managed using **DNS-based routing**.

**Example use case:**
- `api-william.esoko.com` → Routes to Push API
- `web-william.esoko.com` → Routes to Push Web App

---

## 2. Prerequisites
Before starting, ensure the following are in place:

- **Docker** installed
- **Docker Compose v2+** installed
- **Domain / Subdomain** pointing to the server IP or internal DNS record
    - Example:
        - `api-william.esoko.com` → `10.1.1.221`
        - `web-william.esoko.com` → `10.1.1.221`
- **Open Ports**:
    - `80` (HTTP)
    - `443` (HTTPS)
    - `8080` (Traefik Dashboard)
    - `9090` (Push API)
    - `3000` (Push Web)

---

## 3. Project Directory Structure
```
traefik-demo/
├── docker-compose.yml
├── traefik/
│   └── traefik.yml
```
Ensure that your directory matches the above structure before deployment.

---

## 4. Deploying the Setup
To start the reverse proxy setup, run:

```bash
docker compose up -d
```

This will:
- Launch TRAEFIK as a reverse proxy
- Enable routing for configured services
- Start Traefik for monitoring

---

## 5. Accessing the Services

### Push Web
```
http://web-william.esoko.com:3000
```

### Push API
```
http://api-william.esoko.com:9090
```

### Traefik Dashboard
```
http://10.1.1.221:8080/dashboard
```

---

## 6. Logs & Troubleshooting
To view logs in real-time:

```bash
docker logs traefik -f
```

**Tips:**
- Ensure DNS records are pointing correctly before starting.
- Use `docker ps` to verify that all services are running.
- Check firewall rules to make sure required ports are open.

---

## 7. Stopping the Service
To stop and remove all containers:

```bash
docker compose down
```

This will:
- Stop the running services
- Remove containers from the host

**Note:** Data volumes will remain unless explicitly removed.
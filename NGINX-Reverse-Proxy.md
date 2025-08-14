# NGINX Reverse Proxy Setup Documentation

## 1. Overview
This guide documents the setup of an **NGINX reverse proxy** to route traffic to internal services using **domain names**, with support for **Docker integration**.

NGINX is running as a Docker container with dynamic configuration via Docker labels and DNS-based service access.

---

## 2. Prerequisites
Before starting, ensure you have:

- **Docker**
- **Docker Compose v2+**
- **Domain / Subdomain** pointing to the server’s IP or internal DNS record.
  - Example:
    - `api-william.esoko.com` → `10.1.1.221`
    - `web-william.esoko.com` → `10.1.1.221`
- **Open Ports**:
  - `80` (HTTP)
  - `80:80` (NGINX Reverse Proxy)
  - `8090:80` (Push API)
  - `8080:3000` (Push Web)

---

## 3. Project Directory Structure
```
nginx/
├── docker-compose.yml
├── reverse-proxy/
│   ├── Dockerfile
│   ├── push.conf
│   └── nginx.conf
└── README.md
```

---

## 4. Deploying the Setup
Run the following command to start the services:

```bash
docker compose up -d
```

---

## 5. Accessing the Services

- **Push Web**:  
  [http://web-william.esoko.com:8080](http://web-william.esoko.com:8080)

- **Push API**:  
  [http://api-william.esoko.com:8090](http://api-william.esoko.com:8090)

- **NGINX** (local access):  
  [http://localhost:80](http://localhost:80)

---

## 6. Stopping the Service
To stop and remove all running containers:

```bash
docker compose down
```
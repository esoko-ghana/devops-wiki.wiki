# Overview

This guide documents the setup of an **TRAEFIK reverse proxy** to route traffic to internal services using **domain names**, with support for **Docker integration**.

- **TRAEFIK** runs inside a Docker container.
- Configuration is handled dynamically via **Docker labels**.
- Service access is managed using **DNS-based routing**.

**Example use case:**
- `api-william.esoko.com` → Routes to Push API
- `web-william.esoko.com` → Routes to Push Web App
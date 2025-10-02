---

# Apache Guacamole Deployment with Docker Compose

## Overview

Apache Guacamole is a clientless remote desktop gateway. It supports standard protocols like VNC, RDP, and SSH and allows users to access their desktops and servers through a web browser without additional plugins.

This document explains how to deploy **Apache Guacamole** on **Test Server – 10.1.1.221** using **Docker Compose**.
The stack includes:

* **guacamole/guacamole** – Web application
* **guacamole/guacd** – Guacamole proxy daemon
* **mysql** – Database backend

---

## Prerequisites

* Linux server or VM (`10.1.1.221`)
* **Docker** and **Docker Compose** already installed

---

## Directory Setup

Create a dedicated directory for Guacamole:

```bash
sudo mkdir -p /srv/guacamole/data/mysql
sudo mkdir -p /srv/guacamole/data
```

Final structure of `/srv/guacamole`:

```
/srv/guacamole
├── data
│   └── mysql
├── docker-compose.yml
└── initdb.sql
```

---

## Docker Compose File

Save the following as `/srv/guacamole/docker-compose.yml`:

```yaml
version: "3"
services:
  guacamole:
    image: guacamole/guacamole
    container_name: guacamole
    restart: always
    depends_on:
      - guacd
      - mysql
    ports:
      - "8080:8080"
    environment:
      GUACD_HOSTNAME: guacd
      MYSQL_HOSTNAME: mysql
      MYSQL_DATABASE: guacamole_db
      MYSQL_USER: guacuser
      MYSQL_PASSWORD: guacpass
    volumes:
      - /srv/guacamole/data:/app/data

  guacd:
    image: guacamole/guacd
    container_name: guacd
    restart: always

  mysql:
    image: mysql:8.0
    container_name: mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: guacamole_db
      MYSQL_USER: guacuser
      MYSQL_PASSWORD: guacpass
    volumes:
      - /srv/guacamole/data/mysql:/var/lib/mysql
      - /srv/guacamole:/script
```

---
## Directory Mappings

1. `/srv/guacamole/data:/app/data`

* **Host side**: `/srv/guacamole/data` (on server `10.1.1.221`)
* **Container side**: `/app/data` (inside the `guacamole` container)

Purpose:

* Stores Guacamole’s application-specific configuration and runtime data.
* Ensures settings and uploaded files are not lost if the `guacamole` container is recreated.

---

2. `/srv/guacamole/data/mysql:/var/lib/mysql`

* **Host side**: `/srv/guacamole/data/mysql`
* **Container side**: `/var/lib/mysql` (inside the `mysql` container)

Purpose:

* MySQL stores all database files (users, connections, permissions, history).
* By mapping to the host, the database **persists** even if the `mysql` container is deleted.
* Without this, you’d lose all Guacamole data every time you recreate the container.

---

3. `/srv/guacamole:/script`

* **Host side**: `/srv/guacamole`
* **Container side**: `/script` (inside the `mysql` container)

Purpose:

* Provides a way to **share initialization scripts** (like `initdb.sql`) with the MySQL container.
* Useful for running database imports or schema updates from the host into MySQL.
* Not required for normal operation after initialization but handy for administration.

---

## Initialize Database

Guacamole requires an initial database schema.

1. Generate schema:

   ```bash
   docker run --rm guacamole/guacamole /opt/guacamole/bin/initdb.sh --mysql > /srv/guacamole/initdb.sql
   ```

2. Import schema into MySQL:

   ```bash
   docker cp /srv/guacamole/initdb.sql mysql:/initdb.sql
   docker exec -it mysql bash -c "mysql -u root -prootpass guacamole_db < /initdb.sql"
   ```

---

## Start Guacamole

Deploy the stack:

```bash
cd /srv/guacamole
docker-compose up -d
```

Verify running containers:

```bash
docker ps
```

---

## Access Web Interface

* URL: `http://10.1.1.221:8080/guacamole`
* Default login:

  * **Username**: `guacadmin`
  * **Password**: `guacadmin`

Change the default password after first login.

---

## Post-Deployment Steps

* Configure connections (SSH, RDP, VNC) from the web UI.
* Create users and roles.
* Secure deployment with **Nginx reverse proxy** and **HTTPS**.
* Restrict firewall rules (allow only ports `80/443`).

---

## Troubleshooting

Check logs for issues:

```bash
docker logs guacamole
docker logs guacd
docker logs mysql
```

---

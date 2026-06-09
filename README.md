# Flask + MySQL Two-Tier Application

A simple two-tier web application built with Flask and MySQL. Users can submit messages through a browser-based UI, which are stored in a MySQL database and displayed back on the frontend. The app is fully containerised with Docker, and both services run via Docker Compose — with the Flask app configured to wait for MySQL to be healthy before starting.

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- Git (optional, for cloning)

---

## Project Structure

```
.
├── app.py
├── Dockerfile
├── docker-compose.yml
├── message.sql
├── requirements.txt
├── .env
└── templates/
    └── index.html
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Configure the `.env` file

Create a `.env` file in the project root:

```bash
touch .env
```

Add your MySQL configuration:

```env
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=devops
MYSQL_USER=admin
MYSQL_PASSWORD=admin
MYSQL_HOST=mysql
```

Docker Compose automatically picks up this file and substitutes the values into `docker-compose.yml` at runtime — no credentials are hardcoded.

> Make sure to add `.env` to your `.gitignore` so it never gets committed.

### 3. Start the application

```bash
docker-compose up --build
```

Docker Compose will spin up both containers. The Flask app will only start once the MySQL container passes its health check.

On first startup, the `messages` table is created automatically — `message.sql` is mounted into `/docker-entrypoint-initdb.d/` inside the MySQL container, which the MySQL image runs automatically on initialisation.

### 4. Access the app

| Service  | URL                   |
|----------|-----------------------|
| Frontend | http://localhost:5000 |

Submit messages using the form. The submitted messages are stored in MySQL and displayed back on the page.

---

## Stopping the Application

```bash
docker-compose down
```

MySQL data is persisted in `./mysql-data` on your host machine, so your data survives container restarts. To wipe the data and start fresh:

```bash
docker-compose down
rm -rf ./mysql-data
```

---

## Running Without Docker Compose

If you prefer to run the containers manually:

**Step 1 — Build the Flask image:**

```bash
docker build -t flaskapp .
```

**Step 2 — Create a shared network:**

```bash
docker network create twotier
```

**Step 3 — Start the MySQL container:**

```bash
docker run -d \
    --name mysql \
    -v ./mysql-data:/var/lib/mysql \
    --network=twotier \
    -e MYSQL_DATABASE=devops \
    -e MYSQL_ROOT_PASSWORD=root \
    -e MYSQL_USER=admin \
    -e MYSQL_PASSWORD=admin \
    -p 3306:3306 \
    mysql:latest
```

**Step 4 — Start the Flask container:**

```bash
docker run -d \
    --name flask-app \
    --network=twotier \
    -e MYSQL_HOST=mysql \
    -e MYSQL_USER=root \
    -e MYSQL_PASSWORD=root \
    -e MYSQL_DB=devops \
    -p 5000:5000 \
    ash392/two-tier-flask:latest
```

Both containers are on the `twotier` network so they can communicate with each other.

---

## Notes

- This project is for demonstration purposes. For production, apply proper secrets management, least-privilege DB users, and security hardening.
- Always validate and sanitise user inputs to guard against SQL injection.
- If something isn't working, check container logs: `docker logs flask-app` or `docker logs mysql`.
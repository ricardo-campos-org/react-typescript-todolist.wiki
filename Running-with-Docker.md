# Build steps

Here's how you can build both server and client.

```sh
docker build -t client ./client
docker build -t server ./java-api
```

If you run into issues on client, try this:
```sh
docker build --pull -t client ./client
```

# Run steps

Take these steps to run from the Docker image.

## DB

Postgres DB

```sh
docker run -d --rm \
  --name db \
  --network=host \
  -e POSTGRES_DB=tasknote \
  -e POSTGRES_USER=tasknoteuser \
  -e POSTGRES_PASSWORD=default \
  -e POSTGRES_PORT=5435 \
  -e PGDATA=/tmp \
  -v ./data:/tmp \
  postgres:15.8-bookworm
```

## Server

Java Server REST API

```sh
docker run -d --rm \
  --name server \
  --network=host \
  -e POSTGRES_DB=tasknote \
  -e POSTGRES_USER=tasknoteuser \
  -e POSTGRES_PASSWORD=default \
  -e POSTGRES_PORT=5432 \
  -e POSTGRES_HOST=localhost \
  -e CORS_ALLOWED_ORIGINS=http://localhost:5000 \
  ghcr.io/ricardo-campos-org/react-typescript-todolist/java-api:50
```
  
## Client

The Web App frontend client

```sh
docker run -d -p 80:5000 --rm \
  --name client \
  -e VITE_BUILD=client:50 \
  -e VITE_BACKEND_SERVER=http://localhost:8585 \
  ghcr.io/ricardo-campos-org/react-typescript-todolist/client:50
```
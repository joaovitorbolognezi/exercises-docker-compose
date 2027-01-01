# Exercise 2.11 - Development Environment

For this exercise, I reused the project I created for **Exercise 1_15**, which was previously built and pushed to Docker Hub as [`portss/rust-example`](https://hub.docker.com/r/portss/rust-example).

This was also my very first time working with **Rust**. I had never written or even read Rust code before creating this project. It is a simple HTTP server built with **Axum** (`0.8.9`) and **Tokio** (`1.54.2`) that listens on port `3000` and responds with `Example for Docker`.

**Note:** This setup was intentionally kept simple (without a database or Nginx) because I already work as a developer and use Docker in my day-to-day job, so I focused on keeping the exercise minimal while trying out Rust for the first time.

## What I did

- Reused the existing `Dockerfile` based on the official `rust:1` image, running the application with `cargo run` on port `3000`.
- Added a `docker-compose.yaml` file to improve the development workflow by mapping port `3000:3000` and mounting the local project directory into the container (`.:/usr/src/app`) with a bind mount.
- This allows me to edit the code locally and pick up the changes inside the container without having to rebuild the Docker image every time.

## Dockerfile

```dockerfile
FROM rust:1

WORKDIR /usr/src/app

COPY . ./

EXPOSE 3000

CMD ["cargo", "run"]
```

## docker-compose.yaml

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/usr/src/app
```

## How to run and verify

Start the development environment:

```bash
docker compose up --build
```

Verify that the server is running:

```bash
curl http://localhost:3000
```

Expected response: HTTP `200 OK` with body `Example for Docker`.

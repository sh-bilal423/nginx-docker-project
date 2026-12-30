# NGINX Website using Docker and Ubuntu

This public repository contains a simple NGINX website packaged in a Docker image based on `ubuntu:latest`.

## Project files

- `index.html` — website homepage.
- `mysite.conf` — NGINX server configuration.
- `Dockerfile` — installs NGINX, copies the website and configuration, and starts NGINX in the foreground.
- `.github/workflows/docker.yml` — automatically builds the Docker image and tests the website using GitHub Actions.

## Build locally

```bash
docker build -t my-nginx-site .
```

## Run locally

```bash
docker run -d --name my-nginx-container -p 8080:80 my-nginx-site
```

Open http://localhost:8080 in your browser.

## Stop and remove the container

```bash
docker stop my-nginx-container
docker rm my-nginx-container
```

## Automated build and test

Every push to the `main` branch starts the GitHub Actions workflow. It builds the Docker image, runs a container, and checks the website with `curl`.

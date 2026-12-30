# NGINX Website in Docker

This repository builds an NGINX web server image using `ubuntu:latest`.

## Files

- `index.html` — website homepage.
- `mysite.conf` — NGINX virtual host configuration.
- `Dockerfile` — installs NGINX, copies the website and configuration, and starts NGINX in the foreground.

## Build the Docker image

```bash
docker build -t my-nginx-site .
```

## Run the container

```bash
docker run -d --name my-nginx-container -p 8080:80 my-nginx-site
```

Open <http://localhost:8080> in your browser.

## Stop and remove the container

```bash
docker stop my-nginx-container
docker rm my-nginx-container
```

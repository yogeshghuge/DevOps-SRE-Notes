# Docker Fundamentals and Compose

Docker packages an application and its dependencies into containers so it can run consistently across environments.

## 1. Core concepts

- **Image:** Read-only template used to create containers.
- **Container:** A running or stopped instance of an image.
- **Dockerfile:** Instructions for building an image.
- **Volume:** Persistent storage managed by Docker.
- **Network:** Allows containers to communicate.
- **Registry:** Stores and distributes images, for example Docker Hub.

A container is isolated from the host, but it shares the host operating system kernel.

## 2. Check Docker and basic commands

```bash
docker --version
docker info
docker ps
docker ps -a
docker images
```

- `docker ps` lists running containers.
- `docker ps -a` lists all containers, including stopped ones.
- `docker images` lists local images.
- `docker info` displays engine information.

## 3. Run a container

```bash
docker run hello-world
docker run -d --name web -p 8080:80 nginx
docker ps
docker logs web
docker stop web
docker start web
docker rm web
```

- `-d` runs in the background.
- `--name` assigns a readable container name.
- `-p 8080:80` maps host port 8080 to container port 80.
- `docker logs` displays container output.

## 4. Images

```bash
docker pull nginx
docker images
docker image inspect nginx
docker rmi nginx
```

An image cannot normally be removed while a container still depends on it. Remove or otherwise handle dependent containers first.

## 5. Build an image with a Dockerfile

Example for a simple Python application:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

Build and run:

```bash
docker build -t my-python-app:1.0 .
docker run -d --name my-app -p 8000:8000 my-python-app:1.0
```

- `FROM` selects the base image.
- `WORKDIR` sets the working directory.
- `COPY` copies files into the image.
- `RUN` executes a build-time command.
- `EXPOSE` documents the intended container port; it does not publish the port.
- `CMD` supplies the default command when the container starts.

## 6. Container troubleshooting

```bash
docker ps -a
docker logs <container>
docker logs -f <container>
docker inspect <container>
docker exec -it <container> sh
docker stats
```

If a container exits:

1. Check its status with `docker ps -a`.
2. Read its logs with `docker logs`.
3. Inspect exit code and configuration with `docker inspect`.
4. Check environment variables, port settings, dependencies and application startup command.
5. Fix the root cause and recreate or restart the container as appropriate.

## 7. Environment variables and ports

```bash
docker run -d --name app -e APP_ENV=production -p 8080:80 nginx
```

The format for port publishing is `HOST_PORT:CONTAINER_PORT`. If the application listens on port 80 inside the container, `-p 8080:80` makes it available through host port 8080.

Do not put passwords or API keys directly in Dockerfiles or source control. Use an appropriate secrets mechanism.

## 8. Volumes

```bash
docker volume create app-data
docker run -d --name db -v app-data:/var/lib/mysql mysql
docker volume ls
docker volume inspect app-data
```

Volumes persist data independently of a container's writable layer. Removing a container does not normally remove a named volume.

## 9. Networks

```bash
docker network ls
docker network create app-network
docker network inspect app-network
docker network connect app-network app
```

Containers on the same user-defined bridge network can usually reach each other by container name. In a Compose project, services are connected to a project network by default.

## 10. Docker Compose

Compose defines multi-container applications in a YAML file, commonly named `compose.yaml`.

Example:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

Useful commands:

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
docker compose down -v
```

- `up -d` creates and starts services in the background.
- `ps` shows service containers.
- `logs -f` follows service logs.
- `down` stops and removes project containers and networks.
- `down -v` also removes declared named and anonymous volumes; use carefully because data may be lost.

## 11. Image-size and build best practices

- Prefer small, trusted base images when suitable.
- Use multi-stage builds to keep build tools out of the runtime image.
- Copy dependency manifests before application source when that improves build-cache reuse.
- Add a suitable `.dockerignore` file to avoid copying unnecessary files.
- Avoid storing secrets in image layers.
- Pin image versions where repeatable builds matter.
- Run as a non-root user when practical.

Example `.dockerignore`:

```text
.git
node_modules
.env
*.log
__pycache__
```

## 12. Cleanup

```bash
docker container prune
docker image prune
docker network prune
docker system df
```

Prune commands remove unused resources. Review what will be removed before confirming. Avoid broad cleanup commands on systems where containers, images or volumes may still be needed.

## 13. Projects practised

The following hands-on applications were used while learning Docker concepts:

- Simple Java application container.
- Flask application container.
- Node.js todo application.
- Two-tier Flask and MySQL application.
- Django, Nginx and MySQL application using Compose.
- Java/Spring Boot expense tracker with MySQL using Compose.

For each project, document the architecture, Dockerfile, Compose configuration, ports, volumes, commands, errors and fixes. Do not commit credentials or real production data.

## Interview revision

**Q: Difference between an image and a container?**  
A: An image is the template; a container is an instance created from that image.

**Q: Difference between `COPY` and `RUN`?**  
A: `COPY` copies files into the image. `RUN` executes a command during image build.

**Q: What does `-p 8080:80` mean?**  
A: Host port 8080 forwards to container port 80.

**Q: Why use Docker Compose?**  
A: It defines and manages multiple related services using one YAML configuration.

**Q: How do you troubleshoot a container that exits?**  
A: Check `docker ps -a`, inspect `docker logs`, then use `docker inspect` to review its state and configuration.

---

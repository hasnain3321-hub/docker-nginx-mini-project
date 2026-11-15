
# Docker Nginx Mini Project

## About
A beginner-friendly DevOps project that runs a static HTML website inside an Nginx Docker container.

## Technologies Used
- Linux (Ubuntu)
- Docker
- Dockerfile
- Nginx
- HTML

## Project Structure
```text
docker-nginx-mini-project/
├── Dockerfile
├── index.html
└── README.md
```

## Build Docker Image
```bash
sudo docker build -t my-docker-website:v1 .
```

## Run Docker Container
```bash
sudo docker run -d --name my-docker-website -p 8081:80 my-docker-website:v1
```

## Open Website
http://localhost:8081

## Stop Container
```bash
sudo docker stop my-docker-website
```

## Remove Container
```bash
sudo docker rm my-docker-website
```

## Learning Outcomes
- Created a custom Dockerfile.
- Built a custom Docker image.
- Ran an Nginx container.
- Deployed a static website using Docker.
- Learned Docker port mapping and container management.


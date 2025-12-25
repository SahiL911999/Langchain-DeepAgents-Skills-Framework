# Docker Instructions

## Build the Docker Image
To build the Docker image, run the following command in the directory containing the Dockerfile:

```bash
docker build -t my-python-app .
```

## Run the Docker Container
To run the Docker container, use the following command:

```bash
docker run -p 80:80 my-python-app
```

This will map port 80 on the host to port 80 in the container, allowing you to access the application.
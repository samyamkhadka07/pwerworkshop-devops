# Docker Workshop — Image Build and Push

This repository records a basic Docker workflow practiced on Ubuntu. It is a learning checklist, not a packaged application or automated deployment pipeline.

## Workflow
1. Create or use an Ubuntu environment.
2. Install and start Docker.
3. Authenticate to Docker Hub.
4. Build and tag an image from the intended Dockerfile.
5. Inspect the local image list.
6. Push the tagged image and verify it in Docker Hub.

## Example commands
Replace placeholders before running:

```bash
docker --version
docker login
docker build -t <dockerhub-username>/<image-name>:<tag> .
docker images
docker push <dockerhub-username>/<image-name>:<tag>
docker pull <dockerhub-username>/<image-name>:<tag>
```

Run commands from the directory containing the intended Dockerfile. This repository currently documents the workflow; it does not contain a complete application or Dockerfile to build.
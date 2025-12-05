# csa-demo-container-mj Development

## Overview

This repository contains the source code for the **demo-container-mj** container application owned by **csa**.

## Repository Structure

```
├── .github/workflows/    # CI/CD pipeline (Docker build & push)
├── src/                  # Application source code
├── Dockerfile            # Container image definition
└── docs/                 # Documentation (this folder)
```

## Related Repositories

| Repository | Purpose |
|------------|---------|
| [csa-demo-container-mj-dev](https://github.com/mjay-bs-test/csa-demo-container-mj-dev) | Application source code (this repo) |
| [csa-demo-container-mj-deploy](https://github.com/mjay-bs-test/csa-demo-container-mj-deploy) | GitOps deployment configuration |

## Getting Started

### Local Development

1. Clone this repository
2. Build the Docker image:
   ```bash
   docker build -t demo-container-mj .
   ```
3. Run locally:
   ```bash
   docker run -p 8080:80 demo-container-mj
   ```

### CI/CD Pipeline

The GitHub Actions workflow automatically:
1. Builds the Docker image on push to `main`
2. Pushes to GitHub Container Registry (ghcr.io)
3. Tags with commit SHA and `latest`

## Support

For issues or questions, contact the **csa** team.

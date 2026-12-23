# BlogFlow Frontend Gateway

Nginx configuration repository for the BlogFlow public entry point.

## Overview

BlogFlow is deployed as a Laravel monolith. This repository provides the frontend EC2 reverse-proxy configuration that forwards public HTTP traffic to the backend application service.

## Contents

- `nginx.conf` - Nginx site configuration template
- `Jenkinsfile` - CI/CD pipeline for validation and deployment

## Configuration

The deployment pipeline replaces the `BACKEND_HOST` placeholder in `nginx.conf` with the backend private address and installs the rendered config on the frontend host.

Required deployment inputs (provided via Jenkins job parameters/credentials):

- Frontend SSH target
- Frontend public URL
- Backend private IP
- SSH credential for deployment

## Deployment

The Jenkins pipeline:

1. Checks out the repository
2. Validates the Nginx configuration template
3. Renders and installs the site config on the frontend host
4. Validates and reloads Nginx
5. Runs an HTTP smoke test against the frontend URL

## Smoke Test

```bash
curl --fail http://<frontend-public-url>
```

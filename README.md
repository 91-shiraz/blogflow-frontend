# BlogFlow frontend (Nginx reverse proxy)

This repository is the deployment/configuration repository for the public-facing frontend EC2.

Because BlogFlow is a Laravel Blade monolith, it does not contain an independent SPA/API frontend.
The frontend EC2 runs Nginx and proxies requests to the Laravel application on the backend EC2.
This adaptation should be confirmed with the instructor.

## Prerequisites

- Nginx installed on the frontend EC2
- Network access from frontend to backend
- Jenkins SSH credentials

## Jenkins environment variables

Configure these in the Jenkins job or credentials bindings; do not store values in Git:

- `FRONTEND_SSH_TARGET`
- `FRONTEND_URL`
- `APP_BACKEND_PRIVATE_IP`
- Jenkins SSH credential ID `frontend-ssh-credential`

## Deploy

The Jenkinsfile replaces `BACKEND_HOST` in `nginx.conf`, installs the result in
`/etc/nginx/conf.d/blogflow.conf`, validates Nginx, and reloads the service.

## Smoke test

```bash
curl --fail http://<frontend-public-ip>
```

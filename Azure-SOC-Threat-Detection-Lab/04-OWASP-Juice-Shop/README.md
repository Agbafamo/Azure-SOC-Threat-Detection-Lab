# OWASP Juice Shop

## Deployment

On the application Ubuntu VM, install Docker Engine using the official Ubuntu installation guide. Confirm `docker --version` and `docker compose version`.

Create the `docker-compose.yml` file with the OWASP Juice Shop image, container configuration and port mapping configured through the `JUICE_SHOP_BIND_IP` environment variable. Set this variable to the application's private IP address (`10.0.1.4`).

Validate the configuration using docker compose config, then deploy the application using docker compose up -d.

The implementation used the `bkimminich/juice-shop:latest` image tag. Record the image version or digest when reproducibility is required.

## Validation

Run `docker compose ps` and `docker compose logs --tail=30` to verify container status and application logs.

From an authorised test host, run `curl -I http://10.0.1.4:3000` to confirm application accessibility over TCP port 3000.

Verify that access is restricted to authorised testing sources through the configured network security controls. Do not publish credentials or sensitive application access details.

## Cleanup
Run `docker compose down` when finished. See [Docker Ubuntu installation](https://docs.docker.com/engine/install/ubuntu/) and [Juice Shop](https://owasp.org/www-project-juice-shop/).

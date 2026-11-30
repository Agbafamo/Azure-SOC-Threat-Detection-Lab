# OWASP Juice Shop

## Deployment
On the application Ubuntu VM, install Docker Engine using the official Ubuntu installation guide. Confirm `docker --version` and `docker compose version`. Copy `docker-compose.yml`, set `JUICE_SHOP_BIND_IP` to the actual private VM IP and run `docker compose up -d`. The image tag is a starting example; record a tested pinned version or digest before publishing final evidence.

## Validation
Run `docker compose ps`, `docker compose logs --tail=30` and `curl -I http://<private-app-ip>:3000` from an authorised test host. Verify that unauthorised sources cannot connect. Do not publish credentials or vulnerable application access details.

## Cleanup
Run `docker compose down` when finished. See [Docker Ubuntu installation](https://docs.docker.com/engine/install/ubuntu/) and [Juice Shop](https://owasp.org/www-project-juice-shop/).

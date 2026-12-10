# Inception

> Docker Compose · Nginx · WordPress · MariaDB

A 42 system administration project that runs WordPress as three separately built services on a shared Docker network. Nginx handles HTTPS, WordPress runs through PHP-FPM, and MariaDB persists site data.

![Serving WordPress. Nginx passes PHP requests to WordPress over FastCGI.](docs/project-diagram.svg)

## Service layout

| Service | Role |
| --- | --- |
| [Nginx](srcs/requirements/nginx/) | Public-facing HTTPS entry point on port `443` |
| [WordPress](srcs/requirements/wordpress/) | PHP-FPM application service |
| [MariaDB](srcs/requirements/mariadb/) | Database on the internal Compose network |

WordPress files and database data use separate volumes. The service definitions and host paths live in [`srcs/docker-compose.yml`](srcs/docker-compose.yml).

## Local setup

1. Install Docker with Compose.
2. Change the two host bind paths in the Compose file to directories that exist on your machine.
3. Configure your local hostname and supply your own values in `srcs/.env`.
4. Start the stack from the repository root.

~~~bash
docker compose -f srcs/docker-compose.yml up -d --build
docker compose -f srcs/docker-compose.yml ps
~~~

Use `docker compose -f srcs/docker-compose.yml down` to stop the stack. The project Makefile uses the legacy `docker-compose` command.

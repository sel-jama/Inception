# Inception

WordPress runs across three containers. Nginx owns the HTTPS endpoint, PHP-FPM executes the application, and MariaDB stores its data.

~~~mermaid
flowchart TD
    B["Browser"] -->|"HTTPS · 443"| N["Nginx"]
    N -->|"FastCGI · 9000"| W["WordPress / PHP-FPM"]
    W -->|"SQL · 3306"| D["MariaDB"]
    N --- F["WordPress files"]
    W --- F
    D --- V["Database files"]
~~~

## Before the first boot

The [Compose file](srcs/docker-compose.yml) binds two named volumes to specific host directories. Create suitable directories on your machine and update the source paths. Set your local hostname and development values in `srcs/.env`.

~~~sh
docker compose -f srcs/docker-compose.yml up -d --build
docker compose -f srcs/docker-compose.yml ps
~~~

Use `docker compose -f srcs/docker-compose.yml down` to stop the services. The [Makefile](Makefile) uses the older `docker-compose` command.

**Service definitions** · [Nginx](srcs/requirements/nginx/) · [WordPress](srcs/requirements/wordpress/) · [MariaDB](srcs/requirements/mariadb/)

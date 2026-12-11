# Inception

[Before the first boot](#before-the-first-boot) · [Service implementation](#service-implementation) · [Configuration reference](#configuration-reference) · [Build, inspect, stop](#build-inspect-stop)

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

## Service implementation

Each image is built from its own Dockerfile. Nginx handles TLS, WordPress uses PHP-FPM, and MariaDB initializes the application database and account. Services resolve one another by their Compose names on the `inception` network.

The MariaDB entry script starts the database temporarily, applies database/user creation statements, shuts the service down, then executes `mysqld_safe`. The WordPress script prepares `wp-config.php` when needed, sets database values through WP-CLI, installs the site, creates an author, and starts PHP-FPM in the foreground. Startup scripts contain fixed sleeps, so dependency ordering alone does not guarantee service readiness.

## Configuration reference

Supply development values for the variables consumed by the scripts.

| Variables | Used for |
| --- | --- |
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | Shared database connection |
| `MYSQL_ROOT_PASSWORD` | MariaDB root account |
| `DOMAIN_NAME`, `SITE_TITLE` | WordPress URL, title, and Nginx hostname |
| `ADMIN_USER`, `ADMIN_EMAIL`, `ADMIN_PASS` | Initial WordPress administrator |
| `USER0_LOGIN`, `USER0_MAIL`, `USER0_PASS` | Initial author account |

The volume driver options bind WordPress and database storage to host paths under the original user’s home directory. Both need existing writable directories. Review [Compose](srcs/docker-compose.yml) and [Nginx configuration](srcs/requirements/nginx/conf/nginx.conf) together when changing hostnames, certificates, or mount paths.

## Build, inspect, stop

~~~sh
docker compose -f srcs/docker-compose.yml config --quiet
docker compose -f srcs/docker-compose.yml logs nginx wordpress mariadb
docker compose -f srcs/docker-compose.yml down
~~~

Once running, browse the configured HTTPS hostname and confirm WordPress can reach MariaDB. A restart should reuse the mounted site and database data. The WordPress initialization commands run at startup, so check their logs on repeated boots. The Makefile’s `clean` target removes volumes and images and is more destructive than the stop command above.

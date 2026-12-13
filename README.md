# Laravel Application Template

[![Deploy to Quant Cloud](https://www.quantcdn.io/img/quant-deploy-btn-sml.svg)](https://dashboard.quantcdn.io/deploy/app/app-laravel)

A production-ready Laravel application template for Quant Cloud, featuring PHP 8.4, Apache with mod_php, MySQL, and Docker containerization.

## Features

- **Laravel 11** - Latest version of the Laravel framework
- **PHP 8.4** with common extensions (GD, PDO, BCMath, Redis, etc.)
- **PHP 8.5** images are also published: each tag has a `-php8.5` variant (for example `:latest-php8.5`). The tags without a suffix stay on PHP 8.4.
- **Apache + mod_php** - Simple single-container setup
- **MySQL 8.4** database
- **Composer** for dependency management
- **Docker & Docker Compose** for containerization
- **Persistent storage** for Laravel's storage directory
- **Quant integration** ready out of the box:
  - Client IP handling via `Quant-Client-IP` header
  - Host header override for `Quant-Orig-Host`
  - SMTP relay support for email delivery
  - UID/GID 1000 mapping for shared filesystem compatibility
- **Logging to stdout/stderr** for Docker best practices

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Git

### Local Development

1. Clone this template:
   ```bash
   git clone <your-repo-url> my-laravel-app
   cd my-laravel-app
   ```

2. **Laravel Application Source**

   The template includes a complete Laravel 11 installation in the `src/` directory for immediate use. This is generated code from `composer create-project laravel/laravel` but included for convenience.

   **To regenerate with latest Laravel version:**
   ```bash
   ./setup.sh
   ```

3. Start the application:
   ```bash
   docker compose up -d
   ```

4. Generate application key:
   ```bash
   docker compose exec laravel php artisan key:generate
   ```

5. Run migrations:
   ```bash
   docker compose exec laravel php artisan migrate
   ```

6. Access your application at `http://localhost`

## Configuration

### Environment Variables

Key environment variables you should configure:

#### Laravel Configuration
- `APP_KEY` - Application encryption key (required). The portal generates a unique key for the production environment of an app created through the dashboard template flow, and injects it. If you create other environments (e.g. staging, PR environments) or deploy outside the dashboard template flow, set the APP_KEY secret yourself — the container refuses to start without it. The container refuses to start if the key is empty. For local development, set `APP_KEY` in `docker-compose.override.yml` (the example file holds a published dev-only key; never deploy with it).
- `APP_ENV` - Application environment (default: production)
- `APP_DEBUG` - Enable debug mode (default: false)
- `APP_URL` - Application URL

#### Database Configuration
- `DB_HOST` - Database host (default: db)
- `DB_DATABASE` - Database name (default: laravel)
- `DB_USERNAME` - Database username (default: laravel)
- `DB_PASSWORD` - Database password (default: laravel)

#### Logging Configuration
- `LOG_CHANNEL` - Logging channel (default: stderr for Docker)
- `LOG_LEVEL` - Log level (default: error)

#### SMTP Configuration
- `QUANT_SMTP_RELAY_ENABLED` - Enable Postfix SMTP relay (default: false)
- `QUANT_SMTP_HOST` - SMTP server hostname
- `QUANT_SMTP_PORT` - SMTP server port (default: 587)
- `QUANT_SMTP_USERNAME` - SMTP authentication username
- `QUANT_SMTP_PASSWORD` - SMTP authentication password
- `QUANT_SMTP_FROM` - From email address
- `QUANT_SMTP_FROM_NAME` - From display name

#### Quant Integration
- `QUANT_ENABLED` - Enable Quant integration
- `QUANT_API_ENDPOINT` - Quant API endpoint
- `QUANT_CUSTOMER` - Your Quant customer ID
- `QUANT_PROJECT` - Your Quant project ID
- `QUANT_TOKEN` - Your Quant API token

### File Storage

The application uses a persistent Docker volume for the Laravel `storage` directory to ensure file uploads, cache files, and logs persist across container restarts.

### Quant Cloud managed cache

Attach an organisation cache to the environment under **Cloud → Resources** and redeploy. The platform injects `REDIS_HOST`, `REDIS_SERVICE_PORT`, `REDIS_TLS`, `REDIS_USER`, `REDIS_PASSWORD` and `CACHE_PREFIX`, and `config/database.php` maps them onto Laravel's Redis connections: TLS is enabled, the cache store uses database 0, and every key is prefixed with `{CACHE_PREFIX}:` so it stays inside this environment's own key space.

To use the cache, set the drivers that should live in Redis:

```
CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
```

The environment's cache user cannot run `FLUSHDB`, so `php artisan cache:clear` fails with `NOPERM` on a shared cache. Clear with tags or `Cache::forget()`, use **Purge keys** on the attachment in the dashboard, or attach the environment with the **Admin (entire cache)** access level if a full flush is genuinely required.

## Development

### Artisan Commands

Run Laravel Artisan commands using Docker Compose:

```bash
# Generate application key
docker compose exec laravel php artisan key:generate

# Run migrations
docker compose exec laravel php artisan migrate

# Clear cache
docker compose exec laravel php artisan cache:clear

# Create a controller
docker compose exec laravel php artisan make:controller UserController

# Enter tinker REPL
docker compose exec laravel php artisan tinker
```

### Composer

Install new packages:

```bash
docker compose exec laravel composer require package-name
```

### Database Access

Access the MySQL database directly:

```bash
docker compose exec db mysql -u laravel -p laravel
```

### Logs

View application logs:

```bash
docker compose logs -f laravel
```

View database logs:

```bash
docker compose logs -f db
```

## Deployment

This template is designed to work seamlessly with Quant's deployment platform. The Docker container includes all necessary configurations for production deployment.

### Key Production Features

1. **Base Image**: Uses `ghcr.io/quantcdn-templates/app-apache-php` for consistency
2. **Security**: Runs as www-data user, secure permissions
3. **Performance**: OPcache enabled, Composer autoloader optimization
4. **Logging**: Configured for container-based logging
5. **Health Checks**: Built-in health check endpoints

## Directory Structure

```
app-laravel/
├── src/                    # Laravel application files
│   ├── app/               # Application logic
│   ├── config/            # Configuration files
│   ├── database/          # Migrations and seeders
│   ├── public/            # Web root (DocumentRoot)
│   ├── routes/            # Route definitions
│   └── storage/           # File storage (persistent volume)
├── .docker/               # Docker configuration files
│   ├── quant/
│   │   ├── entrypoints/   # Startup scripts for Quant Cloud
│   │   └── php.ini.d/     # Custom PHP configuration
│   └── docker-entrypoint.sh # Local development entrypoint
├── quant/
│   └── meta.json          # Template metadata
├── setup.sh               # Script to regenerate Laravel app
├── dev-php.ini            # Development PHP settings
├── Dockerfile             # Container definition
├── docker-compose.yml     # Service orchestration
├── docker-compose.override.yml # Local development overrides
└── README.md              # This file
```

## Troubleshooting

### Application Key Missing

If you see "No application encryption key has been specified":

```bash
docker compose exec laravel php artisan key:generate
```

### Database Connection Issues

1. Ensure the database container is running:
   ```bash
   docker compose ps
   ```

2. Check database logs:
   ```bash
   docker compose logs db
   ```

3. Verify database credentials in your environment configuration.

### Permission Issues

If you encounter file permission issues:

```bash
docker compose exec laravel chown -R www-data:www-data /var/www/html/storage
docker compose exec laravel chmod -R 775 /var/www/html/storage
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with Docker Compose
5. Submit a pull request

## License

This Laravel application template is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

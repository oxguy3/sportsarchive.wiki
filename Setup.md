This page documents the initial setup required for a new installation of this application (whether for production or development use).

## Requirements

- PHP 8.1
  - Extensions needed: gd, intl, mbstring, pgsql, xml
  - Ubuntu: `apt install php8.1 php8.1-gd php8.1-intl php8.1-mbstring php8.1-pgsql php8.1-xml`
- [Composer](https://getcomposer.org/download/)
  - Ideally should be named `composer` and located somewhere in your PATH (i.e. `/usr/local/bin/composer`)
- [Node.js](https://nodejs.org/en/download/)
  - On Ubuntu, I installed the LTS release from [NodeSource](https://github.com/nodesource/distributions#readme) to get a new enough version.
- NPM (sometimes included with Node.js)
- Yarn (`npm install -g yarn`)
- poppler-utils (`apt install poppler-utils`)
- [Symfony binary](https://symfony.com/download) (only needed for local dev server)
- PostgreSQL server

## Environment

On my development machine, I have a `.env.local` file in the repository that looks like this:

```bash
S3_STORAGE_KEY="keygoeshere"
S3_STORAGE_SECRET="secretgoeshere"
S3_PREFIX=dev-yournamehere/
```

In production, the `.env.local` file looks more like this:

```bash
APP_ENV=prod
APP_SECRET=secretgoeshere
DATABASE_URL="postgresql://user:pass@127.0.0.1:5432/sportsarchive?serverVersion=13&charset=utf8"
S3_STORAGE_KEY="keygoeshere"
S3_STORAGE_SECRET="secretgoeshere"
S3_PREFIX=prod/
```

### Database

You need a local Postgres server. If your server is running at 127.0.0.1:5432 with username/password is postgres/postgres, you don't need to set the database details. Otherwise, you'll need to add this line to your `.env.local` file:

```bash
DATABASE_URL="postgresql://user:pass@127.0.0.1:5432/sportsarchive?serverVersion=13&charset=utf8"
```

You'll then need to set up the database with these commands:

- `php bin/console doctrine:database:create` (creates the database)
- `php bin/console doctrine:migrations:migrate` (apply database schema)
- `php bin/console doctrine:query:sql "CREATE EXTENSION unaccent;"` (enable unaccent module)

## Messenger

This project uses a constantly running worker to perform background tasks (namely, deriving assets from PDFs so that the BookReader plugin can work). On initial install, you'll need to set up the database table that task messages are stored in with this command: `php bin/console messenger:setup-transports`.

You'll then need to run one or more workers via the `messenger:consume` command. For development work, the `symfony server:start -d` command will automatically start a worker (in addition to starting a web server and a webpack daemon). This is configured in the `.symfony.local.yaml` file.

For production use, an easy way to run workers is with systemd; here is my config file, which I have installed at `/etc/systemd/system/sportsarchive-messenger@.service`:

```
[Unit]
Description=Symfony messenger-consume %i

[Service]
ExecStart=php /opt/sportsarchive/bin/console messenger:consume async --time-limit=3600
Restart=always
RestartSec=30

[Install]
WantedBy=default.target
```

You can then spin up any number of workers with `systemctl start sportsarchive-messenger@1`. Change 1 to 2, 3, 4, etc to make more workers (currently, I use 5 workers on the production server). You can configure systemd to automatically start the service with `systemctl enable sportsarchive-messenger@1`.

## Pre-commit hooks

Before committing, all tests and checks should be run. In order to enforce this, the `bin/pre-commit.sh` should be run as a pre-commit hook. Create the following file at `.git/hooks/pre-commit`:

```bash
#!/usr/bin/env bash
bin/pre-commit.sh
```

Then make it executable with `chmod +x .git/hooks/pre-commit`.
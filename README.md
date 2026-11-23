# AUTO-BLOG

**Language:** [EN](README.md) · [RU](README.ru.md)

Automotive blog on PHP 8.1+, MySQL, and Smarty (no framework): categories, SEO, RU/EN.

## Features

- Home page with categories and the 3 latest articles
- Category page with sorting (date / views) and pagination
- Article page with view counter and related articles
- Many-to-many articles ↔ categories
- Localization **RU/EN** (UI + content) with `/en` prefix
- Basic SEO (title/description, canonical, hreflang, Open Graph, Twitter Cards, JSON-LD, robots, sitemap)
- Demo data seeding
- Unit tests with PHPUnit

## Stack

- PHP 8.1+
- MySQL 8+
- Smarty (no PHP framework)
- Docker / Docker Compose (recommended)

## Requirements

- PHP 8.1+
- MySQL 8+
- Composer
- Docker / Docker Compose (recommended)

## Quick start

### Docker

```bash
cp .env.docker.example .env
composer install
docker compose up -d --build
docker compose exec app php database/seeders/seed.php
```

Site: http://localhost:8080  
English: http://localhost:8080/en/

MySQL from the host: `127.0.0.1:3307` (user/password: `auto_blog` / `secret`).

If the DB schema was created with an older version, recreate the volume:

```bash
docker compose down -v
docker compose up -d --build
docker compose exec app php database/seeders/seed.php
```

Stop:

```bash
docker compose down
```

### Local without Docker

1. Install dependencies:

```bash
composer install
cp .env.example .env
```

2. Create the database and apply the schema:

```bash
mysql -u root -p -e "CREATE DATABASE auto_blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p auto_blog < database/schema/schema.sql
```

3. Fill `.env` with connection settings and seed:

```bash
php database/seeders/seed.php
# or
composer seed
```

4. Start the built-in server:

```bash
php -S localhost:8000 -t public
```

Open http://localhost:8000 and http://localhost:8000/en/.

## Scripts

| Command           | Purpose        |
| ----------------- | -------------- |
| `composer install`| Install deps   |
| `composer seed`   | Seed demo data |
| `composer test`   | PHPUnit        |

## Environment

Use `.env.example` or `.env.docker.example`. Set `APP_URL` for correct canonical/OG/sitemap URLs. Do not commit real `.env`.

## Routes

| Page     | RU                                                    | EN                                                       |
| -------- | ----------------------------------------------------- | -------------------------------------------------------- |
| Home     | `/`                                                   | `/en/`                                                   |
| Category | `/category.php?slug=news&sort=date&page=1`            | `/en/category.php?slug=news&sort=date&page=1`            |
| Article  | `/article.php?slug=russian-car-market-september-2025` | `/en/article.php?slug=russian-car-market-september-2025` |
| robots   | `/robots.php` (in Docker also `/robots.txt`)          | `/en/robots.php`                                         |
| sitemap  | `/sitemap.php`                                        | `/en/sitemap.php` (same URL set)                         |

Allowed `sort` values: `date` (default), `views`.

Article and category slugs are **shared** across locales; only the prefix and text content change.

## Localization

- UI strings: `lang/ru.php`, `lang/en.php` + `App\I18n\Translator`
- Content: `category_translations`, `article_translations` (`locale` = `ru` | `en`)
- Missing EN falls back to RU (`COALESCE`)
- Header language switch keeps the same page in the other locale

## Project structure

```text
public/          HTTP entrypoints (incl. public/en/) and assets
lang/            UI translations RU/EN
src/             Config, Database, I18n, Repository, Service, Support, View
templates/       Smarty layouts and partials
database/        schema.sql and seeders
tests/Unit/      PHPUnit
docker/          PHP and Nginx configs
```

## License

MIT

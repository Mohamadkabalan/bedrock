# bedrock

A WordPress project for a client's product and e-commerce site. It combines a Bedrock project layout, a Docker development environment (PHP-FPM, Nginx, MySQL, phpMyAdmin) and a custom Timber/Twig theme with WooCommerce templates.

**Built on**
- [Roots Bedrock](https://roots.io/bedrock/) (MIT): project layout, environment-based config, Composer-managed WordPress
- [Timber Starter Theme](https://github.com/timber/starter-theme) (MIT): base of the custom theme in `web/app/themes/`
- WordPress core and the Gutenberg, Advanced Custom Fields, ACF Pro and Timber plugins are third-party and are committed under `web/wp` and `web/app/plugins`

## What was added on top

- **Docker environment**: a `Dockerfile` (PHP 8.0-FPM with Composer and Node) and `docker-compose.yml` with the app, MySQL 5.7, phpMyAdmin and an Nginx container. The Nginx server block (`docker-compose/nginx/db.conf`) serves `web/` and passes PHP to FPM.
- **Custom theme** (Timber/Twig, based on the starter theme):
  - custom post types for testimonials, documents and FAQs
  - an ACF block ("Post Block") and exported ACF field groups (`custom-fields/`)
  - WooCommerce support: Twig templates for shop archive, single product, cart, checkout, mini-cart and thank-you page, plus PHP overrides for cart, checkout and My Account
  - SCSS for page sections and WooCommerce extensions, built with Gulp and Bootstrap 5

## Stack

PHP, WordPress 6.0, Bedrock, Timber 2 / Twig, ACF, WooCommerce (expected by the theme but not included), SCSS, Gulp, Docker, Nginx, MySQL.

## Running locally

```bash
cp .env.example .env            # set DB_*, WP_HOME, WP_SITEURL and salts
docker compose up -d --build    # site on :8000, phpMyAdmin on :8080
docker compose exec app composer install
```

The DB values in `.env` must match the credentials in `docker-compose.yml`, with `DB_HOST=db`.

Theme assets:

```bash
cd web/app/themes/<theme>
npm install
npx gulp build      # or: npx gulp watch
```

## Structure

```
config/                  Bedrock environment config
docker-compose/nginx/    Nginx site config
web/app/themes/          custom Timber theme (plus twentytwentytwo)
web/app/plugins/         committed third-party plugins
web/wp/                  WordPress core (committed)
```

# Installation

## Requirements

- PHP 8.2, 8.3, 8.4 or 8.5
- doctrine/dbal `^4.0`
- libSQL PHP extension `1.7.0` or later
- Composer

## Step 1 — Install the package

```bash
composer require tursodatabase/turso-doctrine-dbal
```

## Step 2 — Install the libSQL PHP extension

Developers on Laravel can use the Artisan installer:

```bash
composer require darkterminal/turso-php-installer
php artisan turso-php:install
```

Everyone else: download the tarball for your platform from
[turso-client-php releases](https://github.com/tursodatabase/turso-client-php/releases),
then enable it in `php.ini`:

```ini
extension=liblibsql_php.so     ; Linux (.dll on Windows)
```

Verify:

```bash
php -m | grep libsql
php -r 'echo LibSQL::version(), PHP_EOL;'
```

## Verified

- The package builds and installs across PHP 8.2–8.5 × dbal 4.0.2/4.5.1/5.0.x-dev in CI.
- The tarball layout used in the CI install step is identical to what the installer fetches for PHP 8.2/8.3/8.4/8.5 on linux-gnu x64.

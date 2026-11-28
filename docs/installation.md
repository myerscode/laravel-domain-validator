# Installation

## Requirements

- PHP ^8.5
- Laravel ^13.0

## Install

```bash
composer require myerscode/laravel-domain-validator
```

The service provider is auto-discovered.

## Load the data sets

The package validates against two lists that are not bundled: the Public Suffix List and the IANA TLD list. Until they are cached, every check fails. Run this once after install, and on every fresh deploy:

```bash
php artisan domain-validator:refresh
```

See [Data sets](data-sets.md) for what the command does and how to keep it up to date.

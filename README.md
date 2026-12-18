<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/laravel-domain-validator-banner-dark.png">
  <img alt="laravel-domain-validator" src="art/laravel-domain-validator-banner-light.png">
</picture>

# Laravel Domain Validator
> A Laravel package for validating domain properties

[![Latest Stable Version](https://poser.pugx.org/myerscode/laravel-domain-validator/v/stable)](https://packagist.org/packages/myerscode/laravel-domain-validator)
[![Total Downloads](https://poser.pugx.org/myerscode/laravel-domain-validator/downloads)](https://packagist.org/packages/myerscode/laravel-domain-validator)
[![PHP Version Require](http://poser.pugx.org/myerscode/laravel-domain-validator/require/php)](https://packagist.org/packages/myerscode/laravel-domain-validator)
[![License](https://poser.pugx.org/myerscode/laravel-domain-validator/license)](https://github.com/myerscode/laravel-domain-validator/blob/main/LICENSE)
[![Tests](https://github.com/myerscode/laravel-domain-validator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/myerscode/laravel-domain-validator/actions/workflows/tests.yml)
[![codecov](https://codecov.io/gh/myerscode/laravel-domain-validator/graph/badge.svg)](https://codecov.io/gh/myerscode/laravel-domain-validator)

## Why is this package helpful?

It integrates [PHP Domain Parser](https://github.com/jeremykendall/php-domain-parser) by [Jeremy Kendall](https://github.com/jeremykendall) into a Laravel app, so you can validate values against known domain data: domains, TLDs and public suffixes.

## Requirements

- PHP ^8.5
- Laravel ^13.0

## Install

```bash
composer require myerscode/laravel-domain-validator
```

## Documentation

Usage, configuration and examples are in the [documentation](docs/index.md).

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.

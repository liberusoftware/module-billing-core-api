# Billing Core API

> **Superseded by [module-module-billing-core-api](https://github.com/liberusoftware/module-module-billing-core-api).** This repository declares the same package name, but Packagist does not read it for that package. Liberu Billing maintains this package in its `modules/module-billing-core-api` folder and publishes it to [module-module-billing-core-api](https://github.com/liberusoftware/module-module-billing-core-api), which Packagist reads for `liberusoftware/module-billing-core-api` (0.1.4 as of 27 December 2026). Make changes in Liberu Billing, not here.

The optional HTTP adapter for Billing Core. It exposes only the documented
account collection and creation operations, uses Sanctum authentication, and
delegates persistence and lifecycle rules to the core package.

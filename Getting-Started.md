# Getting Started with WP SMS Development

Welcome to the WP SMS development guide! This document will help you set up your development environment, install dependencies, and run unit tests for the WP SMS WordPress plugin.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **PHP** (version 7.4 or higher)
- **Composer**
- **Node.js** and **NPM**
- **Git**

## Running Unit Tests

Unit tests are essential for maintaining code quality. WP SMS uses PHPUnit for testing.

### 1. Install PHPUnit and Polyfills

Install PHPUnit, Yoast PHPUnit Polyfills, and Faker globally via Composer:

```bash
composer global require phpunit/phpunit:"^9.6" --dev
composer global require yoast/phpunit-polyfills:"^3.0" --dev
composer global require fakerphp/faker --dev
```

Ensure that the Composer global `vendor/bin` directory is in your `PATH`.

### 2. Initialize The Testing Environment
Before running the install script, ensure that both `svn`/`subversion` and `wget` are installed on your system. The script for setting up the WordPress test environment is located in `bin/install-wp-tests.sh`.

The script is used to download WordPress, create a test database, and set up the testing environment. The usage format is as follows:

```bash
bin/install-wp-tests.sh <db-name> <db-user> <db-pass> [db-host] [wp-version] [skip-database-creation]
```

Example:
```bash
bash bin/install-wp-tests.sh wordpress_test root '' localhost latest
```

### 3. Run the Unit Tests

You can run the unit tests using Composer:

```bash
phpunit
```
You can add the flag `--testdox` to print the result in TestDox format.

```
phpunit --testdox
```

If `phpunit` isn't recognized, specify the full path, try bellows:

```bash
composer test
~/.composer/vendor/bin/phpunit
/root/.config/composer/vendor/bin/phpunit

```
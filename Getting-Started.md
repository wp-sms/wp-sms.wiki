### Run the Unit Tests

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
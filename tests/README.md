# CoreSums Test Suite

This directory contains the test suite for CoreSums.

## Getting Started

The test suite uses PHPUnit 10.5 and targets PHP 8.1 to 8.6. Install dev dependencies and run:

```bash
composer install
vendor/bin/phpunit
```

You can also use the Composer script alias, or Phing:

```bash
composer test
phing test
```

## Layout

All tests are under `tests/`. There are two suites declared in `phpunit.xml.dist`:

- **Unit tests** under `tests/unit/`. Fast, isolated tests of pure helper classes.
- **Integration tests** under `tests/integration/`. Tests which exercise commands end-to-end against a temporary SQLite database.

You can run a single suite like so:

```bash
vendor/bin/phpunit --testsuite unit
vendor/bin/phpunit --testsuite integration
```

You can run a single test class or filter like so:

```bash
vendor/bin/phpunit --filter GeneratePipeline
```

## Test run records

`composer test`, `composer test:unit`, `composer test:integration` and `phing test` leave one JSON file per suite in `tests/integration/reports/`, with the commit, the versions and each test's outcome. This needs a checkout of `akeeba/buildfiles` next to this repository; without it the tests run all the same, unrecorded. A raw `phpunit` records nothing. The folder is ignored by Git.

## Fixtures

Test fixtures are in `tests/fixtures/`. The Generate pipeline test builds its archive fixtures programmatically the first time it runs (via `tests/fixtures/build-fixtures.php`); the generated archives are gitignored.

## Notes

- The suite always runs **offline**. HTTP requests stubbed with `GuzzleHttp\Handler\MockHandler`, and GitHub API calls are mocked. Do not introduce tests that hit the network.
- `failOnWarning` and `failOnRisky` are enabled. `failOnDeprecation` is intentionally disabled because some upstream dependencies emit deprecation notices under newer PHP versions; these are not under our purview, and not considered bugs in our code.
- When inserting rows via `Joomla\Database\DatabaseDriver::insertObject`, the second argument is passed by reference — always assign your object to a variable first.

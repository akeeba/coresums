# Quick Start

> [!WARNING]
> The first run of this application will download all Joomla! and WordPress versions ever published to process their files' checksums. This downloads several Gigabytes of data from the network and can take **several hours** to complete.

Check out this repository and run:

```bash
composer install
php ./coresums.php init
php ./coresums.php sources --process
php ./coresums.php dump --sources
```


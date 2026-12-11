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

To keep this up to date, see [Running on a schedule](cron.md). To publish the checksums on your own web server, see [Publishing the updated checksums](publishing.md).

## Where the files are generated

The `dump` command writes JSON files into an output folder, `tmp/dump` inside the repository by default. You can choose a different, **existing** folder by passing it as the argument:

```bash
php ./coresums.php dump /path/to/output --sources
```

The folder is populated with the following structure:

```
output/
├── sources.json          # download URLs of every known CMS version
├── joomla/
│   ├── 4.4.0/
│   │   ├── md5.json
│   │   ├── sha1.json
│   │   ├── sha256.json
│   │   ├── sha512.json
│   │   ├── md5_squash.json
│   │   ├── sha1_squash.json
│   │   ├── sha256_squash.json
│   │   └── sha512_squash.json
│   └── …
└── wordpress/
    └── …
```

There is one subfolder per CMS and version, each holding the eight checksum types (`md5`, `sha1`, `sha256`, `sha512`, and their `*_squash` counterparts, described in [Published Checksums](published_checksums.md)). Only PHP, JavaScript, and INI files are included.

Add `--gzip` to write GZip-compressed `.json.gz` files instead, which is what the public endpoints serve:

```bash
php ./coresums.php dump --sources --gzip
```

The dump is incremental: existing, valid files are never overwritten, versions without checksums yet are skipped, and each file is written to a temporary name and renamed into place, so an interrupted run never leaves a truncated file behind. Running `dump` repeatedly is therefore cheap.

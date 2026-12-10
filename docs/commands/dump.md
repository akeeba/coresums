# dump

Dumps the checksums and/or sources stored in the database as JSON data files, ready to be published to a web server. See [Published Checksums](../published_checksums.md) for the format of these files.

## Usage

```bash
php ./coresums.php dump [options] [<outdir>]
```

## Arguments

* `outdir` The existing root folder where the structure of JSON files will be created. Defaults to `tmp/dump` inside the repository, which is created if missing. A folder that does not exist is an error, not a fallback to the default.

## Options

* `--sources` Also create the CMS download sources JSON file (`sources.json`).
* `--no-sums` Do not create the checksum JSON files.
* `--gzip` Generate GZip-compressed `.json.gz` files instead of plain text ones (the format the public endpoints serve).

## Output structure

```
<outdir>/
├── sources.json[.gz]
├── joomla/
│   ├── 4.4.0/
│   │   ├── md5.json[.gz]
│   │   ├── sha1.json[.gz]
│   │   ├── sha256.json[.gz]
│   │   ├── sha512.json[.gz]
│   │   ├── md5_squash.json[.gz]
│   │   ├── sha1_squash.json[.gz]
│   │   ├── sha256_squash.json[.gz]
│   │   └── sha512_squash.json[.gz]
│   └── …
└── wordpress/
    └── …
```

## Behaviour

The dump is incremental and safe to run repeatedly:

* Existing, valid files are never overwritten — an `md5.json` which is already dumped is skipped (↩️).
* Versions without checksums in the database are skipped entirely (⏭️), so no empty files are ever published.
* Each file is written to a temporary name and renamed into place, so an interrupted run never leaves a truncated file behind.

The typical command for publishing is:

```bash
php ./coresums.php dump --sources --gzip
```

after which the contents of the output folder are copied to the public web root; see the [Quick Start](../quickstart.md).

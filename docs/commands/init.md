# init

Initialises the `sums.sqlite` database file and optionally imports pre-existing data from a previous dump.

## Usage

```bash
php ./coresums.php init [<sourceFolder>]
```

## Arguments

* `sourceFolder` The output folder of a previous `dump --sources` (or `dump --sources --gzip`) run, whose files will be imported into the database. Defaults to the repository's `assets` folder, which ships with a snapshot of the known sources.

## What it does

1. Creates the `sources` and `checksums` tables in `sums.sqlite` (applying the schema in `assets/sources.sql` and `assets/checksums.sql`) and ensures the indexes exist.
2. Imports `sources.json` / `sources.json.gz` from the source folder into the `sources` table.
3. Imports every checksum file found under `<sourceFolder>/<cms>/<version>/` into the `checksums` table.

Both plain and GZip-compressed JSON files are understood during import. Running `init` on an already initialised database re-applies the schema (SQLite will ignore the existing tables) and re-imports the data.

> [!NOTE]
> If you have an existing dump from a previous installation, pass its folder as the argument to avoid re-downloading every CMS version:

```bash
php ./coresums.php init /path/to/old/dump
```

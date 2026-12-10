# sources

Discovers the download URLs of Joomla! and WordPress releases and records them in the `sources` table. Optionally generates their checksums and/or dumps the result to JSON files.

## Usage

```bash
php ./coresums.php sources [options]
```

## Options

* `-l`, `--latest` Only go through the 30 latest releases of each CMS instead of everything ever published.
* `-p`, `--process` Also generate the checksums of every newly found release.
* `-d`, `--dump=DUMP` Also dump (GZip-compressed) JSON files for the sources found into this base folder, which must already exist. This is equivalent to running `dump --sources --gzip <folder>` afterwards.
* `-j`, `--joomla` / `--no-joomla` Discover Joomla! releases (default: discover them).
* `-w`, `--wordpress` / `--no-wordpress` Discover WordPress releases (default: discover them).

## What it does

Joomla! releases are enumerated from the `joomla/joomla-cms` GitHub repository (this requires a `GITHUB_TOKEN`; see the repository's `AGENTS.md` / `README.md` setup notes), and WordPress releases from the WordPress.org version API. Newly discovered download URLs are stored in the `sources` table.

With `--process`, the `generate` command is run for each new release as it is discovered. Versions whose checksums could not be generated are reported at the end and the command exits with a non-zero status.

Typical usage for keeping an installation up to date:

```bash
php ./coresums.php sources --process
```

Typical usage for a first, quick look at recent releases only:

```bash
php ./coresums.php sources --latest
```

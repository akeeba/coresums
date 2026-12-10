# generate

Downloads the installation archive of a CMS version and calculates the MD5, SHA-1, SHA-256, and SHA-512 checksums of the files it contains, storing them in the `checksums` table. Each checksum is recorded both for the original file and for a “squashed” version of it; see [Published Checksums](../published_checksums.md) for what squashing means and why it matters.

Only files with important extensions (`php`, `inc`, `ini`, `xml`, `js`, `es6`, `mjs`, `json`) are checksummed.

## Usage

```bash
php ./coresums.php generate [options] [<cms> [<cmsVersion>]]
```

## Arguments

* `cms` The CMS to process: `joomla` or `wordpress`. Defaults to `joomla`.
* `cmsVersion` The CMS version to process, e.g. `5.0.0`. Required unless `--all` is used.

## Options

* `--all` Process all versions of the CMS known to the `sources` table (**slow**; downloads every archive).
* `--new` Only process versions which do not have checksums yet. Combined with `--all` this processes everything missing; on a version argument it is a no-op safeguard.

## Examples

Generate the checksums of Joomla! 5.0.0:

```bash
php ./coresums.php generate joomla 5.0.0
```

Generate checksums for every WordPress version not yet processed (typical catch-up after running [sources](sources.md) without `--process`):

```bash
php ./coresums.php generate wordpress --all --new
```

> [!WARNING]
> Running without `--new` re-downloads the archives and overwrites the stored checksums for the processed versions. This downloads a lot of data and takes a long time.

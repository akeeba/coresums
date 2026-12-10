# versions

Displays the versions of a CMS currently known to the application, i.e. the entries in the `sources` table.

## Usage

```bash
php ./coresums.php versions [<cms>]
```

## Arguments

* `cms` Which CMS to display versions for: `joomla` or `wordpress`. Defaults to `joomla`.

## What it does

Prints a table of every known version of the requested CMS, sorted with `version_compare()`.

```bash
$ php ./coresums.php versions joomla

 -----------
  version
 -----------
  1.0.0
  1.0.1
  …
 -----------
```

Use this to check which versions have been discovered (see [sources](sources.md)) before generating checksums with [generate](generate.md).

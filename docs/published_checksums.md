# Published Checksums

The precompiled checksums and download URLs for each CMS version can always be found on [the Panopticon site](https://getpanopticon.com/checksums/index.html).

## Public checksum endpoints

The endpoint URL for the checksums is `https://getpanopticon.com/checksums/cms/version/checksum_type.json.gz`

The `cms` parameter is either `joomla` or `wordpress`.

The version parameter is the CMS version, e.g. `5.0.0`.

The checksum_type is one of `md5`, `sha1`, `sha256`, `sha512`, `md5_squash`, `sha1_squash`, `sha256_squash`, or `sha512_squash`. The `*_squash` versions have the corresponding checksum of the “[squashed](#squashed)” version of the file.

If the `cms`, `version`, or `checksum` type you are looking for does not exist you will receive an HTTP 404 Not Found response.

The returned file is a GZip–encoded JSON file. You can convert its contents to a PHP array with:

```php
$array = json_decode(gzdecode($fileContents), true);
```

The result is a string-indexed array where the key is the filename relative to the site's root, and the value is the checksum.

**Only PHP, JavaScript, and INI files are included in the checksum results.**

## Public download URL endpoints

The endpoint `https://getpanopticon.com/checksums/sources.json.gz` serves a GZip-compressed JSON file with the download URLs of every Joomla! and WordPress version published to date. 

You can convert its contents to a PHP array with:

```php
$array = json_decode(gzdecode($fileContents), true);
```

The format of the file follows this format:

```json
[
    {
        "cms":"joomla",
        "version":"1.0.0",
        "url":"https:\/\/downloads.joomla.org\/cms\/joomla10\/1-0-0\/joomla_1-0-0-stable-tar-gz?format=gz"
    }
]
```

It is a flat array containing objects. Each object has the following fields:

* `cms` The CMS this corresponds to: `joomla` or `wordpress`.
* `version` The CMS version for this record.
* `url` The download URL for this CMS version.

> [!IMPORTANT]
> You must always check the value of the `cms` key of each record. The `sources.json.gz` file contains download URLs for both Joomla! and WordPress.

## Squashed

“Squashing” the contents of a PHP or JavaScript file ensures that the checksum will not change when a safe change takes place on the file: conversion between UNIX (LF) and Windows (CRLF) line endings, conversion between tabs and spaces, added/removed whitespace, added/removed blank lines.

You can get the squashed version of a file using this function:

```php
$squashed = preg_replace('#[\n\r\t\s\v]+#ms', ' ', $contents);
```

The changes described in the paragraph above happen for many real-world reasons:

- A file was transferred over plain FTP(S). Most FTP clients, including FileZilla, automatically convert from LF to CRLF line endings, *even when transferring a file from a Linux or macOS device*.
- A file was opened in a plain text editor which makes line ending changes automatically, e.g. Notepad++ on Windows.
- A file was opened in a plain text editor which makes tabs to spaces (or vice versa) changes automatically.
- A file was edited for a temporary change while troubleshooting, the change was reverted, but this left behind a different number of blank lines and whitespace.

All of these changes are safe, only affect non-semantic whitespace and control characters, and have no functional impact. However, because they result in a different binary representation on disk, the checksum changes. This leads to many false positives.

Squashing a file removes these non-semantic changes, allowing us to create a stable set of checksums which lead to fewer false positives and no false negatives.   

> [!IMPORTANT]
> Squashing a file does not address converting a file between different encodings (such as ASCII to UTF-8), or the addition/removal of a Byte Order Mark (BOM) in Unicode-encoded files. **This is deliberate**. Changes in encoding _can_ produce semantic differences in how PHP parses and executes the code in the file.
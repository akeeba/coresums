# CoreSums Documentation

## General Information

* [Published Checksums](published_checksums.md). Use our precomputed core checksums.
* [Why Open-Source this?](why_foss.md). Why is this available as a FOSS project.
* [Differences to WordPress' checksums endpoint](coresums-vs-wp-checksums.md). WordPress also has a core checksums endpoint. Here's why you may want to use CoreSums instead of it.
* [License](../LICENSE.md). The AGPLv3 license text.

## Using

* [Quick Start](quickstart.md). Getting started with CoreSums from source download to producing core checksums yourself.
* [Running on a schedule](cron.md). Keep the checksums up-to-date, automatically.
* [Publishing the updated checksums](publishing.md). Publish the checksums on a web server.

### Commands

* [init](commands/init.md). Initialise the `sums.sqlite` database and import pre-existing data.
* [sources](commands/sources.md). Discover new Joomla! and WordPress releases and their download URLs.
* [versions](commands/versions.md). List the CMS versions known to the application.
* [generate](commands/generate.md). Download CMS archives and calculate their file checksums.
* [dump](commands/dump.md). Export the checksums and sources as JSON files for publication.

## Developing and Testing

* [Testing](../tests/README.md). How to run the unit and integration tests.
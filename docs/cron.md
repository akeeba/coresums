# Running on a schedule

To keep your checksums up to date you need a CRON job running every night:

```cron
15 3 * * * cd /path/to/coresums && php /path/to/coresums/coresums.php sources --latest --process --dump=/path/to/output
```

This is fast on a daily basis, as only newly discovered versions are downloaded and processed; everything already in the database is skipped.

## What the CRON job does

First, it looks at the GitHub download pages for Joomla! and WordPress to locate the latest 30 versions.
If a version wasn't previously known, it's added to the database. The latest 30 versions filter comes from the `--latest` option.

For each new version discovered, the installation ZIP file is downloaded, extracted, and its files checksums are stored in the database. That's what the `--process` option does.

Then, the source list file (`sources.json.gz`) and each individual version's checksum files are generated from the database content and written into `/path/to/output`. That's what the `--dump` option does.

This is the entire chain of events you need to update the known versions, process their installation files, and generate the checksum files, all in one command.
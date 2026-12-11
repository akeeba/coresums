# Publishing the updated checksums

Once the dump has run, copy the contents of the output folder (everything under `tmp/dump`, or your chosen output folder) into your public web root, e.g.:

```bash
rsync -a --delete tmp/dump/ /var/www/html/checksums/
```

This makes the files available at URLs matching the endpoint layout described in [Published Checksums](published_checksums.md), e.g. `https://example.com/checksums/joomla/5.0.0/sha256.json.gz` and `https://example.com/checksums/sources.json.gz`.


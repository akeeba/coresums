# Differences to WordPress' checksums endpoint

WordPress offers an API endpoint with core file checksums. It is URLs similar to this: `https://api.wordpress.org/core/checksums/1.0/?version=6.5.3&locale=en_US`. This endpoint returns a JSON file with MD5 sums for every core file for that version/locale combination. It is what WP-CLI's `wp core verify-checksums` uses under the hood.

While this is a very good feature to have, it is also not great. We say this with the utmost respect to the WordPress developers; what they came up with is fine for more than 90% of their users, but there are objective issues with their design choices, which could be a problem for the other 10% of users who are running something more involved than a small blog or niche web shop.

The endpoint only provides MD5 checksums. MD5 is a weak hashing algorithm. Both MD5 and the slightly newer SHA-1 hashing algorithms have been “broken”, i.e. an attacker can conceivably generate content which results in the same MD5 / SHA-1 checksum even though the contents are significantly different. While this has not been seen in a real-world attack just yet, it's firmly within the realm of practical possibility.

The other problem is that these checksums assume perfect binary copies of the files are installed on your site. If you are transferring site files over FTP using Auto mode (default setting in FileZilla) using a Windows computer it will automatically convert line endings between CRLF and LF. While functionally identical, the uploaded files will have a drastically different MD5 sum.

The same thing applies if you open a file with a code editor such as Notepad++ and save the file without making any changes to the actual code. The encoding of the file (ASCII, UTF-8, UTF-16, ...) or the whitespace (tabs vs spaces) may change. Again, while functionally identical, the saved file will have a drastically different MD5 sum.

The former produces false negatives: malicious files may be reported as being intact. The latter produces false positives: benign files may be reported as being tampered with. In both cases, users are in danger, either because malicious files are not caught or because the deluge of false positives desensitises them to the warnings.

Our checksums avoid this pitfall in two ways. First, we produce checksums also using the more robust SHA-256 (used by default by our software) and SHA-512 hashing algorithms. Second, we also produce checksums for the “squashed” versions of files which work around the binary-different-but-functionally-identical pitfall. These choices prevent both false negatives and false positives, giving you a higher level of assurance that any files reported as tampered with are actually tampered with, and files reported intact are actually intact.


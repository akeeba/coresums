# CoreSums

Generate checksums of core CMS files for Joomla! and WordPress

[Documentation](docs/index.md)

## What it does

This application locates available versions of Joomla! and WordPress, downloads their installation archive files, and computes the MD5, SHA-1, SHA-256, and SHA-512 checksums of the files contained there. The checksums are calculated both on the original file, and on a file whose repeating whitespace has been squashed to a single space (so that the always safe modifications UNIX / Windows line ending conversions, space / tab conversions, and adding / removing blank lines can be ignored).

Kindly note that this application is already running on our server and automatically updates publicly available checksum files. If you just want to use the checksums for your own purpose, please read the [Published Checksums](docs/published_checksums.md) documentation page.

## License

Core Sums — Generate checksums of core CMS files for Joomla!

Copyright (C) 2023-2026  Akeeba Ltd

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or(at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU Affero General Public License for more details.

You should have received a [copy of the GNU Affero General Public License](LICENSE.md) along with this program.  If not, see <https://www.gnu.org/licenses/>.
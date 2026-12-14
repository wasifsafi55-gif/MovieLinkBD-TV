# MovieLinkBD-TV — CloudStream TV starter

A lightweight starter catalogue for TV-remote-friendly browsing of videos you own, public-domain videos, or content you are explicitly authorized to access.

## Status
This repository is a starter specification, not a compiled CloudStream extension or APK. It has not been tested on a Walton Android 7 / 1 GB TV.

This project does not scrape MovieLinkBD or resolve unauthorized copyrighted movie/series streams.

## Catalogue
See [catalog.example.json](catalog.example.json). Replace the example with direct HTTPS media URLs that you own or are licensed to distribute.

Fields:
- `title`: display title
- `type`: `movie` or `series`
- `url`: authorized direct HTTPS media URL
- `poster`: optional HTTPS poster
- `description`: optional short description

Never commit passwords, private tokens, or account credentials to this public repository.

## Next steps
1. Select a lawful source such as your own media server or a public-domain catalogue.
2. Implement a provider against that source's documented API.
3. Build with a CloudStream-compatible Android/Gradle toolchain.
4. Test on the target TV. Android 7 support depends on CloudStream build, TLS, codecs, and available memory.

## TV performance goals
- Paginate catalogue results.
- Use small poster images.
- Avoid autoplay and heavy animations.
- Prefer standard HTTPS streams and common codecs.

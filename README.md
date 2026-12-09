# airrevive-acquisition

Password-protected static site for the Air Revive acquisition pipeline dashboard.

- `index.html` is encrypted with StatiCrypt. Visitors see a password page first.
- `robots.txt` disallows all crawlers. The pages also carry a `noindex,nofollow` tag.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

The password is shared privately. It is not stored in this folder.

To update the content, edit the source on the box (`site-src/index.html`) and run `build_site.sh`. See `UPDATE.md`.

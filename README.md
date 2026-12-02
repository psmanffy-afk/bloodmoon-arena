# Bloodmoon Arena

Live site: https://psmanffy-afk.github.io/bloodmoon-arena/

This public repository hosts the static browser build of Bloodmoon Arena. The game source and build tooling stay in the development project; this repository contains the Pages workflow and the published release archive.

## Publishing an update

1. Attach the new static build as `site.zip` to a release tag.
2. Open **Actions → Publish Bloodmoon Arena → Run workflow** and enter that release tag.
3. The workflow publishes the archive to GitHub Pages and smoke-tests the live title and a character GLB.

The deployed build uses the `/bloodmoon-arena/` base path and includes WebP-optimized, quantized copies of the largest character assets so the public payload stays manageable.

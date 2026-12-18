# Tind 100 – App Store information site

Public, static information site for Tind 100. It contains marketing information,
privacy information, privacy choices, support, safety information, data-source
attribution and terms in Norwegian, English, French, Spanish, German and
Simplified Chinese. The privacy pages also document the voluntary, local-first TestFlight
pilot, user-controlled report export and the publisher's raw-report retention
limit.

The map guidance for Tind 100 version 1.18.0 covers build 51 as of
18 December 2026. The published catalogue still refers to build 45, whose
peak data is byte-identical to the catalogue in build 51.

This repository contains a versioned, byte-identical copy of the active build 45
peak catalogue and a separate, clearly labelled historical build 41 snapshot,
each with its SHA-256 checksum under `open-data/`. The historical snapshot is
not the active build 45 catalogue.
It intentionally does **not** contain iOS source code, user data, credentials,
private correspondence, raw provenance evidence, unpublished historical
catalogues, map tile archives or build products.

The website is publicly readable but is not released under an open-source or
open-content licence. See `LICENSE`.

## Local preview

Serve the repository root with any static HTTP server and open `index.html`.
No build step, package manager, analytics or external JavaScript dependency is
required.

## Publishing

The site is designed for GitHub Pages from the `main` branch and repository
root. The stable App Store URLs are:

- `/privacy/`
- `/support/`
- `/privacy-choices/`
- `/safety/`
- `/data-sources/`
- `/open-data/`
- `/open-data/seed_peaks-v1.18.0-build45.json`
- `/open-data/seed_peaks-v1.18.0-build45.json.sha256`
- `/open-data/seed_peaks-v1.17.0-build41.json`
- `/open-data/seed_peaks-v1.17.0-build41.json.sha256`
- `/third-party-notices/`
- `/terms/`

## Content status

The publisher identity, monitored contact address and repository URL in
`assets/config.js` must be real and reviewed before public deployment. Keep the
version, build and update date in that file aligned with every HTML metadata and
no-JavaScript fallback before publishing.

Kartverket map behavior from build 51: original tiles are fetched up to zoom 16.
Higher display zoom enlarges the existing map. Levels 12–16 are online only.
Only viewed, validated tiles at zoom 5–11 may enter the expiring local cache.
New bulk Kartverket area downloads and whole-Norway downloads are not offered;
previously saved areas remain manageable.

OSM offline maps are optional regional packages. From build 50, users can select
one or more areas on the map, review their total size and confirm once. The app
downloads the selected areas one at a time. No map archive is bundled with the
app or downloaded automatically. The current catalogue contains 200
regions. Packages use source tiles through zoom 14 and can be displayed through
zoom 16; enlarging them does not add missing detail. Limits are 256 MiB per
package and 1 GiB in total. Packages can be deleted locally and are excluded
from backup, progress sync and report export. Coverage and trails can be
incomplete, and neither a downloaded map nor the viewed-map cache guarantees
safe navigation. Product limits do not replace the applicable source licences.

# scratch-map for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for scratch-map 1.2.4,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ad3m3r5/scratch-map
Help / documentation: https://github.com/ad3m3r5/scratch-map/blob/main/docs/INSTALL.md
Source repository: https://github.com/fe2131-art/tos-scratch-map
Publisher: fe2131-art

## Package contents

The submitted package (`scratch-map-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `scratch-map-fe2131art.lang`, `scratch-map-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-scratch-map#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-scratch-map (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls. The server sends no telemetry, performs no update checks and fetches nothing from the internet: all maps are local SVG files and all JavaScript and CSS are served from this NAS. Data stays in the app data folder on this NAS as a single db.json file (visited places, the year you entered and an optional photo-album link you typed); the link is stored only and never fetched. With ENABLE_SHARE=false (the default in this package) no read-only share page is served. There is no login: anyone who can reach port 19290 can view and change the map, so keep port 19290 on a trusted LAN only. This package is not affiliated with or endorsed by the Scratch-Map project (ad3m3r5).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls. The server sends no telemetry, performs no update checks and fetches nothing from the internet: all maps are local SVG files and all JavaScript and CSS are served from this NAS. Data stays in the app data folder on this NAS as a single db.json file (visited places, the year you entered and an optional photo-album link you typed); the link is stored only and never fetched. With ENABLE_SHARE=false (the default in this package) no read-only share page is served. There is no login: anyone who can reach port 19290 can view and change the map, so keep port 19290 on a trusted LAN only. This package is not affiliated with or endorsed by the Scratch-Map project (ad3m3r5).

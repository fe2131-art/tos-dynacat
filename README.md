# dynacat for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dynacat 3.0.4,
packaged unmodified from the official upstream Docker image.
Official site: https://dynacat.artur.zone
Help / documentation: https://github.com/Panonim/dynacat/blob/3.0.4/docs/docs/configuration.md
Source repository: https://github.com/fe2131-art/tos-dynacat
Publisher: fe2131-art

## Package contents

The submitted package (`dynacat-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dynacat-fe2131art.lang`, `dynacat-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dynacat#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dynacat (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the packaged default configuration (one page with a clock and a calendar widget) contacts no third-party API and makes no server-side external calls. Widgets the user adds contact only the services they configure (for example RSS feeds, Reddit, Hacker News, weather or market data providers). Telemetry and automatic update check: none (verified by a full check of the upstream source tree at tag 3.0.4: Dynacat sends no usage statistics and performs no self-update check; the update check runs only when the dynacat update CLI subcommand is invoked). Dynawidgets fetch community templates only when the user adds one. No Docker socket is mounted, so the Docker containers widget stays disabled. No login by default; use only on a trusted LAN. This package is not affiliated with or endorsed by the Dynacat project.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the packaged default configuration (one page with a clock and a calendar widget) contacts no third-party API and makes no server-side external calls. Widgets the user adds contact only the services they configure (for example RSS feeds, Reddit, Hacker News, weather or market data providers). Telemetry and automatic update check: none (verified by a full check of the upstream source tree at tag 3.0.4: Dynacat sends no usage statistics and performs no self-update check; the update check runs only when the dynacat update CLI subcommand is invoked). Dynawidgets fetch community templates only when the user adds one. No Docker socket is mounted, so the Docker containers widget stays disabled. No login by default; use only on a trusted LAN. This package is not affiliated with or endorsed by the Dynacat project.

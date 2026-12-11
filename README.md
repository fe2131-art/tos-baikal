# baikal for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for baikal 0.10.1-apache-php8.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/sabre-io/Baikal
Help / documentation: https://github.com/sabre-io/Baikal
Publisher: fe2131-art

## Package contents

The submitted package (`baikal-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `baikal-fe2131art.lang`, `baikal-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: the server itself sends nothing out by default. There is no analytics or telemetry and the admin pages load no external assets. Your CalDAV and CardDAV client apps connect to this server to sync calendars and contacts. Calendar invitation e-mail is sent through the bundled msmtp only if an administrator configures an outgoing mail server; nothing is mailed by default. There is no default admin password: the first-start install wizard sets it and then disables itself, so complete it immediately. Plain HTTP, trusted LAN only, never expose it to the internet. Root-start exemption: the upstream entrypoint must start as root to chown the TOS data folders to www-data and Apache must bind container port 80 as root; the Apache worker processes then run as the unprivileged www-data user 33:33.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: the server itself sends nothing out by default. There is no analytics or telemetry and the admin pages load no external assets. Your CalDAV and CardDAV client apps connect to this server to sync calendars and contacts. Calendar invitation e-mail is sent through the bundled msmtp only if an administrator configures an outgoing mail server; nothing is mailed by default. There is no default admin password: the first-start install wizard sets it and then disables itself, so complete it immediately. Plain HTTP, trusted LAN only, never expose it to the internet.

## 2.8.0.3 (2026-12-07)
- Sync addon version with alexbelgium/hassio-addons (image: r.hassbus.com/alexbelgium/wger-{arch}, upstream version: 2.8.0.3)

## 2.8.0.2 (2026-11-27)
- Sync addon version with alexbelgium/hassio-addons (image: r.hassbus.com/alexbelgium/wger-{arch}, upstream version: 2.8.0.2)

## 2.8.0-dev.1.3 (2026-10-20)

- Fix the PowerSync SQLite import failing with `CommandError: Unknown model: admin.logentry`, which kept wger from starting. wger does not install Django's admin app, so the import no longer asks `dumpdata` to exclude its log table (#3134).
- README: correct when `/ps/` stays unrouted and when wger still starts. A wrong `wal_level` is detected only after wger is up, so `/ps/` then answers 502 rather than being unrouted (#3134).

## 2.8.0-dev.1.2 (2026-10-20)
- Sync addon version with alexbelgium/hassio-addons (image: ghcr.io/alexbelgium/wger-{arch}, upstream version: 2.8.0-dev.1.2)

## 2.8.0-dev.1 (2026-10-10)
- Sync addon version with alexbelgium/hassio-addons (image: ghcr.io/alexbelgium/wger-{arch}, upstream version: 2.8.0-dev.1)

## 2.8.0-dev.0 (2026-09-21)
- Sync addon version with alexbelgium/hassio-addons (image: ghcr.io/alexbelgium/wger-{arch}, upstream version: 2.8.0-dev.0)

## 2.6.4 (2026-09-09)
- Sync addon version with alexbelgium/hassio-addons (image: ghcr.io/alexbelgium/wger-{arch}, upstream version: 2.6.4)

## 2.6.3 (2026-08-17)
- Sync addon version with alexbelgium/hassio-addons (image: ghcr.io/alexbelgium/wger-{arch}, upstream version: 2.6.3)

## 2.6-dev-3 (2026-06-23)
- Sync addon version with alexbelgium/hassio-addons (image: ghcr.io/alexbelgium/wger-{arch}, upstream version: 2.6-dev-3)

## 2.6-dev (2026-04-23)
- Update to latest version from wger/server
## 2.5-dev-3 (2026-03-09)
- Fix startup script database path rewrite by scanning `/home` for matching `settings.py` files and patching all matches.

## 2.5-dev-2 (25-02-2026)
- Minor bugs fixed

## 2.5-dev (2026-01-21)
- Update to latest version from wger/server
- Added support for configuring extra environment variables via the `env_vars` add-on option alongside config.yaml. See https://github.com/alexbelgium/hassio-addons/wiki/Add-Environment-variables-to-your-Addon-2 for details.

## 2.4-11 (2025-09-19)
- Minor bugs fixed
## 2.4-10 (2025-09-19)
- Minor bugs fixed
## 2.4-9 (2025-09-01)
- Minor bugs fixed
## 2.4-6 (2025-09-01)
- Minor bugs fixed
## 2.4-4 (2025-09-01)
- Minor bugs fixed
## 2.4-3 (2025-09-01)
- Minor bugs fixed
## 2.4-2 (2025-07-15)

- Minor bugs fixed

## 2.4-dev (2025-04-12)

- Update to latest version from wger/server

## 2.3-dev (2023-12-09)

- Update to latest version from wger/server

## 2.2-dev-8 (2023-11-09)

- Minor bugs fixed

## 2.2-dev-6 (2023-08-03)

- Minor bugs fixed

## 2.2-dev-5 (2023-03-11)

- Bug updates
- Implement healthcheck

## 2.2-dev (2022-12-10)

- Update to latest version from wger/devel
- Allow custom env variables through config.yaml

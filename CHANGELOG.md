# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## nine_dev_site_build - 1.0.0-rc.2 (2026-12-23)

### Changed

- **Breaking:** `assets::Fingerprint`, `assets::FileAsset`, and `catalog::Registration` are
  `#[non_exhaustive]`. Struct literals and exhaustive patterns for these types no longer
  compile outside the crate; reading fields and constructing `Registration` variants still work.

### Fixed

- `repository` metadata now points at the 9dev-site-lib repository instead of Fulla.

## nine_dev_site_lib - 0.13.0 (2026-12-23)

### Added

- `nine_dev_site_lib::assets::icons::FORGEJO` for Forgejo links. Its artwork is
  CC BY-SA 4.0; see `crates/nine_dev_site_lib/THIRD_PARTY_NOTICES.md`.

### Changed

- The `telemetry` OTLP exporter uses rustls (aws-lc-rs) with the
  platform certificate verifier instead of native-tls, so the exporter no longer requires
  OpenSSL. Container images still need a CA certificate bundle.
- The crate's SPDX `license` now lists `CC-BY-4.0` (Font Awesome
  Patreon icon) and `CC-BY-SA-4.0` (Forgejo icon).
- The build dependency on `nine_dev_site_build` moves from 0.2 to 1.0.0-rc.1.

### Fixed

- `repository` metadata now points at the 9dev-site-lib repository instead of Fulla.

## nine_dev_site_build - 1.0.0-rc.1 (2026-11-27)

### Changed

- Internal cleanup and documentation only; the public API is unchanged from 0.2.4.

## nine_dev_site_lib - 0.12.1 (2026-11-25)

### Fixed

- The Catppuccin palette sets `color-scheme`: light for Latte, dark for the other
  flavors, so native form controls and scrollbars match.

## nine_dev_site_lib - 0.12.0 (2026-11-25)

### Added

- `server` feature: `server::run` owns the Tokio runtime, registers SIGINT/SIGTERM
  (Ctrl-C on Windows), and flushes telemetry after the site's server returns. It passes the signal as
  `Server.shutdown`; attach it with Axum's `with_graceful_shutdown` so requests drain
  before the flush.
- `startup::listen_addr` reads `HOST` (default `0.0.0.0`) and `PORT`.
- `RequestMetrics::instrument` installs the middleware and labels catalog aliases as `static`.

### Changed

- **Breaking:** `startup::port` defaults to 8080 instead of 3000. Set `PORT=3000` to keep
  the old port.

## nine_dev_site_lib - 0.11.0 (2026-11-24)

### Added

- `browser::security_headers` (`axum` feature): a same-origin CSP, `X-Frame-Options`,
  `X-Content-Type-Options`, and a default `Referrer-Policy`.

## nine_dev_site_lib - 0.10.1 (2026-11-24)

### Changed

- Fixed-lifetime (`MaxAge`) asset aliases send content ETags and honor conditional GET/HEAD.

## nine_dev_site_build - 0.2.4 (2026-11-24)

### Added

- `tailwind::write_font_faces` generates fingerprinted WOFF2 `@font-face` rules.

## nine_dev_site_lib - 0.10.0 (2026-11-24)

### Added

- `catalog::SiteCatalog` with stable aliases, and `serving::asset_router` to mount
  shared and site assets with their cache policies.

## nine_dev_site_build - 0.2.3 (2026-11-24)

### Added

- `catalog::write` generates a site's `SiteCatalog` from `File`, `Directory`,
  `Revalidate`, and `MaxAge` registrations.

## nine_dev_site_build - 0.2.2 (2026-11-21)

### Added

- crates.io metadata: description, keywords, categories, and repository.

## nine_dev_site_lib - 0.9.0 (2026-11-21)

### Added

- `nine_dev_site_lib::assets::icons::PATREON` for Patreon links.

## nine_dev_site_lib - 0.8.0 (2026-11-21)

### Added

- `nine_dev_site_lib::assets::icons::RSS` for RSS links.

## nine_dev_site_lib - 0.7.0 (2026-11-20)

### Added

- `nine_dev_site_lib::telemetry`: opt-in JSON logging, OTLP HTTP logs and metrics,
  and Axum request middleware. Includes a shared Grafana dashboard.

## nine_dev_site_lib - 0.6.0 (2026-11-20)

### Added

- opt-in `startup` helpers for local `.env` loading,
  optional environment settings, and HTTP port validation.

## nine_dev_site_lib - 0.5.1 (2026-11-20)

### Added

- `icon_link::IconLink` renders external links with a visible
  label or an accessible name for an icon-only link.

## nine_dev_site_build - 0.2.1 (2026-11-20)

### Added

- `tailwind::write_catppuccin_aliases` provides Tailwind v4
  utilities for all 26 colors in the shared runtime palette.

## nine_dev_site_lib - 0.5.0 (2026-11-20)

### Added

- Exact lookup for site-owned catalogs and opt-in `axum`
  responses for immutable files and stable files with ETag revalidation.

## nine_dev_site_build - 0.2.0 (2026-11-20)

### Added

- Standalone Tailwind compilation with write-only-if-changed CSS,
  and a deterministic directory walker returning source paths, hashes and URLs.

## nine_dev_site_lib - 0.4.0 (2026-11-20)

### Added

- Opt-in `htmx` feature: serve HTMX 4.0.0 at `assets::htmx::JS.url` through `assets::lookup`.

## nine_dev_site_lib - 0.3.0 (2026-11-20)

### Added

- `nine_dev_site_lib::assets::theme::PALETTE`: a fingerprinted stylesheet with all four Catppuccin flavors.

## nine_dev_site_lib - 0.2.0 (2026-11-20)

### Added

- Compact, keyboard-accessible theme switcher with a fingerprinted script and stylesheet.
- `nine_dev_site_lib::assets::icons`: 20 brand and interface SVG symbols,
  including Discord and GitHub, served through the existing asset lookup.

## nine_dev_site_lib - 0.1.0 (2026-11-20)

### Added

- Runtime access to four embedded theme icons, their fingerprinted URLs, and
  artwork notices in `nine_dev_site_lib`.

## nine_dev_site_build - 0.1.1 (2026-11-20)

### Added

- Crate license

## nine_dev_site_build - 0.1.0 (2026-11-19)

### Added

- Build-time asset fingerprinting with `nine_dev_site_build::assets::fingerprint`.

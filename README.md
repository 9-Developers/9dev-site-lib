# 9 Developers Site Framework

[![Discord][badge-discord]][link-discord]
[![License][badge-bsd-3]][link-bsd-3]
[![Build][badge-workflow-build]][link-workflow-build]
[![Security][badge-workflow-security]][link-workflow-security]
[![Release][badge-releases]][link-releases]

A Cargo workspace for Rust websites. Use [`nine_dev_site_lib`](crates/nine_dev_site_lib/)
to serve shared icons, Catppuccin colors, a theme switcher, and optional HTMX.
Use [`nine_dev_site_build`](crates/nine_dev_site_build/) to fingerprint a site's
own assets at build time.

## Loading server configuration

Enable the `startup` feature of `nine_dev_site_lib` (0.12 or later). Load
`./.env` from synchronous `main`, before starting Tokio or other threads:

```rust
use nine_dev_site_lib::startup;

fn main() -> std::io::Result<()> {
    startup::load_local_dotenv()?;
    let address = startup::listen_addr()?;
    println!("Configured listen address: {address}");
    Ok(())
}
```

A missing file is fine; parent directories are never searched. Exported
variables take precedence. `HOST` accepts an IPv4 or unbracketed IPv6 address
and defaults to `0.0.0.0`. `PORT` accepts `1`–`65535` and defaults to `8080`.
To retain the pre-0.12 default, set `PORT=3000`. Invalid values fail startup.

## HTTP telemetry for Grafana Cloud

Use `nine_dev_site_lib = { version = "0.13", features = ["server"] }` to
run an Axum server with graceful shutdown, JSON logs, and optional OTLP export.
Load the environment and dispatch any CLI commands before starting the server:

```rust
use nine_dev_site_lib::{server, telemetry::Telemetry};

let telemetry = Telemetry::init(
    "example.org", env!("CARGO_PKG_VERSION"), &[env!("CARGO_CRATE_NAME")],
)?;
server::run(telemetry, async move |server| -> std::io::Result<()> {
    let app = server.requests.instrument(app, &CATALOG);
    let listener = tokio::net::TcpListener::bind(server.address).await?;
    axum::serve(listener, app).with_graceful_shutdown(server.shutdown).await
})?;
```

Here `app` is the completed router and `CATALOG` is the site's
[asset catalog](#registering-site-assets-and-mounting-their-routes).
On Unix, SIGINT or SIGTERM drains HTTP requests before telemetry is flushed.
If you supply your own runtime, the standalone `telemetry` feature still
provides `Telemetry::init`, request middleware, and `Telemetry::shutdown`.
The service logs to stdout without Grafana credentials. See the
[Grafana setup guide and shared dashboard](observability/README.md) for remote export.

## Browser response headers

With `nine_dev_site_lib` 0.11 and its `axum` feature, apply the policy after
mounting your routes, assets, and fallback:

```rust
use axum::middleware::map_response;
use nine_dev_site_lib::browser::security_headers;

let app = app.layer(map_response(security_headers));
```

The policy restricts resources and form submissions to the same origin, blocks
objects, base URLs and framing, and disables MIME sniffing. `Referrer-Policy`
defaults to `strict-origin-when-cross-origin`; a route can set `same-origin`,
for example. Routes retain control of caching and ETags.

## Using the shared icons

Add `nine_dev_site_lib` to the site's `[dependencies]`. Use `assets::icons` for
brand and interface icons and `assets::theme` for Latte, Frappé, Macchiato, and
Mocha. To link to an external site, build an `IconLink` with a site-owned URL,
an icon, and a nonempty label:

```rust
use nine_dev_site_lib::{assets::icons, icon_link::IconLink};

let source = IconLink::new("https://github.com/9-Developers", &icons::GITHUB, "9 Developers on GitHub")?;
let chat = IconLink::new("https://discord.gg/KTgshSbEUU", &icons::DISCORD, "Join the Discord community")?.icon_only();
```

Render `{{ source|safe }}` for a visible label, or `{{ chat|safe }}`
for an icon whose link is named by `aria-label`. Both open in a new tab. The
component escapes the label and hides the decorative SVG from assistive
technology. Style `.nd-icon-link` in your site CSS if needed.

The [asset router](#registering-site-assets-and-mounting-their-routes) serves
these URLs automatically. If you write your own `/static/` handler, pass the
full request path to `assets::lookup`. For example, in Axum:

```rust
use axum::{http::header, response::IntoResponse};
use nine_dev_site_lib::assets;

if let Some(icon) = assets::lookup(uri.path()) {
    return ([
        (header::CONTENT_TYPE, icon.content_type),
        (header::CACHE_CONTROL, "public, max-age=31536000, immutable"),
    ], icon.bytes).into_response();
}
// Continue with the site's own asset lookup.
```

Use `assets::icons::FORGEJO` for a Forgejo instance (its artwork is CC BY-SA 4.0;
see the notices), `assets::icons::GIT_BRANCH` for a generic repository link,
`assets::icons::RSS` for a feed, and `assets::icons::PATREON` for a Patreon link. Include
`nine_dev_site_lib::THIRD_PARTY_NOTICES` on the site's
licenses page; brand marks remain subject to their owners' usage guidelines.

## Catppuccin palette

Link the palette before your site's stylesheet and serve it through `assets::lookup`:

```html
<link
  rel="stylesheet"
  href="{{ nine_dev_site_lib::assets::theme::PALETTE.url }}"
/>
```

Use `var(--ctp-base)` for a background, `var(--ctp-text)` for text, or any of
the 26 `--ctp-*` colors. Set `data-theme` on `<html>` to `latte`, `frappe`,
`macchiato`, or `mocha`. A missing or unrecognized theme defaults to Mocha.
Native form controls and scrollbars use a light color scheme for Latte and a
dark one for the other flavors. The palette works without JavaScript or Tailwind.

## Compact theme switcher

Place `{{ nine_dev_site_lib::switcher::ThemeSwitcher::default()|safe }}` in
your Askama header. The component escapes its labels before returning HTML.
To customize one, pass a `ThemeSwitcher { latte: "Yulia (Light)", ..Default::default() }`
instead. In the page head, load the script synchronously before stylesheets:

```html
<script src="{{ nine_dev_site_lib::switcher::JS.url }}"></script>
<link rel="stylesheet" href="{{ nine_dev_site_lib::switcher::CSS.url }}" />
```

Serve both through `assets::lookup`, just like icons. The switcher sets
`html[data-theme]` for the shared palette or your own stylesheet. System follows
the OS and explicit choices persist under `localStorage.theme`. Set
`--nd-theme-surface` and `--nd-theme-text` to your panel colors if desired.

## Serving HTMX

To serve HTMX 4.0.0 from your own site, enable the `htmx` feature:

```toml
[dependencies]
nine_dev_site_lib = { version = "0.13", features = ["htmx"] }
```

Reference the script's fingerprinted URL in your Askama template:

```html
<script src="{{ nine_dev_site_lib::assets::htmx::JS.url }}"></script>
```

The same `/static/` handler that calls `assets::lookup` serves the script.
Set any `htmx-config` options in your template before the script tag.

## Fingerprinting static assets

Declare `nine_dev_site_build` under `[build-dependencies]` in the site's
`Cargo.toml`. This keeps the fingerprinting code out of the server binary.
In `build.rs`, after compiling CSS or preparing other assets, pass the logical
path and the exact bytes to be embedded:

```rust
use nine_dev_site_build::assets::fingerprint;

let asset = fingerprint("images/icons/latte.svg", b"abc");
assert_eq!(asset.hash, "ba7816bf8f01cfea");
assert_eq!(asset.url, "/static/images/icons/latte.ba7816bf8f01cfea.svg");
```

Use the returned URL as-is in the site's asset table. For an SVG symbol,
append `#icon` in the template. The site chooses which files to embed, which
routes use immutable URLs, and which stable routes use the hash as an ETag.

## Building a directory of assets

With `nine_dev_site_build = "0.2"` as a build dependency and the standalone
`tailwindcss` CLI on `PATH`, a site's `build.rs` can compile CSS and then
fingerprint everything under its public root:

```rust
use nine_dev_site_build::{assets, tailwind};
use std::path::{Path, PathBuf};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    for path in ["src/style", "templates", "public"] {
        println!("cargo:rerun-if-changed={path}");
    }
    let scratch = PathBuf::from(std::env::var("OUT_DIR")?).join("main.css");
    tailwind::compile(Path::new("src/style/main.css"), Path::new("public/main.css"), &scratch)?;
    for file in assets::walk(Path::new("public"))? {
        println!("cargo:rustc-env=ASSET_URL_{}={}", file.source, file.fingerprint.url);
    }
    Ok(())
}
```

`walk` returns entries in source-path order, including nested directories.
Use `file.fingerprint.hash` when generating an image index or an ETag.
`catalog::Catalog` in `nine_dev_site_lib` resolves site-defined entries by
source filename for templates or by exact encoded URL for requests.

Enable the runtime crate's optional `axum` feature to construct responses:
use `serving::response(bytes, mime, serving::IMMUTABLE)` for a fingerprinted
URL, or `serving::revalidate(bytes, mime, hash, &headers)` in a stable URL's
GET/HEAD handler. A matching `If-None-Match` returns `304 Not Modified`.

### Registering site assets and mounting their routes

Use `nine_dev_site_build` 0.2.3 or later with `nine_dev_site_lib` 0.10 and
its `axum` feature. In `build.rs`, after producing the final CSS, declare the
files, directories, and stable URLs your site publishes:

```rust
use nine_dev_site_build::catalog::{self, Registration::*};
use std::path::{Path, PathBuf};

println!("cargo:rerun-if-changed=public");
let out = PathBuf::from(std::env::var("OUT_DIR")?);
catalog::write(Path::new("public"), &out.join("public_assets.rs"), &[
    File("main.css"),
    Directory("images"),
    Revalidate("site.webmanifest", "/site.webmanifest"),
    MaxAge(".well-known/security.txt", "/.well-known/security.txt", 3600),
])?;
```

`File` and `Directory` produce immutable `/static/` URLs. `Directory` skips
hidden descendants. `Revalidate` serves an exact URL with a content ETag;
`MaxAge` also sends a content ETag, with the specified lifetime in seconds.
Both aliases honor `If-None-Match` on GET and HEAD. To publish both a
fingerprinted URL and an alias, register the source both ways. Use unescaped
filenames and alias paths; the build crate encodes the resulting URLs.

For self-hosted WOFF2 fonts, register the font sources with `File` or
`Directory` and generate a stylesheet before calling `tailwind::compile`:

```rust
use nine_dev_site_build::tailwind::{FontFace, write_font_faces};

write_font_faces(Path::new("public"), Path::new("src/style/fonts.generated.css"), &[
    FontFace { family: "Mulish", source: "fonts/mulish-normal.woff2",
               style: "normal", weight: "200 900" },
])?;
```

Import `./fonts.generated.css` from your Tailwind entrypoint. Its URLs change
with the font bytes; fingerprint the compiled stylesheet last.

In the server, supply a function that returns the embedded bytes for a source
name. For example, using `include_dir`:

```rust
use include_dir::{Dir, include_dir};
use nine_dev_site_lib::{catalog::SiteCatalog, serving};

static PUBLIC: Dir<'static> = include_dir!("$CARGO_MANIFEST_DIR/public");
static CATALOG: SiteCatalog = include!(concat!(env!("OUT_DIR"), "/public_assets.rs"));

fn asset_routes<S: Clone + Send + Sync + 'static>() -> axum::Router<S> {
    serving::asset_router(&CATALOG, |source| PUBLIC.get_file(source).map(|f| f.contents()))
}
```

When migrating from an existing `GET /static/{*path}` handler, register the
site assets it serves. `File` and `Directory` publish fingerprinted URLs:
update links such as `/static/main.css` to use the URL from
`CATALOG.by_source("main.css")`. To keep an existing URL outside `/static/`,
register it with `Revalidate` or `MaxAge`. Aliases cannot use `/static` or
paths under `/static/`.

Before merging, remove the old static handler and any existing GET/HEAD
handlers for registered aliases, such as `/site.webmanifest` in the example.
The asset router handles those routes; overlapping handlers make Axum panic.

Call `.merge(asset_routes())` on the site's router before `.with_state(...)`.
Shared assets are served first under `/static/`; other page requests keep
the site's fallback. If a source has both a fingerprinted URL and a stable
alias, `by_source` prefers the fingerprinted entry.

### Catppuccin utilities in Tailwind v4

With `nine_dev_site_build` 0.2.1 or later, add this before `tailwind::compile`
in `build.rs`:

```rust
tailwind::write_catppuccin_aliases(Path::new("src/style/catppuccin.aliases.css"))?;
```

Ignore that generated file in Git. In `src/style/main.css`, import it after
Tailwind and point class discovery at your site's templates:

```css
@import "tailwindcss" source(none);
@import "./catppuccin.aliases.css";
@source "../../templates";
```

This makes utilities like `bg-ctp-base` and `text-ctp-blue` available in
templates and in `@apply`. Add other `@source` directories if they contain
utility classes. Load the [palette](#catppuccin-palette) before your compiled
CSS so these colors follow the selected flavor.

[badge-discord]: https://img.shields.io/discord/452233740408717313?color=b4befe&label=discord&labelColor=1e1e2e&logo=discord&style=flat
[link-discord]: https://discord.gg/KTgshSbEUU
[badge-bsd-3]: https://img.shields.io/badge/License-BSD_3--Clause-89b4fa?labelColor=1e1e2e&logo=bsd&logoColor=white&style=flat
[link-bsd-3]: https://opensource.org/license/bsd-3-clause
[badge-workflow-build]: https://git.9dev.tech/9-Developers/9dev-site-lib/badges/workflows/build.yml/badge.svg?branch=main&event=push&label=Build&labelColor=1e1e2e&style=flat&logo=forgejo&logoColor=white
[link-workflow-build]: https://git.9dev.tech/9-Developers/9dev-site-lib/actions?workflow=build.yml
[badge-workflow-security]: https://git.9dev.tech/9-Developers/9dev-site-lib/badges/workflows/security.yml/badge.svg?branch=main&event=push&label=Security&labelColor=1e1e2e&style=flat&logo=trivy&logoColor=white
[link-workflow-security]: https://git.9dev.tech/9-Developers/9dev-site-lib/actions?workflow=security.yml
[badge-releases]: https://git.9dev.tech/9-Developers/9dev-site-lib/badges/release.svg?color=cba6f7&labelColor=1e1e2e&style=flat&logo=codeberg&logoColor=white
[link-releases]: https://git.9dev.tech/9-Developers/9dev-site-lib/releases

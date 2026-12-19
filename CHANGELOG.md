# Changelog

## 1.4.2 — 2026-12-20

### Security

- **PHP 8.5.12 → 8.5.14 in the backend.** Two PHP security rounds landed since
  `8.5.12`: `8.5.13` (19 Nov 2026) fixes CVE-2026-129289 (PHP-FPM request
  smuggling, potential unauthenticated RCE, CVSS 9.2), and `8.5.14` (17 Dec
  2026) fixes 15 CVEs (5 critical) — including a use-after-free in the **Apache
  module (mod_php)**, which is the relevant one here because the backend runs on
  `php:8.5-apache`. The module rebuilds the Hashtopolis v1.0.1 backend from the
  upstream Dockerfile on `php:8.5.14-apache` and publishes it as
  `ghcr.io/tebbiworld/hashtopolis-backend:1.0.1-php8.5.14`. Data, database and
  settings are unchanged.

## 1.4.1 — 2026-11-11

### Security

- **MySQL 8.4.11 → 8.4.13.** Oracle's October 2026 Critical Patch Update
  lists MySQL Server `8.0.0-8.0.49` and `8.4.0-8.4.12` as affected, so the
  pinned `8.4.11` was vulnerable (31 CVEs of high severity reported for the
  bundled database in BSI advisory WID-SEC-2026-1199). `8.4.13` is the patched
  release on the same 8.4 LTS line. The data directory is upgraded in place on
  the first start and the accounts keep `mysql_native_password`; no setting
  changes. Data, database contents and settings are unchanged.

## 1.4.0 — 2026-10-21

### Security

- **PHP 8.5.12 in the backend** (CVE-2026-109618, CVE-2026-109619: unauthenticated remote code execution in PHP, CVSS 9.2). The official `hashtopolis/backend` v1.0.1 image runs PHP 8.5.10 and has not been rebuilt. The module now builds the backend from the upstream Dockerfile of Hashtopolis v1.0.1 on `php:8.5.12-apache` and publishes it as `ghcr.io/tebbiworld/hashtopolis-backend:1.0.1-php8.5.12`. Data, database and settings are unchanged.
- PHP hardening settings for the backend: `session.upload_progress.enabled` and `fatal_error_backtraces` are off (configuration mitigation named by the CVE-2026-109619 advisory; Hashtopolis uses neither).

### Changed

- The frontend is pinned by release tag (`v1.0.1`, same image as before) instead of digest; the automatic release follows Hashtopolis release tags and PHP 8.5 patch releases.

## 1.3.0 — 2026-10-18

### Changed

- **MySQL 8.4 LTS** instead of 8.0, which reached its end of life in April 2026. The update upgrades the data directory in place on the first start; the accounts keep their authentication plugin. The automatic release now also follows MySQL 8.4 patch releases (never a new major version).

### Added

- **Mail through the cluster smarthost.** E-mail notifications and password-reset mails (PHP `mail()` with the image's ssmtp) had no relay and were lost; the module now writes the ssmtp configuration from the cluster smarthost and follows its changes.
- **Allowed client networks** (`ip_allowlist`) for the route of this node.
- README: authorized use (shown before the installation, `terms_url`), connecting agents, mail, database.

### Security

- **The initial admin password is no longer part of `get-configuration`** (task results are kept in Redis). The settings page shows it only on request (new action `get-admin-password`).

## 1.2.2 — 2026-10-18

### Fixed

- **Module logo in the Software Center.** The UI shipped no `logo.png`, so installed instances showed the NS8 default logo; it now carries the official Hashtopolis logo (as in the catalog).

## 1.2.1 — 2026-09-25

### Fixed

- **Empty Agents, Tasks, Hashlists and Binaries pages with HTTP 400 "Invalid pagination cursor".** A table position that an older web UI stored in the browser is sent as `page[after]=0`, which the backend rejects. The data was never affected. The module's nginx now drops this cursor (a valid cursor is always base64, so `0` never is), and the first page is shown.

## 1.2.0 — 2026-09-19

Alignment with the NethServer module conventions (NethServer/agents skills).

### Changed

- **Secrets moved out of the module environment.** The MySQL passwords and the initial admin password are now kept in `state/passwords.env` (mode 0600) instead of `state/environment`, which NS8 mirrors to Redis in plain text. Existing installations are migrated on update; the values do not change. The secrets are no longer passed on the podman command line or embedded in the container health check.
- **Module backup now contains the data.** New `etc/state-include.conf`: the backup holds a consistent MySQL dump written by `module-dump-state`, the secrets file and the `hashtopolis-data` volume (files, hashlists, agent binaries). Before, only the module environment was saved.
- **Working restore.** New `restore-module` steps rebuild the database from the dump and re-apply every setting.
- MySQL pinned to `8.0.46` instead of the rolling `8.0` tag.
- Service restarts list every unit of the pod explicitly; update hooks log to stderr.

### Added

- Robot Framework tests (install, update from the previous release, backup and restore) run on real NS8 nodes through `stephdl/ns8-ci-actions`.

### Platform integration

- **Clone and move.** New `clone-module` step (a link to the restore step): a cloned or moved instance gets its route and settings back instead of coming up unconfigured. The settings are read from the source instance, including those a new instance starts with a default for.
- `org.nethserver.volumes`: the bulk-data volume(s) `hashtopolis-data` can be placed on an additional disk when the module is installed.
- Release notes are linked from the software centre (`relnotes_url`).

## 1.1.1 — 2026-09-14

### Changed

- Runtime images pinned by digest to the Hashtopolis `latest` builds of 2026-09-09 (backend `f8ea58f6…`, frontend `5749f8d6…`); upstream does not tag releases any more. Every installation now runs the same build; newer upstream builds arrive as module updates (automatic every ~6 weeks).

All notable changes to this module are documented here. Releases before 1.1.0
are described in the GitHub release notes and the git history.

## 1.1.0

### Changed

- **The module now creates a single Traefik route** (host rule, no path rules).
  Up to 1.0.1 it created seven routes: a frontend catch-all plus one
  higher-priority route per backend path. Dividing the request paths is an
  internal matter of this module and does not belong in the cluster reverse
  proxy. All three containers now share one pod and the frontend's nginx, which
  receives its configuration from the module, serves the Angular application and
  proxies the backend paths to Apache inside the pod.
- Only one TCP port is published per instance (`tcp-ports-demand` 2 → 1).
  Existing instances keep their second, now unused, port until they are removed.

### Fixed

- **Agents could not download 7zr and the hashcat binaries.** The module never
  created a route for `/static/`, which `DownloadBinaryAction` uses for the 7zr
  and uftpd binaries, so the request ended up at the frontend catch-all and the
  single page application answered instead of the file. With the internal proxy
  all backend paths are reachable, `/static/` included.
- **Download URLs were built with http.** `Util::buildServerUrl()` derives the
  scheme from `$_SERVER['HTTPS']`, which is always unset behind a
  TLS-terminating reverse proxy, so agents were sent to `http://…/static/7zr.bin`.
  Setting `HTTPS` via Apache alone does not help: `SERVER_PORT` stays 80 and
  cannot be overridden, which makes the function return `https://:80`. The
  module now writes the public base URL into the supported `baseHost`
  configuration item, which short-circuits the auto-detection. This also fixes
  the absolute links in v2 API answers.

### Added

- Optional **Public URL** setting. Empty means "derive from the host name and
  the Traefik settings of this node"; set it when a gateway node terminates TLS
  for this instance.
- The Settings page shows the v1 agent registration URL
  (`<base URL>/api/server.php`) next to the v2 API URL. Previously it showed the
  v2 URL for both.

### Migration

- On update, obsolete per-path routes (`<instance>-api`, `-binaries`, `-agents`,
  `-getfile`, `-gethashlist`, `-getfound`) are deleted automatically and the
  published port is carried over into the new `HTTP_PORT` variable.
- Routes that were added by hand in the cluster's Traefik user interface (for
  example a `/static` exception on a gateway node) are invisible to the module
  and have to be removed manually.

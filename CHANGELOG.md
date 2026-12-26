# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [2.1.39] - 2026-12-26

### Changed

- **`amir20/dozzle:v11.6.6` moved to `amir20/dozzle:v11.6.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.38] - 2026-12-25

### Changed

- **`amir20/dozzle:v11.6.5` moved to `amir20/dozzle:v11.6.6`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.37] - 2026-12-23

### Changed

- **`amir20/dozzle:v11.6.4` moved to `amir20/dozzle:v11.6.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.36] - 2026-12-20

### Changed

- **`amir20/dozzle:v11.6.3` moved to `amir20/dozzle:v11.6.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.35] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.34] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.33] - 2026-12-16

### Changed

- **`amir20/dozzle:v11.5.0` moved to `amir20/dozzle:v11.6.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.32] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.31] - 2026-12-08

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.30] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.1.29] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.28] - 2026-11-21

### Changed

- **`amir20/dozzle:v11.4.3` moved to `amir20/dozzle:v11.5.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.27] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.26] - 2026-11-14

### Changed

- **`amir20/dozzle:v11.4.2` moved to `amir20/dozzle:v11.4.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.25] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.1.24] - 2026-11-09

### Changed

- **`amir20/dozzle:v11.4.1` moved to `amir20/dozzle:v11.4.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.23] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.22] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.21] - 2026-11-06

### Changed

- **`amir20/dozzle:v11.4.0` moved to `amir20/dozzle:v11.4.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.20] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.19] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.18] - 2026-10-30

### Changed

- **`amir20/dozzle:v11.3.5` moved to `amir20/dozzle:v11.4.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.17] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.16] - 2026-10-25

### Changed

- **`amir20/dozzle:v11.3.4` moved to `amir20/dozzle:v11.3.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.15] - 2026-10-23

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.14] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.13] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.12] - 2026-10-20

### Changed

- **`amir20/dozzle:v11.3.3` moved to `amir20/dozzle:v11.3.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.11] - 2026-10-20

### Changed

- **`amir20/dozzle:v11.3.2` moved to `amir20/dozzle:v11.3.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.10] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.9] - 2026-10-14

### Changed

- **`amir20/dozzle:v11.3.1` moved to `amir20/dozzle:v11.3.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **`.env.example` names the versions the compose file pins**: `DOZZLE_IMAGE_VERSION` from v11.0.1 to v11.3.1. The commented-out examples had fallen behind the pins, so uncommenting one would have downgraded the service. The fleet's conformance check reported it.

## [2.1.8] - 2026-10-11

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Changed

- **`amir20/dozzle:v11.3.0` moved to `amir20/dozzle:v11.3.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.7] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.6] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.5] - 2026-10-06

### Changed

- **`amir20/dozzle:v11.2.0` moved to `amir20/dozzle:v11.3.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [2.1.4] - 2026-10-04

### Changed

- **`amir20/dozzle:v11.1.3` moved to `amir20/dozzle:v11.2.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.3] - 2026-09-30

### Changed

- **`amir20/dozzle:v11.1.2` moved to `amir20/dozzle:v11.1.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.2] - 2026-09-28

### Changed

- **`amir20/dozzle:v11.1.1` moved to `amir20/dozzle:v11.1.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.1] - 2026-09-28

### Security

- **The HTTPS entry point's read timeout is no longer zero.** `DOZZLE_STREAM_TIMEOUT` and
  the fleet-wide `TRAEFIK_READ_TIMEOUT` defaulted to `0s`, which tells
  Traefik to wait for a request body for ever. A request that carries a
  `Content-Length` and sends no body then holds its connection until the
  connections run out, the shape of CVE-2024-28869, which Traefik closed in
  2.11.2 by giving that timeout a default. The comment justified the zero
  with the length of the responses this stack serves; a long response is
  the write timeout's business, and that stays `0s`. The default is now
  `60s`. A log tail is a long response, not a long request, so Traefik's own 60 seconds is enough here.

## [2.1.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `DOZZLE_STREAM_TIMEOUT`, `DOZZLE_IDLE_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [2.0.6] - 2026-09-23

### Fixed

- **CI had never run the restore script.** The test restored with its own
  copy of the commands. The script read `DATA_PATH` and `DATA_BACKUPS_PATH`
  from the shell that ran it rather than from `.env` or the stack, so a path
  set in `.env` was not the one it listed or cleared, and it cleared with
  `rm -rf dir/*`, which leaves every dotfile of the newer state in place. It
  now takes every path and name from the running backups container, accepts
  the backup file name as an argument, starts the application again whatever
  happens, and CI runs it: a file written before a backup and deleted after it
  must be back once that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [2.0.5] - 2026-09-21

### Changed

- **`amir20/dozzle:v11.1.0` moved to `amir20/dozzle:v11.1.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.4] - 2026-09-19

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:365499d9dccb…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:365499d9dccb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.2] - 2026-09-15

### Changed

- **`amir20/dozzle:v11.0.1` moved to `amir20/dozzle:v11.1.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.1] - 2026-09-13

### Changed

- **Dozzle v11.0.1**, a patch on the v11 line, and the version line put back in
  order.

  Two releases were cut for this repository within the hour: v2.0.0 here for
  Dozzle v11, and v1.0.2 by fleet triage for v11.0.1 on top of it. Triage took
  the next version from the latest GitHub *release* rather than the highest
  *tag*, and v2.0.0 had a tag without a release page, so it was invisible. The
  newer content ended up carrying the lower version, and `update.sh`, which
  sorts tags, would have offered a deployed host v2.0.0 and then called it
  current. This release puts the highest tag back on the newest content.
  `[1.0.2]` below is left where it is: it was published and somebody may hold
  it.

### Fixed

- **The hash-generation command printed by `init-auth` still named v11.0.0**
  while the pin had moved to v11.0.1. A refusal that tells somebody to run a
  command against a version they are not deploying is a refusal that wastes
  their evening. Both places that name the version now move with the pin.

## [2.0.0] - 2026-09-13

### Changed

- **Dozzle v11.** A major upstream release: the interface is redesigned, GitHub
  and OIDC sign-in are added, and the session token changed.

  **Everyone is signed out once after this upgrade.** That is the whole of the
  user-visible disruption, and it is why this is a major here rather than a
  minor. Nobody loses access; they log in again.

  The authentication contract this template depends on is unchanged, and that
  was checked rather than assumed: `users.yml` is still the access allowlist,
  password login still works, and `docker run amir20/dozzle:v11.0.0 generate`
  still produces the same file, now with two additional optional fields
  (`github` and `roles`) that an existing file does not need. The
  `DOZZLE_ADMIN_USERNAME` and `DOZZLE_ADMIN_PASSWORD_HASH` path is untouched.

  The new sign-in providers are opt-in and this template configures none of
  them, so a deployment that says nothing about GitHub or OIDC behaves exactly
  as it did.

## [1.0.2] - 2026-09-13

### Changed

- **`amir20/dozzle:v11.0.0` moved to `amir20/dozzle:v11.0.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.1] - 2026-09-11

### Fixed

- **The socket proxy is watched and scanned like every other pinned image.** It
  was added as a fourth image and then left out of both the daily freshness
  check and the Trivy matrix. A pin nobody watches goes stale in silence, and
  this is the one container in the stack holding the Docker socket — the last
  image that should be scanned by nobody.

  Found by the fleet conformance rule that asserts every digest-pinned image
  has a freshness job behind it. The gap was invisible from inside this
  repository, where every build was green.

## [1.0.0] - 2026-09-10

First release. A production deployment of Dozzle behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Dozzle v10.10 behind Traefik with Let's Encrypt TLS.** Four images pinned by
  `tag@sha256:<digest>` in the compose `x-images` block: the application, a
  Docker socket proxy, Traefik, and a plain alpine used by both the init
  container and the backups sidecar.
- **The stack refuses to start without authentication.** Dozzle's own default is
  `DOZZLE_AUTH_PROVIDER=none`, which means an unauthenticated reader of every
  log line on the host: connection strings, tokens printed at startup, the
  bodies of failed requests. Most compose files in circulation leave it there
  and publish the result. The init container either builds `users.yml` from a
  hash in `.env` or stops the deploy with the exact command to generate one,
  before anything is listening. CI asserts on every run that an anonymous
  visitor is redirected to a login page and that the generated credentials are
  accepted by the token endpoint.
- **Dozzle never gets the Docker socket.** Its own security page says a
  container with that socket has root on the host unless restricted, and `:ro`
  on the mount is cosmetic — the API is root-equivalent whichever way the file
  is mounted. A socket proxy holds it instead and forwards only the endpoints
  Dozzle needs, with `POST` denied. Measured and asserted every run:
  `GET /containers/json` answers 200, `POST /containers/<id>/restart` answers
  403, log streaming works, and the Dozzle container has no socket among its
  mounts.
- **Container actions as an opt-in override file.** Restart and stop buttons
  need Dozzle's setting *and* the proxy's `POST` permission, so both live in
  `container-actions.override.yml` — setting one without the other silently
  does nothing, which is a worse outcome than either choice made deliberately.
- **No override path for `DOZZLE_ENABLE_SHELL`, on purpose.** A restart button
  is a restart button; a browser shell inside the container holding your
  database credentials is arbitrary command execution on your host.
- **CI generates the password hash with the command the README gives you.**
  Not a shortcut: running the documented instruction is how it stays true. If
  upstream changes the generator's flags or its output, the build is what
  notices rather than somebody following a stale README.
- **A backup loop that reads its own archive back before naming it a backup**,
  an end-to-end suite that requires `users.yml` in the archive by name, a
  restore script, `update.sh`, `cap_drop: ALL` on every service, resource
  limits and reservations, and OpenSSF Scorecard.

### Notes

- **The Dozzle image is distroless**: no shell, no `wget`, no package manager,
  only the `/dozzle` binary. The init container therefore runs a plain alpine
  — writing four lines of YAML does not need Dozzle — and CI asks the backups
  sidecar about the proxy rather than asking Dozzle, which cannot be asked.
  The first draft used the Dozzle image for the init container and failed with
  `stat /bin/sh: no such file or directory`.
- **A literal `$$` inside an unquoted heredoc is the shell's PID.** The CI
  step that writes the test `.env` substitutes the bcrypt hash into the script
  with `${{ … }}`, so bash saw the text `$$2a$$11$$…` — doubled for Compose —
  inside a heredoc that has to stay unquoted because other variables in it must
  expand. Every `$$` became the process id, and Dozzle refused the password
  against a user file that looked entirely plausible. The credential lines are
  appended with `printf '%s'` from an environment variable now, and the step
  asserts the written value still starts with a doubled bcrypt prefix.
- **`/info` has to be on the proxy's allow-list, and leaving it off fails
  quietly.** Without it Dozzle reports the host as `available: false` with no
  CPU count, no memory figure and no daemon version — while the very next log
  line still says "Connected to Docker". The first version of this template
  shipped that way and nothing in CI noticed, because every assertion was about
  what the proxy answered rather than about what Dozzle made of it. There is
  one about that now.
- **Dozzle's container tags carry the leading `v`** (`v10.10.0`), unlike most
  of this fleet. The freshness check compares the git tag as it comes rather
  than stripping it.
- **Traefik's idle timeout is an hour here, not 180 seconds.** A live log tail
  is a response that never ends, and the default would close it during any
  quiet stretch.
- **There is no Buffering middleware, deliberately.** Traefik streams bodies
  unless one is attached; attaching it is what turns buffering on, and `0` on
  its limits means *no size ceiling*, not *off*. For a log tail that means
  seeing nothing, ever. Measured against a response that takes four seconds to
  produce: 0.03s to the first byte without it, 4.15s with it.

[Unreleased]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.39...HEAD
[2.1.39]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.38...v2.1.39
[2.1.38]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.37...v2.1.38
[2.1.37]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.36...v2.1.37
[2.1.36]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.35...v2.1.36
[2.1.35]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.34...v2.1.35
[2.1.34]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.33...v2.1.34
[2.1.33]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.32...v2.1.33
[2.1.32]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.31...v2.1.32
[2.1.31]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.30...v2.1.31
[2.1.30]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.29...v2.1.30
[2.1.29]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.28...v2.1.29
[2.1.28]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.27...v2.1.28
[2.1.27]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.26...v2.1.27
[2.1.26]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.25...v2.1.26
[2.1.25]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.24...v2.1.25
[2.1.24]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.23...v2.1.24
[2.1.23]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.22...v2.1.23
[2.1.22]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.21...v2.1.22
[2.1.21]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.20...v2.1.21
[2.1.20]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.19...v2.1.20
[2.1.19]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.18...v2.1.19
[2.1.18]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.17...v2.1.18
[2.1.17]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.16...v2.1.17
[2.1.16]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.15...v2.1.16
[2.1.15]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.14...v2.1.15
[2.1.14]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.13...v2.1.14
[2.1.13]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.12...v2.1.13
[2.1.12]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.11...v2.1.12
[2.1.11]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.10...v2.1.11
[2.1.10]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.9...v2.1.10
[2.1.9]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.8...v2.1.9
[2.1.8]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.7...v2.1.8
[2.1.7]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.6...v2.1.7
[2.1.6]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.5...v2.1.6
[2.1.5]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.4...v2.1.5
[2.1.4]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.0.6...v2.1.0
[2.0.5]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/releases/tag/v2.0.1
[2.0.0]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/releases/tag/v2.0.0
[1.0.1]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/releases/tag/v1.0.1
[1.0.0]: https://github.com/heyvaldemar/dozzle-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0

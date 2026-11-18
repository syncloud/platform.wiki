# Syncloud App Porting Guide

This guide describes how to package a third-party application as a Syncloud app today. It reflects the current (2026) patterns — older apps in the repository may still follow earlier conventions; **do not mirror them blindly**.

---

## Background

Syncloud ships a [modified Snapd](https://github.com/syncloud/snapd) on each device. Relative to upstream snapd:

- No confinement / apparmor / seccomp restrictions — apps run with full system access
- Syncloud store support built in
- Additional systemd parameters

Because there's no confinement, apps **do not** declare `confinement:`, `plugs:`, or `slots:` in `snap.yaml`. Older apps in the repo still carry these — they are no-ops on Syncloud snapd and should be dropped when porting anew.

---

## Reference apps (2026)

Follow these, in this priority order, when porting a new app. Each one illustrates a specific pattern.

One app per pattern — go to that one, not to a survey of the repo.

| App | What to crib |
|---|---|
| [`owncast`](https://github.com/syncloud/owncast) | Canonical modern shape: `meta/snap.yaml`, Go CLI + hooks in `cli/`, Unix-socket nginx, statically-built vendored upstream |
| [`paperless`](https://github.com/syncloud/paperless) | OIDC auth registration via `platformClient.RegisterOIDCClient(...)` |
| [`redirect`](https://github.com/syncloud/redirect) | Vue 3 + Element Plus + Vite frontend stack |
| [`mattermost`](https://github.com/syncloud/mattermost) | Current CI reference: every step an extracted script, Playwright e2e + upgrade chain, apt/download retry helpers |
| [`bitwarden`](https://github.com/syncloud/bitwarden) | CI matrix covering both `bookworm` and `buster` |

Older apps (`openvpn` is the clearest example) are fine for *upstream-integration* reference but their packaging patterns (Python hooks, HTML templates) are outdated.

---

## App directory structure

Mirror [`owncast`](https://github.com/syncloud/owncast/tree/4e5bf32875a10c1afdfc35d02adef4cdde9e46f5):

```
<app>/
├── meta/snap.yaml             # snap metadata (+ meta/gui/icon.png)
├── package.sh                 # builds the .snap via mksquashfs
├── build.sh                   # top-level build orchestrator (optional)
├── .drone.jsonnet             # CI pipeline
├── cli/                       # Go: snap hooks (separate binaries) + the app CLI
│   ├── build.sh               # builds each cmd/ below into meta/hooks/ or bin/
│   ├── cmd/install/main.go    # → build/snap/meta/hooks/install
│   ├── cmd/configure/main.go  # → build/snap/meta/hooks/configure
│   ├── cmd/pre-refresh/main.go
│   ├── cmd/post-refresh/main.go
│   ├── cmd/cli/main.go        # → build/snap/bin/cli (Cobra: storage-change, access-change, backup/restore)
│   └── installer/             # Install, Configure, Upgrade, UpdateConfigs, OIDC register
├── backend/                   # Go HTTP backend (if app has custom business logic; many apps just wrap upstream)
│   ├── main.go                # listens on unix:/var/snap/<app>/current/backend.sock
│   └── build.sh               # CGO_ENABLED=0 go build ...
├── web/                       # Vue 3 + Element Plus + Vite + TypeScript SPA (if app has custom UI)
│   ├── package.json
│   ├── vite.config.js
│   ├── playwright.config.js
│   ├── src/
│   └── e2e/                   # Playwright specs
├── bin/                       # service.<app>.sh launcher scripts
├── config/                    # templated at install time: nginx.conf, app.conf, etc.
├── <upstream>/                # upstream binary vendoring: build.sh, version pin
├── nginx/                     # nginx build scripts (static build)
└── test/ or integration/      # pytest integration tests + Playwright UI tests
```

---

## What to include in an app

Everything the app needs to run, with **zero dependency on the host OS beyond the kernel ABI**. Bundle databases, web servers, runtimes, libraries. Guarantees:

- Apps keep working across distro upgrades
- Apps can be updated independently of the host

---

## Language & build conventions

### Go
- **`CGO_ENABLED=0` by default** — fully static, no libc dependency, trivial cross-compile.
- For C dependencies in vendored upstreams: build with `-ldflags "-linkmode external -extldflags -static"` (see [`owncast/backend/build.sh`](https://github.com/syncloud/owncast/blob/fdb4bdd62d257621cbc46f0f317f9db70b3c71d9/backend/build.sh)).
- SQLite driver: **`modernc.org/sqlite`** (pure Go) — `mattn/go-sqlite3` requires cgo and breaks the `CGO_ENABLED=0` story.

#### One type per file, and don't let the installer swell

A type's methods all live in the file named after it — `Installer` in `installer.go`,
`Executor` in `executor.go`. Do not scatter methods of one type across
`http.go`, `yaml.go`, `snapconfig.go` and so on: the reader should find every
method on a type in one place, and a grep for the receiver should not need to
cross files.

When that file starts growing, the fix is a new *type*, not a new file for the
same one. `Installer` is the usual victim — hooks accumulate config file
writing, `snapctl` calls and upstream-config surgery until the lifecycle is
buried in low-level detail. Give that work its own type, with its own file, and
inject it:

```go
type Installer struct {
	ha   *Ha
	otbr *Otbr
	...
}

func New(logger *zap.Logger) *Installer {
	snap := NewSnap()
	return &Installer{
		ha:   NewHa(appDir, haConfigDir, logger),
		otbr: NewOtbr(dataDir, snap),
		...
	}
}
```

The hooks then read as orchestration — `i.otbr.ApplyConfig()`,
`i.ha.EnsureHttpStore()` — and each collaborator is testable on its own with a
temp dir, instead of every test needing a whole `Installer`.

### CLI framework
- [cobra](https://github.com/spf13/cobra) — all sibling apps use it.

### Platform library
- `github.com/syncloud/golib/platform` for platform interaction (app URLs, OIDC registration, storage init).
- `github.com/syncloud/golib/config` for config-template generation.
- `github.com/syncloud/golib/linux` for user creation, chown, etc.

### Upstream binary vendoring
- Prefer copying pre-built static binaries from official Docker images over rebuilding from source.
- If building from source, pin the upstream version in `build.sh` (`VERSION=...`) and re-build deterministically.

#### Don't add new dependencies on `syncloud/3rdparty`

[`syncloud/3rdparty`](https://github.com/syncloud/3rdparty) is a repo of prebuilt
tarballs (nginx, php, postgresql, openldap, …) published as GitHub release assets.
**It is being decommissioned — no new consumers.** Every tarball there is a binary we
build ourselves, for a distro and arch set we then have to maintain by hand, with no
provenance and no upstream security updates.

Take the runtime out of the official image instead. The nginx step runs *in*
`nginx:<version>` and copies the tree out, and `nginx/bin/nginx.sh` launches it
through the bundled loader — see [`jellyfin/nginx/`](https://github.com/syncloud/jellyfin/tree/master/nginx)
(alpine) or [`bitwarden/nginx/`](https://github.com/syncloud/bitwarden/tree/master/nginx)
(debian). The two layouts differ, so match the launcher to the image:

```sh
# alpine: single musl loader, libs in usr/lib
${DIR}/lib/ld-*.so* --library-path ${DIR}/usr/lib ${DIR}/usr/sbin/nginx "$@"

# debian: glibc loader, libs under the multiarch triplet dirs
LIBS=$(echo ${DIR}/lib/*-linux-gnu* ${DIR}/usr/lib/*-linux-gnu* | tr ' ' ':')
LOADER=$(ls ${DIR}/lib/*-linux-gnu*/ld-linux*.so* ${DIR}/lib/ld-linux*.so* 2>/dev/null | head -1)
exec "${LOADER}" --library-path "${LIBS}" ${DIR}/usr/sbin/nginx "$@"
```

Don't glob the loader as `ld-*.so`. That only matched while images shipped
`ld-2.xx.so`; current images (trixie, so `nginx:1.30` and `node:24-trixie`)
only have `ld-linux-x86-64.so.2` / `ld-linux-aarch64.so.1`, and the step dies
with `lib/*-linux*/ld-*.so: No such file or directory`. They are also merged-usr
— `/lib` and `/bin` are symlinks into `/usr` — so `cp -a /lib` copies a symlink
that resolves only once `/usr` is copied next to it. Copy `/usr` too.

`mime.types` and friends move with the layout — from the 3rdparty tarball's `conf/`
to the image's `etc/nginx/`. Update `include {{ .AppDir }}/nginx/…` accordingly.

**When porting an old app, this is the easy thing to miss:** the 3rdparty fetch is
already in `download.sh` and it still works, so it survives the rewrite untouched.
Grep for `3rdparty` before you call a port finished. As of the syncthing port the
only remaining consumers are `nextcloud` (php, and others) and `platform` itself
(openldap, btrfs).

### Non-Go runtimes (Node, Python, …)

Not every app is a static Go binary. For an interpreted / dynamically-linked
upstream (e.g. the Node server in [`actual-budget`](https://github.com/syncloud/actual-budget)):

- **Bundle the whole runtime, not just the entry binary.** Copy the runtime
  *plus its shared libraries and the dynamic loader* out of the upstream image
  (`cp -r /usr /lib`), and launch through the bundled loader exactly like
  `nginx/bin/nginx.sh` does (`ld-linux.so --library-path <bundled-libs> <binary>`).
  The snap then depends only on the kernel ABI and runs unchanged on **bookworm
  and buster** — and on **arm/v7**, where the platform image lacks libs the binary
  needs (e.g. `libatomic`).
- Don't run the binary directly against the host loader/libc: the upstream image's
  glibc is usually newer than the target's, so you get `GLIBC_… not found`.
  Invoking the *bundled* loader sidesteps that.
- Native addons (`*.node`, etc.) ride along inside the copied tree, so there's no
  per-arch rebuild — build each arch from that arch's upstream image.
- **`process.execPath` is the loader, not the runtime.** Started as
  `ld-linux.so … node app.js`, Node reports `/proc/self/exe` — the loader — as
  its own executable, so anything that re-spawns `process.execPath` runs the
  loader with no program and fails. The `tsx` CLI does exactly that, and so does
  `prisma db seed` (it runs `tsx prisma/seed.ts`). Load such tools in-process
  instead: `node.sh --import tsx prisma/seed.ts`. Call a CLI's JS entry through
  the launcher (`node.sh node_modules/prisma/build/index.js migrate deploy`),
  never its `node_modules/.bin` shim, which needs `node` on `PATH`.
- **When building a pnpm upstream from source, reinstall production deps; don't
  prune.** `pnpm prune --prod` left every devDependency in place, and an upstream
  `supportedArchitectures` that lists `darwin` pulls macOS binaries too. After
  `pnpm build`, `rm -rf node_modules` and
  `pnpm install --frozen-lockfile --prod --os linux --cpu <x64|arm64> --libc glibc`.
  pnpm's layout is strict, so a transitive native module (`better-sqlite3` under
  a Prisma adapter) is not `require`-able from the app root.
- **Keep the per-distro binary test trivial.** `<upstream>/test.sh` proves the
  bundled runtime starts on that distro (`node.sh --version`) and nothing more.
  Loading native modules, running migrations or starting the server belongs in
  the pytest device test against the installed snap, where it is plain Python
  and runs the real launcher. Resolve a transitive module from
  `node_modules/.pnpm/<pkg>@*/node_modules/<pkg>` and pass the path as an
  argument (`node.sh -e require\(process.argv[1]\) <path>`) so no JS quoting
  has to survive the `run_ssh` wrapper. See
  [`wishlist/test/test.py`](https://github.com/syncloud/wishlist/blob/master/test/test.py)
  (`test_native_module_loads`).

### Code comments
Default to **zero comments** in source — Go, Vue, TypeScript, shell, jsonnet. Well-named identifiers carry intent; rationale goes in commit messages and PR descriptions, which survive refactors and don't need synchronizing with the code they describe.

Exceptions worth keeping:
- Hidden invariants or upstream constraints (`// S2 must not equal S1+56 — AmneziaWG requirement`).
- Bug workarounds with a linkable root cause.
- Non-obvious "why this weird thing" — ideally one short line.

If removing a comment wouldn't confuse a future reader, remove it. No "// rewritten", "// added for ticket #…", or "// Mirror of ../other/…" breadcrumbs — those belong in `git log`.

---

## `snap.yaml` — modern minimal shape

**It lives at `meta/snap.yaml`.** Every app keeps it there, and the `store-publisher` `snap` command reads `meta/snap.yaml` by default — so the `publish` step fails with `open meta/snap.yaml: no such file or directory` if you put it at the repo root. (An earlier version of this guide wrongly said "repo root". If you do keep it at the root for some reason, you must pass `-y snap.yaml` to the publish command.) `package.sh` then copies `meta/` (snap.yaml + gui) into the built snap, appending `version:`/`architectures:` to `build/snap/meta/snap.yaml`.

```yaml
name: <app>
summary: <Short Title>
description: <Longer description>
grade: stable

apps:
  backend:
    command: bin/service.backend.sh
    daemon: simple
    restart-condition: always
    start-timeout: 600s
    restart-delay: 10s
  nginx:
    command: bin/service.nginx.sh
    daemon: simple
    restart-condition: always
    start-timeout: 600s
    restart-delay: 10s
  cli:
    command: bin/cli
  storage-change:
    command: bin/cli storage-change
  access-change:
    command: bin/cli access-change
  backup-pre-stop:
    command: bin/cli backup-pre-stop
  restore-pre-start:
    command: bin/cli restore-pre-start
  restore-post-start:
    command: bin/cli restore-post-start
```

Note the absence of `confinement:`, `plugs:`, `slots:`, `meta:` nesting. These are no-ops on Syncloud snapd.

**Every long-running daemon must set `restart-delay: 10s`** alongside `restart-condition: always` — without it, a crashing service will be restarted in a tight loop that spams logs and masks the underlying failure. 10 seconds is the repo convention.

**App icon:** ship the official upstream logo as `meta/gui/icon.png`, a **128×128 PNG** (the repo convention — snapd auto-detects it, no `snap.yaml` reference needed). Make sure `package.sh` copies `meta/gui` into the snap.

---

## Logging — stdout/stderr or syslog, never files

**Do not write to log files.** Every daemon should log to stdout/stderr (preferred) or syslog, so systemd captures output into the journal. Users then get a single, uniform way to read logs across all apps:

```
snap logs <app>
journalctl -u snap.<app>.<daemon>
```

Platform-side tooling (the support-log bundle, the dashboard's log view) reads from the journal — app-private log files are invisible to it.

Rules of thumb when porting:
- Go backends: write to `os.Stdout` / `os.Stderr`. Don't add a file-rotation library.
- Upstream binaries that default to a logfile: pass a flag or config option to redirect to stdout (`--log-file=-`, `ErrorLog stderr`, `log_destination = stderr`, etc.). If the upstream can only log to a file, point it at `/dev/stderr`.
- nginx and php-fpm: **use syslog, not `/dev/stdout`|`/dev/stderr`.** As a snap systemd service the process's stdout/stderr are journald pipes, not character devices, so `access_log /dev/stdout;` / php-fpm `error_log = /dev/stderr` fail to *open the path* with `ENXIO` ("No such device or address") and crash-loop the daemon (`status=1/FAILURE`, php-fpm `status=78/CONFIG`). Instead:
  - nginx: `error_log syslog:server=unix:/dev/log warn;` and `access_log syslog:server=unix:/dev/log;` (mirror [`owncast/config/nginx.conf`](https://github.com/syncloud/owncast/blob/master/config/nginx.conf)). nginx's `-e stderr` launcher flag is fine — nginx special-cases the literal `stderr`, unlike the `/dev/stdout` *path*.
  - php-fpm: `error_log = syslog` + `syslog.ident = <app>.php-fpm` in the `[global]` block, and `catch_workers_output = yes` so worker output reaches the journal too (mirror the wordpress app).
- If stdout is genuinely impossible, use syslog (`logger`, Go `log/syslog`, upstream's syslog sink) — systemd-journald ingests syslog too. This is the norm for bundled nginx/php-fpm, not just a fallback.
- No `logrotate` configs, no `/var/snap/<app>/common/log/*.log`, no bespoke log directories.

Why: log files inside the snap fill up the data partition silently, bypass `journalctl` retention policy, and make support triage harder.

---

## Internal communication — Unix sockets only

External network exposure goes through the platform's reverse proxy. Internally the app uses Unix sockets, not localhost TCP. Standard paths:

| Component                  | Path                                       |
|----------------------------|--------------------------------------------|
| platform → app (via nginx) | `/var/snap/<app>/common/web.socket`        |
| nginx → backend            | `/var/snap/<app>/current/backend.sock`     |
| nginx → upstream (if any)  | `/var/snap/<app>/current/<upstream>.sock`  |

nginx config pattern (mirror [`owncast/config/nginx.conf`](https://github.com/syncloud/owncast/blob/b28d4e4da932f6b46d5f583e9c4bd204434b1317/config/nginx.conf)):
```nginx
upstream backend {
    server unix:/var/snap/<app>/current/backend.sock;
}

server {
    listen unix:/var/snap/<app>/common/web.socket;
    location /api/ { proxy_pass http://backend; }
    location /    { root /snap/<app>/current/web/dist; try_files $uri /index.html; }
}
```

**No HTTPS on the app itself** — the platform reverse proxy terminates TLS using Syncloud platform certs.

Some upstreams that look TCP-only still accept a socket path — e.g. Node's
`server.listen(path)` binds a Unix socket when the configured "port" is a
filesystem path (actual-budget sets `"port": "…/actual.sock"`). Check before
settling for a localhost TCP port.

### External ports

If the app needs an external port (e.g. VPN UDP port, mail SMTP/IMAP), that's the only port the app binds on a real network interface. Prefer **dynamic allocation** at install time (random high port, persisted) rather than hard-coded defaults, because other apps may have already taken a specific port. Surface the chosen port to the user in the app's UI so they can forward it on their router — **port forwarding is a user concern today; there is no platform-side auto-forwarding.**

---

## Installer (Go + Cobra)

Mirror [`owncast/cli/`](https://github.com/syncloud/owncast/tree/master/cli).

### Snap hooks are separate binaries, not CLI subcommands

This trips people up. Snapd runs hooks **by filename** out of `meta/hooks/` inside the
snap — it does not call your CLI with an argument. So the four lifecycle hooks are each
their own `main` package, built to `build/snap/meta/hooks/<hook>`, while the *runtime*
subcommands live in one Cobra binary at `bin/cli`:

```sh
# cli/build.sh
HOOKS_OUT=${DIR}/../build/snap/meta/hooks
BIN_OUT=${DIR}/../build/snap/bin
mkdir -p ${HOOKS_OUT} ${BIN_OUT}

CGO_ENABLED=0 go build -o ${HOOKS_OUT}/install      ./cmd/install
CGO_ENABLED=0 go build -o ${HOOKS_OUT}/configure    ./cmd/configure
CGO_ENABLED=0 go build -o ${HOOKS_OUT}/pre-refresh  ./cmd/pre-refresh
CGO_ENABLED=0 go build -o ${HOOKS_OUT}/post-refresh ./cmd/post-refresh
CGO_ENABLED=0 go build -o ${BIN_OUT}/cli            ./cmd/cli
```

Each `cmd/<hook>/main.go` stays a few lines — construct the installer and call the one
method. All the logic belongs in `cli/installer/`, shared by both the hooks and `bin/cli`.

The split follows who invokes what:

| Invoked by | Where it lives | Declared in `snap.yaml`? |
|---|---|---|
| snapd lifecycle (`install`, `configure`, `pre-refresh`, `post-refresh`) | `meta/hooks/<name>` binary | no — snapd finds it by path |
| platform (`storage-change`, `access-change`, `backup-pre-stop`, `restore-pre-start`, `restore-post-start`) | `bin/cli <subcommand>` | yes — one `apps:` entry each |

Installer responsibilities:

1. **Install hook** — initialize DB, lay out directories under `/var/snap/<app>/{current,common}/`.
2. **Configure hook** — runs on every install/refresh:
   - Create app user via `linux.CreateUser(App)`.
   - `platformClient.InitStorage(App, App)`.
   - `platformClient.GetAppDomainName(App)`, `GetAppUrl(App)`.
   - Generate config files from templates via `config.Generate(...)`.
   - Register as OIDC client with the platform (see Auth section).
   - Fix permissions.
3. **Storage-change hook** — re-create storage dirs, chown.
4. **Access-change hook** — regenerate configs that depend on domain/URL.
5. **Pre-refresh / post-refresh** — DB backup and restore.
6. **Backup-pre-stop / restore-pre-start / restore-post-start** — data backup/restore hooks.

### Services start before `configure` — on install and on refresh

snapd starts the snap's services **before** it runs the `configure` hook, on
first install as well as on refresh (snapd 671, checked on a device:
`snap.<app>.*.service` start, then `snap.<app>.hook.configure` a moment later).
Only the `install` hook is guaranteed to run before the services exist. Two
consequences:

**Create the app user in the `install` hook.** Every `snap.yaml` daemon runs as
`user: <app>`, and systemd resolves that user when it spawns the service. If the
user is only created in `configure`, the first start fails with
`status=217/USER` ("Failed to determine user credentials"). `restart-delay: 10s`
brings it back once `configure` has run, so it looks like a slow start: every
CI check polls with retries and passes. `wishlist` shipped that way through ten
green builds; its `install` hook now calls `linux.CreateUser(App)`.

**Make anything that reads `configure` output wait for it — nginx included.**
`service.nginx.sh` reads `$SNAP_DATA/config/nginx.conf`, which `configure`
renders, so on first install it dies with `open() ".../config/nginx.conf"
failed` and is restarted. Older apps' nginx launchers do not wait and very
likely carry this hidden restart. On refresh the
service starts on the config inherited from the old revision. That bites hardest
with OIDC: `RegisterOIDCClient` rotates the client secret on every call and
restarts Authelia. The app comes up with the old secret, `configure` replaces it
a second later, and every sign-in after the upgrade fails with
`The provided client secret did not match the registered client secret`, while
the app still answers 200. So:

- `configure` writes `$SNAP_DATA/version` (copied from `$SNAP/version`) as its
  last step;
- `post-refresh` deletes it, because the stamp inherited from the old revision
  would otherwise satisfy the wait whenever the build number did not change;
- the service launcher starts with `${SNAP}/bin/wait-for-configure.sh`, which
  loops until `$SNAP/version` and `$SNAP_DATA/version` match.

**Assert that services started cleanly.** Because systemd hides a crash behind
`Restart=`, check it directly in the device test after install, reinstall and
upgrade:

```python
restarts = device.run_ssh('systemctl show -p NRestarts --value snap.<app>.<daemon>.service')
assert restarts.strip() == '0'
```

`NRestarts` counts only automatic restarts, so a deliberate restart from
`access-change` does not trip it. See
[`wishlist/test/settle.py`](https://github.com/syncloud/wishlist/blob/master/test/settle.py),
[`wishlist/bin/wait-for-configure.sh`](https://github.com/syncloud/wishlist/blob/master/bin/wait-for-configure.sh)
and `cli/installer/installer.go` (`Install`, `Configure`, `PostRefresh`).

---

## Auth — OIDC via the platform (Authelia)

Current recommendation is OIDC. The platform runs Authelia and exposes a full OpenID Connect provider.

### Installer side — one-liner per configure

```go
password, err := i.platformClient.RegisterOIDCClient(
    App,                                 // app name, e.g. "amneziawg"
    []string{"/auth/callback"},          // redirect URIs on the app's domain
    true,                                // require PKCE
    "client_secret_basic",               // token endpoint auth method
)
// Persist `password` (the client_secret) where the backend can read it.
```

**The token endpoint auth method must be the one the upstream's OIDC library
sends.** Authelia enforces the registered method exactly, and a mismatch only
shows up at the code exchange, after a successful Authelia login: the app's
callback fails with `invalid_client` and Authelia logs "the request was
determined to be using 'token_endpoint_auth_method' method 'client_secret_post',
however the OAuth 2.0 client registration does not allow this method". Node's
`openid-client` v6 defaults to `client_secret_post`
([`wishlist`](https://github.com/syncloud/wishlist/blob/master/cli/installer/installer.go));
Go's `golang.org/x/oauth2` auto-detects and works with `client_secret_basic`.
Check the library's default before copying the snippet above.

**The second parameter is a slice.** It took a single string until golib
[`RegisterOIDCClient takes a slice of redirect URIs`](https://github.com/syncloud/golib) —
pass one element unless the upstream genuinely needs several callback URLs.

Working reference: [`paperless/cli/installer/installer.go`](https://github.com/syncloud/paperless/blob/master/cli/installer/installer.go).

Authelia puts `profile`, `email` and `groups` claims in the id_token for registered
clients, so an upstream that maps users by email or authorizes by group works without
extra scope configuration on your side.

### Backend side

- OIDC discovery against `${authUrl}/.well-known/openid-configuration` (where `authUrl = platformClient.GetAppUrl("auth")`).
- Standard auth-code + PKCE flow using `golang.org/x/oauth2` + `github.com/coreos/go-oidc/v3`.
- On callback: validate ID token → mint signed session cookie → redirect to SPA.
- Middleware verifies session cookie on `/api/*`.

#### Discovery must never be fatal, and must not depend on DNS

Two rules, both learned from shipping an app that 502'd for users the moment it
auto-refreshed.

**1. Never exit on a failed discovery.** A backend that returns an error from
`main` when discovery fails gets restarted by systemd forever, nginx has no
upstream, and *the entire app* serves 502 — not just sign-in. Retry in the
background and serve regardless:

```go
oidc.InitWithRetry(ctx, 30*time.Second)   // never blocks startup
// Login/Callback return 503 until ready; do not dereference a nil provider.
```

Sessions already issued keep working through an outage, because they are
validated from the cookie HMAC alone and never touch Authelia. Render any
config the app's other daemons wait on *before* touching auth, so a failure
here cannot stop the app's real work.

**2. Reach Authelia over the local socket, not the public hostname.** Plenty of
devices cannot resolve their own subdomains — the router is the resolver and
knows nothing about `auth.<device>.syncloud.it` (see [NAT-Loopback](NAT-Loopback)
and [DNS-override](DNS-override)). The device is then perfectly healthy from
outside while every server-side call to Authelia fails:

```
lookup auth.<device>.syncloud.it on 192.168.10.1:53: no such host
```

`platformClient.GetAuthLocalSocket()` returns
`/var/snap/platform/current/authelia.socket`, which the platform's nginx serves
the whole Authelia app on. Dial that instead, keeping the public host in the
URL so issuer validation still matches:

```go
// route only the auth host over the socket; everything else unchanged
viaSocket := r.Clone(r.Context())
viaSocket.URL.Scheme = "http"
viaSocket.Host = authHost
viaSocket.Header.Set("X-Forwarded-Proto", "https")
viaSocket.Header.Set("X-Forwarded-Host", authHost)
```

**The forwarded headers are not optional.** Authelia derives its issuer from
them, and over the bare socket it advertises

```json
{"issuer":"http://localhost","jwks_uri":"http://localhost/jwks.json"}
```

which `go-oidc` rejects against the public issuer, so discovery fails just as
surely as a DNS error. With the headers set it returns the real
`https://auth.<device>.syncloud.it`. Try the socket first and fall back to the
network at the *provider* level, not per request — a per-request fallback only
catches dial errors and cannot recover from a valid response carrying the wrong
issuer.

**Test it.** Once discovery is non-fatal a broken OIDC is invisible: the crash
loop that used to make it obvious is gone, and the app happily serves an SPA
nobody can log into. Assert it in the device test:

```python
def test_auth_login_redirects_to_authelia(app_domain):
    r = requests.get('https://{0}/auth/login'.format(app_domain),
                     verify=False, allow_redirects=False)
    assert r.status_code == 302, r.text      # 503 means discovery never succeeded
    assert 'auth.' in r.headers.get('Location', '')
```

### Wrapping an upstream that already speaks OIDC

If the upstream has its own OpenID Connect support (paperless, for one),
don't reimplement the flow — register the client and hand the upstream its config:

- `configure` still calls `RegisterOIDCClient(App, []string{"<upstream-callback-path>"}, …)`,
  then writes `issuer` / `client_id` / `client_secret` / redirect into the
  upstream's own config (templated via `config.Generate`).
- **Authelia implements RFC 9207** (`authorization_response_iss_parameter_supported`),
  so strict OIDC clients *require* the `iss` response parameter; an upstream that
  doesn't forward it fails the token exchange (`iss missing from the response`). If
  you can't patch the upstream, use its non-strict / `oauth2` token-exchange path
  (actual-budget sets `authMethod: oauth2`).

### Trusting the platform CA (server → Authelia)

The platform terminates TLS with its own CA. Runtimes that **don't read the OS
trust store** (Node, Python `requests`, …) won't trust it even after
`update-ca-certificates` — point them at the platform CA explicitly in the service
script:

- Node: `export NODE_EXTRA_CA_CERTS=/var/snap/platform/current/syncloud.ca.crt`
- Python `requests`: `export REQUESTS_CA_BUNDLE=/var/snap/platform/current/syncloud.ca.crt`

That file exists on real devices too (the platform signs its certs with it), so
it's the correct permanent setting, not a CI-only workaround.

**Go is not exempt, despite reading the OS trust store.** The trap is that the
platform CA is never *installed into* that store, so a `CGO_ENABLED=0` binary
fails with

```
x509: certificate signed by unknown authority
```

on the first HTTPS call to any platform service. Build a client that trusts it
alongside the system roots and use that client everywhere:

```go
pool, _ := x509.SystemCertPool()
if pool == nil { pool = x509.NewCertPool() }
pem, err := os.ReadFile("/var/snap/platform/current/syncloud.ca.crt")
if err != nil { return nil, err }          // be loud; a silent fallback to
if !pool.AppendCertsFromPEM(pem) { … }     // system roots just fails later
client := &http.Client{Transport: &http.Transport{
    TLSClientConfig: &tls.Config{RootCAs: pool},
}}
```

For go-oidc/oauth2, pass it through the context (`oidc.ClientContext`) so
discovery, the token exchange, JWKS *and* userinfo all use it — not just the
first call. Routing auth traffic over the local socket (above) sidesteps this
for Authelia specifically, but any other platform HTTPS endpoint still needs
the CA.

### Fallback: LDAP

The platform also exposes LDAP (port, DN per `platformClient`). Older apps that have native LDAP support upstream (nextcloud, gitea, etc.) use this instead of OIDC. Choose OIDC for new apps when you're implementing auth in your own Go backend; choose LDAP when the upstream app already has LDAP support.

### Historical: forward-auth cookies

The old openvpn app uses Authelia forward-auth with a shared session cookie. Do not use this pattern for new apps — OIDC is cleaner and gives the app its own session lifecycle.

---

## Frontend — Vue 3 + Element Plus + Vite + TypeScript

The platform itself ([`platform/web/platform/`](https://github.com/syncloud/platform/tree/1b258b288ec9477aea238954dfaa7f7b80b2bd5a/web/platform)), redirect ([`redirect/web/`](https://github.com/syncloud/redirect/tree/5af442658848f3aaa0636797321fa7e465f6d54b/web)), and future apps all share this stack. Matching it gives you:

- Visual consistency with the Syncloud dashboard
- A `vite.config.js` to crib from (including Element Plus auto-import)
- Pinia for state, Vue Router, auto-imported components

Scaffold:
```bash
npm create vite@latest web -- --template vue-ts
cd web
npm install element-plus pinia vue-router
npm install -D unplugin-auto-import unplugin-vue-components
```

Keep SPA output in `web/dist/` and have nginx serve it statically from `/snap/<app>/current/web/dist/`.

---

## Prefer the upstream's read-only override mechanism

Before seeding any config file into `$SNAP_DATA`, find out whether the upstream
will take the same setting from somewhere it can never write back to. Settings
**we** impose are ours, and ours belong in the read-only snap — not in the app's
mutable state where the app is free to rewrite them.

Preference order, best first:

1. **Command-line flags** on the service command in `bin/service.<app>.sh`.
2. **Environment variables** exported by that launcher.
3. **A vendor/system config file the upstream layers underneath the user's**, if it ships one.
4. **A file seeded into `$SNAP_DATA`** — last resort, and then never regenerate it (next section).

The first three live in `/snap/<app>/current`, which is a read-only squashfs. They
cannot drift, cannot be edited away, need no migration, and are reapplied by
definition on every refresh because they *are* the launch command.

Why it matters more than it looks: a value we persist into `$SNAP_DATA` is a value
the upstream may rewrite whenever the user saves anything else in the same file, so
ours drifts for reasons unrelated to us. And the persisted copy outlives the version
that wrote it — an upstream schema change can leave a file the new version refuses
to load, at which point we own a migration for a file we never wanted to own.

Jellyfin is the worked example, and it has both kinds. Its **startup** configuration
is layered, with the precedence spelled out in `Jellyfin.Server/Program.cs`:

```
in-memory defaults
  → logging.default.json
  → logging.json
  → JELLYFIN_ environment variables
  → command line
```

Later wins, so `--ffmpeg` and `JELLYFIN_kestrel__socketPath` in `bin/service.server.sh`
are authoritative and unreachable from the UI. That is the mechanism to reach for.
The keys it covers are a fixed list in `MediaBrowser.Controller/Extensions/ConfigurationExtensions.cs`
(`ffmpeg`, `kestrel:socket*`, `PublishedServerUrl`, `hostwebclient`, `FFmpeg:*`,
`sqlite:cacheSize`, `DetectNetworkChange`, `DefaultRedirectPath`) — check it before
assuming a setting is out of reach.

Its **server** configuration is a different system with no such layer.
`BaseConfigurationManager.GetConfigurationFile()` resolves a key to exactly one path,
`<configdir>/<key>.xml`, which the web UI writes straight back on save. There is no
vendor file underneath `system.xml`, `network.xml` or `encoding.xml`.

What that cost, concretely, on the 10.11 → 12 upgrade: Jellyfin 10.11 writes
`<EncoderPreset xsi:nil="true" />` into its own `encoding.xml`; in 12 that field
became a non-nullable enum, so the file fails to deserialize. `LoadConfiguration`
catches the error, logs it, and returns `Activator.CreateInstance(configurationType)`
— a defaults object — which the server then saves back over the user's file. Every
device silently lost its transcoding settings, and the fix had to be a migration shim
in `post-refresh` stripping the element before the server starts. A flag would have
had none of that failure surface.

So for each setting you need, read the upstream's own configuration precedence in its
source and find where it will accept the value. Seed only what has nowhere else to live.

---

## Config the upstream owns — never regenerate it on refresh

`UpdateConfigs()` regenerating everything under `config/` on every `post-refresh`
is the common shape (see [`owncast`](https://github.com/syncloud/owncast/blob/master/cli/installer/installer.go)),
and it is only safe because nothing but the installer ever writes those files.

Plenty of upstreams **rewrite their own config file at runtime** — Syncthing stores
its device keys, API key, GUI credentials and the user's entire folder list in the
same `config.xml` we seed at install time. Regenerating that on refresh silently
destroys the device's identity and every folder the user configured. The app comes
back up, serves HTTP 200, and looks fine.

Split the two kinds of file so the mistake is impossible rather than merely avoided:

```
config/           # ours: nginx.conf, *.env — regenerated on install and refresh
config-default/   # upstream's: seeded only when the file does not exist yet
```

```go
func (i *Installer) InitHome() error {
	configFile := path.Join(i.homeDir, "config.xml")
	if _, err := os.Stat(configFile); err == nil {
		return nil
	}
	return config.Generate(path.Join(i.appDir, "config-default"), i.configDir, i.variables())
}
```

Two directories beats a conditional inside one loop: a new template lands in
whichever directory the author picks, and the naming makes the choice obvious.

Note `config.Generate` preserves the *subdirectory* under the input root, so
`config-default/<app>/config.xml` with output `.../current/config` lands at
`.../current/config/<app>/config.xml`. Point the output at the config dir, not at
the app's home dir, or you get a level of nesting the app will not find. Worth a
unit test — it is invisible until a device fails to start.

---

## Database

SQLite is the default for app-local state. Path: `/var/snap/<app>/current/database.db` or `/var/snap/<app>/common/db/data.db`. Use `modernc.org/sqlite` (pure Go) to keep `CGO_ENABLED=0`.

Apps that need more (Postgres, MySQL) vendor the database engine inside the snap. See [`paperless/cli/installer/database.go`](https://github.com/syncloud/paperless/blob/49c8554a69701cc95774b94aa1606f226d3c947b/cli/installer/database.go) (Postgres).

---

## License

License the packaging repo **GPL-3.0**, like the rest of the Syncloud app repos (and usually the upstream you're wrapping). Ship the full `GNU GENERAL PUBLIC LICENSE Version 3` text as `LICENSE` at the repo root — copy it from a sibling app (e.g. [`files/LICENSE`](https://github.com/syncloud/files/blob/master/LICENSE)).

Don't use a permissive license like MIT: the snap bundles the upstream binary, which for most apps is GPL, so the conveyed combined work is GPL anyway.

---

## Testing

Three tiers:

### 1. Unit tests (Go)
Standard `go test ./...` in `cli/` and `backend/`.

**Assert with [`stretchr/testify`](https://github.com/stretchr/testify), not bare `if err != nil`.**
It is what every Go repo here already uses — `platform`, `redirect`, `store` and
`golib` itself — so a hand-rolled test reads as foreign and loses the failure
message testify prints for free. `cli/build.sh` should run `go test ./...` before
it builds anything, so a broken test fails the `cli` step rather than surfacing
later on a device.

```go
import (
	"github.com/stretchr/testify/assert"
)

func TestCreateMissingDirs(t *testing.T) {
	tempDir := t.TempDir()
	testDir := path.Join(tempDir, "test1")

	err := CreateMissingDirs(testDir)
	assert.NoError(t, err)

	info, err := os.Stat(testDir)
	assert.NoError(t, err)
	assert.True(t, info.IsDir())
}
```

`assert` continues after a failure and reports every problem in the run; `require`
stops at the first. Prefer `assert` unless a later line would panic on the failure
— mirror [`golib/linux/dirs_test.go`](https://github.com/syncloud/golib/blob/master/linux/dirs_test.go).

### 2. Integration tests (Python + pytest)
Install the snap on a fresh Syncloud image, exercise the API, assert behavior. Mirror [`owncast/test/`](https://github.com/syncloud/owncast/tree/master/test).

**Two quoting rules for `device.run_ssh`,** both of which fail in ways that look
like product bugs rather than test bugs:

- syncloudlib prepends `SNAP=… SNAP_COMMON=…` to your command, and in bash an
  assignment prefix is only legal before a *simple* command. A compound `if`/
  `for` dies with `syntax error near unexpected token 'then'` and the assertion
  never runs. Wrap it: `sh -c '…'`.
- The command is embedded in a double-quoted ssh argument and run through
  `shell=True`, so `$1`/`$2` are expanded **locally** before they ever reach the
  device — single quotes inside double quotes do not protect them. `awk '{print
  $1}'` silently becomes `awk '{print }'` and prints the whole line. Use `cut -d'
  ' -f1`, or anything with no `$` in it.

Check a command survives the wrapper before trusting it:
`bash -n -c "SNAP=x SNAP_COMMON=y  $cmd"`.

**Keep the logic in Python, not in the `run_ssh` command.** Fetch raw output with
one plain command and parse and assert on it in the test, where a failure prints the
actual value. Pipelines, `grep -q`, `test`, `awk`, `base64 -d | python3` or an
inline script on the device turn a wrong value into an exit code or a blank string,
hide what the device returned, and run into both quoting rules above.

```python
# don't
device.run_ssh('ls /var/snap/<app>/current/app.sock | grep -q sock && echo ok')
device.run_ssh('echo {0} | base64 -d | python3'.format(script))

# do
types = device.run_ssh('stat -c %F /var/snap/<app>/current/app.sock')
assert types.splitlines() == ['socket'], types
```

Don't move the logic onto the device as a script either: the buster platform
image has no `python3` (`exit status 127`), so a helper that runs there passes on
bookworm and fails on buster. To talk to a unix socket only the device can reach,
forward it to the test container with OpenSSH
(`ssh -N -L 127.0.0.1:<port>:/var/snap/<app>/common/<name>.socket root@<device>`,
through `sshpass`) and speak the protocol from the test itself. See the matrix
app's `test/remote_socket.py`.

**Assert on a slow first boot, not an instant one.** Anything the app generates
at first start — keys, a CA, a database — takes seconds on armv7 that it does
not take on amd64, so a bare `test -f` passes on fast hardware and fails on a
real board. Give those assertions `retries=100`, and gate them behind an
explicit readiness check so a genuine startup failure is reported as *that*
rather than as a puzzling missing file several tests later.

**`test/requirements.txt` — use `syncloud-lib>=366` and do NOT pin `selenium`.** UI testing has fully moved to Playwright (tier 3), and `syncloud-lib` **366+** dropped the top-level `from selenium import webdriver` in `syncloudlib/integration/conftest.py`. Older apps still list `selenium==4.21.0` alongside `syncloud-lib==365` — that pin only exists to satisfy that stale import and should be dropped when you touch those files. With `365` or earlier, omitting `selenium` fails at collection time with `ModuleNotFoundError: No module named 'selenium'`; with `366+` no selenium is needed. Mirror [`bitwarden/test/requirements.txt`](https://github.com/syncloud/bitwarden/blob/master/test/requirements.txt):

```
pytest==8.4.1
syncloud-lib==367
pytest-retry==1.6.3
retrying==1.4.2
```

### 3. UI tests (Playwright)

**Where they go depends on whether the app ships its own SPA:**

| App has… | Specs live in | CI wrapper |
|---|---|---|
| its own `web/` SPA | `web/e2e/` | `ci/ui.sh` |
| no SPA (wraps an upstream UI entirely) | `test/e2e/` | `test/e2e/run.sh` |

`test/e2e/run.sh` is the newer of the two and what to copy when in doubt — mirror
[`mattermost/test/e2e/`](https://github.com/syncloud/mattermost/tree/master/test/e2e)
for the runner, but not for screenshots: its per-step artifact subdirectories and
`playwright/<project>/screenshot/` layout predate the rule below. Take the
screenshot helper and failure fixture from [`rustdesk/web/e2e/`](https://github.com/syncloud/rustdesk/tree/master/web/e2e).

Either way you need:

- `e2e/*.spec.ts` — Playwright specs
- `playwright.config.ts` — a single `desktop` project, `baseURL = https://<app>.${PLAYWRIGHT_DOMAIN}`, workers=1, retries=1 in CI, `list` reporter — no HTML report, trace or video
- `e2e/fixtures.ts` — common fixtures (afterEach screenshot on failure)
- CI image: `mcr.microsoft.com/playwright:v1.59.1-jammy`
- **Pin `@playwright/test` to exactly that image version** — `"1.59.1"`, no caret.
  The browsers are baked into the image, so a caret range lets `npm ci` drift to a
  newer Playwright on some unrelated future day and the run dies before the first
  spec with `Executable doesn't exist at /ms-playwright/…`. Bump the pin and the
  image together, in the same commit.
- **Screenshots need an explicit call, and they are the only UI artifact.**
  `screenshot: 'only-on-failure'` means a *green* run leaves nothing to look at,
  which is backwards when someone wants to review the UI. Add a `shoot(page, name)`
  helper called at each screen that writes `artifact/screenshots/<name>.png`
  directly — one directory for all specs, short names chosen at the call
  (`server.png`, `devices-after-upgrade.png`), no per-spec or per-project
  subdirectories and no Playwright-generated names. The failure fixture adds
  `failed-<spec>-line-<n>.png` to the same directory. Upgrade specs put the
  phase in the name itself (`wishes-before-upgrade`, `wishes-after-upgrade`);
  don't have the runner prepend a per-step prefix, which stacks into names like
  `pre-upgrade-pre-upgrade.png`. A prefix is only for one spec run twice in one
  pipeline (rustdesk's `store-` run), where the names would otherwise collide. Do not upload
  `playwright-report/`, `test-results/` or videos — see
  [`rustdesk/web/e2e/`](https://github.com/syncloud/rustdesk/tree/master/web/e2e).

The runner script owns all the environment — CI passes only the spec, so the same command reproduces locally:

```sh
# test/e2e/run.sh <spec>
export PLAYWRIGHT_APP_DOMAIN=<app>.bookworm.com
export PLAYWRIGHT_ARTIFACT_DIR=/drone/src/artifact/screenshots
# … PLAYWRIGHT_DEVICE_USER / _PASSWORD / _SSH_USER / _SSH_PASSWORD / _PROJECT

${DIR}/../../apt.sh sshpass openssh-client curl
${DIR}/wait-app.sh ${PLAYWRIGHT_APP_DOMAIN}
npm ci --no-audit --no-fund
npx playwright test --project=${PLAYWRIGHT_PROJECT} "$SPEC"
```

**No fallback defaults — fail fast on a missing variable.** Since the runner owns the
environment, specs, helpers and `playwright.config.ts` must never paper over a missing
value with `process.env.X ?? 'user'`, `?? 'Password1'`, `?? '<app>.bookworm.com'` or a
relative artifact dir. A default turns a broken runner into a run that silently logs in
as the wrong user, hits the wrong host or writes screenshots nowhere, and still goes
green. Read every value through one helper that throws:

```ts
// helpers/env.ts
export function env(name: string): string {
  const value = process.env[name]
  if (!value) {
    throw new Error(`${name} is not set`)
  }
  return value
}
```

The same goes for the runner itself: `SPEC=${1:?usage: run.sh <spec>}`, not a default
spec. Older references (`rustdesk`, `mattermost`) still carry `??` fallbacks; drop them
when you touch those files.

**Wait for the app before the first spec.** A freshly installed snap answers the port
before it answers requests, and Playwright's own retries burn the whole budget on a
still-booting app. A `wait-app.sh` that polls `https://$APP_DOMAIN` for HTTP 200 (120
attempts, 5s apart) turns that class of flake into a clear timeout. Use `curl -skL`:
an app whose root is behind Authelia's `auth_request` (pihole) always answers 302, so
without `-L` the wait never ends; following the redirect ends it on the login page's 200.

#### Upgrade coverage: specs on both sides of the refresh

A version bump can break an app only *after* upgrading over real data, which a
single post-install spec never sees. Interleave Playwright and pytest so the specs
straddle the refresh (mirror [`mattermost/.drone.jsonnet`](https://github.com/syncloud/mattermost/blob/master/.drone.jsonnet)):

| Step | Runs |
|---|---|
| `e2e` | `specs/01-smoke.spec.ts` on the new build |
| `test-upgrade-prev` | installs the **previous released** version |
| `e2e-before-upgrade` | `specs/02-pre-upgrade.spec.ts` — create the data that must survive |
| `test-upgrade` | refreshes to the build under test |
| `e2e-after-upgrade` | `specs/03-post-upgrade.spec.ts` — assert it survived |

Number the spec files so the order is obvious from `ls`.

**"Previously released" changes meaning the moment you publish.** `snap install
<app>` fetches whatever is in the store *now*, so after your first release it
returns your own app, not the one you replaced. A fixture that reaches into the
old app's layout then breaks — ours shelled out to the bundled `easy-rsa` to
create pre-upgrade data and started failing with exit 127 the day it was no
longer shipped.

Create pre-upgrade data **through the app's own UI** in the `02-pre-upgrade`
spec rather than through implementation details of the version you are replacing,
and make it idempotent so a Playwright retry does not trip over the row it
created on the first attempt. Note also that a one-off migration from a
predecessor can only ever be exercised from the store *before* you publish —
afterwards it is a one-way door, so verify that path on a real device with real
data while you still can.

#### Wrapping an upstream UI (no custom SPA)

`redirect` owns its Vue templates, so it selects by `data-testid`. When you're wrapping an
**upstream** web UI you can't add `data-testid` — mirror
[`audiobookshelf/web/e2e/`](https://github.com/syncloud/audiobookshelf/tree/master/web/e2e) instead:

- **Log in through Syncloud SSO, not an app account.** The specs drive the Authelia login
  form (`#username-textfield` / `#password-textfield` / `#sign-in-button`) with
  `PLAYWRIGHT_USER` / `PLAYWRIGHT_PASSWORD`, then assert a stable upstream element is
  visible. Keep a `helpers/auth.ts` `loginViaSyncloud()` / `loginViaAuthelia()` that
  navigates to `baseURL`, fills the Authelia form when the host is `auth.*`, and waits for
  a known app selector. Never provision a local app user with a password just to test it.
- **Dismiss the Authelia passkey-enrolment nudge after sign-in.** The platform turned on
  passkey upgrade (`webauthn.experimental_enable_passkey_upgrade`), so after the password
  form Authelia shows a *"Save a passkey on this device"* screen with **Save a passkey** /
  **Not now** before it redirects back to the app. A helper that waits only for the app
  element times out there. The screen renders on Authelia *before* the OIDC redirect, so it
  is app-independent and hits every SSO app the moment the newer platform reaches the store —
  a suite that was green hours earlier goes red with no app change. After submitting the
  form, race `getByRole('button', { name: 'Not now' })` against the post-redirect element,
  click **Not now** when visible, and tolerate its absence so the helper still passes where
  the nudge is not shown. Mirror [`rocketchat/test/e2e/helpers/auth.ts`](https://github.com/syncloud/rocketchat/blob/master/test/e2e/helpers/auth.ts) `signInSso`.
- **Select against upstream HTML with resilient selectors** — `getByRole`, `getByText`,
  stable CSS ids/classes the upstream ships, and `.or(...)` fallback chains. Add a
  `data-testid` only if the upstream already emits one.
- **Navigate like a user: open the URL once, then click.** Load `baseURL` a single
  time and reach every other screen through the app's own navigation — click the menu,
  the sidebar entry, the settings link — never `page.goto('/settings/admin/server')`
  or any other inner route. A direct URL hit bypasses the nav, routing guards and
  session handling, so it passes while the path a real user takes is broken. Cross the
  SSO redirect and back the same way — click the sign-in button, fill the Authelia
  form, let it redirect back — and after every click **wait for a specific expected
  element to appear** (`expect(locator).toBeVisible()` / `locator.waitFor()`), never a
  fixed `waitForTimeout` or `networkidle`. **No context manipulation** — no fresh
  context per test, no `storageState` injection, no cookie forging; a real user has one
  session, so drive one `page` from login onward (use `test.step` to structure it).
  These tricks only hide the bugs the test exists to catch.
- The runner script exports `PLAYWRIGHT_*`, adds the `getent … auth.$DOMAIN`
  host alias, `npm ci`, `npx playwright test --project=<project>`. Specs write their
  screenshots into `artifact/screenshots/` themselves; there is no global teardown.
- Specs cover the **key screens**: SSO login landing on the main view, and one core
  navigation (settings/subscription/etc.).

#### A second user — create it with the platform CLI, not the `users` app

Some apps need to prove a **non-owner** device user can sign in too (shared instance,
per-user data, admin-vs-member). Create that account on the device with the platform
CLI, from a test helper over ssh:

```
snap run platform.cli user add <username> --password=<pw>   # add --admin for an admin, --email to override
snap run platform.cli user remove <username>
```

It writes the LDAP entry directly (`cn=<username>,ou=users,dc=syncloud,dc=org`), needs
no session, and is exactly what the platform's own e2e uses (`platform` `test/test.py`).

Do **not** `snap install users`. The standalone users app was folded into the platform
(platform `28b70976`) and is no longer in the store, so the install resolves to nothing,
fails silently, and your later sign-in just times out with no clue why.

Signing in *as* that second user is the one place the "one session, no fresh context"
rule above does not apply: a genuinely different person is a genuinely different
session, so open a second `browser.newContext()` for them. That is modelling a real
second user, not forging state for the first one.

---

## CI — `.drone.jsonnet`

Drone CI. Required coverage:

- **Architectures**: `amd64`, `arm64` at minimum. `armhf` (arm/v7) is optional and has been dropped by newer apps — attempt it, drop if it breaks.
- **Distros**: **`bookworm` AND `buster`**. Older devices still run buster, so coverage matters.

### One platform image for both distros and all arches

Buster apt repos are EOL, but [`rootfs`](https://github.com/syncloud/rootfs) refreshes the buster Docker test image on every release: it pulls a pinned `syncloud/platform-buster-<arch>:25.02` base, re-runs the snap-based platform install on top (no apt needed), and republishes at the same tag as bookworm. App pipelines therefore use **one `platform` variable for both distros** — no buster-specific pin.

As of rootfs **`26.07.01`** the platform (and bootstrap) images are **multi-arch manifest lists** — the arch is gone from the reference. `rootfs` pushes each arch as a tag suffix inside a single repo (`syncloud/platform-<distro>:<version>-<arch>`) and fuses them with a `plugins/manifest` step into `syncloud/platform-<distro>:<version>`. Docker resolves the right arch per CI node, so pipelines drop the `-<arch>`:

```jsonnet
local platform = '26.10.02';
local distros = ['bookworm', 'buster'];

// ...
image: 'syncloud/platform-' + distro + ':' + platform,
```

Older app pipelines still carry a `platform_buster = '25.02'` constant and a ternary on `distro`. That pattern is obsolete — drop it when you next touch those files.

### Every step calls a script — no inline commands in `.drone.jsonnet`

**All CI steps must invoke a shell script committed in the repo**, not inline `commands: [...]` blocks. This includes the Go CLI build, the web build, packaging, and tests. Anything longer than a single script call belongs in a `.sh` file.

Don't add a `version` step that writes `$DRONE_BUILD_NUMBER` to a file for a later step to `cat` — pass the build number straight to `package.sh`, which writes the version into the snap itself (`files`, `freshrss`, `mattermost`). Older apps (`bitwarden`, `gogs`, `jellyfin`, `paperless`) still carry the step; drop it when touching them.

Why:
- Every step is reproducible locally with the same command CI runs — `./cli/build.sh` works on your laptop.
- Linting and testing the shell is easier when it lives in `.sh` files, not inside JSON-escaped jsonnet strings.
- Changes to build logic are reviewed as diffs against `*.sh`, not buried in `.drone.jsonnet`.

Script placement:
- Build scripts: colocated with what they build — `./cli/build.sh`, `./backend/build.sh`, `./web/build.sh`, `./nginx/build.sh`, `./<upstream>/build.sh`.
- Test scripts: `./cli/test.sh`, `./nginx/test.sh` etc., plus top-level `./ci/<step>.sh` for CI-orchestration steps that don't belong to a single component (e.g. `./ci/test.sh`).

Drone jsonnet then looks like:
```jsonnet
{
    name: 'cli',
    image: 'golang:' + go,
    commands: ['./cli/build.sh'],
},
{
    name: 'package',
    image: 'syncloud/build-deps-' + arch,
    commands: ['./package.sh ' + name + ' $DRONE_BUILD_NUMBER'],
},
```

Reference: [`mattermost/.drone.jsonnet`](https://github.com/syncloud/mattermost/blob/master/.drone.jsonnet) — every step is a one-line `commands:` invoking a committed script, including packaging (`./package.sh <app> $DRONE_BUILD_NUMBER`) and the pytest runs (`./ci/test.sh <spec> <distro> <app>`).

### Build on push only

Set the pipeline trigger to `push` alone:

```jsonnet
trigger: {
  event: ['push'],
},
```

With `pull_request` in the list every branch that has an open PR builds twice for
one commit — same workspace, same tests, double the CI time and double the flake
surface. Drone already builds the branch on push, which is what the PR shows.

### Pipeline steps (typical)

1. `nginx` / `nginx test {distro}` — `./nginx/build.sh` / `./nginx/test.sh`
2. `build web` — `./web/build.sh`
3. `<upstream>` / `<upstream> test {distro}` — build the bundled upstream, then smoke-test its binaries
4. `cli` / `cli test {distro}` — `./cli/build.sh` / `./cli/test.sh`
5. `backend` — `./backend/build.sh`
6. `package` — `./package.sh <app> $DRONE_BUILD_NUMBER`
7. `test {distro}` — `./test/ci-test.sh {distro} {arch}`
8. `e2e` — `./test/e2e/run.sh specs/01-smoke.spec.ts`
9. `test-upgrade-prev` / `e2e-before-upgrade` / `test-upgrade` / `e2e-after-upgrade` — the upgrade chain (see Testing)
10. `publish` — store-publisher image, `snap -c ${DRONE_BRANCH}` (see below)
11. `artifact` — `appleboy/drone-scp` to the artifact host

**No `version` step.** The old pattern had a `version` step doing `echo $DRONE_BUILD_NUMBER > version` that later steps `cat`. Drop it — pass `$DRONE_BUILD_NUMBER` straight to `package.sh` (`./package.sh <app> $DRONE_BUILD_NUMBER`) and have `package.sh` write the `version` file itself (`echo ${VERSION} > ${DIR}/version`), as [`pihole/package.sh`](https://github.com/syncloud/pihole/blob/master/package.sh) does. One fewer step, one fewer inter-step file dependency.

**Every step is a committed script — including the integration test.** Don't inline the `getent … auth.$DOMAIN` host-aliasing + `py.test` in the jsonnet; put it in `./ci/test.sh <spec> <distro> <app>` (mirror [`mattermost/ci/test.sh`](https://github.com/syncloud/mattermost/blob/master/ci/test.sh)). Same for the upstream fetch — an `apt install wget && wget …` belongs inside `./<upstream>/build.sh`, not as an inline `commands:` line.

### Retry anything that crosses the network

Debian mirrors time out, GitHub release downloads stall, npm registry fetches race.
None of these are your bug, and every one of them fails a build that would have passed
on the next attempt. Wrap them once and call the wrapper everywhere — mirror
[`mattermost/apt.sh`](https://github.com/syncloud/mattermost/blob/master/apt.sh):

```sh
#!/bin/bash -e
# apt.sh <packages…>
for i in $(seq 1 10); do
  if apt-get update && apt-get install -y "$@"; then
    exit 0
  fi
  echo "retry apt"
  sleep 5
done
echo "apt failed"
exit 1
```

The same shape covers downloads (`download-retry.sh <url> <target>`, wrapping
`wget --tries=3 --timeout=60`, 10 attempts 10s apart). Build scripts then call
`../apt.sh build-essential cmake` instead of `apt-get install -y build-essential cmake`.

A retried step that still fails is a real failure — the retry loop makes the signal
*more* trustworthy, not less. Don't reach for it to paper over a genuinely broken step.

### Test every bundled binary on every distro; run the device test on both

The whole point of the `ld-linux` bundling is bookworm **and** buster compatibility, so **run a per-distro smoke test for each bundled binary** — `nginx test {bookworm,buster}`, `php test {bookworm,buster}`, `cli test {bookworm,buster}` — each on that distro's `platform-<distro>` image (a step per distro via a `for distro in distros` comprehension). `nginx/test.sh` runs `nginx.sh -version`; a php `test.sh` runs `php.sh --version` + `php.sh -m` and greps for the required extensions; `cli/test.sh` runs the built binaries with `--help`. Then run the **pytest integration/device test on both distros** too (`test bookworm` + `test buster`), with a `platform-<distro>` service per distro. A binary that silently fails to load a shared lib on buster is invisible until you exercise it there.

### Hold snapd auto-refresh on the test device

A snapd auto-refresh firing mid-test swaps the platform out from under your app and
flakes the run. Hold it on the platform **service** by overriding its entrypoint to
drop a snapd `ExecStartPost` that sets `refresh.hold`, then `exec /sbin/init` (the
[`photoprism`](https://github.com/syncloud/photoprism) pattern):

```jsonnet
entrypoint: ['/bin/sh', '-c',
  "mkdir -p /etc/systemd/system/snapd.service.d && printf '[Service]\\nExecStartPost=/bin/sh -c \"/usr/bin/snap set system refresh.hold=2099-01-01T00:00:00Z\"\\n' > /etc/systemd/system/snapd.service.d/disable-refresh.conf && exec /sbin/init"],
```

This holds refresh before the app ever installs. An older approach runs
`snap set system refresh.hold=…` from the integration test instead (paperless) —
the service entrypoint is cleaner.

**The entrypoint alone is not sufficient, and `refresh.hold` cannot stop a
refresh that has already begun.** The `ExecStartPost` lands after snapd has
started, so snapd can kick off an auto-refresh in that window, and the hold only
prevents *future* ones. Activation then fails with

```
{"success":false,"message":"error: snap \"platform\" has \"auto-refresh\" change in progress"}
```

Retrying does not help: the refresh outlives any sane retry budget, so a run
that waits is just a slower failure. Do both — keep the entrypoint, and have the
test settle snapd before it touches the device:

```python
def settle(device):
    device.run_ssh('snap wait system seed.loaded', retries=100, throw=False)
    device.run_ssh('snap set system refresh.hold=2099-01-01T00:00:00Z', retries=20, throw=False)
    device.run_ssh('snap abort --last=auto-refresh', throw=False)   # bounded; undoes cleanly
    device.run_ssh('snap watch --last=auto-refresh', throw=False)
```

`abort` makes snapd undo back to the previous revision, which terminates;
waiting does not. Every step tolerates there being no such change. Call it from
both the install and upgrade specs. Symptom to recognise: the same device test
passing and failing on alternate runs with no code change between them — that is
this race, not a flake in your app.

### Keep the platform image on the store's snapd

`refresh.hold` and `settle()` stop snap refreshes. They do not stop the
platform's own **snapd upgrade job**: the backend cron (`SnapdUpgradeJob`,
daily at hour 5 UTC) compares the device's snapd with the store's and, if they
differ, runs the new tarball's `upgrade.sh`, which stops `snapd.service` and
`snapd.socket`, copies the binaries over the old ones and starts snapd again.
Any `snap` command running in that window loses the daemon; if the copy hits
`cp: cannot create regular file '/usr/bin/snap': Text file busy` the script
exits before the restart and snapd stays down for the rest of the run.

The job is a no-op when the image already ships the store's snapd, so pin the
**latest** `platform` image and bump it when a new one is published.
`platform` `26.08.01` ships snapd 669; `26.10.01` and later ship 671. Check with

```
docker run --rm --entrypoint /usr/bin/snap syncloud/platform-buster:<version> --version
```

Symptom to recognise: a device test that fails only when the run crosses
05:00 UTC, with `dial unix /run/snapd.socket: connect: connection refused` or
`write unix @->/run/snapd.socket: write: broken pipe` from `snap install`, and
`upgrading snapd {"from": ..., "to": ...}` from `platform.backend` in the
device journal just before it.

Keep the entrypoint as a named variable next to `platform_image` and reference
it from the service, as in immich and paperless:

```jsonnet
local snapd_hold = "mkdir -p /etc/systemd/system/snapd.service.d && printf '[Service]\\nExecStartPost=/bin/sh -c \"/usr/bin/snap set system refresh.hold=2099-01-01T00:00:00Z\"\\n' > /etc/systemd/system/snapd.service.d/disable-refresh.conf && exec /sbin/init";

// ...
entrypoint: ['/bin/sh', '-c', snapd_hold],
```

and put `settle()` in its own `test/snapd.py`, called as `snapd.settle(device)`
from `test_start` in `test.py`, `upgrade_prev.py` and `upgrade.py`.

### Publishing — the `syncloud/store-publisher` image

New apps publish to the store with a **single `publish` step** built on the
`syncloud/store-publisher` Docker image. This replaces the older pattern of
`wget`-ing a `syncloud-release` binary and running separate `upload` and
`promote` steps authenticated with AWS keys.

```jsonnet
local publisher_image = 'syncloud/store-publisher:stable-346';

// ...
{
    name: 'publish',
    image: publisher_image,
    environment: {
        SYNCLOUD_TOKEN: { from_secret: 'SYNCLOUD_TOKEN' },
    },
    command: ['snap', '-c', '${DRONE_BRANCH}'],
    when: {
        branch: ['master', 'stable'],
        event: ['push'],
    },
},
```

Notes:
- The image entrypoint takes `snap -c <channel>`; `${DRONE_BRANCH}` selects the
  channel (`master` and `stable` map to the corresponding store channels), so
  the **same step covers both** what `upload` and `promote` used to do — no
  separate promote step.
- It reads the built package straight out of the build workspace, so it must run
  **after** `package` (and after the tests you want to gate on).
- Use Drone's `command:` (the container entrypoint args), **not** `commands:`
  (shell lines) — this step runs the image's own entrypoint, not a shell script.
- **Only one secret is required: `SYNCLOUD_TOKEN`.** `AWS_ACCESS_KEY_ID` and
  `AWS_SECRET_ACCESS_KEY` are **no longer needed** — drop them when migrating an
  app to the publisher image.
- **The publisher needs a repo-root `./version` file.** It derives the snap path
  `<name>_<version>_<arch>.snap` from `meta/snap.yaml` plus `./version`; without
  that file it aborts with `read version: open version: no such file or
  directory`. `package.sh` must write it — `echo $VERSION > $DIR/version`, where
  `$VERSION` is the `$DRONE_BUILD_NUMBER` you pass in (see "No `version` step"
  above). This is the single most common — and most deceptive — migration
  failure: **`publish` is usually gated `branch: ['stable']`, so branch and
  master builds never run it. A modernization that drops the old `version` step
  without teaching `package.sh` to write `./version` stays green through every
  branch build, review and merge, and fails only when you push to `stable`.**
  Before promoting, confirm `package.sh` writes `./version` (grep it, or check
  the merged tree) — a green PR proves nothing about the publish.

Pin the publisher image to a specific tag (`stable-<n>`) rather than a floating
tag, and bump it deliberately.

Reference: [`games/.drone.jsonnet`](https://github.com/syncloud/games/blob/master/.drone.jsonnet).

#### Obsolete: `syncloud-release` deployer + AWS keys

Older apps (e.g. `bitwarden`) download a release binary and run two steps:

```jsonnet
// upload step
'wget ' + deployer + '-' + arch + ' -O release',
'chmod +x release',
'./release publish -f $PACKAGE -b $DRONE_BRANCH',
// promote step (stable only)
'./release promote -n ' + name + ' -a $(dpkg --print-architecture)',
```

…authenticated with `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` plus
`SYNCLOUD_TOKEN`. **Do not mirror this for new apps** — use the store-publisher
image above. Migrate existing apps when you next touch their CI.

### Repo secrets

A new app's Drone repo needs these secrets (set via `drone secret add` or the
Drone UI):

| Secret | Value |
|---|---|
| `SYNCLOUD_TOKEN` | store publishing token (same across apps) |
| `artifact_host` | artifact server host/IP for the `artifact` scp step |
| `artifact_key`  | SSH private key for the `artifact` user |

Apps still on the obsolete deployer additionally carry `AWS_ACCESS_KEY_ID` and
`AWS_SECRET_ACCESS_KEY`; new apps on the publisher image do not.

### Running locally

```
drone jsonnet --stdout --stream > .drone.yml
drone exec --pipeline amd64 --trusted --include version --include build --include package .drone.yml
```

---

## Install a package on a device

```
snap install --devmode /path/to/package.snap
```

---

## Update upstream version

"Upstream" = the third-party application the snap wraps (Vaultwarden inside `bitwarden`, Owncast inside `owncast`, Paperless-ngx inside `paperless`, etc.). The Syncloud package wraps a specific upstream release with installer hooks, nginx, OIDC glue, etc.

### Where the version lives

Most apps now pin the upstream version in `.drone.jsonnet` as a top-level `local`, then pass it to whichever step builds or vendors upstream. Older apps still pin it inside `<upstream>/build.sh` as `VERSION=...`. Either way it's a single line; just check both.

Examples (pinned to current `master` — open them and look for the obvious version constant near the top of the file):

| App | Where | Constant |
|---|---|---|
| [`bitwarden/.drone.jsonnet`](https://github.com/syncloud/bitwarden/blob/master/.drone.jsonnet) | jsonnet | `local version = '1.37.0';` (Vaultwarden) |
| [`pihole/core/build.sh`](https://github.com/syncloud/pihole/blob/master/core/build.sh) | shell | `VERSION=6.4.3` (Pi-hole core) |

Some apps have **multiple** upstream components — `amneziawg` pins both `amneziawg-go`
and `amneziawg-tools`, `pihole` pins core, FTL and web separately. Bump them together if
the upstream cuts paired releases, separately otherwise.

If you can't find the version constant in either place, **ask first on the [Syncloud forum](https://syncloud.discourse.group)** before opening a PR — packaging conventions evolve and an app may have moved the pin somewhere unusual.

### Crossing a major version

A major bump is rarely a one-line change, and the things it breaks are cheap to check
up front and expensive to debug in CI. Download the new binary and run it before you
touch the pin:

- **Does our launch command still parse?** Modernised CLIs drop single-dash long
  options, so `-home <dir>` becomes clustered short flags and the daemon exits
  instantly (`unknown flag -o`). `syncthing 2.x` did exactly this — `bin/service.*.sh`
  and every diagnostic call in the tests needed `--`. Grep the repo for the binary
  name and run each invocation.
- **Are there still prebuilt binaries for every arch we build?** `syncthing 2.0`
  dropped several platforms because SQLite cross-compilation got hard. Check the
  release assets cover amd64, arm and arm64 before assuming `download.sh` still works.
- **Is there a data migration, and is it one-way?** Start the old version against a
  real home directory, put data in it, then start the new one on the same directory
  and read the log. `snap revert` is still safe — `$SNAP_DATA` is per-revision, so the
  previous revision keeps its pre-migration copy — but the migration may be slow
  enough on a real index to blow a `start-timeout`.
- **Did the config schema change?** If the upstream rewrites its own config, confirm
  it migrates rather than rejects (see *Config the upstream owns*, above).

Then make the upgrade test prove it, rather than asserting the app answers HTTP 200
after the refresh — a database that silently rebuilt from empty also answers 200.

### Keep syncloud-lib in step with the platform image

`syncloud-lib` and `syncloud/platform-<distro>` are versioned together, and an old
lib against a new image fails in ways that look like your app's fault. Pinning
`platform` at `26.08.01` while leaving `syncloud-lib==296` makes `activate_custom()`
shell out to `/snap/platform/current/bin/upgrade-snapd.sh`, which newer images no
longer ship, and `test_activate_device` dies with exit 127 before your app is even
installed. Bump both together — apps on `26.08.01` are on `syncloud-lib` 366/367.

Retiring Selenium is only a `requirements.txt` edit on **366+**, where the Selenium
fixtures live in their own `syncloudlib/integration/selenium_conftest.py`. On older
libs they sit in `integration/conftest.py`, which every app's `conftest.py` star-imports,
so dropping the `selenium` pin there breaks collection for every spec. Check which
layout your pinned lib has before removing it.

### How GitHub users can help

Upstream projects move faster than we do, so apps drift behind. **Bumping the pin and reporting what breaks is high-leverage even if you don't fix the integration yourself** — a clean repro on a test device is the bulk of the work, and the bisection of "what upstream change caused this" is the part outside contributors are best placed to do.

1. Fork the app repo (e.g. `syncloud/bitwarden`).
2. Bump the constant — in `.drone.jsonnet` or `<upstream>/build.sh`, whichever the app uses — to the new upstream release tag.
3. Build locally. Top-level `./build.sh` or `./package.sh <app> <build-number>` is the usual entry point; the per-step Drone images (`syncloud/platform-bookworm:<version>`, etc.) reproduce the CI environment if you want closer parity.
4. Install the resulting `.snap` on a test device: `snap install --devmode /path/to/<app>_<ver>_<arch>.snap`. A spare amd64 box, a Raspberry Pi, or a fresh VM with a Syncloud image all work.
5. Exercise the app — log in via the Syncloud dashboard, run through the main flows, check `snap logs <app>` for errors.
6. Open a PR with the version bump. **Even if integration breaks** (config schema changed, new required env var, dropped flag), open the PR with a description of what fails — a maintainer can pick up the integration work from there.

No test device? Open an issue with the proposed version bump and what motivated it (CVE, new feature, end-of-life of current pin) — that's still useful signal.

---

## Request publishing to Syncloud store

Open an [issue](https://github.com/syncloud/platform/issues) linking your repo. It'll be reviewed for functionality, compatibility, and open-source licensing.

---

## Add badges to your website

Bright:
![](https://github.com/syncloud/syncloud.org/blob/master/images/badge_bright.svg)

Dark:
![](https://github.com/syncloud/syncloud.org/blob/master/images/badge_dark.svg)

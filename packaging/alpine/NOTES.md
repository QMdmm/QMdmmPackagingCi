# Alpine packaging recipe (qmdmm)

Verified end-to-end 2026-09-16. `abuild` built `qmdmm-0.0.1-r0.apk` plus `-dev` /
`-doc` in one pass (self-signed package *and* repository index). Dependency
metadata was then proven by *real resolution*: a second, pristine rootfs
(`apk add qmdmm qmdmm-dev qmdmm-doc`, no `--force` / `--nodeps`) pulled 103
packages from the local repo + upstream mirrors, rc=0. Afterwards ldd was clean
for all three binaries and the GUI survived a 20s offscreen timeout.

## Files

- `APKBUILD` — the file used for the verified build, plus one line added
  afterwards for the CI line (`depends_dev`, see "Packaging-shape notes"). The
  local verification installed its toolchain by hand and never built a consumer
  against `-dev`, so a missing dependency declaration could not show up there.
- `qmdmm-daily-6abe0b34.rsa.pub` — the **daily** key's public half. abuild calls
  `abuild-sign` whether or not anyone asked it to, so every daily build has to hold
  *some* key; this is the one it holds, and the private half is the
  `PACKAGER_PRIVKEY` secret. Its output stays inside the workflow — smoke packages
  travel as artifacts to stages B and C and are never published — so no consumer
  ever needs this file and rotating it costs nobody anything. It was the line's
  first key, called `qmdmm-release-6abe0b34` until 2026-10-01, when a second key
  arrived and the two roles needed names; the hex is deliberately unchanged, so
  that the pair reads as one key relabelled rather than as a rotation that never
  happened.
- `qmdmm-release-6abe2dbc.rsa.pub` — the **release** key's public half, and the
  only one a consumer of a published repository should end up with: it is this
  file's name in their `/etc/apk/keys/` and the `.SIGN.RSA.` member of every
  published package. Its private half is the `alpine` environment's `SIGNING_KEY`
  — an environment the daily workflow does not declare and therefore cannot reach.
  The name is the key's whole identity, and apk has no revocation, so rotating it
  can only mean asking every consumer to delete the old file by hand. Both names
  carry the project rather than the machine; the one before them was
  `neve-6aaaace6`, which `abuild-keygen` had defaulted from the machine's user
  during the local run of 2026-09-16.

## Source tarball

`source=` points to a local `qmdmm-0.0.2.tar.gz` (not committed here — this repo
keeps no binaries). Produce it from the QMdmm git tree, **not** a codeload download:

```bash
git clone https://github.com/QMdmm/QMdmm && cd QMdmm
git archive --format=tar.gz --prefix=qmdmm-0.0.2/ 0.0.2 \
  -o qmdmm-0.0.2.tar.gz
# sha512: 739b33dbc91f95491e1bf0bab77eab0feba549d9059487dec38f028c64784b5b
#         98ad7a7d8c21315d72b82c14222be034bf4ad386756eeb25476c53c31ba8b576
```

The prefix matters: abuild expects the tarball to unpack to `$pkgname-$pkgver`.
Put the tarball next to the APKBUILD, then `abuild`. The `sha512sums` pin catches
any regenerated tarball that doesn't match (e.g. from a different git version or
prefix).

`0.0.2` is the tag this recipe names and the hash is the archive of that tag —
the same `git archive` command a run performs — and not the tarball of the build
measured on 2026-09-16, which was 0.0.1's from `d0f89c9` = `origin/main` at that
date. In CI the tarball is generated from whatever ref the run was handed and
`abuild checksum` re-derives this pin before `abuild -r`, so the committed value
is what a hand build gets and not what a later run packages. What keeps the
VERSION honest is `release/assert-release-version.sh`: the tag, the tagged tree
and the three recipe files have to say one version, because `pkgver` here is read
by nothing else in the harness and a release dispatched with them apart would
publish packages of two versions in one repository with every stage green.

## Environment facts (v3.25, x86_64)

- Base: Alpine **v3.25**, Qt **6.12.0-r0**, cmake 4.3.4-r0, abuild 3.18.0-r0,
  gcc 15.2.0-r9 — the versions the stage A container of the 2026-12-08 daily run
  resolved, having pulled `alpine:latest` while that tag pointed at v3.25.
  If a container job bootstraps from a minirootfs tarball instead of an
  image tag, pin the version:
  `releases/x86_64/alpine-minirootfs-3.25.0-x86_64.tar.gz`
  — the `releases/latest/` path is **404** on every mirror tried.
- `lrelease` (Qt6 LinguistTools, needed by `qt6_add_translations`) ships in
  **qt6-qttools**: `/usr/bin/lrelease6` + `/usr/lib/qt6/bin/lrelease`. No
  separate `-dev` subpackage needed for it beyond `qt6-qttools-dev`.
- Toolchain to install before building: everything in `makedepends` plus
  `abuild fakeroot scanelf musl-utils` (the verified closure was 353 packages).

## Build notes

- **`abuild` refuses to run as root** (uid 0 without a fakeroot key aborts).
  Container jobs run every step as root, so build as a non-root user. The
  `abuild` *package* already creates the `abuild` group (gid **300**) on
  install — do **not** create it yourself and do **not** pin a gid:

  ```bash
  apk add --no-cache abuild fakeroot scanelf      # group abuild (gid 300) comes with it
  adduser -D -G abuild builder
  id builder                                      # → uid=1000(builder) gid=300(abuild)
  su - builder -c 'abuild-keygen -a -n && abuild -r'
  ```

  How `abuild -r` then auto-installs `makedepends` without any sudo: it shells
  out to `abuild-apk`, which is a symlink to the **setuid** binary
  `/usr/bin/abuild-sudo`; that helper authorizes the caller purely by
  **membership in the `abuild` group** (its check string is literally
  `User %s is not a member of group %s`). No wheel group, no NOPASSWD
  sudoers — and **keep `-d` off** for the same reason as before: `-d` skips
  that makedepends resolution entirely, silently deleting the very thing CI
  must verify. (The local run described at the top of this file used `-d` only
  because its host-side tooling — proot, no setuid emulation — couldn't execute
  `abuild-sudo`; that constraint does not exist in containers, so do not copy
  the `-d` / `-i 100:100` / `HOME=/root` details from it.)
  One caveat if you use plain `su builder` (no dash): HOME stays the root
  shell's, so `abuild-keygen` writes into `/root/.abuild` and the later
  signing step fails to read `PACKAGER_PRIVKEY` — prefer `su -` as above.
- **`cmake -G "Unix Makefiles"` is deliberate.** Alpine's cmake defaults to
  Ninja, but its `ninja-build` package installs the binary to
  `/usr/lib/ninja-build/bin/ninja` — off PATH — so Ninja fails to find a make
  program. Correspondingly `make` is *not* in the default toolchain closure:
  keep it in `makedepends`.
- **Signing / repo layout.** `abuild -r` writes packages to
  `$HOME/packages/apk/x86_64/` and generates + signs `APKINDEX.tar.gz` there.
  A consuming `file://` repository line must point at the **parent** of
  `x86_64/` (apk appends `<arch>/APKINDEX.tar.gz` itself — pointing at the arch
  dir yields a `x86_64/x86_64/` not-found). To install into a clean container
  without `--allow-untrusted`, copy the **public** key
  (`~builder/.abuild/*.rsa.pub`) into its `/etc/apk/keys/` — in CI that is the
  committed `qmdmm-daily-6abe0b34.rsa.pub` next to this file (the release
  workflow copies the other one). Signing cannot be switched off: abuild calls
  `abuild-sign` for the packages and for the repository index unconditionally and
  dies without a key, so the CI line signs with a long-lived key rather than a
  per-run `abuild-keygen`. Which of the two pairs it signs with is decided by
  `PACKAGER_KEY` and by the environment the job declares — see "Files" above for
  what the two keys are for. abuild derives the signature file name from the
  private key's own file name and apk resolves that name in `/etc/apk/keys`, so
  the secret has to keep this file's basename — the workflow asserts the two
  halves are the same pair before building anything.

## Packaging-shape notes (read before "fixing" anything)

- **`-dev` owning `/usr/lib/cmake/QMdmm6/*` is Alpine convention, not a bug.**
  abuild's default `split_dev` grabs the cmake config dir (7 files), headers
  and dev `.so` symlinks; the main package keeps none of them, and `-dev`
  auto-declares `depend = qmdmm=<pkgver>-r0`. Consumers `find_package(QMdmm6)`
  after installing `-dev`. This differs from the CPack `dev6` layout on the
  deb/rpm lines — leave it.
- **`depends` needs only** `qt6-qtbase qt6-qtdeclarative qt6-qtwebsockets`.
  The offscreen platform plugin the smoke test uses (`libqoffscreen.so`) is
  owned by **qt6-qtbase-x11**, which `qt6-qtdeclarative` already depends on
  (verified with `apk info -W` / `apk info -r`) — no explicit entry needed.
  QML sources are compiled into the binary via `qt6_add_qml_module`, so there
  is no Debian-style `qml6-module-*` counterpart to add either. Runtime `so:`
  deps are completed automatically by scanelf; the three names above are the
  human-readable floor.
- **`depends_dev` declares the Qt development packages, mirroring deb and rpm.**
  abuild's default `split_dev` gives `-dev` the runtime package (version-locked)
  and the `so:` closure of its symlinks, which is the runtime libraries only —
  nothing to configure or compile against. Same set as
  `CPACK_DEBIAN_DEV6_PACKAGE_DEPENDS` in QMdmm's root CMakeLists, in Alpine's own
  names. Added for the CI line, whose stage C builds a consumer from the installed
  `qmdmm-dev` alone (`find_package(Qt6 ...)` has to succeed there); the local run
  never did that, so it could not have caught the omission.
- `options="!check !debug"`: `!debug` keeps the size sane (debug subpackages off), and
  `check()` was intentionally not wired (build ran with `BUILD_TESTING=OFF`).
  When adding it later: `-DBUILD_TESTING=ON` + `ctest` for `tst_qmdmm_smoke6`.

## Smoke criteria (Alpine-flavored)

- **busybox `timeout` returns 143** (128+SIGTERM) when it kills a still-living
  process — not GNU's 124. Treat `rc ∈ {0,124,143}` as survived, with a fatal
  guard: zero matches for
  `error while loading|version .* not found|Segmentation|Aborted` in stderr.
- `ldd` here is the musl-utils variant; same criterion — zero `not found` lines
  for `QMdmm6` / `QMdmmServer6` / `QMdmmBot6`.
- Run the heartbeat in one foreground window (killed background shells produced
  bogus 127/134 exit codes during verification).
- QML runtime warnings (`ReferenceError: game is not defined`, Connections
  signal mismatches) are known upstream noise — not packaging failures.

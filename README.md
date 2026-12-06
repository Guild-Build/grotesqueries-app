# Grotesqueries

A local browser terminal for CLI sessions. The host owns each session; browser
tabs are views. Start a shell or an installed CLI, take control to type, and
reconnect to its retained output. Closing a tab leaves the session running.

Grotesqueries is free, open source software under Apache-2.0. Bring your own
installed tools and provider accounts. Provider credits and paid services are
not included. Third-party components retain their own licenses.

## Native alpha

Windows packages contain a standalone executable; Linux packages include Node
and native terminal support. Public downloads,
their tested operating systems and SHA-256 checksums are listed at
[buildguild.gg/downloads/](https://buildguild.gg/downloads/). A platform shown as
pending has no qualified public package yet.

Windows and Mac Stop verify the primary process and descendants that the host has tracked.
A rapidly detached, unobserved daemon can escape that tracking. This limit is
also displayed in the application. Linux uses a per-session supervisor to adopt
and stop descendants. Unknown cleanup remains a visible failure and retains
ownership for a retry. See [platform behavior](docs/platform-support.md).

## Build from source

Use exactly Node **24.14.1** with npm; newer Node versions are not supported by this source release. Select it in your current shell before building. If you already use nvm, run `nvm install 24.14.1 && nvm use 24.14.1`. Otherwise, use the [official Node 24.14.1 distribution](https://nodejs.org/download/release/v24.14.1/). You also need the platform C compiler: Apple's Command Line Tools
on Mac or a C compiler and libc development headers on Linux. Mac builds target
macOS 15 or later. This build target alone does not establish release qualification.

```sh
node -e 'if (process.version !== "v24.14.1") { console.error("Use Node v24.14.1; found " + process.version); process.exit(1) }' &&
npm ci --ignore-scripts &&
npm run build &&
npm run setup:posix &&
npm run start:posix
```

The command chain stops if a step fails. A detached HEAD after cloning a release tag is expected.

Setup creates `.runtime/posix/grotesqueries.json`, discovers installed shells and
optional CLIs without running them, and preserves an existing configuration.
Open the local URL printed by the host. Sessions start only when you choose Start.
Each attachment begins in observing mode; choose Take control before input or Stop.

On Windows x64, use the downloaded ZIP and extract the entire folder. In
PowerShell, run `.\grotesqueries.exe --setup` and then `.\grotesqueries.exe`. Setup discovers installed tools without running
them and preserves existing profiles and allowed project directories. The app
needs no installed Node or compiler. The alpha executable is unsigned; Windows
may warn or block it. Follow the device's policy rather than disabling protections.
See [Windows packaging and checks](docs/windows-package-format.md).

## Preconfigured Guild builds

Choose a platform and one published Guild build at
[buildguild.gg/downloads/#customize](https://buildguild.gg/downloads/#customize).
Each qualified kit contains the same runtime as its base download, the complete
selected build, its license, and a checked preset. It is one application folder,
ready to extract and set up. The BuildGuild panel shows the included build,
components and any missing prerequisites.

The current Guild builds target **Claude Code**. Install and sign in to Claude
separately, run setup, then select the build's profile and press **Start session**.
The profile loads the included bundle with `--plugin-dir` in an app-local
workspace; **Take control** is still required for input. No provider credentials,
account access or model credits are included. Codex remains a separate CLI profile;
these Claude plugins are not presented as complete Codex builds.

Hook builds require Bash and Git. Evidence-First Review and Long-Running Seat also
require a JSON parser (`jq`, `python3` or `node`) on the profile's PATH. Linux can
use its verified bundled Node. Missing prerequisites disable only the preset profile. Third-party
tools and upcoming catalog entries remain links, not silently installed software.
Mac binaries and signing remain deferred; Mac source builds remain available.
See [kit format and qualification](docs/guild-build-kits.md).

Keep the host on loopback. Its existing fleet code is not qualified as a public
remote-access service. Host restart does not restore live terminal processes.

## Verify and package

```sh
npm run typecheck
npm run typecheck:test
npm test
npm run package:posix
npm run check:package:posix
```

The tar package is an unsigned development artifact. Mac public distribution
requires [Developer ID signing and notarization](docs/macos-signing.md).
Test the actual package using [clean consumer environments](docs/clean-machine-testing.md).
Never remove quarantine or disable Gatekeeper to qualify a Mac release.

`SOURCE-PROVENANCE.json` identifies the reviewed initial source import. Git history
in this repository records subsequent changes. The binary manifest records the
source Git revision, dependency versions and file hashes used for that build.

See [reuse and attribution](docs/reuse.md), [third-party notices](THIRD_PARTY_NOTICES.md),
and the [Apache-2.0 license](LICENSE).

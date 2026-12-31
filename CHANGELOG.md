# Changelog

All notable user-facing changes to CIMon are documented here, newest first.

## [0.1.21] (2026-12-31)

### Security

* Bumped the Rust dependency `url` to 2.5.9. The upstream fix stops a crash (stack overflow) when reading the origin of a URL with many nested `blob:` prefixes. CIMon uses that function only on the address of its own windows.
* Bumped the Rust dependency `serde_json` to 1.0.157. It reads the responses from your CI provider and CIMon's own configuration. The upstream fixes cover a crash (stack overflow) on maliciously crafted JSON, a skipped validation of raw JSON values, and malformed text in one error message.
* Bumped the Rust dependencies `tokio` to 1.54.1 and `rustix` to 1.1.6 to pick up upstream memory safety fixes, and `cookie` to 0.18.3 for a fix to encrypted cookies, a feature CIMon does not enable.
* Bumped the Rust dependencies `zbus` to 5.19.2 and `zvariant` to 5.15.2. On Linux, CIMon uses them for notifications, for opening links, and for reaching the credential store. The upstream fixes stop another program on the same machine from cutting CIMon off from D-Bus, using up its memory, or crashing it with a crafted message. The macOS and Windows builds do not include them.
* Bumped the interface translation library `i18next` to 26.7.2. The upstream fix concerns translation files supplied by an attacker. CIMon only loads the English and French text bundled with the app.
* Bumped `quinn-udp` in the Rust lockfile to pick up its upstream fix. It does not ship in the app.
* Bumped development only npm dependencies, including `vite`, `parse5`, `cross-spawn`, `undici`, `zod`, `vitest` and `minimatch`, to pick up upstream security fixes. None of them ships in the app.

## [0.1.20] (2026-10-21)

### Security

* Bumped the Rust dependencies `rustls-webpki` to 0.103.16 and `webpki-roots` and `webpki-root-certs` to 1.0.10. They verify the certificates of CIMon's TLS connections to your CI provider and to the update server. The upstream fixes stop certificate verification from accepting certificates issued through distrusted emSign intermediates.
* Removed the `zip` crate from the app by building the updater without its zip archive support. CIMon's updates are a plain Windows installer and a macOS `.tar.gz` bundle, so that support was never used, and it carried advisories about unsafe permissions and symbolic links during archive extraction.
* Bumped the development only npm dependency `vite` to 8.3.5 to pick up the upstream `launch-editor` fixes (command execution through crafted editor arguments). It does not ship in the app.

## [0.1.19] (2026-10-15)

### Security

* Bumped the Rust dependency `rustls` to 0.23.46. It carries CIMon's TLS connections to your CI provider and to the update server. The upstream fixes cover a downgrade of later connections to classical key exchange after an unauthenticated ServerHello, and debug output of client session values that could expose TLS secrets. Two further fixes in the same release (buffered data sent after an Encrypted Client Hello rejection, and oversized brotli certificate decompression) concern features CIMon does not enable.
* Bumped `quinn-proto` in the Rust lockfile to pick up its upstream fixes. It is only reachable through an HTTP/3 feature CIMon does not compile, so it does not ship in the app.
* Bumped the development only npm dependencies `brace-expansion`, `undici`, `source-map-js` (denial of service), and `smol-toml` (quadratic-time parse) to pick up the upstream fixes. None of them ships in the app.

## [0.1.18] (2026-09-16)

### Fixed

* Clicking the menu bar icon opens the popover again on macOS 27. Since that upgrade, a left click showed the small Open Settings and Quit menu instead, so the popover could not be opened at all. Right clicking the icon still shows that menu. If you are running 0.1.17 on macOS 27, click the icon, choose Open Settings, and install this update from there.
* The popover now opens under the icon on the display you clicked when your displays use different scaling, such as a Retina laptop screen next to a standard external monitor. It could previously appear on the other display.

### Security

* Bumped the Rust dependencies `rustls` (TLS 1.3 handshake messages sent at the wrong encryption level were not rejected) and `h2` (a peer could queue empty HTTP/2 data frames without limit, growing memory). Both ship in the app, where they carry CIMon's connections to your CI provider and to the update server.
* Bumped the development only npm dependencies `nanoid` (infinite loop with a zero size generator), `browserslist` (unbounded memory growth and a crash on untrusted stats files), `smol-toml` (denial of service through malformed TOML), and the Vitest mocker (file read through a redirected mock) to pick up the upstream fixes. None of them ships in the app.

## [0.1.17] (2026-08-05)

### Changed

* The `Clear` button on a failed row now stays out of sight until you point at the row, sliding in from the right and sliding back out once the pointer leaves. It stays reachable from the keyboard, where moving focus onto the row brings it in. A failed row now also spans the full width of the popover like every other row, so its timestamp lines up with the rest of the list.

### Fixed

* A monitored project that the provider no longer reports can now be removed in Settings. The project tree was built only from what discovery returned, so a repository that had been deleted, transferred, or moved out of the token's reach had no checkbox left to untick, and every other change re-sent the stranded entry back to CIMon, which kept showing its row in the popover. These now appear under their account as removable rows, and only for an account whose discovery actually succeeded, so a lookup that is still loading or has failed never flags anything.

### Security

* Bumped the development-only npm dependencies `brace-expansion` (denial of service through unbounded intermediate arrays, which bypassed the earlier mitigation) and `undici` (response desynchronization and cross-user information disclosure) to pick up the upstream fixes. Both reach the tree through build, lint, and test tooling only, so neither ships in the app.

## [0.1.16] (2026-08-02)

### Added

* A failed pipeline can now be dismissed from the popover. A failed row has a `Clear` button that turns that row and the tray icon green immediately, and the dismissal survives an app restart. It lasts until the provider reports a genuinely new pipeline run for that project, at which point the row follows the new result again. The row reads "Cleared" rather than "Passed", so the popover never claims a pipeline succeeded when it did not. The dismissal is local to CIMon and changes nothing on the CI server.

### Fixed

* The native right-click menu no longer appears over the popover and Settings windows in installed builds, where it was showing up as an unexplained floating "Reload" item. It stays available in a development build, where right-click then Inspect Element is the only way to reach the developer tools.

### Security

* Bumped the development-only npm dependencies `postcss` (path traversal in previous source map loading) and `brace-expansion` (denial of service through unbounded expansion) to pick up the upstream fixes. Both reach the tree through build and lint tooling only, so neither ships in the app.

## [0.1.15] (2026-07-24)

### Added

* Status is no longer carried by color alone. The menu bar icon's center now changes shape by status as well as color: a solid dot for a passing pipeline, a hollow ring for pending, a spinning open ring for running, and a dot with a diagonal cut for a failure. In the popover, the small status dot next to each project is now a small icon instead of a plain colored circle: a checkmark, a spinner, a clock, or an X, plus a distinct icon for a server that has gone unreachable and another for an account whose access token has stopped working. This makes status readable for colorblind users, and in a grayscale screenshot, with nothing to turn on.

## [0.1.14] (2026-07-23)

### Fixed

* A pipeline that was Running when CIMon lost the network path to its server no longer keeps the tray icon and the "N running" headline stuck on running for as long as the server stays unreachable (for example, a laptop taken home for the weekend while an office GitLab was mid-pipeline). Once the server has been unreachable for more than five minutes (or twice the poll interval, whichever is longer), the row reads "Offline", the project stops counting as running, and the tray falls back to the worst status of the remaining reachable projects. A last-known Passed or Failed still shows as before, since a settled result stays true while offline, and a commit whose runs already include a failure keeps showing Failed instead of Offline. When the connection returns, CIMon refreshes silently instead of sending a burst of notifications for runs that finished during the outage.

### Security

* Bumped the development-only npm dependency `brace-expansion` to pick up the upstream fix for a ReDoS advisory. The shipped app does not include this package.

## [0.1.13] (2026-07-16)

### Fixed

* After installing an update on macOS, CIMon now waits for Gatekeeper to approve the replaced app bundle before restarting, preventing the app from closing without reopening.

## [0.1.12] (2026-07-15)

### Added

* Canceled pipelines and canceled jobs are now their own notification event. Previously a cancellation turned the tray icon gray but sent no notification, because only started, succeeded, and failed produced one.
* Two toggles in Settings, under Notifications: "Pipeline canceled" and "Job canceled". Both are off by default, and upgrading leaves existing notification settings untouched. The most common cancellation worth catching is a run superseded by a newer push, which GitHub Actions reports as `cancelled` when a workflow sets `concurrency: cancel-in-progress: true`. A timed out run is not a cancellation and continues to be reported as a failure.

## [0.1.11] (2026-07-13)

Maintenance release. No user-facing changes.

## [0.1.10] (2026-07-13)

### Fixed

* A stale scheduled-pipeline failure on GitLab no longer masks a newer passing pipeline for the same commit.

## [0.1.9] (2026-07-07)

### Fixed

* Delivered notifications are cleared on macOS, which stops the menu bar from freezing.

### Security

* Picked up the upstream advisory fix for `crossbeam-epoch`.

## [0.1.8] (2026-07-05)

### Fixed

* Clicking a running repository row opens the active pipeline run instead of the static project page.
* The tray panel groups accounts in the order configured in Settings.

## [0.1.7] (2026-07-02)

### Fixed

* A project with no CI configured shows a settled "No CI" row instead of an indefinite "Checking".

### Security

* Resolved the quick-xml denial of service advisories RUSTSEC-2026-0194 and RUSTSEC-2026-0195.

## [0.1.6] (2026-07-02)

### Fixed

* Restored the `tauri://` origin for webview command authorization.

## [0.1.5] (2026-06-30)

### Fixed

* The updater manifest (`latest.json`) is assembled from the uploaded signatures, so every platform is listed.
* The updater public key matches the signing keypair in use.

### Security

* Hardened the Tauri URL and command boundaries.

## [0.1.4] (2026-06-29)

### Added

* In-app updates, with self-update on macOS and Windows.

### Security

* Scoped the release workflow's token to read-only repository contents.

## [0.1.3] (2026-06-29)

### Added

* Job notifications are configurable per event (started, succeeded, failed), matching how pipeline notifications already worked.

## [0.1.2] (2026-06-26)

### Fixed

* Project status follows the newest commit rather than the most recently updated pipeline, so a just-passed older run no longer masks a still-building newer one.

## [0.1.1] (2026-06-26)

### Added

* A single per-user NSIS installer for Windows.
* Homebrew install instructions.

### Fixed

* Removed the white square background from the Windows app icons.

## [0.1.0] (2026-06-26)

Initial release. A cross-platform CI pipeline monitor that lives in the Windows system tray or the macOS menu bar.

### Added

* Connect one or more GitLab and GitHub accounts, each with a scoped read-only token, against gitlab.com, a self-managed GitLab instance, github.com, or GitHub Enterprise.
* Auto-discover the projects a token can reach, and choose which to monitor.
* Background polling with native notifications when a pipeline, or a job within it, starts, succeeds, or fails. Clicking a notification opens the relevant page.
* A tray popover panel with per-project status rows, showing the aggregate status across everything monitored.
* Token health: invalid, revoked, and expiring tokens are flagged distinctly from a connection error, and can be replaced in place from Settings.
* Appearance setting (System, Light, Dark), and English and French localization.
* Installers for macOS, Windows, and Linux (`.deb`, `.rpm`, `.AppImage`).

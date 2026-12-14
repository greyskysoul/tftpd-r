# Testing and verification

This document is the evidence log for checks that were **actually executed** and
the acceptance matrix for work that remains. Historical results are kept
separate from future test recommendations: a listed test idea is not evidence
that the test or feature already exists. The current phase order and test gates
are defined in [roadmap.md](roadmap.md).

## Environment used for verification

| Item | Value |
| --- | --- |
| OS | Windows 11 (build 10.0.26300) |
| Rust | `rustc 1.100.0 (0ef1bc386 2026-11-09)`, host `x86_64-pc-windows-gnu` |
| Cargo | `cargo 1.100.0 (3acc79c0c 2026-11-05)` |
| Linker | MinGW-w64 GCC 15.3.0 (winlibs, msvcrt runtime); `windres` 2.46.1 from the same binutils for the executable icon |
| Slint | 1.19.0, features `std`, `backend-winit`, `renderer-software`, `software-renderer-systemfonts`, `compat-1-2`, `system-tray` (ADR 0018; native backend per platform) |
| Release profile | `opt-level = "z"`, `lto = "fat"`, `codegen-units = 1`, `panic = "abort"`, `strip = "symbols"` (ADR 0010; measured 2026-11-21) |
| Date | 2026-12-14 (historical runs from 2026-11-20 onward; 0.3.0 release was 2026-11-22; 0.3.1 candidate preparation added 2026-11-23; tray/close choice and 0.4.0 preparation added 2026-11-24; block-size cap added 2026-11-25; automatic start added and verified 2026-12-14; 0.4.1 preparation added 2026-12-14) |

The development environment used a portable toolchain stored in
`.dsh-toolchain/` (git-ignored) because the agent sandbox could not perform
Schannel TLS directly. This is **not** part of the repository; a normal Rust
installation is sufficient. Dependency downloads were therefore performed once
with network access; subsequent builds/tests ran with `--offline`.

## 2026-12-14 automatic-start change: verified locally

The automatic-start change (ADR 0020) was merged with the block-size change and
executed on this machine (Windows 11, Rust 1.100.0 GNU) on 2026-12-14. Every
command below passed on the combined tree:

- `cargo fmt --all -- --check`: exit 0.
- `cargo clippy --workspace --all-targets --offline -- -D warnings`: exit 0, no
  warnings.
- `cargo test --workspace --offline`: **246 passed, 0 failed, 1 ignored**
  (3 build-support, 62 core unit, 30 RRQ integration, 15 daemon unit, 5 CLI
  integration, 130 GUI, 1 doctest). The ignored test opens the native folder
  dialog and needs a desktop session, as before.
- `cargo build --workspace --release --locked --offline`: exit 0 in **90.03 s**;
  `tftpd-r-server.exe` **1,063,936 B** (unchanged) and `tftpd-r.exe`
  **9,382,400 B** (8.95 MiB, +18,432 B / +0.20 % over the block-size tree).
- `cargo run -p tftpd-r-gui-slint -- --smoke-test` with a temporary `APPDATA`:
  `language=en language_pref=system translation=ok tagline=Rust TFTP server
  theme=system dark=true`, exit 0.

The new GUI tests are the 4 `user_state` tests (launch marker persistence
without clearing `setup-shown`, `setup-shown` proving a previous launch, the
current process not consuming the marker, and the `auto-start` preference
default/parse/round-trip) and the 2 `main` tests (all startup conditions are
required; only a servable configuration is auto-started).

**Not executed:** the interactive desktop acceptance (opening the settings
dialog, checking that Cancel restores the checkbox, reviewing the checkbox
layout at the test DPIs, and clicking through the second-launch prompt). The
two-launch start path itself was exercised with the release binary (first launch
stay stopped, second launch binds the saved configuration and serves a real
RRQ; see the ADR 0020 section below).

## 2026-12-14 0.4.1 release preparation

`0.4.1` packages the two changes merged after `0.4.0` — the protocol-maximum
`block_size` default (ADR 0019) and the panel auto-start (ADR 0020) — with no
code change: the preparation commit only bumps the workspace version, adds
`.github/release-notes/0.4.1.md` and updates this documentation set.

This preparation ran in a container without a Rust toolchain, so `cargo fmt`,
`clippy`, `test` and the release build were **not** re-run here. The tagged tree
is the one CI validated: run
[49235830366](https://github.com/greyskysoul/tftpd-r/actions/runs/49235830366)
on `06e6bd49d` (`feat(gui): auto-start the TFTP server with the panel`) passed
the `ubuntu-latest` and `windows-latest` test jobs (fmt, clippy `-D warnings`,
`cargo test --workspace`) and the `GUI compile (windows)` job, and that commit
is the parent of the release-preparation commit. The `v0.4.1` release workflow
re-runs the same test gate on both native hosts before it builds or publishes
anything, so a regression introduced by the preparation commit fails the tag run
instead of shipping.

Release workflow
[49244657737](https://github.com/greyskysoul/tftpd-r/actions/runs/49244657737)
then completed successfully and published the four archives; their sizes,
SHA-256 values and the cancelled first tag attempt are recorded in the `v0.4.1`
release-artifact section below.

## Automated tests and checks

| Command | Result |
| --- | --- |
| `cargo fmt --all -- --check` | Pass (exit 0) |
| `cargo clippy --workspace --all-targets --locked --offline -- -D warnings` | Pass (exit 0, no warnings on the 0.3.1 candidate; also pass on the block-size + auto-start tree) |
| `cargo test --workspace --locked --offline` | **246 passed, 0 failed, 1 ignored** on the block-size + auto-start tree (2026-12-14); the ignored test opens the native folder dialog; see the eleventh run |
| `cargo build --workspace --release --locked --offline` | Pass (exit 0, **90.03 s** for the block-size + auto-start tree (ADR 0019/0020); **69 s** for the block-size-default/GUI-drop-down tree (ADR 0019); **6m14s** for the 0.4.0 version-bump/settings-action rebuild; 71.31 s for the first build after enabling the Windows tray backend; 59.88 s for the close-path code rebuild; 0.76 s for a no-op incremental rebuild; 75.9 s on the single-instance tree; 89.18 s on the modal-scrim tree; 53.95 s on the About-link tree; 108.60 s on the settings-navigation/language tree; earlier builds of that tree took 92.15 s and 83.32 s; 117 s on the 0.3.1 candidate; 66.65 s on the 0.3.0 candidate; 57.16 s on the pre-0.3.0 daemon log-filter tree; 84 s on the language/theme tree; 59.04 s on the 0.2.2 final tree, 51.43 s for the GUI-only increment before the version bump, 49.08 s on the previous tree). The first full size-profile build was 116.4 s. |

The workspace was renamed from `rust-tftpd`/`tftp-*` to TftpdR/`tftpd-r-*` on
2026-11-20. The original `0.2.0` verification ran on 2026-11-20 (offline, GNU toolchain)
with 147 tests. On 2026-11-21, a GUI log-model bound test was added (148 total),
then three redundant test functions were removed by consolidation without
losing their distinct assertions: the no-option RRQ exact-wire case is now part
of the all-packet roundtrip test; generic and legacy unknown TOML key rejection
share one config test; and the tautological comparison of two identical
`include_str!` sources was replaced by assertions on the parsed default template.
That left 145 test functions. The executable-icon work then added 3
`tftpd-r-build-support` tests. The GUI root-memory and activity-log changes added
25 GUI tests, and the portable state-directory fallback added 2 more. The
pre-warmed folder-picker work added 2 GUI tests plus one ignored Windows
integration test, so the suite then had **177 test functions**. The
language/theme work added 28 GUI tests (language mapping, the `Text` messages,
catalogue consistency, the theme preference and the system-theme parsers), so the
suite reached 205 test functions. The daemon log-filter work added 6 daemon unit
tests (`logging`), and the recent-root menu work added two GUI tests (the model
no-reset regression and `recent-dirs.txt` BOM tolerance), so the suite reached
213 test functions. The settings-navigation and persisted-language work added
language-preference parsing/resolution, `Text` messages, `ui-prefs.txt` language
round-trip and write-failure coverage (6 GUI tests), so the suite reached 219
test functions. The About repository link added 1 GUI test (fixed HTTPS address
and a shell-free browser command), so the suite reached 220 test functions. The
modal-scrim fix added 1 GUI test (`the_modal_scrim_is_a_neutral_black_overlay`,
which pins both palette branches to black `rgba()` channels and a visible
alpha), so the suite reached 221 test functions. The single-instance work added
10 GUI tests (7 in `single_instance`: empty directory, fresh-lock handshake
round-trip, stale-lock cleanup, unrelated/wrong-length file protection, expired
request, lock removal on drop and token shape; 3 in `main`: launch-flag
parsing, the prompt state with a registered owner, and the translated prompt
strings/callbacks), so the suite reached 231 test functions (3 build-support,
61 core unit, 29 RRQ integration, 15 daemon unit, 5 CLI integration, 117 GUI,
1 doctest). The tray/close-choice work added 4 GUI tests (`server_is_active`
accepts only `Starting`/`Running`, the duplicate-launch prompt is a `Window`
rather than an `AppWindow` overlay, the tray menu offers show/quit, and the
close prompt has three translated choices and callbacks), bringing the suite to
**235 test functions** (3 build-support, 61 core unit, 29 RRQ integration, 15
daemon unit, 5 CLI integration, 121 GUI, 1 doctest) plus one ignored test. The
block-size default work (ADR 0019) added 5 tests — one core config test
(`the_default_block_size_cap_is_the_protocol_maximum`), one loopback RRQ test
(`default_cap_accepts_the_protocol_maximum_blksize`; the clamp test now pins a
512 cap explicitly) and three GUI drop-down mapping tests — bringing the suite
to 240 test functions (3 build-support, 62 core unit, 30 RRQ integration, 15
daemon unit, 5 CLI integration, 124 GUI, 1 doctest) plus one ignored test. The
automatic-start work (ADR 0020) added 6 GUI tests (4 in `user_state`: the
`launched` marker survives a reload without clearing `setup-shown`,
`setup-shown` proves a previous launch, the marker is not consumed by the
current process, plus the `auto-start` preference parse/round-trip; 2 in
`main`: every startup condition is required and only a servable configuration
is auto-started) — bringing the current suite to **246 test functions**
(3 build-support, 62 core unit, 30 RRQ integration, 15 daemon unit, 5 CLI
integration, 130 GUI, 1 doctest) plus one
ignored test.
GUI coverage includes `log_model_stays_bounded_and_keeps_newest_entries_first`, a
deterministic 501-entry check for the 500-row newest-first cap,
`the_recent_menu_model_is_only_rebuilt_when_its_rows_change` (repeated refreshes
of unchanged rows, the current marker, a new history entry and clearing),
`a_byte_order_mark_does_not_hide_the_first_directory`,
`helper_replies_are_parsed_without_mangling_the_path` /
`a_non_ascii_directory_is_accepted` for the picker's UTF-8 protocol, and the
state-directory selection tests (`the_first_writable_state_directory_is_used`,
`a_blocked_state_directory_falls_back_to_the_portable_one`),
`the_product_icon_and_brand_mark_share_one_geometry` (embedded RGBA glyph/ink
ratio plus the `BrandMark` 0.75 viewbox and sheen overlay) and
`the_repository_link_uses_a_fixed_https_address_and_a_shell_free_handler` (the
Cargo repository URL and the exact browser argument vector). The current
workspace-check results are shown in the table above.

### Settings navigation, language preference and root history (2026-11-23)

This change added the left navigation bar to the settings dialog, an Appearance
page with the persisted language preference, and the recent-root drop-down in
the server root field. The automated results on the verification machine were:

- `cargo fmt --all -- --check` → exit 0.
- `cargo clippy --workspace --all-targets --locked --offline -- -D warnings` →
  exit 0.
- `cargo test --workspace --locked --offline` → **219 passed, 0 failed,
  1 ignored** (3 build-support, 61 core unit, 29 RRQ integration, 15 daemon unit,
  5 CLI integration, 105 GUI, 1 doctest).
- `cargo build --workspace --release --locked --offline` → exit 0, **108.60 s**;
  GNU x64 `tftpd-r-server.exe` **1,063,936 B**, `tftpd-r.exe` **9,184,256 B**
  (8.76 MiB), +147,456 B (+1.63 %) over the 0.3.1 GUI baseline (9,036,800 B).

The startup language preference was exercised headlessly with an isolated
`APPDATA` and a hand-written `ui-prefs.txt`:

| `language=` | `--smoke-test` output |
| --- | --- |
| `zh-CN` | `language=zh_CN language_pref=zh-CN tagline=Rust TFTP 服务端 theme=system` |
| `en` | `language=en language_pref=en tagline=Rust TFTP server theme=system` |
| `system` (host locale zh-CN) | `language=zh_CN language_pref=system tagline=Rust TFTP 服务端 theme=system` |

The dialog layout was checked by launching the debug build with
`TFTPD_R_GUI_PREVIEW=settings` under an isolated `APPDATA` and capturing the
window with `PrintWindow`:

- The Server page shows the left navigation (服务端 selected), the existing
  server fields, the history icon next to 浏览…, and the Cancel/Save footer.
- The Appearance page lists Theme (跟随系统/浅色/深色) and Language
  (跟随系统/English/简体中文) with the restart hint; the footer is a single 关闭
  button.
- Follow-up copy trimming removed the page intro paragraphs, the read-only
  footer note, the history/picker footer explanations and the long root-menu
  hint; the card is now 780 × 500 px and both pages still fit without clipping
  at the 1120 × 780 window used for the captures.
- The history drop-down lists the recent directories from `recent-dirs.txt`;
  selecting one fills the root field and shows the inline
  “已选择目录，点击“保存设置”后生效。” reminder without closing the dialog.
- Clicking English on the Appearance page wrote `language=en` to `ui-prefs.txt`
  (verified by reading the file) and the next `--smoke-test` start reported
  `language=en`, proving the restart-based application path.
- Both light and dark palettes were checked during the change; the Readme
  screenshot was replaced with the final light Server page. Real
  mouse/keyboard/IME input, other DPI settings and the Linux GUI remain **not
  verified** on this machine.

### Single-instance prompt and activation handshake (2026-11-24)

This change added the startup detection, the three-way prompt, `--new-instance`
and `--activate-only`. Automated results on the verification machine:

- `cargo fmt --all -- --check` → exit 0.
- `cargo clippy --workspace --all-targets --offline -- -D warnings` → exit 0.
- `cargo test --workspace --offline` → **231 passed, 0 failed, 1 ignored**
  (3 build-support, 61 core unit, 29 RRQ integration, 15 daemon unit, 5 CLI
  integration, 117 GUI, 1 doctest).
- `cargo build --workspace --release --offline` → exit 0, **75.9 s**; GNU x64
  `tftpd-r-server.exe` **1,063,936 B** (unchanged), `tftpd-r.exe`
  **9,233,408 B (8.81 MiB)**, +43,520 B (+0.47 %) over the modal-scrim tree.

The file protocol was exercised end-to-end with an isolated `APPDATA`
(`target\si-test-appdata`, so the real profile was untouched) and the debug
build:

- First launch: created `TftpdR\instance-<32 hex>.lock`; its modification time
  advanced every 3 s, proving the UI-timer heartbeat runs.
- Second launch (same `APPDATA`): stayed alive with the prompt window, created
  **no second lock**, and left the first panel's lock alone. A third launch
  with `--new-instance` did add a second lock file, so two panels coexist and
  the prompt is offered again by the next normal launch.
- `tftpd-r --activate-only` against the running panel: the owner claimed
  `activate-request-*.req`, wrote `activate-ack-*.ack`, and the requester exited
  in **0.217 s** with both transient files removed. Without a running panel it
  printed `no running panel to activate` and exited in <0.1 s.
- A request whose deadline had already passed was removed without an
  acknowledgement (also covered by unit test), so a cancelled launch cannot wake
  the panel later.
- Crash residue: a force-killed panel leaves its lock behind; the next launch
  treats it as live for up to 15 s (documented, ADR 0017) and "New instance"
  still works, so the prompt is never a dead end.
- The prompt layout itself could **not** be visually confirmed on this machine:
  the desktop is not attached to the interactive session (`GetForegroundWindow`
  is 0 and a full-screen capture is black), so this run proves the state
  machine and the window/UIA existence (`TftpdR · TFTP 服务端` window found via
  UI Automation) but not the rendered pixels, mouse clicks or the
  `set_minimized(false)`/`show()` foreground behaviour. Those need a desktop
  session and are listed under "Not verified" below.

### Tray icon, close choice and standalone prompt (2026-11-24)

This change added the close-time three-way choice, the Windows notification-area
icon, and the standalone `InstancePromptWindow` (ADR 0018). Automated results on
the verification machine:

- `cargo fmt --all -- --check` → exit 0.
- `cargo clippy --workspace --all-targets --offline -- -D warnings` → exit 0.
- `cargo test --workspace --offline` → **235 passed, 0 failed, 1 ignored**
  (3 build-support, 61 core unit, 29 RRQ integration, 15 daemon unit, 5 CLI
  integration, 121 GUI, 1 doctest).
- `cargo build --workspace --release --offline` → exit 0. The first build after
  enabling `system-tray` took **71.31 s**, the close-path code rebuild
  **59.88 s**, and a no-op incremental rebuild **0.76 s**. The 0.4.0
  version-bump plus settings-action placement rebuild took **6m14s**. GNU x64
  `tftpd-r-server.exe` is **1,063,936 B** (unchanged); `tftpd-r.exe` is
  **9,310,720 B (8.88 MiB)**, +77,312 B (+0.84 %) over the single-instance tree
  (9,233,408 B) and +273,920 B (+3.03 %) over 0.3.1 (9,036,800 B).
- `target\release\tftpd-r.exe --smoke-test` → exit 0, printed
  `language=zh_CN language_pref=system translation=ok tagline=Rust TFTP 服务端
  theme=system dark=true`. The lazy tray creation means the smoke run does not
  touch `Shell_NotifyIconW` at startup.
- A Linux cross-check (`cargo check --workspace --target
  x86_64-unknown-linux-gnu`) was attempted after enabling the global
  `system-tray` feature. It fetched and started compiling the new crates but
  stopped in `yeslogic-fontconfig-sys` because this Windows host has no Linux
  pkg-config sysroot; the Linux GUI therefore remains **not built or run** here
  (CI on `ubuntu-latest` is the gate for that target).

The four new GUI tests cover `server_is_active` (only `Starting`/`Running` ask
before closing), the tray menu's Show/Quit shape, the close prompt's three
translated choices/callbacks and the fact that `InstancePromptWindow` is a
`Window` outside `AppWindow`. The translation catalogue tests include the new
`@tr(...)` strings.

Tray registration and the close flow could **not** be exercised by the automated
agent session: the desktop is not attached to that session (`GetForegroundWindow`
is 0 and a full-screen capture is black), and an earlier startup-time tray
creation attempt logged `Shell_NotifyIconW(NIM_ADD) failed`. The implementation
therefore creates the tray lazily while the main window is still visible and
hides the window on the next tick. After the build was handed over, the
**operator manually verified** the tray icon, menu/left-click restore, Alt+F4
close prompt, background hide/restore, `--activate-only`/second-launch restore
and the updated settings actions on the real Windows desktop. Automated
screenshot/PrintWindow capture of the tray notification area itself is still not
available in this session.

### Settings action placement (2026-11-24, 0.4.0)

The settings dialog previously had a card-wide footer below a divider, and its
buttons changed from Cancel/Save settings to Close when switching to the
Appearance page. That made page-specific actions look detached from the settings.
The actions now live inside the right-hand content pane of each page; the
card-wide divider was removed:

- Server page: Cancel and Save settings at the bottom-right of the content pane.
- Appearance page: Close in the same content placement; theme/language still
  apply immediately.

Verification on this machine:

- Captured the Server and Appearance pages with
  `.bootstrap\gui_capture.ps1` (release `tftpd-r.exe --preview settings`, isolated
  `APPDATA`, `PrintWindow=True`, 1120×780). Both captures show the action buttons
  inside the content pane; no card-wide footer divider remains.
- Replaced `docs/screenshots/settings-zh-light.png` with the new 780×500 crop.
- The operator confirmed the placement on the real desktop. This is a visual
  check; no unit test asserts the layout.

The `0.2.0` release artifacts built on the verification machine measured
`tftpd-r.exe` ≈ 2.07 MiB (2,174,976 bytes) and `tftpd-r-gui.exe` ≈ 12.81 MiB
(13,430,272 bytes, thin LTO and symbols stripped). After the size-first release
profile (ADR 0010) the same tree produced `tftpd-r.exe` **1,245,184 bytes
(1.19 MiB)** and `tftpd-r-gui.exe` **8,734,208 bytes (8.33 MiB)** — 42.7 % and
35.0 % smaller. Embedding the Windows icon resource (ADR 0011) adds 112,640
bytes to each. The GUI root-memory/log/state work and the later save hint,
diagnostics and portable fallback brought the measurements to
**1,357,824 bytes (1.29 MiB)** for the daemon and **8,980,480 bytes (8.56 MiB)**
for the GUI (the pre-warmed picker added 22,016 bytes to the GUI; the 2026-11-22
log-level drop-down and unified header added another 49,152 bytes). The
language/theme work (ADR 0015: the bundled `zh_CN` catalogue, the second palette
and the theme probe) brings the GUI to **9,036,288 bytes (8.62 MiB)**, +55,808
bytes (+0.62 %); the daemon stayed at 1,357,824 bytes at that point. ADR 0016
then removed `tracing-subscriber`'s `env-filter` (and with it the `regex`
engine) from the daemon: it now measures **1,063,936 bytes (1.01 MiB)**, 293,888
bytes (−21.6 %) below the previous baseline. The GUI was unchanged at that point
(**9,036,288 bytes (8.62 MiB)**) because it has no `tracing` subscriber. The
settings-navigation/persisted-language/root-history work raises the GNU x64 GUI
to **9,184,256 bytes (8.76 MiB)**, +147,456 bytes (+1.63 %) over 0.3.1; the
daemon stayed at 1,063,936 bytes. The About-link/modal-scrim tree measured
**9,189,888 bytes (8.76 MiB)**, and the single-instance prompt plus its
translated strings bring the GUI to **9,233,408 bytes (8.81 MiB)**, +43,520
bytes (+0.47 %); the daemon is still 1,063,936 bytes. The tray/close-choice
work brings the GUI to **9,310,720 bytes (8.88 MiB)**, +77,312 bytes (+0.84 %)
over the single-instance tree and +273,920 bytes (+3.03 %) over 0.3.1; the
daemon is unchanged. The
attribution came from an unstripped build inspected with `nm --demangle` over
the COFF symbol table (see the fifteenth run below). These figures
are informational only; they are not an acceptance criterion and not a promise
for other machines/toolchains.

The suite also runs on `ubuntu-latest` in CI. One core unit test
(`prefix_confusion_is_rejected_by_component_comparison`) therefore has a
Windows and a Unix variant, so the component-comparison invariant is checked on
both platforms instead of only where `C:\` paths are meaningful.

### Default block-size cap and settings drop-down (2026-11-25, ADR 0019)

The daemon and panel now default `block_size` to the RFC 2348 maximum (65,464)
instead of 512, and the panel's free-text field became a drop-down whose first
entry is **Default (65464)**. Verified on this machine (Windows 11, Rust 1.100.0
GNU):

- `cargo test -p tftpd-r-core --offline`: 62 unit, 30 RRQ integration and 1
  doctest passed. `default_cap_accepts_the_protocol_maximum_blksize` runs a real
  loopback transfer of 70,000 bytes with `blksize=65464` (blocks 65,464 +
  4,536); `blksize_is_clamped_to_server_maximum` now pins a 512 cap and requests
  1024, so clamping is still proven.
- `cargo test -p tftpd-r-gui-slint --offline`: 124 passed, 1 ignored. New:
  `the_block_size_dropdown_defaults_to_the_protocol_maximum` (the default entry
  is `Default (65464)`, presets descend and do not repeat it),
  `the_block_size_dropdown_keeps_a_configured_value_that_is_not_a_preset`
  (1400 stays an entry between 1468 and 1024; a value absent from the list falls
  back to index 0) and
  `the_block_size_dropdown_labels_the_default_in_the_startup_language`.
- The `.po` catalogue consistency, `.slint` English-source and translated-`Text`
  checks pass with the new "Clients may negotiate up to this cap." string and
  the Default label.
- Visual check on this machine's 192 DPI session with
  `.bootstrap\gui_capture.ps1` (release `tftpd-r.exe`,
  `TFTPD_R_GUI_PREVIEW=settings`, `PrintWindow`), 2240×1560 physical:
  - Dark theme: the settings page shows "最大块大小 [默认 (65464) ▾]" with the
    hint "客户端可在该上限内协商块大小。"; a synthetic click on the trigger opened
    the list (Default checked, then 32768…512); a second click on **1468** closed
    the list and changed the trigger to "1468".
  - Light theme: the same open list renders with the light palette; no hard-coded
    colour showed through.
  - The captures are local, git-ignored files under `.bootstrap/shots`; they are
    evidence of rendering, not a design sign-off.
- Not verified here: saving through the panel and the resulting server restart
  on a desktop, and the post-change UEFI transfer timing (see the UEFI note
  under manual verification).

The GNU x64 release binaries measure **1,063,936 B (1.01 MiB)** for
`tftpd-r-server.exe` (unchanged) and **9,363,968 B (8.93 MiB)** for `tftpd-r.exe`
(+53,248 B, +0.57 % over the 0.4.0 9,310,720 B) for the new drop-down and
strings. The build took 69 s.

### Automatic start with the panel (2026-12-14, ADR 0020)

The Server page gained a default-on "Start the TFTP server when the panel opens"
preference (`auto-start=` in `ui-prefs.txt`) plus the `launched` marker in
`ui-state.txt`. The combined tree with the block-size change was verified on
this machine (Windows 11, Rust 1.100.0 GNU):

- `cargo test --workspace --offline`: 246 passed, 1 ignored (see the top
  section for the per-crate split). New: 4 `user_state` tests and 2 `main`
  tests. `auto_start_requires_every_startup_condition` pins the all-of rule
  (preference, previous launch, usable config file, servable configuration,
  closed setup dialog, no pending second-launch prompt, no development run) and
  `only_a_servable_configuration_is_auto_started` rejects the empty GUI root, a
  vanished root, port 0 and a failed `ServerConfig::validate`.
- The `.po` catalogue (`Start the TFTP server when the panel opens` and
  `Only applies after the first start and when the configuration is valid.`) and
  the translated `Text` messages pass the catalogue/English-source/placeholder
  checks.
- `--smoke-test` still exits 0 and prints the language/theme line; it does not
  create or consume `ui-state.txt`.
- End-to-end launch probes with the release `tftpd-r.exe`, a temporary `APPDATA`
  and a temporary working directory containing a valid `config.toml`
  (`127.0.0.1:16969`, existing root):
  - **First launch** (empty profile): the panel stayed up, `last-root.txt` was
    not created, nothing listened on UDP 16969 (`netstat -ano -p UDP`) and a
    TFTP RRQ for `hello.bin` got no answer — the first-launch gate holds even
    with a valid `config.toml`.
  - **Second launch** (same profile, `launched=true`): UDP 16969 was bound,
    `last-root.txt` was written and a real RRQ returned the file payload
    (`hello tftp`), so the automatic start uses the saved configuration.
  - **`auto-start=false`**: no UDP listener and no RRQ answer; the panel still
    started normally.
  - **Invalid configuration** (root directory replaced by a missing path): no
    listener and no RRQ answer; the panel stayed up with its error path instead
    of falling back to another port or address.
- GNU x64 release: `tftpd-r-server.exe` unchanged at 1,063,936 B;
  `tftpd-r.exe` 9,382,400 B (+18,432 B, +0.20 % over the 9,363,968 B
  block-size tree). Build took 90.03 s.
- **Not verified here:** the settings checkbox's visual layout at the test DPIs,
  Cancel restoring the checkbox, and the interactive second-launch prompt
  (showing the running panel / starting a new instance / cancelling). Those need
  an interactive desktop session; the decision function, the state file and the
  two-launch start path are covered above.

## CI and release verification (GitHub Actions)

The repository is public at
[github.com/greyskysoul/tftpd-r](https://github.com/greyskysoul/tftpd-r).
`.github/workflows/ci.yml` runs on every push; `.github/workflows/release.yml`
runs on a `v*` tag, or manually without publishing.

| Run | Result |
| --- | --- |
| CI on 2026-11-20 ([44681897220](https://github.com/greyskysoul/tftpd-r/actions/runs/44681897220)) | Pass: fmt, clippy `-D warnings` and `cargo test --workspace` on `windows-latest` (MSVC) and `ubuntu-latest` (GNU); GUI `cargo check` on Windows |
| Release dry run ([44681934004](https://github.com/greyskysoul/tftpd-r/actions/runs/44681934004)) | Pass: the same test gate, then all four targets built and packaged; the publish job was correctly skipped for a non-tag run |
| `v0.1.0` release ([44684633030](https://github.com/greyskysoul/tftpd-r/actions/runs/44684633030)) | Pass: [release published](https://github.com/greyskysoul/tftpd-r/releases/tag/v0.1.0) with four archives plus `SHA256SUMS` |
| CI for the `0.2.0` release commit ([44719058814](https://github.com/greyskysoul/tftpd-r/actions/runs/44719058814)) | Pass: fmt, clippy `-D warnings`, `cargo test --workspace` and the release build on `windows-latest` (MSVC) and `ubuntu-latest` (GNU); GUI `cargo check` on Windows |
| `v0.2.0` release ([44719989555](https://github.com/greyskysoul/tftpd-r/actions/runs/44719989555)) | Pass: [release published](https://github.com/greyskysoul/tftpd-r/releases/tag/v0.2.0) with four archives plus `SHA256SUMS`; GitHub's SHA-256 digest for every archive matches the attached checksum file |
| `v0.2.1` release ([44882456726](https://github.com/greyskysoul/tftpd-r/actions/runs/44882456726)) | Pass: the MSVC/Linux test gate, all four native builds and the [GitHub Release](https://github.com/greyskysoul/tftpd-r/releases/tag/v0.2.1); the downloaded x64 MSVC archive matches `SHA256SUMS`, and its executables were run (see the seventh run below) |

The first `v0.2.0` tag run ([44718170093](https://github.com/greyskysoul/tftpd-r/actions/runs/44718170093))
failed before building anything: Linux clippy reported `DISCOVERY_TIMEOUT` and
`run_with_timeout` as dead code because `src/netif.rs` used them only in the
Windows discovery path. They are now `#[cfg(windows)]`; the fixed commit passed
the CI run above and the tag was moved to it. The failed run published no
release and no artifacts.

What CI proves, and what it does not:

- The suite passes with the **MSVC** toolchain (`x86_64-pc-windows-msvc`) and on
  Linux (GNU). The hand-verified build documented above is the GNU one; in
  addition, the published x86_64 MSVC `v0.2.1` executables were downloaded and
  exercised for `--version`, `--help`, `--smoke-test` and a 5,000-byte daemon
  transfer (seventh run below).
- `aarch64-pc-windows-msvc` and `aarch64-unknown-linux-gnu` are built on native
  arm64 runners and packaged, but no test is executed there and no arm64 binary
  has ever been run.
- Archive contents were inspected for a `v0.1.0` Windows and a Linux artifact:
  each holds `tftpd-r`, `tftpd-r-gui`, `config.example.toml`, `README.md`,
  `LICENSE-MIT` and `LICENSE-APACHE`.
- The published `v0.1.0` `SHA256SUMS` was verified against a downloaded asset
  (`tftpd-r-0.1.0-aarch64-pc-windows-msvc.zip`, SHA-256 starting `8ee455c6`); it
  matched. For `v0.2.0` the four archives were not downloaded again — large
  asset downloads stalled in the release session — but the SHA-256 digest
  reported by the GitHub API for each of them matches the attached
  `SHA256SUMS`, so the published bytes are the checksummed bytes. The `v0.2.0`
  archive contents and binaries were therefore not re-executed after download.

Archive and binary sizes in the `v0.1.0` release: Windows x64 zip 7.09 MiB,
Windows arm64 zip 6.76 MiB, Linux x64 tar.gz 9.19 MiB, Linux arm64 tar.gz
8.77 MiB. Uncompressed MSVC x64 binaries are `tftpd-r.exe` 2.28 MiB and
`tftpd-r-gui.exe` 13.36 MiB; Linux arm64 `tftpd-r` is 1.94 MiB and
`tftpd-r-gui` 15.76 MiB. They differ from the GNU numbers recorded above because
the toolchain and platform differ. The `v0.2.0` archives are Windows x64 zip
7.27 MiB, Windows arm64 zip 6.92 MiB, Linux x64 tar.gz 9.33 MiB and Linux arm64
tar.gz 8.90 MiB.

Test breakdown from `cargo test --workspace`:

| Target | Tests | What is covered |
| --- | --- | --- |
| `tftpd-r-core` unit tests (`src/lib.rs` target) | 61 | codec round-trips (including the exact no-option RRQ wire form) and malformed/oversized packets; option negotiation ranges, duplicates and clamping; configuration defaults/ranges/TOML errors, unknown and legacy keys, bind list emptiness/limit/multicast/broadcast rejection, wildcard collapsing and duplicate removal, shared-port summary; privileged-port bind classification and the non-forcing hint; path sandbox traversal, device names, legacy root-prefix mapping and root-directory rejection, symlink/reparse rejection, size limits; event ring drop/sequence/clear; error-code mapping |
| `tftpd-r-core` integration `tests/rrq.rs` | 29 | real loopback UDP server and client: small/exact-multiple/empty files, missing file, traversal, legacy `/file` and `\file` requests, root-prefixed traversal rejection, `blksize`/`tsize`/`timeout` negotiation, clamping, invalid option, duplicate ACK, retransmission, unknown TID ERROR 5, duplicate RRQ resend without a new session, WRQ rejection, netascii rejection, unknown mode/malformed/oversized datagrams, size limit, concurrent transfers, lifecycle events, shutdown cancellation, idempotent stop, retry exhaustion, **block-number wrap 65535 → 0** with `blksize = 8` (65,537 blocks); multiple listeners on one resolved port (IPv6 checked when available), wildcard collapsing to one listener, and an unbindable address aborting the whole start |
| `tftpd-r-daemon` unit tests | 9 | CLI parsing/defaults/overrides, parsed embedded example template safety/validity, config loading errors, unknown fields, override validation, status-channel failure path |
| `tftpd-r-daemon` integration `tests/cli.rs` | 5 | binary `print-default-config` equals `config.example.toml`; `check-config` success/missing file/uploads-rejected exit code 2; `serve` refuses invalid config with exit code 1; `serve` stays running with a valid config |
| `tftpd-r-gui-slint` unit tests | 97 | embedded controller start/stop, double-start rejection, invalid root, asynchronous restart (old server → new config), failed-restart error reporting and the no-stale-`Running`-after-stop guarantee; recent-root ordering, de-duplication, cap, persistence, canonicalisation, stale-directory cleanup and clearing the state file; one-time setup-flag persistence and read-only-profile tolerance; interface-address parsing/filtering/sorting; folder-selection validation and the warm picker's `PICK:` reply parsing/UTF-8 path handling; address picker model (two permanent entries, selected-but-undiscovered addresses preserved, duplicate removal, summaries) and the exclusive/sticky/fallback "All networks" toggle rules; first-run all-network defaults; idle auto-restart with a real embedded server, deferral while a transfer is tracked, unchanged configuration and a deliberate stop; status-bar address summary and leaf-directory name; newest-first 500-row log-model bound under a 501-entry flood; startup-language mapping (Simplified vs Traditional Chinese, other languages, missing locale), the localised `Text` messages, translation-catalogue coverage/unused entries/placeholders, English-only `.slint` sources, theme-mode parsing and persistence, BOM-tolerant state files, the platform theme parsers and the watcher |
| `tftpd-r-core` doc test | 1 | crate-level usage example compiles |

The block-wrap test transfers 65,537 blocks in roughly 3–4 seconds on the
verification machine.

### Current automated-test gaps and improvement order

These are known limits of the recorded suite, not claims that a test failed:

1. **Clock control:** timeout tests use real timers (typically 1 s), not paused
   Tokio time. Keep them deterministic; consider a small clock abstraction or
   paused-time tests only where it reduces runtime/flakiness without weakening
   real UDP coverage.
2. **Packet-loss coverage:** packet loss is not injected with a proxy;
   retransmission is tested by withholding ACKs deterministically. A controlled
   loss/reorder harness is a future improvement, not currently implemented.
3. **Input-space exploration:** codec checks are table-driven and boundary
   focused; no fuzz/property-testing harness is recorded. Add one only after
   reviewing its toolchain, CI runtime, dependency/license impact, and seed
   corpus. Preserve deterministic regression cases for every discovered issue.
4. **GUI/event load:** the new regression test calls the log-model insertion path
   501 times and verifies its 500-row cap/order; it does not flood `EventBus`,
   measure renderer/UI-thread responsiveness, or exercise rendering/input end to
   end. Add a bounded event-load test only if it can assert a stable resource or
   latency contract; otherwise retain it as a target-machine acceptance check.
5. **Platform/manual boundaries:** real TFTP clients, GUI mouse/IME, native
   dialogs, DPI/font/accessibility, Linux desktop execution, LAN/firewall, and
   downloaded release-binary execution require the target matrix below. A
   `cargo check` or synthetic window message is not a substitute.

The 147-test result is the original 0.2.0 baseline. The suite briefly reached 148
after the GUI log-bound regression test, then was reduced to 145 by consolidating
or removing three redundant test functions while retaining their unique
assertions. This is not a requirement to add low-value tests merely to increase
the count. New tests should protect an invariant or close a named gap, and their
actual result must be recorded after execution.

## Manual end-to-end verification performed

### UEFI firmware TFTP client (2026-11-25, operator-reported)

- The operator used a real machine's **UEFI firmware TFTP client** to download
  the kernel image from this server. The kernel downloaded and booted, and the
  operator described the behaviour as basically stable.
- The transfer was reported as **slow**. The cause identified in ADR 0019 is the
  old 512-byte cap clamping the block size the firmware requested; the agent
  session has no such target, so this is not an automated test result.
- **Not recorded**: firmware/client name and version, server build/commit,
  kernel size, SHA-256, and the transfer time. The post-change re-test must
  capture them; this note alone is not a complete interop record.

1. **Daemon + real UDP client.**
   - Built `target/debug/tftpd-r.exe`.
   - Started `tftpd-r serve --config <temp config>` with
     `bind_address = "127.0.0.1:0"` and a 5,000-byte file `image.bin`.
   - A raw UDP TFTP client (Python, 512-byte `octet` RRQ, sequential ACKs)
     downloaded the file **as `/image.bin`**, i.e. with the legacy root prefix
     that the user's old client sends, and the bytes matched exactly.
   - Sent `CTRL_BREAK_EVENT` to the daemon process group: it logged
     `shutdown requested signal=Ctrl-Break` and `TFTP server stopped`, and exited
     with code 0.
   - This exercises CLI parsing, config loading, socket binding, RRQ, events,
     logging, signal handling and graceful shutdown together.
2. **GUI smoke run (debug and release).**
   - `target/debug/tftpd-r-gui.exe --smoke-test` and
     `target/release/tftpd-r-gui.exe --smoke-test` create the Slint window, run
     the 200 ms UI timer, and quit after 1.5 s.
   - Observed: both exited with code 0, no stderr output or panic. This verifies
     the winit/software-renderer backend initialises and the generated UI
     compiles and instantiates on this machine.
   - It is **not** a substitute for interactive acceptance by a person.
3. **GUI panel after the redesign (manual, 2026-11-20).**
   - Launched the debug panel on the verification desktop at the system scale
     factor (the frameless client was 1120×780 logical / 2240×1560 physical,
     i.e. 2×). Chinese labels rendered with the system font; the Material icon
     path data rendered as vectors.
   - The frameless window shows the custom title bar integrated with the dark
     toolbar: app name, drag area and minimize / maximize-restore / close
     buttons, plus a one-pixel dark window frame. Maximize and restore through
     the title-bar button were confirmed with `IsZoomed`, minimize with
     `IsIconic(true)` followed by an external `SW_RESTORE`, and the close button
     exited the process with code 0 (the normal window-close shutdown path).
   - Checked the idle and running toolbars: the service-status chip is the first
     element, grey with 已停止 while stopped and green with 运行中 after starting.
     启动 is enabled and 停止 greyed out while stopped; after starting, the
     primary button becomes 重启 with the restart icon and 停止 becomes enabled.
     The bind address and absolute root path are shown in the bottom bar.
   - Occupied UDP 6969 with a separate process, started the server and observed
     the failure state: the chip turns red with 启动失败, the log records the bind
     error, and the bottom-left status bar shows the error detail instead of the
     read-only hint.
   - Opened the settings dialog: all five fields showed the current
     configuration, the focus border appeared on the clicked field, and the
     disabled upload checkbox rendered. The inline error box layout was checked
     by temporarily injecting an error string (the field could not be edited
     with synthetic key messages); the dialog grows from 448 px to 500 px so the
     footer is not clipped. Opened the About dialog: version, feature summary and
     icon attribution are visible. The About copy was trimmed after that run
     (one implementation-focused feature row removed, wording simplified); that
     edit was verified by `cargo build --release` and `--smoke-test` (exit 0)
     only — the card is a fixed 560×440 px with a vertical stretch spacer, so
     the shorter content cannot clip the footer, but no screenshot was re-taken.
   - Seeded two recent roots through a workspace-scoped `APPDATA` (the test
     harness cannot write the real profile directory under the agent sandbox),
     opened the root drop-down from the status bar and selected the second
     directory. The status bar and the log updated, and starting the server
     afterwards served `other.txt` from the new root. Opening, dismissing by
     clicking outside and reopening the drop-down was repeated to confirm the
     press-based open/dismiss handling.
   - Started a raw 512-byte-block TFTP client for a 2 MiB file: the transfer row
     showed file, peer, a live progress bar, `1.09 MiB / 2.00 MiB` and
     `传输中`; after completion the row disappeared and the log recorded
     `传输完成 …（2.00 MiB），耗时 22.6 秒`. A later 22-byte request also
     succeeded after a restart.
   - Clicked 重启 while running: the log recorded `正在重启服务` followed by
     `服务已就绪`, and the server accepted a new download afterwards.
   - The window was inspected through `PrintWindow` captures. Clicks were
     injected as window messages because this agent session has no interactive
     desktop input; this verifies the Slint handlers and state transitions, but
     it is not a substitute for a person clicking with a real mouse.

### 0.2.0 changes (2026-11-20, second run)

- **No console window.** Both binaries were checked at the PE-header level:
  `tftpd-r-gui.exe` has subsystem 2 (Windows GUI), `tftpd-r.exe` has subsystem 3
  (console). Debug and release `--smoke-test` still exit 0 with empty stderr, so
  the windowed subsystem did not break startup or shutdown.
- **Multi-listener daemon.** A temporary config with `port = 0` and
  `bind_addresses = ["127.0.0.1", "192.168.3.17"]` started the daemon; the log
  reported both listeners on the same resolved ephemeral port; a raw UDP client
  downloaded a 5,000-byte file as `/image.bin` from **each** address with
  identical bytes; Ctrl-Break produced `TFTP server stopped` and exit code 0.
- **GUI status bar / settings / picker.** `PrintWindow` captures of the panel at
  2× DPI showed: the stray horizontal line no longer crosses the status bar (the
  border is pinned with explicit `x`/`y`), the status bar shows `tftp-root` (last
  path component) instead of the absolute path, and the settings dialog with the
  new port field, 绑定地址 picker, 浏览… button and transfer limits. Opening the
  picker (`TFTPD_R_GUI_PREVIEW=picker`, a development-only environment variable)
  showed `全部网络 (0.0.0.0)`, `本地回环 (127.0.0.1)`, `192.168.3.17` and two
  global IPv6 addresses discovered through the .NET `NetworkInterface` API.
  `Get-NetIPAddress` is denied in this agent sandbox (WMI/CIM access), which is
  why discovery uses the .NET API instead.
- **Progress bar and transfer log.** The progress fill and the status-bar border
  shared the same centring bug; both now pin `x`/`y`. The table was rendered with
  two synthetic rows (`TFTPD_R_GUI_PREVIEW=transfer`) and the capture shows the
  blue fill anchored at the left edge (55 %) and an indeterminate row with an
  empty track and `—`, so the fill no longer grows from the middle. A new real
  transfer in the panel was not run in this session (the earlier run above
  already recorded the live progress row and the `开始传输` / `传输完成` log
  lines). Completion logging was additionally made unconditional so a finished
  transfer always leaves a log line.
- **Not re-verified:** clicking with a real mouse, the native folder dialog, the
  bind-failure hint in the GUI, and a real multi-NIC selection. Synthetic mouse
  input does not reach this winit window under the agent sandbox, so the dialogs
  were opened through the preview variable instead of a click.

### Product icon and header palette (2026-11-20, third run)

- **Icon artwork.** New master `crates/tftpd-r-gui-slint/ui/icons/app-icon.svg`:
  the Material `dns` glyph in `#fafafa` on a `#263238` rounded square (radius
  56/256) with a soft top-light sheen. The `dns` path data is the same string as
  `Icons.dns`. Edge/Chromium cannot start inside the agent sandbox (its
  multi-process model needs named pipes), so the SVG was rasterised in-process
  with WPF; the rasteriser asserted the parsed glyph bounds (3,3)–(21,21) so a
  mangled path could not silently produce a wrong icon. Exports: `app-icon.png`
  (256 px), `app-icon.ico` (16–256 px) and `app-icon-128.rgba` (raw pixels for
  the window icon).
- **Window and task-bar icon.** The panel uploads the embedded RGBA buffer
  through `Window.icon` and the running window was probed with `WM_GETICON`:
  ICON_SMALL and ICON_SMALL2 return a **128x128** icon whose pixels match
  `app-icon.png` (ICON_BIG stays 0 for this window, which is why the probe reads
  the small icon too).
- **Header palette.** `PrintWindow` captures at 1x show the title bar and the
  toolbar as one flat `#37474f` block with a `#2b3a41` divider between the rows,
  the `#263238`/`#fafafa` brand mark at 22 px on the left of the title bar
  (previously a 20 px `#2563eb` badge), the toolbar icons/labels on the
  blue-grey tints and the About dialog's 54 px mark. Panel surfaces carry no
  gradients except the product mark's icon sheen, added on 2026-11-23 (see
  the twenty-first run below); the exported icon files always had it.
- **Failure mode found and removed in this run.** Embedding the icon with
  `slint_build::EmbedResourcesKind::EmbedForSoftwareRenderer` makes the Slint
  compiler pre-render glyphs at build time, which left every Chinese string and
  every runtime log line blank in the panel. The build keeps the default embed
  mode and passes the icon as a pixel buffer instead
  (`crates/tftpd-r-gui-slint/build.rs`, `app_icon()` in `src/main.rs`).
- **Smoke tests.** `tftpd-r-gui --smoke-test` exits 0 with empty stderr and empty
  stdout in both the debug and the release build after the change.
- **Not verified in this session:** the window controls (minimize / maximize /
  close) are not visible in any capture here — the same holds for the unmodified
  `main` build captured in the same session, so it is a property of this agent
  desktop, not of the change: it reports 200 % scaling on a 1560x1040 physical
  screen, so the 1120x780 *logical* window is laid out larger than its window and
  the right/bottom edges are clipped. Captures therefore used
  `SLINT_SCALE_FACTOR=1` plus a forced window size. Real mouse interaction with
  the new palette, other DPI scales and the Windows Explorer `.exe` icon were not
  exercised.

### GUI first-run, address picker, history clear and idle auto-restart (2026-11-20, fourth run)

The panel was built in debug mode and run with an isolated `APPDATA` so every
scenario started from a fresh profile. `SLINT_SCALE_FACTOR=1` was set because
this agent desktop reports 200 % scaling; captures are `PrintWindow` images.

- **First run.** With no `config.toml` in the working directory, the settings
  dialog opened automatically on startup. The bind summary showed
  `全部网络 (0.0.0.0)`, the status bar showed `0.0.0.0:69`, and the activity log
  contained the first-run hint. `ui-state.txt` was created with
  `setup-shown=true`; a second launch with the same profile showed the main
  window without the dialog. A fresh profile with a **valid** `config.toml`
  started on the main window and did not create `ui-state.txt`.
- **Address picker.** Clicks were posted as window messages (the method used in
  the earlier runs; this time they reached the window). Starting from
  "全部网络" selected: clicking `192.168.3.17` cleared the wildcard; clicking
  `127.0.0.1` then added it (summary `本地回环 (127.0.0.1)、192.168.3.17`);
  clicking "全部网络" cleared both; clicking "全部网络" again kept it checked;
  unchecking the last specific address (127.0.0.1) selected the wildcard again.
  Every state was checked in a capture; no capture showed an empty selection.
- **Clear history.** With two seeded recent roots, the drop-down showed the new
  清空 button next to the close button. Clicking it removed
  `recent-dirs.txt`, logged `最近使用的根目录已清空。`, rendered the empty-state
  hint and disabled the button. The configured root in the status bar did not
  change.
- **Idle auto-restart.** A temporary `config.toml` (`port = 56971`,
  `bind_addresses = ["127.0.0.1"]`, `root_dir = "share1"`) plus two directories
  was used. Starting the server and then selecting `share2` in the drop-down
  logged `根目录已切换为 …share2；当前无进行中的传输，正在自动重启服务。`
  followed by `服务已就绪：监听 127.0.0.1:56971，根目录 …share2。`. A raw UDP
  client downloaded `two.txt` (5 bytes) from `share2`; `one.txt` (only in
  `share1`) returned `ERROR File not found`. The status bar showed the new root
  and the toolbar returned to 运行中.
- **No restart during a transfer.** A slow raw client (512-byte blocks, 20 ms
  between ACKs, 256 KiB file) kept one transfer active. Selecting `share2`
  logged the warning `根目录已切换为 …share2；有 1 个进行中的传输，未自动重启，
  稍后请手动重启。`; the server stayed on `share1` and the transfer row kept
  progressing (80.3 % captured after the switch, 90 % later). The test client
  itself timed out near the end of that deliberately slow transfer; the panel
  never restarted or dropped the session during the observation window.
- **Not verified in this run:** real mouse hardware (the posted messages are
  synthetic), keyboard/IME editing of the dialog fields, other DPI scales, and
  the native folder dialog. The file transfer used the in-repo raw Python client,
  not an external TFTP implementation.

### Release size optimization (2026-11-21, fifth run)

The release profile was changed to reduce the shipped binary size without
changing features, dependencies, UI code or protocol behaviour (ADR 0010).
Every candidate was a full `cargo build --workspace --release --offline` of the
same tree on the documented GNU x64 toolchain; sizes are file lengths of
`target/release/tftpd-r*.exe`:

| Profile | Daemon | GUI |
| --- | ---: | ---: |
| `thin` LTO, default optimisation, unwind (0.2.0) | 2,174,976 B (2.07 MiB) | 13,430,272 B (12.81 MiB) |
| `opt-level = "z"`, `lto = "fat"`, unwind | 1,429,504 B (1.36 MiB) | 9,242,112 B (8.81 MiB) |
| `opt-level = "z"`, `lto = "thin"`, abort | 1,443,328 B (1.38 MiB) | 9,827,840 B (9.37 MiB) |
| `opt-level = "s"`, `lto = "fat"`, abort | 1,351,680 B (1.29 MiB) | 9,483,776 B (9.04 MiB) |
| **`opt-level = "z"`, `lto = "fat"`, abort (chosen)** | **1,245,184 B (1.19 MiB)** | **8,734,208 B (8.33 MiB)** |

The chosen profile cuts the daemon by 42.7 % and the GUI by 35.0 %. Symbol
stripping was already present in `0.2.0`; the additional gain comes from fat LTO,
`opt-level = "z"` and `panic = "abort"`. `panic = "abort"` is an intentional
fail-fast trade-off: a panic in a Tokio task now terminates the process instead
of being contained as a `JoinError` (see ADR 0010). Tests and debug builds keep
the default unwind strategy.

Verification run with the chosen profile on 2026-11-21 (before the later test-case consolidation; 148 tests at that point):

- `cargo fmt --all -- --check`: exit 0.
- `cargo clippy --workspace --all-targets --offline -- -D warnings`: exit 0, no
  warnings.
- `cargo test --workspace --offline`: **148 passed, 0 failed** (core unit 63,
  RRQ UDP integration 29, daemon unit 10, daemon CLI integration 5, GUI unit 40,
  doctest 1). Test targets use the dev/test profile, so they still unwind.
- `target/release/tftpd-r-gui.exe --smoke-test`: exit 0, empty stdout and
  stderr. It created the window, ran the UI timer and exited after 1.5 s, using
  an isolated `APPDATA`; this is the same smoke check as earlier runs, not a new
  interactive visual review.
- Release daemon end-to-end: a temporary config with `port = 0` and
  `bind_addresses = ["127.0.0.1"]` started `target/release/tftpd-r.exe serve`; a
  raw UDP client downloaded a 5,000-byte `image.bin` as `/image.bin`
  byte-for-byte; `CTRL_BREAK_EVENT` logged `TFTP server stopped` and the process
  exited with code 0.
- `target/release/tftpd-r.exe print-default-config` still equals
  `config.example.toml`.

Not re-verified in this run: MSVC/Linux/arm64 binary sizes (only the GNU x64
build was measured), rebuilt release archives, release-mode throughput or CPU
cost of `opt-level = "z"`, interactive GUI rendering after the profile change,
and the CI/release workflows (they have not been rerun since the profile change;
their next run builds from the updated `Cargo.toml`). Those remain open until a
target-machine/release run records them.

### Windows executable icon (2026-11-21, sixth run)

Both Windows binaries now embed `app-icon.ico` as an `RT_GROUP_ICON`/`RT_ICON`
PE resource; the implementation and trade-offs are in
[ADR 0011](adr/0011-windows-executable-icon.md). The resource is generated from
the committed ICO at build time by `tftpd-r-build-support`; no generated file is
committed.

- **Build.** `cargo build --workspace --release --locked --offline` exited 0 in
  50.08 s on the GNU x64 toolchain. The generated
  `target/*/build/*/out/tftpd-r-icon.res` is 112,368 bytes and its SHA-256
  (`29ccb912…d6a1`) is identical to the `.res` that `windres -O res` produces
  from `1 ICON "app-icon.ico"`: the Rust generator and binutils agree byte for
  byte.
- **PE resource.** A `ctypes` probe loaded both debug and release executables
  with `LoadLibraryExW(..., LOAD_LIBRARY_AS_DATAFILE)` and called
  `FindResourceW`/`SizeofResource`. Each executable has `RT_GROUP_ICON` id 1
  with seven frames, and every `RT_ICON` lookup returned exactly the byte count
  listed in the group: 1,128 / 2,440 / 4,264 / 9,640 / 16,936 / 67,624 / 9,944
  bytes for 16 / 24 / 32 / 48 / 64 / 128 / 256 px.
- **Extracted file icon.** `[System.Drawing.Icon]::ExtractAssociatedIcon`
  returned a 32x32 icon for both release binaries; the saved PNG shows the
  `dns` glyph on the `#263238` tile. This is the icon used for the file, not a
  capture of the running window.
- **Smoke tests.** Release `tftpd-r-gui.exe --smoke-test` exited 0 with empty
  stdout and stderr. Release `tftpd-r.exe` served a 5,000-byte `/image.bin`
  byte-for-byte and exited 0 after Ctrl-Break, logging `TFTP server stopped`.
- **Sizes.** `tftpd-r.exe` 1,357,824 B (1.29 MiB) and `tftpd-r-gui.exe`
  8,846,848 B (8.44 MiB); both grew by 112,640 B over the pre-icon build.
- **Automated gates.** `cargo fmt --all -- --check`, `cargo clippy --workspace
  --all-targets --offline -- -D warnings` and `cargo test --workspace --offline`
  all exited 0; the suite is **148 passed** (3 build-support, 61 core unit, 29
  RRQ integration, 9 daemon unit, 5 CLI integration, 40 GUI, 1 doctest).

Not verified in this run: the MSVC resource path (there is no MSVC toolchain or
Windows SDK on this machine, so `link.exe` consuming the generated `.res` was
not executed), aarch64, Explorer's icon cache and shortcut icons, and the
CI/release workflows (not rerun after the change). Only the GNU x64 binaries had
their PE resources inspected. The later `v0.2.1` release run below exercised the
MSVC path through CI and the published MSVC artifact; aarch64 and Explorer
remain open.

### v0.2.1 release artifacts (2026-11-21, seventh run)

The `v0.2.1` release workflow
([44882456726](https://github.com/greyskysoul/tftpd-r/actions/runs/44882456726))
passed the Windows MSVC and Linux GNU test gate, built all four native targets
and published the [GitHub Release](https://github.com/greyskysoul/tftpd-r/releases/tag/v0.2.1).
This is the first release whose CI-built MSVC executables were downloaded and
run.

- **Checksum.** `tftpd-r-0.2.1-x86_64-pc-windows-msvc.zip` is 5,111,579 bytes;
  its SHA-256
  `32b4e58ff180fc448d1d4ca665a985c3c5be67da43c471d2e2e74b2ff05bcf2f`
  matches both `SHA256SUMS` and GitHub's asset digest.
- **Contents.** `tftpd-r.exe` 1,193,984 B, `tftpd-r-gui.exe` 8,513,024 B,
  `tftpd-r-gui.ico`, `config.example.toml`, `README.md`, `LICENSE-MIT` and
  `LICENSE-APACHE`.
- **PE resources.** Both MSVC executables contain `RT_GROUP_ICON` id 1 with the
  same seven frames as the GNU build; every `RT_ICON` byte count matches the
  ICO (1,128 / 2,440 / 4,264 / 9,640 / 16,936 / 67,624 / 9,944).
  `ExtractAssociatedIcon` returns a 32x32 icon for both. This verifies the MSVC
  `.res`/`CVTRES` path that could not be checked on the GNU-only machine.
- **Execution.** `tftpd-r.exe --version` reports `tftpd-r 0.2.1`;
  `tftpd-r-gui.exe --help` reports `tftpd-r-gui 0.2.1` and exits 0;
  `--smoke-test` exits 0 with empty stdout/stderr. The MSVC daemon downloaded a
  5,000-byte `/image.bin` byte-for-byte and exited 0 after Ctrl-Break, logging
  `TFTP server stopped`.
- **Not run.** The x86_64 Linux archive and both aarch64 archives were not
  downloaded or executed; their icon resources were not inspected. The
  interactive MSVC GUI, Explorer's icon cache and shortcut rendering, other
  DPIs, and real/legacy TFTP clients remain unverified.

### GUI root memory, activity log, picker visibility and portable state (2026-11-21, eighth–tenth runs)

This section condenses the verification rounds after the 0.2.1 release. The
automated commands above (`fmt`, `clippy`, `test`, release build) were executed
for each round; only the latest numbers are retained in the checks table.

- **Eighth run — unset root and remembered root (159 tests).** With an isolated
  `APPDATA`, a fresh profile opened the settings dialog with an empty root field
  and the status bar showed `未指定根目录`; no `tftp-root` appeared anywhere. A
  seeded `last-root.txt` was restored into the settings form and the log, and a
  start used that directory (`服务已就绪`). Starting with an empty root opened
  the dialog, showed `请先选择根目录。`, and did not create `last-root.txt`.
  Captures were `PrintWindow` images with synthetic window messages, not a real
  mouse. ADR 0012.
- **Ninth run — recent-root menu button and activity log (173 tests).** The
  root drop-down showed `选择…`; clicking it closed the menu and started the
  PowerShell folder dialog without adding a log row. From the menu, a directory
  chosen while stopped updated the configuration/status bar and logged that it
  would take effect on the next start. The `全部/INFO/WARN/ERROR` filters only
  hid rows (entries retained), the filtered-empty text was
  `当前筛选级别下没有日志。`, timestamps were local wall-clock, and a multi-line
  TOML error was collapsed to one line. The native save dialog for 导出 opened
  but was not completed. A synthetic three-click sequence did not reliably
  deliver the third click. ADR 0012 revision/ADR 0013.
- **Picker visibility follow-up.** A user reported that the folder picker no
  longer appeared. The helper's `FolderBrowserDialog` **was created** (a visible
  `#32770` window titled `浏览文件夹` existed) but could be placed behind the
  panel or the current foreground window. The PowerShell helper now shows both
  `FolderBrowserDialog` and the export `SaveFileDialog` with a 1×1, fully
  transparent, top-most owner form. The production `pick_folder_async` probe put
  `浏览文件夹` at the top of the visible Z-order and made it the foreground
  window; the rebuilt release GUI confirmed the same from 设置 → 浏览…. The
  already-running instance still used the old binary and had to be restarted.
- **Tenth run — save reminder, diagnostics and portable fallback (175 tests).**
  A manual test produced `拒绝访问 (os error 5)` when remembering the root. The
  profile ACL granted `siris` full control, and a non-sandboxed probe created
  `%APPDATA%\TftpdR\probe.txt` successfully. The GUI under test, however, ran
  from this session at **Low mandatory integrity level** (no Explorer process),
  so it could not create the medium-integrity profile directory. This is an
  environment restriction, not an ACL defect.
  - The settings form now shows an inline hint after a pick:
    `已选择目录，点击“保存设置”后生效。` (the activity log is behind the modal).
  - `LastRoot::record` returns `Result<bool, LastRootError>`; a failed write
    keeps the in-memory value and logs a WARN, a changed value logs
    `已记住根目录：…，下次启动将自动恢复。`, a stale entry logs
    `上次使用的根目录已不可用，已忽略：…。`, and `config.toml` precedence is
    stated in the log.
  - `state_file` selects the first directory that can actually be created and
    written: the per-user directory, then `.tftpd-r` beside the executable, then
    `.tftpd-r` in the working directory. The fallback is logged as
    `用户配置目录不可写；状态文件改用便携目录：…。`
  - Verification: release GUI with the real (unwritable) `APPDATA` and a
    prefilled `config.toml`; 设置 → 保存设置 wrote
    `target\release\.tftpd-r\last-root.txt` and logged the fallback plus
    `已记住根目录`; after deleting `config.toml`, the next launch logged
    `已恢复上次使用的根目录：…` and showed `share`. Screenshots:
    `fallback-1-saved.png`, `fallback-2-relaunch.png`. The test state was removed
    afterwards so it cannot affect the operator's next launch. The running
    manual-test instance (PID 19324) was still on the old binary and had to be
    renamed out of the way before the rebuild; it must be closed and restarted
    to load the fix.
  - Not verified: the inline hint layout was compiled but not captured; the
    native picker selection was reported by the user but not driven
    end-to-end here; Unix and a read-only executable/working directory were not
    tested; portable state is not migrated when the per-user directory becomes
    writable again.

### GUI pre-warmed folder picker (2026-11-21, eleventh run)

A user reported that the folder picker appeared about 1–2 s after pressing
浏览…/选择…. The delay was the per-click PowerShell + WinForms startup, not the
dialog. Measurements on this machine (Windows PowerShell 5.1, `x86_64-pc-windows-gnu`):

| Step | Measured |
| --- | --- |
| `powershell.exe -NoLogo -NoProfile -Command exit` | 1.10–1.14 s |
| One-shot helper: `Add-Type System.Windows.Forms` + `System.Drawing` + construct dialog/owner | 1.61–1.64 s |
| Warm helper: `READY` after process start (background, not in the click path) | 1.53 s |
| Warm helper: request → visible `#32770` dialog (first dialog in the process) | 368 ms |
| Warm helper: request → visible dialog (second dialog, reused process) | 62 ms |
| Warm helper memory (WinForms loaded, before a dialog) | ~73 MB working set / ~49 MB private |

Verification performed:

- `cargo test -p tftpd-r-gui-slint --offline -- --ignored` ran
  `the_warm_helper_closes_its_dialog_on_shutdown`: pre-warm, open the real
  dialog, `shutdown()` closes it and reports a cancelled pick (1 passed, 4.02 s).
- A PowerShell probe using the exact persistent script confirmed `READY`, a
  visible `#32770` window after one request, `PICK:` after closing it with
  `WM_CLOSE`, a second request on the same process (62 ms to the dialog) and a
  clean exit (code 0) when stdin was closed.
- A raw-byte probe (bypassing the harness's OEM-encoded `StandardInput`)
  confirmed UTF-8 round-trip: `PICK:C:\srv\固件 共享\` came back unchanged. The
  old one-shot helper was also checked: `[Console]::Out` emitted the Chinese
  path as GBK bytes (`D6 D0 CE C4 …`), which the Rust side decoded as UTF-8 and
  silently rejected; both helpers now write via a UTF-8 `StreamWriter`.
- `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --offline
  -- -D warnings`, `cargo test --workspace --offline` (177 passed, 1 ignored) and
  `cargo build --workspace --release --locked --offline` (49.08 s) passed. The
  GUI grew from 8,909,312 to 8,931,328 bytes.

Not verified here: a real click selecting a directory and confirming the native
dialog inside the Slint panel (the agent session cannot drive the GUI; the
`--smoke-test` process did not exit under this session and was killed), dialog
z-order on a real desktop after the helper change, and non-Chinese/non-GBK
Windows installations. The ignored test covers the Rust worker and the real
dialog lifecycle, not the Slint click wiring. ADR 0014.

### GUI log-level drop-down and unified header (2026-11-22, twelfth run)

Two UI-polish requests were implemented on top of the activity log and header:

- **Level filter as a drop-down.** The four exact-level buttons (`全部`, `INFO`,
  `WARN`, `ERROR`) became one trigger (`全部级别` / `仅 INFO` / `仅 WARN` /
  `仅 ERROR`) with a chevron and a four-row list. The list is an in-panel overlay
  anchored to the trigger, draws above the log rows and is clipped by the panel.
  The Slint keys (`ALL`/`INFO`/`WARN`/`ERROR`), `LogFilter`, the Rust callback and
  the export are unchanged. The chevron was initially top-aligned inside the
  30 px trigger; the layout now sets `cross-axis-alignment: center`.
- **No title-bar/toolbar hairline.** The 1 px `Theme.toolbar-divider` line at the
  bottom of `titlebar.slint` was removed, so the two rows read as one flat
  `#37474f` header block; the vertical dividers inside each row remain.

Automated gates (final tree): `cargo fmt --all -- --check` exit 0;
`cargo clippy --workspace --all-targets --offline -- -D warnings` exit 0;
`cargo test --workspace --offline` **177 passed, 1 ignored**;
`cargo build --workspace --release --locked --offline` exit 0 in 59.04 s,
`tftpd-r.exe` 1,357,824 B and `tftpd-r-gui.exe` 8,980,480 B.

Visual and interaction checks (`PrintWindow`, Windows PowerShell 5.1):

- `TFTPD_R_GUI_PREVIEW=log-filter` (a development-only opener added for this
  check) at 1120x780 and at the 900x600 minimum: the list opens just below the
  trigger, right-aligned with it, marks the active level with a check, stays
  inside the panel and is clamped/scrolled rather than overflowing.
- Synthetic `WM_MOUSEMOVE`/`WM_LBUTTONDOWN`/`WM_LBUTTONUP` sequence on a debug
  build: open the list; select `仅 WARN` (the INFO startup row disappears and
  `当前筛选级别下没有日志。` is shown); reopen (the check is on `仅 WARN`); click
  the log area (list closes, filter unchanged — that capture is byte-identical to
  the post-selection one); reopen and select `全部级别` (the hidden row returns).
- Header capture at 1120x780 shows one continuous dark band with no line between
  the caption row and the toolbar.

Not verified here: a real mouse, keyboard navigation/accessibility for the custom
drop-down (it has no accessible role, like the previous custom buttons), DPI
scaling other than the 100 % forced for captures, Linux/macOS rendering, and an
interactively driven release build (the click test used the debug binary).
ADR 0013 update.

### v0.2.2 release artifacts (2026-11-22, thirteenth run)

The `v0.2.2` release workflow
([44976411968](https://github.com/greyskysoul/tftpd-r/actions/runs/44976411968))
passed the MSVC/Linux test gate, built all four native targets and published the
[GitHub Release](https://github.com/greyskysoul/tftpd-r/releases/tag/v0.2.2).
The preceding `main` CI run
([44976121542](https://github.com/greyskysoul/tftpd-r/actions/runs/44976121542))
was green on `windows-latest` and `ubuntu-latest`, confirming the Linux clippy
fix from `fix(gui): import the worker thread on every platform`.

- **Checksum.** `tftpd-r-0.2.2-x86_64-pc-windows-msvc.zip` is 5,164,937 bytes;
  its SHA-256 `f065523d0b479346be14ad4fb32e1725d7d98842ce852c7f3a55bd36ef91ec5a`
  matches both `SHA256SUMS` and GitHub's asset digest.
- **Contents.** `tftpd-r.exe` 1,193,984 B, `tftpd-r-gui.exe` 8,641,024 B,
  `tftpd-r-gui.ico` 112,094 B, `config.example.toml`, `README.md`,
  `LICENSE-MIT` and `LICENSE-APACHE`.
- **PE resources.** Both executables contain `RT_GROUP_ICON` id 1 with the same
  seven frames as 0.2.1 (1,128 / 2,440 / 4,264 / 9,640 / 16,936 / 67,624 /
  9,944 bytes for 16 / 24 / 32 / 48 / 64 / 128 / 256 px).
- **Execution.** `tftpd-r.exe --version` reports `tftpd-r 0.2.2`;
  `tftpd-r-gui.exe --help` reports `tftpd-r-gui 0.2.2` and exits 0;
  `--smoke-test` exits 0. The MSVC daemon served a 5,000-byte `/image.bin`
  byte-for-byte over loopback and exited 0 after Ctrl-Break, logging
  `TFTP server stopped`.
- **Not run.** The x86_64 Linux archive and both aarch64 archives were not
  downloaded or executed; the interactive MSVC GUI and the GUI on Linux remain
  unverified. The synthetic-click drop-down checks above used the GNU debug
  build, not these archives.

### GUI language selection and light/dark theme (2026-11-22, fourteenth run)

Automated: 205 tests pass, clippy and fmt clean, release build 84 s
(see the table above). The new coverage is the language mapping, the `Text`
messages, the `.po` catalogue (every `@tr()` string translated, no unused
entries, matching `{}` placeholders, English-only `.slint` sources), the theme
preference, the BOM-tolerant state reader and the platform theme parsers.

Headless evidence (`tftpd-r-gui.exe --smoke-test`, which now prints the resolved
language, the translated tagline — proof that the bundled catalogue was applied
— the theme choice and the resolved darkness):

| `TFTPD_R_GUI_LANGUAGE` | Output |
| --- | --- |
| `en` | `language=en translation=ok tagline=Rust TFTP server theme=system dark=true` |
| `zh-CN` | `language=zh_CN translation=ok tagline=Rust TFTP 服务端 theme=system dark=true` |
| `zh-TW` | `language=en translation=ok tagline=Rust TFTP server theme=system dark=true` |

Theme resolution with an isolated `APPDATA` whose `ui-prefs.txt` was seeded
(`theme-mode=...`); the machine's Windows `AppsUseLightTheme` is `0`, i.e. the
system preference is dark:

| `theme-mode` | Result |
| --- | --- |
| `system` | `theme=system dark=true` (follows the system) |
| `light` | `theme=light dark=false` |
| `dark` | `theme=dark dark=true` |
| `neon` (invalid) | `theme=system dark=true` (falls back to the system) |

Visual check with `PrintWindow` captures of the debug build at 1120×780 logical
(1960×1365 physical, scale factor 1.75), with an isolated `APPDATA` and the
development `TFTPD_R_GUI_PREVIEW` variable where a dialog had to be opened:

- **Simplified Chinese + dark settings dialog.** Every label, including the new
  Appearance row (`外观`: `跟随系统` / `浅色` / `深色`, with `深色` highlighted),
  the log line and the status bar are Chinese; the whole panel, dialog, inputs
  and footer use the dark palette; the dialog fits in the window.
- **English + light main window.** Title bar `TftpdR · Rust TFTP server`,
  toolbar `Service status / Stopped`, `Start`, `Stop` (disabled), `Settings`,
  `About`, log header `Activity log / Newest first` with `All levels`, `Export`,
  `Clear`, English empty-state text in the transfer table, status bar
  `RFC 1350 · read-only RRQ · uploads disabled`, `0.0.0.0:69`,
  `No root directory`. The light palette is the previous one, unchanged.

Not verified in this run: a real system-theme change while the panel follows the
system (the 30 s watcher path was exercised only through the seeded preference);
a real mouse/keyboard session with the new Appearance buttons; the Linux GUI; and
the MSVC build of this tree. The `PrintWindow` capture needed a DPI-aware bitmap
size because the non-DPI-aware helper is virtualized to 1120×780 physical; this
is a property of the capture tool, not of the panel.

### Daemon log filter without `env-filter` (2026-11-22, fifteenth run)

Size follow-up to ADR 0010, decided in
[ADR 0016](adr/0016-log-filter-without-env-filter.md). Nothing in the protocol,
the GUI or the configuration changed; the daemon now parses the level-based
filter subset itself instead of linking `tracing-subscriber`'s `env-filter`.

- **Attribution.** `CARGO_PROFILE_RELEASE_STRIP=none cargo build --release` on
  this tree produced 3,773,224 B (daemon) and 13,613,513 B (GUI) unstripped
  images. `nm -n --demangle` (MinGW binutils 2.46.1) over the COFF symbol table,
  sizing each code symbol by the distance to the next one, gives a daemon
  `.text` of 965,632 B. Largest entries: `core` 153,329 B, `clap_builder`
  105,637 B, `std` 81,203 B, `regex-automata` 71,735 B, `regex-syntax`
  70,311 B, `alloc` 67,522 B, `tokio` 51,225 B, `toml` 45,610 B,
  `tracing-subscriber` 36,655 B. The GUI `.text` is 4,363,248 B and dominated
  by Slint internals (`i_slint_core` 480,891 B, `skrifa` 267,433 B,
  `read_fonts` 261,102 B, `zeno` 221,432 B, `harfrust` 209,428 B, `usvg`
  205,165 B, `i_slint_renderer_software` 199,459 B, plus the image decoders),
  which `i-slint-backend-winit` enables unconditionally; the workspace cannot
  turn them off without an upstream feature or a fork.
- **Prototype measurements** (same tree, stripped): baseline 1,357,824 B;
  fixed `LevelFilter` only 1,059,840 B; the chosen level-based `Targets` filter
  **1,063,936 B** (−293,888 B, −21.6 %).
- **Measured and rejected:** `clap` without `color` 18,432 B, without
  `suggestions` 6,656 B (both cost CLI hints); `slint` `compat-1-2` →
  `compat-1-18` 0 B; `chrono` with `default-features = false` 0 B. The GUI
  stayed at 9,036,288 B in every variant.
- **Implementation.** `crates/tftpd-r-daemon/src/logging.rs` gained
  `parse_filter` (level / `target=level` / bare target, comma-separated,
  invalid directives warned and skipped) and installs a `registry` + `fmt::layer`
  subscriber with `Targets`. Six unit tests cover the parser. The rendered line
  format is unchanged (UTC timestamp, level, message, fields; ANSI only on a
  terminal).
- **Behaviour checks** (release `tftpd-r.exe`, loopback config on port 6969,
  each run for 2–3 s):
  - default start printed the same three INFO lines as before, e.g.
    `2026-11-22T05:38:20.483593Z  INFO starting TFTP server ...`;
  - `TFTPD_R_LOG=warn` suppressed them;
  - `--log tftpd_r_core=debug` kept the INFO lines (documented target-narrowing
    behaviour, unlike `EnvFilter`);
  - `--log "=info, bogus=loud, info"` printed
    `warning: ignoring invalid log filter directive "=info"` and
    `... "bogus=loud"` on stderr and started normally.
- **0.3.0 candidate build.** Workspace package version and lockfile were updated
  to `0.3.0`; `cargo check --workspace --offline` passed (11.55 s). The final
  `cargo build --workspace --release --locked --offline` passed in 66.65 s;
  `tftpd-r.exe --version` and `tftpd-r-gui.exe --help` both report `0.3.0`.
  Release sizes are 1,063,936 B (daemon) and 9,036,288 B (GUI). The GUI
  `--smoke-test` printed `language=zh_CN translation=ok ... theme=system`
  and exited successfully. `print-default-config` matches `config.example.toml`;
  `cargo tree -p tftpd-r-daemon --locked --offline` contains no `regex`,
  `matchers` or `tracing-log` entries.
- **Gates.** `cargo fmt --all -- --check` exit 0; `cargo clippy --workspace
  --all-targets --locked --offline -- -D warnings` exit 0; `cargo test --workspace
  --locked --offline` **211 passed, 1 ignored** (daemon unit 9 → 15);
  `cargo build --workspace --release --locked --offline` exit 0 in 66.65 s,
  `tftpd-r.exe` **1,063,936 B**, `tftpd-r-gui.exe` **9,036,288 B** (unchanged).
- **Not verified here.** MSVC/Linux/arm64 sizes (GNU x64 only; the saving must
  be remeasured per target), throughput (no benchmark; the change only affects
  logging), `log`-crate record forwarding (the feature is no longer installed and
  no daemon dependency uses `log` today), and a real transfer against the new
  binary (the RRQ path is untouched and covered by the existing suite).

### v0.3.0 preflight and release (2026-11-22, sixteenth and seventeenth runs)

The 0.3.0 candidate was committed as `012f950` and pushed to `main`. The first
`workflow_dispatch` preflight
([44993676823](https://github.com/greyskysoul/tftpd-r/actions/runs/44993676823))
failed the Linux test gate: `cargo clippy ... -D warnings` reported
`Text::save_dialog_filter` as dead code on Linux, where only the `kdialog`
filter is used. `d52a7ac` added `#[cfg_attr(not(windows), allow(dead_code))]`,
re-ran the local Windows gates (211 passed, 1 ignored), and the second preflight
([44994066575](https://github.com/greyskysoul/tftpd-r/actions/runs/44994066575))
passed the MSVC/Linux test gate and all four native builds; its `publish` job was
skipped as expected for a dispatch run.

`v0.3.0` was then tagged on the verified commit `d52a7ac` and pushed; the release
workflow
([44996694989](https://github.com/greyskysoul/tftpd-r/actions/runs/44996694989))
passed the test gate, four native builds and `publish GitHub Release`. The
[GitHub Release](https://github.com/greyskysoul/tftpd-r/releases/tag/v0.3.0) is
published (not draft, not prerelease) with these assets:

| Asset | Bytes | SHA-256 |
| --- | ---: | --- |
| `tftpd-r-0.3.0-x86_64-pc-windows-msvc.zip` | 5,054,334 | `bc4d6337e73110f5df885a646fafde7ae10f6101787f309ffd0876295edd41d7` |
| `tftpd-r-0.3.0-aarch64-pc-windows-msvc.zip` | 4,874,072 | `aa6a465f44ecefc719c621f1d2e162c9f1303337fe720446875c5f881b92490c` |
| `tftpd-r-0.3.0-x86_64-unknown-linux-gnu.tar.gz` | 6,510,856 | `1c7d082f636c4aab76ca186752e9d86438734d58e325eece0254e50218241da6` |
| `tftpd-r-0.3.0-aarch64-unknown-linux-gnu.tar.gz` | 6,379,162 | `f1fcd341360e4d5ac000cdd3ae926707fff5c02f4d7698322f166c5ec2a93f00` |
| `SHA256SUMS` | 440 | `1e8bf676f4acc8d94beedf3fb026c73a7e7417e12930788165bb947c5e573b48` |

- **Checksum.** The x64 MSVC zip was downloaded again from the published release;
  its local SHA-256 equals both the `SHA256SUMS` line and the GitHub asset
  digest.
- **Contents and execution (x64 MSVC).** `tftpd-r.exe` 911,872 B,
  `tftpd-r-gui.exe` 8,694,272 B, `tftpd-r-gui.ico` 112,094 B plus
  `config.example.toml`, `README.md` and both licenses. `tftpd-r.exe --version`
  and `tftpd-r-gui.exe --help` report `0.3.0`; the GUI `--smoke-test` exited 0
  with `language=zh_CN translation=ok ... theme=system`.
- **Size change (MSVC x64).** The daemon drops from 1,193,984 B (0.2.2) to
  911,872 B (−282,112 B, −23.6 %); the GUI grows from 8,641,024 B to
  8,694,272 B (+53,248 B, +0.6 %) for the bundled catalogue and palette.
- **Not verified here.** The arm64 Windows and both Linux archives were not
  downloaded or executed; the interactive MSVC GUI, Linux desktop GUI, real
  TFTP clients, LAN/firewall behaviour, RDP, IME and other DPIs remain open as
  listed below.

### v0.3.1 candidate: executable rename and archive contents (2026-11-23, eighteenth run)

The 0.3.1 candidate renames the published executables (daemon
`tftpd-r-server`, GUI `tftpd-r`) and stops staging a standalone `.ico` file in
the release archives. No protocol, configuration or security-default code was
changed. This section records the local checks made before tagging; the tag was
later pushed and the workflow published the release (see
[v0.3.1 release artifacts](#v031-release-artifacts-2026-11-23-twentieth-run)).

- **Build gate (GNU x64).** `cargo fmt --all -- --check` passed; `cargo clippy
  --workspace --all-targets --locked --offline -- -D warnings` passed;
  `cargo test --workspace --offline` reported **211 passed, 0 failed, 1 ignored**
  (the ignored test opens the native folder dialog). The release build passed in
  117 s after the rename.
- **Produced binaries.** `target/release/tftpd-r-server.exe` (1,063,936 B) and
  `target/release/tftpd-r.exe` (9,036,288 B). Sizes are unchanged from the
  0.3.0 binaries, as expected for a rename (the PE icon resource is still
  embedded).
- **CLI surface.** `tftpd-r-server.exe --version` prints `tftpd-r-server 0.3.1`;
  `--help` shows the same name and the `serve`, `check-config` and
  `print-default-config` subcommands. `tftpd-r.exe --help` prints
  `tftpd-r 0.3.1` and `Usage: tftpd-r [OPTIONS]`.
- **Default configuration.** The daemon's `print-default-config` is still
  covered by the passing `print_default_config_is_the_example_and_validates`
  integration test, which compares it byte-for-byte with
  `config.example.toml` after the CLI comments changed to `tftpd-r-server`.
- **Archive staging.** A local copy of the packaging inputs produced a directory
  containing `tftpd-r-server.exe`, `tftpd-r.exe`, `config.example.toml`,
  `README.md`, `LICENSE-MIT` and `LICENSE-APACHE`, with **zero** `.ico` files.
  The zip entry listing confirmed the same six files. The release workflow now
  fails if a `.ico` appears in the staged directory.
- **README captures.** The two README screenshots were re-captured from the
  0.3.1 release GUI with `PrintWindow`; both show `TftpdR 0.3.1` in the activity
  log.
- **Not verified here.** The workflow itself (including the new `.ico` guard),
  MSVC/Linux/arm64 builds and runtime behaviour, published archive contents and
  checksums, and all target-machine GUI items listed below. Do not describe the
  0.3.1 release as published or verified until the tag run completes.

### Recent-root menu hover and slow-click fix (2026-11-23, nineteenth run)

A user reported that the recent-root drop-down in the status bar behaved as if it
refreshed constantly: moving the pointer over an entry lost the hover highlight
immediately, and a left click selected a directory only when it was fast enough.
The cause was the 200 ms UI timer. `refresh_models` rebuilt the `RecentDir` model
with `VecModel::set_vec` on every tick even when the rows were identical, and
`set_vec` is a Slint model **reset**: every repeated row in `root-menu.slint` was
destroyed and recreated, which cleared `has-hover` and left a press whose release
arrived on a later tick without a live `TouchArea`. The model is now attached once
and replaced only when the visible rows (path, leaf name, current marker) differ;
the `recent-dirs` property is re-assigned only on such a change. The same read
path now uses the shared BOM-stripping state-file reader, so a hand-edited
`recent-dirs.txt` with a UTF-8 BOM no longer loses its first (most recent) entry.

- **Automated checks.** `cargo fmt --all -- --check` and
  `cargo clippy --workspace --all-targets --locked --offline -- -D warnings`
  passed. `cargo test --workspace --offline` reported **213 passed, 0 failed,
  1 ignored**. The new `the_recent_menu_model_is_only_rebuilt_when_its_rows_change`
  test asserts that repeated refreshes of unchanged rows leave the model alone,
  while a changed current marker, a newly recorded directory and clearing the
  history still rebuild it. `a_byte_order_mark_does_not_hide_the_first_directory`
  fails before the reader change (only the second entry loaded) and passes after
  it.
- **GUI smoke test.** `target/debug/tftpd-r.exe --smoke-test` with an isolated
  `APPDATA` and a seeded two-entry `recent-dirs.txt` printed
  `smoke-test: language=en translation=ok tagline=Rust TFTP server theme=system dark=true`
  and exited normally. Re-running the GUI with `TFTPD_R_GUI_PREVIEW=root-menu`
  and a BOM-prefixed history rendered both entries (the current root marked
  `Current`); before the reader fix the same seeded file showed only the second
  entry. Captures were `PrintWindow` images.
- **Release build.** `cargo build --workspace --release --offline` passed (80 s
  incremental). `target/release/tftpd-r.exe` is 9,036,800 B, 512 bytes above the
  9,036,288 B binary of the eighteenth run; `tftpd-r-server.exe` is unchanged at
  1,063,936 B. The release GUI smoke test printed the same line as the debug
  build.
- **Not verified interactively.** This agent session could not drive the
  hover/press path: synthetic `WM_MOUSEMOVE`, `WM_LBUTTONDOWN`/`WM_LBUTTONUP`
  messages and `SetCursorPos`/`mouse_event` did not produce a hover state in the
  fixed build or in the older pre-fix debug binary, so the two could not be
  compared in a live window. A real-mouse check (hover an entry, hold the left
  button for more than 0.5 s, release, then repeat after the history changes) is
  still required on a target desktop.

### v0.4.0 release artifacts (2026-11-24, twenty-first run)

Tag `v0.4.0` (commit `70976c6`) was pushed to `origin/main`; release workflow
[45346735495](https://github.com/greyskysoul/tftpd-r/actions/runs/45346735495)
completed successfully. Both test jobs passed (Windows 2m22s, Linux 1m19s), all
four target builds passed (x86_64 MSVC 4m5s, aarch64 MSVC 4m18s, x86_64 Linux
2m38s, aarch64 Linux 2m35s), and `publish GitHub Release` took 19s. The only
annotations were the GitHub Actions Node.js 20 deprecation warnings for
`actions/checkout@v4`, `actions/upload-artifact@v4` and
`actions/download-artifact@v4`; they did not fail a job. The release is public,
not a draft or prerelease:
<https://github.com/greyskysoul/tftpd-r/releases/tag/v0.4.0> (`TftpdR v0.4.0`).

| Asset | Bytes | SHA-256 (matches both `SHA256SUMS` and the GitHub asset digest) |
| --- | ---: | --- |
| `tftpd-r-0.4.0-aarch64-pc-windows-msvc.zip` | 4,936,776 | `370748a5c71f4485c110a4a4718b36d74ca59e1d17eac573bf11c4540219548c` |
| `tftpd-r-0.4.0-aarch64-unknown-linux-gnu.tar.gz` | 6,642,636 | `1246f6b9ed4d7a89a9e0a43f11c8eebcff65514565c3090d4ffe018822156b81` |
| `tftpd-r-0.4.0-x86_64-pc-windows-msvc.zip` | 5,122,093 | `c325291910c8f34a7bf7bdbb993c065c8125035ca813a58815558d412addf7fc` |
| `tftpd-r-0.4.0-x86_64-unknown-linux-gnu.tar.gz` | 6,776,352 | `1f914513bd54028dac706e6a3dbd1935a39925a11a3277810bea40b859e23fc3` |
| `SHA256SUMS` | 440 | `354c42940161d3e3a1246c2f0689a4d0332a12ff59a7d10efca12813b4a28921` |

- **Asset digest verification.** `gh release view` reported all five uploaded
  assets and the SHA-256 values above; the GitHub API asset `digest` fields
  matched the `SHA256SUMS` entries exactly. A local `gh release download` started
  but stalled at zero-byte files, so the archives were **not** independently
  downloaded/extracted on this machine. The workflow's packaging step itself
  checks that no `.ico` file enters an archive.
- **Release notes.** The release uses
  [`.github/release-notes/0.4.0.md`](../.github/release-notes/0.4.0.md), which
  documents the settings navigation/language/root-history work, the standalone
  duplicate-launch prompt, the tray/background close choice and the page-local
  settings actions.
- **Settings action placement.** The Server and Appearance pages were captured
  with `PrintWindow` in the same tree; the action buttons are inside the right
  content pane and the old card-wide footer divider is gone. The operator
  confirmed the placement on the desktop. See the dedicated section above.

### v0.4.1 release artifacts (2026-12-14, twenty-second run)

Tag `v0.4.1` (commit `6cd6bd2`, `release: prepare 0.4.1`) was pushed; release
workflow
[49244657737](https://github.com/greyskysoul/tftpd-r/actions/runs/49244657737)
completed successfully. Both test jobs passed (Windows 2m55s, Linux 1m29s), all
four target builds passed (x86_64 Linux 3m58s, aarch64 Linux 4m21s, x86_64 MSVC
4m58s, aarch64 MSVC 5m42s), and `publish GitHub Release` took 9s. The only
annotations were the GitHub Actions Node.js 20 deprecation warnings for
`actions/checkout@v4`, `actions/upload-artifact@v4` and
`actions/download-artifact@v4`; none failed a job. The release is public, not a
draft or prerelease:
<https://github.com/greyskysoul/tftpd-r/releases/tag/v0.4.1> (`TftpdR v0.4.1`).

| Asset | Bytes | SHA-256 (matches both `SHA256SUMS` and the GitHub asset digest) |
| --- | ---: | --- |
| `tftpd-r-0.4.1-aarch64-pc-windows-msvc.zip` | 4,959,611 | `ca8dcedcc411c566ef613e1fb9846130d4fa103b67356d52e1432dc317c827d6` |
| `tftpd-r-0.4.1-aarch64-unknown-linux-gnu.tar.gz` | 6,666,158 | `fc08a9af6ea3146244f561f1835acb1a29795c5361154a41944143fb58ac0acc` |
| `tftpd-r-0.4.1-x86_64-pc-windows-msvc.zip` | 5,146,466 | `42c8396bd4b11c948c07649470be844b3179f58c1051b4c006aa618a2d7d80d3` |
| `tftpd-r-0.4.1-x86_64-unknown-linux-gnu.tar.gz` | 6,804,629 | `62ef2d12976be55f5aa9bbb51e5c60e208cf3598768434e5e8b54bc55e9123e0` |
| `SHA256SUMS` | 440 | `0a1acefb0166fe0fb2a09a674b6fe8799e20186cffe201d0eb4b0945cd324dca` |

- **Asset digest verification.** The GitHub API asset `digest` fields matched the
  downloaded `SHA256SUMS` entries exactly for all four archives. The archives
  themselves were not downloaded on this machine; GitHub's own asset digest is
  the cross-check.
- **First tag attempt cancelled.** The first `v0.4.1` tag pointed at a
  preparation commit authored with a different identity; release run
  [49243774708](https://github.com/greyskysoul/tftpd-r/actions/runs/49243774708)
  was cancelled at the test gate, the commit was amended to the repository
  identity, `main` was force-updated to `6cd6bd2`, and the tag was re-pushed. No
  release was published by the cancelled run (`gh release view v0.4.1` reported
  `release not found` before re-tagging).
- **Release notes.** The release uses
  [`.github/release-notes/0.4.1.md`](../.github/release-notes/0.4.1.md), which
  documents the 65,464-byte block-size cap default (ADR 0019) and the panel
  auto-start (ADR 0020), including the two behaviour changes for existing
  operators.

### v0.3.1 release artifacts (2026-11-23, twentieth run)

Tag `v0.3.1` (commit `e41d8df`) was pushed to `origin/main`; release workflow
[45104766450](https://github.com/greyskysoul/tftpd-r/actions/runs/45104766450)
completed successfully. Both test jobs passed (Windows 2m18s, Linux 1m46s), all
four target builds passed (x86_64 MSVC 3m15s, aarch64 MSVC 4m26s, x86_64 Linux
1m52s, aarch64 Linux 2m15s), and `publish GitHub Release` took 17s. The only
annotations were the GitHub Actions Node.js 20 deprecation warnings for
`actions/checkout@v4` and `actions/upload-artifact@v4`; they did not fail a job.
The release is public, not a draft or prerelease:
<https://github.com/greyskysoul/tftpd-r/releases/tag/v0.3.1> (`TftpdR v0.3.1`,
published 2026-11-23T03:21:22Z).

| Asset | Bytes | SHA-256 (matches both `SHA256SUMS` and the GitHub asset digest) |
| --- | ---: | --- |
| `tftpd-r-0.3.1-aarch64-pc-windows-msvc.zip` | 4,852,457 | `2e10d20dc8b52ae0ec65f3482e3709a988efb835fb19e2af7344c1d932bfdc0b` |
| `tftpd-r-0.3.1-aarch64-unknown-linux-gnu.tar.gz` | 6,378,760 | `9e2bcf10f2630213b8dce209780caee8a569a0a201c762f578f1c1b1e3e32a30` |
| `tftpd-r-0.3.1-x86_64-pc-windows-msvc.zip` | 5,033,364 | `0945563330e54544d914029a8a9269253a0f0488a1dc0821deb8aad0cd79b1ea` |
| `tftpd-r-0.3.1-x86_64-unknown-linux-gnu.tar.gz` | 6,511,006 | `f6db189ca6d962edeb618f1e4680e3806bba37e9426dd3dceddf6eda812aee7b` |
| `SHA256SUMS` | 440 | `5c465765c4ff7ace0ba01b5425d0030f87c5b3bc0db8f5e23dac2e8e51d4b16f` |

- **Local asset verification.** All five assets were downloaded with `gh
  release download v0.3.1`; `Get-FileHash` matched every line of `SHA256SUMS`,
  and the GitHub API asset digests matched the same values. Extracting all four
  archives produced exactly `tftpd-r-server`, `tftpd-r`, `config.example.toml`,
  `README.md`, `LICENSE-MIT` and `LICENSE-APACHE` per archive, with **zero**
  `.ico` files. Binary sizes: x86_64 MSVC 912,384 B / 8,694,784 B, aarch64 MSVC
  868,352 B / 8,163,840 B, x86_64 Linux 1,055,496 B / 11,975,384 B, aarch64
  Linux 988,960 B / 10,429,840 B.
- **x86_64 MSVC executable check.** The downloaded binaries report
  `tftpd-r-server 0.3.1` and `tftpd-r 0.3.1`; the daemon usage text names
  `tftpd-r-server.exe` while the GUI usage is `tftpd-r [OPTIONS]`.
  `print-default-config` is byte-identical to the shipped `config.example.toml`
  (2,549 B). The GUI `--smoke-test` with an isolated `APPDATA` printed
  `smoke-test: language=en translation=ok tagline=Rust TFTP server theme=system dark=true`
  and exited; no `tftpd` process remained afterwards.
- **Not verified at release time.** The aarch64 and Linux binaries were only
  unpacked and hashed, not executed; the MSVC GUI was smoke-tested but not
  interacted with (real mouse/IME, settings, transfers, restart/close); real
  TFTP clients, LAN/firewall/TID traffic, privileged ports and RDP remain target
  machine checks. CI build success is not runtime evidence for those platforms.

### Brand mark geometry and sheen (2026-11-23, twenty-first run)

The title-bar and About badges are drawn by `Widgets.BrandMark` with Slint
primitives, but their `dns` glyph was visibly smaller than the window/task-bar
icon and the PE icon. Measured from a desktop capture of the debug build at
1× (pixels, straight RGB):

| Render | Tile | Visible glyph ink | Ink / tile |
| --- | ---: | ---: | ---: |
| Title-bar `BrandMark` | 22 px | 8 px | 36 % |
| About `BrandMark` | 54 px | 22 px | 41 % |
| Shipped `app-icon-128.rgba` | 128 px | 70 px | 55 % |
| `app-icon.png` | 256 px | 142 px | 55 % |

Root cause: `BrandMark` passed `mark-size * 0.5625` (144/256, the *visible ink*
ratio) to `MaterialIcon.icon-size`. That property sizes Material's 24-unit
viewbox, whose `dns` path only fills units 3..21 (18/24), so the ink landed at
42 % of the tile instead of the artwork's 56.25 %. The badge also omitted the
sheen that the exported files carry.

The mark now uses `mark-size * 0.75` (viewbox 192/256, ink 144/256) and paints
`Theme.brand-sheen`, the SVG's white-12 % → black-10 % vertical overlay,
between the tile and the glyph. The product-icon test was renamed to
`the_product_icon_and_brand_mark_share_one_geometry` and additionally asserts
the 0.75 viewbox, the sheen background and that the raster's measured ink is
within 2 px of 56.25 % of the tile.

Verification on the documented machine:

- `cargo fmt --all -- --check` → exit 0.
- `cargo clippy --workspace --all-targets --locked --offline -- -D warnings` →
  exit 0.
- `cargo test --workspace --locked --offline` → **219 passed, 0 failed,
  1 ignored** (3 build-support, 61 core unit, 29 RRQ integration, 15 daemon unit,
  5 CLI integration, 105 GUI, 1 doctest); the test count is unchanged because
  the product-icon test was extended instead of adding a new function.
- `cargo build --workspace --release --locked --offline` → exit 0, 1 m 10 s;
  GNU x64 `tftpd-r.exe` was still **9,184,256 B** and `tftpd-r-server.exe`
  **1,063,936 B** (this vector change did not move the size baseline; the About
  footer (text plus the clickable link) added 5,632 B afterwards, see the
  twenty-second run).
- `TFTPD_R_GUI_PREVIEW=about` was captured at 1× in the dark/zh_CN palette and
  in the light/en palette (isolated `APPDATA` with `ui-prefs.txt`). The
  title-bar tile measured 22 px with 12 px ink (55 %), the About tile 54 px
  with 30 px ink (56 %); tile samples went from `(62,73,78)` at the top edge to
  `(37,49,55)` in the middle and `(34,45,50)` at the bottom, matching the
  artwork's top-light sheen. The 32 px icon extracted from the rebuilt
  `target/release/tftpd-r.exe` has the same SHA-256 as the extraction taken
  before the change (`F23CD7DE…9F35`), and the seven-frame `app-icon.ico` that
  feeds the PE resource is unchanged and still covered by the build-support
  tests.
- Not verified: non-100 % DPI (125/150/200 %) rendering, Windows Explorer and
  task-bar icon caching, Linux window icons, and real mouse/IME interaction.

### About dialog repository link (2026-11-23, twenty-second run)

The About footer carries the public repository address and a contribution hint,
and the address is now a clickable link:

- The URL is defined once as `repository` in the root `Cargo.toml`
  (`[workspace.package]`), inherited by `tftpd-r-gui-slint`
  (`repository.workspace = true`) and read at compile time with
  `env!("CARGO_PKG_REPOSITORY")`. Rust copies it into the `AppWindow` property;
  the dialog renders `@tr("Repository: {}", root.repository-url)`, so the
  address itself is never translated.
- The link sits in the bottom row on the left, opposite the Close button, with
  the pointer cursor and an accent-colour hover. Clicking it invokes
  `open_repository_url()`: on Windows `rundll32.exe url.dll,FileProtocolHandler
  <url>`, on Unix `xdg-open <url>`. The URL is one fixed argument, no shell is
  involved, and a failed spawn is written to the activity log with a localised
  message instead of crashing the panel.
- Two new translatable strings were added: `Repository: {}` → `仓库：{}` and
  `Issues and pull requests are welcome.` → `欢迎提出 issue 和 PR`. The welcome
  line stays in the information footer; the link moved to the Close row. The
  `.po` coverage, no-redundancy and placeholder tests pass.
- `the_repository_link_uses_a_fixed_https_address_and_a_shell_free_handler`
  asserts the exact Cargo URL and the platform command vector
  (`rundll32.exe` + `url.dll,FileProtocolHandler` + URL on Windows, `xdg-open` +
  URL elsewhere).
- Layout and rendering: `TFTPD_R_GUI_PREVIEW=about` was captured at 1× in
  dark/zh_CN and light/en (`ui-prefs.txt` in an isolated `APPDATA`). The link
  is fully visible at the bottom left (`https://github.com/greyskysoul/tftpd-r`),
  the Close button is on the same row at the right, and no text is clipped. A
  hover capture changed the link pixels from `Theme.accent-strong` to
  `Theme.accent`.
- Click test: the panel was launched with the preview, and a Win32
  `SetCursorPos`/`mouse_event` click was injected at the link. Within four
  seconds a new `msedge.exe` (PID 13128) had started, i.e. the handler passed the
  URL to the system default browser. The sandboxed Edge then showed an elevation
  prompt and did not load the page; that is the documented sandbox/browser
  limitation (Edge cannot start under the agent sandbox), not an application
  error. The normal-desktop browser path was therefore not observed.
- Verification: `cargo fmt --all -- --check` → exit 0; `cargo clippy --workspace
  --all-targets --locked --offline -- -D warnings` → exit 0; `cargo test
  --workspace --locked --offline` → **220 passed, 0 failed, 1 ignored**;
  `cargo build --workspace --release --locked --offline` → exit 0, 53.95 s;
  GNU x64 `tftpd-r.exe` **9,189,888 B** (+2,560 B over 9,187,328 B for the
  clickable link; +153,088 B / +1.69 % over the 0.3.1 9,036,800 B),
  `tftpd-r-server.exe` unchanged at **1,063,936 B**.
- Not verified: actual page load in a normal desktop session, `xdg-open` on a
  Linux desktop, and non-100 % DPI.

### Modal scrim colour (2026-11-23, twenty-third run)

The settings/About backdrop was reported as reddish; it is now a neutral black
overlay:

- Symptom: opening the settings dialog dimmed the panel with a pink/maroon wash
  instead of a neutral shade, and in dark mode the panel was not dimmed at all.
- Cause: Slint parses an eight-digit hex literal as `#rrggbbaa`, not ARGB
  (`i-slint-common`'s `parse_color_literal` tests assert `#01234567` →
  `0x67012345`). The old token `dark ? #99000000 : #66111827` therefore painted
  RGB `#661118` at 15 % alpha in light mode (a red tint) and RGB `#990000` at
  alpha 0 in dark mode (no overlay). `settings.slint` and `about.slint` share
  `Theme.scrim`, so both dialogs were affected.
- Fix: `ui/theme.slint` now uses
  `dark ? rgba(0, 0, 0, 0.60) : rgba(0, 0, 0, 0.40)`, keeping the intended
  60 %/40 % strength with pure black channels.
- Regression test: `the_modal_scrim_is_a_neutral_black_overlay` reads
  `ui/theme.slint`, splits the dark/light branches and requires
  `rgba(0, 0, 0, alpha)` with `0.30 <= alpha <= 0.85`. Run against the old
  literal it fails with "the scrim must be neutral black: #99000000"; with the
  fix it passes.
- Pixel check: the release panel was started with `TFTPD_R_GUI_PREVIEW=settings`
  and an isolated `APPDATA`, then captured through `PrintWindow` at 1×. The
  pixel outside the card moved from `#D8CED3` (R > G, pink) to `#8E9193`
  (neutral; the `#eef2f6` surface under 40 % black) at (20, 400) and
  (1110, 700). The dark-mode capture shows the toolbar and content dimmed
  behind the card, which the old alpha-0 value did not.
- Verification: `cargo fmt --all -- --check` → exit 0; `cargo clippy --workspace
  --all-targets --locked --offline -- -D warnings` → exit 0; `cargo test
  --workspace --locked --offline` → **221 passed, 0 failed, 1 ignored**;
  `cargo build --workspace --release --locked --offline` → exit 0, 89.18 s;
  sizes unchanged at `tftpd-r.exe` **9,189,888 B** and `tftpd-r-server.exe`
  **1,063,936 B**.
- Not verified: non-100 % DPI and a Linux desktop capture; only the software
  renderer at 1× was observed.

## Not verified (and therefore not claimed)
- **External TFTP client interoperability** (tftp-hpa, Tftpd64, PXE firmware,
  U-Boot, etc.). Only the in-repo test client and the raw Python client were
  used by the automated runs. Exception: the operator reported on 2026-11-25
  that a real machine's UEFI firmware downloaded and booted the kernel
  repeatedly; client/firmware version, server build, transfer size, SHA-256 and
  timing were not recorded, and the post-change (65,464-byte cap) run has not
  been done yet. Do not treat it as a complete interop record.
- **MSVC runtime coverage.** The x86_64 MSVC release binaries were run for
  `--version`, `--help`, `--smoke-test` and one daemon transfer in the 0.2.1
  check, but the interactive GUI, long-running service behaviour, LAN operation
  and the arm64 MSVC binaries were not run.
- **Linux/macOS runtime.** CI runs the full suite on Linux, but the GUI has never
  been run on a Linux desktop, and macOS is untested.
- **Notification-area icon and background mode (ADR 0018).** The automated agent
  session had no attached desktop, so `Shell_NotifyIconW` registration, the tray
  menu/left-click, Alt+F4 opening the close prompt, hiding to the tray,
  restoring from the tray or `--activate-only`, and the rendered
  `InstancePromptWindow` were not observed there; a startup-time registration
  attempt in that session failed with `NIM_ADD`, which is why registration is
  lazy. The **operator manually verified** these flows, including background
  hide/restore and the close prompt, on the real Windows desktop before release.
  The tray notification area itself was not captured by an automated screenshot.
- **Linux/BSD tray backend.** The Linux build compiles Slint's `ksni`
  StatusNotifierItem backend (pure Rust, no GTK build dependency), but no Linux
  desktop was available to run it. A desktop without a StatusNotifier host will
  not show the icon; the documented fallback is that hiding the last window
  exits the process, and a later launch can raise a hidden panel through the
  single-instance prompt.
- **LAN/deployment behaviour:** binding `0.0.0.0`, Windows Defender Firewall
  rules for TID ports, RDP sessions, concurrent real-world clients. Port 69 was
  actually bound by the daemon on this Windows machine (Windows normally allows
  low ports), so the "permission denied" hint was exercised only by unit tests,
  not by a real failed bind; the Linux root/`CAP_NET_BIND_SERVICE` path is
  untested.
- **GUI helper features:** the pre-warmed folder helper was exercised end to end
  by the ignored Rust test (start, open a real dialog, close it on shutdown) and
  its protocol was probed from PowerShell (READY, `PICK:`, reuse, UTF-8), but a
  real click on 浏览…/选择… followed by selecting a directory and confirming the
  dialog inside the Slint panel was not driven here (the agent session cannot run
  the GUI window). Address discovery was exercised only through the .NET API on
  this machine (not on Linux, not with VPN adapters appearing/disappearing, and
  not through the `hostname -I` fallback). The save/remember/restore path was
  verified by saving a prefilled settings form and relaunching, including the
  portable `.tftpd-r` fallback with a real unwritable `APPDATA`; the inline "not
  saved yet" hint was compiled but not visually captured. The native save dialog
  for log export opened but was not completed, so a file produced through the GUI
  remains unverified; its formatting and write path are unit-tested.
- **Release artifacts:** sizes and checksums are recorded for the GNU x64 local
  build and for the downloaded x64 MSVC `v0.2.1` archive; they are not a
  guarantee for other machines or toolchains. The x86_64 Linux archive and both
  aarch64 archives were not downloaded or run, and their icon resources were not
  inspected. No release-mode throughput benchmark was run, so the CPU cost of
  `opt-level = "z"` is unquantified.
- **MSVC/ARM64 executable icon.** The GNU x64 PE resources were verified (see
  the sixth run above); the MSVC path (passing the generated `.res` to
  `link.exe`) and the aarch64 resource were not executed or inspected here.
  Explorer's icon cache, shortcut icons and icon selection at non-default DPI
  were not checked visually on a target desktop.
- **Keyboard/IME input in the settings fields.** The fields received focus and
  rendered correctly, but the synthetic `WM_CHAR` used here was not conclusive
  for normal typing or Chinese IME composition; this needs a person on a target
  desktop.
- **Mouse dragging of the frameless window and edge/corner drag-resize.** The
  `WindowMoveArea` and `resize-border-width` backend paths were not exercised
  with a real mouse drag; only programmatic maximize/restore and the fixed
  initial size were verified. Snap layouts and double-click-to-maximize on the
  custom drag area are also untested.
- **Font rendering beyond this machine:** other DPI scales, Windows locale
  settings, Linux font stacks and screen readers/accessibility roles. The
  English and Simplified Chinese layouts were captured at one scale factor
  (1.75) only; a German/Traditional Chinese system is not a supported language,
  and the English fallback for it was checked headlessly, not visually.
- **Live system-theme tracking.** The 30 s `SystemThemeWatcher` re-read was not
  exercised against an actual change of the Windows app theme; only the startup
  read and the seeded preference were verified. The Linux probe (`gsettings`,
  `GTK_THEME`) was not executed at all.
- **Visual sign-off by a designer/user** on the new layout; the screenshots above
  are evidence of rendering, not an approved design review.
- **The single-instance prompt on a real desktop.** The state machine, lock
  heartbeat, request/acknowledgement round trip, `--new-instance`,
  `--activate-only` and the absence of a second lock are verified (see the
  2026-11-24 run), but the menu card itself was not rendered or clicked here: the
  agent session has no attached interactive desktop, so the "显示程序窗口 / 启动新实例 / 取消"
  buttons, the hidden-main-window behaviour, Escape/backdrop behaviour,
  `set_minimized(false)` and whether Windows actually grants the foreground were
  not observed. Two panels writing the same state files concurrently
  (`ui-prefs.txt`, `last-root.txt`) are also not exercised beyond the lock files.
- **Windows Service, IPC, uploads** — not implemented in this release. The
  single-instance handshake is a startup-only window-raise request, not an IPC
  control channel.
- **Fuzz/property testing** of the codec; tests are table-driven and
  boundary-focused instead.

## Manual acceptance checklist for a target machine

1. `cargo test --workspace` and `cargo build --workspace --release` on the target
   toolchain (MSVC and, if used, GNU).
2. Launch the GUI with a real `config.toml`; check the custom title bar, the
   window controls (minimize / maximize-restore / close), edge and corner drag
   resizing, the service-status chip at the far left of the toolbar, the bind
   address and the root *name* in the status bar, and that Chinese text renders
   without missing glyphs. Confirm that no console window appears.
2a. Set the Windows display language to Simplified Chinese and relaunch: every
   label, log line, status text and native dialog caption must be Chinese. Set
   it to any other language (including Traditional Chinese) and relaunch: the
   whole panel must be English with no mixed strings. Chinese content on disk and
   peer addresses must still render correctly in English mode.
2b. Switch the Windows app theme (`Settings → Personalisation → Colours`) while
   the panel runs in "Follow system": the panel must turn dark/light within
   30 seconds without a restart. Then choose Light and Dark in the settings
   dialog and confirm both apply immediately, survive a relaunch and are not
   overridden by the system setting. Check the settings dialog, the recent-root
   menu, the log filter drop-down, the inputs and the scrollbars in both schemes.
3. Start the server, download a file with a real TFTP client, confirm the file
   hash matches and the transfer appears/disappears in the 传输列表 with a live
   progress bar.
4. Use 重启 while a transfer is running or immediately after one; confirm the
   client sees the expected disconnect/retry behaviour and the UI reaches
   `运行中` again without freezing.
5. Stop the server during a large transfer; confirm the client sees an error and
   the UI reaches `已停止` without freezing.
6. Open the settings dialog and type into every field (including Chinese IME
   composition); select several bind addresses (including a real LAN address),
   use 浏览… to pick a root directory, save, then restart and confirm the new
   values are used. When port 69 is denied (for example, Linux without root/CAP_NET_BIND_SERVICE or Windows with a reserved port), confirm that the
   failure hint appears without any automatic fallback; then switch to an
   unprivileged port.
6a. In the same dialog, confirm **最大块大小** shows `默认 (65464)` and the
   drop-down lists the presets in descending order (32768 … 512). Select `1468`,
   save, restart the server and confirm the client's negotiated `blksize` does
   not exceed 1468 (for example, request `blksize=4096` and see it clamped).
   Also try a `config.toml` with a non-preset value such as `block_size = 1400`
   and confirm it appears as its own entry instead of being rewritten on save.
7. Click the root path in the status bar and switch between at least two recent
   directories; confirm the status bar, log and served files follow the selected
   directory.
8. Try `../`, a root-prefixed traversal (`/../file`), a drive path, a symlink
   inside the root and an oversized file; confirm the client receives an error
   and the server log shows a rejection. Also request `/file.bin` with the old
   client and confirm it is served from the configured root.
9. Flood events (large file, small `blksize`) and confirm the UI stays
   responsive and log/transfer lists stay bounded.
10. Close the window with the custom close button during an active transfer;
    confirm the process exits and no server task keeps running.
11. Verify firewall behaviour for the listening port and ephemeral TID ports.
12. Start a panel, then launch `tftpd-r` again: confirm the 显示程序窗口 / 启动新实例 /
    取消 prompt appears without a second panel window, that 取消 exits and
    writes no lock file, that 启动新实例 opens a second panel (and the next launch
    offers the prompt again), and that 显示程序窗口 restores a minimised first panel
    to the foreground. Check that the first panel's activity log records the
    activation, and that closing either panel removes only its own
    `instance-*.lock`.

## Reproducing the checks

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release

# GUI smoke test (opens a window for ~1.5 s and prints the resolved
# language, translated tagline, theme and darkness)
cargo run -p tftpd-r-gui-slint -- --smoke-test
```

## Forward test gates for the reordered phases

The following are planned acceptance tests; they have **not** been run unless a
result is later added to the evidence sections above.

### Phase 6 — Current-product validation

- Windows MSVC: full workspace fmt/clippy/test/release-build gate; record runner
  or target OS/toolchain and the exact artifact tested.
- Linux desktop: launch and interact with the Slint GUI in a real graphical
  session; separately record daemon/core test results. Headless CI compilation
  does not establish desktop usability.
- Independent TFTP client: record implementation/version, OS, options, transfer
  size and SHA-256; include legacy `get /file`, exact-block-size transfer,
  missing file and traversal rejection.
- LAN deployment: record client/server interfaces, firewall rules for the
  listener and TID traffic, and outcomes. Do not expose the test server to the
  public Internet.
- GUI hands-on: ordinary typing and IME composition, native directory picker,
  real mouse title-bar/resize controls, first-run/restart/close paths, Chinese
  rendering and a non-default DPI; test RDP only if it is in the declared support
  matrix.
- Release readiness: download each target archive, check its published digest,
  inspect contents and dependencies, execute only on available target hardware,
  and record unavailable targets as unverified. Complete dependency/license
  review and installation/upgrade/rollback documentation.

### Phase 7 — IPC

- Protocol tests cover exact framing limits, truncation, malformed DTOs, version
  negotiation, request IDs, response/event bounds and unsupported commands.
- Native transport tests cover ACL/peer rejection, remote access denial, stale
  endpoints, connection/rate/subscription caps, disconnects, reconnects and
  shutdown cleanup. Run platform-specific security tests on native CI runners.
- Controller contract tests cover status/start/stop, concurrent or duplicate
  commands, daemon restart, protocol mismatch, event resubscription and the GUI
  remaining responsive. Verify IPC cannot change the root or enable uploads.

### Phase 8 — WRQ uploads

- Only after ADR/security approval: test WRQ negotiation and state transitions,
  duplicate/reordered DATA, retries, TID validation, final blocks, wraparound,
  limits, cancellation and sanitized errors.
- Inject write, flush, disk-full, rename/commit and shutdown failures; verify temp
  cleanup and preservation of any pre-existing destination.
- Test traversal/symlink/reparse/overwrite policy and declared atomicity on each
  supported OS, then interoperate with an independent client and verify final
  file hashes. Retest that uploads remain rejected by default.

Every test record should include date, environment, command or manual steps,
expected/observed result, artifact or client identity, and a clear **pass / fail /
not run / blocked** status. Do not convert an unrun checklist into a pass claim.

# ADR 0020: Start the TFTP server automatically with the panel

- **Status:** accepted
- **Date:** 2026-12-14
- **Amends:** [ADR 0009](0009-gui-first-run-and-auto-restart.md) (the server is
  no longer always waiting for an explicit 启动)

## Context

The desktop panel is normally used on a machine that shares one directory for a
long time. After the first setup the operator had to press 启动 on every launch
even though the configuration had not changed. User feedback asked for an
"automatically start the TFTP server when the program starts" setting, enabled
by default, but only after the program had already run once and only when the
configuration is usable. Starting an unconfigured or broken profile
unattended would be surprising, and auto-starting an invalid `config.toml`
fallback would silently use the GUI's wildcard default.

## Decision

### Preference

- A new checkbox on the **Server** page of the settings dialog,
  "Start the TFTP server when the panel opens", stored as
  `auto-start=true|false` in `ui-prefs.txt` next to the theme and language keys.
  It is a panel preference, **not** part of `ServerConfig`, never written to
  `config.toml`, and never changes the bind addresses, port or root directory.
- Missing key, unreadable file or an unreadable value keeps the default `true`.
  `false` disables the automatic start until the operator enables it again.
- The checkbox is part of the Server page's form: **Save settings** persists it
  (Cancel restores the previous value). Saving reports whether the state file
  could be written; a failed write logs a WARN and the next launch keeps the
  previous value. The preference applies to the **next launch**; it does not
  start or stop the currently running server.

### First-launch gate

- The existing `ui-state.txt` gains a `launched=true` marker, written by every
  normal startup (including a second launch that shows the single-instance
  prompt) but not by `--smoke-test` or the screenshot previews. The marker is
  read before it is written, so the startup decision still sees the previous
  state.
- An existing `setup-shown=true` also means the profile ran before; profiles
  created before this ADR therefore start automatically on their next launch
  instead of being treated as a first launch once more.
- Deleting `ui-state.txt` restores the first-launch gate (and the setup dialog
  for an unconfigured profile).

### Startup decision

The embedded server is started by the panel at launch only when **all** of the
following hold:

1. `auto-start` is enabled;
2. this is not the first launch of the profile;
3. no `config.toml` exists, or the one that exists was read and validated
   successfully (an unreadable/invalid file is not auto-started with fallback
   defaults);
4. the effective configuration is servable: a selected root directory, port
   other than the test-only `0`, and `ServerConfig::validate()` succeeds (root
   exists and is a directory, ranges, unicast bind addresses, uploads disabled);
5. the startup setup dialog is not open — even when a remembered root would make
   the configuration valid, the operator is being asked to review it and must not
   find a server running behind the dialog;
6. the "TftpdR is already running" prompt is not open — a launch that is still
   waiting for the operator's choice must not bind ports in the background; and
7. this is not a development run (`--smoke-test`, `TFTPD_R_GUI_PREVIEW`).

The start goes through the same `EmbeddedController::start` call and the same
state bookkeeping as a manual start (`running_root`, `running_config`, remembered
root, activity log). A failure is logged with the normal start-failure message
and leaves the panel stopped; it never falls back to another port, binds a
different address or elevates.

## Consequences

- After the first successful configuration, later launches serve immediately;
  the toolbar still offers 停止/重启 and the close prompt still protects a
  running server.
- The first launch stays manual, so the setup dialog is never covered by a
  server that started with a half-finished configuration.
- The GUI's all-network first-run default now takes effect on later launches
  without another click when the operator saved it. This is explicitly recorded
  in `README.md` and `docs/security.md`: auto-start exposes exactly the saved
  configuration, and the preference can be disabled.
- An invalid `config.toml` is visible in the log and the settings form keeps
  working, but the server stays stopped until the operator starts it manually.
- A deliberately started second instance (`--new-instance`) tries to serve the
  same configuration; if the first panel still binds the address, the new
  instance logs the normal bind failure. The prompt/cancel path itself never
  starts a server.
- No change to `ServerConfig`, the daemon, the protocol, the sandbox or the
  security defaults; the only new persistent key is a panel-local boolean.

## Alternatives considered

- **Only auto-start when `config.toml` exists.** Rejected: the panel deliberately
  does not write `config.toml`, so GUI-only users would never get the feature.
- **A separate state file for the setting.** Rejected: `ui-prefs.txt` already
  stores panel preferences and has BOM-tolerant parsing and tests.
- **Persist immediately when the checkbox is clicked (like the theme).** Rejected:
  the checkbox sits on the page with Cancel/Save; applying it immediately would
  make Cancel misleading.
- **Auto-start after choosing "New instance" in the single-instance prompt.**
  Rejected for now: the first panel normally owns the same port, and the new
  instance would usually fail to bind; the operator can press 启动 explicitly.

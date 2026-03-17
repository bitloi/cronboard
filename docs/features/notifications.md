# Notifications on Cron Job Failure (Design)

This document investigates how Cronboard could notify users when a cron job fails. It compares approaches, recommends an option, and outlines how Cronboard would offer the possibility to activate it.

---

## Problem

Today you can create, edit, and delete cron jobs with Cronboard, but **if a cron job fails (e.g. non-zero exit), you get no notification**. The system cron runs the job; Cronboard only manages the crontab. There is no built-in way to observe run outcomes or alert the user.

---

## Requirements (from issue)

- Notifications when a cron job **fails** (failure must be defined: e.g. non-zero exit code).
- A **Python daemon or wrapper** that runs in the background and participates in detection and/or notification.
- **Opt-in only**: the daemon runs only if the user **activates notifications**.
- **Cronboard must offer a way to activate it** (config and/or UI).

---

## Failure detection: options compared

| Approach | How it works | Pros | Cons |
|----------|--------------|------|------|
| **Wrapper script** | Replace or wrap the command in crontab with a script that runs the real command, checks exit code, and notifies on non-zero. | Accurate; knows exactly which job failed and exit code. | Requires changing how commands are stored or executed; must not break existing jobs. |
| **Log watcher** | Daemon tails syslog or cron-specific log (e.g. `/var/log/syslog`, `CRON` lines) and parses for failure indicators. | No change to crontab entries. | OS- and distro-dependent; log format varies; may need root or log read access. |
| **Wrapper + state file** | Cronboard installs a small wrapper (e.g. `~/.local/bin/cronboard-wrap`). When notifications are enabled, user (or Cronboard) uses wrapper in commands. Wrapper runs the real command, writes outcome to a state file; daemon reads the file and sends notifications. | Clear ownership; works across systems if wrapper is portable. | User must adopt wrapper in new/changed jobs or Cronboard must suggest it; state file format and rotation must be defined. |
| **MAILTO / cron built-in** | Use cron’s `MAILTO` or similar so cron sends mail on failure. | No daemon; uses existing cron feature. | Not a “Python daemon/wrapper”; requires mail stack; often not configured. |
| **External service** | Use a third-party (e.g. healthchecks.io, Cronitor) that pings a URL on success; missing ping = failure. | Mature, hosted. | Out of scope for “create a python daemon/wrapper”; different design. |

**Recommendation:** **Wrapper + state file** (or a simple **wrapper that notifies directly**). It gives accurate, job-level failure detection without depending on log formats or mail. The daemon can run only when notifications are enabled, read from a state file or socket written by the wrapper, and send one notification per failure (e.g. desktop via `notify-send` or a small Python lib). Log watcher is a possible alternative if we want to avoid any change to how commands are run; it should be documented as OS-dependent.

---

## Daemon process: how it fits

Cronboard is a **TUI** that exits when the user quits. A notification feature needs a **separate, long-lived process** (the daemon) that:

1. Runs only when the user has **activated notifications** (e.g. `notifications_enabled = true` in config).
2. Reads config from `~/.config/cronboard/config.toml` and exits if notifications are disabled.
3. Either (a) runs a loop that periodically checks a state file (or log) for new failures and sends notifications, or (b) receives failure events from a wrapper (e.g. over a socket or file).
4. Sends notifications through at least one channel (e.g. desktop notification).

So the architecture is: **Cronboard TUI** (manages crontab; offers a way to enable notifications) + **separate entry point** (e.g. `cronboard-notify` or `cronboard --notify-daemon`) that runs the daemon. The daemon should be started by the user (or via systemd/launchd) when they enable notifications; Cronboard does not need to fork the daemon itself, but it must “offer the possibility to activate it” (config + docs, and optionally a UI toggle and instructions to run the daemon).

---

## Python daemon implementation

The issue references [python-daemon](https://pypi.org/project/python-daemon/) (PEP 3143). As of 2024 it is still maintained (e.g. 3.1.2); it provides a `DaemonContext` for well-behaved daemonization (fork, setsid, signal handling, etc.).

- **Option A:** Add `python-daemon` as an **optional** dependency (e.g. `pip install cronboard[daemon]`) and use it in the daemon entry point. Keeps the main install lightweight.
- **Option B:** Implement a minimal daemonize (double-fork, `os.setsid()`, redirect stdio) in the codebase to avoid a new dependency. More code to maintain; must match PEP 3143 behavior where it matters.

Either is acceptable for a future implementation; the chosen option should be documented in the implementation or release notes.

---

## How Cronboard would “offer the possibility to activate it”

1. **Config**  
   Extend `~/.config/cronboard/config.toml` with something like:
   - `notifications_enabled = false` (default). When `true`, the user intends to use notifications; the daemon (when run) will only run its loop if this is true.

2. **Docs**  
   In [Configuration](../configuration.md) (and optionally README): explain that notifications are opt-in, document `notifications_enabled`, and describe how to run the daemon (e.g. `cronboard-notify` or `cronboard --notify-daemon`) and how to start it at boot (example systemd unit or launchd plist).

3. **UI (optional)**  
   A Settings or “Notifications” area in the TUI that toggles `notifications_enabled` and shows a short message: “Run `cronboard-notify` (or add a systemd unit) to start the notification daemon.” This makes “activating” discoverable without running the daemon from the TUI process.

4. **Entry point**  
   A second script in `pyproject.toml`, e.g. `cronboard-notify = "cronboard.notify_daemon:main"`, so the user can run the daemon explicitly or from a service manager.

---

## Notification channel

The issue does not specify a channel. For a first version, one default is enough:

- **Desktop notifications** (e.g. `notify-send` on Linux, or a small cross-platform lib) so the feature works out of the box without email or external services.
- Alternatively, **log to a file** (e.g. `~/.config/cronboard/notifications.log`) that the user can tail or integrate with other tools.

Additional channels (email, webhook) can be added later and configured in the same config file.

---

## Edge cases and mitigations

| Edge case | Mitigation |
|-----------|------------|
| User enables notifications but daemon fails to start | Daemon logs to a known path or stderr; don’t crash the TUI. Document log location and how to run in foreground for debugging. |
| Multiple users on same machine | Daemon runs per user; config and state under `~/.config/cronboard` (or equivalent). No global shared state. |
| Crontab changed while daemon is running | Daemon may need to reload job list or wrapper registrations periodically; define and document behavior. |
| Daemon crashes or is killed | Document restart policy (e.g. systemd `Restart=on-failure`) or a small launcher that restarts the daemon. |
| No notification channel configured | Require at least one default (e.g. desktop) or document “no-op until configured.” |
| Windows / non-POSIX | python-daemon is POSIX-oriented. Document “Unix only” or skip daemon on Windows for the first version. |
| Existing crontab entries | Wrapper approach must not break existing jobs. New/edited jobs can opt in to the wrapper; or document “wrap all” and migration path. |

---

## Summary

- **Problem:** No notification when a cron job fails.
- **Recommended direction:** Opt-in Python daemon + wrapper (or wrapper-only) that detects failure (e.g. non-zero exit) and sends at least one notification (e.g. desktop). Daemon runs only when `notifications_enabled` is true; Cronboard offers activation via config, docs, and optionally UI + instructions to run the daemon.
- **Config:** Add `notifications_enabled` (default `false`) and document it.
- **Entry point:** New script (e.g. `cronboard-notify`) for the daemon; user or service manager starts it.
- **Daemon library:** python-daemon (optional extra) or minimal daemonize in-tree; document choice.
- **Edge cases:** Handled by per-user config, documented restart and log behavior, and clear scope (Unix, one default channel to start).

This design satisfies “investigate the possibility to create a python daemon/wrapper” and “Cronboard needs to offer somehow the possibility to activate it” while keeping the current codebase unchanged until an implementation is added.

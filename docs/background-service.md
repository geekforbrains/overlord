# Background Auto-Sync Service

Overlord includes a per-user background watcher managed through `overlord service`:

- **macOS:** `launchd` LaunchAgent at `~/Library/LaunchAgents/io.github.geekforbrains.overlord.watch.plist`
- **Linux:** `systemd --user` unit at `${XDG_CONFIG_HOME:-~/.config}/systemd/user/overlord-watch.service`

Overlord never installs a root or system-wide service.

## Lifecycle commands

```sh
overlord service install --dry-run   # print pinned binary, paths, and rendered unit without writing
overlord service install             # verify clean fleet, write unit + receipt, and start watcher
overlord service status              # compare the installed unit with the expected one and check it is running
overlord service logs                # print recent watcher log lines
overlord service uninstall           # stop and remove owned unit + receipt (leaves fleet files intact)
```

## Safety & ownership model

1. **Clean baseline requirement:** `overlord service install` runs a read-only fleet check first and refuses to install while conflicts or canonical validation errors exist.
2. **Pinned executable:** The service definition pins the resolved absolute path of the `overlord` binary and builds a minimal deterministic `PATH` around `overlord` and `git`. It pins `git` where `PATH` finds it (such as `/opt/homebrew/bin/git`), not a versioned install, so upgrading `git` doesn't break the watcher. If you move the `overlord` binary, re-run `overlord service install` (running `install.sh` refreshes an existing service automatically).
3. **Ownership marker:** Every generated unit file contains a `Managed by Overlord` marker. `install` and `uninstall` refuse to overwrite or delete a file without it, or one that is a symlink. `install` replaces an owned file even if it was edited by hand, and `status` reports one that differs from what `install` would write as `stale-or-modified`. Overlord also records the unit's SHA-256 digest in a receipt:
   - macOS: `~/Library/Application Support/Overlord/service.json`
   - Linux: `${XDG_STATE_HOME:-~/.local/state}/overlord/service.json`
4. **Singleton watcher lock:** Both `overlord watch` and the background service acquire `~/.local/state/overlord/watch.lock` so two watchers cannot reconcile the same home concurrently.

## Log files

- **macOS:** `~/Library/Logs/Overlord/watch.log`
- **Linux:** `journalctl --user -u overlord-watch.service` (viewable via `overlord service logs`)

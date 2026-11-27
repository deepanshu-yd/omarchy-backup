# Omarchy backup (Omarchy)

Managed by the **settings-sync** Omarchy plugin. Do not edit by hand —
run `settings-sync-ctl backup --push` on your machine instead.

- Date: 2026-11-27T07:25:13Z
- Host: Omarchy
- Theme: Tokyo Night
- Third-party plugins: 3

## Plugins (3)

| Plugin | State | Source |
|---|---|---|
| `omaplug` | enabled | https://github.com/fross100/omaplug.git @ 64df56e8 |
| `settings-sync` | enabled | https://github.com/isaactopo/omarchy-settings-sync.git @ 58d0704c |
| `tornikegomareli.spaces` | enabled | https://github.com/tornikegomareli/omarchy-spaces.git @ 751106fc |

Restore on a fresh install:

```bash
# install the plugin, then:
settings-sync-ctl restore --repo https://github.com/deepanshu-yd/omarchy-backup.git --yes
```

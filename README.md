# Omarchy backup (Omarchy)

Managed by the **settings-sync** Omarchy plugin. Do not edit by hand —
run `settings-sync-ctl backup --push` on your machine instead.

- Date: 2026-11-27T08:10:53Z
- Host: Omarchy
- Theme: Tokyo Night
- Third-party plugins: 4

## Plugins (4)

| Plugin | State | Source |
|---|---|---|
| `jankeesvw.notification-center` | enabled | https://github.com/jankeesvw/omarchy-notification-center.git @ 04f604ec |
| `omaplug` | enabled | https://github.com/fross100/omaplug.git @ f3566678 |
| `settings-sync` | enabled | https://github.com/isaactopo/omarchy-settings-sync.git @ 58d0704c |
| `tornikegomareli.spaces` | enabled | https://github.com/tornikegomareli/omarchy-spaces.git @ 0b8ffbd5 |

Restore on a fresh install:

```bash
# install the plugin, then:
settings-sync-ctl restore --repo https://github.com/deepanshu-yd/omarchy-backup.git --yes
```

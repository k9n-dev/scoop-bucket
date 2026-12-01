# k9n-dev Scoop Bucket

Scoop manifests for apps by [k9n-dev](https://github.com/k9n-dev).

```powershell
scoop bucket add k9n-dev https://github.com/k9n-dev/scoop-bucket
scoop install k9n-dev/nailcue
```

| Manifest | App |
|---|---|
| `nailcue` | [NailCue](https://nailcue.k9n.dev): gentle habit-awareness reminders using local camera detection |

Manifests are updated automatically by the release workflow of each app. Please report app issues in the app's own repository.

NailCue has its own in-app updater. When installed with Scoop, turn off "Check for updates" in NailCue's settings and update with `scoop update nailcue` instead, otherwise a second copy may be installed outside Scoop.

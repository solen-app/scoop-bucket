# Solen Scoop Bucket

Official [Scoop](https://scoop.sh/) bucket for [Solen](https://github.com/solen-app/solen).

## Install

```powershell
scoop bucket add solen https://github.com/solen-app/scoop-bucket
scoop install solen/solen
```

## Upgrade

```powershell
scoop update solen
```

Application data (`tasks.sqlite`, plugins, WebView2 data, crash logs) is persisted in `~/scoop/persist/solen/data` across upgrades.

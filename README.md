# scoop-bucket

Personal Scoop bucket with automated updates via GitHub Actions (`Excavator`).

## Usage

Add this bucket:

```powershell
scoop bucket add my-bucket https://github.com/zhifengle/scoop-bucket
```

Install apps:

```powershell
# WebCodex CLI (webcodex, webcodex-server, webcodex-runner)
scoop install my-bucket/webcodex

# WebCodex Desktop (GUI)
scoop install my-bucket/webcodex-desktop

# ProxyLane
scoop install my-bucket/proxylane
```

## Included Manifests

| App | Description | Upstream |
| :--- | :--- | :--- |
| `proxylane` | Windows process-level transparent proxy | [threatexpert/ProxyLane](https://github.com/threatexpert/ProxyLane) |
| `webcodex` | WebCodex CLI / Server / Runner | [yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex) |
| `webcodex-desktop` | WebCodex Desktop (Tauri GUI) | [yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex) |

## Local Maintenance

Check for updates (dry run):

```powershell
.\bin\checkver.ps1
```

Update manifests and SHA-256 hashes locally:

```powershell
.\bin\checkver.ps1 -u
```

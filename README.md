# Limbatus Scoop bucket

Windows packages published by [Limbatus](https://github.com/LimbatusDev).

Add this bucket from PowerShell:

```powershell
scoop bucket add limbatus https://github.com/LimbatusDev/scoop-bucket
scoop search limbatus/
```

[Toa](https://github.com/LimbatusDev/toa-player) will appear here with its
first Windows release. Once `bucket/toa.json` is available, run:

```powershell
scoop install limbatus/toa
scoop update toa
```

Scoop verifies the SHA-256 digest of the release ZIP for your architecture.
The Windows binaries are currently unsigned.

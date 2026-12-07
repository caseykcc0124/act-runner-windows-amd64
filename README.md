# Restore the archive

Download `part-1.txt` and `part-2.txt` into the same folder. In that folder, run PowerShell:

```powershell
[IO.File]::WriteAllBytes('act_runner-0.2.13-windows-amd64-encrypted.zip', [Convert]::FromBase64String(([IO.File]::ReadAllText('part-1.txt') + [IO.File]::ReadAllText('part-2.txt'))))
```

Open the resulting ZIP using 7-Zip or WinRAR and enter the separately supplied password.

The SHA-256 of the extracted executable is `b4e89ea32fa9fa47484c255c7841f9b88dec7bf2e37887701e794e9b62f817cb`.

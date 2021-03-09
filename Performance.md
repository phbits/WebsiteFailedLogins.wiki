The greatest performance impact on WebsiteFailedLogins is providing Logparser gigabytes upon gigabytes of logs. This can easily happen since Logparser recursively searches the provided [LogPath](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BWebsite%5D#website-logpath).

Worst case scenario, there will be three queries against the IIS logs with just a single invocation of WebsiteFailedLogins.
1. **FailedLoginsPerIP** - identifies IP addresses meeting or exceeding FailedLoginsPerIP threshold.
2. **TotalFailedLogins** - identifies if total failed login count meets or exceeds TotalFailedLogins threshold.
3. **TotalFailedLoginsIpList** - if TotalFailedLogins alert is generated (above #2), this query identifies contributing IP addresses and their failed login count.

To address this performance issue, practice good log maintenance. Place older logs in an archive allowing Logparser to only ingest what's necessary. Doing so will greatly improve performance. At minimum, logparser needs access to logs with a rolling window beginning with the timestamp established by [StartTime](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BWebsite%5D#website-starttime) [0] to the current time [1].

```powershell
[0] Establish StartTime: (Get-Date).ToUniversalTime().AddSeconds(<StartTime> * -1)
[1] Get current timestamp: [System.DateTime]::Now.ToUniversalTime()
```

The following is a useful one-liner for moving IIS log files to an archive folder. If possible, use [NTFS Compression](https://docs.microsoft.com/en-us/windows/win32/fileio/file-compression-and-decompression) on the parent archive folder. Doing so will provide the benefits of storing IIS logs as a compressed file without having to "zip" them. This allows future Logparser queries to be run against the archived logs without having to extract zip files first.
```powershell
Get-ChildItem -Path D:\IIS-Log-Path\ -Filter "u_ex*.log" | ?{ $_.LastWriteTime -lt (Get-Date).AddDays(-1) } | %{ Move-Item -LiteralPath $($_.FullName) -Destination D:\IIS-Log-Archive\ }
```

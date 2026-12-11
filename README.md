# Test-CVE-2026-105519.ps1

Checks a Windows host for CVE-2026-105519 (Microsoft IIS, exploited in the wild) and reports a verdict with evidence: OS build vs. fixed build, IIS sites and bindings, and hard-coded ASP.NET machine keys.
With `-Remediate` it can also download the fix from the Microsoft Update Catalog, verify it, install it with DISM (live progress) and schedule a reboot. Every change asks first.

## Examples

Check this server (read-only):

```powershell
.\Test-CVE-2026-105519.ps1
```

Save JSON evidence to a share, and list recently changed script files in the web roots:

```powershell
.\Test-CVE-2026-105519.ps1 -Json -OutFile "\\fileserver\cve\$env:COMPUTERNAME.json" -HuntWebRoots
```

Patch it interactively (asks before installing and before rebooting):

```powershell
.\Test-CVE-2026-105519.ps1 -Remediate
```

Preview what remediation would do, without changing anything:

```powershell
.\Test-CVE-2026-105519.ps1 -Remediate -WhatIf
```

Unattended, from a pre-downloaded file, reboot in 10 minutes:

```powershell
.\Test-CVE-2026-105519.ps1 -Remediate -MsuPath \\fileserver\patches\KB5143584 -RebootDelaySeconds 600 -Confirm:$false -Json -OutFile C:\Temp\cve.json
```

## Verdicts and exit codes

| Verdict / result | Exit code |
|---|---|
| Patched, NotApplicable (no IIS) | 0 |
| Vulnerable, PendingReboot | 1 |
| Unknown (unrecognised build, or a check failed) | 2 |
| Remediation failed | 3 |
| Update installed, reboot scheduled or needed | 3010 |

## Notes

- Run as Administrator. Works in Windows PowerShell 5.1 and PowerShell 7.
- Other options: `-NoReboot`, `-Force` (also patch hosts without IIS), `-DownloadPath`, `-HuntDays`. Full help: `Get-Help .\Test-CVE-2026-105519.ps1 -Full`.
- Installs can take 20–60 minutes. Cancel a scheduled reboot with `shutdown /a`. After the reboot, run the script again to confirm **Patched**.
- The related .NET Framework CVE-2026-142748 needs its own December update; the script does not check it.
- Fixed builds come from the [watchTowr FAQ](https://watchtowr.com/intelligence/microsoft-iis-cve-2026-105519-faq/).

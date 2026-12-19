# AccentLogic HP Debloat

Silent OEM cleanup for new HP Windows 10/11 PCs used by AccentLogic.

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
irm https://raw.githubusercontent.com/accentdavid/hp-debloat/main/hp-debloat.ps1 | iex
```

Run **elevated**. The script refuses non-HP hardware unless you pass `-Force`.

The branded landing page ships on a `*.grok.me` host via Grok Build → Publish (same path as Dell Strip and Lenovo ThinkClean). The script source of truth stays on this repo so NinjaOne and `irm | iex` keep a stable URL.

## What it removes

- HP consumer AppX: myHP, JumpStarts, QuickDrop, WorkWell, EasyClean, Privacy Settings, Power Manager, Welcome, Connected Music, etc.
- HP Wolf / Sure Click / Sure Sense / Sure Run / Sure Recover (correct uninstall order)
- HP Client Security Manager, Security Update Service (last), Notifications, Connection Optimizer, Documentation
- **HP WXP Insights** (the HP Insights for Windows / HP Touchpoint Analytics agent):
  - the agent and both of its MSI packages (agent + analytics), uninstalled through the InstallShield bootstrapper that owns them, plus the tray app and the leftover install folders
  - the `HP Touchpoint Manager\Agent` registry key, so nothing re-enrolls from the local state
  - the HP Services Scan services `hpsvcsscan` and `hptpsmarthealthservice`, stopped and disabled — this is what stops Windows Update / Services Scan from reinstalling the agent
  - **unenrollment**: HP's own bootstrapper unenrolls the device from the WXP Insights service as part of the uninstall. That step talks to HP, so it needs internet (see *Requirements and caveats*)
  - idempotent: a machine that never had the agent, or any second run, logs `WXP-INSIGHTS: not-present` and changes nothing
  - unenrollment is the agent's, not the portal's: if the device is still listed in the WXP Insights portal after an online run, delete it there (Devices → PCs → Delete) or ask `support@wxp.hp.com` to remove the serial
- Poly Lens (peripheral app)
- Trial AV that ships on consumer HP images (McAfee LiveSafe, WebAdvisor, Security Scan Plus)
- HP Support Assistant (Ninja + Windows Update cover drivers)

## What it keeps

- OneDrive
- HP Audio Control / Realtek audio UWP
- Function-key / hotkey UWP services
- Chipset, GPU, NIC, touchpad, printer drivers
- HP PC Hardware Diagnostics (useful on warranty tickets)
- HP Smart when an HP printer is present

## Requirements and caveats

- **WXP Insights unenrollment needs internet.** The device must be online for the agent removal to also unenroll it. An offline run does not half-remove anything: the script probes TCP 443 to `www.hpdaas.com` and `discovery.hpdaas.com` first, skips the removal entirely and logs `WXP-INSIGHTS: skipped-offline`, so HP's "Unenrollment failed" wizard never appears. Re-run while online to finish.
- **G10 or newer with HP Premium / Premium+ Support:** run HP's Disabling Telemetry procedure **first** — <https://learn.workforceexperience.hp.com/docs/disabling-telemetry> — then this script. The script detects the generation and logs a `WARNING` with that order (HP Services Scan suppressed/removed first, then the agent, then the portal device delete, then `AllowSupport=Rejected`) and continues; it does not block.
- **Paid alerting trade-off:** stopping and disabling `hpsvcsscan` / `hptpsmarthealthservice` also disables HP's predictive hardware-failure alerts. On a machine with a paid Premium/Premium+ plan that is a service the customer bought — read the `WARNING` above before accepting the result.
- HP Sure Run persistence in BIOS can reinstall Wolf after reboot. Disable Sure Run in BIOS if it comes back.
- Re-run after the first reboot if Wolf or Connection Optimizer is still present.
- This does not remove Microsoft Store consumer apps (Xbox, Solitaire, etc.). Use Ninja script **Remove Microsoft Bloatware** (id 88) for that.

## NinjaOne

Paste `hp-debloat.ps1` into a Windows PowerShell automation script. Run as **SYSTEM**. No GUI prompts, no reboot prompt, no interactive input.

Log:

`C:\ProgramData\AccentLogic\HP-Debloat.log`

Detection tag:

`C:\ProgramData\AccentLogic\HP-Debloat.tag`

### WXP Insights status tokens

Each run appends **exactly one** WXP Insights status line to the log (and echoes it to stdout), so NinjaOne / TRMM script checks can assert on it:

| Token | When it is written | How to treat it |
| --- | --- | --- |
| `WXP-INSIGHTS: removed` | agent detected, device online, removal sequence completed and the post-check came back clean | agent gone and device unenrolled — success |
| `WXP-INSIGHTS: not-present` | nothing detected: no `hpLHAgent` service, no `{24CB35EB-...}` uninstall key in either registry view, no `HP Touchpoint Manager\Agent` key | clean machine, or the value on every re-run — not a failure |
| `WXP-INSIGHTS: skipped-offline` | agent present, but TCP 443 to both `www.hpdaas.com` and `discovery.hpdaas.com` failed (~3 s each) | nothing was touched; re-run while online to unenroll |

A failed or partial removal logs `WXP-INSIGHTS: ERROR ...` **instead of** a success token, so a check that matches `WXP-INSIGHTS: removed` fails closed rather than reporting a false pass.

Lines are timestamped and levelled, so match on the token text, not the line start:

```
2026-12-19 16:57:04 [INFO] WXP-INSIGHTS: removed
2026-12-19 16:57:04 [INFO] WXP-INSIGHTS: not-present
2026-12-19 16:57:04 [WARNING] WXP-INSIGHTS: skipped-offline - cannot unenroll (...)
```

Grep for the last token in the log:

```powershell
Select-String -Path 'C:\ProgramData\AccentLogic\HP-Debloat.log' -Pattern 'WXP-INSIGHTS: (removed|not-present|skipped-offline)' |
    Select-Object -Last 1
```

NinjaOne automation result parsing:

```powershell
switch -Regex ((Select-String -Path 'C:\ProgramData\AccentLogic\HP-Debloat.log' `
        -Pattern 'WXP-INSIGHTS: (removed|not-present|skipped-offline|ERROR)' | Select-Object -Last 1).Line) {
    'WXP-INSIGHTS: removed'         { exit 0 }
    'WXP-INSIGHTS: not-present'     { exit 0 }
    'WXP-INSIGHTS: skipped-offline' { exit 1 }   # rerun while online
    default                         { exit 2 }   # ERROR or no token — investigate
}
```

## Switches

`irm | iex` cannot pass parameters. Download then run:

```powershell
irm https://raw.githubusercontent.com/accentdavid/hp-debloat/main/hp-debloat.ps1 -OutFile $env:TEMP\hp-debloat.ps1
& $env:TEMP\hp-debloat.ps1 -WhatIf
```

| Switch | Meaning |
| --- | --- |
| `-WhatIf` | Report only |
| `-Force` | Skip HP manufacturer check |
| `-KeepSupportAssistant` | Leave HPSA installed |
| `-KeepOmen` | Leave Omen Gaming Hub / Command Center |
| `-RemoveDiagnostics` | Also remove HP PC Hardware Diagnostics |

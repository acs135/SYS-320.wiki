---
tags:
  - event-logs
  - get-eventlog
  - system-log
  - application-log
  - security-log
  - source-filter
  - time-filter
  - adddays
  - eventid
  - instanceid
  - replacementstrings
  - get-winevent
---
## Overview

[Week 3](https://github.com/acs135/SYS-320/tree/main/week3) scripts demonstrate querying the Windows Event Log to extract:

- logon/logoff events (Winlogon source)
- startup/shutdown events (Event ID filtering) ([[Filtering and Operators]])

The primary cmdlet used is `Get-EventLog`.
## `Get-EventLog` basics
### Log selection

```powershell
Get-EventLog System
```

Common logs include:

- `System`
- `Application`
- `Security` (often requires admin privileges)
### Time filtering

Lab pattern:

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
-After (Get-Date).AddDays(-$days)
```

Meaning:

- `Get-Date` returns the current date/time.
- `.AddDays(-N)` returns a date/time N days in the past.
- `-After ...` returns entries newer than that timestamp.
### Source filtering

Lab pattern:

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
-Source Microsoft-Windows-Winlogon
```

Meaning:

- `-Source` filters events created by a particular provider/source.
- Source names vary by event type and Windows version.
## Event identifiers

Two identifiers appear in the lab:

- `EventID` (often used for filtering)
- `InstanceId` (sometimes used as a more specific identifier)

The scripts:
- map `InstanceId 7001/7002` to Logon/Logoff
- filter `EventID 6005/6006` for Startup/Shutdown
## Modern alternative: `Get-WinEvent`

`Get-WinEvent` is the modern event query cmdlet and is typically faster and more flexible.

Equivalent query patterns include:

```powershell
Get-WinEvent -FilterHashtable @{ LogName='System'; Id=6005; StartTime=(Get-Date).AddDays(-15) }
```

The lab’s use of `Get-EventLog` remains common in introductory scripting exercises.
## Output shaping

Event log cmdlets return rich event objects. Common properties:

- `TimeGenerated` (Get-EventLog)
- `Id` / `EventID`
- `Source`
- `Message`
- `ReplacementStrings` (where applicable) ([[SIDs and Account Translation#SID extraction pattern (lab)]])
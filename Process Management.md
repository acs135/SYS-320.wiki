---
tags:
  - process
  - get-process
  - stop-process
  - start-process
  - process-filtering
  - path-property
  - erroraction
  - silentlycontinue
  - boolean-cast
  - conditional-logic
  - system32-filter
  - automation-control
---
## Overview

[Week 2](https://github.com/acs135/SYS-320/tree/main/week2) scripts demonstrate process discovery and control:

- querying processes by name pattern
- filtering on process properties (e.g., `Path`)
- stopping and starting processes conditionally
## Discovering processes
### Lab example: wildcard name search

[Process Management - 1](https://github.com/acs135/SYS-320/blob/main/week2/Process%20Management%20-%201.ps1)

```powershell
Get-Process -Name C*
```

Notes:

- `-Name` supports wildcard patterns. ([[Filtering and Operators#Wildcard matching]])
- This filters at the cmdlet parameter level rather than piping everything into `Where-Object`.
## Filtering by executable path
### Lab example: exclude paths containing `system32`

[Process Management - 1](https://github.com/acs135/SYS-320/blob/main/week2/Process%20Management%20-%201.ps1)

```powershell
Get-Process |
  Where-Object { $_.Path -and $_.Path -notmatch "system32" } |
  Select-Object Name, Path
```

Notes:

- Some processes do not expose `Path` due to permissions or process type; the `$_ .Path -and ...` guard prevents null errors. ([[Patterns, Pitfalls, and Refactors#Pattern defensive property checks]])
- `-notmatch` uses regex matching. ([[Filtering and Operators#Regex matching]])
### Improved pattern: wildcard ([[Filtering and Operators#Wildcard matching]]) (non-regex) exclusion

[[Patterns, Pitfalls, and Refactors#Pitfall Wildcard vs regex confusion]]

```powershell
Get-Process |
  Where-Object { $_.Path -and $_.Path -notlike "*\system32\*" } |
  Select-Object Name, Path
```
## Conditional process control (Chrome example)
### Lab example

[Process Management - 1](https://github.com/acs135/SYS-320/blob/main/week2/Process%20Management%20-%201.ps1)

```powershell
$chromeexists = [bool](Get-Process -Name chrome -ErrorAction SilentlyContinue)
if ($chromeexists) {
  Stop-Process -Name "chrome"
} else {
  Start-Process -FilePath chrome.exe -ArgumentList "https://champlain.edu"
}
```

Key concepts:

- `-ErrorAction SilentlyContinue` prevents an error when the process does not exist. ([[Patterns, Pitfalls, and Refactors#`-ErrorAction`]])
- Casting to `[bool]` converts “found process objects” into a simple True/False test.
- `Start-Process` launches an executable with arguments.
### Improved pattern: operate on returned process objects

```powershell
$chrome = Get-Process -Name chrome -ErrorAction SilentlyContinue
if ($chrome) {
  $chrome | Stop-Process
} else {
  Start-Process -FilePath "chrome.exe" -ArgumentList "https://champlain.edu"
}
```

Notes:

- Stopping specific objects is safer than stopping “by name” in environments where multiple similarly named processes exist.
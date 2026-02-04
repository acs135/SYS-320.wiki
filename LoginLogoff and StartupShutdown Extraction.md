---
tags:
  - logon
  - logoff
  - startup
  - shutdown
  - winlogon
  - eventid-6005
  - eventid-6006
  - instancid-7001
  - instanceid-7002
  - event-mapping
  - pscustomobject-table
  - reporting
  - instanceid
---
## Overview

[Week 3](https://github.com/acs135/SYS-320/tree/main/week3) scripts implement three functions:

- `GetLoginouts` : logon/logoff activity
- `GetStartups` : system startup events
- `GetShutdowns` : system shutdown events

Each function returns an array of `[PSCustomObject]` records with consistent fields:

- `Time`
- `Id`
- `Event`
- `User`
## Logon and logoff: `GetLoginouts`
### Lab query

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
Get-EventLog System -Source Microsoft-Windows-Winlogon -After (Get-Date).AddDays(-$days)
```
### Event classification

```powershell
if ($evt.InstanceId -eq 7001) { $event = "Logon" }
if ($evt.InstanceId -eq 7002) { $event = "Logoff" }
```
### Identity extraction

The lab reads a SID from `ReplacementStrings[1]`, then translates it to an account name. ([[SIDs and Account Translation]])
### Output record shape

```powershell
[PSCustomObject]@{
  Time  = $evt.TimeGenerated
  Id    = $evt.InstanceId
  Event = $event
  User  = $user
}
```
## Startup: `GetStartups`
### Lab query

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
Get-EventLog System -After (Get-Date).AddDays(-$days) |
  Where-Object { $_.EventID -eq 6005 }
```
### Mapping

- `6005` is labeled as `Startup`
- user is set to `"System"` in the lab output
### Note on stored Id

The script filters by `EventID` but stores `InstanceId` in the output column labeled `Id`. If the intent is to store `EventID`, the output can be adjusted:

```powershell
Id = $evt.EventID
```
## Shutdown: `GetShutdowns`
### Lab query

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
Get-EventLog System -After (Get-Date).AddDays(-$days) |
  Where-Object { $_.EventID -eq 6006 }
```
### Mapping

- `6006` is labeled as `Shutdown`
- user is set to `"System"`
## Consuming the output (main script)

`main.ps1` calls each function and prints the resulting tables:

```powershell
$loginoutsTable = GetLoginouts 15
$startupsTable  = GetStartups 25
$shutdownsTable = GetShutdowns 25
```

Because output is structured objects, follow-on operations are straightforward:

```powershell
$loginoutsTable | Sort-Object Time -Descending
$shutdownsTable | Export-Csv .\shutdowns.csv -NoTypeInformation
```
---
tags:
  - services
  - get-service
  - service-status
  - stopped-services
  - sort-object
  - export-csv
  - select-object
  - reporting
  - inventory
  - starttype
  - automation-output
  - csv-cleaning
---
## Overview

Week 2 scripts demonstrate service discovery and exporting results to CSV:

- `Get-Service` for service status
- `Where-Object` for filtering stopped services ([[Filtering and Operators]])
- `Sort-Object` for consistent ordering ([[Objects and the Pipeline#Sorting]])
- `Export-Csv` for structured output ([[Output and Formatting#CSV export]])
## Listing stopped services
### Lab example

[Process Management - 1](https://github.com/acs135/SYS-320/blob/main/week2/Process%20Management%20-%201.ps1)

```powershell
$stoppedService = (Get-Service | Where-Object { $_.Status -eq "Stopped" }) | Sort-Object Name
$stoppedService | Export-Csv -Path stoppedservices.csv
```

Concepts:

- `Get-Service` returns objects with properties such as `Name`, `DisplayName`, `Status`.
- `Sort-Object Name` produces stable, alphabetic output. ([[Objects and the Pipeline#Sorting]])
- `Export-Csv` serializes object properties into CSV rows. ([[Output and Formatting#CSV export]])
## Recommended CSV export options

```powershell
$stoppedService |
  Select-Object Name, DisplayName, Status |
  Export-Csv -Path .\stoppedservices.csv -NoTypeInformation -Encoding UTF8
```

Notes:

- `-NoTypeInformation` removes the type header line in the CSV.
- Selecting explicit properties prevents unexpectedly wide CSVs.
## Common follow-on queries
### Count stopped services

```powershell
($stoppedService | Measure-Object).Count
```
### Export “critical” services only (example)

```powershell
Get-Service |
  Where-Object { $_.Status -ne "Running" -and $_.StartType -eq "Automatic" } |
  Select-Object Name, Status, StartType |
  Export-Csv .\nonrunning-automatic-services.csv -NoTypeInformation
```
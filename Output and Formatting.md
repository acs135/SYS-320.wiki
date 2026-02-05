---
tags:
  - output-stream
  - write-output
  - write-host
  - format-table
  - format-list
  - select-object
  - expandproperty
  - export-csv
  - encoding-utf8
  - no-type-information
  - display-vs-data
  - pipeline-ending
---
## Overview

PowerShell distinguishes between:

- producing objects for downstream automation
- rendering output for human-readable display

The labs demonstrate both output production (`Select-Object`, property access) and display formatting (`Format-Table`).
## Output cmdlets in the labs

### `Select-Object`

Projects properties while preserving object output.

Lab example:

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled = True" | Select-Object DHCPServer
```

Recommended for: exporting, further filtering, scripting.
### `Format-Table`

Formats output for the console. It is a **terminal rendering** step.

Lab example:

```powershell
... | Format-Table -HideTableHeaders
```

Caution: formatting cmdlets should usually be the final pipeline stage. They change output into formatting data that is not suitable for export or further automation.
## `Write-Host` vs `Write-Output` (`echo`)

The labs use:

- `echo` (alias of `Write-Output`) for informational headings
- `Write-Host` for direct console messaging
### `Write-Output` / `echo`

Writes to the output stream and participates in the pipeline.

```powershell
echo "Heading"
```
### `Write-Host`

Writes directly to the host UI; does not flow through the pipeline.

```powershell
Write-Host "Folder Already Exist"
```

Rule of thumb:

- Use `Write-Output` when output should be captured or piped.
- Use `Write-Host` for purely cosmetic console messages.
## Property access for minimal output

[[Objects and the Pipeline#Property access vs projection]]

To emit a single property value without formatting:

```powershell
(Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled = True").DHCPServer
```

This often replaces `Select-Object ... | Format-Table` for “simple value” output.
## Display patterns for tables of objects

When data is already structured (e.g., `[PSCustomObject]` tables from the [Week 3](https://github.com/acs135/SYS-320/tree/main/week3) scripts), these display patterns are common:

```powershell
$events | Sort-Object Time -Descending | Format-Table -AutoSize
$events | Format-List *
```
## Export patterns

### CSV export 

([[Service Inventory and Export#Recommended CSV export options]])

```powershell
$stopped |
  Select-Object Name, DisplayName, Status |
  Export-Csv .\stoppedservices.csv -NoTypeInformation -Encoding UTF8
```
### Plain text export

```powershell
$names = Get-ChildItem -Filter *.ps1 | Select-Object -ExpandProperty Name
$names | Set-Content .\out.txt
```

## Text Search Output (`Select-String`)

[[Searching Text with `Select-String`]]

[Week 4](https://github.com/acs135/SYS-320/tree/main/week4) uses `Select-String` to search log files. `Select-String` outputs **MatchInfo** objects, not plain strings. Common properties:

- `Line`
- `LineNumber`
- `Path`
- `Pattern`
- `Matches` (regex match details [[Filtering and Operators#Regex matching]])

### Display match line numbers and text

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
Get-Content C:\xampp\apache\logs\*.log | Select-String "error" | Format-Table LineNumber, Line
```

Caution: `Format-Table` is display only; export scenarios should project properties before exporting.

```powershell
Get-Content C:\xampp\apache\logs\*.log |
  Select-String "error" |
  Select-Object Path, LineNumber, Line
```

## Summaries vs Full Output (`Group-Object -NoElement`)

[Week 4](https://github.com/acs135/SYS-320/tree/main/week4) uses `Group-Object -NoElement` to produce counts without listing every grouped item.

```powershell
$ips | Group-Object -NoElement
```

This returns objects with:

- `Name`   (group key)
- `Count` (number of occurrences)
---
tags:
  - select-string
  - regex
  - notmatch
  - log-search
  - matchinfo
  - line-number
  - status-codes
  - wildcards
  - text-filtering
---
## Overview

[[Output and Formatting#Text Search Output (`Select-String`)]]

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) uses `Select-String` to search Apache log files for:

- specific status codes (e.g., 404, 400)
- exclusion patterns (e.g., not 200)
- keyword occurrences across multiple log files (e.g., “error”)

`Select-String` performs regex-based matching ([[Filtering and Operators#Regex matching]]) by default and returns **MatchInfo** objects.
## Basic matching
### Match multiple patterns

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
Get-Content C:\xampp\apache\logs\access.log | Select-String " 404 ", " 400 "
```

Notes:

- passing multiple strings searches for any of the supplied patterns
- the patterns here include spaces to reduce accidental matches (e.g., “4040”)
### Exclude matches (`-NotMatch`)

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
Get-Content C:\xampp\apache\logs\access.log | Select-String -NotMatch " 200 "
```

Meaning:

- return lines that do **not** match the pattern ([[Filtering and Operators#Regex matching]])
## Searching across many log files

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
Get-Content C:\xampp\apache\logs\*.log | Select-String "error"
```

Display with line numbers:

```powershell
Get-Content C:\xampp\apache\logs\*.log |
  Select-String "error" |
  Format-Table LineNumber, Line
```
## Understanding `MatchInfo` output

`Select-String` outputs objects with useful properties:

```powershell
$match = Get-Content C:\xampp\apache\logs\access.log |
  Select-String " 404 " |
  Select-Object -First 1

$match | Format-List *
```

Common properties:

- `Line`       : the full text line that matched
- `LineNumber` : line number within the file
- `Path`       : file path (when `-Path` is used or when content is read from multiple files)
- `Pattern`    : pattern used for matching
## Capturing specific fields from matching lines

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) extracts IP addresses from 404 lines by splitting on whitespace:

```powershell
$matches = Get-Content C:\xampp\apache\logs\access.log | Select-String " 404 "
$ips = $matches.ForEach({ ( $_ -split "\s+" )[0] })
```

Notes:

- `$_` is a `MatchInfo` object in this context; PowerShell stringifies it as the matched line
- `-split "\s+"` is whitespace-safe and avoids empty fields caused by multiple spaces
## Search mode options

### Simple (non-regex) matching

When patterns should be treated as literal text (no regex metacharacters):

```powershell
Select-String -SimpleMatch "[error]"
```
### Case sensitivity

```powershell
Select-String -CaseSensitive "Error"
```
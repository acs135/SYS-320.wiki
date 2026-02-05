---
tags:
  - apache
  - access-log
  - log-parsing
  - split-operator
  - pscustomobject
  - structured-data
  - http-method
  - status-codes
  - user-agent
  - referer
---
## Overview

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) implements an Apache log parser that reads an `access.log` file and converts each line into a `[PSCustomObject]` for structured analysis.

Once log lines are parsed into objects, the same analysis patterns used elsewhere in PowerShell apply:

- filter records with `Where-Object` ([[Filtering and Operators]])
- group and count with `Group-Object` ([[Bulk Rename and Recursion#]])
- export results with `Export-Csv` ([[Output and Formatting#CSV export]])
## Input file location (lab)

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) targets the XAMPP Apache access log:

```powershell
C:\xampp\apache\logs\access.log
```
## Parser function: `GetApacheLogs`

[Parsing Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Parsing%20Apache%20Logs.ps1)

The lab parser:

1. reads each log line
2. splits the line on spaces ([[Filtering and Operators#`-split` Operator]])
3. extracts fixed-position fields
4. rebuilds multi-token fields (User-Agent) ([[Filtering and Operators#Array Ranges (slice)]])

Lab implementation pattern:

```powershell
function GetApacheLogs {
  $accesslogtable = @()

  Get-Content C:\xampp\apache\logs\access.log | ForEach-Object {
    $log = ($_ -split " ")
    $ip = $log[0]
    $time = $log[3] + $log[4]
    $method = $log[5].Trim('"')
    $page = $log[6]
    $protocol = $log[7].Trim('"')
    $response = $log[8]
    $responsesize = $log[9]
    $referer = $log[10]
    $useragent = ($log[11..($log.Length-1)] -join ' ').Trim('"')

    $accesslogtable += [PSCustomObject]@{
      IP              = $ip
      Time            = $time
      Method          = $method
      Page            = $page
      Protocol        = $protocol
      Response        = $response
      'Response Size' = $responsesize
      Referer         = $referer
      'User Agent'    = $useragent
    }
  }

  $accesslogtable
}
```
## Field mapping (based on array indices)

After `-split " "`, the script maps fields by index:

- `[0]`  → IP address
- `[3]` + `[4]` → timestamp tokens combined (includes brackets / timezone)
- `[5]`  → HTTP method token (trim leading quote)
- `[6]`  → requested path
- `[7]`  → protocol token (trim trailing quote)
- `[8]`  → status code (response)
- `[9]`  → response size
- `[10]` → referer token
- `[11..end]` → user-agent tokens combined and trimmed ([[Filtering and Operators#Array Ranges (slice)]])
## Analysis examples (main script)

[Week 4](https://github.com/acs135/SYS-320/tree/main/week4) filters parsed logs by page and referer:

[main](https://github.com/acs135/SYS-320/blob/main/week4/main.ps1)

```powershell
GetApacheLogs |
  Where-Object { $_.Page -ilike "*/page2.html*" -and $_.Referer -ilike "*index.html*" } |
  Format-Table
```
## Known limitations of space-splitting

[[Filtering and Operators#`-split` Operator]]

Splitting on a single space assumes a stable field layout. Practical issues include:

- consecutive spaces causing empty fields
- quoted strings containing spaces (especially user-agent)
- missing referer or user-agent represented as `"-"`
- request lines that include spaces beyond the standard `METHOD PATH PROTOCOL` layout

The lab handles user-agent spaces by re-joining `[11..end]`. Other edge cases may still produce misaligned fields.
## Improved pattern: whitespace-safe split

Use a whitespace regex to reduce empty field problems:

```powershell
$log = $line -split "\s+"
```
## Improved pattern: avoid `+=` in loops (stream output)

Instead of appending to an array with `+=`, emit objects directly:

```powershell
function GetApacheLogs {
  Get-Content C:\xampp\apache\logs\access.log | ForEach-Object {
    $log = ($_ -split "\s+")
    if ($log.Length -lt 12) { return }

    [PSCustomObject]@{
      IP           = $log[0]
      Time         = $log[3] + $log[4]
      Method       = $log[5].Trim('"')
      Page         = $log[6]
      Protocol     = $log[7].Trim('"')
      Response     = $log[8]
      ResponseSize = $log[9]
      Referer      = $log[10].Trim('"')
      UserAgent    = ($log[11..($log.Length-1)] -join ' ').Trim('"')
    }
  }
}
```

Notes:

- streaming output is more scalable for large logs
- property names without spaces are easier to access (`$_.UserAgent` vs `$_.\"User Agent\"`)
## Exporting parsed logs

[[Output and Formatting#CSV export]]

Once logs are objects, CSV export is direct:

```powershell
GetApacheLogs |
  Export-Csv .\access-parsed.csv -NoTypeInformation -Encoding UTF8
```
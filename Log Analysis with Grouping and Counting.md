---
tags:
  - group-object
  - counting
  - ip-analysis
  - top-talkers
  - summaries
  - noelement
  - sort-object
  - log-metrics
---
## Overview

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) performs log analysis by:

- extracting IP addresses from matching log lines
- counting occurrences per IP
- presenting summaries rather than full raw output

This file documents object-based and text-based approaches.
## Counting IP addresses from matching lines (text-based)

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) approach:

1. search for 404 lines using `Select-String` ([[Searching Text with `Select-String`]])
2. split each matched line on whitespace ([[Filtering and Operators#`-split` Operator]])
3. take the first token as the IP address
4. group and count ([[Objects and the Pipeline#Grouping]])

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
$404logs = Get-Content C:\xampp\apache\logs\access.log | Select-String " 404 "
$ips = $404logs.ForEach({ ( $_ -split "\s+" )[0] })
$ips | Group-Object -NoElement
```

Result objects:

- `Name`  : the IP address
- `Count` : number of 404 occurrences from that IP
## Producing “top N” IPs

```powershell
$ips |
  Group-Object -NoElement |
  Sort-Object Count -Descending |
  Select-Object -First 10 Name, Count
```
## Object-based counting (using parsed logs)

When logs are parsed into objects (Week 4 `GetApacheLogs`), counting can be performed without re-splitting text:

```powershell
GetApacheLogs |
  Where-Object { $_.Response -eq "404" } |
  Group-Object IP -NoElement |
  Sort-Object Count -Descending
```

Benefits:

- avoids duplicate parsing logic
- enables filtering on multiple fields (status, page, method, referer)
## Additional common metrics
### Most-requested pages

```powershell
GetApacheLogs |
  Group-Object Page -NoElement |
  Sort-Object Count -Descending |
  Select-Object -First 20 Name, Count
```
### Status code distribution

```powershell
GetApacheLogs |
  Group-Object Response -NoElement |
  Sort-Object Name
```
### Requests by method (GET/POST)

```powershell
GetApacheLogs |
  Group-Object Method -NoElement |
  Sort-Object Count -Descending
```
## Output shaping

For reporting:

- use `Select-Object Name, Count` to keep summaries compact ([[Objects and the Pipeline#Property access vs projection]])
- export summary objects to CSV:

[[Output and Formatting#CSV export]]

```powershell
GetApacheLogs |
  Where-Object { $_.Response -eq "404" } |
  Group-Object IP -NoElement |
  Sort-Object Count -Descending |
  Export-Csv .\top-404-ips.csv -NoTypeInformation -Encoding UTF8
```
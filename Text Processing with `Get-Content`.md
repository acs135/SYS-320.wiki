---
tags:
  - get-content
  - text-processing
  - logs
  - tail
  - foreach-object
  - file-input
  - wildcards
  - encoding
---
## Overview

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) introduces text-processing workflows for Apache log analysis. The primary file input cmdlet is `Get-Content`, which reads text from files and outputs **strings**.

This file documents:

- how `Get-Content` outputs data (line-by-line)
- efficient patterns for large files (tailing)
- processing pipelines with `ForEach-Object` ([[Patterns, Pitfalls, and Refactors#Refactor replace indexed `for` loops with `foreach` for readability]])
- reading multiple files with wildcards ([[Filtering and Operators#Wildcard matching]])
## `Get-Content` output model

By default, `Get-Content` returns one string per line:

```powershell
$lines = Get-Content C:\xampp\apache\logs\access.log
$lines[0]
```

Implications:

- downstream cmdlets receive one line at a time in pipelines
- line-oriented formats (log files, config files) are natural targets
## Reading the most recent log entries (`-Tail`)

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
Get-Content C:\xampp\apache\logs\access.log -Tail 5
```

Use cases:

- validate the log is being written to
- inspect the most recent HTTP requests
- avoid loading large files when only recent entries are needed
## Reading multiple files with wildcards

[[Filtering and Operators#Wildcard matching]]

Lab pattern:

[Windows Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Windows%20Apache%20Logs.ps1)

```powershell
Get-Content C:\xampp\apache\logs\*.log
```

Notes:

- wildcard expansion occurs before content is read ([[Filtering and Operators#Wildcard matching]])
- output remains a stream of strings (lines) from all matched files
- when paired with `Select-String`, `MatchInfo.Path` indicates the file that contained the match
## Line-by-line processing with `ForEach-Object`

[Week 4 ](https://github.com/acs135/SYS-320/tree/main/week4) parses each access log line:

```powershell
Get-Content C:\xampp\apache\logs\access.log | ForEach-Object {
  $line = $_
  # parse $line
}
```

Key concept:

- `$_` is the current pipeline object (a string line)
## Encoding considerations

Log files are typically ASCII/UTF-8, but encoding can vary by application.

If characters appear corrupted, specify encoding explicitly:

```powershell
Get-Content C:\xampp\apache\logs\access.log -Encoding UTF8
```
## Performance notes

- `Get-Content` without `-Tail` loads all lines; large access logs can be expensive to process repeatedly.
- Prefer `-Tail` for validation tasks.
- Prefer conversion to objects once (parse once), then analyze objects (filter/group/export) without re-reading the file.
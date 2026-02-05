---
tags:
  - where-object
  - filtering
  - comparison-operators
  - logical-operators
  - eq-ne
  - like-ilike
  - match-notmatch
  - regex
  - wildcards
  - null-guard
  - for-loop
  - lt-le-gt-ge
---
## Overview

Filtering is primarily performed with:

- `Where-Object` (filters objects in a pipeline)
- comparison and matching operators (e.g., `-eq`, `-like`, `-match`)
- logical operators (e.g., `-and`, `-or`, `-not`)
## Core operators used in the labs

### Equality

- `-eq` : equal
- `-ne` : not equal

Example:

```powershell
Get-Service | Where-Object { $_.Status -eq "Stopped" }
```
### Wildcard matching

[[Patterns, Pitfalls, and Refactors#Pitfall Wildcard vs regex confusion]]

- `-like` / `-notlike` use wildcards (`*`, `?`)
- `-ilike` is case-insensitive

Example:

```powershell
Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }
```
### Regex matching

[[Patterns, Pitfalls, and Refactors#Pitfall Wildcard vs regex confusion]]

- `-match` / `-notmatch` use regular expressions
- use for patterns more complex than wildcards

Lab example:

[Process Management - 1](https://github.com/acs135/SYS-320/blob/main/week2/Process%20Management%20-%201.ps1)

```powershell
Get-Process | Where-Object { $_.Path -and $_.Path -notmatch "system32" }
```

**Interpretation:** include a process only if it has a `Path` and that path does not match the regex `system32`.
## Logical operators

### `-and`

Combines conditions; both must be true.

```powershell
Where-Object { $_.Path -and $_.Path -notmatch "system32" }
```
### `-or`

Either condition can be true.

```powershell
Where-Object { $_.Status -eq "Stopped" -or $_.Status -eq "Paused" }
```
### Negation

- `-not` negates a boolean
- `!` is an alias for `-not`

```powershell
Where-Object { -not $_.Path }
```
### Comparing numbers stored as strings

In Week 3 functions, `$days` is typed as `[string]`. Date math works because PowerShell converts types, but numeric intent is clearer as `[int]`.

**Improved pattern:**

```powershell
param([int]$Days = 15)
(Get-Date).AddDays(-$Days)
```
## Loop comparison operators used in labs

- `-lt` : less than
- `-le` : less than or equal
- `-gt` : greater than
- `-ge` : greater than or equal

Example:

```powershell
for ($i = 0; $i -lt $items.Count; $i++) { ... }
```
## String splitting and Array Slicing

[Week 4](https://github.com/acs135/SYS-320/tree/main/week4) parses apache log lines using `-split` and and array indexing.

### `-split` Operator

`-split` splits a string into an array using a delimiter or regex pattern.

```powershell
$parts = $line -split " "
```

Notes:

- When the delimiter is a single space, consecutive spaces can produce empty fields
- Where regex is used, whitespace-safe splitting is usually written as `-split "\s+"`. ([[Filtering and Operators#Regex matching]])
### Array Indexing

After splitting, elements are accessed by index:

```powershell
$ip     = $parts[0]
$status = $parts[8]
$size   = $parts[9]
```
### Array Ranges (slice)

[Week 4](https://github.com/acs135/SYS-320/tree/main/week4) reconstructs a multi-token field (User-Agent) by slicing an array range:

[Parsing Apache Logs](https://github.com/acs135/SYS-320/blob/main/week4/Parsing%20Apache%20Logs.ps1)

```powershell
$useragent = ($log[11..($log.Length-1)] -join ' ').Trim('"')
```

Meaning:

- `11..($log.Length-1)` builds a numeric range from index 11 to the final index.
- `-join ' '` merges those tokens back in a single string.
- `.Trim('"')` removes surrounding quote characters.
### Defensive Slicing

Ranges fail when the array is shorter than expected. A defensive pattern checks length:

```powershell
if ($parts.Length -ge 12) {
  $userAgent = ($parts[11..($parts.Length-1)] -join ' ').Trim('"')
}
```
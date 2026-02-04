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

- `-like` / `-notlike` use wildcards (`*`, `?`)
- `-ilike` is case-insensitive

Example:

```powershell
Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }
```
### Regex matching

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
## Common pitfalls and corrected patterns

### Wildcard vs regex confusion

- `-like "*system32*"` matches via wildcard, not regex.
- `-match "system32"` matches via regex.

**Improved pattern when regex is not required:**

```powershell
Where-Object { $_.Path -and $_.Path -notlike "*\system32\*" }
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
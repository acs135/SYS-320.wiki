---
tags:
  - bulk-rename
  - rename-item
  - recusion
  - get-childitem-recurse
  - extension-change
  - replace-operator
  - regex-anchor
  - basename
  - file-operations
  - safety-patterns
  - verification
  - group-object
---
## Overview

[Week 2](https://github.com/acs135/SYS-320/tree/main/week2) scripts demonstrate recursive search and bulk renaming:

- `Get-ChildItem -Recurse` to discover files in subdirectories
- `Rename-Item` with a script block to compute a new name
## Recursively finding files
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
$files = Get-ChildItem -Filter *.csv -Recurse
```

Notes:

- `-Recurse` walks child folders.
- `-Filter` reduces output to only matching file types.
## Renaming extensions
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
$files | Rename-Item -NewName { $_.Name -replace "csv","log" }
```
### Risk: over-broad replacement

[[Patterns, Pitfalls, and Refactors#Pitfall over-broad rename patterns]]

The `-replace` operator is regex-based ([[Filtering and Operators#Regex matching]]) and replaces all matches. The pattern `"csv"` can:

- modify filenames that contain `csv` in the *basename*
- modify non-extension occurrences
- fail to ensure the replacement targets only the extension
### Improved pattern: replace only the final `.csv`

```powershell
$files | Rename-Item -NewName { $_.Name -replace '\.csv$','.log' }
```

Explanation:

- `\.csv$` matches a literal `.csv` at the end of the filename.
- `$` anchors the match to the end of the string.
### Alternative pattern: use `.BaseName`

```powershell
$files | Rename-Item -NewName { $_.BaseName + ".log" }
```

Notes:

- `.BaseName` is the filename without extension.
- This avoids regex entirely.
## Verifying results
### Lab example: list renamed files

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
Get-ChildItem -Filter *.log -Recurse
```
### Inventory check

```powershell
Get-ChildItem -Recurse -File |
  Group-Object Extension |
  Sort-Object Count -Descending
```

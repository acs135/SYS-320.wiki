---
tags:
  - filesystem
  - get-childitem
  - file-enumeration
  - extensions
  - filter-parameter
  - test-path
  - new-item
  - directory-create
  - join-path
  - path-handling
  - export-csv
  - inventory
---
## Overview

[Week 2](https://github.com/acs135/SYS-320/tree/main/week2) scripts demonstrate filesystem automation patterns:

- enumerating files in a directory
- filtering by extension
- creating output directories when missing
- constructing output paths safely
## Enumerating files

### Lab example: `Get-ChildItem` + manual loop

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
$files = Get-ChildItem
for ($j=0; $j -lt $files.Count; $j++){
  if ($files[$j].Extension -ilike ".ps1"){
    Write-Host $files[$j].Name
  }
}
```
### Improved pattern: filter early with `-Filter`

[[Patterns, Pitfalls, and Refactors#Pattern filter early and explicitly]]

```powershell
Get-ChildItem -Filter *.ps1 | Select-Object -ExpandProperty Name
```

Notes:

- `-Filter` is applied by the provider and is generally efficient.
- `Select-Object -ExpandProperty` returns plain strings (file names). ([[Output and Formatting#`Select-Object`]])
## Creating directories conditionally
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
$folderpath = "outfolder"
if (Test-Path -Path $folderpath) {
  Write-Host "Folder Already Exist"
} else {
  New-Item -ItemType Directory -Path $folderpath
}
```
### Improved pattern: `New-Item -Force`

```powershell
New-Item -ItemType Directory -Path "outfolder" -Force | Out-Null
```

Notes:

- `-Force` avoids errors if the folder already exists.
- `Out-Null` suppresses the created directory object when it is not needed.
## Joining paths safely
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
$filePath = Join-Path $folderpath "out.csv"
```

Why it matters:

- `Join-Path` avoids fragile string concatenation.
- It correctly handles separators (e.g., `\`).

[[Patterns, Pitfalls, and Refactors#Pattern use `Join-Path` and `$PSScriptRoot`]]
## Exporting file inventories

A common pattern for exporting a directory inventory is:

```powershell
Get-ChildItem -Path . -File |
  Select-Object Name, Length, LastWriteTime, FullName |
  Export-Csv (Join-Path "outfolder" "inventory.csv") -NoTypeInformation -Encoding UTF8
```
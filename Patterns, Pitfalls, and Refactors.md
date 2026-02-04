---
tags:
  - best-practices
  - pitfalls
  - refactor
  - performance
  - filter-early
  - formatting-traps
  - foreach-vs-for
  - array-plus-equals
  - consistency
  - rename-safety
  - portable-paths
  - try-catch
  - erroraction
---
## Overview

This file records quality patterns and common pitfalls observed in the scripts, along with refactors that preserve lab intent while improving correctness and maintainability.
## Pattern: filter early and explicitly
### Preferred

- `Get-ChildItem -Filter *.ps1`
- `Get-Process -Name C*`

Filtering at the cmdlet boundary is often faster and clearer than piping everything into `Where-Object`.
## Pattern: use `Join-Path` and `$PSScriptRoot`

Portable scripts should avoid hard-coded absolute paths.

Preferred:

```powershell
$out = Join-Path $PSScriptRoot "outfolder\out.csv"
```
## Pitfall: formatting cmdlets in the middle of a pipeline

`Format-Table` should be reserved for final display steps.

Prefer property access for single-value output:

```powershell
(Get-CimInstance ...).DHCPServer
```
## Pitfall: over-broad rename patterns

Lab code:

```powershell
-replace "csv","log"
```

Preferred extension-safe rename:

```powershell
-replace '\.csv$','.log'
```

or:

```powershell
$_.BaseName + ".log"
```
## Refactor: replace indexed `for` loops with `foreach` for readability

Indexed loops are correct but verbose for enumeration tasks.

Equivalent pattern:

```powershell
foreach ($file in Get-ChildItem -Filter *.ps1) {
  $file.Name
}
```
## Refactor: avoid array `+=` in large loops

For small lab datasets, `+=` is acceptable. For larger datasets, prefer streaming output:

```powershell
foreach ($evt in $events) {
  [PSCustomObject]@{ ... }
}
```
## Pattern: defensive property checks

The process filtering example uses a guard:

```powershell
$_.Path -and $_.Path -notmatch ...
```

This avoids null reference failures and is a general best practice when properties may be missing.
## Pattern: error catching
### Try/Catch

The following SID translation can fail in multiple ways. ([[SIDs and Account Translation#Failure modes]])

```powershell
$user = $sid.Translate([System.Security.Principal.NTAccount]).Value
```

A defensive pattern can wrap translation in `try/catch`, preserving identity information even when translation is not possible:

```powershell
try {
  $user = $sid.Translate([System.Security.Principal.NTAccount]).Value
} catch {
  $user = $sid.Value
}
```
### `-ErrorAction`

In the following snippet, if chrome does not exist it will output an error.

```powershell
$chromeexists = [bool](Get-Process -Name chrome -ErrorAction SilentlyContinue)
```

Because this is checking whether it exists or not, we want the code to continue without outputting an error. `-ErrorAction` will suppress this error.
## Pitfall: wildcard vs regex confusion

- `-like "*system32*"` matches via wildcard, not regex.
- `-match "system32"` matches via regex.

**Improved pattern when regex is not required:**

```powershell
Where-Object { $_.Path -and $_.Path -notlike "*\system32\*" }
```
---
tags:
  - psscriptroot
  - dot-sourcing
  - script-structure
  - join-path
  - relative-paths
  - import-functions
  - scope-loading
  - main-runner
  - modular-scripts
  - modules
  - execution-flow
  - portable-scripts
---
## Overview

[Week 3](https://github.com/acs135/SYS-320/tree/main/week3) scripts demonstrate two key structural tools:

- `$PSScriptRoot` for stable “script-relative” paths
- dot-sourcing (`.`) to import function definitions from another `.ps1` file
## `$PSScriptRoot`
### Lab usage

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
cd $PSScriptRoot
```

Meaning:

- `$PSScriptRoot` resolves to the directory that contains the running script.
- Using it prevents scripts from depending on the current working directory.

Recommended pattern for file output:

```powershell
$outPath = Join-Path $PSScriptRoot "output.csv"
```
## Dot-sourcing
### Lab usage

[main](https://github.com/acs135/SYS-320/blob/main/week3/main.ps1)

```powershell
. (Join-Path $PSScriptRoot '.\Functions and Event Logs.ps1')
```

Meaning:

- The leading `.` runs the script in the **current scope**.
- Functions defined in the dot-sourced script become available to the caller.

Without dot-sourcing, calling `GetLoginouts` from `main.ps1` would fail because the function would not exist in scope.
## Alternative: modules

For larger projects, functions can be packaged into a module (`.psm1`) and imported:

```powershell
Import-Module .\MyModule.psm1
```

Dot-sourcing is a common early-stage approach that matches lab-style scripting.
## Execution flow (Week 3)

[week 3](https://github.com/acs135/SYS-320/tree/main/week3)

1. `main.ps1` changes directory to `$PSScriptRoot`.
2. `main.ps1` dot-sources `Functions and Event Logs.ps1`.
3. `main.ps1` calls:
   - `GetLoginouts 15`
   - `GetStartups 25`
   - `GetShutdowns 25`
1. Each function returns an array of `[PSCustomObject]` records.
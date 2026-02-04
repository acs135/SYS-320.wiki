---
tags:
  - functions
  - param-block
  - parameters
  - type-casting
  - defaults
  - function-output
  - pscustomobject
  - arrays
  - streaming-output
  - scope
  - reusability
  - scripting-patterns
---
## Overview

[Week 3](https://github.com/acs135/SYS-320/tree/main/week3) scripts demonstrate:

- authoring reusable functions
- parameterizing behavior (`$days`)
- returning structured results (tables of `[PSCustomObject]`)

Functions are defined in `Functions and Event Logs.ps1` and executed via `main.ps1`.
## Function structure
### Lab example

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
function GetLoginouts {
  param([string]$days)
  ...
  $loginoutsTable
}
```

Core elements:

- `function Name { ... }` declares a function in scope.
- `param(...)` defines parameters available within the function body.
- The final expression (or explicit `return`) becomes the function output.
## Parameter typing and defaults

The lab uses `[string]$days`. Numeric intent is clearer using `[int]`.

Recommended pattern:

```powershell
function GetLoginouts {
  param([int]$Days = 15)
  ...
}
```

Benefits:

- supports default behavior (`15`) without requiring explicit input
- avoids accidental non-numeric values
- makes date arithmetic intent unambiguous
## Function output patterns
### Outputting a table (array of objects)

The lab accumulates output using `+=`:

```powershell
$loginoutsTable = @()
$loginoutsTable += [PSCustomObject]@{ ... }
$loginoutsTable
```

This produces a single array as output, which can then be:

- displayed ([[Output and Formatting]])
- sorted ([[Objects and the Pipeline#Sorting]])
- filtered ([[Filtering and Operators]])
- exported ([[Output and Formatting]])
### Streaming output (alternative pattern)

[[Patterns, Pitfalls, and Refactors#Refactor avoid array `+=` in large loops]]

Instead of building an array, objects can be written as they are created:

```powershell
foreach ($evt in $loginouts) {
  [PSCustomObject]@{ Time = $evt.TimeGenerated; ... }
}
```

PowerShell collects the stream automatically if assigned to a variable:

```powershell
$table = GetLoginouts 15
```
## Scope and visibility

- Functions defined in a script file are not automatically available to other scripts unless imported or dot-sourced. ([[Script Structure, PSScriptRoot, and Dot-Sourcing]])
- `main.ps1` dot-sources the functions file to load the function definitions into the current script scope.
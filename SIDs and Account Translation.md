---
tags:
  - sid
  - securityidentifier
  - ntaccount
  - identity-translation
  - domain-user
  - replacementstrings
  - try-catch
  - failure-modes
  - account-resolution
  - windows-security
  - event-identity
  - correlation
---
## Overview

Windows event logs often represent a user identity as a **SID** (Security Identifier). [Week 3](https://github.com/acs135/SYS-320/tree/main/week3) scripts demonstrate:

- extracting a SID from an event record
- converting the SID into a friendly account name (e.g., `DOMAIN\User`)
## SID extraction pattern (lab)

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
$sid = New-Object System.Security.Principal.SecurityIdentifier (
  $evt.ReplacementStrings[1]
)
```

Notes:

- `ReplacementStrings` is an array of event-specific values.
- Index positions are dependent on the event type/source.
## Translating SID to NT account

Lab pattern:

[Functions and Event Logs](https://github.com/acs135/SYS-320/blob/main/week3/Functions%20and%20Event%20Logs.ps1)

```powershell
$user = $sid.Translate([System.Security.Principal.NTAccount]).Value
```

Meaning:

- `.Translate(...)` converts between identity representations.
- The resulting `.Value` is typically in the form `DOMAIN\Username` or `COMPUTERNAME\Username`. ([[Objects and the Pipeline#Property access vs projection]])
## Failure modes

SID translation can fail when:

- the SID corresponds to an account that no longer exists
- domain connectivity is unavailable (for domain accounts)
- permissions restrict the translation operation

A defensive pattern can wrap translation in `try/catch` ([[Patterns, Pitfalls, and Refactors#Try/Catch]]):

```powershell
try {
  $user = $sid.Translate([System.Security.Principal.NTAccount]).Value
} catch {
  $user = $sid.Value
}
```

This preserves identity information even when translation is not possible.
## When to store SID vs account name
### Store account name when:

- output is intended for human reading
- reports will be reviewed manually
### Store SID when:

- uniqueness is required across renames
- downstream correlation relies on stable identifiers
- domain/offline translation is unreliable

A combined output pattern stores both:

```powershell
[PSCustomObject]@{
  Time = $evt.TimeGenerated
  Sid  = $sid.Value
  User = $user
}
```
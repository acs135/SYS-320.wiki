---
tags:
  - powershell-objects
  - pipeline
  - object-output
  - cmdlets
  - property-access
  - select-object
  - get-member
  - format-list
  - sorting
  - grouping
  - automation-basics
  - object-vs-text
---
## Overview

PowerShell is an **object-oriented shell**. Cmdlets output .NET objects with properties and methods. The pipeline (`|`) passes **objects** between commands, not plain text.

This enables robust filtering, sorting, and transformation without fragile string parsing.
## Key concepts
### Cmdlets return objects

A cmdlet like `Get-NetIPAddress` returns objects such as:

[[Networking]]

- `IPAddress`
- `PrefixLength`
- `InterfaceAlias`
- `AddressFamily`
- `InterfaceIndex`
### The pipeline passes objects

A pipeline like:

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" } |
  Select-Object IPAddress, PrefixLength
```

passes full objects into `Where-Object`, then projects selected properties with `Select-Object`.
### Property access vs projection

- **Property access** returns the property value(s) ([[Output and Formatting#Property access for minimal output]]):

```powershell
(Get-NetIPAddress -AddressFamily IPv4).IPAddress
```

- **Projection** returns objects with chosen properties ([[Output and Formatting#`Select-Object`]]):

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Select-Object IPAddress
```

Projection preserves structure (useful for export and further processing). Property access collapses to raw values (useful for display or simple logic).
## Lab example (Week 2)

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
(Get-NetIPAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).IPAddress
```
### Notes

- `Where-Object` filters *by property* (`InterfaceAlias`). ([[Filtering and Operators]])
- `.IPAddress` returns only the `IPAddress` values from the filtered object(s). ([[Networking]])
## Common operations that rely on objects

### Sorting

```powershell
Get-Service | Sort-Object Name
```
### Grouping

```powershell
Get-Process | Group-Object ProcessName | Sort-Object Count -Descending
```
### Exporting structured data

[[Output and Formatting#CSV export]]

```powershell
Get-Service |
  Select-Object Name, Status, StartType |
  Export-Csv .\services.csv -NoTypeInformation
```
## Inspection techniques
### View all properties

```powershell
Get-Process | Select-Object -First 1 | Format-List *
```
### Discover member names (properties/methods)

```powershell
Get-Process | Select-Object -First 1 | Get-Member
```
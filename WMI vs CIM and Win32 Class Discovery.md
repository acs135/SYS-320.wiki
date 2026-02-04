---
tags:
  - wmi
  - cim
  - get-wmiobject
  - get-ciminstance
  - get-cimclass
  - win32-classes
  - class-discovery
  - wql-filter
  - system-inventory
  - legacy-vs-modern
  - windows-management
  - wsman-vs-dcom
---
## Overview

[Week 2](https://github.com/acs135/SYS-320/tree/main/week2) scripts demonstrate discovering system inventory classes and querying configuration using:

- `Get-WmiObject -List` (legacy WMI)
- `Get-CimInstance` (modern CIM)

## WMI (`Get-WmiObject`)
### Lab example: list Win32 classes starting with `Win32_Net*`

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
Get-WmiObject -List | Where-Object { $_.Name -ilike "Win32_Net*" }
```
### Sorting class names

```powershell
Get-WmiObject -List |
  Where-Object { $_.Name -ilike "Win32_Net*" } |
  Sort-Object
```
### Notes

- `Get-WmiObject` returns metadata objects describing WMI classes.
- `-List` enumerates available classes; it can be slow on some systems.
## CIM (`Get-CimInstance`)
### Lab example: query `Win32_NetworkAdapterConfiguration`

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled = True"
```
### Notes

- CIM cmdlets are generally preferred for new scripts.
- CIM uses WS-Man when remoting; WMI uses DCOM (historically).
## Modern class discovery (`Get-CimClass`)

A CIM-aligned way to list classes is:

```powershell
Get-CimClass -ClassName 'Win32_Net*' | Sort-Object CimClassName
```
## Choosing between WMI and CIM

### Use CIM when:

- querying configuration/state for automation
- designing scripts intended for modern Windows environments
- remoting is expected to be used
### Use WMI when:

- labs or environments standardize on `Get-WmiObject`
- a specific WMI behavior is required
## Practical lab mapping

- Class discovery (`Win32_Net*`) demonstrates *inventory exploration*
- `Win32_NetworkAdapterConfiguration` demonstrates *configuration extraction* (DHCP-related fields)
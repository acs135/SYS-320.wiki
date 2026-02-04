---
tags:
  - networking
  - ipv4
  - nettcpip
  - get-netipaddress
  - prefixlength
  - interfacealias
  - dns
  - get-dnsclientserveraddress
  - dhcp
  - dhcpserver
  - adapter-configuration
  - network-inventory
---
## Overview

[Week 2](https://github.com/acs135/SYS-320/tree/main/week2) scripts demonstrate retrieving local network configuration using:

- `Get-NetIPAddress` (IPv4 addressing)
- `Get-DnsClientServerAddress` (configured DNS servers)
- `Get-CimInstance Win32_NetworkAdapterConfiguration` (DHCP server discovery)
## IPv4 address and prefix length
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
(Get-NetIPAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).IPAddress

(Get-NetIPAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).PrefixLength
```
### Notes

- `-AddressFamily IPv4` filters to IPv4 entries.
- `InterfaceAlias` commonly matches “Ethernet”, “Ethernet 2”, etc.
- `PrefixLength` is the CIDR prefix (e.g., `24` for `255.255.255.0`).
### Improved pattern (single pass)

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" } |
  Select-Object InterfaceAlias, IPAddress, PrefixLength
```
## DNS server addresses
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
(Get-DnsClientServerAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).ServerAddresses
```
### Selecting only the first DNS server

If multiple DNS servers are configured, indexing selects the first entry:

```powershell
$dns = (Get-DnsClientServerAddress -AddressFamily IPv4 |
  Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).ServerAddresses

$dns[0]
```
## DHCP server address (via CIM / Win32)
### Lab example

[Powershell Basic Lab - 1](https://github.com/acs135/SYS-320/blob/main/week2/Powershell%20Basic%20Lab%20-%201.ps1)

```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled = True" |
  Select-Object DHCPServer
```
### “Single value” output (no table formatting)

[[Objects and the Pipeline#Property access vs projection]]

```powershell
(Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled = True").DHCPServer
```
### Notes on filtering ([[Filtering and Operators]])

- The `-Filter` parameter is evaluated by WMI/CIM, not by PowerShell. ([[WMI vs CIM and Win32 Class Discovery]])
- Use WQL syntax inside the filter string (e.g., `DHCPEnabled = True`).
## Troubleshooting notes

- Multiple interfaces may match `Ethernet*`. Select by `InterfaceIndex` or exact alias when necessary.
- VPN and virtual adapters can add additional IPv4 entries.
- Some systems may return `DHCPServer` as blank if the interface is statically configured.
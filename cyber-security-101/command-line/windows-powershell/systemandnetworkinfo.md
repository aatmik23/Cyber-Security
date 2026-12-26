# System and Network Information in PowerShell

## Overview

PowerShell cmdlets show computer information, local users, and network configuration.

## Key Concepts

### `Get-ComputerInfo`

`Get-ComputerInfo` shows detailed information about the computer. In the example, the machine runs Windows Server 2022 Datacenter (Server Core), build 20348.859:

```powershell
PS C:\Users\captain> Get-ComputerInfo

WindowsBuildLabEx                                       : 20348.859.amd64fre.fe_release_svc_prod2.220707-1832
WindowsCurrentVersion                                   : 6.3
WindowsEditionId                                        : ServerDatacenter
WindowsInstallationType                                 : Server Core
WindowsInstallDateFromRegistry                          : 4/23/2024 6:36:29 PM
WindowsProductId                                        : 00454-60000-00001-AA763
WindowsProductName                                      : Windows Server 2022 Datacenter
[...]
```

### `Get-LocalUser`

`Get-LocalUser` lists local user accounts. In the screenshot, Administrator, captain, and p1r4t3 are enabled, while DefaultAccount, Guest, and WDAGUtilityAccount are disabled.

![Get-LocalUser listing local accounts and enabled status](../../assets/Pasted%20image%2020260802021807.png)

*Figure: `Get-LocalUser` lists local accounts, showing which ones are enabled.*

### Network Information

`Get-NetIPConfiguration` provides detailed information about the network interfaces on the system, including IP addresses, DNS servers, and gateway configurations.

`Get-NetIPAddress` shows details for all IP addresses configured on the system, including those that are not currently active. In the screenshot, it shows an IPv6 link-local address on the Ethernet interface, with prefix length 64 and address state Preferred.

![Get-NetIPAddress showing IPv6 address details](../../assets/Pasted%20image%2020260802022028.png)

*Figure: `Get-NetIPAddress` shows address details such as interface, prefix length, and address state.*

## Practical Steps / Commands

```powershell
Get-ComputerInfo
Get-LocalUser
Get-NetIPConfiguration
Get-NetIPAddress
```

## Key Takeaways

- `Get-ComputerInfo` describes the Windows installation in detail.
- `Get-LocalUser` shows local accounts and whether they are enabled.
- `Get-NetIPConfiguration` and `Get-NetIPAddress` show interface and IP address details.

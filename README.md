# Windows Server Domain Controller (Active Directory) Setup

A step-by-step guide to building the **first domain controller in a new forest**. It applies to Windows Server 2019, 2022 and 2025.

## Contents

1. [Lab values](#1-lab-values)
2. [Prerequisites](#2-prerequisites)
3. [Prepare the server](#3-prepare-the-server)
4. [Install AD DS](#4-install-ad-ds)
5. [Promote to domain controller](#5-promote-to-domain-controller)
6. [Verify the installation](#6-verify-the-installation)
7. [Configure DNS and time](#7-configure-dns-and-time)
8. [Create OUs, users and groups](#8-create-ous-users-and-groups)
9. [Apply security basics](#9-apply-security-basics)
10. [Join a client to the domain](#10-join-a-client-to-the-domain)
11. [Back up the domain controller](#11-back-up-the-domain-controller)
12. [Troubleshooting](#12-troubleshooting)

## 1. Lab values

Replace these example values with your own. Run all commands in **PowerShell as Administrator**.

| Setting         | Example            |
|-----------------|--------------------|
| Server name     | `DC01`             |
| Domain (FQDN)   | `corp.example.com` |
| NetBIOS name    | `CORP`             |
| IP address      | `192.168.10.10/24` |
| Default gateway | `192.168.10.1`     |

> **Naming:** use a subdomain of a domain you own. Avoid `.local`, which conflicts with multicast DNS.

## 2. Prerequisites

- Windows Server (Standard or Datacenter), fully patched
- At least 2 vCPUs, 4 GB RAM and 60 GB disk (suggested for a lab)
- Local Administrator access
- A static IP address outside your DHCP range

## 3. Prepare the server

Rename the server. It will restart.

```powershell
Rename-Computer -NewName "DC01" -Restart
```

Find your network adapter name, then set a static IP. Point DNS at the server itself.

```powershell
Get-NetAdapter

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.10 `
    -PrefixLength 24 -DefaultGateway 192.168.10.1

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
```

Internet name resolution will not work again until the DNS role is installed (step 5).

## 4. Install AD DS

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

**GUI alternative:** Server Manager → *Manage* → *Add Roles and Features* → *Active Directory Domain Services*.

## 5. Promote to domain controller

This creates the forest and installs DNS. You will be prompted for a **Directory Services Restore Mode (DSRM)** password. Store it in a password manager.

```powershell
Install-ADDSForest `
    -DomainName "corp.example.com" `
    -DomainNetbiosName "CORP" `
    -InstallDns `
    -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password")
```

Confirm the prompt. The server restarts automatically. Sign in as `CORP\Administrator`.

A DNS delegation warning is expected in an isolated lab.

**GUI alternative:** click the notification flag in Server Manager → *Promote this server to a domain controller* → *Add a new forest*.

## 6. Verify the installation

```powershell
Get-ADDomain
Get-ADForest
Get-Service NTDS, DNS, Netlogon, KDC
Get-SmbShare SYSVOL, NETLOGON
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.example.com
dcdiag /v
```

The services should be running, both shares should exist and the SRV record should resolve to `DC01`.

## 7. Configure DNS and time

Add forwarders for external names and create a reverse lookup zone:

```powershell
Add-DnsServerForwarder -IPAddress 1.1.1.1, 9.9.9.9
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Forest
ipconfig /registerdns
```

Kerberos depends on accurate time (the default tolerance is 5 minutes). Sync the first DC, which holds the PDC emulator role, to an external source:

```powershell
w32tm /config /manualpeerlist:"0.pool.ntp.org,0x8 1.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
Restart-Service w32time
w32tm /resync
w32tm /query /status
```

On a virtual machine, also disable the hypervisor's time synchronization for this DC.

## 8. Create OUs, users and groups

```powershell
$base = "DC=corp,DC=example,DC=com"
New-ADOrganizationalUnit -Name "Corp" -Path $base

"Users", "Groups", "Workstations", "Servers" | ForEach-Object {
    New-ADOrganizationalUnit -Name $_ -Path "OU=Corp,$base"
}

New-ADGroup -Name "IT-Staff" -GroupScope Global -GroupCategory Security `
    -Path "OU=Groups,OU=Corp,$base"

New-ADUser -Name "Jane Doe" -SamAccountName "jdoe" `
    -UserPrincipalName "jdoe@corp.example.com" `
    -Path "OU=Users,OU=Corp,$base" `
    -AccountPassword (Read-Host -AsSecureString "Initial password") `
    -ChangePasswordAtLogon $true -Enabled $true

Add-ADGroupMember -Identity "IT-Staff" -Members "jdoe"
```

## 9. Apply security basics

Set the domain password and lockout policy:

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "corp.example.com" `
    -MinPasswordLength 14 -ComplexityEnabled $true `
    -LockoutThreshold 10 -LockoutDuration 00:15:00 `
    -LockoutObservationWindow 00:15:00
```

Enable the AD Recycle Bin (this cannot be undone):

```powershell
Enable-ADOptionalFeature "Recycle Bin Feature" `
    -Scope ForestOrConfigurationSet -Target "corp.example.com"
```

Create a Group Policy that locks idle workstations after 15 minutes:

```powershell
New-GPO -Name "Workstation Screen Lock" |
    New-GPLink -Target "OU=Workstations,OU=Corp,DC=corp,DC=example,DC=com"

Set-GPRegistryValue -Name "Workstation Screen Lock" `
    -Key "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    -ValueName "InactivityTimeoutSecs" -Type DWord -Value 900
```

Also recommended:

- Use separate accounts for daily work and administration.
- Keep Domain Admins membership to a minimum.
- Do not browse the web or install unrelated roles on a DC.
- Deploy a **second domain controller** in production.

## 10. Join a client to the domain

On a Windows Pro, Enterprise or Education client, set DNS to the DC and join:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10

Add-Computer -DomainName "corp.example.com" `
    -OUPath "OU=Workstations,OU=Corp,DC=corp,DC=example,DC=com" `
    -Credential "CORP\Administrator" -Restart
```

After signing in with a domain account, check applied policies with `gpresult /r` (run elevated to see computer policies).

## 11. Back up the domain controller

Back up the system state to a separate volume (here `E:`):

```powershell
Install-WindowsFeature Windows-Server-Backup
wbadmin start systemstatebackup -backupTarget:E: -quiet
```

Schedule this regularly and test restores in an isolated environment.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| Client cannot find the domain | Client DNS must point to the DC, not the router or a public resolver |
| Sign-in fails with a time error | Compare clocks and run `w32tm /query /status` |
| SYSVOL or NETLOGON missing | Review the *DFS Replication* and *Directory Service* event logs |
| External names do not resolve | Run `Get-DnsServerForwarder` and check outbound port 53 |
| Group Policy not applying | Run `gpupdate /force`, then `gpresult /h report.html` |

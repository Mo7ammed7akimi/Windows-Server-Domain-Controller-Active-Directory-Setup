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
11. [Configure a backup (additional) domain controller](#11-configure-a-backup-additional-domain-controller)
12. [Add the DHCP Server role](#12-add-the-dhcp-server-role)
13. [Back up the domain controller](#13-back-up-the-domain-controller)
14. [Troubleshooting](#14-troubleshooting)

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

### GUI alternative

1. **Rename:** Server Manager → *Local Server* → click the computer name → *Change* → enter `DC01` → restart.
2. **Static IP:** *Local Server* → click the *Ethernet* link → right-click the adapter → *Properties* → *Internet Protocol Version 4* → *Properties*.
3. Enter IP `192.168.10.10`, mask `255.255.255.0`, gateway `192.168.10.1` and preferred DNS `192.168.10.10`.

## 4. Install AD DS

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### GUI alternative

1. Server Manager → *Manage* → *Add Roles and Features*.
2. Choose *Role-based or feature-based installation* and select the server.
3. Check *Active Directory Domain Services* → *Add Features*.
4. Click *Next* through the remaining pages, then *Install*.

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

### GUI alternative

1. In Server Manager, click the notification flag → *Promote this server to a domain controller*.
2. Select *Add a new forest* and enter `corp.example.com`.
3. Keep *DNS server* and *Global Catalog* checked, then set the DSRM password.
4. Confirm the NetBIOS name `CORP` and keep the default database, log and SYSVOL paths.
5. Review the prerequisite check → *Install*. The server restarts automatically.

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

### GUI alternative

1. Server Manager → *Tools* → *Active Directory Users and Computers*: confirm `DC01` is in the *Domain Controllers* OU.
2. *Tools* → *DNS*: confirm the `corp.example.com` and `_msdcs.corp.example.com` zones exist.
3. *Tools* → *Services*: confirm the AD DS, DNS, Netlogon and Kerberos KDC services are running.
4. Open `\\DC01` in File Explorer: confirm `SYSVOL` and `NETLOGON` are listed.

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

### GUI alternative (DNS)

1. **Forwarders:** *Tools* → *DNS* → right-click `DC01` → *Properties* → *Forwarders* → *Edit* → add `1.1.1.1` and `9.9.9.9`.
2. **Reverse zone:** right-click *Reverse Lookup Zones* → *New Zone* → *Primary zone*, stored in AD → replicate to all DNS servers in the forest.
3. Choose *IPv4*, enter network ID `192.168.10` and allow only secure dynamic updates.

Use the commands above for time configuration.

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

### GUI alternative

1. *Tools* → *Active Directory Users and Computers*.
2. Right-click the domain → *New* → *Organizational Unit* → `Corp`. Inside it, create `Users`, `Groups`, `Workstations` and `Servers`.
3. Right-click `Groups` → *New* → *Group* → `IT-Staff` (Global, Security).
4. Right-click `Users` → *New* → *User* → `jdoe`, and require a password change at next logon.
5. Double-click `IT-Staff` → *Members* → *Add* → `jdoe`.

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

### GUI alternative

1. **Password policy:** *Tools* → *Group Policy Management* → right-click *Default Domain Policy* → *Edit* → *Computer Configuration* → *Policies* → *Windows Settings* → *Security Settings* → *Account Policies*. Enter the values used above.
2. **Recycle Bin:** *Tools* → *Active Directory Administrative Center* → select the domain → *Enable Recycle Bin* in the *Tasks* pane.
3. **Screen lock:** in Group Policy Management, right-click the `Workstations` OU → *Create a GPO in this domain, and Link it here*.
4. Edit the GPO → *Computer Configuration* → *Policies* → *Windows Settings* → *Security Settings* → *Local Policies* → *Security Options* → set *Interactive logon: Machine inactivity limit* to `900` seconds.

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

### GUI alternative

1. Set the client's preferred DNS server to `192.168.10.10` in the adapter's IPv4 properties.
2. Run `sysdm.cpl` → *Computer Name* → *Change* → *Domain* → `corp.example.com`.
3. Enter domain credentials and restart.
4. In *Active Directory Users and Computers*, move the computer from *Computers* to the `Workstations` OU.

## 11. Configure a backup (additional) domain controller

Active Directory no longer uses the NT-era "Backup Domain Controller" (BDC) model. You add an **additional domain controller**: it is writable and replicates with `DC01` in both directions, providing redundancy.

Example values: name `DC02`, IP `192.168.10.11`.

### 11.1 Prepare DC02

```powershell
Rename-Computer -NewName "DC02" -Restart
```

After the restart, set the IP and point DNS at `DC01`:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.11 `
    -PrefixLength 24 -DefaultGateway 192.168.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
Resolve-DnsName corp.example.com
```

**GUI:** follow the steps in section 3 with name `DC02`, IP `192.168.10.11` and DNS `192.168.10.10`.

### 11.2 Install the role and promote

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSDomainController `
    -DomainName "corp.example.com" `
    -InstallDns `
    -Credential (Get-Credential "CORP\Administrator") `
    -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password")
```

**GUI:**

1. Install the AD DS role as in section 4.
2. Click the notification flag → *Promote this server to a domain controller*.
3. Select *Add a domain controller to an existing domain*, enter `corp.example.com` and supply domain admin credentials.
4. Keep *DNS server* and *Global Catalog* checked, leave *Read only domain controller* unchecked and set the DSRM password.
5. Under *Replicate from*, choose `DC01`, keep the default paths, then *Install*.

### 11.3 Update DNS settings

Each DC should use its partner first and itself second.

```powershell
# On DC01
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.11,127.0.0.1

# On DC02
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10,127.0.0.1
Add-DnsServerForwarder -IPAddress 1.1.1.1, 9.9.9.9
```

**GUI:** edit the preferred and alternate DNS servers in each adapter's IPv4 properties, then add forwarders on `DC02` as in section 7.

Also give clients **both** DNS servers (`192.168.10.10` and `192.168.10.11`), usually through DHCP option 006 (see section 12).

### 11.4 Verify replication

```powershell
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, IsGlobalCatalog
repadmin /replsummary
repadmin /showrepl
dcdiag /s:DC02
netdom query fsmo
```

Replication should show no failures. FSMO roles stay on `DC01` unless you move them.

**GUI:** in *Active Directory Users and Computers*, confirm both servers are in *Domain Controllers*. In *Active Directory Sites and Services*, expand a server's *NTDS Settings* to view its replication connections.

## 12. Add the DHCP Server role

This installs DHCP on `DC01`, with optional failover to `DC02`.

> **Warning:** disable any other DHCP server on the subnet (such as the router's) before activating the scope.

### 12.1 Install and authorize

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerSecurityGroup
Restart-Service DHCPServer
Add-DhcpServerInDC -DnsName "DC01.corp.example.com" -IPAddress 192.168.10.10

# Clear the Server Manager "configuration required" flag
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ServerManager\Roles\12" -Name ConfigurationState -Value 2
```

**GUI:**

1. Server Manager → *Manage* → *Add Roles and Features* → check *DHCP Server* → *Install*.
2. Click the notification flag → *Complete DHCP configuration*.
3. Authorize with a domain (Enterprise Admin) account → *Commit*.

### 12.2 Create the scope

```powershell
Add-DhcpServerv4Scope -Name "LAN" -StartRange 192.168.10.100 `
    -EndRange 192.168.10.200 -SubnetMask 255.255.255.0 -State Active

Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -Router 192.168.10.1 `
    -DnsServer 192.168.10.10, 192.168.10.11 -DnsDomain "corp.example.com"
```

If you skipped section 11, list only `192.168.10.10` as the DNS server.

**GUI:**

1. *Tools* → *DHCP* → expand `DC01` → right-click *IPv4* → *New Scope*.
2. Name it `LAN`, with range `192.168.10.100` to `192.168.10.200` and mask `255.255.255.0`.
3. Accept or adjust the lease duration, then choose to configure options now.
4. Set the router to `192.168.10.1`, the domain to `corp.example.com` and the DNS servers to both DCs.
5. Activate the scope.

### 12.3 Secure DNS dynamic updates

When DHCP runs on a DC, use a dedicated, unprivileged account for DNS registrations.

```powershell
New-ADUser -Name "svc-dhcpdns" -Path "OU=Users,OU=Corp,DC=corp,DC=example,DC=com" `
    -AccountPassword (Read-Host -AsSecureString "Password") `
    -PasswordNeverExpires $true -Enabled $true

Set-DhcpServerDnsCredential -Credential (Get-Credential "CORP\svc-dhcpdns")
```

**GUI:** create the user in *Active Directory Users and Computers*. Then in *DHCP*, right-click *IPv4* → *Properties* → *Advanced* → *Credentials*.

### 12.4 Configure failover (optional)

On `DC02`, install and authorize DHCP:

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerSecurityGroup
Restart-Service DHCPServer
Add-DhcpServerInDC -DnsName "DC02.corp.example.com" -IPAddress 192.168.10.11
Set-DhcpServerDnsCredential -Credential (Get-Credential "CORP\svc-dhcpdns")
```

Then run this on `DC01`:

```powershell
Add-DhcpServerv4Failover -Name "DC01-DC02" -PartnerServer "DC02.corp.example.com" `
    -ScopeId 192.168.10.0 -LoadBalancePercent 50 `
    -SharedSecret (Read-Host "Shared secret")
```

**GUI:** install the role on `DC02` as above. On `DC01`, in *DHCP*, right-click the scope → *Configure Failover* and follow the wizard.

Later scope changes are not copied automatically. Run `Invoke-DhcpServerv4FailoverReplication` on the server where you made the change.

### 12.5 Verify

On a client, switch to automatic addressing and renew the lease:

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
ipconfig /renew
ipconfig /all
```

On `DC01`:

```powershell
Get-DhcpServerInDC
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
```

**GUI:** set the client's IPv4 properties to obtain addresses automatically. In *DHCP*, check *Address Leases* under the scope.

## 13. Back up the domain controller

Back up the system state to a separate volume (here `E:`):

```powershell
Install-WindowsFeature Windows-Server-Backup
wbadmin start systemstatebackup -backupTarget:E: -quiet
```

Schedule this regularly and test restores in an isolated environment.

### GUI alternative

1. Install the *Windows Server Backup* feature through *Add Roles and Features*.
2. *Tools* → *Windows Server Backup* → *Backup Once* → *Different options* → *Custom*.
3. *Add Items* → *System state* → choose *Local drives* and `E:` → *Backup*.

A second DC is not a substitute for backups, because deletions and corruption can replicate.

## 14. Troubleshooting

| Symptom | Check |
|---|---|
| Client cannot find the domain | Client DNS must point to the DC, not the router or a public resolver |
| Sign-in fails with a time error | Compare clocks and run `w32tm /query /status` |
| SYSVOL or NETLOGON missing | Review the *DFS Replication* and *Directory Service* event logs |
| External names do not resolve | Run `Get-DnsServerForwarder` and check outbound port 53 |
| Group Policy not applying | Run `gpupdate /force`, then `gpresult /h report.html` |

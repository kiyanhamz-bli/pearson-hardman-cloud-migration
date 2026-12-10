# Hyper-V lab — step-by-step notes

This page records the actual lab configuration and the next practical actions. Update the status only after running and validating each step.

## Step 1 — Create the Windows Server VM

- Hypervisor: Hyper-V on Windows 11 Pro.
- VM name: `DC01`.
- Install Windows Server and configure the administrator account.
- Connect the VM to the lab's virtual network.

**Status:** completed.

## Step 2 — Configure the network

Configure a static IPv4 address on the server:

| Setting | Value |
|---|---|
| Server | `DC01` |
| IPv4 address | `10.10.10.10` |
| DNS server | `10.10.10.10` (after DNS is installed) |

**Status:** completed.

## Step 3 — Install Active Directory and DNS

1. Open Server Manager.
2. Add the **Active Directory Domain Services** and **DNS Server** roles.
3. Promote DC01 to a new forest/domain named `cabinet.local`.
4. Complete the wizard and restart the server.
5. Confirm that the AD DS and DNS services are running.

**Status:** completed.

## Step 4 — Validate the domain and DNS

Run these commands on DC01:

```powershell
ipconfig /all
nslookup cabinet.local
nslookup DC01.cabinet.local
```

Expected result: DNS resolves the domain/DC name to the lab domain controller address (`10.10.10.10`).

**Status:** tested successfully.

## Step 5 — Create users and security groups

The following is the planned directory structure. It is not marked as deployed until the objects have been created and checked in Active Directory.

### Organizational units

- `OU=Direction`
- `OU=Avocats`
- `OU=Groupes`

### Users

| Display name | SamAccountName | OU | Group |
|---|---|---|---|
| Jessica Pearson | `jpearson` | Direction | `GG_Direction` |
| Harvey Specter | `hspecter` | Avocats | `GG_Avocats` |
| Louis Litt | `llitt` | Avocats | `GG_Avocats` |
| Mike Ross | `mross` | Avocats | `GG_Avocats` |

### Security groups

| Group | Purpose |
|---|---|
| `GG_Direction` | Access rights for the firm's director |
| `GG_Avocats` | Shared access rights for lawyers |

Use security groups to assign permissions to resources. Avoid assigning file-share permissions individually to each user.

### PowerShell example

Run on DC01 in an elevated PowerShell session after confirming the domain is available. Replace the example passwords locally; never commit real passwords.

```powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "Direction" -Path "DC=cabinet,DC=local"
New-ADOrganizationalUnit -Name "Avocats" -Path "DC=cabinet,DC=local"
New-ADOrganizationalUnit -Name "Groupes" -Path "DC=cabinet,DC=local"

New-ADGroup -Name "GG_Direction" -SamAccountName "GG_Direction" `
  -GroupScope Global -GroupCategory Security `
  -Path "OU=Groupes,DC=cabinet,DC=local"

New-ADGroup -Name "GG_Avocats" -SamAccountName "GG_Avocats" `
  -GroupScope Global -GroupCategory Security `
  -Path "OU=Groupes,DC=cabinet,DC=local"

# Create user accounts with passwords entered interactively.
$users = @(
  @{Name="Jessica Pearson"; Sam="jpearson"; OU="Direction"; Group="GG_Direction"},
  @{Name="Harvey Specter"; Sam="hspecter"; OU="Avocats"; Group="GG_Avocats"},
  @{Name="Louis Litt"; Sam="llitt"; OU="Avocats"; Group="GG_Avocats"},
  @{Name="Mike Ross"; Sam="mross"; OU="Avocats"; Group="GG_Avocats"}
)

foreach ($u in $users) {
  $password = Read-Host "Password for $($u.Sam)" -AsSecureString
  $path = "OU=$($u.OU),DC=cabinet,DC=local"

  New-ADUser -Name $u.Name -DisplayName $u.Name `
    -SamAccountName $u.Sam -UserPrincipalName "$($u.Sam)@cabinet.local" `
    -Path $path -AccountPassword $password -Enabled $true

  Add-ADGroupMember -Identity $u.Group -Members $u.Sam
}
```

### Verify the objects

```powershell
Get-ADGroupMember GG_Direction
Get-ADGroupMember GG_Avocats
Get-ADUser -Filter * -SearchBase "DC=cabinet,DC=local" |
  Select-Object Name, SamAccountName, Enabled
```

**Status:** planned — execute and verify before changing this status to completed.

## Next lab steps

1. Build the file server and join it to `cabinet.local`.
2. Create shared folders and grant access through `GG_Direction` and `GG_Avocats`.
3. Build the Linux application server.
4. Install MySQL and test application/database connectivity.
5. Add a backup approach and test a restore.
6. Use the resulting inventory to design the Azure migration.

## Important

- Do not use real company/client information.
- Do not commit passwords, password hashes, keys or exported credentials.
- `cabinet.local` is the chosen isolated lab domain, not a production naming recommendation.

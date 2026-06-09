# 🖥️ Active Directory Home Lab — Windows Server 2022 + Microsoft Entra ID

> A fully functional enterprise-grade Active Directory environment built from scratch using VMware Workstation, Windows Server 2022, and Microsoft Entra ID (Azure AD). Built as part of self-directed IT fundamentals training.

---

## 🏗️ Lab Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    VMware Workstation                    │
│                                                         │
│  ┌─────────────────────┐    ┌────────────────────────┐  │
│  │  Windows Server 2022 │    │  Windows 10 Enterprise │  │
│  │  Domain Controller   │    │  Client (KobinaPC)     │  │
│  │  IP: 192.168.227.10  │◄──►│  IP: 192.168.227.50   │  │
│  │  Samuel.local        │    │  Joined: Samuel.local  │  │
│  └─────────┬───────────┘    └────────────────────────┘  │
│            │ NAT (VMnet8) — 192.168.227.0/24             │
└────────────┼────────────────────────────────────────────┘
             │
             ▼
    ☁️ Microsoft Entra ID
    brownsamuel08gmail.onmicrosoft.com
    (Synced via Entra Connect Sync)
```

---

## ✅ What's Built

| Component | Details | Status |
|---|---|---|
| Active Directory DS | Samuel.local domain | ✅ Complete |
| DNS Server | Internal + forwarder to 8.8.8.8 | ✅ Complete |
| DHCP Server | Scope 192.168.227.100–200 | ✅ Complete |
| File Server | 4 regional SMB shares | ✅ Complete |
| SMB Permissions | Regional security groups | ✅ Complete |
| Group Policy | 8 GPOs — wallpaper, password, screen lock, drive mapping | ✅ Complete |
| OU Structure | 4 regions / 10 countries / 10 cities | ✅ Complete |
| Security Groups | 4 regional groups | ✅ Complete |
| Domain Users | 10 users across all regions | ✅ Complete |
| Windows 10 Client | Domain-joined, GPO verified | ✅ Complete |
| Entra Connect Sync | On-prem users synced to cloud | ✅ Complete |
| Hybrid Identity | On-prem AD + Azure AD connected | ✅ Complete |
| MFA / Security Defaults | Enabled for all cloud users | ✅ Complete |

---

## 📁 Active Directory Structure

```
Samuel.local
├── AFRICA
│   ├── Ghana
│   │   └── Accra        ← ksammy, daveace
│   └── Nigeria
│       └── Lagos
├── AMERICAS
│   ├── USA
│   │   └── Washington D.C.
│   ├── Canada
│   │   └── Ottawa
│   ├── Brazil
│   │   └── Brasilia
│   └── Colombia
│       └── Bogota
├── ASIA
│   ├── Japan
│   │   └── Kyoto
│   └── China
│       └── Beijing
└── EU
    ├── Austria
    │   └── Vienna
    └── Germany
        └── Berlin
```

---

## 🔐 Security Groups & Users

| Group | Members | Share Access |
|---|---|---|
| Africa-Users | ksammy, daveace | \\\\SERVER\\Africa |
| EU-Users | hanikelsimone, thomasmuller | \\\\SERVER\\EU |
| Americas-Users | donaldtrump, sjohnson, thiagosilva, pabloescobar | \\\\SERVER\\America |
| Asia-Users | ytanaka, xiping | \\\\SERVER\\Asia |

---

## 🗂️ Group Policy Objects

| GPO | Linked To | Setting |
|---|---|---|
| Africa-Policy | AFRICA OU | Desktop wallpaper via UNC path |
| EU-Policy | EU OU | Password policy: 10 char min, 60 day expiry, complexity ON |
| Americas-Policy | AMERICAS OU | Screen lock: 300 sec timeout |
| Asia-Policy | ASIA OU | Regional desktop configuration |
| Drive-Mapping Africa | AFRICA OU | Logon script → maps G: to \\\\SERVER\\Africa |
| EU logon drive | EU OU | Logon script → maps G: to \\\\SERVER\\EU |
| Logon America drive | AMERICAS OU | Logon script → maps G: to \\\\SERVER\\America |
| Asia Logon drive | ASIA OU | Logon script → maps G: to \\\\SERVER\\Asia |

---

## 🌐 Network Configuration

| Setting | Value |
|---|---|
| Subnet | 192.168.227.0/24 |
| Domain Controller | 192.168.227.10 (static) |
| Windows 10 Client | 192.168.227.50 (static) |
| Gateway | 192.168.227.2 |
| DHCP Range | 192.168.227.100 – 192.168.227.200 |
| DNS (DC) | Points to itself (192.168.227.10) |
| DNS Forwarder | 8.8.8.8 (Google) |

---

## ☁️ Hybrid Identity (Entra Connect Sync)

- **Sync Direction:** On-premise → Cloud (one-way)
- **Sync Type:** Delta sync every 30 minutes
- **Tenant:** brownsamuel08gmail.onmicrosoft.com
- **Users Synced:** 7 on-premise users
- **MFA:** Security Defaults enabled — all users required to register

```powershell
# Force immediate sync
Start-ADSyncSyncCycle -PolicyType Delta

# Full sync
Start-ADSyncSyncCycle -PolicyType Initial
```

---

## 🔧 Key PowerShell Commands

### Active Directory
```powershell
# Create OU
New-ADOrganizationalUnit -Name "Ghana" -Path "OU=AFRICA,DC=Samuel,DC=local"

# Create user
New-ADUser -Name "Kobina Sammy" -SamAccountName "ksammy" `
  -UserPrincipalName "ksammy@Samuel.local" `
  -Path "OU=Accra,OU=Ghana,OU=AFRICA,DC=Samuel,DC=local" `
  -AccountPassword (ConvertTo-SecureString "Password" -AsPlainText -Force) `
  -Enabled $true

# Add user to group
Add-ADGroupMember -Identity "Africa-Users" -Members "ksammy"
```

### DHCP
```powershell
# Create scope
Add-DhcpServerv4Scope -Name "Samuel-LAN" -StartRange 192.168.227.100 `
  -EndRange 192.168.227.200 -SubnetMask 255.255.255.0 -State Active

# Set options
Set-DhcpServerv4OptionValue -ScopeId 192.168.227.0 `
  -Router 192.168.227.2 -DnsServer 192.168.227.10 -DnsDomain Samuel.local
```

### File Shares
```powershell
# Create and share
New-SmbShare -Name "Africa" -Path "C:\Company Shares\Africa" -FullAccess "Everyone"

# Set regional permissions
Grant-SmbShareAccess -Name "Africa" -AccountName "SAMUEL\Africa-Users" -AccessRight Change -Force
Revoke-SmbShareAccess -Name "Africa" -AccountName "Everyone" -Force
```

### Group Policy
```powershell
# Force update
gpupdate /force

# Check applied GPOs
gpresult /r

# Generate HTML report
gpresult /h C:\GPOReport.html
```

---

## 🛠️ Troubleshooting Reference

| Issue | Cause | Fix |
|---|---|---|
| Domain join failing | DNS not pointing to DC | Set DNS to 192.168.227.10 first |
| IP conflict on client | Client same IP as DC | Set client to 192.168.227.50 |
| DNS not sticking | DHCP overriding manual DNS | Use `-InterfaceIndex` + `Clear-DnsClientCache` |
| GPO drive not mapping | Local path in GPO script | Use Browse in GPO → sets correct UNC path |
| SMB access denied | Wrong permissions | Grant regional group, Revoke Everyone |
| Wallpaper GPO black screen | Local path not accessible | Use UNC: \\\\192.168.227.10\\General\\image.jpg |
| AADSTS700024 | DC clock drift | `w32tm /resync /force` + `Set-Date` |

---

## 📋 Sessions

| Session | Date | Focus |
|---|---|---|
| Session 1 | 28 May 2026 | DC setup, AD structure, DHCP, DNS, File Server, GPOs, Windows 11 client |
| Session 2 | 30 May 2026 | Entra Connect Sync, MFA, wallpaper GPO fix |
| Session 3 | 8 June 2026 | Windows 10 client, drive mapping GPOs, SMB hardening, DNS forwarder |

---

## 📚 Skills Demonstrated

- Windows Server 2022 administration
- Active Directory Users & Computers (ADUC)
- Group Policy Management (GPMC)
- DHCP & DNS server configuration
- SMB file sharing & NTFS permissions
- PowerShell automation & scripting
- VMware Workstation virtualisation
- Microsoft Entra ID (Azure AD) hybrid identity
- Entra Connect Sync configuration
- Network troubleshooting (IP, DNS, domain join)

---

## 🎯 Certifications in Progress

- Google Technical Support Fundamentals ✅ (May 2026)
- Microsoft 365 Security Foundations ✅
- CompTIA A+ (in progress)
- AZ-900 Azure Fundamentals (planned)
- AZ-104 Azure Administrator (planned)

---

*Built as part of self-directed IT support fundamentals training | MSc Student, University of Vienna*

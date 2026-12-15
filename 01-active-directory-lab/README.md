# 01 · Active Directory Lab

> **Status: in progress.** Phase 1 done, Phase 2 underway.

A small company's Windows environment, rebuilt from scratch in my homelab. On-prem Active Directory first, then cloud management with Microsoft Entra ID and Intune.

## Why I built it

At work I support a Mac-heavy environment managed with JAMF and JumpCloud. Most job postings I'm aiming for also ask for Active Directory, Group Policy and Intune, so I built my own domain to learn them hands-on, by doing every step myself.

## Architecture

```
               Internet
                  │
          UniFi Dream Router 7
                  │
      ┌───────────┴──────────────┐
  Homelab VLAN              ADLAB VLAN (isolated)
                                 │
                         Proxmox host (VLAN-aware bridge)
                          ├── dc01      Windows Server 2025 · AD DS, DNS, DHCP
                          ├── win11-01  Windows 11 Enterprise · domain-joined
                          └── win11-02  Windows 11 Enterprise · Autopilot (planned)
```

**Design choices**
- **Dedicated VLAN** with the router's DHCP turned off, so the domain controller owns DNS and DHCP, the way it would in a real office, without conflicting with the rest of my network.
- **Domain is a subdomain of a domain I own** (not `.local`), which is Microsoft's recommended practice and avoids DNS clashes.
- **Named admin account** instead of the built-in Administrator, so actions are traceable to a person.
- **Snapshots** before and after risky steps like the DC promotion, so I can roll back in seconds.

## What I've done so far

### Phase 1: Foundation ✅
- Created an isolated VLAN on UniFi and made the Proxmox bridge VLAN-aware
- Built a Windows Server 2025 VM (UEFI, vTPM, VirtIO drivers) with a static IP
- Installed **AD DS** and promoted the server to the first domain controller of a new forest, with AD-integrated **DNS** and a forwarder for internet names
- Verified name resolution and internet access

### Phase 2: On-prem AD (in progress)
- Designed an **OU structure** (`Users`, `Groups`, `Workstations`) so Group Policy can target them
- Created test users, a **Marketing** security group and a separate admin account
- Installed and authorized **DHCP** on the DC with a scope that hands out the DC as DNS
- Built a Windows 11 Enterprise client, which pulled a lease from the DC, **joined the domain**, and logged in as a domain user
- First **GPO** (login banner) linked to the Workstations OU: in progress

## Still to do
- **Phase 2:** file share + GPO drive mapping for Marketing, password/lockout policy, DHCP Guarding
- **Phase 3:** Entra Connect sync, hybrid join, Intune enrollment and policies, Autopilot
- **Phase 4:** final write-up with screenshots

## What I learned
- **AD DS vs DNS:** AD DS is the directory (users, groups, computers, logins, Group Policy). DNS is how clients *find* the domain controller. AD doesn't work without it.
- **Containers vs OUs:** the built-in `Users`/`Computers` folders are containers, and GPOs can't be linked to them. Custom OUs can.
- **GPO precedence (LSDOU):** Local → Site → Domain → OU. The policy linked closest to the object wins.
- **OUs are protected from accidental deletion** by default. One wrong click in a real company could wipe out thousands of accounts.
- **VirtIO drivers matter:** Windows has no built-in driver for Proxmox's virtual disk or NIC, so they have to be loaded during setup.

## Skills demonstrated
Active Directory · DNS · DHCP · Group Policy · Windows Server 2025 · Windows 11 · Proxmox virtualization · VLANs / network segmentation · *(coming)* Entra ID · Intune · Autopilot

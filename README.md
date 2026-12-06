# Windows Server 2022 and Active Directory Home Lab

A self-directed Windows Server and Active Directory home lab built to practise practical IT support and foundational cybersecurity skills.

The lab simulates a small business Windows network: a domain controller, users and security groups, shared-folder permissions and a domain-joined Windows 11 client. I am building it phase by phase and documenting the problems I hit and how I fixed them.

**Status:** Phases 1 to 4 complete. Phase 5 (Group Policy) is next.

## Objectives

- Build and manage a Windows Server environment using VirtualBox.
- Install and configure Active Directory Domain Services (AD DS).
- Create and manage domain users, groups and organisational units.
- Apply least-privilege access to shared resources.
- Join a Windows client to an Active Directory domain.
- Practise troubleshooting common account, access and network issues.
- Configure Group Policy to manage domain users and computers (planned).
- Build practical experience relevant to IT support and cybersecurity roles.

## Environment

| Component | DC01 | CLIENT01 |
|---|---|---|
| Role | Domain controller | Domain-joined client |
| Operating system | Windows Server 2022, Desktop Experience | Windows 11 Pro |
| Memory | 2 GB | 3 GB |
| Virtual disk | 50 GB | 50 GB |
| Network adapter 1 | NAT (internet access) | Internal Network `labnet` |
| Network adapter 2 | Internal Network `labnet` | None |
| Lab IP address | `192.168.10.10` (static) | `192.168.10.20` (static) |
| DNS server | `127.0.0.1` (itself) | `192.168.10.10` |

- **Host:** Windows laptop with 16 GB RAM, running Oracle VirtualBox
- **Domain:** `lab.local`
- **Lab network:** `labnet`, an isolated internal network with no gateway or internet access

The domain controller uses a static IP address so that clients can always find it.

```text
        Host laptop (VirtualBox)
 ┌─────────────────────────────────────┐
 │  DC01 192.168.10.10 ──┐             │
 │   (also NAT: internet)├── labnet    │
 │  CLIENT01 192.168.10.20┘ (isolated) │
 └─────────────────────────────────────┘
```

## Progress

- [x] Phase 1: Create and install the Windows Server 2022 VM
- [x] Phase 2: Install AD DS and create the `lab.local` domain
- [x] Phase 3A: Create organisational units, users and security groups
- [x] Phase 3B: Password resets, shared-folder permissions, Effective Access, account disable and re-enable
- [x] Phase 4: Join a Windows client to the domain and practise troubleshooting
- [ ] Phase 5: Group Policy
- [ ] Phase 6: DNS, DHCP and network troubleshooting
- [ ] Phase 7: Microsoft 365 trial tenant

## What I built

### Phase 1: Windows Server 2022 virtual machine

- Created a Windows Server 2022 VM in Oracle VirtualBox and installed it with Desktop Experience.
- Configured one NAT adapter for internet access and one internal adapter for the lab network.

### Phase 2: Active Directory domain controller

- Set a static IP address on the internal adapter.
- Installed the AD DS role and promoted the server to a domain controller.
- Created a new forest and domain, `lab.local`.

### Phase 3A: Organisational units, users and groups

Built a structure representing a small company:

```text
lab.local
└── company
    ├── sales
    │   ├── Sam Taylor (user)
    │   └── Sales-Team (security group, Sam is a member)
    └── IT
        └── Priya Shah (user)
```

### Phase 3B: User account and access management

- Reset Sam Taylor's password and required a change at next logon.
- Created and shared `C:\Shares\SalesDoc`.
- Set the share permission to Everyone: Full Control and controlled access with NTFS permissions instead.
- Disabled inheritance, removed the default `Users` group and granted `Sales-Team` Modify access (least privilege).
- Used Effective Access to verify permissions: Sam (via `Sales-Team`) had Modify, Priya had no access.
- Removed Sam from `Sales-Team` and confirmed his access was removed. Re-added him and confirmed it returned.
- Disabled and re-enabled Sam's account to simulate a leaver process.

This showed how access is managed through group membership rather than per-user permissions.

### Phase 4: Domain-joined Windows client and troubleshooting

- Built a Windows 11 Pro VM (CLIENT01) and moved it onto the isolated `labnet` network with a static IP and DC01 as its DNS server.
- Verified connectivity in both directions with `ping` and checked name resolution with `nslookup`.
- Joined CLIENT01 to `lab.local` and signed in with domain accounts.
- Tested access to the `SalesDoc` share from the client: Sam (a `Sales-Team` member) could open it, Priya was denied.
- Configured an account lockout policy in the Default Domain Policy, triggered a lockout on Sam's account and unlocked it from Active Directory.

This phase gave me a structured approach to domain access problems: check network and DNS first, then account status, then group membership, then permissions.

## Problems and fixes

### Phase 4 troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Domain option greyed out in `sysdm.cpl` | Windows 11 Home cannot join a domain | Rebuilt the VM and selected Windows 11 Pro during creation |
| Client could not reach the domain controller | Adapter was still on NAT (`10.0.2.x`) | Moved it to the `labnet` internal network and set a static IP with DC01 as DNS |
| Ping from DC01 to client timed out | Windows 11 blocks inbound ICMP by default | Added an inbound ICMPv4 firewall rule on the client |
| Domain sign-in rejected | Logon name was `staylor`, not `sam.taylor` | Checked the User logon name on the Account tab in Active Directory Users and Computers |
| Share would not open from the client | Share is named `SalesDoc`, not `SalesDocs` | Confirmed the real name with `net share`, and checked SMB with `Test-NetConnection -Port 445` |
| Access denied after group change | Group membership is only applied at logon | Signed the user out and back in |
| Group membership change did not save | Properties window closed without applying | Re-added the member and clicked Apply, then verified with `Get-ADGroupMember` |
| Account never locked out after wrong passwords | No account lockout policy exists by default | Set a lockout threshold in the Default Domain Policy, tested it and unlocked the account |

### Domain controller network address lost after snapshot restore

**Issue:** After restoring older snapshots, DC01's static IP reverted to an automatic `169.254.x.x` address and the client could no longer reach it.

**Fix:** Re-applied `192.168.10.10` on the internal adapter and took a new snapshot, "DC01 network fixed - static IP reapplied".

**Prevention:** If DC01 is unreachable, check `ipconfig /all` first and confirm the internal adapter still shows `192.168.10.10`.

### Locked out of the domain controller Administrator account

**Issue:** I forgot the DC01 Administrator password and no snapshot held a working one.

**Fix:** Restored to the clean-install snapshot, set a new Administrator password, then rebuilt AD DS (Phase 2) and the OUs, users and group (Phase 3A).

**Prevention:** Record every password when it is set and store it outside the repository. Take a snapshot after each milestone.

### Virtual machine performance

**Issue:** The Windows Server VM was slow and lagging.

**Investigation:** The host was using a high percentage of its RAM. VirtualBox was showing the green turtle icon, meaning it was running through the Windows Hyper-V layer.

**Fixes:**

- Closed unnecessary background applications.
- Adjusted CPU and memory allocation. DC01 was later reduced to 2 GB RAM to leave room for CLIENT01.
- Set video memory to 128 MB and disabled 3D acceleration.
- Enabled the SSD option for the virtual disk.
- Adjusted Windows virtualisation settings so VirtualBox no longer used the Hyper-V layer.

**Result:** Performance improved and VirtualBox showed the chip icon instead of the turtle.

**Prevention:**

- Keep VM files outside OneDrive.
- Shut VMs down properly instead of powering them off.
- Run only the VMs needed for the current task.
- Monitor host memory when running two VMs.

## What I've learned

- A domain controller centrally manages directory information and authentication.
- Security groups simplify access management: permissions go to groups, users go in groups.
- Share permissions and NTFS permissions work together, and the more restrictive one applies.
- Effective Access shows the permissions a user actually has.
- Group membership is read at logon, so changes need a sign-out and sign-in to take effect.
- A "Request timed out" ping and a "Destination host unreachable" reply point to different problems (firewall versus no route).
- A client must use the domain controller for DNS, otherwise it cannot find the domain.
- Windows Home editions cannot join a domain.
- A new domain has no account lockout policy until one is configured.
- Domain access problems usually sit in one of four layers: network and DNS, account status, group membership, or permissions. Checking them in that order saves time.

## Next steps

**Phase 5: Group Policy.** Create GPOs linked to the `company` OU, such as automatic drive mapping of the `SalesDoc` share for `Sales-Team` members and password or desktop restrictions, then verify them from CLIENT01 with `gpupdate` and `gpresult`.

**Phase 6: DNS, DHCP and network troubleshooting.** Configure DHCP, investigate DNS records and practise diagnosing client connectivity problems.

**Phase 7: Microsoft 365 trial tenant.** Practise cloud user and licence administration.

## Screenshots

Screenshots documenting the lab are in the `screenshots` folder. I avoid including passwords or unnecessary personal information.

## Skills practised

- Windows Server 2022 and Active Directory Domain Services
- Domain controller configuration
- Active Directory users, groups and OUs
- Group-based access control
- NTFS and shared-folder permissions
- Effective Access verification
- Windows 11 domain join and client setup
- Static IP addressing, DNS and `ping` / `nslookup` / `ipconfig` troubleshooting
- Account lockout and account unlock
- Windows Firewall rules
- Virtualisation with Oracle VirtualBox and snapshot management
- Technical documentation and troubleshooting

## About

This project is part of my development towards a career in IT support and cybersecurity. It gives me a hands-on environment to learn Windows administration, access management, troubleshooting and foundational security concepts.

# Windows Server 2022 and Active Directory Home Lab

A self-directed lab to learn how access is controlled in a Windows network. I'm building it phase by phase to practise everyday IT support tasks (user accounts, groups, permissions, troubleshooting) and to build towards a career in IT support and cybersecurity.

**Status:** in progress. Completed phases are ticked below.

## Environment

| Item | Detail |
|---|---|
| Host | Windows laptop, 16 GB RAM |
| Hypervisor | Oracle VirtualBox |
| Server VM | `DC01`, Windows Server 2022 (Desktop Experience), 4 GB RAM, 2 CPUs, 50 GB disk |
| Network | Adapter 1: NAT (internet). Adapter 2: Internal Network `labnet` |
| Domain | `lab.local` |
| Server IP | `192.168.10.10` (static, on the internal adapter) |

## Progress

- [x] **Phase 1:** Installed Windows Server 2022 as a VirtualBox VM
- [x] **Phase 2:** Installed the AD DS role and created a new forest, `lab.local`
- [x] **Phase 3A:** Created OUs, users and a security group
- [x] **Phase 3B:** Password reset, shared folder with group-based permissions, Effective Access checks, disable and re-enable an account
- [x] **Phase 4:** Windows client VM joined to the domain, with practice tickets (access denied, account lockout)
- [x] **Phase 5:** Group Policy
- [ ] **Phase 6:** DNS, DHCP and network troubleshooting

## What I built

### Phases 1 and 2: server and domain
- Created the `DC01` VM and installed Windows Server 2022.
- Gave the internal adapter a static IP, because a domain controller's address must not change.
- Installed Active Directory Domain Services and promoted the server to a domain controller for a new forest, `lab.local`.

### Phase 3A: structure, users and groups
- OU structure: `lab.local > company > sales` and `IT`.
- Users: Sam Taylor (sales) and Priya Shah (IT).
- Security group `Sales-Team`, containing Sam.

### Phase 3B: password reset, shared folder permissions, Effective Access, disable/enable
- Reset Sam Taylor's password and set "User must change password at next logon".
- Created a shared folder (`C:\Shares\SalesDocs`) and shared it at the network level.
- Locked it down on the Security tab: disabled inheritance, removed the default `Users` group, and granted `Sales-Team` Modify access instead, applying least privilege.
- Used Effective Access to check what each user could do before touching anything:
  - Sam Taylor (member of Sales-Team): Modify-level access, as expected.
  - Priya Shah (not a member): no access, as expected.
- Removed Sam from Sales-Team and re-checked Effective Access, confirmed his access dropped to nothing even though his account itself was untouched. Added him back and confirmed access returned, proving access flows from group membership, not from the user directly.
- Disabled Sam's account to simulate a leaver process, then re-enabled it, confirming the account, its group
## Problems and fixes

### VM running slowly
- **Issue:** The VM lagged badly.
- **Cause:** The laptop was using about 85% of its RAM, so memory was the bottleneck. VirtualBox's status bar also showed a green turtle, which means it was running through Windows' Hyper-V layer, which is slow.
- **Fix:** Closed background apps, turned off the Windows virtualization features that force VirtualBox through Hyper-V, and tuned the VM settings (4 CPUs, 4096 MB RAM, 128 MB video memory, 3D acceleration off, SSD option ticked on the virtual disk).
- **Result:**  the chip icon now showing instead of the turtle
- **Prevention:** Keep the VM files out of OneDrive, shut the VM down properly instead of powering off, and start only the VMs I need.


I'll tick these off and add screenshots as I complete each one.

## What I've learned so far

- A domain controller holds the directory of users and checks logins for the network.
- OUs organise objects and are where Group Policy applies, while groups give access.
- Permissions go to groups, so when someone changes team I change one membership instead of every folder.
- Disabling an account blocks access straight away but keeps the account and its audit trail, and it can be reversed.

## Screenshots

Screenshots are in the `/screenshots` folder. I don't include real passwords or personal data in any of them.

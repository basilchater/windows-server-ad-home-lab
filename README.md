
# Windows Server 2022 and Active Directory Home Lab

A self-directed Windows Server and Active Directory home lab built to practise practical IT support and foundational cybersecurity skills.

The project simulates a small business Windows network, including a domain controller, user accounts, security groups, shared-folder permissions, a domain-joined client and Group Policy.

I'm building the lab phase by phase to develop skills in Windows administration, access control, troubleshooting and security configuration.

**Status:** Phases 1–5 completed. Phase 6 is planned.

## Objectives

- Build and manage a Windows Server environment using VirtualBox.
- Install and configure Active Directory Domain Services (AD DS).
- Create and manage domain users, groups and organisational units.
- Apply least-privilege access to shared resources.
- Join a Windows client to an Active Directory domain.
- Practise troubleshooting common account and access issues.
- Configure Group Policy to manage domain users and computers.
- Develop practical experience relevant to IT support and cybersecurity roles.

## Environment

| Component | Configuration |
|---|---|
| Host | Windows laptop, 16 GB RAM |
| Hypervisor | Oracle VirtualBox |
| Server VM | `DC01` |
| Operating system | Windows Server 2022, Desktop Experience |
| VM memory | 4 GB RAM |
| VM processors | 4 CPUs |
| Virtual disk | 50 GB |
| Network adapter 1 | NAT for internet access |
| Network adapter 2 | Internal Network, `labnet` |
| Domain | `lab.local` |
| Domain controller IP | `192.168.10.10` |
| Client | Windows client VM joined to `lab.local` |

The server uses a static IP address on the internal network so that the domain controller remains reachable at a consistent address.

## Progress

- [x] Phase 1: Create and install the Windows Server 2022 VM
- [x] Phase 2: Install AD DS and create the `lab.local` domain
- [x] Phase 3A: Create organisational units, users and security groups
- [x] Phase 3B: Password resets, shared-folder permissions, Effective Access and account disable/re-enable
- [x] Phase 4: Join a Windows client to the domain and practise troubleshooting
- [x] Phase 5: Configure and apply Group Policy
- [ ] Phase 6: DNS, DHCP and network troubleshooting

## What I built

### Phase 1: Windows Server 2022 virtual machine

- Created a Windows Server 2022 virtual machine in Oracle VirtualBox.
- Installed Windows Server 2022 with Desktop Experience.
- Configured the virtual machine's network adapters for internet and internal lab connectivity.
- Set up the server as the foundation for a small Windows domain environment.

### Phase 2: Active Directory domain controller

- Configured the internal network adapter with a static IP address.
- Installed the Active Directory Domain Services (AD DS) role.
- Promoted the server to a domain controller.
- Created a new Active Directory forest and domain: `lab.local`.
- Configured the domain controller as the central directory for the lab's users and computers.

### Phase 3A: Organisational units, users and groups

Created an Active Directory structure to represent a small company.

Example OU structure:

```text
lab.local
└── company
    ├── sales
    └── IT
```

Created the following domain accounts:

- Sam Taylor — Sales user
- Priya Shah — IT user

Created the security group:

- `Sales-Team` — contains Sam Taylor

Practised organising users into OUs and using security groups to manage access.

### Phase 3B: User account and access management

- Reset Sam Taylor's password.
- Configured the account to require a password change at the next logon.
- Created a shared folder at `C:\Shares\SalesDocs`.
- Shared the folder over the network.
- Configured NTFS permissions to restrict access to the `Sales-Team` security group.
- Disabled inheritance and removed the default `Users` group from the folder's permissions.
- Granted `Sales-Team` Modify access, following the principle of least privilege.
- Used Effective Access to verify the permissions available to different users.

Tested access using group membership:

- Sam Taylor, as a member of `Sales-Team`, had Modify access.
- Priya Shah, who was not a member of the group, had no access.
- Removed Sam from `Sales-Team` and confirmed his access was removed.
- Added Sam back to the group and confirmed access was restored.

This demonstrated how access can be managed through security group membership rather than assigning permissions individually to each user.

Also practised disabling and re-enabling a user account to simulate an employee leaver process.

### Phase 4: Domain-joined Windows client and troubleshooting

- Joined a Windows client virtual machine to the `lab.local` domain.
- Practised using domain accounts to sign in to a Windows client.
- Simulated an **access denied** support issue involving access to a shared resource.
- Practised investigating an **account lockout** scenario.
- Used the lab to understand how account status, group membership and permissions can affect access to domain resources.

This phase helped develop a structured approach to troubleshooting Windows domain access issues.

### Phase 5: Group Policy

- Configured Group Policy Objects (GPOs) in the Active Directory environment.
- Applied Group Policy to manage settings for domain users and computers.
- Practised using centralised policy configuration within a Windows domain.
- Developed an understanding of how Group Policy can help apply consistent configuration and security settings across an organisation.

Group Policy provides a way for administrators to manage Windows settings centrally rather than configuring each computer individually.

## Problems and fixes

### Virtual machine performance

**Issue:** The Windows Server virtual machine was running slowly and lagging.

**Investigation:** The host laptop was using a high percentage of its available RAM. VirtualBox was also displaying the green turtle icon, indicating that it was running through the Windows Hyper-V layer.

**Fixes:**

- Closed unnecessary background applications.
- Adjusted the virtual machine's CPU and memory allocation.
- Configured the VM with 4 CPUs and 4096 MB RAM.
- Set video memory to 128 MB.
- Disabled 3D acceleration.
- Enabled the SSD option for the virtual disk.
- Adjusted Windows virtualization settings to prevent VirtualBox from using the Hyper-V layer.

**Result:** Improved virtual machine performance and the VirtualBox chip icon appeared instead of the turtle.

**Prevention:**

- Keep virtual machine files outside OneDrive.
- Shut down virtual machines properly instead of powering them off.
- Run only the virtual machines needed for the current task.
- Monitor host memory usage when running multiple VMs.

## What I've learned

- A domain controller centrally manages directory information and domain authentication.
- Active Directory allows users and computers to be managed centrally.
- Organisational units help organise directory objects and apply Group Policy.
- Security groups simplify access management by allowing permissions to be assigned to groups.
- NTFS permissions control access to files and folders.
- Effective Access can help verify the permissions a user actually has.
- Group membership can determine whether a user can access a shared resource.
- Disabling an account can prevent access while retaining the account for later review or reactivation.
- Joining a client to a domain allows it to use centralised accounts and policies.
- Troubleshooting access issues involves checking account status, group membership and permissions.
- Group Policy helps administrators apply consistent settings across domain users and computers.

## Next steps: Phase 6

The next phase will focus on networking and troubleshooting.

Planned tasks:

- Learn more about DNS configuration and troubleshooting in an Active Directory environment.
- Practise DHCP configuration and understand how clients receive network settings.
- Investigate common network connectivity issues between the client and domain controller.
- Document troubleshooting steps and solutions as I complete each task.

## Screenshots

Screenshots documenting the lab are stored in the `screenshots` folder.

Screenshots are used to demonstrate configuration and progress. I avoid including passwords or unnecessary personal information.

## Skills practised

- Windows Server 2022
- Active Directory Domain Services
- Domain controller configuration
- Active Directory users, groups and OUs
- Group-based access control
- NTFS and shared-folder permissions
- Effective Access verification
- Windows domain client setup
- Account and access troubleshooting
- Group Policy configuration
- Virtualisation using Oracle VirtualBox
- Technical documentation and problem-solving

## About

This project is part of my ongoing development towards a career in IT support and cybersecurity. It provides a practical environment to learn Windows administration, access management, troubleshooting and foundational security concepts.

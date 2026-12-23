# Users and file sharing

Windows Server handles user accounts and shared folders. Everyone signs in to one Active Directory domain, `averongroup.internal`.

## Servers

| Server | Role | Address |
|---|---|---|
| `DC01` | Domain controller: sign-in and DNS | `10.10.20.10` |
| File server | Department folders | `10.10.20.12` |

Both run Windows Server 2025 on the HQ server network.

## Managing access

- Folder access is given to groups, not to individual people. This avoids one-off permissions that get forgotten.
- IT staff have a normal account for daily work and a separate admin account. Admin rights are never used for email or browsing.
- Group Policy applies the same settings to every computer, including password rules, screen lock, firewall and Windows updates.
- New staff get an account and the groups they need. When someone changes role, access they no longer need is removed. When someone leaves, their account is disabled so it cannot be used again.

## Limitations and future improvements

- There is only one domain controller. Adding a second would keep sign-in working if the first fails.
- There is no central server for updates, such as WSUS. This could be added later.
- Microsoft 365, Entra ID and email are not part of this version.

<details>
<summary>Organisational Units</summary>

Organisational Units (OUs) are folders in Active Directory used to apply settings and hand out admin tasks. They do not grant file access.

- **Users:** Management, Finance, HR, Operations, IT
- **Computers:** HQ, Remote Office
- **Servers:** File Servers, Infrastructure Servers
- **Groups** and **Service Accounts**

Domain controllers stay in the default `Domain Controllers` OU.

</details>

<details>
<summary>Shares, permissions and tests</summary>

Share permissions are set to Everyone: Full Control. Access restrictions are enforced through New Technology File System (NTFS) permissions on the folders.

NTFS permissions are assigned to Active Directory security groups:

|Folder|Security group|Permission|
|---|---|---|
|Management|`GG_Management`|Modify|
|Finance|`GG_Finance`|Modify|
|Finance|`GG_Finance_ReadOnly`|Read|
|Human Resources|`GG_HR`|Modify|
|Operations|`GG_Operations`|Modify|
|Information Technology|`GG_IT`|Modify|

The Modify permission allows users to open, change, save and delete files. Read permission allows users to view files without modifying them.

File access is validated using test accounts:

|Test account|Target|Expected result|
|---|---|---|
|Finance employee (`GG_Finance`)|Finance folder|Can read, create, modify and delete test files|
|Finance read-only user (`GG_Finance_ReadOnly`)|Finance folder|Can read files but cannot modify or delete them|
|HR employee (`GG_HR`)|Human Resources folder|Can read, create, modify and delete test files|
|HR employee (`GG_HR`)|Finance folder|Access denied|
|Unauthorised employee|Management folder|Access denied|
|Approved remote employee|Authorised department folder|Same access as an equivalent HQ user|

These tests demonstrate both permitted and denied access. Test files are used throughout validation.

</details>

<details>
<summary>Updating the admin workstation</summary>

The admin workstation normally has no internet access. To update it:

1. Shut it down and move its adapter from `HQ-V30` to VMware NAT.
2. Start it, install updates and shut it down.
3. Move the adapter back to `HQ-V30`.
4. Confirm it reaches the domain and management services, and not the internet.

This is a lab workaround, not a proper update process.

</details>

[Back to README](../README.md)
# Active Directory Security Lab

A hands-on lab exploring authentication and privilege management in a VMware-hosted Windows domain. The project documents how access was validated and how changes to privileged group membership were verified.

## Lab Environment

| Role | System |
|---|---|
| Domain controller | Windows Server with Active Directory Domain Services |
| Domain client | Windows 10 joined to the lab domain |
| Assessment workstation | Kali Linux |

## Documented Findings

- **Authentication:** A Pass-the-Hash test authenticated as the lab’s domain administrator. The screenshot shows the account identity after authentication.
- **Privileged group membership:** A separate screenshot shows that a test account was added to the `Domain Admins` group.

## Defensive Takeaways

- Audit `Domain Admins` membership and alert on unexpected additions.
- Use separate accounts for routine work and privileged administration.
- Review where NTLM authentication is still required and reduce its use where feasible.

## Evidence

The [group membership screenshot](screenshots/Privilege%20Escalation%20by%20Adding%20User%20to%20Domain%20Admins%20Group.png) shows the test account in the resulting membership list.

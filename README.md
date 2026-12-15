# Azure Cloud Active Directory Lab

## Overview

I wanted to gain more hands-on experience with Microsoft Azure, Active Directory, and Identity and Access Management (IAM) beyond what I had previously worked with.

Rather than just deploying a virtual machine and calling it a day, I decided to build a small enterprise-style environment for a fictional company called Northstar.

My goal was to build the environment, manage its users and resources, implement security controls, and actually test whether those controls worked as intended.

This project focused heavily on identity provisioning, authentication, authorization, role-based access control, delegated administration, and PowerShell automation.

## Lab Environment

- Microsoft Azure
- Windows Server 2022 Datacenter
- Active Directory Domain Services (AD DS)
- Domain Controller (DC01)
- Domain-Joined Endpoint (CLIENT01)
- Group Policy Management
- Identity and Access Management (IAM)
- PowerShell

CLIENT01 also served as a file server to keep the cost of the lab down.

---

## 1. Building the Azure Environment

I started by creating the Azure infrastructure needed to support the Active Directory environment.

This included:

- Deploying and configuring two Windows Server virtual machines.
- Configuring virtual networking and network security groups.
- Restricting remote desktop access to an authorized source.
- Configuring DNS to support Active Directory.
- Verifying communication between both machines.

## 2. Setting Up Active Directory

After deploying the virtual machines, I installed Active Directory Domain Services and promoted DC01 to a domain controller.

Before moving forward, I reviewed the health of the domain controller, including:

- DNS resolution and service records.
- FSMO role ownership.
- SYSVOL and NETLOGON shares.
- Essential Active Directory services.
- Domain controller discovery.

I then joined CLIENT01 to the domain and verified its secure channel with the domain controller.

## 3. Organizational Units and Identity Provisioning

I created six departments within Northstar:

- Information Technology
- Cybersecurity
- Human Resources
- Finance
- Operations
- Executive

I also created separate organizational units for workstations, servers, security groups, privileged accounts, service accounts, and disabled accounts.

After manually creating my first employee account, I used a CSV file and PowerShell to automate the provisioning of the remaining employees.

This allowed me to automatically assign:

- Usernames and account attributes.
- Departments and job titles.
- Organizational unit placement.
- Initial password change requirements.

Temporary passwords were entered securely rather than stored directly in the provisioning script.

This was much more efficient than manually creating each account and entering all of its information individually.

<img width="690" height="285" alt="AD-Organizational-Units (Corrected)" src="https://github.com/user-attachments/assets/50a59785-7b1a-48db-8077-1a788bc129c0" />

*Organizational unit hierarchy created within Active Directory.*

## 4. Password Policy and Account Security

The default password policy was not quite what I wanted for this environment, so I made some changes through Group Policy.

| Setting | Before | After |
|---|---|---|
| Minimum Password Length | 7 characters | 15 characters |
| Password Complexity | Enabled | Enabled |
| Password History | 24 passwords | 24 passwords |
| Password Expiration | 42 days | No scheduled expiration |
| Account Lockout Threshold | Disabled | 10 attempts |
| Lockout Duration | Not enforced | 15 minutes |
| Lockout Counter Reset | Not enforced | 15 minutes |

I verified the updated policy through PowerShell and attempted to create an account using a password that did not meet the new requirements.

The password was rejected as expected.

<img width="755" height="320" alt="AD-Password-Policy (Corrected)" src="https://github.com/user-attachments/assets/13565e4e-4a28-4786-a610-05a0698d7616" />

*Updated password policy configured through Group Policy Management.*

## 5. Role-Based Access Control (RBAC)

I implemented the AGDLP model to manage access to departmental resources.

**Accounts > Global Groups > Domain Local Groups > Permissions**

Rather than assigning permissions to individual employees, I assigned employees to departmental security groups and nested those groups into resource-specific groups.

This makes managing permissions much easier as employees join, leave, or move between departments.

I used PowerShell to automate security group creation, membership assignments, and group nesting.

I also configured separate Read and Modify permissions to support different levels of access.

For example, Finance employees were assigned Modify permissions to their departmental resources, while Executive personnel were assigned read-only access to Finance resources.

<img width="980" height="245" alt="AD-Group-Nesting (Corrected)" src="https://github.com/user-attachments/assets/1bfb0be0-9350-4c2d-b9b2-c39355279752" />

*PowerShell verification of departmental security group nesting.*

## 6. Delegated Administration and Least Privilege

Not everyone who performs administrative tasks needs to be a Domain Administrator.

I created a separate administrative account and delegated limited permissions to a help desk security group.

The account was authorized to reset departmental employee passwords and require password changes at the next logon.

I reviewed effective permissions and performed both positive and negative authorization tests to determine what the account could and could not do.

| Test | Result |
|---|---|
| Reset departmental employee password | Allowed |
| Require password change at next logon | Allowed |
| Modify employee job title | Denied |
| Reset account outside delegated OU | Denied |

These tests helped verify that the account had the permissions necessary to perform its intended duties without receiving unnecessary administrative privileges.

I also reviewed membership within the Domain Admins, Enterprise Admins, and Schema Admins groups to verify that unnecessary privileged accounts had not been added.

<img width="1328" height="300" alt="AD-Authorization-Test (Corrected)" src="https://github.com/user-attachments/assets/84d8e67f-7039-4759-9d4e-49613ed3af29" />

*Negative authorization testing to verify delegated administrative restrictions.*

## 7. Group Policy Troubleshooting

I created a Group Policy Object (GPO) to manage remote desktop access through Active Directory security groups.

This did not work correctly on my first attempt.

Although Group Policy was reporting that the policy had been applied, the security group was not appearing in the endpoint's local Remote Desktop Users group.

I investigated the issue using:

- Group Policy Results
- Windows Event Viewer
- SYSVOL configuration files
- Security identifiers (SIDs)
- PowerShell
- XML configuration files

After reviewing the policy's XML configuration, I identified missing security identifier information associated with the intended security groups.

I corrected the configuration, reapplied the policy, and verified that the intended security group was added successfully.

This was a good example of why a policy reporting as applied does not necessarily mean it is doing what you intended.

## 8. Authentication and Resource Access

I successfully authenticated to the domain-joined endpoint using a standard employee account.

Using `whoami` and `klist`, I verified the account's identity and reviewed its Kerberos tickets, including its Ticket Granting Ticket (TGT) and AES-256 ticket encryption.

I also configured departmental SMB shares using NTFS permissions and access-based enumeration.

I used PowerShell and `icacls` to automate the assignment of departmental folder permissions rather than configuring each folder individually.

<img width="1060" height="282" alt="AD-NTFS-Permissions (Corrected)" src="https://github.com/user-attachments/assets/d1d2aea7-2e22-442b-833c-e04e989feeb3" />

*Automated configuration of departmental NTFS permissions.*

I then tested access using a standard Information Technology employee account.

| Test | Result |
|---|---|
| Authenticate using a domain account | Passed |
| Obtain Kerberos tickets | Passed |
| Access IT departmental resources | Allowed |
| Create a document within the IT share | Allowed |
| Access Finance departmental resources | Unsuccessful, as intended |

The Executive read-only permissions were configured but were not independently tested.

## 9. Identity and Access Management (IAM)

A significant portion of this project involved implementing and managing Identity and Access Management within an enterprise-style Active Directory environment.

My hands-on IAM experience included:

| IAM Function | Implementation |
|---|---|
| Identity Provisioning | Manual and automated employee account creation |
| Identity Administration | User attributes, account settings, and organizational units |
| Authentication | Active Directory domain authentication and Kerberos |
| Authorization | Security groups and resource permissions |
| Role-Based Access Control | AGDLP security group nesting |
| Privileged Account Management | Separation of standard and administrative accounts |
| Delegated Administration | Restricted help desk administrative permissions |
| Least Privilege | Limiting access based on job responsibilities |
| Password Management | Password policies, resets, and account lockout settings |
| Access Reviews | Security group membership and effective permission reviews |
| Resource Access Management | SMB share and NTFS permissions |
| Access Control Validation | Positive and negative authorization testing |

I gained a better understanding of the difference between authentication and authorization.

Successfully authenticating a user does not necessarily mean that the user should have access to every resource.

Throughout this project, I tested both what users were authorized to do and what they were restricted from doing.

I also reviewed Azure IAM role assignments and inherited permissions during my separate Azure Cloud Security Risk Assessment project.

While this project focused primarily on implementing IAM through Active Directory, my risk assessment focused on evaluating Azure RBAC, privileged access, and cloud IAM configurations.

## 10. PowerShell Experience

Throughout this project, I gained a considerable amount of hands-on experience using PowerShell for system administration, identity management, troubleshooting, automation, and security verification.

I became much more familiar with PowerShell's Verb-Noun naming convention, particularly Get, Set, New, Add, and Test cmdlets.

Some of the cmdlets I worked with include:

| Cmdlet | Purpose |
|---|---|
| `Get-ADUser` | Retrieve Active Directory user information |
| `Get-ADGroup` | Retrieve security group information |
| `Get-ADGroupMember` | Review group membership |
| `Get-ADComputer` | Retrieve domain computer information |
| `Get-ADOrganizationalUnit` | Retrieve organizational unit information |
| `Get-ADDomain` | Review Active Directory domain information |
| `Get-ADForest` | Review Active Directory forest information |
| `Get-ADDefaultDomainPasswordPolicy` | Review domain password policies |
| `Get-LocalGroupMember` | Review local group membership |
| `New-ADUser` | Provision Active Directory users |
| `New-ADGroup` | Create security groups |
| `Add-ADGroupMember` | Assign group membership |
| `Set-ADUser` | Modify user account settings |
| `Set-ADAccountPassword` | Manage account passwords |
| `Resolve-DnsName` | Troubleshoot DNS resolution |
| `Test-NetConnection` | Verify network connectivity |
| `Test-ComputerSecureChannel` | Verify domain secure channel |
| `Get-SmbShareAccess` | Review share permissions |
| `Import-Csv` | Import structured employee information |
| `Select-Object` | Select relevant properties from command output |

I also gained experience working with:

- Variables and arrays.
- Hashtables.
- ForEach loops.
- CSV imports.
- PowerShell pipelines.
- Filtering and selecting specific properties.
- Secure password input.
- Error handling.
- Automated identity provisioning.
- Automated security group assignments.

Additionally, I worked with Windows command-line utilities such as `dcdiag`, `nltest`, `gpresult`, `gpupdate`, `icacls`, and `klist`.

One of the biggest takeaways for me was learning not only which commands to use, but also what to look for in their output.

For example, rather than running a Get cmdlet and simply looking at a wall of text, I became more comfortable identifying which properties were relevant to what I was investigating and filtering out unnecessary information.

By the end of the project, I was considerably more comfortable retrieving information, interpreting results, troubleshooting issues, and performing administrative tasks through PowerShell without relying entirely on graphical interfaces.

---

## Tools and Technologies

- Microsoft Azure
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Group Policy Management
- DNS Manager
- PowerShell
- Windows Event Viewer
- Kerberos
- SMB
- NTFS Permissions

## Skills Demonstrated

### Identity and Access Management

- Identity and Access Management (IAM)
- Identity Provisioning and Account Administration
- Role-Based Access Control (RBAC)
- Authentication and Authorization
- Privileged Account Management
- Least-Privilege Implementation
- Delegated Administration
- Security Group Management
- Access Control Validation
- Password and Account Security
- Kerberos Authentication

### Technical Administration and Security

- Microsoft Azure Administration
- Active Directory Administration
- Windows Server Administration
- PowerShell Scripting and Automation
- Group Policy Configuration and Troubleshooting
- DNS Troubleshooting
- SMB and NTFS Permissions
- Security Hardening
- Security Control Validation
- Technical Documentation

## Final Thoughts

One of the more useful parts of this project was troubleshooting the things that did not work immediately.

There were several instances where a configuration appeared correct but did not produce the expected results. Working through those issues helped me become more comfortable investigating problems rather than immediately assuming something was configured correctly.

I also gained a much better understanding of how IAM works within an enterprise environment, particularly how identities, security groups, authentication, and permissions all work together.

Building the environment was only part of the project. Verifying that users, permissions, policies, and security controls actually worked was just as important.

I also conducted a separate security risk assessment of this environment, which is documented in my Azure Cloud Security Risk Assessment repository.

---

## Disclaimer

This project was conducted within my own controlled Azure lab environment and was not intended to represent a production-ready deployment.

Some additional security controls and tests were deferred due to infrastructure costs and lab limitations. Authentication was verified through successful domain login and Kerberos tickets, although detailed authentication event log correlation was not completed.

Azure IAM role assignments were reviewed during the separate risk assessment but were not modified.

Certain screenshots have been cropped or redacted, and network configurations, account identifiers, and infrastructure details have been intentionally omitted for security and privacy purposes.
Certain screenshots have been cropped or redacted, and network configurations, account identifiers, and infrastructure details have been intentionally omitted for security and privacy purposes.

# Project 2 - Enterprise Access Control & Security

## Project Overview

Implemented and tested enterprise identity and access
management controls within the CORPLAB Active Directory
environment.

This project simulates employee access provisioning,
role-based permissions, security auditing, authentication
monitoring, and security event investigation.

## Project Objectives

- Implement Role-Based Access Control (RBAC).
- Apply the principle of least privilege.
- Manage employee security group memberships.
- Configure advanced security auditing.
- Monitor authentication activity.
- Investigate security-related Windows events.
- Document administrative actions and findings.

## Technologies Used

| Technology | Purpose |
|---|---|
| Windows Server 2022 | Enterprise server administration |
| Active Directory | Identity and access management |
| Security Groups | Role-based access control |
| Group Policy | Centralized security configuration |
| Advanced Audit Policy | Security activity auditing |
| Windows Event Viewer | Security log investigation |
| PowerShell | Administration and diagnostics |
| Kerberos | Domain authentication |

## Enterprise Identity Configuration

| Component | Configuration |
|---|---|
| Domain | corplab.local |
| Organizational Units | Employees, Finance, Workstations |
| Security Group | Finance-Users |
| Group Scope | Global |
| Group Type | Security |
| Test Account | testemployee |

## Implementation

### 1. Role-Based Access Control

- Created departmental security groups.
- Organized employee identities into appropriate OUs.
- Assigned group memberships based on simulated job roles.
- Tested employee access provisioning and removal.

### 2. Least Privilege

- Reviewed employee security group memberships.
- Removed unnecessary group membership.
- Tested controlled permission changes.
- Maintained separation between administrative and employee accounts.

### 3. Advanced Security Auditing

- Configured auditing through Group Policy Management.
- Enabled Security Group Management auditing.
- Enabled success and failure auditing.
- Generated controlled security group membership changes.
- Verified corresponding Windows Security events.

### 4. Authentication Monitoring

- Reviewed successful and failed authentication events.
- Examined Kerberos authentication activity.
- Identified relevant accounts and event details.
- Distinguished successful authentication from authentication failures.

### 5. Security Event Investigation

- Identified the account responsible for group membership changes.
- Identified the affected employee account.
- Verified the affected security group.
- Reviewed event timestamps and event identifiers.
- Documented investigation findings.

## Windows Security Events

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4728 | Member added to a security-enabled global group |
| 4729 | Member removed from a security-enabled global group |
| 4768 | Kerberos authentication ticket requested |
| 4771 | Kerberos pre-authentication failed |

## Security Investigation Scenario

Performed controlled membership changes involving the
testemployee account and Finance-Users security group.

Verified the administrative activity through Windows
Security Event IDs 4728 and 4729.

Reviewed the initiating account, affected employee,
security group, and event timestamps to establish an
audit trail of the access changes.

## Technical Skills Demonstrated

- Active Directory administration
- Identity lifecycle management
- Role-based access control
- Least privilege implementation
- Security group administration
- Group Policy configuration
- Windows security auditing
- Authentication log analysis
- Security event investigation
- Technical documentation

## Project Outcome

Successfully demonstrated employee access provisioning,
security group membership management, access removal,
security auditing, and authentication event analysis
within a simulated enterprise environment.

## Project Status

Completed - Ongoing administrative and security operations.

## Lab Disclaimer

All activities were performed within a controlled,
self-directed enterprise lab environment for educational
and professional development purposes.

## Technical Evidence

### 1. Security Group Configuration
![Security Group](Screenshots/02-Security-Group.png)

### 2. Employee Group Membership
![Employee Membership](Screenshots/02-Employee-Membership.png)

### 3. Advanced Security Audit Policy
![Audit Policy](Screenshots/02-Audit-Policy.png)

### 4. Event ID 4728 - Group Membership Added
![Event 4728](Screenshots/02-Event-4728.png)

### 5. Event ID 4729 - Group Membership Removed
![Event 4729](Screenshots/02-Event-4729.png)

### 6. Event ID 4624 - Successful Authentication
![Event 4624](Screenshots/02-Event-4624.png)

### 7. Event ID 4771 - Kerberos Authentication Failure
![Event 4771](Screenshots/02-Event-4771.png)

### 8. Domain Controller Time Synchronization
![Time Synchronization](Screenshots/02-Time-Synchronization.png)


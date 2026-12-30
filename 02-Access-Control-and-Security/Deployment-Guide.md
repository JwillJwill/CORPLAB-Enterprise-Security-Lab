# Enterprise Access Control & Security Deployment Guide

Environment: CORPLAB
Document Type: Standard Operating Procedure (SOP)
Department: Identity & Access Management / Security Operations

## 1. Verify Enterprise Infrastructure

- Start the CORP-DC01 domain controller.
- Start a domain-joined Windows 11 workstation.
- Verify network connectivity.
- Verify DNS resolution.
- Confirm domain authentication.
- Open Active Directory Users and Computers (ADUC).

## 2. Create Departmental Security Groups

- Open Active Directory Users and Computers.
- Navigate to the appropriate departmental OU.
- Right-click and select New > Group.
- Enter Finance-Users as the group name.
- Select Global as the group scope.
- Select Security as the group type.
- Complete group creation.
- Verify the group properties.

## 3. Provision Employee Access

- Receive an employee access request.
- Verify employee identity and management authorization.
- Locate the employee account in Active Directory.
- Open the employee account properties.
- Select the Member Of tab.
- Select Add.
- Enter the approved security group name.
- Select Check Names.
- Apply the changes.
- Verify group membership.
- Test access to the authorized resource if configured.
- Document the completed access request.

## 4. Remove Employee Access

- Receive an authorized access removal request.
- Locate the employee account in Active Directory.
- Open the Member Of tab.
- Select the appropriate security group.
- Select Remove.
- Apply the changes.
- Verify that group membership has been removed.
- Verify effective access removal where applicable.
- Document the administrative action.

## 5. Configure Advanced Security Auditing

- Open Group Policy Management Console (GPMC).
- Create or edit a dedicated domain controller audit GPO.
- Navigate to Computer Configuration.
- Expand Policies.
- Expand Windows Settings.
- Expand Security Settings.
- Expand Advanced Audit Policy Configuration.
- Expand Audit Policies.
- Select Account Management.
- Open Audit Security Group Management.
- Enable Success and Failure auditing.
- Apply the configuration.
- Link the GPO to the Domain Controllers OU.
- Run gpupdate /force on the domain controller.
- Verify the effective audit policy.

## 6. Generate Controlled Security Events

- Locate the testemployee account.
- Add testemployee to Finance-Users.
- Record the time of the administrative action.
- Remove testemployee from Finance-Users.
- Record the time of the removal.
- Verify the final group membership.
- Open Event Viewer on the domain controller.

## 7. Investigate Security Group Changes

- Open Event Viewer.
- Navigate to Windows Logs > Security.
- Select Filter Current Log.
- Enter Event IDs 4728 and 4729.
- Locate the corresponding security events.
- Identify the Subject account (initiating account).
- Identify the Member account (affected employee).
- Identify the affected security group.
- Review event timestamps.
- Compare activity against authorized access requests.
- Document investigation findings.

## 8. Monitor Authentication Activity

- Open Event Viewer on the appropriate system.
- Navigate to Windows Logs > Security.
- Filter for relevant authentication events.
- Review Event ID 4624 for successful logons.
- Review Event ID 4625 for failed logons.
- Review Event ID 4768 on the domain controller.
- Review Event ID 4771 on the domain controller.
- Identify affected user accounts.
- Review available source addresses and logon types.
- Review failure codes where applicable.
- Investigate suspicious or repeated authentication failures.
- Document findings and escalate when necessary.

## 9. Verify Time Synchronization

- Open Command Prompt on the domain controller.
- Run w32tm /query /status.
- Run w32tm /query /source.
- Verify the configured time source.
- Verify the system time zone.
- Compare event timestamps against recorded activity.
- Investigate discrepancies before correlating security events.

## 10. Essential Administrative Commands

| Command | Purpose |
|---|---|
| dsa.msc | Open Active Directory Users and Computers |
| gpmc.msc | Open Group Policy Management |
| eventvwr.msc | Open Event Viewer |
| whoami | Identify the current user |
| whoami /groups | Review current session group memberships |
| gpupdate /force | Refresh Group Policy |
| gpresult /r | Review applied Group Policies |
| auditpol /get /category:* | Review effective audit policies |
| w32tm /query /status | Verify time synchronization |
| w32tm /query /source | Identify the configured time source |
| Get-ADUser testemployee | Retrieve employee account information |
| Get-ADGroupMember Finance-Users | Review Finance group membership |
| Get-ADPrincipalGroupMembership testemployee | Review employee group memberships |

Active Directory PowerShell commands require the
Active Directory module and appropriate permissions.

## 11. Daily IAM Administration

- Review pending employee access requests.
- Verify access approvals.
- Provision authorized employee access.
- Remove unnecessary access.
- Review departmental security group memberships.
- Process authorized password resets.
- Investigate account lockouts.
- Review inactive or disabled accounts.
- Document identity and permission changes.

## 12. Daily Security Operations

- Review Windows Security logs.
- Investigate unexpected group membership changes.
- Monitor successful and failed authentication activity.
- Identify potentially unauthorized administrative actions.
- Correlate security events with approved support tickets.
- Document investigation findings.
- Escalate suspicious activity.
- Close resolved security investigations.

## Operational Security Guidelines

- Enforce the principle of least privilege.
- Never grant access without proper authorization.
- Assign permissions through approved security groups.
- Avoid unnecessary administrative privileges.
- Test security policies before broader deployment.
- Protect employee credentials and sensitive information.
- Maintain an audit trail of administrative actions.
- Verify effective permissions after access changes.
- Document all security-related changes.

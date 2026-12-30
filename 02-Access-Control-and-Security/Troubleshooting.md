# Enterprise Access Control & Security Troubleshooting

Environment: CORPLAB
Department: Identity & Access Management / Security Operations
Document Type: Technical Knowledge Base

## Incident 001 - Missing Security Group Audit Events

### Issue
Expected security group membership events were not
appearing in Windows Security logs.

### Investigation
- Reviewed Windows Event Viewer.
- Inspected Advanced Audit Policy configuration.
- Reviewed Security Group Management auditing.
- Checked Group Policy application.

### Resolution
- Configured Security Group Management auditing.
- Enabled Success and Failure auditing.
- Generated controlled security group membership changes.
- Verified Event IDs 4728 and 4729.

### Validation
Successfully identified security group membership
changes within Windows Security logs.

## Incident 002 - Incorrect Security Event Timestamps

### Issue
Security event timestamps did not accurately reflect
the local time of administrative activity.

### Investigation
- Reviewed domain controller time settings.
- Inspected Windows Time service configuration.
- Checked the configured time synchronization source.
- Reviewed the system time zone.

### Resolution
- Configured the Eastern Standard Time zone.
- Configured an external time synchronization source.
- Verified synchronization using w32tm /query /status.
- Compared event timestamps against administrative activity.

### Validation
Established accurate timestamps for security event
investigation and correlation.

## Incident 003 - Employee Authentication Failure

### Issue
Employee authentication attempts generated failed
logon and Kerberos pre-authentication events.

### Investigation
- Reviewed Windows Security logs.
- Identified Event IDs 4625 and 4771.
- Examined affected employee accounts.
- Reviewed Kerberos failure code 0x18.
- Compared failed and successful authentication activity.

### Findings
Kerberos failure code 0x18 indicated invalid
pre-authentication information, commonly associated
with incorrect credentials.

### Validation
Reviewed successful authentication events to distinguish
successful access from failed authentication attempts.

## Investigation 004 - Security Group Membership Changes

### Scenario
Controlled employee membership changes were performed
against the Finance-Users security group.

### Investigation
- Filtered Windows Security logs for Event IDs 4728 and 4729.
- Identified the initiating Administrator account.
- Identified testemployee as the affected employee.
- Identified Finance-Users as the affected security group.
- Reviewed event timestamps.
- Correlated events with controlled administrative activity.

### Findings
Event ID 4728 confirmed a security group membership addition.

Event ID 4729 confirmed a security group membership removal.

### Outcome
Successfully established an audit trail of employee
access provisioning and removal.

## Security Event Reference

| Event ID | Description | Investigation Purpose |
|---|---|---|
| 4624 | Successful logon | Verify authentication |
| 4625 | Failed logon | Investigate access failures |
| 4728 | Global security group member added | Monitor access provisioning |
| 4729 | Global security group member removed | Monitor access removal |
| 4768 | Kerberos TGT requested | Review ticket authentication |
| 4771 | Kerberos pre-authentication failed | Investigate authentication failures |

## Common Authentication Status Codes

| Code | Meaning |
|---|---|
| 0x0 | Successful Kerberos operation |
| 0x18 | Invalid Kerberos pre-authentication information |

## Standard Security Investigation Workflow

1. Identify the security event.
2. Determine the affected account.
3. Identify the initiating account where applicable.
4. Review timestamps and available source information.
5. Review event status and failure codes.
6. Correlate activity with authorized administrative actions.
7. Determine whether activity requires further investigation.
8. Document findings and escalate when necessary.

## Preventive Measures

- Regularly review security group memberships.
- Enforce least privilege.
- Verify effective audit policy configuration.
- Maintain accurate system time synchronization.
- Monitor repeated authentication failures.
- Require authorization for permission changes.
- Maintain detailed administrative records.

## Technical Skills Demonstrated

- Identity and access troubleshooting
- Advanced security audit configuration
- Windows Security log analysis
- Kerberos authentication investigation
- Security group membership auditing
- Event correlation
- Time synchronization troubleshooting
- Security investigation documentation

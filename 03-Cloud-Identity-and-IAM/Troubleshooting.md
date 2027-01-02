# Cloud Identity & IAM Troubleshooting

Environment: CORPLAB
Department: Cloud Identity & Security Operations
Document Type: Technical Knowledge Base

## Incident 001 - Simulated Employee Account Compromise

### Issue
A controlled account compromise scenario was simulated
using a Microsoft Entra ID employee account.

### Investigation
- Identified the affected employee account.
- Reviewed cloud identity information.
- Reviewed available authentication activity.
- Identified appropriate containment actions.

### Resolution
- Disabled the affected employee account.
- Revoked user sign-in sessions.
- Reviewed corresponding administrative audit events.

### Outcome
Successfully performed and documented identity
incident containment actions.

## Incident 002 - Credential Remediation and Account Recovery

### Issue
The affected employee account required credential
remediation and restoration of authorized access.

### Actions Performed
- Re-enabled the employee account.
- Performed an administrative password reset.
- Completed a subsequent employee password change.
- Reviewed successful authentication activity.

### Validation
Verified successful employee authentication following
credential remediation.

### Lesson Learned
In future incident response scenarios, complete
credential remediation and review authentication
methods before re-enabling the affected account.

## Incident 003 - Cloud Authentication Failure

### Issue
An employee sign-in attempt generated authentication
failure code 50126.

### Investigation
- Opened Microsoft Entra sign-in logs.
- Filtered activity by the affected employee.
- Located the failed authentication event.
- Reviewed the sign-in status and error code.
- Compared successful and failed sign-in activity.

### Findings
Error 50126 indicates invalid username or password
credentials.

### Recommended Troubleshooting
- Verify the employee username.
- Verify account status.
- Confirm the employee is using updated credentials.
- Perform an authorized password reset if necessary.
- Review subsequent authentication activity.

## Investigation 004 - MFA Authentication Validation

### Scenario
Reviewed successful authentication following
employee account recovery.

### Investigation
- Opened the employee's successful sign-in event.
- Reviewed Authentication Details.
- Examined MFA authentication information.
- Identified MFA satisfaction through a token claim.

### Findings
The sign-in record indicated that the MFA requirement
was satisfied through an existing authentication claim.

This does not establish that a new MFA challenge
occurred during the specific sign-in.

### Recommended Validation
- Review registered authentication methods.
- Investigate unauthorized authentication methods.
- Require fresh authentication when appropriate.
- Verify authentication results before incident closure.

## Investigation 005 - Identity Incident Event Correlation

### Scenario
Correlated administrative audit events with employee
authentication activity to establish an incident timeline.

### Investigation
- Reviewed Microsoft Entra audit logs.
- Identified account disablement activity.
- Identified session revocation activity.
- Identified account re-enablement activity.
- Reviewed password reset and password change events.
- Reviewed successful and failed sign-in events.
- Compared event timestamps.

### Outcome
Established an administrative audit trail covering
identity containment, credential remediation,
account recovery, and authentication validation.

## Incident Timeline

All timestamps are Eastern Standard Time.

| Date | Time | Activity |
|---|---|---|
| Nov 25, 2026 | 12:22 AM | Employee account disabled |
| Nov 25, 2026 | 12:27 AM | User sessions revoked |
| Nov 26, 2026 | 12:21 AM | Employee account re-enabled |
| Nov 26, 2026 | 12:23 AM | Administrative password reset |
| Nov 26, 2026 | 12:28 AM | Employee password change |
| Nov 26, 2026 | 12:28 AM | Successful sign-in |
| Nov 26, 2026 | 12:35 AM | Failed sign-in - Error 50126 |

## Cloud Identity Troubleshooting Reference

| Issue | Recommended Action |
|---|---|
| Invalid credentials | Verify username and reset password if authorized |
| Disabled account | Verify account status and restoration authorization |
| Suspected compromise | Disable account and revoke sessions |
| Suspicious authentication method | Investigate and remove if unauthorized |
| Unexpected sign-in activity | Review authentication details and available source information |
| Missing audit events | Review filters, permissions, retention, and licensing |
| Timestamp discrepancies | Verify time zone and event timestamps |

## Standard Identity Investigation Workflow

1. Identify the affected employee account.
2. Review account status and identity properties.
3. Investigate sign-in and audit logs.
4. Identify potentially unauthorized activity.
5. Perform authorized containment actions.
6. Remediate compromised credentials.
7. Review registered authentication methods.
8. Restore authorized employee access.
9. Validate authentication and review subsequent activity.
10. Document findings and close or escalate the incident.

## Preventive Measures

- Enforce least privilege.
- Require appropriate MFA controls.
- Regularly review employee authentication methods.
- Monitor unexpected administrative changes.
- Review unnecessary directory role assignments.
- Investigate repeated authentication failures.
- Revoke sessions during identity incident response.
- Complete credential remediation before restoring access.
- Maintain detailed identity incident documentation.

## Technical Skills Demonstrated

- Microsoft Entra ID troubleshooting
- Cloud identity incident response
- Authentication failure investigation
- Credential remediation
- Session revocation
- MFA authentication analysis
- Cloud audit log investigation
- Sign-in log analysis
- Security event correlation
- Incident timeline documentation

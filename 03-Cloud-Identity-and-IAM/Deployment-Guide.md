# Cloud Identity & IAM Deployment Guide

Environment: CORPLAB
Document Type: Standard Operating Procedure (SOP)
Department: Cloud Identity & Access Management

## 1. Access the Cloud Identity Environment

- Navigate to https://entra.microsoft.com.
- Sign in using an authorized administrative account.
- Verify the correct Microsoft Entra tenant.
- Navigate to Identity > Overview.
- Verify administrative permissions.

## 2. Create a Cloud Employee Account

- Navigate to Identity > Users > All users.
- Select New user > Create new user.
- Enter the employee username and display name.
- Configure a temporary password.
- Configure applicable employee properties.
- Assign approved group memberships and licenses.
- Review and create the account.
- Verify the account is enabled.
- Test employee authentication.

## 3. Review Employee Identity Configuration

- Navigate to Identity > Users > All users.
- Locate the employee account.
- Review account properties.
- Verify account status.
- Review group memberships.
- Review assigned directory roles.
- Review registered authentication methods.
- Confirm access aligns with approved job responsibilities.

## 4. Investigate a Suspected Account Compromise

- Receive an identity security incident report.
- Identify the affected employee account.
- Navigate to the employee's Sign-in logs.
- Review successful and failed authentication attempts.
- Review available source IP addresses and locations.
- Review authentication requirements and methods.
- Review available device and application information.
- Identify potentially unauthorized activity.
- Record relevant timestamps and findings.

## 5. Disable the Compromised Account

- Navigate to Identity > Users > All users.
- Select the affected employee account.
- Open account properties.
- Locate the Account enabled setting.
- Disable the account.
- Save the changes.
- Verify the account is disabled.
- Review the corresponding audit log entry.

## 6. Revoke User Sessions

- Open the affected employee account.
- Select Revoke sessions.
- Confirm the administrative action.
- Review the corresponding audit log entry.
- Record the session revocation timestamp.

Session revocation invalidates refresh tokens but may
not immediately invalidate all existing access tokens.

## 7. Perform Credential Remediation

- Verify employee identity through an approved process.
- Select the affected employee account.
- Select Reset password.
- Generate a secure temporary password.
- Require a password change at the next sign-in.
- Deliver temporary credentials through an approved channel.
- Review registered authentication methods.
- Remove unauthorized authentication methods if identified.
- Require MFA re-registration when appropriate.
- Verify credential remediation before restoring access.

## 8. Restore Employee Access

- Confirm containment and remediation are complete.
- Obtain authorization to restore the account.
- Open the affected employee account.
- Enable the account.
- Save the changes.
- Have the employee complete the required password change.
- Verify successful authentication.
- Review MFA authentication details.
- Verify authorized access where applicable.

## 9. Investigate Cloud Audit Logs

- Navigate to Identity > Monitoring & health > Audit logs.
- Configure the appropriate date range.
- Filter for the affected employee or relevant activity.
- Locate account disablement events.
- Locate session revocation events.
- Locate password reset and password change events.
- Locate account re-enablement events.
- Identify the initiating account.
- Identify the affected employee account.
- Review activity status and timestamps.
- Document the administrative audit trail.

## 10. Investigate Cloud Sign-in Logs

- Navigate to Identity > Monitoring & health > Sign-in logs.
- Filter by the affected employee account.
- Review successful and failed sign-in attempts.
- Select an individual sign-in event.
- Review Basic info.
- Review Authentication Details.
- Review Device info and Location when available.
- Review Conditional Access results when available.
- Investigate authentication failure codes.
- Correlate sign-in activity with administrative actions.

## 11. Authentication Reference

| Result | Meaning |
|---|---|
| Success | Authentication completed successfully |
| Error 50126 | Invalid username or password |
| MFA required | Multi-factor authentication is required |
| MFA satisfied by token claim | Existing authentication claim satisfied the MFA requirement |

A successful sign-in does not necessarily indicate
that a new MFA challenge was performed.

## 12. Incident Documentation

- Record the incident identification number.
- Identify the affected employee account.
- Describe the reported security issue.
- Document investigation findings.
- Record containment actions.
- Record credential remediation actions.
- Record account recovery actions.
- Document authentication validation results.
- Identify remaining security concerns.
- Close or escalate the incident as appropriate.

## 13. Daily Cloud IAM Administration

- Review pending employee access requests.
- Create authorized employee accounts.
- Review account status and group memberships.
- Process authorized password reset requests.
- Review registered authentication methods.
- Investigate employee sign-in issues.
- Disable accounts when authorized.
- Review unnecessary directory role assignments.
- Document identity administration activities.

## 14. Daily Cloud Security Operations

- Review Microsoft Entra audit logs.
- Review successful and failed sign-in activity.
- Investigate unexpected account modifications.
- Investigate potentially suspicious authentication.
- Correlate identity events with approved support tickets.
- Perform authorized incident containment.
- Verify credential remediation and account recovery.
- Document and escalate security incidents.

## Operational Security Guidelines

- Follow the principle of least privilege.
- Use separate administrative and employee accounts.
- Require appropriate authorization for identity changes.
- Reset compromised credentials before restoring access.
- Verify registered authentication methods.
- Protect temporary passwords and employee information.
- Never publish sensitive tenant identifiers or credentials.
- Maintain an accurate administrative audit trail.
- Verify remediation before closing security incidents.

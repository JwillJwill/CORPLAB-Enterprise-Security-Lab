# Enterprise Infrastructure Troubleshooting

Environment: CORPLAB
Department: IT Infrastructure & Technical Support
Document Type: Technical Knowledge Base

## Incident 001 - Virtual Machine Startup Failure

### Issue
Windows Server and Windows 11 virtual machines failed to start due to virtual disk and file-lock errors.

### Investigation
- Inspected VMware Fusion virtual machine files.
- Identified .lck and .vmdk file-related errors.
- Reviewed virtual disk availability and configuration.

### Resolution
- Addressed virtual machine file-lock issues.
- Rebuilt the affected Windows Server virtual machine.
- Reinstalled Windows Server 2022.
- Verified successful system startup.

## Incident 002 - Network Connectivity Failure

### Issue
Windows 11 workstations could not communicate with the domain controller.

### Investigation
- Executed ipconfig /all.
- Tested connectivity using ping.
- Reviewed IPv4 and DNS configurations.
- Inspected VMware Fusion network adapter settings.

### Resolution
- Corrected virtual network adapter configuration.
- Verified compatible network settings.
- Configured client DNS to reference the domain controller.
- Confirmed successful connectivity using ping.

## Incident 003 - Active Directory Deployment Failure

### Issue
Encountered difficulties promoting Windows Server to a domain controller.

### Investigation
- Reviewed installed server roles.
- Verified Active Directory Domain Services installation.
- Attempted domain controller promotion through PowerShell.
- Investigated server configuration errors.

### Resolution
- Rebuilt the Windows Server environment.
- Installed AD DS and DNS Server roles.
- Successfully promoted the server to a domain controller.
- Established the corplab.local domain.

## Incident 004 - Domain Authentication Failure

### Issue
Employee account was unable to authenticate on a domain-joined workstation.

### Investigation
- Verified employee account configuration.
- Reviewed domain membership.
- Checked DNS and network connectivity.
- Investigated applicable Group Policy restrictions.

### Resolution
- Corrected connectivity and configuration issues.
- Reviewed restrictive Group Policy settings.
- Verified successful domain authentication.

## Incident 005 - Group Policy Access Denied

### Issue
Executing gpupdate /force returned a network access denied error.

### Investigation
- Reviewed domain connectivity.
- Inspected DNS configuration.
- Reviewed VMware network adapter settings.
- Investigated Group Policy configuration.

### Resolution
- Corrected virtual network connectivity.
- Verified communication with the domain controller.
- Successfully refreshed Group Policy.
- Reviewed applied policies using gpresult /r.

## Incident 006 - Security Audit Events Not Generated

### Issue
Expected security group membership events were not appearing in Windows Event Viewer.

### Investigation
- Reviewed Windows Security logs.
- Inspected Advanced Audit Policy configuration.
- Reviewed Security Group Management auditing.

### Resolution
- Configured Security Group Management auditing.
- Enabled success and failure auditing.
- Generated controlled group membership changes.
- Verified Event IDs 4728 and 4729.

## Incident 007 - Incorrect Event Log Timestamps

### Issue
Domain controller event timestamps did not reflect the correct local time.

### Investigation
- Reviewed Windows time zone configuration.
- Inspected Windows Time service settings.
- Verified domain controller time synchronization.

### Resolution
- Configured the correct Eastern time zone.
- Configured an external time synchronization source.
- Verified synchronization using w32tm /query /status.
- Confirmed accurate timestamps for security investigations.

## Standard Troubleshooting Methodology

1. Identify the problem.
2. Gather system information.
3. Establish a theory of probable cause.
4. Test the theory.
5. Implement the appropriate solution.
6. Verify full system functionality.
7. Document findings, actions, and results.

## Technical Skills Demonstrated

- Windows Server troubleshooting
- Active Directory administration
- DNS troubleshooting
- Network connectivity diagnostics
- Virtual machine troubleshooting
- Domain authentication
- Group Policy troubleshooting
- Windows security event analysis
- Time synchronization
- Technical documentation

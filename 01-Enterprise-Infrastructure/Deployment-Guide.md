# Enterprise Infrastructure Deployment Guide

Environment: CORPLAB
Document Type: Standard Operating Procedure (SOP)
Department: IT Infrastructure & Systems Administration

## 1. Deploy Virtual Infrastructure

- Install VMware Fusion.
- Download Windows Server 2022 and Windows 11 x64 ISO files.
- Create a Windows Server 2022 virtual machine.
- Create Windows 11 Pro or Enterprise client virtual machines.
- Allocate appropriate CPU, RAM, and disk resources.
- Configure virtual network adapters on the same virtual network.
- Install operating systems and applicable updates.

## 2. Configure Windows Server

- Open Server Manager.
- Navigate to Local Server.
- Rename the server to CORP-DC01.
- Configure a static IPv4 address.
- Configure subnet mask and gateway as appropriate.
- Configure DNS to reference the domain controller's own IP.
- Restart the server.
- Verify configuration using hostname and ipconfig /all.

## 3. Deploy Active Directory and DNS

- Open Server Manager.
- Select Manage > Add Roles and Features.
- Select Role-based or feature-based installation.
- Install Active Directory Domain Services (AD DS).
- Install DNS Server.
- Select Promote this server to a domain controller.
- Select Add a new forest.
- Enter corplab.local as the root domain name.
- Configure the Directory Services Restore Mode password.
- Complete prerequisite checks.
- Install and restart the server.
- Verify domain controller and DNS functionality.

## 4. Configure Organizational Units

- Open Active Directory Users and Computers (ADUC).
- Expand corplab.local.
- Right-click the domain.
- Select New > Organizational Unit.
- Create the following OUs:
  - Employees
  - Finance
  - Workstations
- Organize user and computer objects accordingly.

## 5. Create Employee Accounts

- Open Active Directory Users and Computers.
- Select the appropriate departmental OU.
- Right-click and select New > User.
- Enter employee name and username.
- Configure a temporary password.
- Require password change at next logon.
- Complete account creation.
- Verify the account is enabled.
- Assign approved security group memberships.

## 6. Deploy Employee Workstations

- Create or prepare a Windows 11 virtual machine.
- Rename the workstation using the CORP-WIN11 naming convention.
- Configure the network adapter.
- Configure client DNS to reference CORP-DC01.
- Verify connectivity to the domain controller.
- Verify DNS resolution for corplab.local.
- Open System Properties using sysdm.cpl.
- Navigate to Computer Name > Change.
- Select Domain.
- Enter corplab.local.
- Authenticate using authorized domain credentials.
- Restart the workstation.
- Sign in using a domain employee account.
- Move the computer object into the Workstations OU.

## 7. Configure Group Policy

- Open Group Policy Management Console (GPMC).
- Expand Forest > Domains > corplab.local.
- Identify the appropriate target OU.
- Create a dedicated Group Policy Object (GPO).
- Configure the required user or computer settings.
- Link the GPO to the appropriate OU.
- Test policies against designated test accounts.
- Run gpupdate /force on the client.
- Verify applied policies using gpresult /r.
- Confirm policies do not cause unintended access restrictions.

## 8. Infrastructure Validation

- Verify server and workstation connectivity.
- Verify internal DNS resolution.
- Verify domain controller discovery.
- Verify employee authentication.
- Verify organizational unit placement.
- Verify Group Policy application.
- Review Windows Event Viewer for errors.
- Document configuration changes and test results.

## 9. Essential Administrative Commands

| Command | Purpose |
|---|---|
| hostname | Display computer name |
| ipconfig /all | Display network configuration |
| ping CORP-DC01 | Test server connectivity |
| nslookup corplab.local | Test DNS resolution |
| whoami | Identify authenticated user |
| whoami /groups | Review current security group memberships |
| gpupdate /force | Refresh Group Policy |
| gpresult /r | Review applied Group Policies |
| nltest /dsgetdc:corplab.local | Locate domain controller |
| dcdiag | Check domain controller health |
| w32tm /query /status | Check time synchronization |
| dsa.msc | Open Active Directory Users and Computers |
| gpmc.msc | Open Group Policy Management |
| dnsmgmt.msc | Open DNS Manager |
| eventvwr.msc | Open Event Viewer |
| sysdm.cpl | Open System Properties |

## 10. Daily Systems Administration

- Verify domain controller availability.
- Review server health and event logs.
- Create new employee accounts.
- Deploy and configure employee workstations.
- Process password reset requests.
- Unlock authorized employee accounts.
- Review user and computer OU placement.
- Troubleshoot DNS and authentication issues.
- Verify Group Policy application.
- Document completed tasks and unresolved issues.

## Operational Security Guidelines

- Follow least privilege principles.
- Use separate administrative and employee accounts.
- Test new policies before broader deployment.
- Verify authorization before modifying permissions.
- Never publish credentials or sensitive configuration data.
- Maintain backups and document configuration changes.

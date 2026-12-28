# Project 1 — Enterprise IT Infrastructure

## Project Overview

Designed and deployed a simulated enterprise IT infrastructure using Windows Server 2022, Windows 11, and VMware Fusion. Established a centralized domain environment to support employee account administration, workstation management, network connectivity, and authentication.

## Project Objectives

- Deploy an enterprise Windows Server environment.
- Establish centralized identity management.
- Configure domain-joined employee workstations.
- Implement organizational structures for employee administration.
- Troubleshoot enterprise networking and authentication issues.

## Technologies Used

- VMware Fusion
- Windows Server 2022
- Windows 11
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- DNS
- Group Policy Management Console (GPMC)
- PowerShell
- Windows Event Viewer
- TCP/IP

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Host Machine | Intel-based MacBook |
| Hypervisor | VMware Fusion |
| Domain Controller | CORP-DC01 |
| Domain | corplab.local |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 |
| Primary Workstation | CORP-WIN11-01 |
| Authentication | Active Directory / Kerberos |
| Name Resolution | Internal DNS |

## Implementation Process

### 1. Virtual Infrastructure Deployment

- Installed VMware Fusion.
- Created Windows Server 2022 virtual machine.
- Created Windows 11 client virtual machines.
- Configured virtual network adapters.
- Established server-to-client connectivity.

### 2. Domain Controller Configuration

- Configured server hostname and static IPv4 address.
- Installed Active Directory Domain Services.
- Installed and configured DNS services.
- Promoted Windows Server to a domain controller.
- Established the corplab.local forest and domain.

### 3. Active Directory Administration

- Created Employees, Finance, and Workstations organizational units.
- Created employee user accounts.
- Organized users according to departmental responsibilities.
- Managed computer objects and directory resources.

### 4. Workstation Deployment

- Configured client DNS to reference the domain controller.
- Verified network connectivity using ping and ipconfig.
- Joined Windows 11 workstations to corplab.local.
- Moved computer objects into the Workstations organizational unit.
- Verified successful domain user authentication.

### 5. Group Policy Administration

- Utilized Group Policy Management Console.
- Configured and tested centralized security policies.
- Verified policy application using gpupdate and gpresult.
- Investigated conflicting policies and authentication restrictions.

## Troubleshooting Experience

- Resolved virtual machine disk and installation errors.
- Diagnosed server-to-client connectivity failures.
- Corrected client DNS configuration.
- Resolved domain authentication issues.
- Investigated Group Policy application failures.
- Identified conflicting access restrictions.

## Skills Demonstrated

- Enterprise systems administration
- Windows Server deployment
- Active Directory administration
- DNS configuration
- Virtualization
- Network troubleshooting
- Employee account management
- Workstation deployment
- Group Policy administration
- Technical problem-solving

## Project Outcome

Successfully established a functional enterprise domain environment with centralized user administration, domain-joined workstations, internal DNS resolution, and Group Policy management.

This infrastructure serves as the foundation for subsequent CORPLAB access control, identity security, and security monitoring projects.

## Project Status

Completed — maintained as an ongoing enterprise simulation environment.

## Technical Evidence

### 1. Windows Server 2022 Administration
![Server Manager](Screenshots/01-Server-Manager.png)

### 2. Active Directory Configuration
![Active Directory](Screenshots/01-Active-Directory.png)

### 3. Workstation Organizational Unit
![Workstations](Screenshots/01-Workstations.png)

### 4. DNS Configuration
![DNS Manager](Screenshots/01-DNS-Manager.png)

### 5. Workstation Domain Membership
![Domain Membership](Screenshots/01-Computer-Name.png)

### 6. Domain User Authentication
![Domain Authentication](Screenshots/01-whoami.png)

### 7. Group Policy Configuration
![Group Policy](Screenshots/01-GPO.png)

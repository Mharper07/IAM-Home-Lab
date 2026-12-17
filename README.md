# IAM-Home-Lab
Hands-on Identity and Access Management (IAM) home lab demonstrating Active Directory administration, user provisioning and deprovisioning, Role-Based Access Control (RBAC), security group management, access control, account lifecycle management, NTFS permissions, and PowerShell automation in a Windows Server environment.
# Active Directory & Identity and Access Management (IAM) Home Lab

## The Problem

Organizations need a secure and organized way to manage employee identities, control access to company resources, and protect sensitive information.

This project simulates an enterprise IT environment to demonstrate foundational Identity and Access Management (IAM) practices, including user account administration, access control, and identity lifecycle management.

## What I Built

Built a Windows Server 2025 environment using Oracle VirtualBox to simulate an organization's Active Directory infrastructure.

Implemented the following:

- Installed and configured Active Directory Domain Services (AD DS).
- Created a domain environment (`lab.example.com`).
  ![Domain Environment](Screenshots/01-active-directory-structure.png)
- Designed an Organizational Unit (OU) structure for HR, IT, Finance, and Clinical departments.
  ![Organizational Units](Screenshots/02-organizational-units.png)
- Created and managed employee accounts using Active Directory Users and Computers.
  ![IT Employees](Screenshots/03-it-employees.png)
- Created departmental security groups to implement Role-Based Access Control (RBAC).
  ![Security Groups For Each Department](Screenshots/06-security-groups.png)
- Assigned group-based permissions to departmental folders.
  ![Permissions for HR Department](Screenshots/05-hr-folder-permissions.png)
- Practiced user provisioning and deprovisioning.
  ![User Deprovisioning](Screenshots/08-disabled-account.png)
- Used PowerShell to create user accounts, manage group memberships, retrieve account information, and perform password administration.
  ![Creating Account Using PowerShell](Screenshots/09-tina-user-provisioning.png)
  - Verifying that account is shown in Active Directory Users and Computers.
    ![HR Group Members](Screenshots/04-hr-group-members.png)

## What Broke + The Fix

### VirtualBox Network Configuration
**Issue:** Initially experienced DNS resolution problems while configuring the virtual machine's network settings.

**Fix:** Troubleshot the network adapter and DNS configuration by disabling and enabled the Ethernet to restore connectivity.

### Active Directory Account Visibility
**Issue:** A disabled employee account was no longer appearing under the Employees on Powershell.

**Fix:** Verified that the account is in still in Active derictory by using command: Get-ADUser -Identity "krowland"

### PowerShell Command Formatting
**Issue:** Encountered command syntax errors while creating an Active Directory user through PowerShell.

**Fix:** Corrected the command formatting and successfully provisioned the account using the Active Directory PowerShell module.

## Technologies Used

- Windows Server 2025
- Active Directory Domain Services (AD DS)
- Oracle VirtualBox
- PowerShell
- Active Directory Users and Computers
- NTFS Permissions
- Role-Based Access Control (RBAC)

## Project Status

In Progress – Additional IAM exercises, PowerShell automation, access reviews, and Microsoft Entra ID configurations will be added as the lab develops.

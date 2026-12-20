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




## Day 2 – Identity Lifecycle Management & Access Auditing

### The Problem

In a business environment, employees regularly change departments, require password resets, and leave the organization. These changes require IT and IAM administrators to maintain accurate user accounts and ensure employees have the appropriate level of access.

Without proper account management and access reviews, employees may retain unnecessary permissions or have access that no longer aligns with their job responsibilities.

### What I Built

I expanded my Active Directory lab by simulating common IAM administration tasks using Active Directory Users and Computers (ADUC) and PowerShell.

**1. Password Administration**
- Reset an employee's Active Directory password using PowerShell.
- Configured the account to require a password change at the next logon.
- Verified the password-change requirement using the `pwdLastSet` attribute.
  ![Password Administration](Screenshots/IAM2/02-password-administration.png)
  

**2. Department Transfer**
- Simulated an employee transfer (Beyonce Knowles) from Human Resources to Finance.
- Moved the employee account from the HR OU to the Finance OU.
- Removed the employee from `SG_HR` and added them to `SG_Finance`.
- Updated the employee's Department attribute.
- Verified the updated account information and group memberships.
  ![Department Tranfer](Screenshots/IAM2/01-Department-Transfer.png)
  

**3. Security Group Membership & Access Reviews**
- Retrieved departmental security groups and their members using PowerShell.
- Reviewed employee membership across the four departmental groups.
- Verified that the transferred employee no longer belonged to the previous departmental group.
- Generated a consolidated security group membership report using `Get-ADGroupMember`, `ForEach-Object`, and `Select-Object`.
![Security Group Members](Screenshots/IAM2/04-powershell-access-review.png)

**4. Account Auditing & Deprovisioning**
- Retrieved employee account information and enabled/disabled status.
![Account Auditing](Screenshots/IAM2/05-kellys-account-auditing.png)
  
- Used PowerShell to inspect the `LastLogonDate` attribute and explore account activity auditing.
- Practiced identifying accounts within a specific OU search scope.
![Security Group Members](Screenshots/IAM2/03-Security-group-membership.png)

### What Broke & The Fix

**1. Account Audit Search Scope**

- **Problem:** The initial account audit did not display the disabled employee account.
- **Cause:** The PowerShell command searched only within the Employees OU, while the disabled account had been moved to the separate Disabled Accounts OU.
- **Fix:** Queried the account directly using its username to verify its disabled status.

**2. LastLogonDate Verification**

- **Problem:** The `LastLogonDate` attribute returned a blank value for the employee account being reviewed.
- **Resolution:** Recognized that a blank value does not establish that an account is inactive. It means no recorded timestamp was available for that account in the lab.

**3. PowerShell Reporting**

- **Challenge:** Creating a consolidated report of security group memberships required combining multiple PowerShell commands.
- **Fix:** Used `ForEach-Object` to retrieve members from each departmental security group and `Select-Object` to organize the results into a readable report.

### Skills Demonstrated

- Active Directory Administration
- Identity Lifecycle Management
- Password Administration
- User Transfers and Access Updates
- Role-Based Access Control (RBAC)
- Security Group Management
- PowerShell Reporting
- Access Reviews
- Account Auditing
- User Deprovisioning

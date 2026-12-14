# Azure Lab: Manage Microsoft Entra ID Identities

## Overview
This lab demonstrates foundational identity and access management (IAM) administration in **Microsoft Entra ID** (formerly Azure Active Directory) using the Azure Portal. The objective is to provision internal and external user accounts, organize them into security groups, and establish role-based administrative boundaries for a pre-production testing environment.

* **Lab Reference:** [AZ-104: Manage Microsoft Entra ID Identities](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/tree/master)
* **Module:** Administer Identity
* **Environment:** Microsoft Azure Portal (`portal.azure.com`)

---

## Scenario & Architecture
An organization is building a pre-production lab environment for testing applications and services. To allow incoming engineers to authenticate securely without granting overly broad tenant-level access, identity resources are structured as follows:

* **Tenant Isolation:** Managed within a dedicated Microsoft Entra ID tenant directory.
* **User Provisioning:** Separate onboarding flows for internal staff (`az104-user1`) and external B2B collaborators (Guest user), enriched with metadata (`Job title`, `Department`, `Usage location`) to support future dynamic group rules.
* **Security Grouping:** Centralized access management via an assigned **Security Group** (`IT Lab Administrators`) with delegated group ownership.

---

## Implementation Summary

### 1. Internal User Provisioning (`az104-user1`)
Created a standard internal Entra ID user account configured for an incoming lab engineer:
* **User Principal Name & Display Name:** `az104-user1`
* **Account Status:** Enabled with auto-generated initial password
* **Directory Properties:**
  * **Job Title:** `IT Lab Administrator`
  * **Department:** `IT`
  * **Usage Location:** `United States`

### 2. External B2B User Invitation
Invited an external collaborator as a guest account to support cross-organization administration:
* **User Type:** Guest (B2B Collaboration)
* **Directory Properties:** Assigned matching `IT Lab Administrator` job title, `IT` department, and `United States` usage location, with an automated invitation email dispatched.

### 3. Security Group Creation & Membership Assignment
Configured a centralized security group to manage permissions at scale:
* **Group Type:** `Security`
* **Group Name:** `IT Lab Administrators`
* **Membership Type:** `Assigned` *(Note: Dynamic membership rules based on attributes like `Job title` require an Entra ID Premium P1 or P2 license)*
* **Ownership:** Assigned the primary tenant administrator as group owner.
* **Members Added:** `az104-user1` and the invited external guest user.

---

## Verification & Screenshots


### 1. Entra ID Users Blade (Internal & Guest Users)
Verification showing both `az104-user1` (Member) and the invited external account (Guest) provisioned in the tenant directory:
![Entra ID Users List](./Invitation_from_Azure_for_External_user.jpg)

### 2. Security Group Configuration (`IT Lab Administrators`)
Overview of the `IT Lab Administrators` security group confirming group type, description, and assigned membership mode:
![IT Lab Administrators Group Overview](./Security_Settings.jpg)

### 3. Group Members & Owners Verification
Confirmation that both the internal user and guest user are active members, with delegated ownership properly assigned:

![Group Members and Owners](./Created_group_and_added_users.jpg)

---

## Key Takeaways
* **Tenants & Directory Boundaries:** A Microsoft Entra ID tenant provides an isolated identity boundary for managing internal members, B2B guests, and enterprise applications.
* **Internal vs. Guest Accounts:** Internal accounts represent native organizational identities, while B2B guest accounts allow external collaborators to authenticate with their existing credentials under scoped permissions.
* **Security Groups vs. Microsoft 365 Groups:** **Security groups** are used strictly for managing access to Azure resources and applications (RBAC), whereas Microsoft 365 groups are geared toward collaboration tools (Teams, SharePoint, shared mailboxes).
* **Static vs. Dynamic Membership:** While `Assigned` groups require manual membership updates, `Dynamic` groups automate membership based on user/device attributes (such as `Department` or `Job Title`), reducing administrative overhead in production environments (requires Entra ID P1/P2).
# Enterprise Hybrid Identity & Entra Join Lab (Hyper-V & Microsoft Entra ID)

## Project Overview
This project demonstrates the end-to-end deployment of a **Hybrid Identity Infrastructure** bridging an on-premises **Active Directory Domain Services (AD DS)** environment (`Lab-test.local`) with **Microsoft Entra ID** (formerly Azure AD). 

Building on a multi-subnet Hyper-V network topology, this lab implements routable User Principal Name (UPN) suffixes, automated directory synchronization via **Microsoft Entra Connect**, Password Hash Synchronization (PHS), Seamless Single Sign-On (SSO), and **Hybrid Microsoft Entra Join** for domain-joined endpoints.

---

## Architecture Overview

![Design](Images/Hybrid-Entra-Network-Architecture.png)

---

### Core Components
* **On-Premises Domain:** `Lab-test.local` (Hosted on `DC01` inside `VLAN 30`)
* **Cloud Tenant:** Microsoft Entra ID (`*.onmicrosoft.com`)
* **Sync Engine:** Microsoft Entra Connect (Password Hash Sync + Seamless SSO)
* **Managed Endpoint:** `Client01` (Windows 10/11 Enterprise, `VLAN 10`)

---

## Implementation Phases

### Phase 1: Cloud Tenant & Local UPN Suffix Preparation
Because `.local` domains are non-routable on the public internet, an alternative routable UPN suffix matching the verified Microsoft Entra ID domain was added to the on-premises Active Directory forest.

1. **Entra ID Configuration:** Created a dedicated cloud Global Administrator account to authorize directory synchronization.
2. **Active Directory Domains and Trusts:** Added the `.onmicrosoft.com` domain as an Alternative UPN Suffix on `DC01`.
3. **Hybrid OU Structure:** Created a dedicated `Hybrid-Users` Organizational Unit (OU) to isolate synced objects and configured test user accounts to use the routable UPN suffix.

![Setup](Images/images01-upn-suffix.PNG)

---

### Phase 2: Microsoft Entra Connect Deployment & Directory Sync
**Microsoft Entra Connect** was deployed on `DC01` using a customized installation to maintain granular control over synchronization scope and authentication methods.

1. **Sign-In Method:** Configured **Password Hash Synchronization (PHS)** alongside **Seamless Single Sign-On (SSO)** so users can authenticate to cloud resources using their on-premises credentials.
2. **OU Filtering:** Scoped synchronization strictly to the `Hybrid-Users` OU to prevent unnecessary system or service accounts from syncing to the cloud.
3. **Scheduler Verification:** Verified active background synchronization cycles using PowerShell (`Get-ADSyncScheduler` and `Start-ADSyncSyncCycle -PolicyType Delta`).

![Setup](Images/images02-entra-connect-complete.PNG)


![Setup](Images/images03-entra-synced-users.PNG)

---

### Phase 3: Hybrid Microsoft Entra Join Configuration
To enable dual-state identity management (simultaneous on-premises Group Policy and cloud registration), **Hybrid Microsoft Entra Join** was configured across the forest.

1. **Service Connection Point (SCP):** Configured the SCP in Active Directory via the Entra Connect *Configure device options* wizard, pointing domain-joined devices to the Microsoft Entra tenant.
2. **Device Object Sync:** Moved `Client01` into the synced `Hybrid-Objects-sync` OU so its computer object synchronized to Entra ID prior to device registration.
3. **Scheduled Task Execution:** Triggered the `Automatic-Device-Join` Windows scheduled task on `Client01` to complete cloud registration.

![Setup](Images/images04.2-hybrid-join-status.PNG)

---

### Phase 4: Zero-Trust Baseline (Security Defaults & MFA Auditing)
To enforce strong identity verification without requiring premium licensing, **Security Defaults** were enabled across the Entra tenant to mandate Multi-Factor Authentication (MFA) and block legacy authentication protocols.

1. **Tenant Hardening:** Activated **Security Defaults** under *Entra ID -> Overview -> Properties*.
2. **MFA Enrollment:** Simulated an external login from an untrusted device using synced user `Admin@mata14120gmail.onmicrosoft.com`, triggering mandatory **Microsoft Authenticator** registration.
3. **Sign-In Log Auditing:** Audited the authentication event in the Entra *Sign-in logs* blade to verify token issuance and MFA enforcement.

![Setup](Images/05-mfa-signin-logs.PNG)

---

### Phase 5: Identity Governance (RBAC & Least Privilege)
To uphold the **Principle of Least Privilege**, administrative duties were delegated using built-in Entra Role-Based Access Control (RBAC) rather than granting full Global Administrator rights to support staff.

1. **Tiered Admin Provisioning:** Created a dedicated cloud technician account (`Helpdesk@mata14120gmail.onmicrosoft.com`) and assigned the scoped **Helpdesk Administrator** role.
2. **Privilege Boundary Testing:** Verified that the Helpdesk account can reset passwords for standard synced users (`Ginette`), while administrative actions (password resets, deletions, and role changes) remain strictly blocked/grayed out on privileged Global Administrator accounts (`Admin`) .

![Setup](Images/06-rbac-role-assignment.PNG)


![Setup](Images/07-least-privilege-verification.PNG)
---

## Verification & Diagnostics

### Endpoint Join State Verification (`dsregcmd /status`)
Running `dsregcmd /status` from an elevated Command Prompt on `Client01` confirmed successful dual-state registration and healthy connectivity to Microsoft's Device Registration Service (DRS):

* **`AzureAdJoined : YES`** (Device is registered in Microsoft Entra ID)
* **`DomainJoined : YES`** (Device remains joined to `LAB-TEST` on-premises AD)
* **`AD Connectivity & DRS Discovery Tests : PASS`**

![Design](Images/images04.1-hybrid-join-status.PNG)

---

## Key Troubleshooting Takeaways
* **Sync-Join Timing (`error_missing_device`):** During initial registration, `Client01` returned HTTP 400 (`The device object by the given id is not found`). Moving the computer object into the synced OU and running a manual Delta Sync resolved the dependency and allowed registration to complete.
* **Unmanaged Device Status:** In the Entra portal overview, `Client01` appears under *Unmanaged devices* because Mobile Device Management (Microsoft Intune) is not assigned, confirming that cloud identity registration is active independently of MDM enrollment.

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

> **[PLACE SCREENSHOT HERE: Active Directory Domains and Trusts showing the added Alternative UPN Suffix]**
> *Filename recommendation: `images/01-upn-suffix.png`*

---

### Phase 2: Microsoft Entra Connect Deployment & Directory Sync
**Microsoft Entra Connect** was deployed on `DC01` using a customized installation to maintain granular control over synchronization scope and authentication methods.

1. **Sign-In Method:** Configured **Password Hash Synchronization (PHS)** alongside **Seamless Single Sign-On (SSO)** so users can authenticate to cloud resources using their on-premises credentials.
2. **OU Filtering:** Scoped synchronization strictly to the `Hybrid-Users` OU to prevent unnecessary system or service accounts from syncing to the cloud.
3. **Scheduler Verification:** Verified active background synchronization cycles using PowerShell (`Get-ADSyncScheduler` and `Start-ADSyncSyncCycle -PolicyType Delta`).

> **[PLACE SCREENSHOT HERE: Microsoft Entra Connect configuration complete screen]**
> *Filename recommendation: `images/02-entra-connect-complete.png`*

> **[PLACE SCREENSHOT HERE: Entra Admin Center 'All users' blade showing synced local AD users with 'On-premises sync enabled: Yes']**
> *Filename recommendation: `images/03-entra-synced-users.png`*

---

### Phase 3: Hybrid Microsoft Entra Join Configuration
To enable dual-state identity management (simultaneous on-premises Group Policy and cloud registration), **Hybrid Microsoft Entra Join** was configured across the forest.

1. **Service Connection Point (SCP):** Configured the SCP in Active Directory via the Entra Connect *Configure device options* wizard, pointing domain-joined devices to the Microsoft Entra tenant.
2. **Device Object Sync:** Moved `Client01` into the synced `Hybrid-Users` OU so its computer object synchronized to Entra ID prior to device registration.
3. **Scheduled Task Execution:** Triggered the `Automatic-Device-Join` Windows scheduled task on `Client01` to complete cloud registration.

> **[PLACE SCREENSHOT HERE: Microsoft Entra Admin Center 'All devices' blade showing Client01 with Join Type 'Microsoft Entra hybrid joined' and a valid Registered timestamp]**
> *Filename recommendation: `images/04-entra-hybrid-devices.png`*

---

## Verification & Diagnostics

### Endpoint Join State Verification (`dsregcmd /status`)
Running `dsregcmd /status` from an elevated Command Prompt on `Client01` confirmed successful dual-state registration and healthy connectivity to Microsoft's Device Registration Service (DRS):

* **`AzureAdJoined : YES`** (Device is registered in Microsoft Entra ID)
* **`DomainJoined : YES`** (Device remains joined to `LAB-TEST` on-premises AD)
* **`AD Connectivity & DRS Discovery Tests : PASS`**

> **[PLACE SCREENSHOT HERE: Command Prompt on Client01 showing 'dsregcmd /status' output with AzureAdJoined: YES and DomainJoined: YES]**
> *Filename recommendation: `images/05-dsregcmd-status.png`*

---

## Key Troubleshooting Takeaways
* **Sync-Join Timing (`error_missing_device`):** During initial registration, `Client01` returned HTTP 400 (`The device object by the given id is not found`). Moving the computer object into the synced OU and running a manual Delta Sync resolved the dependency and allowed registration to complete.
* **Unmanaged Device Status:** In the Entra portal overview, `Client01` appears under *Unmanaged devices* because Mobile Device Management (Microsoft Intune) is not assigned—confirming that cloud identity registration is active independently of MDM enrollment.

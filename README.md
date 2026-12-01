# Enterprise Hybrid Identity & Entra Join Lab (Hyper-V & Microsoft Entra ID)

## Project Overview
This project demonstrates the end-to-end deployment of a **Hybrid Identity Infrastructure** bridging an on-premises **Active Directory Domain Services (AD DS)** environment (`Lab-test.local`) with **Microsoft Entra ID** (formerly Azure AD). 

Building on a multi-subnet Hyper-V network topology, this lab implements routable User Principal Name (UPN) suffixes, automated directory synchronization via **Microsoft Entra Connect**, Password Hash Synchronization (PHS), Seamless Single Sign-On (SSO), and **Hybrid Microsoft Entra Join** for domain-joined endpoints.

---

## Architecture Overview

![Design](Images/Hybrid-Entra-Network-Architecture.png)

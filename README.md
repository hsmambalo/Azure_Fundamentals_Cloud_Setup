# AZ-900 - Azure Fundamentals - Cloud Setup for Small Hospital
By Harold Mambalo | Microsoft Data Science Skills Programme - AZ-900
GitHub: github.com/hsmambalo

## Goal
Move a small hospital from a server in a back room to Microsoft Azure Cloud.
Fixes: No more server crashes, no more lost data, pay only for what you use.

## What I Designed

### 1. Resource Group
Name: `Hospital-RG`
Location: South Africa North (Johannesburg)
Why: All hospital resources in one box, easy to manage, easy to delete.

### 2. Services I Would Create

| Service | What It Does | Why Hospital Needs It |
| --- | --- | --- |
| Azure SQL Database | Stores Patients, Admissions, Treatments | Replaces old server, always backed up |
| Azure Blob Storage | Stores scans, X-rays, PDFs | Cheap storage for big files |
| Azure App Service | Hosts hospital admin website | Nurses access from any PC |
| Azure Key Vault | Stores passwords safely | No passwords in Excel |
| Microsoft Entra ID (Azure AD) | Login for staff | Only nurses/doctors can login, MFA on |

### 3. Security - Fix Focused
- MFA ON for all staff - No MFA = No login
- Backup ON - Automatic daily backup, 7 days retention
- Firewall - Only hospital IP can access SQL
- Roles: Nurse = Read Only, Doctor = Read/Write, Admin = Full

### 4. Cost Estimate - Pay As You Go (Example)

| Service | Monthly Cost (Est) |
| --- | --- |
| Azure SQL - Basic Tier | R250 |
| Blob Storage 100GB | R40 |
| App Service - Basic | R300 |
| Key Vault | R20 |
| TOTAL | ~R610 / month |

Cheaper than buying a server for R30,000 + aircon + IT guy to fix it.

### 5. What Happens If Server Crashes?
Old Way: Hospital stops, data lost.
Azure Way: Microsoft restores backup in minutes. Hospital keeps working.

## What I Learned in AZ-900
- Cloud = Rent Microsoft's computer, don't buy your own
- IaaS vs PaaS vs SaaS: IaaS = Rent server, PaaS = Rent platform (Azure SQL), SaaS = Rent software (Office 365)
- Pay As You Go, Resource Groups, Regions, Availability, Security

## Tools
Azure Portal, Azure Cost Calculator, GitHub

## Status
COMPLETED Dec 2026 - AZ-900 Practical Project

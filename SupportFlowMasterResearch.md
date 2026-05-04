<a id="top"></a>

# SupportFlowMaster Research Guide

> 🔵 **Use pattern**  
> Start with scope, capture evidence, prove state from the source of authority, make one controlled change, validate, then document cause and prevention.


## Table Of Contents

[Start Here / How To Use This Guide](#start-here-how-to-use-this-guide)

- [1. Operating Model](#1-operating-model)
  - [Level 2 Triage And Escalation Rules](#level-2-triage-and-escalation-rules)
  - [Initial Triage Template](#initial-triage-template)
  - [Severity Model](#severity-model)
- [2. Graph-First Admin Model](#2-graph-first-admin-model)
  - [Why This Matters](#why-this-matters)
  - [Connect Pattern](#connect-pattern)
  - [When No Cmdlet Exists](#when-no-cmdlet-exists)
  - [Graph-First Decision Tree](#graph-first-decision-tree)
- [3. Identity And Access](#3-identity-and-access)
  - [Symptoms](#symptoms)
  - [First Questions](#first-questions)
  - [Graph-First Flow](#graph-first-flow)
  - [Identity Commands](#identity-commands)
  - [Conditional Access Flow](#conditional-access-flow)
  - [Conditional Access Mobile Pattern](#conditional-access-mobile-pattern)
  - [Entra Audit And Risk Proof](#entra-audit-and-risk-proof)
  - [MFA And Authentication Methods](#mfa-and-authentication-methods)
  - [App Registration / Enterprise App Graph Proof](#app-registration-enterprise-app-graph-proof)
  - [Identity Governance Graph Proof](#identity-governance-graph-proof)
  - [On-Prem AD Checks](#on-prem-ad-checks)
- [4. Microsoft 365 Admin](#4-microsoft-365-admin)
  - [Graph-First Tenant Health Flow](#graph-first-tenant-health-flow)
  - [License And Service Plan Flow](#license-and-service-plan-flow)
- [5. Exchange Online](#5-exchange-online)
  - [Mail Flow Troubleshooting](#mail-flow-troubleshooting)
  - [Header Authentication Review](#header-authentication-review)
  - [Graph Message Trace](#graph-message-trace)
  - [Graph Mailbox And Calendar Proof](#graph-mailbox-and-calendar-proof)
  - [Purview Audit / Mailbox Audit Proof](#purview-audit-mailbox-audit-proof)
  - [Exchange PowerShell Fallback](#exchange-powershell-fallback)
  - [Hidden Forwarding / Autodiscover Flow](#hidden-forwarding-autodiscover-flow)
  - [Outlook Client / Profile / Search Flow](#outlook-client-profile-search-flow)
- [6. SharePoint And OneDrive](#6-sharepoint-and-onedrive)
  - [Access Flow](#access-flow)
  - [OneDrive Sync Scope Flow](#onedrive-sync-scope-flow)
  - [SharePoint Graph Research Paths](#sharepoint-graph-research-paths)
- [7. Teams](#7-teams)
  - [Teams Flow](#teams-flow)
  - [Teams Calendar / Room / Media Flow](#teams-calendar-room-media-flow)
  - [Teams Graph Research Paths](#teams-graph-research-paths)
- [8. Endpoint And Intune](#8-endpoint-and-intune)
  - [Universal Endpoint Flow](#universal-endpoint-flow)
  - [Graph/Intune Flow](#graphintune-flow)
  - [Autopilot / Win32 App / Compliance Drift Flow](#autopilot-win32-app-compliance-drift-flow)
  - [User Endpoint / Peripheral / Company Portal Flow](#user-endpoint-peripheral-company-portal-flow)
  - [Cloud Autopilot Secure CIS Build Standard](#cloud-autopilot-secure-cis-build-standard)
  - [Windows Update / Autopatch Graph Evidence](#windows-update-autopatch-graph-evidence)
  - [Windows 365 / Cloud PC Graph Evidence](#windows-365-cloud-pc-graph-evidence)
  - [Windows LAPS / Local Admin Recovery](#windows-laps-local-admin-recovery)
  - [BitLocker Recovery Key Flow](#bitlocker-recovery-key-flow)
  - [Endpoint Commands](#endpoint-commands)
- [9. Windows Server](#9-windows-server)
  - [Server Down Flow](#server-down-flow)
  - [Service Failure Flow](#service-failure-flow)
  - [File Share / Permission / Deleted Item Flow](#file-share-permission-deleted-item-flow)
- [10. Active Directory](#10-active-directory)
  - [AD Health Flow](#ad-health-flow)
  - [Kerberos / Secure Channel / GPO Flow](#kerberos-secure-channel-gpo-flow)
  - [Domain Trust / Token Bloat Proof](#domain-trust-token-bloat-proof)
  - [Active Directory Commands](#active-directory-commands)
- [11. DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services)
  - [DNS Client Flow](#dns-client-flow)
  - [DNS Server Flow](#dns-server-flow)
  - [Split-Brain / Resolver Path Flow](#split-brain-resolver-path-flow)
  - [DHCP Flow](#dhcp-flow)
  - [DNS Propagation / Registrar Flow](#dns-propagation-registrar-flow)
- [12. Networking And Firewalls](#12-networking-and-firewalls)
  - [Network Ladder](#network-ladder)
  - [Network Commands](#network-commands)
  - [Common Causes](#common-causes)
  - [Wi-Fi / 802.1X / ISP Evidence Flow](#wi-fi-8021x-isp-evidence-flow)
  - [Meraki Flow](#meraki-flow)
- [13. VPN And Remote Users](#13-vpn-and-remote-users)
  - [VPN Flow](#vpn-flow)
  - [Always On VPN / Remote Access](#always-on-vpn-remote-access)
  - [RDP / Remote Server Access Path](#rdp-remote-server-access-path)
- [14. Printers And Print Servers](#14-printers-and-print-servers)
  - [Printer Flow](#printer-flow)
  - [Universal Print Graph Evidence](#universal-print-graph-evidence)
  - [Print Server Commands](#print-server-commands)
  - [Vanishing Print Job Flow](#vanishing-print-job-flow)
- [15. Backups Veeam](#15-backups-veeam)
  - [Failed Job Flow](#failed-job-flow)
  - [Restore Assurance Flow](#restore-assurance-flow)
  - [Veeam Commands](#veeam-commands)
- [16. Backups Datto](#16-backups-datto)
  - [Failed Backup Flow](#failed-backup-flow)
- [17. Patching Syxsense](#17-patching-syxsense)
  - [Patch Failure Flow](#patch-failure-flow)
  - [vRep Network Checks](#vrep-network-checks)
  - [Windows Patch Commands](#windows-patch-commands)
- [18. Security SentinelOne](#18-security-sentinelone)
  - [Alert Flow](#alert-flow)
  - [Enforcement Drift Flow](#enforcement-drift-flow)
  - [Agent Offline Flow](#agent-offline-flow)
  - [Microsoft Defender / XDR Graph Correlation](#microsoft-defender-xdr-graph-correlation)
- [19. Security ThreatLocker](#19-security-threatlocker)
  - [Blocked App Flow](#blocked-app-flow)
  - [Invisible Blocking / Policy Precedence Flow](#invisible-blocking-policy-precedence-flow)
  - [Ringfencing Flow](#ringfencing-flow)
  - [Agent Connection Flow](#agent-connection-flow)
- [20. Credential And Admin Access Handling](#20-credential-and-admin-access-handling)
  - [Safe Admin Flow](#safe-admin-flow)
  - [Graph/PIM Research](#graphpim-research)
  - [Break-Glass Checklist](#break-glass-checklist)
  - [Account Lockout / Stale Credential Flow](#account-lockout-stale-credential-flow)
  - [Service Credential Rotation Flow](#service-credential-rotation-flow)
- [21. Performance Troubleshooting](#21-performance-troubleshooting)
  - [Performance Flow](#performance-flow)
  - [File / SMB / Hosted Session Performance Flow](#file-smb-hosted-session-performance-flow)
  - [Performance Commands](#performance-commands)
- [22. Outage Response](#22-outage-response)
  - [Outage Command Structure](#outage-command-structure)
  - [Outage Flow](#outage-flow)
  - [Monitoring-Green Outage Flow](#monitoring-green-outage-flow)
  - [Timeline Format](#timeline-format)
  - [Graph Evidence Bridge](#graph-evidence-bridge)
- [23. Root Cause Analysis](#23-root-cause-analysis)
  - [RCA Template](#rca-template)
  - [Evidence Checklist](#evidence-checklist)
  - [Root Cause Categories](#root-cause-categories)
- [24. Client Communication Templates](#24-client-communication-templates)
  - [First Response](#first-response)
  - [Waiting On User](#waiting-on-user)
  - [Outage Update](#outage-update)
  - [Closure](#closure)
- [25. Daily Weekly Monthly Checks](#25-daily-weekly-monthly-checks)
  - [Daily](#daily)
  - [Weekly](#weekly)
  - [Monthly](#monthly)
- [26. Command Reference](#26-command-reference)
  - [Graph](#graph)
  - [Windows Endpoint](#windows-endpoint)
  - [Networking](#networking)
  - [Secure Channel And Kerberos](#secure-channel-and-kerberos)
  - [Active Directory](#active-directory)
  - [Autopilot Intune IME](#autopilot-intune-ime)
  - [Exchange Trace And Forwarding](#exchange-trace-and-forwarding)
  - [App Registration And Consent](#app-registration-and-consent)
  - [Identity Governance](#identity-governance)
  - [Defender XDR And BitLocker](#defender-xdr-and-bitlocker)
  - [Purview And Secure Score](#purview-and-secure-score)
  - [Universal Print](#universal-print)
  - [Teams Call Records](#teams-call-records)
  - [RDS FSLogix Session Performance](#rds-fslogix-session-performance)
  - [Services Printing Security Logs](#services-printing-security-logs)
- [27. MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation)
  - [Supported MSP Stack](#supported-msp-stack)
  - [Escalation Evidence Pattern](#escalation-evidence-pattern)
  - [Quick Reference URLs](#quick-reference-urls)
  - [Approved Apps And Install Sources](#approved-apps-and-install-sources)
  - [LOB App Outage Flow](#lob-app-outage-flow)
  - [QuickBooks Escalation](#quickbooks-escalation)
  - [AutoCAD / Bluebeam Escalation](#autocad-bluebeam-escalation)
  - [SQL-Backed App Flow](#sql-backed-app-flow)
  - [SSO / App Provisioning Flow](#sso-app-provisioning-flow)
  - [RDS / Citrix / VMware Hosted App Flow](#rds-citrix-vmware-hosted-app-flow)
  - [Email Security Layer Flow](#email-security-layer-flow)
  - [SaaS / Vendor Escalation Evidence Flow](#saas-vendor-escalation-evidence-flow)
  - [Scenario-Driven Quick Checks](#scenario-driven-quick-checks)
  - [Compliance-Aware Escalation Notes](#compliance-aware-escalation-notes)
  - [Purview / Compliance Graph Proof](#purview-compliance-graph-proof)
  - [Coverage Watchlist](#coverage-watchlist)
- [28. Source Map](#28-source-map)
  - [Microsoft Graph And M365](#microsoft-graph-and-m365)
  - [Windows Server And Client](#windows-server-and-client)
  - [Vendor / Stack Sources](#vendor-stack-sources)
- [29. Index](#29-index)

---

## Start Here / How To Use This Guide

This guide is written for Level 2 troubleshooting and escalation prep. Start with the triage template, identify the likely failure domain, gather authoritative evidence, then jump to the matching section flow. Use commands and Graph examples to prove state before changing state.

Escalate when the issue is business-wide, security-sensitive, compliance-sensitive, destructive, privilege-related, or blocked by missing access. Escalations should include scope, impact, exact error text, timestamps, affected users/devices/services, recent changes, source logs checked, and the current rollback or workaround.

All sample values are placeholders. Replace `user@domain.com`, `domain.local`, `dc01.domain.local`, `domain\adminuser`, `{auditLogQueryId}`, and `<sha256>` with approved client-specific values when working a ticket. Do not paste real secrets, tokens, passwords, BitLocker recovery keys, PHI, PCI data, CJIS data, or unnecessary client-sensitive details into this shared document.

[Back to top](#top)

---

# 1. Operating Model

## Level 2 Triage And Escalation Rules

1. Define scope before changing anything.
2. Capture exact error text, timestamps, affected user/device/service, and last known good state.
3. Split the failure domain: user, device, app, identity, network, server/service, cloud/vendor, policy/security tool.
4. Check authoritative logs before guessing.
5. Make one change at a time.
6. Know rollback before applying a risky change.
7. Validate with the user or service owner.
8. Document the cause, fix, source, and prevention.

## Initial Triage Template

```md
Client:
User:
Device:
Issue:
Started:
Scope:
Impact:
Recent changes:
Exact error:
Affected services:
Known workaround:
Business impact:
Ticket links:
Source/log checked:
```

## Severity Model

| Severity | Meaning | Example |
| -------- | -------- | -------- |
| Sev 1 | Business down | Tenant email outage, ransomware, line-of-business app down |
| Sev 2 | Department down | VPN down for many users, file server down |
| Sev 3 | Single-user critical | Executive cannot access email or ERP |
| Sev 4 | Normal issue | Printer issue, slow PC, application error |
| Sev 5 | Request | Access change, install request, documentation update |

Cross-links: [Outage Response](#22-outage-response), [Root Cause Analysis](#23-root-cause-analysis), [Client Communication Templates](#24-client-communication-templates)

[Back to top](#top)

---

# 2. Graph-First Admin Model

## Why This Matters

For Microsoft 365 and Entra work, Graph should be the default research and automation layer because it gives one API surface for users, groups, licenses, service health, sign-ins, authentication methods, Conditional Access policies, Intune, SharePoint, OneDrive, and Exchange message trace. Microsoft Graph PowerShell is a wrapper over the Graph APIs and supports least-privilege permission consent.  
Source: https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview?view=graph-powershell-1.0

## Connect Pattern

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
Connect-MgGraph -Scopes `
  "User.Read.All",`
  "Group.Read.All",`
  "Directory.Read.All",`
  "AuditLog.Read.All",`
  "Policy.Read.All",`
  "UserAuthenticationMethod.Read.All",`
  "ServiceHealth.Read.All",`
  "DeviceManagementManagedDevices.Read.All",`
  "DeviceManagementConfiguration.Read.All"

Get-MgContext
```

Source: https://learn.microsoft.com/en-us/powershell/microsoftgraph/get-started?view=graph-powershell-1.0  
Source: https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/connect-mggraph?view=graph-powershell-1.0

## When No Cmdlet Exists

Use `Invoke-MgGraphRequest` for REST endpoints that are new, beta, or not wrapped cleanly by a cmdlet.

```powershell
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/me"
```

Source: https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/invoke-mggraphrequest?view=graph-powershell-1.0

## Graph-First Decision Tree

```md
1. Is this Microsoft 365 / Entra / Intune / Exchange Online / SharePoint / Teams?
2. Check Microsoft 365 service health through Graph.
3. Check user, license, group, role, and sign-in state through Graph.
4. Check workload-specific data:
   - Exchange: message trace.
   - Intune: managed device and compliance.
   - SharePoint/OneDrive: site, drive, permissions.
   - Conditional Access: policy list and sign-in log result.
5. Use portal only when Graph does not expose the needed action, visualization, or logs.
6. Document the exact Graph endpoint/cmdlet used.
```

Cross-links: [Identity And Access](#3-identity-and-access), [Microsoft 365 Admin](#4-microsoft-365-admin), [Exchange Online](#5-exchange-online), [Endpoint And Intune](#8-endpoint-and-intune)

[Back to top](#top)

---

# 3. Identity And Access

## Symptoms

- User cannot sign in.
- MFA prompt loops or fails.
- Conditional Access blocks access.
- Account locked, disabled, risky, or missing group/license.
- Admin access is unavailable or over-privileged.

## First Questions

```md
User UPN:
App/service:
Browser/app/device:
Network/location:
Exact failure time:
Error/correlation ID:
Recently changed password/MFA/device?
```

## Graph-First Flow

1. Get user object and account state.
2. Check assigned licenses and service plans.
3. Review recent sign-ins.
4. Review Conditional Access result in sign-in logs.
5. List authentication methods.
6. Check group membership and app access.
7. Check privileged role assignments or PIM state if admin access is involved.
8. Pull Entra audit logs when the ticket asks who changed a user, group, app, device, role, policy, or credential.

## Identity Commands

```powershell
Connect-MgGraph -Scopes "User.Read.All","Directory.Read.All","AuditLog.Read.All","UserAuthenticationMethod.Read.All","Policy.Read.All","IdentityRiskyUser.Read.All","Application.Read.All"

Get-MgUser -UserId user@domain.com -Property Id,DisplayName,UserPrincipalName,AccountEnabled,UserType,AssignedLicenses

Get-MgUserLicenseDetail -UserId user@domain.com

Get-MgAuditLogSignIn -Filter "userPrincipalName eq 'user@domain.com'" -Top 10

Get-MgAuditLogDirectoryAudit -Filter "activityDateTime ge 2026-05-01T00:00:00Z" -Top 25

Get-MgUserAuthenticationMethod -UserId user@domain.com

Get-MgUserMemberOf -UserId user@domain.com

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/namedLocations"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityProtection/riskyUsers"
```

## Conditional Access Flow

1. In sign-in logs, locate the failed sign-in by user, time, correlation ID, or app.
2. Review the Conditional Access tab/result for the event.
3. Identify the policy that applied, grant controls required, and unmet condition.
4. Check whether the policy scope includes all users, all apps, guests, service accounts, or break-glass accounts.
5. Check named locations, trusted networks, country conditions, authentication strengths, device filters, and excluded emergency accounts.
6. Use What If in Entra admin center when validating policy logic.
7. Change policy in report-only first when possible.

## Conditional Access Mobile Pattern

If only mobile apps fail while desktop apps work, compare platform, client app, device compliance, app protection policy, and sign-in log result details. Avoid accidentally requiring both a compliant device and app protection unless the tenant design intentionally supports that path for the app and enrollment model.

Source: https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access  
Source: https://learn.microsoft.com/en-us/graph/api/signin-list?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/conditionalaccesspolicy
Source: https://learn.microsoft.com/en-us/graph/api/conditionalaccessroot-list-namedlocations?view=graph-rest-1.0

## Entra Audit And Risk Proof

Use this when the question is "who changed it?", "when did the app/role/group/policy change?", or "is this user risky?". Directory audit logs cover many Entra changes, including user, app, device, group, PIM, access review, identity protection, and password-management events. Risky user APIs require Entra ID P2 and are governed by Entra data retention.

```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All","IdentityRiskyUser.Read.All","Directory.Read.All"

Get-MgAuditLogDirectoryAudit -Filter "activityDateTime ge 2026-05-01T00:00:00Z" -Top 50
Get-MgAuditLogDirectoryAudit -Filter "initiatedBy/user/userPrincipalName eq 'admin@domain.com'" -Top 25
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityProtection/riskyUsers"
```

Source: https://learn.microsoft.com/en-us/graph/api/directoryaudit-list?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/azure-ad-auditlog-overview?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/riskyuser?view=graph-rest-1.0

## MFA And Authentication Methods

Graph can list and manage user authentication methods such as Microsoft Authenticator, FIDO2 keys, certificate-based authentication, OATH tokens, Temporary Access Pass, SMS, voice, and password. For broad MFA audits, Microsoft recommends authentication method registration and usage reporting APIs instead of looping through every user authentication method where possible.

Source: https://learn.microsoft.com/en-us/graph/authenticationmethods-get-started  
Source: https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethods-overview?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.signins/get-mguserauthenticationmethod?view=graph-powershell-1.0

## App Registration / Enterprise App Graph Proof

Use this when SSO, SCIM, API access, app consent, expired secrets, or unexpected OAuth permissions are in scope. Prove both sides: the application object stores app registration settings, while the service principal represents the enterprise app in the tenant.

```powershell
Connect-MgGraph -Scopes "Application.Read.All","Directory.Read.All","AuditLog.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/applications?`$filter=displayName eq 'App Name'"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals?`$filter=displayName eq 'App Name'"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals/{service-principal-id}/appRoleAssignedTo"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals/{service-principal-id}/appRoleAssignments"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals/{service-principal-id}/oauth2PermissionGrants"
```

Check owners, redirect URIs, requiredResourceAccess, passwordCredentials/keyCredentials expiration, app role assignments, delegated permission grants, and recent audit entries before changing consent or secrets.

Source: https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipal?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list-approleassignedto?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/approleassignment-get?view=graph-rest-1.0

## Identity Governance Graph Proof

Use this when access is granted through access packages, access reviews, app consent workflows, lifecycle workflows, or PIM for groups instead of direct user/group assignment. Do not close the ticket with only "member of group" proof when Identity Governance may be approving, expiring, or removing access.

```powershell
Connect-MgGraph -Scopes "EntitlementManagement.Read.All","AccessReview.Read.All","LifecycleWorkflows.Read.All","PrivilegedAccess.Read.AzureADGroup"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/accessPackages"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignments"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/accessReviews/definitions"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/lifecycleWorkflows/workflows"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/appConsent/appConsentRequests"
```

Correlate the Graph result with Entra sign-in logs, directory audit logs, app assignment, and the user's business role. For leaver/mover incidents, check lifecycle workflow execution before assuming manual admin error.

Source: https://learn.microsoft.com/en-us/graph/api/resources/identitygovernance?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/identitygovernance-overview?view=graph-rest-beta  
Source: https://learn.microsoft.com/en-us/graph/api/resources/identitygovernance-lifecycleworkflows-overview?view=graph-rest-1.0

## On-Prem AD Checks

```powershell
Get-ADUser username -Properties LockedOut,Enabled,PasswordLastSet,LastLogonDate
Unlock-ADAccount username
Get-ADPrincipalGroupMembership username
```

Cross-links: [Credential And Admin Access Handling](#20-credential-and-admin-access-handling), [VPN And Remote Users](#13-vpn-and-remote-users), [Teams](#7-teams)

[Back to top](#top)

---

# 4. Microsoft 365 Admin

## Graph-First Tenant Health Flow

1. Check service health issues.
2. Check service health overviews.
3. Check Message Center/service update messages when a change may explain symptoms.
4. Correlate issue start time with user sign-in logs and workload logs.
5. If MSP multi-tenant, use Microsoft 365 Lighthouse where available for cross-customer risk, device compliance, threat state, and credential registration summaries.

```powershell
Connect-MgGraph -Scopes "ServiceHealth.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/admin/serviceAnnouncement/issues"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/admin/serviceAnnouncement/healthOverviews"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/admin/serviceAnnouncement/messages"
```

Source: https://learn.microsoft.com/en-us/graph/api/serviceannouncement-list-issues?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/serviceannouncement?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/managedtenants-concept-overview

## License And Service Plan Flow

1. Confirm the user has the expected SKU.
2. Confirm the needed service plan is not disabled.
3. Confirm group-based licensing is applying correctly.
4. Check whether the workload is disabled in the license plan.

```powershell
Get-MgUserLicenseDetail -UserId user@domain.com |
  Select-Object SkuPartNumber,ServicePlans
```

Source: https://learn.microsoft.com/en-us/graph/api/resources/licensedetails?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/assignedlicense?view=graph-rest-1.0

Cross-links: [Exchange Online](#5-exchange-online), [SharePoint And OneDrive](#6-sharepoint-and-onedrive), [Teams](#7-teams)

[Back to top](#top)

---

# 5. Exchange Online

## Mail Flow Troubleshooting

```md
1. Internal to internal, internal to external, external to internal, or external to external?
2. Check Microsoft 365 service health.
3. Run message trace.
4. Check delivery status: delivered, failed, pending, moderated, quarantined, filtered.
5. Check quarantine and anti-spam/anti-phish policy.
6. Check transport/mail flow rules.
7. Check connectors and TLS requirements.
8. Check SPF, DKIM, DMARC, and MX.
9. Check mailbox forwarding and inbox rules.
10. Test OWA to separate Outlook profile issues from server-side flow.
```

## Header Authentication Review

```md
1. Compare message trace verdict with full headers.
2. Check SPF result: pass, softfail, fail, neutral, or temperror.
3. Check DKIM result and signing domain.
4. Check DMARC result and alignment with the visible From domain.
5. Check composite authentication and anti-phish/BEC verdicts.
6. Avoid broad trusted-sender bypasses; prefer authenticated sender/domain/IP exceptions with a business reason.
```

## Graph Message Trace

Microsoft documents a Graph-based message trace API in `v1.0`. It queries the last 90 days, returns the last 48 hours by default when no query parameters are supplied, supports up to 10 days per request, and supports paging. The least-privileged Graph permission is `ExchangeMessageTrace.Read.All`.

```powershell
Connect-MgGraph -Scopes "ExchangeMessageTrace.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/admin/exchange/tracing/messageTraces"
```

If Graph permissions, service principal setup, or app consent are not available, use EAC Message Trace or Exchange Online PowerShell `Get-MessageTraceV2` where supported.

Source: https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/graph-api-message-trace  
Source: https://learn.microsoft.com/en-us/graph/api/messagetracingroot-list-messagetraces?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/exchangemessagetrace?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/new-message-trace

## Graph Mailbox And Calendar Proof

Use Graph for mailbox settings, automatic replies, Inbox rules, folders/messages, and calendar/event proof when delegated/application permissions and client scope allow it. Keep Exchange Online PowerShell as the authority for transport rules, mailbox permissions, forwarding attributes, and many admin-only mailbox settings.

```powershell
Connect-MgGraph -Scopes "MailboxSettings.Read","Mail.Read","Calendars.Read"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/mailboxSettings"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/mailboxSettings/automaticRepliesSetting"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/mailFolders/inbox/messageRules"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/calendar/events"
```

Source: https://learn.microsoft.com/en-us/graph/api/user-get-mailboxsettings?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messagerules?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/calendar-list-events?view=graph-rest-1.0

## Purview Audit / Mailbox Audit Proof

Use this when the question is "who moved, deleted, accessed, sent, shared, or changed it?" across Exchange, SharePoint, OneDrive, Teams, Entra, Power Platform, Defender, or Purview. For mailbox-specific investigations, confirm auditing state and search UTC timestamps before assuming the activity was not logged.

```powershell
Connect-MgGraph -Scopes "AuditLogsQuery-Exchange.Read.All","AuditLogsQuery-SharePoint.Read.All","AuditLogsQuery-OneDrive.Read.All","AuditLogsQuery-Entra.Read.All"

$body = @{
  displayName = "Ticket audit search"
  filterStartDateTime = "2026-05-01T00:00:00Z"
  filterEndDateTime = "2026-05-02T00:00:00Z"
  recordTypeFilters = @("exchangeItem","exchangeAdmin","sharePointFileOperation","oneDrive","azureActiveDirectory")
  userPrincipalNameFilters = @("user@domain.com")
} | ConvertTo-Json

Invoke-MgGraphRequest -Method POST -Uri "https://graph.microsoft.com/v1.0/security/auditLog/queries" -Body $body -ContentType "application/json"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/auditLog/queries/{auditLogQueryId}/records"
```

Fallback to Purview Audit or Exchange Online PowerShell when reviewer controls, export workflow, or tenant role design requires it. For shared mailboxes, validate the mailbox type, actor type, audited action, and whether the search field should be user, keyword, or object ID.

Source: https://learn.microsoft.com/en-us/graph/api/resources/security-auditlogquery?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/security-auditcoreroot-post-auditlogqueries?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/security-auditlogquery-list-records?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/purview/audit-log-search-for-mailbox-activities  
Source: https://learn.microsoft.com/en-us/purview/audit-search

## Exchange PowerShell Fallback

```powershell
Get-Mailbox user@domain.com
Get-MailboxPermission user@domain.com
Get-RecipientPermission user@domain.com
Get-InboxRule -Mailbox user@domain.com
Get-MessageTrace -SenderAddress sender@domain.com -StartDate (Get-Date).AddDays(-2) -EndDate (Get-Date)
```

## Hidden Forwarding / Autodiscover Flow

```md
1. For unexpected external forwarding, check mailbox forwarding, inbox rules, hidden/server-side rules, transport rules, delegates, and compromised OAuth/app consent.
2. Confirm whether forwarding is user-created, admin-created, transport-rule based, or app/API driven.
3. For missing attachments, check mail flow rules and Safe Attachments/dynamic delivery before assuming Defender quarantine will show the item.
4. For Outlook setup failures, test Autodiscover externally and internally, then compare DNS CNAME/SRV, redirect, SSL certificate, and web host behavior.
5. Validate with a new Outlook profile or test mailbox after DNS/forwarding changes replicate.
```

Useful commands:

```powershell
Get-Mailbox user@domain.com | Select-Object ForwardingAddress,ForwardingSmtpAddress,DeliverToMailboxAndForward
Get-InboxRule -Mailbox user@domain.com | Select-Object Name,Enabled,ForwardTo,ForwardAsAttachmentTo,RedirectTo
Get-TransportRule | Where-Object {$_.RedirectMessageTo -or $_.BlindCopyTo -or $_.ApplyHtmlDisclaimerText}
```

Source: https://learn.microsoft.com/en-us/troubleshoot/exchange/outlook-issues/issues-when-using-autodiscover-service  
Source: https://support.microsoft.com/en-au/topic/transport-and-mailbox-rules-in-exchange-online-or-on-premises-exchange-server-don-t-work-as-expected-8729e935-4b04-f849-5998-0a5074d594e8

## Outlook Client / Profile / Search Flow

Use this when Outlook symptoms may be client-side but mailbox, calendar, or mail flow proof still matters.

```md
1. Test Outlook on the web first to separate mailbox/service health from local profile, cache, add-in, or Windows search issues.
2. Capture Outlook version, connection status, mailbox size, cached mode state, add-ins, profile age, and exact launch/search/calendar symptom.
3. For "Loading Profile", start Outlook safe mode, disable add-ins, check credential prompts, test a new profile, and verify Autodiscover before recreating OST/cache.
4. For search failures, confirm Windows Search service/indexing state, Outlook indexing status, OST health, mailbox scope, and whether OWA search works.
5. For calendar not updating, compare OWA, Outlook desktop, mobile, delegates/shared calendars, mailbox permissions, Teams meeting add-in, and Graph calendar/event proof.
6. For attachments missing or blocked, check message trace, Safe Attachments/dynamic delivery, transport rules, Defender/quarantine, file type policy, and local AV/EDR blocks.
7. Validate with the affected workflow after one controlled change and record whether the cause was mailbox, Autodiscover, profile/cache, add-in, indexing, policy, or security filtering.
```

Cross-links: [Microsoft 365 Admin](#4-microsoft-365-admin), [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services), [Security SentinelOne](#18-security-sentinelone)

[Back to top](#top)

---

# 6. SharePoint And OneDrive

## Access Flow

```md
1. Confirm exact URL, site, library, folder, and file.
2. Confirm browser access separately from sync.
3. Confirm license and service plan.
4. Check direct permissions.
5. Check M365 group / SharePoint group permissions.
6. Check inherited vs unique permissions.
7. Check sharing link type and external sharing policy.
8. Check Conditional Access and sign-in logs.
9. Test private browser and known-good network.
10. Reset/re-sync OneDrive only after permissions are proven good.
```

## OneDrive Sync Scope Flow

```md
1. If OneDrive says up to date but files are missing, verify the file exists in SharePoint web first.
2. Confirm whether the user synced the library, added a shortcut to OneDrive, or is looking at an old/stale local sync root.
3. Compare old working item permissions to the new failing folder: direct link, inherited access, unique permissions, SharePoint group, and external sharing setting.
4. Check sync client account, tenant, library scope, selective sync, Files On-Demand state, and sync errors.
5. Remove stale shortcuts/sync roots only after recording the current path and proving web permissions are correct.
```

## SharePoint Graph Research Paths

```powershell
Connect-MgGraph -Scopes "Sites.Read.All","Files.Read.All","User.Read.All","Directory.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/sites/root"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/sites?search=clientname"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/sites/{site-id}/drive"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/sites/{site-id}/drives"
```

Microsoft Graph supports SharePoint sites, lists, document libraries as drives, list items, and drive items. Sites can be addressed by ID, URL/path, group, or search.

Source: https://learn.microsoft.com/en-us/onedrive/developer/rest-api/resources/site?view=odsp-graph-online  
Source: https://learn.microsoft.com/en-us/onedrive/developer/rest-api/concepts/permissions_reference?view=odsp-graph-online

Cross-links: [Identity And Access](#3-identity-and-access), [Teams](#7-teams), [Microsoft 365 Admin](#4-microsoft-365-admin)

[Back to top](#top)

---

# 7. Teams

## Teams Flow

```md
1. Check Microsoft 365 service health.
2. Test Teams web, desktop, and mobile separately.
3. Confirm Teams license/service plan.
4. Confirm Exchange mailbox health for calendar/meetings.
5. Check sign-in logs and Conditional Access.
6. Check Teams policy, meeting policy, calling policy, and app policy.
7. For Teams call/media issues, review Call Quality Dashboard or per-user call analytics for transport, packet loss, jitter, round-trip time, and media path.
8. For Teams Rooms, confirm room account, license, password policy, calendar processing, network, app version, Intune state, device drivers, firmware, and bound audio peripherals.
9. Clear cache/reinstall only after service, license, policy, network, and mailbox checks.
```

## Teams Calendar / Room / Media Flow

```md
1. Chat working does not prove calendar health; Teams meetings depend on Exchange mailbox state, service plans, and calendar permissions.
2. For missing meetings, compare Teams web/desktop, Outlook calendar, mailbox type, delegate permissions, Teams app setup policy, and sign-in logs.
3. For calls dropping during screen sharing, validate Teams UDP/media path and exclude required Microsoft 365/Teams endpoints from SSL inspection where required.
4. For Teams Rooms audio issues, test the microphone/speaker outside the Teams Room app, then check Teams Rooms settings, Windows Device Manager, firmware, drivers, and MTR logs.
```

## Teams Graph Research Paths

Graph is useful for user, group, team, channel, chat, meeting, call-record, and policy-adjacent investigation. Some Teams export/message APIs have licensing and payment model requirements, so document the endpoint and cost model before building automation. For media/calling tickets, start with CQD or per-user call analytics, then use call records when you need API evidence for meetings, PSTN, or Direct Routing.

```powershell
Connect-MgGraph -Scopes "CallRecords.Read.All","Team.ReadBasic.All","User.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/communications/callRecords/{call-id}"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/communications/callRecords/getPstnCalls(fromDateTime=2026-05-01T00:00:00Z,toDateTime=2026-05-02T00:00:00Z)"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/communications/callRecords/getDirectRoutingCalls(fromDateTime=2026-05-01T00:00:00Z,toDateTime=2026-05-02T00:00:00Z)"
```

Source: https://learn.microsoft.com/en-us/graph/teams-licenses  
Source: https://learn.microsoft.com/en-us/graph/api/resources/teams-api-overview
Source: https://learn.microsoft.com/en-us/graph/api/resources/callrecords-api-overview
Source: https://learn.microsoft.com/en-us/microsoftteams/cqd-what-is-call-quality-dashboard  
Source: https://learn.microsoft.com/en-us/microsoftteams/monitor-call-quality-qos

Cross-links: [Exchange Online](#5-exchange-online), [SharePoint And OneDrive](#6-sharepoint-and-onedrive), [Endpoint And Intune](#8-endpoint-and-intune)

[Back to top](#top)

---

# 8. Endpoint And Intune

## Universal Endpoint Flow

```md
1. Confirm hostname, user, serial, and management channel.
2. Check online status in RMM/Intune.
3. Check uptime, disk space, CPU, RAM, and disk latency.
4. Check event logs.
5. Check installed updates and pending reboot.
6. Check security tools: SentinelOne, ThreatLocker, Defender, firewall.
7. Check network and DNS.
8. Check user profile.
9. Check app-specific logs.
10. Reboot only after state is captured unless business impact requires immediate recovery.
```

## Graph/Intune Flow

```powershell
Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All","DeviceManagementConfiguration.Read.All","DeviceManagementApps.Read.All","DeviceManagementServiceConfig.Read.All","DeviceManagementScripts.Read.All","BitlockerKey.ReadBasic.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/managedDevices"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/deviceCompliancePolicies"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/mobileApps"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/detectedApps"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/windowsAutopilotDeviceIdentities"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/deviceManagementScripts"
```

Intune APIs through Microsoft Graph require an active Intune license. Microsoft documents Intune permission scopes for managed devices, configuration, policies, apps, scripts, RBAC, and privileged remote actions. For Win32 failures, compare app assignment, install intent, detection rule, device install state, detected apps, and IME logs before reinstalling or wiping.

Source: https://learn.microsoft.com/en-us/intune/intune-service/developer/intune-graph-apis  
Source: https://learn.microsoft.com/en-us/graph/api/resources/intune-device-cfg-conceptual?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/intune-deviceconfig-devicecompliancepolicy?view=graph-rest-1.0
Source: https://learn.microsoft.com/en-us/graph/api/resources/intune-devices-detectedapp?view=graph-rest-1.0

## Autopilot / Win32 App / Compliance Drift Flow

```md
1. For Autopilot ESP hangs, identify the blocking app, profile, certificate, script, or policy instead of wiping immediately.
2. Check ESP and Intune Management Extension logs, especially blocking Win32 app install, dependency, timeout, return code, and detection results.
3. For hybrid Autopilot, validate the chain in order: Autopilot profile, Intune connector, offline domain join blob, AD object, OU/GPO scope, Entra Connect sync, Entra device, Intune enrollment, `dsregcmd /status`, then ESP required apps.
4. For Win32 app installs that retry after success, compare install command, return code, detection rule, MSI product code, file/registry path, and Intune Management Extension logs.
5. For compliance drift, compare policy assignment, per-setting compliance history, compliance state timestamp, stale check-ins, health attestation, Secure Boot, TPM, BitLocker state, and Conditional Access sign-in result.
6. Force sync for stale state; re-enroll only after policy conflict, enrollment corruption, or device identity problems are proven.
7. Validate after a fresh sync/token refresh and record whether the issue was install failure, detection failure, compliance signal failure, or policy assignment conflict.
```

Source: https://learn.microsoft.com/en-us/intune/app-management/deployment/add-win32

## User Endpoint / Peripheral / Company Portal Flow

Use this for recurring user-device tickets that look simple but may be policy, identity, driver, or security-control failures.

```md
1. Confirm whether the issue follows the user, device, dock/peripheral, network, or app by testing one known-good comparison path.
2. For approved software installs, verify assignment/source, installer signature/hash, local admin/EPM path, Intune or RMM install status, return code, detection rule, and ThreatLocker/SentinelOne blocks.
3. For Company Portal access, confirm user license, MDM enrollment state, primary user, device compliance, sign-in logs, Conditional Access result, and app/service health.
4. For Windows activation warnings, capture edition/channel, activation error, domain/Entra join state, license assignment, KMS/MAK/subscription activation path, and recent hardware/profile changes.
5. For USB, docking, audio, camera, or display symptoms, compare built-in vs docked hardware, firmware/driver version, Device Manager events, privacy permissions, Teams/Zoom device selection, and security blocks.
6. For slow or unstable laptops after update, capture uptime, update history, pending reboot, CPU/RAM/disk pressure, thermal events, driver version, and EDR/patch tooling activity before rolling back.
7. Validate with the user's real workflow and document whether the cause was hardware, driver/firmware, profile, identity/policy, app assignment, or security control.
```

## Cloud Autopilot Secure CIS Build Standard

Use this for full-cloud Windows builds where the target is Microsoft Entra join, Intune management, standard users, and a CIS-aligned security posture. Treat the workbook as the implementation tracker and this section as the operating standard.

Workbook: [Autopilot CIS Deployment Workbook.xlsx](<Autopilot CIS Deployment Workbook.xlsx>)

Core rule: do not hard-code one universal CIS configuration across every client. Use Microsoft security baselines, CIS Windows/Intune benchmark guidance, client risk tolerance, licensing, LOB requirements, and pilot evidence to decide final values per client.

### Secure Build Outcomes

| Outcome | Standard |
| -------- | -------- |
| Join model | Microsoft Entra joined unless a documented blocker requires hybrid. |
| Management | Intune MDM with automatic enrollment and no dependency on on-prem GPO for first logon. |
| User privilege | Primary users are standard users. Local admin is handled by LAPS, Endpoint Privilege Management, or approved temporary elevation. |
| Enrollment | Autopilot profile assigned by dynamic device group, with controlled pilot rings before broad assignment. |
| Security posture | Microsoft security baseline reviewed against CIS L1/L2, with exceptions documented before enforcement. |
| Encryption | BitLocker required, recovery keys escrowed to Entra, retrieval audited. |
| Defender | Defender AV/EDR healthy before broad rollout; ASR rules piloted before enforcement. |
| Compliance | Compliance policy is stable before Conditional Access requires compliant devices. |
| Apps | Only core security and business-critical apps block ESP. Everything else installs after desktop where possible. |
| Evidence | Every client build has policy export, assignment proof, pilot validation, rollback plan, and exception register. |

### Deployment Phases

1. Discovery: confirm licensing, device models, TPM/Secure Boot, network path, proxy/SSL inspection, identity model, LOB apps, printers, VPN, certificates, and compliance obligations.
2. Tenant readiness: confirm MDM authority, automatic enrollment user scope, Autopilot registration path, branded sign-in, break-glass accounts, PIM, RBAC, scope tags, and admin consent controls.
3. Group design: create Autopilot dynamic device groups, pilot groups, broad groups, app groups, hold/exclusion groups, and break-glass exclusion groups.
4. Baseline design: start with Microsoft Windows security baseline and map CIS recommendations to Intune Settings Catalog, Endpoint Security, ADMX, CSP, or documented exception.
5. Pilot build: deploy to lab devices first, then friendly users by department. Validate apps, VPN, printers, Teams, OneDrive, browser policy, LOB workflows, and support tooling.
6. Enforce gradually: move ASR, Conditional Access, firewall restrictions, removable media controls, and macro controls from audit/report-only to pilot enforcement before broad enforcement.
7. Operationalize: document update rings, app packaging ownership, exception review, rollback groups, policy export cadence, and support triage steps.

### Permission Standards

Detailed permission tracking belongs in the workbook `Permissions` sheet. At minimum:

| Function | Preferred role model | Notes |
| -------- | -------- | -------- |
| Tenant bootstrap | Global Administrator through PIM/JIT only | Use only for blocked setup or emergency recovery. |
| Intune engineering | Policy and Profile Manager, Endpoint Security Manager, Application Manager | Split policy, security, and app ownership when possible. |
| Autopilot operations | Intune RBAC scoped to enrollment/device groups | Use scope tags for client/team separation. |
| Help desk | Help Desk Operator or custom role | Restrict wipe/retire/delete and require ticket evidence. |
| Security review | Security Reader / Read Only Operator | Prefer read-only evidence access for audits. |
| BitLocker recovery | Cloud Device Administrator or approved key role | Retrieval of the key value must be ticketed and audit-reviewed. |
| Break-glass | Dedicated excluded accounts | No daily use; monitored, tested, and rotated after emergency use. |

Permission pitfalls:

- Do not make every technician Intune Administrator.
- Do not use nested groups for Intune RBAC unless the current Microsoft behavior and licensing impact are understood.
- Do not assign broad scope tags after the fact without testing policy visibility.
- Do not let app packagers change security baselines unless explicitly assigned.
- Do not retrieve BitLocker keys without a ticket and business reason.

### CIS Mapping Standard

Use the workbook `CIS Mapping` sheet to record each recommendation, level, implementation method, assignment, exception, and evidence.

| CIS disposition | Meaning |
| -------- | -------- |
| Implemented | Setting is configured in Intune and validated on endpoint. |
| Microsoft baseline equivalent | Covered by Microsoft security baseline or Defender baseline; record the exact policy/setting. |
| Implemented differently | Achieved through Conditional Access, Defender, EPM, LAPS, script, CSP, or another compensating control. |
| Audit first | High breakage risk; collect evidence before enforcement. Common for ASR, macros, removable media, and app control. |
| Client exception | Business workflow requires deviation; record owner, approval, risk, and review date. |
| Not applicable | Control does not apply to the client platform, license, or business model. |

### Policy Domains To Track

| Domain | Minimum standard | Common pitfall |
| -------- | -------- | -------- |
| Autopilot profile | Entra join, standard user, clear naming convention | Reusing hybrid assumptions in cloud-only rollout. |
| Enrollment Status Page | Block only required security/core apps | Too many blocking apps causing ESP timeout. |
| Security baseline | Windows 11 baseline reviewed against CIS | Blindly enforcing baseline without LOB pilot. |
| BitLocker | Silent encryption where supported; escrow key | No recovery proof before broad rollout. |
| Defender AV/EDR | Real-time/cloud protection and EDR onboarding | Policy says enabled but device health is stale. |
| ASR | Audit, pilot, enforce by rule | Enforcing macro/child-process rules before app testing. |
| Firewall | All profiles enabled, inbound block, logging | Blocking VPN, print, scan, or LOB callbacks without exceptions. |
| Local admin | Standard user, LAPS/EPM for elevation | Adding users to local admins to solve day-one friction. |
| Compliance | Require encryption, TPM/Secure Boot, Defender, OS minimum | CA requires compliance before compliance signals stabilize. |
| Conditional Access | Report-only, pilot, then enforce | Locking out enrollment, break-glass, or support workflows. |
| Updates | Ringed quality/feature update policy | One ring for everyone, including executives and critical devices. |
| Apps | Official source, packaged, hash/signature recorded | Line-of-business installer runs only as interactive admin. |
| Browser | Edge/Chrome enterprise policy, SmartScreen, extension control | Breaking password manager or required extension without pilot. |
| Logging | Event logs sized, Defender/Intune evidence available | Troubleshooting data overwritten before escalation review. |

### Autopilot Pitfalls

1. Blocking too many apps in ESP. Only security agents, management dependencies, and true day-one apps should block.
2. Enforcing ASR or application control before learning the client's normal process tree.
3. Requiring compliant device Conditional Access before first sync, BitLocker escrow, Defender state, and compliance evaluation are stable.
4. Keeping hybrid join because it feels safer, then fighting line-of-sight, Offline Domain Join, GPO timing, and duplicate device records.
5. Forgetting printers, scanners, VPN profiles, Wi-Fi certs, browser extensions, finance apps, CAD/PDF tools, and Teams devices in pilot validation.
6. Letting users be local admins because the pilot was rushed.
7. Building policies directly in production with no lab/pilot/broad rings.
8. Not documenting rollback groups and policy exclusions before enforcement.
9. Using CIS L2 controls without client approval for productivity impact.
10. Assuming Microsoft baseline equals CIS compliance without mapping exceptions.

### Validation Gates

Do not move from pilot to broad deployment until these pass:

- Autopilot completes twice on clean hardware or reset hardware without manual admin intervention.
- ESP completes within the agreed target time.
- Device is Entra joined, Intune enrolled, primary user correct, and no duplicate stale device object causes assignment drift.
- BitLocker is enabled and recovery key is visible in Entra/Graph.
- Defender/EDR is healthy and assigned to the expected policy.
- Compliance policy evaluates as expected after sync.
- Conditional Access sign-in logs show the expected grant controls.
- OneDrive, Teams, Outlook, browser, printers, VPN, ScreenConnect, Syxsense, SentinelOne/Defender, ThreatLocker, and required LOB apps pass workflow tests.
- ASR/app-control events are reviewed and exceptions are approved before enforcement.
- Rollback/exclusion group is tested.

Useful Graph proof:

```powershell
Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All","DeviceManagementConfiguration.Read.All","DeviceManagementApps.Read.All","DeviceManagementServiceConfig.Read.All","AuditLog.Read.All","BitlockerKey.ReadBasic.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/windowsAutopilotDeviceIdentities"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/managedDevices"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/deviceCompliancePolicies"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/mobileApps"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/informationProtection/bitlocker/recoveryKeys?`$filter=deviceId eq '{entra-device-id}'"
Get-MgAuditLogDirectoryAudit -Filter "activityDateTime ge 2026-05-01T00:00:00Z" -Top 50
```

Source: https://learn.microsoft.com/en-us/autopilot/  
Source: https://learn.microsoft.com/en-us/autopilot/requirements  
Source: https://learn.microsoft.com/en-us/mem/intune/fundamentals/deployment-guide-enrollment-windows  
Source: https://learn.microsoft.com/en-us/intune/device-security/security-baselines/ref-windows-mdm-settings  
Source: https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/overview  
Source: https://www.cisecurity.org/cis-benchmarks

[Back to top](#top)

## Windows Update / Autopatch Graph Evidence

Use this when update rings, feature updates, expedited updates, driver updates, or Autopatch deployment state may explain device drift or outage timing. Graph is evidence for deployment objects and audiences; local Windows Update logs remain the endpoint truth for install failure details.

```powershell
Connect-MgGraph -Scopes "WindowsUpdates.Read.All","Device.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/admin/windows/updates/deployments"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/admin/windows/updates/updatableAssets"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/admin/windows/updates/catalog/entries"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations"
```

Check deployment membership, pause state, rollout settings, update category, device eligibility, Intune update ring assignment, local update history, and reboot/pending-restart state before forcing repair.

Source: https://learn.microsoft.com/en-us/windows/deployment/update/deployment-service-feature-updates  
Source: https://learn.microsoft.com/en-us/graph/windowsupdates-enroll  
Source: https://learn.microsoft.com/en-us/graph/windowsupdates-deploy-update

## Windows 365 / Cloud PC Graph Evidence

Use this when a hosted desktop issue may be Windows 365 rather than RDS, Citrix, VMware, local endpoint, or app failure. Graph can prove Cloud PC assignment, provisioning policy, service plan, managed device link, and assigned user.

```powershell
Connect-MgGraph -Scopes "CloudPC.Read.All","DeviceManagementManagedDevices.Read.All","AuditLog.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/virtualEndpoint/cloudPCs"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/virtualEndpoint/cloudPCs/{cloudPC-id}"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/managedDevices/{managedDevice-id}"
Get-MgAuditLogSignIn -Filter "userPrincipalName eq 'user@domain.com'" -Top 10
```

Correlate Cloud PC state with Intune managed-device health, Entra sign-ins, user license, network path, and app-specific logs. Do not reprovision or restore until profile/data impact and rollback have been approved.

Source: https://learn.microsoft.com/en-us/graph/cloudpc-concept-overview  
Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpc?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/virtualendpoint-list-cloudpcs?view=graph-rest-1.0

## Windows LAPS / Local Admin Recovery

Use this when local admin access is needed for a managed Windows device or when local administrator password rotation/retrieval must be audited. Basic listing does not return the password; selecting `credentials` requires stronger Graph permission and supported Entra role.

```powershell
Connect-MgGraph -Scopes "DeviceLocalCredential.ReadBasic.All","Device.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/directory/deviceLocalCredentials"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/directory/deviceLocalCredentials/{device-id}"
```

Escalated retrieval:

```powershell
Connect-MgGraph -Scopes "DeviceLocalCredential.Read.All","AuditLog.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/directory/deviceLocalCredentials/{device-id}?`$select=credentials"
Get-MgAuditLogDirectoryAudit -Filter "activityDateTime ge 2026-05-01T00:00:00Z" -Top 25
```

Record the ticket, business reason, approver, device, user, retrieval time, and post-use password rotation expectation. Prefer Intune LAPS policy and Entra-backed credentials for cloud-managed devices; use AD-backed LAPS only when that is the documented client design.

Source: https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-laps-overview  
Source: https://learn.microsoft.com/en-us/graph/api/resources/devicelocalcredentialinfo?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/directory-list-devicelocalcredentials?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/devicelocalcredentialinfo-get?view=graph-rest-1.0

## BitLocker Recovery Key Flow

Use this when a device is at recovery, encryption state is disputed, or a recovery-key access audit is needed. Listing keys does not return the secret key by default. Selecting the `key` property returns the recovery key and generates Entra audit evidence; record the business reason and ticket before retrieval.

```powershell
Connect-MgGraph -Scopes "BitlockerKey.ReadBasic.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/informationProtection/bitlocker/recoveryKeys"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/informationProtection/bitlocker/recoveryKeys?`$filter=deviceId eq '{entra-device-id}'"
```

Escalated retrieval:

```powershell
Connect-MgGraph -Scopes "BitlockerKey.Read.All","AuditLog.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/informationProtection/bitlocker/recoveryKeys/{recovery-key-id}?`$select=key"
Get-MgAuditLogDirectoryAudit -Filter "category eq 'KeyManagement'" -Top 25
```

Source: https://learn.microsoft.com/en-us/graph/api/bitlocker-list-recoverykeys?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/bitlockerrecoverykey-get?view=graph-rest-1.0

Useful local paths/commands:

```powershell
dsregcmd /status
Get-Content "C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\IntuneManagementExtension.log" -Tail 200
```

## Endpoint Commands

```powershell
hostname
whoami
systeminfo
Get-ComputerInfo
Get-WinEvent -LogName System -MaxEvents 50
Get-WinEvent -LogName Application -MaxEvents 50
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-CimInstance Win32_LogicalDisk
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

Cross-links: [Patching Syxsense](#17-patching-syxsense), [Security SentinelOne](#18-security-sentinelone), [Security ThreatLocker](#19-security-threatlocker)

[Back to top](#top)

---

# 9. Windows Server

## Server Down Flow

```md
1. Check monitoring alert and user reports.
2. Ping server and test key ports.
3. Check hypervisor/host/console.
4. Check power state and boot errors.
5. Check disk space.
6. Check critical services.
7. Check System, Application, Directory Service, DNS, DFSR, and role logs.
8. Check recent patches, reboots, GPOs, and security tool changes.
9. Confirm backup status before destructive repair.
10. Restore service, validate, and document.
```

## Service Failure Flow

```md
1. Identify service name and dependency chain.
2. Check service account, password, and logon rights.
3. Check app logs and Windows event logs.
4. Check recent patches or config changes.
5. Restart only if safe for business workflow.
6. Validate application health, not just service status.
```

## File Share / Permission / Deleted Item Flow

Use this when a mapped drive, shared folder, deleted file, or permission issue could be NTFS/share ACLs, AD group token state, DFS, offline files, sync, or backup/previous-version recovery.

```md
1. Confirm exact UNC path, mapped drive letter, user, device, network path, and whether web/cloud sync is involved.
2. Test direct UNC access before fixing the mapped drive; compare affected user/device with a known-good user/device.
3. Check share permissions, NTFS permissions, inheritance, explicit denies, owner, recent ACL changes, AD group membership, token refresh/logoff, and nested group/token bloat.
4. For missing mapped drives, check GPO drive map scope, item-level targeting, VPN line-of-sight, DNS, offline files, and `gpresult` evidence.
5. For permissions resetting, check whether inheritance, GPO/script, DFS target, application process, sync client, or file server migration is overwriting ACLs.
6. For deleted files, preserve the path and timestamp, check recycle bin/version history/previous versions, then backup restore options before creating replacement data.
7. Validate open, save, modify, delete, and application workflow permissions with the user or data owner.
```

Source: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag  
Source: https://learn.microsoft.com/en-us/services-hub/unified/health/getting-started-windows-server

Cross-links: [Active Directory](#10-active-directory), [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services), [Backups Veeam](#15-backups-veeam)

[Back to top](#top)

---

# 10. Active Directory

## AD Health Flow

```md
1. Check all domain controllers online.
2. Check DNS health first.
3. Check replication.
4. Check SYSVOL and NETLOGON shares.
5. Check time sync.
6. Check FSMO role holders.
7. Check Directory Service, DNS Server, DFS Replication, and System logs.
8. Check DC backup status.
```

## Kerberos / Secure Channel / GPO Flow

```md
1. For random domain trust failures, check machine secure channel, DC locator, AD Sites and Services subnet mapping, DNS SRV records, replication, and time sync before rebooting.
2. For intermittent Kerberos failures, compare SPNs, duplicate SPNs, service account password changes, delegation, ticket size/token bloat, and NTLM fallback evidence.
3. For access denied with correct permissions, check effective access, nested groups, token size, stale Kerberos tickets, DFS referral target, and whether the user is hitting the expected file server.
4. For GPO changes not applying at one site, check SYSVOL DFSR backlog, DFSR membership, event logs, GPT.ini version, and whether logons work only because authentication is healthier than policy replication.
5. For fast laptops missing drive maps, check wireless/domain availability at logon, Fast Logon Optimization, "Always wait for the network", GPP item-level targeting, and event logs.
```

## Domain Trust / Token Bloat Proof

```md
1. Validate time and DC reachability before resetting a secure channel.
2. If `Test-ComputerSecureChannel` fails, check Netlogon/System events and reset the machine account password from a known-good domain path.
3. For token bloat, look for Kerberos/access errors, very large nested group membership, inconsistent SMB access, and failures that clear after ticket purge or group cleanup.
4. Fix token bloat by reducing nesting and group count, redesigning access groups, and considering SID compression only where appropriate.
```

## Active Directory Commands

```cmd
dcdiag /v
dcdiag /test:DNS /v
repadmin /replsummary
repadmin /showrepl
repadmin /showrepl * /csv
netdom query fsmo
nltest /dsgetdc:domain.local
w32tm /query /status
setspn -X
setspn -Q HTTP/app.domain.com
klist
klist purge
nltest /sc_verify:domain.local
nltest /sc_query:domain.local
```

```powershell
Test-ComputerSecureChannel -Verbose
Reset-ComputerMachinePassword -Server dc01.domain.local -Credential domain\adminuser
```

Microsoft documents `dcdiag` as a domain controller diagnostic tool and recommends `repadmin /showrepl` for identifying Active Directory replication problems.

Source: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag  
Source: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/troubleshoot/Troubleshooting-Active-Directory-Replication-Problems
Source: https://support.microsoft.com/en-gb/topic/description-of-the-windows-fast-logon-optimization-feature-9ca41d24-0210-edd8-08b0-21b772c534b7

Cross-links: [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services), [Credential And Admin Access Handling](#20-credential-and-admin-access-handling)

[Back to top](#top)

---

# 11. DNS DHCP And Core Network Services

## DNS Client Flow

```md
1. Run ipconfig /all.
2. Confirm valid IP, subnet mask, default gateway, DNS servers, and DNS suffix.
3. Test internal FQDN lookup.
4. Test external lookup.
5. Test against a specific DNS server.
6. Flush client resolver cache only after recording result.
7. If dynamically configured, renew DHCP lease.
8. Domain-joined clients should use internal DNS only; remove public/external DNS from client NICs, DHCP scopes, and VPN profiles unless intentionally isolated.
```

Source: https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-client

## DNS Server Flow

```md
1. Verify server IP configuration.
2. Test authoritative zone lookup.
3. Test recursive lookup.
4. Check forwarders and root hints.
5. Check DNS Server event logs.
6. Check AD replication for AD-integrated zones.
7. Clear DNS server cache when stale data is suspected.
8. Restart DNS service only after logging current failure mode.
```

## Split-Brain / Resolver Path Flow

```md
1. Query the same name from affected and unaffected clients.
2. Query each configured DNS server directly, including Windows DNS, firewall DNS proxy/forwarder, VPN DNS, and public DNS.
3. Compare internal and public zones for stale records, overlapping names, missing Autodiscover records, and conditional forwarders.
4. Check DHCP/VPN-assigned DNS servers and suffixes for each VLAN/client pool.
5. Fix the authoritative zone or resolver path first, then flush caches and renew leases.
```

Source: https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-server

## DHCP Flow

```md
1. Confirm DHCP Server service is running.
2. Confirm DHCP server is authorized if domain-joined.
3. Confirm scope active and leases available.
4. Confirm exclusions and reservations.
5. Confirm DHCP options: router, DNS, DNS suffix, NTP where used.
6. Confirm relay/IP helper for other VLANs.
7. Check DHCP Server event logs.
8. Check for rogue or duplicate DHCP servers.
9. If clients get APIPA despite free leases, test same-VLAN DHCP first, then verify relay/IP helper on the switch/firewall SVI and return path to the DHCP server.
```

Source: https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-dhcp-issue  
Source: https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-server-events  
Source: https://learn.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics

## DNS Propagation / Registrar Flow

Use this when public DNS changes, certificate validation, SaaS verification, or domain registrar work is in scope.

```md
1. Identify the authoritative registrar, authoritative nameservers, record type, old value, new value, TTL, and exact change timestamp.
2. Query the authoritative nameserver directly, then compare public resolvers and the affected network resolver.
3. Check whether the record was changed in the registrar, DNS host, Microsoft 365, firewall DNS proxy, or split-brain internal zone.
4. For certificate or SaaS validation, confirm CAA, TXT/CNAME ownership records, DNSSEC/DS records, and whether the vendor is checking cached recursive DNS.
5. Do not keep changing records during TTL wait unless the authoritative answer is wrong.
6. Validate with `Resolve-DnsName`, vendor verification, and the affected application workflow.
```

Cross-links: [Networking And Firewalls](#12-networking-and-firewalls), [Active Directory](#10-active-directory), [Exchange Online](#5-exchange-online)

[Back to top](#top)

---

# 12. Networking And Firewalls

## Network Ladder

```md
1. Physical link / Wi-Fi association.
2. IP config.
3. Gateway reachability.
4. Same-VLAN peer reachability.
5. Inter-VLAN route.
6. DNS lookup.
7. External IP reachability.
8. TCP port test.
9. Application login or transaction.
10. Firewall logs / NAT / security inspection.
```

## Network Commands

```powershell
ipconfig /all
ping gateway
tracert 8.8.8.8
pathping 8.8.8.8
Resolve-DnsName domain.com
Test-NetConnection host.domain.com -Port 443
```

## Common Causes

| Symptom | Likely Area | Next Check |
| -------- | -------- | -------- |
| 169.254.x.x address | DHCP failure | Scope, relay/IP helper, VLAN, DHCP logs |
| Can ping gateway only | Routing/firewall | VLAN route, ACL, NAT |
| IP works, names fail | DNS | DNS server, suffix, forwarders |
| App fails, port closed | Firewall/app listener | `Test-NetConnection`, firewall logs |
| VPN user cannot reach office subnet | Route/subnet conflict | Home subnet vs office subnet |

## Wi-Fi / 802.1X / ISP Evidence Flow

```md
1. For Wi-Fi issues, separate association, authentication, DHCP, DNS, roaming, and internet breakout before changing SSID policy.
2. For 802.1X/RADIUS failures, check client WLAN event logs, NPS/RADIUS logs, certificate validity/chain, user/device group policy, and AP/controller event timeline.
3. For "connected but no internet", compare gateway ping, DNS, external IP, TCP 443, captive portal/proxy, and firewall content filtering.
4. For ISP packet loss, capture timestamps, affected sites, modem/CPE signal or interface counters, public next-hop loss, MTR/pathping, and tests from a directly connected device.
5. Validate after the network path is fixed with user workflow tests, not only ping.
```

## Meraki Flow

```md
1. Check Meraki Dashboard organization, network, and affected device status.
2. Confirm MX/MS/MR online state, WAN uplink, firmware, recent config changes, and client count.
3. Check appliance status, event log, VPN status, VLAN/subnet, DHCP, and security center where licensed.
4. For app outages, test source VLAN to destination IP/FQDN/port and review MX firewall, NAT, content filtering, and AMP/IDS events.
5. For site-to-site issues, check VPN registry status, local/remote subnets, overlapping routes, NAT traversal, and non-Meraki peer settings.
6. For wireless issues, check client timeline, AP status, RF/channel utilization, authentication, DHCP, DNS, and roaming.
7. If Dashboard shows a device offline but it is reachable locally, compare cloud connectivity, DNS, outbound firewall rules, device local status page, uplink path, firmware, and management tunnel events.
8. Validate from an affected client and a known-good client before changing rules.
```

Source: https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-client  
Source: https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-dhcp-issue
Source: https://documentation.meraki.com/General_Administration/Troubleshooting_and_Support

Cross-links: [VPN And Remote Users](#13-vpn-and-remote-users), [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services)

[Back to top](#top)

---

# 13. VPN And Remote Users

## VPN Flow

```md
1. Confirm internet works off VPN.
2. Confirm username, password, MFA, and account state.
3. Confirm VPN group membership.
4. Confirm client version and profile.
5. Confirm tunnel connects and receives VPN IP.
6. Confirm DNS over VPN.
7. Confirm client routes to target subnet with `route print`.
8. Confirm firewall rules, VPN ACLs, and segmentation policies allow traffic.
9. Check certificate and NPS/RADIUS policy.
10. Check VPN server/client logs and exact error code.
11. For partial subnet access, validate return routes from the target VLAN/server subnet back to the VPN pool.
```

## Always On VPN / Remote Access

Microsoft recommends understanding the core AOVPN infrastructure before troubleshooting. Certificate, NPS/RADIUS, client configuration, routing, and policy are common failure domains.

Source: https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-remote-access-vpn-and-aovpn-guidance  
Source: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/overview-always-on-vpn

## RDP / Remote Server Access Path

```md
1. Identify direct RDP, RD Gateway, VPN-first RDP, RemoteApp, Citrix, or another broker before troubleshooting the wrong layer.
2. Confirm account state, group access, MFA/NPS result, target hostname, target IP, DNS, route, and TCP 3389 or gateway HTTPS reachability.
3. Check target server firewall, Remote Desktop service, listener state, session limits, licensing, NLA/CredSSP, and Security/System/TerminalServices logs.
4. If only remote users fail, compare VPN route/DNS/split tunnel, RD Gateway CAP/RAP, SSL inspection, and source subnet ACLs.
5. Validate login and the actual hosted workflow, then document whether the cause was identity, network path, gateway, host health, or policy.
```

Cross-links: [Identity And Access](#3-identity-and-access), [Networking And Firewalls](#12-networking-and-firewalls), [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services)

[Back to top](#top)

---

# 14. Printers And Print Servers

## Printer Flow

```md
1. Can printer print local/config page?
2. Check power, paper, jam, toner, and error state.
3. Check USB/network/wireless connection.
4. Confirm PC and printer are on same network where required.
5. Ping printer from print server and workstation.
6. Check print queue paused/offline state.
7. Check Print Spooler service.
8. Clear stuck jobs.
9. Check driver, isolation, and architecture.
10. Check GPO deployment or Universal Print assignment.
11. Check scan-to-email or scan-to-folder separately.
```

Microsoft recommends power cycling, checking wired/wireless connection, ensuring same network for wireless setups, and using Windows printer troubleshooting steps for common print failures.

Source: https://support.microsoft.com/en-us/windows/fix-printer-connection-and-printing-problems-in-windows-fb830bff-7702-6349-33cd-9443fe987f73

## Universal Print Graph Evidence

Use this when the printer is cloud-managed, deployed through Universal Print, or assigned by Microsoft 365 group/user instead of classic print server/GPO. Graph can prove printer/share state, connector state, allowed users/groups, and usage reporting; local PrintService logs still prove workstation rendering/spooler failures.

```powershell
Connect-MgGraph -Scopes "Printer.Read.All","PrinterShare.Read.All","PrintJob.ReadBasic.All","Reports.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/printers"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/shares"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/connectors"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/reports/dailyPrintUsageByPrinter"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/reports/dailyPrintUsageByUser"
```

Check whether the user can see the printer share, whether allowed users/groups match the intended assignment, whether the connector is online for connector-backed printers, and whether usage drops line up with the incident timestamp.

Source: https://learn.microsoft.com/en-us/graph/universal-print-concept-overview  
Source: https://learn.microsoft.com/en-us/graph/api/resources/print?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/print-overview?view=graph-rest-beta

## Print Server Commands

```powershell
Get-Printer
Get-PrintJob -PrinterName "PrinterName"
Restart-Service Spooler
Remove-PrintJob -PrinterName "PrinterName" -ID 1
```

## Vanishing Print Job Flow

```md
1. Confirm whether jobs vanish at the workstation queue, print server queue, printer queue, or after rendering.
2. Compare affected apps, printer models, drivers, print processor, datatype, rendering mode, and branch/client-side rendering path.
3. Test with a known-good universal/class driver and disable advanced printing features only as a controlled test.
4. Check driver isolation crashes, spooler event logs, print processor changes, firmware, and GPO deployment changes.
5. Validate by printing from the affected app and a basic test app through the same queue.
```

Cross-links: [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services), [Windows Server](#9-windows-server)

[Back to top](#top)

---

# 15. Backups Veeam

## Failed Job Flow

```md
1. Identify job, protected workload, and exact error.
2. Check last successful restore point.
3. Check repository free space and chain health.
4. Check proxy/repository connectivity.
5. Check guest credentials and permissions.
6. Check VSS writers and providers on Windows workloads.
7. Check hypervisor snapshot creation/removal.
8. Check old/orphaned snapshots.
9. Check Veeam services and job logs.
10. For SQL, confirm application-aware processing, recovery model, last log backup, and whether logs are being truncated by the expected job.
11. For replication/failover, confirm every application data volume is included and current, not just the boot volume.
12. Retry after root cause is fixed.
13. Document missed-backup risk.
```

## Restore Assurance Flow

```md
1. Treat green backup status as collection success, not recovery proof.
2. Map chain boundaries: active full, synthetic full, incrementals, offsite copy, immutability/object tier, and repository health.
3. Run periodic restore tests for critical workloads: file restore, VM boot, application launch, and database consistency.
4. For SQL/application servers, validate app-aware restore and database consistency separately from screenshot/boot checks.
5. If merge/synthetic full fails with visible free space, check temporary working space, ReFS/block clone health, storage errors, and corrupt restore points.
6. Preserve evidence and the current chain state before destructive cleanup, reseed, or active full decisions.
7. Confirm newest known-good restore point, offsite/immutable copy status, repository/storage health, and RPO gap.
8. Get approval before active full, reseed, backup-chain removal, or repository repair that changes recovery options.
```

## Veeam Commands

```cmd
vssadmin list writers
vssadmin list providers
```

Microsoft documents Windows in-box VSS writers and VSS troubleshooting. Veeam documentation exposes repository free-space metrics and capacity planning concepts for backup repositories.

Source: https://learn.microsoft.com/en-us/windows/win32/vss/in-box-vss-writers  
Source: https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/no-vss-writers-listed-run-vssadmin-list-writers  
Source: https://helpcenter.veeam.com/docs/mp/backup_reference/veeam_sobr.html  
Source: https://helpcenter.veeam.com/docs/one/userguide/capacity_planning_for_repositories.html?ver=13

Cross-links: [Windows Server](#9-windows-server), [Backups Datto](#16-backups-datto), [Outage Response](#22-outage-response)

[Back to top](#top)

---

# 16. Backups Datto

## Failed Backup Flow

```md
1. Check protected system online.
2. Check Datto device/appliance online and storage health.
3. Check last successful backup and screenshot verification.
4. Open backup logs and agent logs.
5. Identify exact Datto error code and stage.
6. Check VSS writers, disk health, free space, RAM, and CPU.
7. Check Datto Windows Agent services and privileges.
8. Check transport ports from protected machine to Datto device.
9. Confirm offsite sync status.
10. Run manual backup after root cause correction.
11. Escalate with logs if chain or device-side issue persists.
```

For Datto, screenshot verification proves bootability, not application consistency. For SQL or other database-backed apps, validate app-aware backup state, VSS writer health, application launch, and database consistency during restore testing.

Datto documents that Datto Windows Agent activity is logged in `agent.sqlite`, that backup logs are available in the Datto device GUI, and that DWA 2.0+ uses MercuryFTP with fallback to iSCSI. Datto lists port 3262 for MercuryFTP and 3260 for iSCSI from the production machine to the Datto device.

Source: https://continuity.datto.com/help/Content/kb/siris-alto-nas/115002777223.html  
Source: https://continuity.datto.com/help/Content/kb/siris-alto-nas/205300620.html  
Source: https://continuity.datto.com/help/Content/kb/siris-alto-nas/360041302892.html  
Source: https://continuity.datto.com/help/Content/kb/siris-alto-nas/360022685712.html

Cross-links: [Backups Veeam](#15-backups-veeam), [Windows Server](#9-windows-server)

[Back to top](#top)

---

# 17. Patching Syxsense

## Patch Failure Flow

```md
1. Confirm endpoint online.
2. Confirm Syxsense agent/vRep status.
3. Confirm device group and policy assignment.
4. Confirm patch approval and maintenance window.
5. Confirm disk space and pending reboot.
6. Check Windows Update services.
7. Check local firewall/proxy.
8. Verify OS build, installed KB, supersedence, reboot state, and scanner detection logic locally.
9. Retry patch or deploy repair action.
10. Document failed KB/app version, build level, CVE, and exit code.
```

## vRep Network Checks

Syxsense communication requirements state that the vRep must reach the cloud server over TCP 80/443, and must reach managed devices over SMB/RPC-related ports including 135, 139, and 445 for discovery/management. The older Cloud Management Suite requirements specifically call out vRep-to-cloud 80/443 and vRep-to-managed-devices 139/445.

Source: https://www.syxsense.com/wp-content/uploads/2021/08/Syxsense-Communication-Requirements-August-2020.pdf  
Source: https://www.syxsense.com/wp-content/uploads/2019/06/CMS-Communication-Requirements.pdf

## Windows Patch Commands

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending
Get-Service wuauserv,bits,cryptsvc
UsoClient StartScan
```

Cross-links: [Endpoint And Intune](#8-endpoint-and-intune), [Networking And Firewalls](#12-networking-and-firewalls)

[Back to top](#top)

---

# 18. Security SentinelOne

## Alert Flow

```md
1. Identify endpoint, user, detection name, and timestamp.
2. Check process tree, file path, signer, hash, and parent process.
3. Check whether threat is active or historical.
4. Isolate endpoint if active compromise is suspected.
5. Confirm current tenant policy name, site/group, mode, and vendor/internal KB guidance before exclusion or remediation changes.
6. Check lateral movement indicators and network connections.
7. Remediate/quarantine/rollback per policy.
8. Validate clean state.
9. Document IOCs and business impact.
```

## Enforcement Drift Flow

```md
1. Portal online status does not prove prevention is active.
2. Confirm site/group policy, protect/monitor mode, exclusions, interoperability settings, agent version, and last policy update.
3. Compare the endpoint policy with a known-good endpoint in the same intended group.
4. Test with an approved safe validation method and confirm local agent logs show enforcement, not only cloud check-in.
5. Verify current tenant policy names/modes against SentinelOne portal KB, vendor support, or internal client policy documentation before changing controls.
6. Document site/group moves that changed policy inheritance.
```

## Agent Offline Flow

```md
1. Confirm endpoint has internet and DNS.
2. Confirm management URL resolves.
3. Check local firewall/proxy/SSL inspection.
4. Check SentinelOne services.
5. Run sentinelctl status.
6. Check Windows Event Viewer SentinelOne Operational log.
7. Check for certificate/registration errors.
8. Rebind/reinstall only after collecting logs, confirming token/site, and checking current vendor/internal KB guidance.
```

Common command:

```cmd
sentinelctl status
```

Publicly accessible official SentinelOne docs are limited behind portals. The existing rough doc referenced Barracuda XDR's SentinelOne offline troubleshooting PDF, which includes `sentinelctl status` and Windows Event Viewer log checks. Treat third-party references as secondary and prefer the SentinelOne portal KB, vendor support case guidance, and current tenant policy documentation.

Source: https://campus.barracuda.com/download/pdf/article/35982/  
Source: https://handbook.gitlab.com/handbook/security/corporate/systems/sentinelone/troubleshooting/

## Microsoft Defender / XDR Graph Correlation

Use this when Defender for Endpoint, Defender for Office 365, Entra ID Protection, Purview DLP, or other Microsoft 365 Defender signals may explain an outage, app block, suspicious mailbox behavior, or security escalation. Prefer the current incidents and `alerts_v2` Graph APIs. Treat legacy `security/alerts` as deprecated and do not build new evidence workflows on it.

```powershell
Connect-MgGraph -Scopes "SecurityIncident.Read.All","SecurityAlert.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/incidents?`$expand=alerts"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/alerts_v2"
```

Correlate incident/alert evidence with local event logs, SentinelOne/ThreatLocker timestamps, Exchange message trace, and Entra sign-in/audit logs before changing security policy.

Source: https://learn.microsoft.com/en-us/graph/api/security-list-incidents?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/security-list-alerts_v2?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/security?view=graph-rest-1.0

Graph evidence bridge: when SentinelOne or ThreatLocker is the direct control point, use those portals/logs as authority, then use Graph to prove adjacent Microsoft signals: Defender incidents/alerts, Entra sign-ins, audit logs, Intune managed-device state, BitLocker/LAPS access, and Exchange/SharePoint activity around the same timestamp.

Cross-links: [Security ThreatLocker](#19-security-threatlocker), [Endpoint And Intune](#8-endpoint-and-intune), [Outage Response](#22-outage-response)

[Back to top](#top)

---

# 19. Security ThreatLocker

## Blocked App Flow

```md
1. Identify endpoint, user, path, hash, publisher, and timestamp.
2. Confirm policy that blocked it.
3. Confirm business need and source of installer/update.
4. Check whether app is already approved elsewhere.
5. Approve narrowly by certificate/hash/path as appropriate.
6. Avoid broad folder approvals unless intentionally scoped.
7. Test launch and dependent workflow.
8. Document why the allow was created.
```

## Invisible Blocking / Policy Precedence Flow

```md
1. Use the exact failure timestamp and process path to search ThreatLocker audit/ringfencing logs and SentinelOne process tree/local logs.
2. Capture parent process, child process, command line, hash, signer, network destination, and blocked file/registry path.
3. Compare policy versions before and after the failure or endpoint group/site move.
4. Decide precedence before changing policy: EDR detection response, application allowlisting, ringfencing, Defender, firewall, then vendor app requirements.
5. Make the narrowest allow/exclusion and validate the full workflow, including updater and child-process behavior.
```

## Ringfencing Flow

```md
1. Identify app and blocked action.
2. Determine if the block is intentional.
3. Check required network/file/registry access.
4. Include child processes, updater executables, temp-path execution, service creation, network destinations, and registry/file writes.
5. Add minimum required access.
6. Test exact workflow including update/install, launch, save/export, and background service behavior.
7. Review logs for unexpected extra access.
```

## Agent Connection Flow

```md
1. Check device in ThreatLocker portal under Devices > Computers.
2. Verify status, last check-in, and IP.
3. Restart HealthTL service if needed.
4. Review C:\Program Files\ThreatLocker\Logs\log_YYYYMMDD.txt.
5. Check C:\Program Files\HealthTLService logs.
```

ThreatLocker Help Center documents deployment and the Health Service role. The existing rough doc used a third-party ThreatLocker tutorial for local HealthTL/log path details; keep the portal KB as the preferred source when you have access.

Source: https://threatlocker.kb.help/deploying-threatlocker/  
Source: https://threatlocker.kb.help/working-with-your-existing-antivirus/  
Source: https://watchmydc.net/troubleshoot-agent-connection-issues-threatlocker/

Cross-links: [Security SentinelOne](#18-security-sentinelone), [Patching Syxsense](#17-patching-syxsense)

[Back to top](#top)

---

# 20. Credential And Admin Access Handling

## Safe Admin Flow

```md
1. Use named admin account when possible.
2. Use least privilege role.
3. Prefer PIM/JIT elevation for privileged roles.
4. Avoid daily-driving Global Administrator.
5. Record reason for elevation.
6. Do not save shared credentials in browsers.
7. Rotate known-compromised credentials.
8. Remove temporary access after work.
9. Review sign-in logs after suspicious use.
```

## Graph/PIM Research

PIM reduces privileged access risk with time-bound activation, eligible assignments, access scope, and auditability. Microsoft Graph supports Microsoft Entra role assignment and PIM operations.

```powershell
Connect-MgGraph -Scopes "RoleManagement.Read.Directory","RoleManagement.ReadWrite.Directory","AuditLog.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/roleManagement/directory/roleAssignments"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/roleManagement/directory/roleAssignmentScheduleRequests/filterByCurrentUser(on='principal')?`$expand=roleDefinition"
Get-MgAuditLogDirectoryAudit -Filter "activityDisplayName eq 'Add member to role'" -Top 25
```

Source: https://learn.microsoft.com/en-us/graph/tutorial-assign-azureadroles  
Source: https://learn.microsoft.com/en-us/powershell/microsoftgraph/how-to-assign-microsoft-entra-roles-in-pim?view=graph-powershell-1.0  
Source: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-apis  
Source: https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/assign-roles-different-scopes

## Break-Glass Checklist

```md
Reason:
Approver:
Account used:
Start time:
Actions taken:
End time:
Password rotated after use:
Logs reviewed:
Follow-up:
```

## Account Lockout / Stale Credential Flow

```md
1. Confirm lockout time, domain controller, user, source fields, and whether auditing is complete on DCs.
2. If source is blank or misleading, check scheduled tasks, services, mapped drives, Credential Manager, mobile mail profiles, printers/scanners, VPN clients, RDS sessions, and legacy protocols.
3. Search security logs around the exact lockout time across DCs, then correlate with endpoint/RMM online state and user activity.
4. Rotate/update the stale credential at the source, clear cached sessions/tickets where needed, and validate no new lockouts occur.
```

## Service Credential Rotation Flow

```md
1. Before rotation, inventory services, scheduled tasks, IIS app pools, SQL jobs, vendor agents, app config files, integration portals, and stored secrets using that account.
2. Rotate during a maintenance window with rollback credentials/process documented.
3. After rotation, test the business workflow and app logs, not only service start.
4. Replace shared user-style service accounts with managed service accounts or vendor-supported app identities where possible.
```

Cross-links: [Identity And Access](#3-identity-and-access), [Outage Response](#22-outage-response)

[Back to top](#top)

---

# 21. Performance Troubleshooting

## Performance Flow

```md
1. Define "slow" with a measured action and time.
2. Compare known-good user/device/location.
3. Check CPU.
4. Check RAM.
5. Check disk latency and queue.
6. Check network latency/loss.
7. Check DNS.
8. Check AV/EDR/application control impact.
9. Check app logs and backend dependency.
10. Check recent patch, GPO, driver, or policy changes.
```

## File / SMB / Hosted Session Performance Flow

```md
1. For file server slowness, test LAN vs VPN, mapped drive vs UNC, DFS target, file type, file size, and whether the app supports multi-user editing over SMB/WAN.
2. Check opportunistic locking/leases, offline files, AV/EDR scans, backup windows, file locks, and sync clients before blaming disk.
3. For RDS/Citrix slowness with normal CPU/RAM, check handle/thread exhaustion, profile container locks, printer redirection, graphics/rendering, and session host event logs.
4. For RemoteApp black windows, test full desktop vs RemoteApp, disable hardware acceleration as a test, and compare app version/graphics settings across hosts.
5. Test disabling SMB oplocks/leases only in a narrow maintenance test for a specific app/share; do not use it as a blanket fix.
6. Validate the exact workflow: open, edit, save, close, reopen, print/export.
```

## Performance Commands

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Counter '\Processor(_Total)\% Processor Time'
Get-Counter '\Memory\Available MBytes'
Get-Counter '\LogicalDisk(_Total)\Avg. Disk sec/Read'
Get-Counter '\LogicalDisk(_Total)\Avg. Disk sec/Write'
Test-NetConnection host -Port 443
```

Cross-links: [Endpoint And Intune](#8-endpoint-and-intune), [Windows Server](#9-windows-server), [Networking And Firewalls](#12-networking-and-firewalls)

[Back to top](#top)

---

# 22. Outage Response

## Outage Command Structure

```md
Incident Commander:
Technical Lead:
Communications Owner:
Client Contact:
Start Time:
Affected Systems:
Affected Users:
Current Status:
Workaround:
Next Update:
```

## Outage Flow

```md
1. Confirm outage and scope.
2. Stabilize.
3. Assign roles.
4. Start timeline.
5. Stop risky changes.
6. Check recent changes.
7. Check monitoring.
8. Check Microsoft/vendor status.
9. Restore service.
10. Validate with users.
11. Send closure update.
12. Complete RCA.
```

## Monitoring-Green Outage Flow

```md
1. If dashboards are green but users report outage, identify what monitoring actually proves: ping, agent heartbeat, service running, port open, login, or transaction.
2. Test from the user path: DNS, VPN/WAN, firewall, app listener, auth, database, file share, SaaS dependency, and full business transaction.
3. Check synthetic/app-level monitoring gaps and add probes for login, open/save, API response, queue depth, certificate expiry, and database dependency where appropriate.
4. Document the monitoring blind spot in the RCA, not just the technical fix.
```

## Timeline Format

```md
| Time | Event | Owner | Notes |
| -------- | -------- | -------- | -------- |
| 09:02 | First report received | Helpdesk | User unable to access app |
| 09:08 | Multiple users confirmed | Escalation lead | Client-wide impact |
| 09:15 | DNS forwarder failure found | Escalation lead | Changed to backup forwarder |
```

## Graph Evidence Bridge

For Microsoft 365, Entra, Intune, Defender, Purview, Teams, SharePoint, OneDrive, Exchange, Universal Print, or Windows 365 outages, capture Graph proof alongside portal screenshots: service health, sign-ins, audit logs, device state, incidents/alerts, message trace, Cloud PC state, and affected assignments. For vendor-only outages, keep the vendor portal/API as authority and use Graph only for adjacent identity, device, mail, or security evidence.

Cross-links: [Microsoft 365 Admin](#4-microsoft-365-admin), [Root Cause Analysis](#23-root-cause-analysis), [Client Communication Templates](#24-client-communication-templates)

[Back to top](#top)

---

# 23. Root Cause Analysis

## RCA Template

```md
Title: Root Cause Analysis

Client:
Incident:
Date:
Severity:
Duration:
Affected users/systems:

Summary:

Impact:

Timeline:

Root Cause:

Contributing Factors:

Resolution:

Preventive Actions:

Monitoring Added:

Follow-up Tasks:

Owner:

Due Date:
```

## Evidence Checklist

Include the authoritative proof path in every RCA: Graph endpoint/cmdlet where Microsoft cloud evidence was used, portal/export name where Graph was not authoritative, local log path, vendor case/status page, timeline source, and the validation test that proved recovery. This keeps the RCA from relying on screenshots or memory when audit/exportable evidence exists.

## Root Cause Categories

| Category | Example |
| -------- | -------- |
| Change | Patch broke service |
| Capacity | Disk full |
| Identity | Expired credential |
| Vendor | Microsoft service issue |
| Network | Firewall rule, ISP, VLAN |
| Security | EDR/app control blocked workflow |
| Process | No alert, stale documentation |
| Human error | Misconfiguration |

Cross-links: [Outage Response](#22-outage-response), [Daily Weekly Monthly Checks](#25-daily-weekly-monthly-checks)

[Back to top](#top)

---

# 24. Client Communication Templates

## First Response

```md
We are investigating the issue now.

Current understanding:
- Affected user/system:
- Reported issue:
- Business impact:
- Started:
- Initial checks underway:

We will update you once we confirm the cause or next action.
```

## Waiting On User

```md
We need one more detail to continue:

Please confirm:
- Exact error message:
- Whether this happens on another device:
- Whether web access works:
- Approximate time the issue started:
```

## Outage Update

```md
Current status:
- Issue confirmed.
- Scope:
- Suspected area:
- Workaround:
- Next action:
- Next update:
```

## Closure

```md
The issue has been resolved.

Cause:
Resolution:
Validation:
Prevention/follow-up:
```

Cross-links: [Operating Model](#1-operating-model), [Outage Response](#22-outage-response)

[Back to top](#top)

---

# 25. Daily Weekly Monthly Checks

## Daily

```md
- Check Veeam failed jobs.
- Check Datto failed backups and screenshots.
- Check critical server alerts.
- Check critical app synthetic/transaction monitors where available.
- Check Microsoft 365 service health.
- Check high-severity Defender XDR incidents and Entra risky users.
- Check active SentinelOne threats.
- Check high-impact ThreatLocker blocks.
- Check critical disk space alerts.
- Check failed patch deployments impacting security.
```

## Weekly

```md
- Review risky users/sign-ins.
- Review Entra directory audit changes for privileged roles, app consent, and Conditional Access.
- Review users without strong authentication registration.
- Review stale/offline EDR agents.
- Review EDR/application-control policy drift for moved endpoints.
- Review failed patches.
- Review backup offsite sync lag.
- Review firewall/VPN alerts.
- Review server reboot requirements.
- Review recurring print server failures.
```

## Monthly

```md
- Test backup restore, including application/database validation for critical workloads.
- Review global admin membership.
- Review PIM role eligibility and active assignments.
- Review break-glass accounts.
- Review service accounts and expired credentials.
- Review endpoint compliance.
- Review Secure Score, Purview alerts/cases, and sensitivity-label/DLP exceptions where licensed.
- Review backup retention and capacity.
- Review critical LOB app dependencies, vendor contacts, and monitored transaction coverage.
- Update client documentation.
```

Cross-links: [Graph-First Admin Model](#2-graph-first-admin-model), [Credential And Admin Access Handling](#20-credential-and-admin-access-handling)

[Back to top](#top)

---

# 26. Command Reference

## Graph

```powershell
Connect-MgGraph -Scopes "User.Read.All","Directory.Read.All","AuditLog.Read.All","Policy.Read.All"
Get-MgContext
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/me"
Get-MgUser -UserId user@domain.com
Get-MgUserLicenseDetail -UserId user@domain.com
Get-MgUserAuthenticationMethod -UserId user@domain.com
Get-MgAuditLogSignIn -Filter "userPrincipalName eq 'user@domain.com'" -Top 10
Get-MgAuditLogDirectoryAudit -Filter "activityDateTime ge 2026-05-01T00:00:00Z" -Top 25
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/namedLocations"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityProtection/riskyUsers"
```

## Windows Endpoint

```powershell
systeminfo
hostname
whoami
ipconfig /all
gpresult /r
Get-WinEvent -LogName System -MaxEvents 50
Get-WinEvent -LogName Application -MaxEvents 50
Get-CimInstance Win32_LogicalDisk
```

## Networking

```powershell
Test-NetConnection host -Port 443
Resolve-DnsName domain.com
route print
tracert 8.8.8.8
pathping 8.8.8.8
netsh wlan show profiles
```

## Secure Channel And Kerberos

```powershell
Test-ComputerSecureChannel -Verbose
Reset-ComputerMachinePassword -Server dc01.domain.local -Credential domain\adminuser
klist
klist purge
setspn -X
setspn -Q HTTP/app.domain.com
```

## Active Directory

```powershell
Get-ADUser username -Properties LockedOut,Enabled,PasswordLastSet,LastLogonDate,MemberOf
Get-ADComputer hostname -Properties Enabled,LastLogonDate,OperatingSystem,IPv4Address
Get-ADGroupMember "Group Name"
Get-ADPrincipalGroupMembership username
dcdiag /v
dcdiag /test:DNS /v
repadmin /replsummary
repadmin /showrepl
netdom query fsmo
```

## Autopilot Intune IME

```powershell
Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All","DeviceManagementConfiguration.Read.All","DeviceManagementApps.Read.All","DeviceManagementServiceConfig.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/managedDevices"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/mobileApps"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/detectedApps"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/windowsAutopilotDeviceIdentities"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/admin/windows/updates/deployments"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/deviceManagement/virtualEndpoint/cloudPCs"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/directory/deviceLocalCredentials"
dsregcmd /status
Get-Content "C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\IntuneManagementExtension.log" -Tail 200
Get-WinEvent -LogName "Microsoft-Windows-DeviceManagement-Enterprise-Diagnostics-Provider/Admin" -MaxEvents 50
```

## Exchange Trace And Forwarding

```powershell
Connect-MgGraph -Scopes "ExchangeMessageTrace.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/admin/exchange/tracing/messageTraces"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/mailboxSettings"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/mailFolders/inbox/messageRules"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/user@domain.com/calendar/events"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/auditLog/queries/{auditLogQueryId}/records"
Get-MessageTraceV2
Get-Mailbox user@domain.com
Get-InboxRule -Mailbox user@domain.com
Get-MailboxPermission user@domain.com
Get-Mailbox user@domain.com | Select-Object ForwardingAddress,ForwardingSmtpAddress,DeliverToMailboxAndForward
```

## App Registration And Consent

```powershell
Connect-MgGraph -Scopes "Application.Read.All","Directory.Read.All","AuditLog.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/applications?`$filter=displayName eq 'App Name'"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals?`$filter=displayName eq 'App Name'"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals/{service-principal-id}/appRoleAssignedTo"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/servicePrincipals/{service-principal-id}/oauth2PermissionGrants"
```

## Identity Governance

```powershell
Connect-MgGraph -Scopes "EntitlementManagement.Read.All","AccessReview.Read.All","LifecycleWorkflows.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/accessPackages"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignments"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/accessReviews/definitions"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/identityGovernance/lifecycleWorkflows/workflows"
```

## Defender XDR And BitLocker

```powershell
Connect-MgGraph -Scopes "SecurityIncident.Read.All","SecurityAlert.Read.All","BitlockerKey.ReadBasic.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/incidents?`$expand=alerts"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/alerts_v2"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/informationProtection/bitlocker/recoveryKeys"
```

## Purview And Secure Score

```powershell
Connect-MgGraph -Scopes "SecurityEvents.Read.All","eDiscovery.Read.All","SensitivityLabels.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/secureScores"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/cases/ediscoveryCases"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/dataSecurityAndGovernance/sensitivityLabels"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/auditLog/queries"
```

## Universal Print

```powershell
Connect-MgGraph -Scopes "Printer.Read.All","PrinterShare.Read.All","Reports.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/printers"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/shares"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/connectors"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/print/reports/dailyPrintUsageByPrinter"
```

## Teams Call Records

```powershell
Connect-MgGraph -Scopes "CallRecords.Read.All"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/communications/callRecords/{call-id}"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/communications/callRecords/getPstnCalls(fromDateTime=2026-05-01T00:00:00Z,toDateTime=2026-05-02T00:00:00Z)"
```

## RDS FSLogix Session Performance

```powershell
Get-Process | Sort-Object Handles -Descending | Select-Object -First 15 Name,Id,Handles,Threads,CPU
Get-ChildItem "C:\ProgramData\FSLogix\Logs" -Recurse -Filter *.log | Sort-Object LastWriteTime -Descending | Select-Object -First 10 FullName,LastWriteTime
Get-WinEvent -LogName "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational" -MaxEvents 50
```

## Services Printing Security Logs

```powershell
Get-Service
Restart-Service Spooler
Restart-Service wuauserv
Get-WinEvent -LogName "Microsoft-Windows-PrintService/Operational" -MaxEvents 50
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -MaxEvents 50
Get-Printer
Get-PrintJob -PrinterName "PrinterName"
```

[Back to top](#top)

---

# 27. MSP Stack And LOB Escalation

This environment supports mixed cloud-only, hybrid, and on-prem clients. The guide target is an escalation checklist library and triage guide with detailed documentation and quick access URLs.

## Supported MSP Stack

| Area | Primary Tooling / Scope |
| -------- | -------- |
| PSA | ConnectWise PSA |
| RMM / patching | Syxsense |
| Remote control | ScreenConnect |
| Firewall / switching / wireless | Cisco Meraki |
| Backups | Veeam and Datto only |
| Endpoint security | SentinelOne, ThreatLocker, Defender |
| Email security | Barracuda, Avanan / Check Point Harmony Email, Defender for Office 365 |
| Identity | Entra ID, AD, Entra Connect / Cloud Sync, SAML, OIDC, SCIM, app registrations, certificates, secrets |
| Hosted apps | RDS, Citrix, VMware |
| LOB apps | QuickBooks, AutoCAD, Bluebeam, SQL-backed apps |
| Compliance context | HIPAA, PCI, SOC 2, CJIS |

## Escalation Evidence Pattern

Use ConnectWise as the system of record and Syxsense, ScreenConnect, portals, and logs as evidence sources.

```md
Ticket:
Client:
Business app:
Affected users:
Affected devices/session hosts:
Started:
Last known good:
Recent changes:
PSA linked tickets/problems:
RMM device status:
Remote session notes:
Vendor case:
Screenshots/log paths:
Client-facing update:
Resolution:
Prevention:
```

## Quick Reference URLs

[A-C](#a-c) [D-F](#d-f) [G-I](#g-i) [J-L](#j-l) [M-O](#m-o) [P-R](#p-r) [S-U](#s-u) [V-Z](#v-z)

### A-C

| Name | Use | URL |
| -------- | -------- | -------- |
| Account Lockout Audit | Lockout event auditing | https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-account-lockout |
| AD DS Replication | AD replication troubleshooting | https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/troubleshoot/Troubleshooting-Active-Directory-Replication-Problems |
| App Consent / App Roles | Enterprise app permissions proof | https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list-approleassignedto?view=graph-rest-1.0 |
| App Provisioning | Entra app provisioning troubleshooting | https://learn.microsoft.com/en-us/entra/identity/app-provisioning/application-provisioning-config-problem-no-users-provisioned |
| AutoCAD | Product support | https://www.autodesk.com/support/technical/product/autocad |
| AutoCAD Performance | Slow graphics/performance troubleshooting | https://help.autodesk.com/view/ACADWEB/ENU/?caas=caas%2Fsfdcarticles%2Fsfdcarticles%2FGraphics-system-causes-slow-performance-in-AutoCAD.html |
| Autopilot | Enrollment and provisioning reference | https://learn.microsoft.com/en-us/autopilot/ |
| Autopilot Requirements | Cloud deployment prerequisites | https://learn.microsoft.com/en-us/autopilot/requirements |
| Avanan / Check Point Harmony Email | Email protection admin guide | https://sc1.checkpoint.com/documents/Harmony_Email_and_Collaboration/Topics-Harmony-Email-Collaboration-Admin-Guide/Email-Protection/Email-Protection.htm |
| Barracuda Email Gateway Defense | Email security docs | https://documentation.campus.barracuda.com/wiki/display/EGD/Overview |
| BitLocker CSP | Intune BitLocker policy reference | https://learn.microsoft.com/en-us/windows/client-management/mdm/bitlocker-csp |
| BitLocker Recovery Keys | Graph recovery-key list/get reference | https://learn.microsoft.com/en-us/graph/api/bitlocker-list-recoverykeys?view=graph-rest-1.0 |
| Bluebeam | Product support | https://support.bluebeam.com/ |
| CIS Benchmarks | CIS benchmark downloads and references | https://www.cisecurity.org/cis-benchmarks |
| Cisco Meraki Documentation | Meraki product docs | https://documentation.meraki.com/ |
| Citrix Director | Citrix machine/session troubleshooting | https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/director/troubleshoot-deployments/machines.html |
| Citrix Virtual Apps and Desktops | Hosted app platform docs | https://docs.citrix.com/en-us/citrix-virtual-apps-desktops |
| Compliance Manager Regulations | HIPAA, PCI, SOC 2, CJIS mappings | https://learn.microsoft.com/en-us/purview/compliance-manager-regulations-list |
| Conditional Access | CA troubleshooting | https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access |
| ConnectWise Docs | PSA/general docs | https://docs.connectwise.com/ |
| ConnectWise PSA API | PSA developer/API reference | https://developer.connectwise.com/Products/ConnectWise_PSA |
| ConnectWise PSA Service Desk | Service board/ticketing docs | https://docs.connectwise.com/ConnectWise_Documentation/060 |

### D-F

| Name | Use | URL |
| -------- | -------- | -------- |
| Datto Backup Error Alerts | Backup alert troubleshooting | https://continuity.datto.com/help/Content/kb/siris-alto-nas/360041302892.html |
| Datto Backup Logs | Backup log locations | https://continuity.datto.com/help/Content/kb/siris-alto-nas/205300620.html |
| Datto Backup Request Error | Backup request failure troubleshooting | https://continuity.datto.com/help/Content/kb/siris-alto-nas/360022685712.html |
| Datto Local Virtualization | Disaster recovery virtualization | https://continuity.datto.com/help/Content/kb/siris-alto-nas/205053724.html |
| Datto Restore Page | Restore options reference | https://continuity.datto.com/help/Content/kb/siris-alto-nas/210248503.html |
| Datto Virtualizations | How virtualizations work | https://continuity.datto.com/help/Content/kb/siris-alto-nas/217259206.html |
| Datto Windows Agent | Advanced DWA troubleshooting | https://continuity.datto.com/help/Content/kb/siris-alto-nas/115002777223.html |
| DCDiag | Domain controller diagnostics | https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag |
| Defender for Endpoint | Troubleshooting mode | https://learn.microsoft.com/en-us/defender-endpoint/enable-troubleshooting-mode |
| Defender for Office 365 | Email security docs | https://learn.microsoft.com/en-us/defender-office-365/ |
| Defender XDR Incidents | Incident investigation and response | https://learn.microsoft.com/en-us/defender-xdr/manage-incidents |
| DHCP | DHCP troubleshooting | https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-dhcp-issue |
| DHCP Server Events | DHCP event reference | https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-server-events |
| DNS Client | DNS client troubleshooting | https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-client |
| DNS Server | DNS server troubleshooting | https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-server |
| Email Authentication | SPF, DKIM, DMARC, composite auth | https://learn.microsoft.com/en-us/defender-office-365/email-authentication-about?view=o365-worldwide |
| Entra Audit Logs | Directory audit proof via Graph | https://learn.microsoft.com/en-us/graph/api/directoryaudit-list?view=graph-rest-1.0 |
| Entra Cloud Sync | Cloud Sync troubleshooting | https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-troubleshoot |
| Entra Connect Object Sync | Object not syncing troubleshooting | https://learn.microsoft.com/en-us/azure/active-directory/hybrid/connect/tshoot-connect-object-not-syncing |
| Entra Connect Sync Errors | Sync error troubleshooting | https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/tshoot-connect-sync-errors |
| Entra ID | Identity documentation | https://learn.microsoft.com/en-us/entra/identity/ |
| Exchange Autodiscover | Outlook profile setup troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/exchange/outlook-issues/issues-when-using-autodiscover-service |
| Exchange Connectors | Mail flow connectors | https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/use-connectors-to-configure-mail-flow |
| Exchange Mailbox Rules | Transport/mailbox rule troubleshooting | https://support.microsoft.com/en-au/topic/transport-and-mailbox-rules-in-exchange-online-or-on-premises-exchange-server-don-t-work-as-expected-8729e935-4b04-f849-5998-0a5074d594e8 |
| Exchange Mailbox Settings API | Graph mailbox settings and automatic replies | https://learn.microsoft.com/en-us/graph/api/user-get-mailboxsettings?view=graph-rest-1.0 |
| Exchange Message Trace API | Graph message trace list API | https://learn.microsoft.com/en-us/graph/api/messagetracingroot-list-messagetraces?view=graph-rest-1.0 |
| Exchange Online Message Trace | EAC and PowerShell message trace | https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/new-message-trace |
| FSLogix Diagnostics | Events, logs, support tool | https://learn.microsoft.com/en-us/fslogix/troubleshooting-events-logs-diagnostics |

### G-I

| Name | Use | URL |
| -------- | -------- | -------- |
| Graph Permissions | Microsoft Graph permission reference | https://learn.microsoft.com/en-us/graph/permissions-reference |
| Graph PowerShell | Microsoft Graph PowerShell overview | https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview?view=graph-powershell-1.0 |
| Graph Security API | Defender/XDR incidents and alerts | https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview?view=graph-rest-1.0 |
| Graph Service Health | M365 service health API | https://learn.microsoft.com/en-us/graph/api/serviceannouncement-list-issues?view=graph-rest-1.0 |
| Group Policy | Group Policy troubleshooting overview | https://learn.microsoft.com/en-us/troubleshoot/windows-client/group-policy/group-policy-overview |
| Group Policy Application | GPO application troubleshooting | https://learn.microsoft.com/en-ca/troubleshoot/windows-server/group-policy/applying-group-policy-troubleshooting-guidance |
| Intune APIs | Intune Graph API docs | https://learn.microsoft.com/en-us/intune/intune-service/developer/intune-graph-apis |
| Intune Compliance Policy | Compliance policy Graph reference | https://learn.microsoft.com/en-us/graph/api/resources/intune-deviceconfig-devicecompliancepolicy?view=graph-rest-1.0 |
| Intune Detected Apps | Installed app inventory proof | https://learn.microsoft.com/en-us/graph/api/resources/intune-devices-detectedapp?view=graph-rest-1.0 |
| Intune Device Configuration | Device configuration Graph reference | https://learn.microsoft.com/en-us/graph/api/resources/intune-device-cfg-conceptual?view=graph-rest-1.0 |
| Intune RBAC | Least-privilege Intune role model | https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/overview |
| Intune Security Baselines | Windows security baseline settings | https://learn.microsoft.com/en-us/intune/device-security/security-baselines/ref-windows-mdm-settings |
| Intune Win32 Apps | Win32 app deployment/detection | https://learn.microsoft.com/en-us/intune/app-management/deployment/add-win32 |

### J-L

| Name | Use | URL |
| -------- | -------- | -------- |
| Kerberos/SPN | SPN command reference | https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn |

### M-O

| Name | Use | URL |
| -------- | -------- | -------- |
| Meraki Dashboard | Meraki documentation home | https://documentation.meraki.com/ |
| Meraki MR Wireless | Wireless documentation | https://documentation.meraki.com/MR |
| Meraki MS Switching | Switching documentation | https://documentation.meraki.com/MS |
| Meraki MX Firewall/VPN | Security appliance docs | https://documentation.meraki.com/MX |
| Meraki Troubleshooting | General troubleshooting and support | https://documentation.meraki.com/General_Administration/Troubleshooting_and_Support |
| Microsoft 365 Admin | Admin center help | https://learn.microsoft.com/en-us/microsoft-365/admin/ |
| Microsoft 365 Service Health | Service health in admin center | https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health |
| Microsoft 365 URLs/IPs | Firewall allowlist reference | https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges?view=o365-worldwide |
| Microsoft Secure Score | Security posture scoring API | https://learn.microsoft.com/en-us/graph/api/securescore-get?view=graph-rest-1.0 |
| Microsoft Teams Rooms | Teams Rooms planning docs | https://learn.microsoft.com/en-us/MicrosoftTeams/rooms/rooms-plan |
| OneDrive / SharePoint Permissions | File and site permissions reference | https://learn.microsoft.com/en-us/onedrive/developer/rest-api/concepts/permissions_reference?view=odsp-graph-online |
| OneDrive Site Resource | SharePoint site/drive Graph reference | https://learn.microsoft.com/en-us/onedrive/developer/rest-api/resources/site?view=odsp-graph-online |

### P-R

| Name | Use | URL |
| -------- | -------- | -------- |
| PIM APIs | Privileged Identity Management API concepts | https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-apis |
| PIM PowerShell | Entra role assignment in PIM | https://learn.microsoft.com/en-us/powershell/microsoftgraph/how-to-assign-microsoft-entra-roles-in-pim?view=graph-powershell-1.0 |
| PrintService | Printer troubleshooting | https://support.microsoft.com/en-us/windows/fix-printer-connection-and-printing-problems-in-windows-fb830bff-7702-6349-33cd-9443fe987f73 |
| Purview Compliance Manager | Compliance posture and assessments | https://learn.microsoft.com/en-us/purview/compliance-manager |
| Purview eDiscovery API | eDiscovery case proof | https://learn.microsoft.com/en-us/graph/api/resources/security-ediscovery-apioverview?view=graph-rest-1.0 |
| QuickBooks Desktop | Product support | https://quickbooks.intuit.com/learn-support/en-us/quickbooks-desktop-help/ |
| QuickBooks File Doctor | Network/file diagnostics | https://quickbooks.intuit.com/learn-support/en-us/help-articles/resolve-network-issues-with-quickbooks-file-doctor-test-results/00/261622 |
| QuickBooks Multi-User | Multi-user network setup | https://quickbooks.intuit.com/learn-support/en-us/help-article/security-risk/set-install-multi-user-network-quickbooks-desktop/L9wNL8jbN_US_en_US |
| RDS Overview | Remote Desktop Services troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/remote-desktop-services-overview |
| RDS Session Connectivity | RDS connection troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/troubleshoot-rds-session-connectivity-guidance |
| Remote Access VPN | VPN and Always On VPN troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-remote-access-vpn-and-aovpn-guidance |

### S-U

| Name | Use | URL |
| -------- | -------- | -------- |
| SAML SSO | SAML sign-in troubleshooting | https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/debug-saml-sso-issues |
| ScreenConnect | Remote support docs | https://docs.connectwise.com/ScreenConnect_Documentation |
| SentinelOne Offline | Secondary reference; prefer portal KB/vendor support | https://campus.barracuda.com/download/pdf/article/35982/ |
| SharePoint External Sharing | Sharing errors and policy checks | https://learn.microsoft.com/en-us/sharepoint/sharepoint-onedrive-error-message |
| SharePoint Site Resource | Graph site lookup/reference | https://learn.microsoft.com/en-us/onedrive/developer/rest-api/resources/site?view=odsp-graph-online |
| SQL Server | SQL troubleshooting hub | https://learn.microsoft.com/en-us/troubleshoot/sql/ |
| SQL Server Connectivity | SQL connection troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/resolve-connectivity-errors-overview |
| Syxsense Communication Requirements | Agent/vRep network requirements | https://www.syxsense.com/wp-content/uploads/2021/08/Syxsense-Communication-Requirements-August-2020.pdf |
| Syxsense Patch Management | Patch management reference | https://www.syxsense.com/patch-management |
| Teams API | Teams Graph API overview | https://learn.microsoft.com/en-us/graph/api/resources/teams-api-overview |
| Teams API Licensing | Teams API licensing/payment models | https://learn.microsoft.com/en-us/graph/teams-licenses |
| Teams Call Quality Dashboard | Call quality and media troubleshooting | https://learn.microsoft.com/en-us/microsoftteams/cqd-what-is-call-quality-dashboard |
| Teams Call Records API | PSTN, Direct Routing, meeting diagnostics | https://learn.microsoft.com/en-us/graph/api/resources/callrecords-api-overview |
| Teams QoS | Media quality monitoring/QoS | https://learn.microsoft.com/en-us/microsoftteams/monitor-call-quality-qos |
| Teams Rooms | Room planning and support context | https://learn.microsoft.com/en-us/MicrosoftTeams/rooms/rooms-plan |
| ThreatLocker AV Coexistence | AV coexistence and path guidance | https://threatlocker.kb.help/working-with-your-existing-antivirus/ |
| ThreatLocker Deployment | Deployment docs | https://threatlocker.kb.help/deploying-threatlocker/ |
| ThreatLocker Ringfencing | Ringfencing-related approvals | https://threatlocker.kb.help/permitting-software-from-the-approval-center/ |

### V-Z

| Name | Use | URL |
| -------- | -------- | -------- |
| Veeam Health Check | Backup file health check | https://helpcenter.veeam.com/docs/vbr/userguide/backup_health_check_hv.html?ver=13 |
| Veeam Repository Capacity | Repository capacity planning | https://helpcenter.veeam.com/docs/one/userguide/capacity_planning_for_repositories.html?ver=13 |
| Veeam Repository Metrics | Repository/SOBR metrics | https://helpcenter.veeam.com/docs/mp/backup_reference/veeam_sobr.html |
| Veeam SureBackup | Restore verification guidance | https://bp.veeam.com/vbr/2_Design_Structures/D_Veeam_Components/D_SureBackup/SureBackup.html |
| VMware vSphere | vSphere documentation | https://docs.vmware.com/en/VMware-vSphere/ |
| VSS In-Box Writers | VSS writer reference | https://learn.microsoft.com/en-us/windows/win32/vss/in-box-vss-writers |
| VSS Writers Missing | VSS writer troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/no-vss-writers-listed-run-vssadmin-list-writers |
| Windows Fast Logon | Fast logon behavior and GPO timing | https://support.microsoft.com/en-gb/topic/description-of-the-windows-fast-logon-optimization-feature-9ca41d24-0210-edd8-08b0-21b772c534b7 |
| Windows Server Health | Windows Server assessment/getting started | https://learn.microsoft.com/en-us/services-hub/unified/health/getting-started-windows-server |
| Windows Update | Server update troubleshooting | https://learn.microsoft.com/en-us/troubleshoot/windows-server/installing-updates-features-roles/troubleshoot-windows-server-update-guidance |

[Back to top](#top)

## Approved Apps And Install Sources

Use this as an install-source validation registry, not blanket approval for every client or every app-control policy. Confirm client scope, license entitlement, business need, and change approval before deployment.

[A-C](#approved-a-c) [D-F](#approved-d-f) [G-I](#approved-g-i) [J-L](#approved-j-l) [M-O](#approved-m-o) [P-R](#approved-p-r) [S-U](#approved-s-u) [V-Z](#approved-v-z)

Safety rules:

1. Use official vendor download pages or tenant/admin portals only.
2. Prefer enterprise, MSI, offline, or deployment-tool installers when available.
3. Generate SHA-256 after download for the exact installer version.
4. Use `VirusTotal file search` for file reputation lookup after hash capture.
5. Verify publisher signature before deployment.
6. Do not approve broad app-control rules from this list alone.

```powershell
Get-FileHash ".\installer.exe" -Algorithm SHA256
Get-AuthenticodeSignature ".\installer.exe"
```

Approval evidence template:

| Field | Value |
| -------- | -------- |
| App | |
| Version | |
| Installer filename | |
| Official download URL | |
| SHA-256 | |
| VirusTotal/file reputation URL | |
| Publisher signature | |
| Approved by | |
| Approval date | |
| Scope | |
| Install notes | |

### Approved A-C

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| 1Password | End user / security | https://1password.com/downloads/windows/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm business or family/team licensing and browser extension scope. |
| 7-Zip | End user / productivity | https://www.7-zip.org/download.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer current x64 installer. |
| Adobe Acrobat Reader | End user / productivity | https://get.adobe.com/reader/enterprise/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer enterprise installer/customization wizard for managed deployments. |
| Advanced IP Scanner | Escalation admin / network | https://www.advanced-ip-scanner.com/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use only where network scanning is authorized. |
| Angry IP Scanner | Escalation admin / network | https://angryip.org/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use only where network scanning is authorized. |
| AnyDesk | Security / remote / access | https://anydesk.com/en/downloads/windows | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Require explicit client approval and remote-access policy alignment. |
| AutoCAD | LOB / design / engineering | https://www.autodesk.com/support/download-install | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Validate Autodesk account entitlement and deployment method. |
| Autodesk Access | LOB / design / engineering | https://www.autodesk.com/support/download-install/admins/manage-access/autodesk-access | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm update control expectations before installing. |
| Azure CLI | Developer / escalation admin | https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Microsoft install guidance or approved package manager. |
| Azure Data Studio | Developer / SQL / data | https://learn.microsoft.com/en-us/azure-data-studio/download-azure-data-studio | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | SQL/admin workstation tool. |
| Azure Functions Core Tools | Developer / cloud | https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match major version to project/runtime requirements. |
| Azure Storage Explorer | Developer / cloud / escalation admin | https://azure.microsoft.com/en-us/products/storage/storage-explorer/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Validate least-privilege access to storage accounts. |
| balenaEtcher | Escalation admin / endpoint | https://etcher.balena.io/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use for approved image-writing workflows only. |
| Bicep CLI | Developer / cloud | https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Microsoft install guidance. |
| Bluebeam Revu | LOB / design / engineering | https://support.bluebeam.com/updates/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm license type and Studio access requirements. |
| Box Drive | End user / productivity | https://www.box.com/resources/downloads/drive | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm tenant sync and data-handling policy. |
| Brave | End user / web | https://brave.com/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm approved browser list and extension policy. |
| Chrome | End user / web | https://chromeenterprise.google/browser/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Chrome Enterprise installer and ADMX policy. |
| Cisco Secure Client | Security / remote / access | https://www.cisco.com/site/us/en/products/security/secure-client/index.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use customer portal or license-entitled download when required. |
| Citrix Workspace app | Security / remote / access | https://docs.citrix.com/en-us/citrix-workspace-app-for-windows/install.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match Workspace version to client Citrix environment guidance. |
| ConnectWise ScreenConnect | Security / remote / access | https://screenconnect.connectwise.com/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer tenant-generated installer for agent deployments. |

### Approved D-F

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| DB Browser for SQLite | Developer / SQL / data | https://sqlitebrowser.org/dl/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Developer/data inspection tool. |
| DBeaver | Developer / SQL / data | https://dbeaver.io/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm edition/license before commercial use. |
| Docker Desktop | Developer / platform | https://docs.docker.com/desktop/setup/install/windows-install/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm licensing, virtualization, WSL2, and admin rights. |
| Dropbox | End user / productivity | https://www.dropbox.com/downloading | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm data-handling and sync policy. |
| Duo Desktop | Security / remote / access | https://duo.com/docs/duo-desktop | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match tenant health checks and deployment policy. |
| Edge | End user / web | https://www.microsoft.com/en-us/edge/business/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Edge for Business deployment channel. |
| FileZilla Client | Escalation admin / file transfer | https://filezilla-project.org/download.php?type=client | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Watch bundled offers; prefer clean approved installer/source. |
| Firefox | End user / web | https://www.mozilla.org/en-US/firefox/enterprise/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer enterprise installer and policy templates. |
| FortiClient | Security / remote / access | https://www.fortinet.com/support/product-downloads | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match VPN/ZTNA version to firewall/EMS requirements. |
| Foxit PDF Reader | End user / productivity | https://www.foxit.com/pdf-reader/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm licensing and PDF handler policy. |

### Approved G-I

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| Git for Windows | Developer / source control | https://git-scm.com/download/win | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Developer/admin workstation tool. |
| GitHub Desktop | Developer / source control | https://desktop.github.com/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm organization source-control policy. |
| GlobalProtect | Security / remote / access | https://www.paloaltonetworks.com/sase/globalprotect | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Usually downloaded from customer portal/VPN portal. |
| Google Drive for desktop | End user / productivity | https://www.google.com/drive/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm tenant sync and data-handling policy. |
| Greenshot | End user / productivity | https://getgreenshot.org/downloads/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Screenshot tool; confirm sensitive-data workflow. |
| Insomnia | Developer / API | https://insomnia.rest/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm API secret handling. |

### Approved J-L

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| Java JDK Temurin | Developer / runtime | https://adoptium.net/temurin/releases/?os=windows | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match JDK major version to application requirement. |
| KeePass | End user / security | https://keepass.info/download.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm approved password manager standard. |
| LibreOffice | End user / productivity | https://www.libreoffice.org/download/download-libreoffice/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Validate file-format expectations with Microsoft Office users. |

### Approved M-O

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| Microsoft .NET SDK | Developer / runtime | https://dotnet.microsoft.com/en-us/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match SDK/runtime to application requirement. |
| Microsoft 365 Apps | End user / productivity | https://learn.microsoft.com/en-us/microsoft-365-apps/deploy/overview-office-deployment-tool | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Office Deployment Tool and channel control. |
| Microsoft Defender for Endpoint onboarding package | Security / endpoint | https://learn.microsoft.com/en-us/defender-endpoint/onboard-configure | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Generate package from the correct tenant. |
| Microsoft Graph PowerShell | Escalation admin / Microsoft 365 | https://learn.microsoft.com/en-us/powershell/microsoftgraph/installation?view=graph-powershell-1.0 | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer PowerShell Gallery with trusted repository controls. |
| Microsoft OneDrive | End user / productivity | https://www.microsoft.com/en-us/microsoft-365/onedrive/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm sync restrictions, KFM, and tenant policy. |
| Microsoft Project | LOB / reporting | https://support.microsoft.com/en-us/office/install-project-7059249b-d9fe-4d61-ab96-5c5bf435f281 | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm license entitlement. |
| Microsoft Remote Desktop | Escalation admin / remote access | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-clients | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm remote-access policy and store/MSI preference. |
| Microsoft Teams | End user / collaboration | https://learn.microsoft.com/en-us/microsoftteams/new-teams-bulk-install-client | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer bulk installer for managed deployment. |
| Microsoft Visio | LOB / reporting | https://support.microsoft.com/en-us/office/install-visio-or-access-visio-for-the-web-f98f21e3-aa02-4827-9167-ddab5b025710 | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm license entitlement. |
| MongoDB Compass | Developer / data | https://www.mongodb.com/try/download/compass | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm data-access policy. |
| mRemoteNG | Escalation admin / remote access | https://mremoteng.org/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Secure saved connection data. |
| MySQL Workbench | Developer / SQL / data | https://dev.mysql.com/downloads/workbench/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm MySQL/MariaDB support needs. |
| NanaZip | End user / productivity | https://github.com/M2Team/NanaZip/releases | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Microsoft Store/GitHub source; confirm package source preference. |
| Nmap | Escalation admin / network | https://nmap.org/download.html#windows | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use only where scanning is authorized. |
| Node.js LTS | Developer / runtime | https://nodejs.org/en/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer LTS unless project requires otherwise. |
| Notepad++ | Developer / escalation admin | https://notepad-plus-plus.org/downloads/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Common text/log editor. |
| OpenVPN Connect | Security / remote / access | https://openvpn.net/client/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm profile source and VPN policy. |
| Oracle SQL Developer | Developer / SQL / data | https://www.oracle.com/database/sqldeveloper/technologies/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm Oracle account/license and JDK requirement. |

### Approved P-R

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| Paint.NET | End user / productivity | https://www.getpaint.net/download.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Image editing utility. |
| PDF24 Creator | End user / productivity | https://tools.pdf24.org/en/creator | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm PDF printer/creator policy. |
| pgAdmin | Developer / SQL / data | https://www.pgadmin.org/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | PostgreSQL admin tool. |
| PostgreSQL | Developer / SQL / data | https://www.postgresql.org/download/windows/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm server vs client install scope. |
| Postman | Developer / API | https://www.postman.com/downloads/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm API secret handling. |
| Power BI Desktop | LOB / reporting | https://www.microsoft.com/en-us/download/details.aspx?id=58494 | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm tenant/reporting policy. |
| PowerShell 7 | Escalation admin / scripting | https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer current LTS/stable channel. |
| PuTTY | Escalation admin / remote access | https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | SSH client; validate key storage practices. |
| Python | Developer / runtime | https://www.python.org/downloads/windows/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Match version to project/app requirement. |
| QuickBooks Desktop | LOB / finance | https://quickbooks.intuit.com/desktop/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm license, year/version, and hosting/multi-user support. |
| RSAT | Escalation admin / Windows admin | https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Windows optional features where available. |
| Rufus | Escalation admin / endpoint | https://rufus.ie/en/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use for approved boot media workflows only. |

### Approved S-U

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| SAP GUI for Windows | LOB / ERP | https://support.sap.com/en/my-support/software-downloads.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Requires SAP support/account entitlement. |
| SentinelOne | Security / endpoint | https://www.sentinelone.com/support/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer tenant console/vendor support for the current agent package. |
| ShareX | End user / productivity | https://getsharex.com/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Screenshot tool; confirm sensitive-data workflow. |
| Slack | End user / collaboration | https://slack.com/downloads/windows | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm workspace policy. |
| Snagit | End user / productivity | https://www.techsmith.com/download/snagit/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm license entitlement. |
| SQL Server Developer | Developer / SQL / data | https://www.microsoft.com/en-us/sql-server/sql-server-downloads | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Non-production/developer use only. |
| SQL Server Express | Developer / SQL / data | https://www.microsoft.com/en-us/sql-server/sql-server-downloads | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm workload limits before production use. |
| SQL Server Management Studio | Developer / SQL / data | https://learn.microsoft.com/en-us/ssms/download-sql-server-management-studio-ssms | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | SQL admin workstation tool. |
| Sysinternals Autoruns | Escalation admin / endpoint | https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use with change-control caution on production endpoints. |
| Sysinternals Process Explorer | Escalation admin / endpoint | https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Endpoint diagnostics. |
| Sysinternals PsExec/PSTools | Escalation admin / endpoint | https://learn.microsoft.com/en-us/sysinternals/downloads/psexec | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | High-risk admin tool; approval and logging required. |
| Sysinternals Suite | Escalation admin / endpoint | https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer known toolkit path and version recording. |
| Tableau Reader | LOB / reporting | https://www.tableau.com/products/reader/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm workbook/data handling policy. |
| TeamViewer | Security / remote / access | https://www.teamviewer.com/en-us/download/windows/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Require explicit client approval and remote-access policy alignment. |
| Terraform | Developer / cloud | https://developer.hashicorp.com/terraform/install | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm state/secrets workflow. |
| ThreatLocker | Security / endpoint | https://threatlocker.kb.help/deploying-threatlocker/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer tenant deployment package and policy approval. |
| TortoiseGit | Developer / source control | https://tortoisegit.org/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm Git workflow standard. |

### Approved V-Z

| App | Audience | Official Download | Hash / Security Report | Notes |
| -------- | -------- | -------- | -------- | -------- |
| Visual Studio Code | Developer / editor | https://code.visualstudio.com/download | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Control extensions/workspace trust where needed. |
| Visual Studio Community | Developer / IDE | https://visualstudio.microsoft.com/downloads/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm Community licensing eligibility. |
| VLC | End user / media | https://www.videolan.org/vlc/download-windows.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer official VideoLAN source only. |
| VMware Horizon Client | Security / remote / access | https://customerconnect.omnissa.com/downloads/#all_products | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Horizon Client downloads are now under Omnissa; confirm client platform version. |
| Webex | End user / collaboration | https://www.webex.com/downloads.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm org meeting policy. |
| Windows Admin Center | Escalation admin / Windows admin | https://www.microsoft.com/en-us/evalcenter/download-windows-admin-center | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm gateway/server placement and RBAC. |
| Windows Terminal | Escalation admin / shell | https://learn.microsoft.com/en-us/windows/terminal/install | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Prefer Store or winget source per client policy. |
| WinRAR | End user / productivity | https://www.win-rar.com/download.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm license entitlement. |
| WinSCP | Escalation admin / file transfer | https://winscp.net/eng/download.php | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Secure saved connection data. |
| WireGuard | Security / remote / access | https://www.wireguard.com/install/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm VPN profile source and policy. |
| Wireshark | Escalation admin / network | https://www.wireshark.org/download.html | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Capture only authorized traffic; protect packet data. |
| YubiKey Manager | Security / access | https://www.yubico.com/support/download/yubikey-manager/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Use for approved hardware key workflows. |
| Zoom | End user / collaboration | https://www.zoom.com/en/download/ | Record SHA-256 per version; verify publisher signature; VT: lookup captured SHA-256 in VirusTotal | Confirm org meeting policy. |

[Back to top](#top)

## LOB App Outage Flow

```md
1. Define the failed workflow in business terms: login, open company file, save drawing, print/export PDF, sync, report, transaction, import/export.
2. Determine blast radius: one user, one workstation, one RDS/Citrix host, one office, one client, all users.
3. Identify delivery model: local install, network share, SQL client/server, RDS RemoteApp, Citrix published app, VMware-hosted server, SaaS.
4. Check identity path: AD/Entra account, SSO, MFA, Conditional Access, app role/group, license, service account, expired secret/cert.
5. Check app host: server power, services, event logs, disk space, CPU/RAM, pending reboot, recent patch, security block.
6. Check database/backend: SQL service, database online state, disk space, backup job, connection string, DNS alias, port, credentials.
7. Check file dependencies: UNC path, share/NTFS permissions, file locks, offline files, DFS, profile path, temp path.
8. Check network path: DNS, gateway, VPN, VLAN, Meraki firewall rules, site-to-site VPN, WAN/ISP latency/loss.
9. Check security layers: SentinelOne, ThreatLocker, Defender, email security detonation/quarantine, firewall content filtering.
10. Check vendor status/release notes and open a vendor case when the app behavior is beyond infrastructure proof.
11. Validate with the affected workflow, not only service status.
12. Document root cause, evidence, workaround, durable fix, and prevention.
```

## QuickBooks Escalation

```md
1. Confirm QuickBooks year/version, company file path, single-user vs multi-user mode, and whether hosted/RDS is involved.
2. Confirm QuickBooks Database Server Manager is installed on the file host when multi-user access is required.
3. Check that the company file is not on unsupported storage or an unstable redirected/offline path.
4. Test from the server/host first, then from a known-good workstation/session.
5. Check Windows firewall, DNS, SMB access, file locks, ND/TLG files, and user permissions.
6. Run QuickBooks Tool Hub/File Doctor only after capturing error text and file path.
7. Validate open, login, switch to multi-user, create/save transaction, and backup.
```

Sources: https://quickbooks.intuit.com/learn-support/en-us/help-article/security-risk/set-install-multi-user-network-quickbooks-desktop/L9wNL8jbN_US_en_US  
Source: https://quickbooks.intuit.com/learn-support/en-us/help-articles/resolve-network-issues-with-quickbooks-file-doctor-test-results/00/261622

## AutoCAD / Bluebeam Escalation

```md
1. Confirm local vs RDS/Citrix usage, app version, license state, graphics mode, and whether the issue follows the user or file.
2. Separate file-specific corruption from app/session failure by testing a known-good drawing/PDF.
3. For AutoCAD slowness, test local disk vs network path and check xrefs, file server latency, graphics drivers, and profile corruption.
4. For Bluebeam, test sign-in, Studio access, plugin behavior, PDF-specific rendering, and printer/PDF export workflows.
5. Check security blocks for plugins, temp folders, licensing services, cloud/studio URLs, and update installers.
6. Validate by opening, editing/marking up, saving, printing/exporting, and reopening the affected file.
```

Sources: https://help.autodesk.com/view/ACADWEB/ENU/?caas=caas%2Fsfdcarticles%2Fsfdcarticles%2FGraphics-system-causes-slow-performance-in-AutoCAD.html  
Source: https://support.bluebeam.com/

## SQL-Backed App Flow

```md
1. Identify SQL server, instance, database, application service account, and connection string source.
2. Test DNS and port reachability to the SQL instance.
3. Check SQL Server service, SQL Browser if named instances require it, and Windows firewall.
4. Check SQL error log, Windows Application log, failed logins, database state, disk space, and recent backup/maintenance jobs.
5. Check recovery model, `log_reuse_wait_desc`, last full/differential/log backup, and whether the expected backup job truncates logs.
6. Confirm authentication mode and whether password, SPN, delegation, or service account changes occurred.
7. Validate with the app and with a direct SQL connectivity test from the affected host.
```

Source: https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/resolve-connectivity-errors-overview

## SSO / App Provisioning Flow

Use this when an app login works for some users but not others, attributes are missing, SCIM is stale, or Entra Connect says healthy but the app is wrong.

```md
1. Identify app integration type: SAML, OIDC, WS-Fed, password vaulting, SCIM, custom connector, or vendor sync agent.
2. Confirm user assignment, group assignment, app role, license, and provisioning scope.
3. Check Entra sign-in logs for app, timestamp, correlation ID, Conditional Access, and token claims.
4. Check provisioning logs for skipped users, attribute mapping, scoping filters, matching attributes, and vendor API errors.
5. For hybrid users, check on-prem attribute, OU filtering, sync rules, connector space, metaverse, and cloud user value.
6. For LDAP-backed apps, check search base, bind account, OU scope, group import scope, nested group handling, and app import logs.
7. For app registrations/API calls, compare delegated vs application permission, tenant/resource audience, admin consent, token claims, and required app roles.
8. Check app certificate/secret expiration and metadata URL/certificate rollover.
9. Use Graph to prove application object, service principal, app role assignments, delegated consent grants, and recent app-related directory audit logs.
10. Validate with one known-good user and one affected user.
11. Document whether the cause was identity, provisioning, app-side authorization, token/consent, or vendor-side ingestion.
```

Source: https://learn.microsoft.com/en-us/entra/identity/app-provisioning/application-provisioning-config-problem-no-users-provisioned  
Source: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/debug-saml-sso-issues  
Source: https://learn.microsoft.com/en-us/troubleshoot/azure/active-directory/troubleshoot-sign-in-saml-based-apps
Source: https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipal?view=graph-rest-1.0

## RDS / Citrix / VMware Hosted App Flow

```md
1. Identify broker/delivery path: direct RDP, RD Gateway, RD Web, RemoteApp, Citrix StoreFront/Gateway/Director, VMware console/vCenter.
2. Check whether login fails before launch, during launch, after profile load, or inside the app.
3. Check session host health: online, registration, drain mode, uptime, CPU/RAM, disk, handle/thread count, event logs, profile container, FSLogix if used.
4. Check user profile and printer mapping because hosted app issues often look like app failures.
5. Check licensing: RDS CALs, Citrix licenses, app licenses, Autodesk/Bluebeam/QuickBooks license state.
6. Check hypervisor: host alarms, datastore space, VM snapshots, VMware Tools, network adapter state, resource contention.
7. For random disconnects, check RD Gateway, CAP/RAP, NPS/RADIUS/MFA, UDP/TCP transport, SSL inspection, certificates, and load balancer persistence/idle timeouts.
8. For black windows/rendering issues, compare RemoteApp vs full desktop and test app hardware acceleration/GPU settings.
9. Validate with same user on another host and known-good user on same host.
```

Useful checks:

```powershell
Get-Process | Sort-Object Handles -Descending | Select-Object -First 15 Name,Id,Handles,Threads,CPU
Get-ChildItem "C:\ProgramData\FSLogix\Logs" -Recurse -Filter *.log | Sort-Object LastWriteTime -Descending | Select-Object -First 10 FullName,LastWriteTime
```

Sources: https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/troubleshoot-rds-session-connectivity-guidance  
Source: https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/director/troubleshoot-deployments/machines.html  
Source: https://docs.vmware.com/en/VMware-vSphere/

Graph evidence bridge: use Graph only for adjacent cloud proof in hosted-app incidents, such as Entra sign-ins, Conditional Access, MFA, user license, Intune/Cloud PC state, Defender alerts, app consent, and SharePoint/OneDrive/Exchange activity. Keep RDS, Citrix, VMware, FSLogix, SQL, and app logs as the authority for session-host and application behavior.

## Email Security Layer Flow

```md
1. Identify mail path: inbound, outbound, internal, hybrid, app relay, scanner/MFP, or vendor system.
2. Run Exchange message trace first, then check Barracuda, Avanan/Harmony, and Defender results.
3. Check quarantine, transport rules, connector changes, SPF/DKIM/DMARC, safe links/attachments, dynamic delivery, impersonation/BEC policies, and allow/block lists.
4. Confirm whether multiple filters are double-scoring or respecting another layer's spam verdict.
5. Avoid broad allow-listing. Prefer sender/domain/IP plus authentication alignment and narrow policy exceptions.
6. Validate by retesting with headers and documenting which layer made the final verdict.
```

Sources: https://documentation.campus.barracuda.com/wiki/display/EGD/Overview  
Source: https://sc1.checkpoint.com/documents/Harmony_Email_and_Collaboration/Topics-Harmony-Email-Collaboration-Admin-Guide/Email-Protection/Email-Protection.htm  
Source: https://learn.microsoft.com/en-us/defender-office-365/

<a id="saas-vendor-escalation-evidence-flow"></a>

## SaaS / Vendor Escalation Evidence Flow

Use this when the vendor may be at fault, but the MSP still needs to prove identity, network, client, and tenant-side evidence.

```md
1. Define the failed user workflow, tenant/org ID, affected users, affected sites, exact error, timestamp/time zone, and last known good time.
2. Check vendor status page and support portal, but also capture local proof: sign-in logs, Conditional Access result, DNS resolution, TLS/certificate, packet loss, firewall/proxy deny, and browser/app version.
3. For SaaS authentication outages, compare SSO vs local login, one known-good user, one affected user, app assignment, token claims, provisioning logs, and service principal/secret/cert state.
4. For ISP disputes, provide packet loss/latency path evidence, modem/CPE counters, direct-to-CPE test, public target tests, and timestamps matching user impact.
5. For DNS/vendor validation delays, prove authoritative DNS first, then recursive resolver propagation and vendor-side validation result.
6. Escalate with reproduction steps, evidence files, business impact, workaround, recent changes, and a clear request for vendor action.
```

## Scenario-Driven Quick Checks

Use this when the right domain is obvious but the exact proof point is easy to miss.

| Failure mode | Exact proof point | Confirming signal | Minimal fix | Prevention |
| -------- | -------- | -------- | -------- | -------- |
| Green backup, restore fails | SureBackup/health check, restore multiple points, repository logs | Inconsistent restore points or block/read errors | Preserve chain/evidence, confirm known-good/offsite copy, check repository health, then get approval for active full/reseed/cleanup | Scheduled restore tests |
| Secure channel mismatch | `Test-ComputerSecureChannel -Verbose`, Netlogon events | Secure channel test fails | Confirm DC/time path and get approval before `Reset-ComputerMachinePassword` | Monitor DC locator/time/DNS |
| Token bloat | Nested group review, Kerberos/access errors, `klist` | Permissions fail despite correct ACLs | Reduce nesting/group count | Group design review |
| Email delayed/missing | Message trace status and headers | Pending/moderated/quarantined plus rule/filter hit | Normalize rules/filtering | Rule review/change control |
| Spoof/legit mail conflict | SPF/DKIM/DMARC/composite auth headers | Alignment mismatch or auth fail | Fix DNS/auth alignment, narrow exception | Vendor sender documentation |
| RDS collapse | Handle/thread count, FSLogix/profile logs | Leak or profile lock with normal CPU/RAM | Patch app, clear bad session/profile lock | Host health counters |
| RD Gateway drops | Gateway/NPS logs, SSL inspection, LB timeout | Disconnects on gateway path only | Adjust timeout/persistence/bypass inspection | Gateway path monitoring |
| CA mobile block | Entra sign-in logs | App protection/compliance grant mismatch | Align CA grant controls | Report-only policy staging |
| Autopilot ESP stuck | ESP/IME logs, dependency chain, `dsregcmd /status` | Blocking app or hybrid join timing failure | Fix detection/dependency or simplify timing | Pilot deployments |
| Mixed DNS/split-brain | `nslookup name server`, `ipconfig /all` | Different answers by resolver | Standardize internal DNS/zone | DNS source-of-truth doc |
| VPN connected, no access | `route print`, firewall deny logs, return route | Missing client route or target subnet return path | Push route/fix ACL/return route | VPN subnet test matrix |
| SMB locking/slowness | LAN vs VPN timing, file locks, oplock test | Latency/file locks correlate with workflow | Move workflow/RDS/tune exclusions | Avoid SMB database files over WAN |
| Outlook profile/search/calendar drift | OWA comparison, Autodiscover/profile/indexing proof | OWA works while desktop profile/search/cache fails | Disable bad add-in, rebuild profile/index/cache after proof | Profile age/add-in/update review |
| Shared drive missing | Direct UNC, `gpresult`, group token, DFS target | UNC works but mapped drive/GPO does not | Refresh policy/token or fix GPO/DFS scope | Drive map ownership and path standards |
| Approved app install blocked | Intune/RMM return code, detection rule, publisher/hash, security logs | Install assignment is valid but local policy blocks | Fix detection/source or narrow allow/elevation | Approved app packaging and hash review |
| Wi-Fi auth failure | WLAN/NPS/RADIUS logs, cert chain, AP client event | Association succeeds but auth/DHCP fails | Fix certificate, group, NPS policy, or SSID assignment | Certificate expiry and RADIUS monitoring |
| Vendor says no issue | Local path evidence, sign-in/DNS/TLS/packet loss proof | User impact matches external dependency path | Escalate with timestamps and reproduction evidence | Vendor escalation evidence template |
| Invisible security block | ThreatLocker/SentinelOne logs by timestamp | Process blocked without user error | Confirm policy authority, then apply narrow allow/exclusion with approval | Policy precedence/change control |
| SQL logs filling | Recovery model, `log_reuse_wait_desc`, last log backup | Log backup/truncation not occurring | Restore log backup chain | SQL backup monitoring |
| Monitoring green outage | User-path transaction test | Heartbeat passes but app workflow fails | Fix failed dependency | Synthetic transaction monitor |

## Compliance-Aware Escalation Notes

HIPAA, PCI, SOC 2, and CJIS do not make every ticket a compliance incident, but they change evidence handling, access, retention, and client communication.

```md
1. Capture only needed evidence and avoid unnecessary PHI, cardholder data, CJIS data, secrets, or full message bodies.
2. Use named admin access and document elevation reason.
3. Preserve logs for auth failures, admin changes, security alerts, backup failures, and outages.
4. Use approved secure channels for credentials, exports, logs, screenshots, and client data.
5. For suspected data exposure, stop normal troubleshooting and start incident/security escalation.
6. Tie preventive actions to controls where possible: MFA, least privilege, logging, backup testing, patching, encryption, retention.
```

## Purview / Compliance Graph Proof

Use this for compliance-aware escalation evidence, not as a substitute for legal/compliance approval. Graph can help with Secure Score posture, eDiscovery case metadata, sensitivity label inventory, and Purview Audit query records; use the Purview portal for workflows that require reviewer controls, hold/search validation, export approval, or privileged compliance roles.

```powershell
Connect-MgGraph -Scopes "SecurityEvents.Read.All","SecurityActions.Read.All","eDiscovery.Read.All","SensitivityLabels.Read.All"

Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/secureScores"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/cases/ediscoveryCases"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/dataSecurityAndGovernance/sensitivityLabels"
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/security/auditLog/queries"
```

Sources: https://learn.microsoft.com/en-us/purview/compliance-manager  
Source: https://learn.microsoft.com/en-us/purview/compliance-manager-regulations-list
Source: https://learn.microsoft.com/en-us/graph/api/securescore-get?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/security-ediscovery-apioverview?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0  
Source: https://learn.microsoft.com/en-us/graph/api/resources/security-auditlogquery?view=graph-rest-1.0

## Coverage Watchlist

These topics are not full workflows yet, but they should be treated as known escalation expansion areas when new scenarios or client standards require them.

| Topic | Why it matters | First evidence path |
| -------- | -------- | -------- |
| GDAP / Partner Center / Lighthouse | MSP access, delegated admin, cross-tenant operations | Lighthouse, Partner Center, Entra audit logs |
| AVD | Hosted desktop delivery beyond RDS/Citrix/VMware/Windows 365 | Azure portal, Intune, Entra sign-ins, session host logs |
| macOS / iOS / Android endpoint triage | Mobile and non-Windows support path | Intune device record, compliance, app protection, platform logs |
| Certificates / NPS / RADIUS / PKI | VPN, Wi-Fi, RD Gateway, and machine auth failures | NPS logs, certificate chain, CA templates, revocation checks |
| Azure Files / DFS-R / file services | Cloud/hybrid file access and replication failures | Storage diagnostics, DFSR backlog/events, SMB path tests |
| Purview DLP workflow depth | Policy-match investigation and reviewer/export handling | Purview portal, Graph audit/compliance APIs |
| Software deployment tooling | Repeatable app installs and patching | Intune, Syxsense, winget, Chocolatey, Patch My PC policy |

Cross-links: [Operating Model](#1-operating-model), [Identity And Access](#3-identity-and-access), [Exchange Online](#5-exchange-online), [Windows Server](#9-windows-server), [Backups Veeam](#15-backups-veeam), [Backups Datto](#16-backups-datto), [Patching Syxsense](#17-patching-syxsense), [Outage Response](#22-outage-response)

[Back to top](#top)

---

# 28. Source Map

## Microsoft Graph And M365

- `Connect-MgGraph`: https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/connect-mggraph?view=graph-powershell-1.0
- `Invoke-MgGraphRequest`: https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/invoke-mggraphrequest?view=graph-powershell-1.0
- App provisioning troubleshooting: https://learn.microsoft.com/en-us/entra/identity/app-provisioning/application-provisioning-config-problem-no-users-provisioned
- App role assignment resource: https://learn.microsoft.com/en-us/graph/api/approleassignment-get?view=graph-rest-1.0
- Assigned license: https://learn.microsoft.com/en-us/graph/api/resources/assignedlicense?view=graph-rest-1.0
- Authentication methods: https://learn.microsoft.com/en-us/graph/authenticationmethods-get-started
- Authentication methods overview: https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethods-overview?view=graph-rest-1.0
- BitLocker recovery key get: https://learn.microsoft.com/en-us/graph/api/bitlockerrecoverykey-get?view=graph-rest-1.0
- BitLocker recovery keys list: https://learn.microsoft.com/en-us/graph/api/bitlocker-list-recoverykeys?view=graph-rest-1.0
- Calendar events API: https://learn.microsoft.com/en-us/graph/api/calendar-list-events?view=graph-rest-1.0
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks
- Cloud PC API overview: https://learn.microsoft.com/en-us/graph/cloudpc-concept-overview
- Cloud PC list API: https://learn.microsoft.com/en-us/graph/api/virtualendpoint-list-cloudpcs?view=graph-rest-1.0
- Conditional Access named locations: https://learn.microsoft.com/en-us/graph/api/conditionalaccessroot-list-namedlocations?view=graph-rest-1.0
- Conditional Access policy resource: https://learn.microsoft.com/en-us/graph/api/resources/conditionalaccesspolicy
- Conditional Access troubleshooting: https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access
- Directory audits API: https://learn.microsoft.com/en-us/graph/api/directoryaudit-list?view=graph-rest-1.0
- Entra audit logs overview: https://learn.microsoft.com/en-us/graph/api/resources/azure-ad-auditlog-overview?view=graph-rest-1.0
- Exchange Autodiscover troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/exchange/outlook-issues/issues-when-using-autodiscover-service
- Exchange message trace resource: https://learn.microsoft.com/en-us/graph/api/resources/exchangemessagetrace?view=graph-rest-1.0
- Exchange transport and mailbox rules troubleshooting: https://support.microsoft.com/en-au/topic/transport-and-mailbox-rules-in-exchange-online-or-on-premises-exchange-server-don-t-work-as-expected-8729e935-4b04-f849-5998-0a5074d594e8
- Graph message trace list API: https://learn.microsoft.com/en-us/graph/api/messagetracingroot-list-messagetraces?view=graph-rest-1.0
- Graph message trace onboarding: https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/graph-api-message-trace
- Graph PowerShell get started: https://learn.microsoft.com/en-us/powershell/microsoftgraph/get-started?view=graph-powershell-1.0
- Graph PowerShell overview: https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview?view=graph-powershell-1.0
- Identity Governance Graph resource: https://learn.microsoft.com/en-us/graph/api/resources/identitygovernance?view=graph-rest-1.0
- Identity Governance overview: https://learn.microsoft.com/en-us/graph/api/resources/identitygovernance-overview?view=graph-rest-beta
- Intune compliance policy: https://learn.microsoft.com/en-us/graph/api/resources/intune-deviceconfig-devicecompliancepolicy?view=graph-rest-1.0
- Intune detected apps: https://learn.microsoft.com/en-us/graph/api/resources/intune-devices-detectedapp?view=graph-rest-1.0
- Intune device configuration: https://learn.microsoft.com/en-us/graph/api/resources/intune-device-cfg-conceptual?view=graph-rest-1.0
- Intune Graph APIs: https://learn.microsoft.com/en-us/intune/intune-service/developer/intune-graph-apis
- Intune RBAC overview: https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/overview
- Intune Win32 app management/detection: https://learn.microsoft.com/en-us/intune/app-management/deployment/add-win32
- Intune Windows security baseline settings: https://learn.microsoft.com/en-us/intune/device-security/security-baselines/ref-windows-mdm-settings
- License details: https://learn.microsoft.com/en-us/graph/api/resources/licensedetails?view=graph-rest-1.0
- Lighthouse API overview: https://learn.microsoft.com/en-us/graph/managedtenants-concept-overview
- Mailbox message rules API: https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messagerules?view=graph-rest-1.0
- Mailbox settings API: https://learn.microsoft.com/en-us/graph/api/user-get-mailboxsettings?view=graph-rest-1.0
- Microsoft Graph security API overview: https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview?view=graph-rest-1.0
- Microsoft Graph security alerts_v2: https://learn.microsoft.com/en-us/graph/api/security-list-alerts_v2?view=graph-rest-1.0
- Microsoft Graph security incidents: https://learn.microsoft.com/en-us/graph/api/security-list-incidents?view=graph-rest-1.0
- Microsoft Graph security resource: https://learn.microsoft.com/en-us/graph/api/resources/security?view=graph-rest-1.0
- Microsoft Graph Universal Print: https://learn.microsoft.com/en-us/graph/universal-print-concept-overview
- New EAC message trace: https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/new-message-trace
- OneDrive/SharePoint permissions: https://learn.microsoft.com/en-us/onedrive/developer/rest-api/concepts/permissions_reference?view=odsp-graph-online
- PIM API concepts: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-apis
- PIM Graph tutorial: https://learn.microsoft.com/en-us/graph/tutorial-assign-azureadroles
- PIM PowerShell: https://learn.microsoft.com/en-us/powershell/microsoftgraph/how-to-assign-microsoft-entra-roles-in-pim?view=graph-powershell-1.0
- Purview eDiscovery API: https://learn.microsoft.com/en-us/graph/api/resources/security-ediscovery-apioverview?view=graph-rest-1.0
- Purview Audit query resource: https://learn.microsoft.com/en-us/graph/api/resources/security-auditlogquery?view=graph-rest-1.0
- Purview Audit query records: https://learn.microsoft.com/en-us/graph/api/security-auditlogquery-list-records?view=graph-rest-1.0
- Risky user resource: https://learn.microsoft.com/en-us/graph/api/resources/riskyuser?view=graph-rest-1.0
- SAML SSO troubleshooting: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/debug-saml-sso-issues
- Secure Score API: https://learn.microsoft.com/en-us/graph/api/securescore-get?view=graph-rest-1.0
- Sensitivity labels API: https://learn.microsoft.com/en-us/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0
- Service announcement resource: https://learn.microsoft.com/en-us/graph/api/resources/serviceannouncement?view=graph-rest-1.0
- Service health issues API: https://learn.microsoft.com/en-us/graph/api/serviceannouncement-list-issues?view=graph-rest-1.0
- Service principal app role assignments: https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list-approleassignedto?view=graph-rest-1.0
- Service principal resource: https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipal?view=graph-rest-1.0
- SharePoint site resource: https://learn.microsoft.com/en-us/onedrive/developer/rest-api/resources/site?view=odsp-graph-online
- Sign-ins API: https://learn.microsoft.com/en-us/graph/api/signin-list?view=graph-rest-1.0
- Teams API licensing/payment models: https://learn.microsoft.com/en-us/graph/teams-licenses
- Teams Call Quality Dashboard: https://learn.microsoft.com/en-us/microsoftteams/cqd-what-is-call-quality-dashboard
- Teams call records API: https://learn.microsoft.com/en-us/graph/api/resources/callrecords-api-overview
- Universal Print resource: https://learn.microsoft.com/en-us/graph/api/resources/print?view=graph-rest-1.0
- Windows Autopatch update controls: https://learn.microsoft.com/en-us/windows/deployment/update/deployment-service-feature-updates
- Windows LAPS Intune overview: https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-laps-overview
- Windows LAPS Graph local credentials: https://learn.microsoft.com/en-us/graph/api/resources/devicelocalcredentialinfo?view=graph-rest-1.0
- Teams QoS/call quality monitoring: https://learn.microsoft.com/en-us/microsoftteams/monitor-call-quality-qos
- Windows Autopilot documentation: https://learn.microsoft.com/en-us/autopilot/
- Windows Autopilot requirements: https://learn.microsoft.com/en-us/autopilot/requirements
- Windows device enrollment guide for Intune: https://learn.microsoft.com/en-us/mem/intune/fundamentals/deployment-guide-enrollment-windows

## Windows Server And Client

- AD replication troubleshooting: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/troubleshoot/Troubleshooting-Active-Directory-Replication-Problems
- Always On VPN overview: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/overview-always-on-vpn
- DCDiag: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag
- DHCP basics: https://learn.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics
- DHCP server events: https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-server-events
- DHCP troubleshooting: https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-dhcp-issue
- DNS client troubleshooting: https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-client
- DNS server troubleshooting: https://learn.microsoft.com/en-us/windows-server/networking/dns/troubleshoot/troubleshoot-dns-server
- Printer troubleshooting: https://support.microsoft.com/en-us/windows/fix-printer-connection-and-printing-problems-in-windows-fb830bff-7702-6349-33cd-9443fe987f73
- VPN/AOVPN troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-remote-access-vpn-and-aovpn-guidance
- VSS in-box writers: https://learn.microsoft.com/en-us/windows/win32/vss/in-box-vss-writers
- VSS writers missing: https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/no-vss-writers-listed-run-vssadmin-list-writers
- Windows fast logon optimization: https://support.microsoft.com/en-gb/topic/description-of-the-windows-fast-logon-optimization-feature-9ca41d24-0210-edd8-08b0-21b772c534b7

## Vendor / Stack Sources

- AutoCAD slow performance troubleshooting: https://help.autodesk.com/view/ACADWEB/ENU/?caas=caas%2Fsfdcarticles%2Fsfdcarticles%2FGraphics-system-causes-slow-performance-in-AutoCAD.html
- AutoCAD support: https://www.autodesk.com/support/technical/product/autocad
- Barracuda Email Gateway Defense docs: https://documentation.campus.barracuda.com/wiki/display/EGD/Overview
- Bluebeam support: https://support.bluebeam.com/
- Check Point Harmony Email admin guide: https://sc1.checkpoint.com/documents/Harmony_Email_and_Collaboration/Topics-Harmony-Email-Collaboration-Admin-Guide/Email-Protection/Email-Protection.htm
- Cisco Meraki documentation: https://documentation.meraki.com/
- Cisco Meraki troubleshooting: https://documentation.meraki.com/General_Administration/Troubleshooting_and_Support
- Citrix Director machine troubleshooting: https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/director/troubleshoot-deployments/machines.html
- Citrix Virtual Apps and Desktops docs: https://docs.citrix.com/en-us/citrix-virtual-apps-desktops
- ConnectWise docs: https://docs.connectwise.com/
- ConnectWise PSA developer/API: https://developer.connectwise.com/Products/ConnectWise_PSA
- ConnectWise PSA service desk: https://docs.connectwise.com/ConnectWise_Documentation/060
- Datto backup error alerts: https://continuity.datto.com/help/Content/kb/siris-alto-nas/360041302892.html
- Datto backup logs: https://continuity.datto.com/help/Content/kb/siris-alto-nas/205300620.html
- Datto backup request error: https://continuity.datto.com/help/Content/kb/siris-alto-nas/360022685712.html
- Datto Windows Agent advanced troubleshooting: https://continuity.datto.com/help/Content/kb/siris-alto-nas/115002777223.html
- Defender for Office 365 docs: https://learn.microsoft.com/en-us/defender-office-365/
- GitLab SentinelOne troubleshooting reference: https://handbook.gitlab.com/handbook/security/corporate/systems/sentinelone/troubleshooting/
- Purview Compliance Manager: https://learn.microsoft.com/en-us/purview/compliance-manager
- Purview Compliance Manager regulations list: https://learn.microsoft.com/en-us/purview/compliance-manager-regulations-list
- QuickBooks Desktop support: https://quickbooks.intuit.com/learn-support/en-us/quickbooks-desktop-help/
- QuickBooks File Doctor network troubleshooting: https://quickbooks.intuit.com/learn-support/en-us/help-articles/resolve-network-issues-with-quickbooks-file-doctor-test-results/00/261622
- QuickBooks multi-user network setup: https://quickbooks.intuit.com/learn-support/en-us/help-article/security-risk/set-install-multi-user-network-quickbooks-desktop/L9wNL8jbN_US_en_US
- RDS session connectivity: https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/troubleshoot-rds-session-connectivity-guidance
- RDS troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/remote-desktop-services-overview
- ScreenConnect docs: https://docs.connectwise.com/ScreenConnect_Documentation
- SentinelOne/Barracuda offline troubleshooting PDF: https://campus.barracuda.com/download/pdf/article/35982/
- SQL Server connectivity troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/resolve-connectivity-errors-overview
- SQL Server troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/sql/
- Syxsense CMS requirements: https://www.syxsense.com/wp-content/uploads/2019/06/CMS-Communication-Requirements.pdf
- Syxsense communication requirements: https://www.syxsense.com/wp-content/uploads/2021/08/Syxsense-Communication-Requirements-August-2020.pdf
- Syxsense patch management: https://www.syxsense.com/patch-management
- ThreatLocker agent connection tutorial: https://watchmydc.net/troubleshoot-agent-connection-issues-threatlocker/
- ThreatLocker AV coexistence/paths: https://threatlocker.kb.help/working-with-your-existing-antivirus/
- ThreatLocker deployment: https://threatlocker.kb.help/deploying-threatlocker/
- Veeam repository capacity planning: https://helpcenter.veeam.com/docs/one/userguide/capacity_planning_for_repositories.html?ver=13
- Veeam repository metrics: https://helpcenter.veeam.com/docs/mp/backup_reference/veeam_sobr.html
- VMware vSphere docs: https://docs.vmware.com/en/VMware-vSphere/

[Back to top](#top)

---

# 29. Index

| Topic | Jump |
| -------- | -------- |
| Active Directory | [Active Directory](#10-active-directory) |
| Always On VPN | [VPN And Remote Users](#13-vpn-and-remote-users) |
| App registration consent | [Identity And Access](#app-registration-enterprise-app-graph-proof), [MSP Stack And LOB Escalation](#sso-app-provisioning-flow) |
| Approved apps | [Approved Apps And Install Sources](#approved-apps-and-install-sources) |
| Authentication methods | [Identity And Access](#3-identity-and-access) |
| AutoCAD | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Autopilot CIS build | [Endpoint And Intune](#cloud-autopilot-secure-cis-build-standard) |
| Autopilot CIS workbook | [Autopilot CIS Deployment Workbook.xlsx](<Autopilot CIS Deployment Workbook.xlsx>) |
| Avanan | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Backup failure | [Backups Veeam](#15-backups-veeam), [Backups Datto](#16-backups-datto) |
| Barracuda Email Security | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| BitLocker recovery | [Endpoint And Intune](#bitlocker-recovery-key-flow) |
| Bluebeam | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Break-glass | [Credential And Admin Access Handling](#20-credential-and-admin-access-handling) |
| CIS benchmark mapping | [Endpoint And Intune](#cloud-autopilot-secure-cis-build-standard) |
| Citrix | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Compliance | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Conditional Access | [Identity And Access](#3-identity-and-access) |
| ConnectWise | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Datto | [Backups Datto](#16-backups-datto) |
| Defender XDR | [Security SentinelOne](#microsoft-defender-xdr-graph-correlation) |
| DHCP | [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services) |
| DNS | [DNS DHCP And Core Network Services](#11-dns-dhcp-and-core-network-services) |
| Entra audit logs | [Identity And Access](#entra-audit-and-risk-proof) |
| Exchange Online | [Exchange Online](#5-exchange-online) |
| Graph PowerShell | [Graph-First Admin Model](#2-graph-first-admin-model) |
| Install sources | [Approved Apps And Install Sources](#approved-apps-and-install-sources) |
| Intune | [Endpoint And Intune](#8-endpoint-and-intune) |
| License issue | [Microsoft 365 Admin](#4-microsoft-365-admin) |
| Message trace | [Exchange Online](#5-exchange-online) |
| Microsoft 365 service health | [Microsoft 365 Admin](#4-microsoft-365-admin) |
| MFA audit | [Identity And Access](#3-identity-and-access) |
| Meraki | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation), [Networking And Firewalls](#12-networking-and-firewalls) |
| MSP stack | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| OneDrive | [SharePoint And OneDrive](#6-sharepoint-and-onedrive) |
| Outlook client | [Exchange Online](#outlook-client-profile-search-flow) |
| Outage | [Outage Response](#22-outage-response) |
| PIM | [Credential And Admin Access Handling](#20-credential-and-admin-access-handling) |
| Printers | [Printers And Print Servers](#14-printers-and-print-servers) |
| QuickBooks | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| Quick Reference URLs | [Quick Reference URLs](#quick-reference-urls) |
| RCA | [Root Cause Analysis](#23-root-cause-analysis) |
| RDS | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation), [VPN And Remote Users](#13-vpn-and-remote-users) |
| ScreenConnect | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| SentinelOne | [Security SentinelOne](#18-security-sentinelone) |
| Scenario quick checks | [MSP Stack And LOB Escalation](#scenario-driven-quick-checks) |
| SHA-256 validation | [Approved Apps And Install Sources](#approved-apps-and-install-sources) |
| SharePoint | [SharePoint And OneDrive](#6-sharepoint-and-onedrive) |
| Shared drive | [Windows Server](#file-share-permission-deleted-item-flow) |
| SaaS escalation | [SaaS / Vendor Escalation Evidence Flow](#saas-vendor-escalation-evidence-flow) |
| SQL Server | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| SSO app provisioning | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation), [Identity And Access](#3-identity-and-access) |
| Syxsense | [Patching Syxsense](#17-patching-syxsense) |
| Teams | [Teams](#7-teams) |
| Teams call records | [Teams](#teams-graph-research-paths) |
| ThreatLocker | [Security ThreatLocker](#19-security-threatlocker) |
| Veeam | [Backups Veeam](#15-backups-veeam) |
| VMware | [MSP Stack And LOB Escalation](#27-msp-stack-and-lob-escalation) |
| VPN | [VPN And Remote Users](#13-vpn-and-remote-users) |
| Wi-Fi authentication | [Networking And Firewalls](#wi-fi-8021x-isp-evidence-flow) |
| Windows Server | [Windows Server](#9-windows-server) |

[Back to top](#top)

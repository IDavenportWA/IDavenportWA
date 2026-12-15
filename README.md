<div align="center">

# Isaac Davenport

**IT Systems Engineer · macOS fleets · identity & access · endpoint compliance**

Seattle/Tacoma · 8+ years in enterprise IT

<img src="https://img.shields.io/badge/Jamf_Pro-374151?style=flat-square" alt="Jamf Pro">
<img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS">
<img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=flat-square" alt="Microsoft Entra ID">
<img src="https://img.shields.io/badge/Intune-0078D4?style=flat-square" alt="Intune">
<img src="https://img.shields.io/badge/Okta-007DC1?style=flat-square&logo=okta&logoColor=white" alt="Okta">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/zsh_%2F_Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="zsh and Bash">

[isaacdavenportwa.dev](https://www.isaacdavenportwa.dev) · [LinkedIn](https://www.linkedin.com/in/isaacdavenportwa)

</div>

I design and run Apple device fleets and the identity infrastructure behind them, and I build the tooling that proves the controls are actually working on every endpoint.

<table>
<tr>
<td align="center" width="25%"><h2>2,800+</h2>macOS endpoints managed</td>
<td align="center" width="25%"><h2>82% → 98%</h2>endpoint compliance</td>
<td align="center" width="25%"><h2>80%</h2>faster onboarding</td>
<td align="center" width="25%"><h2>0</h2>audit findings, GCC High</td>
</tr>
</table>

---

## Featured: A.S.H. (Agent Self-Heal)

<a href="https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/AgentSelfHeal"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/AgentSelfHeal/images/ash-banner.png" alt="A.S.H. Agent Self-Heal" width="100%"></a>

**A.S.H.** (Agent Self-Heal) uses **W.R.E.N.C.H.** to troubleshoot: Watches, Repairs, Enforces, Nudges, Checks, Heals. It keeps the apps a Mac must have (EDR, VPN, DLP) installed, running and current, and only opens a ticket once the automation has run out of moves. A rewrite, for this portfolio, of the pattern behind the 82% → 98% compliance push.

- Restart, then reinstall, then escalate once to Slack, Teams or a ticket queue
- A compliance deadline, with each app's own icon, and a mascot (Agent ASH) the service desk can rename and re-skin
- A Self Service troubleshooter: scans the Mac, fixes one step at a time, understands problems typed in plain words ("my mouse stopped working"), and logs every fix as data
- Works offline, with a fix-rate report built from the issue log and an updater that checks each new release before it goes into Jamf Pro
- Configured from one profile, App Auto-Patch style, with versioned releases and 85 automated tests that run in CI before anything ships

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/AgentSelfHeal/images/couldnt-fix.png" alt="A.S.H.: couldn't fix, with support contacts"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/AgentSelfHeal/images/fixed.png" alt="A.S.H.: fixed"></td>
</tr>
</table>

---

## Featured: ForcePlatformSSO

**Finds Macs that never finished Platform SSO registration, and walks the user through it.** On an enrolled Mac the profile can install fine while the registration prompt goes unseen. Nothing errors and no dashboard shows it, but the device never gets trusted. This closes that gap with no Jamf triggers, API calls or scope changes.

- Checks Touch ID first, since Platform SSO binds its key to a fingerprint, and opens the settings if none is enrolled
- Restarts `AppSSOAgent` to bring the missed prompt back, then one card ticks off each step live
- Runs `jamfAAD` on success so compliance updates before the user is told they're done; exits `1` on timeout so the policy reports the failure
- **Ran in production** against Microsoft Entra ID across a 300-Mac fleet; validated against Okta in a developer tenant

<table>
<tr>
<td width="50%"><a href="https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/ForcePlatformSSO"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/ForcePlatformSSO/images/status-finishing.png" alt="ForcePlatformSSO: registration finishing"></a></td>
<td width="50%"><a href="https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/ForcePlatformSSO"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/ForcePlatformSSO/images/registration-complete.png" alt="ForcePlatformSSO: all set"></a></td>
</tr>
</table>

---

## What I've done

| | |
|---|---|
| **Fleet scale** | Managed macOS fleets from **300 to 2,800+ endpoints** with Jamf Pro and Intune in global enterprise environments |
| **Compliance** | Drove endpoint compliance from **82% → 98%** with self-healing remediation and smart group engineering |
| **Platform SSO** | Engineered a phased rollout across a Mac fleet, with custom tooling that catches silent enrollment failures. Production against Microsoft Entra ID; validated against Okta in a developer tenant |
| **Automation** | Cut onboarding and provisioning time by **80%** with Jamf workflow automation and Okta lifecycle management (joiner / mover / leaver) |
| **Regulated environments** | **Zero audit findings** across two review cycles on a Federal/DoD GCC High tenant, and full **14-day patching SLAs** under UK Cyber Essentials |
| **AI governance** | Ran the AI tool-approval program: inventoried the AI apps on the fleet, moved from a blocklist to an allowlist with a staged pilot, and governed GitHub Copilot and Claude Code adoption |

---

## Repositories

| Repo | What it does |
|---|---|
| [**jamf-toolkit**](https://github.com/IDavenportWA/jamf-toolkit) | Scripts, Extension Attributes and configuration profiles for Jamf Pro, each with its own README. A.S.H. (Agent Self-Heal), Platform SSO enrollment-gap remediation, restart and patch prompts |
| [**jamf-fleet-reports**](https://github.com/IDavenportWA/jamf-fleet-reports) | Python automation for Jamf Pro fleet operations: compliance reporting, stale devices, smart group audits, policy drift. **Read-only by design**, OAuth2 client credentials |
| [**jamf-compliance-bridge**](https://github.com/IDavenportWA/jamf-compliance-bridge) | Syncs Jamf smart-group compliance into Okta and Entra ID groups, so Conditional Access gates on live device health. **Dry-run by default** |

### In production

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/ForcePlatformSSO"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/ForcePlatformSSO/images/status-card.png" alt="ForcePlatformSSO status card"></a><br><sub><b>ForcePlatformSSO</b><br>walks the user through Platform SSO registration</sub></td>
<td width="33%" valign="top"><a href="https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/RestartMac"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/RestartMac/images/restart-required-defer.png" alt="RestartMac deferrable prompt"></a><br><sub><b>RestartMac</b><br>deferrable restart prompt, firmer as uptime grows</sub></td>
<td width="33%" valign="top"><a href="https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/AgentSelfHeal"><img src="https://raw.githubusercontent.com/IDavenportWA/jamf-toolkit/main/Scripts/AgentSelfHeal/images/prompt.png" alt="A.S.H. reinstall prompt"></a><br><sub><b>A.S.H.</b><br>reinstall prompt with deferrals</sub></td>
</tr>
</table>

### Controls, and the evidence they work

Several tools in `jamf-toolkit` come in **pairs**: a control that enforces something, and an Extension Attribute that proves it is happening on a given device.

| Control | Verified by |
|---|---|
| [Jamf Connect privilege elevation](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ConfigProfiles/JamfConnectPrivilegeElevation): 15-minute self-service admin with a mandatory reason | [Elevation reasons](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ExtensionAttributes/PrivilegeElevationReasons) |
| [A.S.H. (Agent Self-Heal)](https://github.com/IDavenportWA/jamf-toolkit/tree/main/Scripts/AgentSelfHeal): keeps required security apps healthy, with a compliance deadline | [ASHhealth](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ExtensionAttributes/ASHhealth) |
| AI app allowlist | [AI app inventory](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ExtensionAttributes/AIAppInventory) |
| [VS Code extension allowlist](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ConfigProfiles/VSCodeEnterpriseRestrictions): blocks unapproved AI assistants | [Installed extensions](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ExtensionAttributes/VSCodeExtensions) |
| FileVault enforcement | [Secure token holders](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ExtensionAttributes/SecureTokenUsers) |
| App Auto-Patch | [Per-title patch results](https://github.com/IDavenportWA/jamf-toolkit/tree/main/ExtensionAttributes/AppAutoPatchStatus) |

"The profile is scoped" and "the thing is actually happening on this endpoint" are different claims. Only the second one is evidence.

---

## Toolbox

| Area | |
|---|---|
| **MDM & Endpoint** | Jamf Pro · Platform SSO · Microsoft Intune · Apple Business Manager · macOS security baselines |
| **Identity** | Microsoft Entra ID · Okta · Conditional Access · SSO · SCIM provisioning (app-level: Adobe, Expensify, HRIS) · Active Directory |
| **Cloud & Automation** | AWS · Azure · Python · zsh / Bash · PowerShell · Docker · Jamf API |
| **ITSM & Collaboration** | Jira · Confluence · ServiceNow · Microsoft 365 · Zoom & Teams Admin |

## Certifications

| | |
|---|---|
| **Apple / Jamf** | Jamf Certified Tech · Jamf Certified Associate · Jamf Protect Associate |
| **Identity** | Okta Certified Professional |
| **Cloud** | AWS Solutions Architect, Developer, SysOps Administrator (Associate) · Azure Administrator (AZ-104) |
| **Security & Foundations** | CompTIA Security+ · PenTest+ · Cloud+ · Network+ · A+ |

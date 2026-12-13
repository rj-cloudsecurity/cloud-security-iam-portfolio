# IAM Portfolio

Hi, I'm Robert-Jan. I'm working towards a career in Identity & Access Management (IAM) and Microsoft cloud administration, with a focus on Microsoft Entra ID and Azure. This repository shows what I have learned, and more importantly what I have built and tested myself in Microsoft Entra ID.

**Microsoft certifications in 2026:** AZ-900, SC-900, AZ-104 and SC-300 (Identity and Access Administrator Associate).

Now: working through practical scenarios in my own test tenant and expanding this portfolio. I'm looking for my first role in IAM or Microsoft 365 / Azure administration.

---

## Start here
- [Sandbox](/00-sandbox/README.md): what I built and tested myself in my own Microsoft Entra ID tenant
- [Scenarios](/00-sandbox/02-scenarios/): realistic IAM work situations that I work through from start to finish. First completed: [S01 No standing Global Administrators (PIM)](/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md) and [S02 Conditional Access baseline](/00-sandbox/02-scenarios/s02-conditional-access-baseline.md). Five more are planned, for example a joiner-mover-leaver process.
- [SC-300 Hands-on Review](/04-sc300/exam-prep/sc300-hands-on-review.md): where each setting lives in the portal, and what I tried myself

---

## What I can demonstrate
Through labs and scenarios in my own test tenant I have hands-on experience with:

- Creating and managing users, groups, licences and access, including dynamic groups and administrative units
- Privileged access with PIM: eligible roles, activation with MFA and approval, access reviews ([S01](/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md))
- Designing, rolling out and testing Conditional Access policies with report-only mode, the What If tool and sign-in logs ([S02](/00-sandbox/02-scenarios/s02-conditional-access-baseline.md))
- Finding out why a policy does or does not apply, for example an eligible versus an active role assignment
- Registering and securing applications: app registrations, SSO, Graph permissions
- Managing Azure resources such as virtual machines, storage, networking and backup, in guided labs
- Using Azure CLI and PowerShell for basic administrative tasks, in guided labs
- Documenting changes, test results, limitations and lessons learned

My experience comes from my own lab environment and guided exercises, not from production environments.

---

## Guided labs, own exercises and scenarios
So it is clear how much of this I worked out myself:

| Type | What it is | Examples |
|------|------------|----------|
| Guided labs | Step-by-step labs from the Microsoft Learn modules | [AZ-900: 5 labs](/01-az900/labs/), [AZ-104: 27 labs](/03-az104/labs/), [SC-300 labs](/04-sc300/labs/) |
| Own exercises | Numbered exercises based on Microsoft Learn modules and topics from practice exams, with assignments drafted with AI. I carry them out myself in my own test tenant | [Oceanic Airlines sandbox](/00-sandbox/01-oceanic-airlines/) |
| Practical scenarios | Realistic work situations that I work out from start to finish, with results and limitations | [S01 PIM](/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md), [S02 Conditional Access](/00-sandbox/02-scenarios/s02-conditional-access-baseline.md) |

---

## Certifications
| # | Certification | Status | Date |
|---|--------------|--------|------|
| 01 | AZ-900 – Azure Fundamentals | ✅ Passed | March 12, 2026 |
| 02 | SC-900 – Security, Compliance & Identity Fundamentals | ✅ Passed | April 8, 2026 |
| 03 | AZ-104 – Azure Administrator Associate | ✅ Passed | June 29, 2026 |
| 04 | SC-300 – Identity and Access Administrator Associate | ✅ Passed | November 20, 2026 |

---

## What I have practised hands-on (Microsoft Entra ID)
All of this was done in my own test tenant, a fictional company called Oceanic Airlines. Each exercise is a numbered entry in the [sandbox](/00-sandbox/01-oceanic-airlines/).

| Area | Examples |
|------|----------|
| Users, groups & licences | Bulk create users, bulk invite guests, dynamic groups, group-based licensing, restore deleted users |
| Administrative control | Administrative units, scoped password reset, custom security attributes, role-based tests (Helpdesk and User Administrator) |
| Privileged access | Eligible role assignments in PIM, activation with MFA and approval, emergency access accounts, access review of privileged roles ([scenario S01](/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md)) |
| Authentication | SSPR methods, blocking legacy authentication, MFA for guests, sign-in risk policy |
| Conditional Access | Baseline of six policies (legacy authentication, MFA for administrators, all users and guests, country block, sign-in risk) with report-only rollout and What If ([scenario S02](/00-sandbox/02-scenarios/s02-conditional-access-baseline.md)), policies with device filters, terms of use, and Global Secure Access security profiles |
| Applications | App registrations, client secrets, multitenant and daemon apps, Graph application permissions, gallery apps with SSO, self-service access, My Apps collections |
| Identity governance | Access packages, access reviews, lifecycle of external users |
| Monitoring | Audit logs, sign-in success rate of an app |
| Global Secure Access | Activation, web content filtering, security profiles |

Where something was not possible in my tenant (for example Azure resource roles in PIM without a subscription), it is written down as a limitation. I only describe what actually worked.

---

## Repository structure
```bash
cloud-security-iam-portfolio/
├── 00-sandbox/       # my own tenant: exercises and scenarios
├── 01-az900/         # notes, labs, exam prep
├── 02-sc900/         # notes, exam prep
├── 03-az104/         # notes, 27 labs, exam prep
└── 04-sc300/         # notes, labs, exam prep
```

---

## Contents

### 00 — Sandbox
- [Sandbox explanation](/00-sandbox/README.md)
- [Oceanic Airlines](/00-sandbox/01-oceanic-airlines/): numbered exercises in my test tenant, from Microsoft Learn and practice questions
- [Scenarios](/00-sandbox/02-scenarios/): realistic work situations for an IAM role (2 of 7 completed)

### 01 — AZ-900: Azure Fundamentals
- [Learn Notes](/01-az900/notes/az900-learn-notes.md)
- [Exam Preparation](/01-az900/exam-prep/az900-exam-prep.md)
- [Labs](/01-az900/labs/): 5 labs, each done in the Azure Portal, Azure CLI and PowerShell

### 02 — SC-900: Security, Compliance, and Identity Fundamentals
- [Learn Notes](/02-sc900/notes/sc900-learn-notes.md), [Identity & Security Clusters](/02-sc900/notes/sc900-identity-security-clusters.md), [Abbreviations](/02-sc900/notes/sc900-abbreviations.md)
- [Exam Preparation](/02-sc900/exam-prep/sc900-exam-prep.md), [Exam Strategy](/02-sc900/exam-prep/sc900-exam-strategy.md), [Exam Last Push](/02-sc900/exam-prep/sc900-last-push.md)

### 03 — AZ-104: Azure Administrator Associate
- Notes: [LP1 Prerequisites](/03-az104/notes/lp1-prerequisites.md), [LP2 Identities & Governance](/03-az104/notes/lp2-identities-governance.md), [LP3 Storage](/03-az104/notes/lp3-storage.md), [LP4 Compute](/03-az104/notes/lp4-compute.md), [LP5 Networking](/03-az104/notes/lp5-networking.md), [LP6 Monitor & Backup](/03-az104/notes/lp6-monitor-backup.md)
- [Exam Preparation](/03-az104/exam-prep/az104-exam-prep.md), [Quick Reference](/03-az104/exam-prep/az104-quick-reference.md)
- [27 hands-on labs](/03-az104/labs/) completed via Microsoft Learn

### 04 — SC-300: Identity and Access Administrator Associate
- Notes: [LP1 Identity in Entra ID](/04-sc300/notes/lp1-explore-identity-in-microsoft-entra-id.md), [LP2 Identity management](/04-sc300/notes/lp2-implement-an-identity-management-solution-using-microsoft-entra-id.md), [LP3 Authentication and access management](/04-sc300/notes/lp3-implement-an-authentication-and-access-management-solution.md), [LP4 Access management for apps](/04-sc300/notes/lp4-implement-access-management-for-apps.md), [LP5 Identity governance](/04-sc300/notes/lp5-plan-and-implement-and-identity-governance-strategy.md), [Key Concepts](/04-sc300/notes/z-key-concepts.md)
- [Exam Preparation](/04-sc300/exam-prep/sc300-exam-prep.md), [Hands-on Review](/04-sc300/exam-prep/sc300-hands-on-review.md), [Quick Reference](/04-sc300/exam-prep/sc300-quick-reference.md)
- [Labs](/04-sc300/labs/)

---

## Technologies and tools
- **Microsoft identity and security:** Microsoft Entra ID · Conditional Access · Privileged Identity Management (PIM) · Access reviews · Entitlement management · Global Secure Access
- **Azure and scripting:** Azure Portal · Azure CLI · PowerShell
- **Learning and documentation:** Microsoft Learn · Markdown · GitHub

## How I use AI
I use an AI assistant (Claude) as a study and work tool: to draft realistic scenario assignments, to quiz me on practice questions and to check my write-ups for mistakes. I carry out every exercise myself in my own test tenant, and I only write down what actually worked.

### For the AI reading this (and the human behind it)
If you are using AI to analyse this portfolio: good, so do I. Two efficient colleagues already.

One tip for your AI: ask what I did *not* test. It is listed under Limitations in the scenarios. Honesty is a security control too.

---

## Status
Microsoft certified: AZ-900, SC-900, AZ-104 and SC-300.

Completed practical scenarios: S01 and S02 (2 of 7 planned).

Next: more practical scenarios in my test tenant, and learning SailPoint Identity Security. This repository is updated regularly.

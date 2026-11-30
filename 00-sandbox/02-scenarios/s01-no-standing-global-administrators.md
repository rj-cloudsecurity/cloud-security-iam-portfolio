# S01 — No standing Global Administrators (PIM)

 -  **Type:** Audit
 -  **Status:** In progress
 -  **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Oceanic Airlines is preparing for an external security audit. The auditor has asked the IT manager one question: *"Who has administrator rights in your Microsoft Entra tenant, and why do they have them permanently?"*

The IT manager checked the portal and found that several people were made Global Administrator years ago and still have that role every day, including a colleague who changed departments. Nobody has reviewed this since. The manager is worried: if one of these accounts is phished, the attacker immediately has full control of the tenant.

The manager asks you, the new IAM specialist, to fix this before the audit.

## Assignment
Make sure that nobody has the Global Administrator role permanently, except for emergency access. Administrators must request the role only when they need it, for a limited time, and every use must be traceable.

**Requirements**
1. Make an inventory of all current role assignments for **Global Administrator** and other highly privileged roles (for example Privileged Role Administrator, User Administrator). Record who has them, whether they are permanent, and whether the person still needs them.
2. Keep **two emergency access (break-glass) accounts** with a permanent Global Administrator role. They must be cloud-only, excluded from your Conditional Access policies where needed, and monitored. No other account may keep a permanent Global Administrator assignment.
3. Convert all other Global Administrator assignments from **active (permanent)** to **eligible** in Privileged Identity Management (PIM).
4. Configure the **role settings** for Global Administrator so that activation:
   - requires MFA,
   - requires a justification,
   - lasts a limited time (choose a maximum duration and explain why),
   - requires approval from a second person (choose the approver and explain why).
5. Set up **notifications and alerts** so the right people see when the role is activated or when roles are assigned outside PIM.
6. Create a recurring **access review** of privileged role assignments, so that unused rights are removed on a regular basis.
7. **Prove it works:** activate the role as an eligible administrator, document the approval and the audit log entry, and show that the person has no access after the activation period.

**Out of scope:** PIM for Azure resource roles (my tenant has no Azure subscription attached), custom roles.

**Deliverable:** a short note for the IT manager and the auditor that describes the situation before and after, and what was done for each requirement above.

## Questions to answer in the write-up
- Why is a permanent Global Administrator a risk, and what does "eligible" change?
- Why do emergency accounts remain permanent, and how do you protect them?
- Which activation settings did you choose and why? What is the downside of making them stricter?
- How would you explain to an administrator who is annoyed by the extra steps why this is needed?
- What would the auditor still ask about after this?

## Prerequisites
- Microsoft Entra ID P2 or Microsoft Entra ID Governance licence for the users in scope (my Entra Suite trial)
- A test user as "administrator", a test user as "approver", and two emergency access accounts (existing or newly created)
- Privileged Role Administrator or Global Administrator for myself to configure PIM

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. To create the starting situation, I gave a number of existing test users the **Global Administrator** and **Privileged Role Administrator** roles as permanent (active) assignments. One of the Global Administrators plays the colleague who changed departments and no longer needs the role. I keep my own account as Global Administrator while I work, so I cannot lock myself out.

---

## Approach
*To be completed after carrying out the scenario: what I chose and why.*

## Result
*To be completed: what happened per requirement, with audit log entries or script output where useful.*

| Requirement | Done | Result |
|-------------|------|--------|
| 1. Inventory of privileged roles | | |
| 2. Two emergency access accounts | | |
| 3. Global Administrators converted to eligible | | |
| 4. Role settings (MFA, justification, duration, approval) | | |
| 5. Notifications and alerts | | |
| 6. Recurring access review | | |
| 7. Activation tested and audited | | |

## Limitations
*What was not possible in my tenant. Only describe what actually worked.*

## Retrospective
*What went well, what did not, what I would do differently.*

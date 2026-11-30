# S01 — No standing Global Administrators (PIM)

- **Type:** Audit
- **Status:** Done
- **Tenant:** Oceanic Airlines (my own test tenant)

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
3. Remove the permanent Global Administrator assignments of everyone else. Where a person still needs a privileged role, convert it from **active (permanent)** to **eligible** in Privileged Identity Management (PIM).
4. Configure the **role settings** in PIM so that activation:
   - requires MFA,
   - requires a justification,
   - lasts a limited time (choose a maximum duration and explain why),
   - requires approval from a second person (choose the approver and explain why).
5. Set up **notifications and alerts** so the right people see when the role is activated or when roles are assigned outside PIM.
6. Create a recurring **access review** of privileged role assignments, so that unused rights are removed on a regular basis.
7. **Prove it works:** activate the role as an eligible administrator, document the approval and the audit log entry, and show that the person has no access after the activation period.

**Out of scope:** PIM for Azure resource roles (this needs an Azure subscription, which my tenant does not have; the Entra Suite licence does not include one), and custom Entra roles (this scenario only covers built-in roles).

**Deliverable:** a short note for the IT manager and the auditor that describes the situation before and after, and what was done for each requirement above.

## Prerequisites
- Microsoft Entra ID P2 or Microsoft Entra ID Governance licence for the users in scope (my Entra Suite trial)
- A test user as "administrator", a test user as "approver", and two emergency access accounts (existing or newly created)
- Privileged Role Administrator or Global Administrator for myself to configure PIM

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. To create the starting situation, I gave a number of existing test users the **Global Administrator** and **Privileged Role Administrator** roles as permanent (active) assignments. One of the Global Administrators plays the colleague who changed departments and no longer needs the role.

In this write-up my own accounts are shown as `<my.user.account>` (my working account, a cloud-only account in the tenant) and `<my.ext.user.account>` (my external account). Other users are fictional test users, shown by display name only.

---

## Approach
1. **Inventory.** I exported the active role assignments from PIM (Microsoft Entra roles, Assignments, Active assignments, Export to CSV) and decided per assignment what to do.
2. **Emergency access.** I created two new cloud-only accounts, Glass 1 and Glass 2, as emergency access accounts with a permanent Global Administrator role.
3. **Cleanup.** I removed every other Global Administrator assignment. Roles that are still needed became eligible. Unused extra roles were removed.
4. **Role settings.** I set the PIM role settings of Privileged Role Administrator and Global Administrator: MFA and justification on activation, activation limited to 8 hours, approval by one person. MFA, justification and 8 hours were already the defaults, which I checked and kept. I switched approval on and chose the approver.
5. **Notifications.** I kept the default PIM notifications, because they already inform the right people.
6. **Access review.** I created a recurring review of the Global Administrator and Privileged Role Administrator assignments.
7. **Test.** I activated a role as an eligible user and approved it with the approver account.

**Choices**
- **Activation of 8 hours:** this is one working day, enough to do the work without leaving the role active longer than needed. Stricter means more requests and more annoyance for administrators.
- **One approver (myself):** in my test tenant this is the most practical choice, because I can approve with one account. In a real company I would use at least two approvers, in case one of them is absent.
- **Access review with "no change" when nobody responds and automatic apply switched off:** nothing is removed without a decision. For my test tenant this is safest. In a real company I would think about "remove access", but only when emergency accounts are protected (see Limitations).

## Result

**Before** (active, permanent assignments)

| Account | Role |
|---------|------|
| Benjamin Linus | Global Administrator |
| Jack Shephard | Global Administrator, Application Administrator |
| Jacob Pellegrino | Privileged Role Administrator, Guest Inviter, Attribute Assignment Administrator (scope: one attribute set) |
| Frank Lapidus | User Administrator |
| `<my.user.account>` | Global Administrator, Attribute Assignment Administrator, Attribute Definition Administrator |
| `<my.ext.user.account>` | Global Administrator |
| Microsoft.Azure.SyncFabric (service principal) | Directory Readers |

**After**

| Account | Role |
|---------|------|
| Glass 1, Glass 2 | Global Administrator, permanent (emergency access) |
| `<my.user.account>` | Global Administrator, permanent (documented exception, see Limitations). Attribute roles removed |
| Jacob Pellegrino | Privileged Role Administrator, **eligible**. Guest Inviter unchanged. Attribute Assignment Administrator removed |
| Frank Lapidus | User Administrator, **eligible** |
| Benjamin Linus | Global Administrator removed |
| Jack Shephard | All roles removed (no active, no eligible) |
| `<my.ext.user.account>` | Global Administrator removed, no admin role |
| Microsoft.Azure.SyncFabric | Unchanged (a Microsoft service principal) |

| Requirement | Done | Result |
|-------------|------|--------|
| 1. Inventory of privileged roles | Yes | CSV export from PIM, decisions per account in the tables above |
| 2. Two emergency access accounts | Yes | Glass 1 and Glass 2 are cloud-only with a permanent Global Administrator role. I checked the Conditional Access policies and excluded both accounts where needed. Monitoring of their sign-ins was not possible in my tenant (see Limitations) |
| 3. Permanent Global Administrators removed, needed roles eligible | Yes | Only Glass 1, Glass 2 and my working account are permanent Global Administrators. Privileged Role Administrator and User Administrator are eligible |
| 4. Role settings | Yes | Privileged Role Administrator and Global Administrator: MFA on activation, justification required, 8 hours, approval by 1 approver |
| 5. Notifications and alerts | Yes | Default PIM notifications kept for assignment and activation. The PIM alert "Roles are being assigned outside of Privileged Identity Management" is enabled |
| 6. Recurring access review | Yes | Monthly review "Admin Roles" of Global Administrator and Privileged Role Administrator, active and eligible assignments, 14 days to respond, one reviewer, no automatic apply |
| 7. Activation tested and audited | Yes | Jacob Pellegrino requested Privileged Role Administrator for 8 hours with a reason, and I approved it. The audit log shows "Add member to role completed (PIM activation)". In PIM the active assignment is shown as "Activated" from 11:28 to 19:28, so it ends by itself after 8 hours. His permanent assignment is only the eligible one |

## Limitations
- **My working account stays a permanent Global Administrator.** It is the account I use to build the scenarios. In a real company it would be eligible too. This is a deliberate exception to requirement 2.
- **Conditional Access policies are in report-only mode.** They do not block or prompt anyone in my tenant, so the emergency accounts could not be locked out. I still excluded them where needed, because that is what a real tenant would need once the policies are enforced.
- **Expiry not waited for.** I checked the end time of the activation in PIM but did not wait the full 8 hours to confirm that the role disappeared.
- **Permanent active assignments are still allowed.** In the role settings, "Allow permanent active assignment" is still Yes, so someone with the Privileged Role Administrator role could still create a permanent assignment. A stricter setup would switch this off.
- **Single approver.** I approve with my own working account. In a real company I would assign at least two approvers.
- **Self-review.** The access review has me as the only reviewer, and I am also one of the reviewed accounts.
- **No monitoring of emergency account sign-ins.** My tenant has no Azure subscription, so I cannot send sign-in logs to Log Analytics and build an alert on them.

## Questions

**Why is a permanent Global Administrator a risk, and what does "eligible" change?**

   - The role can change almost everything: create accounts, give roles to other accounts and read or take data. If someone gets into such an account from outside, they can do all of that immediately and at any time. With an eligible role the account has no rights until the administrator activates it, with MFA, a reason and approval, for a limited time. An attacker who steals the account then still has to pass those steps, and every activation is logged.

**Why do emergency accounts remain permanent, and how do you protect them?**

   - They exist for the situation where normal administrators cannot sign in, for example after a mistake in a Conditional Access policy, a lost MFA method or a forgotten password. They must always work, so they cannot depend on approval or on other accounts. They are protected by being cloud-only, not used for daily work, having strong and safely stored credentials, being excluded from policies that could lock them out, and being monitored so that any use is noticed.

**Which activation settings did you choose and why? What is the downside of making them stricter?**

   - MFA, a justification, 8 hours and approval by one person (see Choices). Stricter settings, such as a shorter duration or more approvers, make the role safer but slower and more annoying to use, so administrators look for ways around them.

**How would you explain to an administrator who is annoyed by the extra steps why this is needed?**

   - We work with least privilege: nobody has more rights than needed, for longer than needed. The less often a Global Administrator role is active, the less there is for an attacker to take. The extra steps take a minute, an incident in a tenant takes much longer.

**What would the auditor still ask about after this?**

**How are the emergency accounts stored and tested, and who has access to their credentials?**
In my test tenant the credentials are in my browser password manager. In a real company I would write them on paper and store them safely with management, separate from each other. I have not tested a sign-in with the emergency accounts yet. A real tenant would test them on a fixed schedule.

**Who approves when the only approver is absent?**
   - In my tenant nobody, because I am the only approver. In a real company a senior manager would be a second approver.

**Can someone still create a permanent active assignment through PIM, or does the setting block it?**
   - It is still possible. "Allow permanent active assignment" is Yes in the role settings. A stricter setup would switch it off.

**Are there other routes to privileged access, such as groups with roles, apps with high permissions or guests with roles?**
   - The export of active assignments shows only users and one Microsoft service principal: no groups and no guests with roles. I did not check apps with high application permissions in this scenario.

**Is the access review actually executed, and are its results acted on?**
   - The review is scheduled monthly and I am the reviewer. It was created today, so no review has run yet. Automatic apply is off, so if I do nothing, nothing changes.

**How do you make sure that a person who changes department loses the role, so that it does not stay for years again?**
   - In this scenario nobody does this. In a real company the role would be given through a group that follows the department, combined with a Lifecycle Workflow for movers and the recurring access review.

## Retrospective

**What went well**
- The whole PIM flow worked from start to finish: an eligible assignment, an activation with a reason, the approval by a second account, the audit log entry and an end time after 8 hours.
- The export of active assignments gave a clear overview. It also showed roles I had not thought about, like Application Administrator for the user who changed departments, and attribute roles that were left over from earlier exercises.
- Role settings are per role, so I could keep the settings of the Global Administrator and Privileged Role Administrator roles the same and check them against each other.

**What was harder or surprising**
- I first set the approval only on Privileged Role Administrator. The Global Administrator role had its own settings with approval switched off, so I only noticed it when I compared the role settings pages.
- Privileged Role Administrator is almost as powerful as Global Administrator, because it can give out any role. I made it eligible as well, even though the assignment only names Global Administrator.
- The access review includes the emergency accounts and my own working account, and I cannot leave individual accounts out. That is why I chose "no change" when nobody responds and switched automatic apply off, so that nobody can be locked out by accident.
- Without an Azure subscription I could not monitor sign-ins of the emergency accounts.

**What I would do differently in a real company**
- Use at least two approvers, so that an absent approver does not block an activation.
- Make my own working account eligible too, instead of a permanent exception.
- Switch off "Allow permanent active assignment", so that nobody can create a new permanent assignment through PIM.
- Store the emergency account credentials on paper with management, protect the accounts with strong authentication, test them on a schedule and monitor every sign-in.
- Give privileged roles through a group that follows the department, combine it with a Lifecycle Workflow for movers, and let the access review remove roles that are no longer needed.

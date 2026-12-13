# S02 — Conditional Access baseline

- **Type:** Request
- **Status:** Done (with limitations, see below)
- **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Oceanic Airlines has to fill in a security questionnaire for its cyber insurance. One question reads: *"How do you make sure that stolen passwords cannot be used to sign in?"*

The IT manager answers: "We have MFA, so we are fine." Then someone asks a follow-up: is MFA really required everywhere? What about old mail protocols? What about administrators and guests? Nobody knows. Over the years several Conditional Access policies were created for tests and experiments, and nobody has checked how they work together.

The manager asks you, the IAM specialist, to review what exists and to set up a clear baseline that can be explained to the insurer.

## Assignment
Create a small, understandable set of Conditional Access policies that forms the security baseline of the tenant. Roll it out safely, so that nobody, including the emergency accounts, gets locked out.

**Requirements**
1. **Review what exists.** List all current Conditional Access policies: name, state (on, off, report-only), who and what they apply to, and what they require. Decide for each policy whether to keep, change or remove it.
2. **Build the baseline.** Create or adjust policies for at least:
   - blocking legacy authentication,
   - requiring MFA for administrators,
   - requiring MFA for all users,
   - requiring MFA for guests,
   - blocking sign-ins from countries outside an agreed list (use a named location).
3. **Protect against lockouts.** Exclude the emergency access accounts from the policies that could lock them out, using an exclusion group. Make sure my own working account can still sign in and has MFA registered before anything is enforced.
4. **Name and document.** Use one clear naming convention, so that the purpose of each policy is visible from its name. Write down for each policy: users, target resources, conditions and the grant or block control.
5. **Roll out in steps.** Start every new policy in **report-only** mode. Check the results in the sign-in logs and with the What If tool. Then switch one policy at a time to **On**, starting with a pilot group.
6. **Prove it works.** For each baseline policy, show a sign-in that is blocked or asked for MFA, and show where that result is visible in the sign-in logs.
7. **Explain the gaps.** List what the baseline does not cover (for example device state or session controls).

**Out of scope:** device compliance (my tenant has no managed devices), Global Secure Access policies, custom authentication strengths.

**Deliverable:** a short note for the IT manager with the policy overview (before and after), what was tested, and an answer to the insurance question in one or two sentences.

## Questions to answer in the write-up
- Why is "we have MFA" not enough as an answer? Which route can still bypass it?
- Why do you start in report-only mode, and what do you check before you switch a policy on?
- Why do you exclude the emergency accounts, and what is the risk of excluding them?
- What can go wrong with a policy that applies to all users and all apps? How do you prevent it?
- When two policies apply to the same sign-in, what happens? What if one blocks and the other requires MFA?
- What does the baseline still not protect against?

## Prerequisites
- Microsoft Entra ID P1 or higher for Conditional Access (my Entra Suite trial)
- Test users: a standard user, an administrator and a guest
- The emergency access accounts from [S01](/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md), or similar ones
- Security defaults switched off (they cannot be used together with Conditional Access policies)
- Conditional Access Administrator or Global Administrator for myself

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. It already contains Conditional Access policies from earlier exercises, so step 1 starts from a tenant that is not clean. If a test user or group that the scenario needs is missing, I create it first and note it here.

---

## Approach
I started with an inventory of the six existing policies. They had inconsistent names, all were in report-only mode, and none of them covered administrators or all users, or restricted countries. I decided what to keep, renamed everything with one pattern, and built the missing baseline policies.

**Naming convention:** `CA## - Action - Subject - Audience`. `CA01`–`CA06` are the baseline. `CA10` and higher are policies from earlier exercises that are not part of the baseline.

**Lockout protection:** I created the security group `CA-Exclusion-Emergency-Access` with the two emergency access accounts and my own working account, and excluded it from the policies that could lock me out. Keeping my own working account in this group would not be acceptable in a production tenant, because it removes MFA and the other protections for that account. I did it only because this is a small test tenant and it makes the exercise easier to carry out. Because the exclusion group does not protect against mistakes in the policies themselves, I kept a second browser session signed in as administrator while changing policies.

**Rollout:** new policies started in report-only mode. I checked them with the What If tool. CA03 was then switched on for a pilot group of test users, checked in the sign-in logs, and then widened to all users. CA02 and CA05 went from report-only to On after What If testing, without a separate pilot step.

## Result

### Policy overview

**Before:** six policies, all in report-only mode, with inconsistent names: block legacy authentication, MFA for medium and high sign-in risk, MFA for external guests (test), Terms of Use, a gallery app policy and a social media filter. There was no MFA for administrators, no MFA for all users and no country restriction.

**After:**

| Policy | Purpose | State |
|---|---|---|
| CA01 - Block - Legacy authentication - All users | Blocks Exchange ActiveSync and other legacy clients | On |
| CA02 - Require MFA - Administrators | MFA for 8 administrator roles | On |
| CA03 - Require MFA - All users | MFA for everyone | On |
| CA04 - Require MFA - Guests | MFA for guest and external user types | On |
| CA05 - Block - Countries outside NL - All users | Blocks sign-ins from outside the Netherlands (named location) | On |
| CA06 - Require MFA - Medium and high sign-in risk - All users | MFA for risky sign-ins (needs Entra ID P2) | On |
| CA10 - Require Terms of Use - DharmaInitiative | Terms of Use for a test group | On |
| CA11 - Block - Gallery app, non-Entra joined devices - Jacobs Security Group | Exercise policy | Off |
| CA12 - Block - Social media websites via GSA - DharmaInitiative | Exercise policy | Off |

CA11 and CA12 were exercise policies for test groups and are not part of the baseline. I set them to Off because their purpose had ended. CA10 stays on and applies only to a test group.

### Policy documentation (baseline)

| Policy | Users | Target resources | Conditions | Control |
|---|---|---|---|---|
| CA01 | All users, exclusion group excluded | All resources | Client apps: Exchange ActiveSync clients, other clients | Block access |
| CA02 | 8 directory roles (including User Administrator), exclusion group excluded | All resources | none | Require MFA |
| CA03 | All users, exclusion group excluded | All resources | none | Require MFA |
| CA04 | Guest and external user types (all 6 types) and the guest group; exclusion group excluded | All resources | none | Require MFA |
| CA05 | All users, exclusion group excluded | All resources | Locations: any location, with the named location "NL" excluded | Block access |
| CA06 | All users, exclusion group excluded | All resources | Sign-in risk: medium and high | Require MFA |

### Requirements

| Requirement | Done | Result |
|-------------|------|--------|
| 1. Review of existing policies | Yes | Six policies reviewed. Kept and renamed: block legacy authentication, sign-in risk MFA, guest MFA (removed "(test)"). Terms of Use kept for a test group. Gallery app and social media policies set to Off. |
| 2. Baseline policies created | Yes | CA01–CA06 exist. CA02, CA03 and CA05 are new. |
| 3. Lockout protection | Yes | Exclusion group created and used. My own account was excluded and could still sign in with CA02, CA03 and CA05 on. Sign-in logs show "Not applied" for the excluded accounts. |
| 4. Naming and documentation | Yes | One naming pattern, see tables above. |
| 5. Report-only, then rollout in steps | Partly | CA03: report-only, pilot group, all users. CA02 and CA05: report-only, then On directly. CA01, CA04, CA06 were report-only for several weeks before they went On. |
| 6. Each policy tested | Partly | See below. |
| 7. Gaps explained | Yes | See below. |

### Tests

**Real sign-ins (sign-in logs, Conditional Access tab and Report-only tab):**
- **CA03:** a standard test user in the pilot group signed in to the Azure Portal from the Netherlands. The first attempt was interrupted because MFA was required, and the second succeeded with the MFA claim. The log shows `CA03` and `CA10` as Success. `CA01`, `CA04` and `CA06` were not applied.
- **CA02 (report-only):** a test administrator (User Administrator with an active assignment) signed in. The Report-only tab shows `CA02` as "Report-only: Success", next to `CA03` as Success. Two MFA policies on one sign-in did not conflict.
- **Exclusions:** my own excluded account and a user outside the pilot group both showed "Not applied" for the enforced policies.
- **CA05 (after switching on):** a standard user signing in from the Netherlands in a private browser window could sign in normally. I did not check this sign-in in the logs.

**What If only (simulation):**
- **CA01:** Exchange ActiveSync client: applies, Block access.
- **CA04:** guest identity type (B2B collaboration guest): applies, Require MFA.
- **CA05:** source country Belgium: applies, Block access. Netherlands: does not apply.
- **CA06:** sign-in risk set to medium: applies, Require MFA.

## Answers to the questions

**Why is "we have MFA" not enough?**
MFA only protects sign-ins that are actually subject to it. Several routes can bypass it: legacy authentication protocols (such as ActiveSync, IMAP, POP and SMTP) cannot do MFA at all, so a stolen password works there unless they are blocked (CA01). Accounts that are excluded from MFA policies, users who never registered MFA, and apps or users that no policy covers are also not protected. In my tenant, all existing policies were in report-only mode, so none of them actually enforced anything. MFA that is not phishing-resistant can also be bypassed with phishing or token theft.

**Why report-only first, and what do you check before switching on?**
Report-only evaluates the policy and logs what would have happened, without enforcing it. That shows the impact before anyone is affected. Before switching on I check that: the right users and apps are in scope (What If and the Report-only tab); the emergency and own accounts are excluded and show "Not applied"; no legitimate sign-in would be blocked; and I have a second administrator session open to roll back.

**Why exclude the emergency accounts, and what is the risk?**
They exist to get back into the tenant when the normal route is down, for example when MFA, a Conditional Access policy or the identity provider has a problem. If these accounts depended on the same policies, a mistake could lock out everyone. The risk of excluding them is that they become high-value targets without MFA. I would reduce that risk with long, unique passwords stored offline, phishing-resistant authentication where possible, and an alert on every sign-in. In this test tenant the emergency accounts are excluded from the MFA policies and have no MFA at all. I did this on purpose: I have no FIDO2 security key, and a test emergency account without MFA is easier to use if I lock myself out. In a production tenant I would not do this. I would give each emergency account a phishing-resistant method such as a FIDO2 security key, store the keys and passwords separately and offline, and alert on every sign-in.

**What can go wrong with a policy for all users and all apps?**
It can lock out everyone, including administrators, if the policy has an error or no exclusions. It can break service accounts, apps and non-interactive flows that cannot do MFA. It can also hit users who have not yet registered an MFA method. Prevention: an exclusion group, report-only first, What If tests, a pilot group, a second administrator session open, and emergency accounts.

**When two policies apply to the same sign-in?**
All matching policies are evaluated together and their requirements are combined: the user must satisfy all grant controls. If two policies both require MFA, one MFA satisfies both. I saw this in the logs: `CA02` and `CA03` both applied to the test administrator without conflict. A block always wins: if one policy blocks and another requires MFA, the sign-in is blocked, whatever the MFA outcome.

**What does the baseline still not protect against?**
- **Eligible administrators.** CA02 only applies to active role assignments. A user who is only eligible in PIM is not covered until they activate the role. In my test, an eligible administrator showed "does not apply" in What If until I gave a temporary active assignment. The PIM setting "Require MFA on activation" is the second layer for this case.
- **Device state.** No device compliance or Entra join requirements (out of scope, no managed devices).
- **Session controls.** No sign-in frequency or persistent browser session settings.
- **Phishing-resistant MFA.** No authentication strengths (out of scope), so MFA can still be phished.
- **Token theft.** No token protection.
- **Workload identities and service principals.** These are not covered by user-based policies.
- **Country block side effects.** CA05 applies to all users, so guests who sign in from outside the Netherlands are also blocked, and a user who travels or uses a VPN abroad is blocked. Unknown locations are blocked too.
- **Emergency accounts.** They are excluded and need separate protection and monitoring.

## Note for the IT manager

**Answer for the insurer:** Passwords alone cannot sign in to our tenant: all users, administrators and guests must pass multi-factor authentication, old protocols that bypass MFA are blocked, risky sign-ins need MFA, and sign-ins from outside the Netherlands are blocked. The emergency accounts are excluded by design and should be protected separately.

**Before and after:** the tenant went from six unconnected policies in report-only mode (nothing enforced) to six baseline policies that are all switched on, with one naming pattern.

**What was tested:** CA02 and CA03 were verified with real sign-ins and the sign-in logs. For CA01, CA04, CA05 and CA06 the blocking or MFA behaviour was verified with the What If tool only.

## Limitations
- **CA05 cannot be tested for real without a VPN.** I have no VPN, so I could not sign in from outside the Netherlands. I therefore chose the What If tool for the blocking behaviour of CA05 (Belgium blocked, Netherlands not). I also signed in from the Netherlands to confirm that normal users are not affected, but I could not show a blocked sign-in in the logs for this policy.
- **Blocking and MFA behaviour of CA01, CA04, CA05 and CA06 shown with What If only.** No real sign-in triggered these policies (legacy client, guest account, risky sign-in or sign-in from abroad). The sign-in logs of normal users show them as "Not applied", which is the expected result for those users, but it does not prove that the policies act when they should.
- **What If does not work for guests with the "Users" identity type.** Guests have to be simulated with the guest identity type, which does not evaluate group membership.
- **CA06 needs Entra ID P2** (my Entra Suite trial). It stops working when the trial ends.
- **Classic policies are not evaluated** by the What If tool.

## Retrospective

**What went well.** Starting from an inventory made it clear that nothing was enforced. The report-only and What If combination found problems before they affected anyone. The real sign-in logs gave much stronger proof than the simulation, and I could see exactly which policy applied.

**What went wrong with CA02.** When testing CA02 (Require MFA for administrators) with the What If tool, the policy did not apply to my test user, even though User Administrator was one of the selected roles. The "reasons why this policy will not apply" column only said "Users and groups", which did not point to the cause. I first checked the exclusions and the included roles, and both were correct. The actual cause was that the user's User Administrator role was eligible in PIM, not active. A Conditional Access policy that targets directory roles only applies to users with an active role assignment, so an eligible admin is not covered until they activate the role. After I gave the user a temporary active assignment, CA02 applied as expected.

**Lessons**
- An eligible assignment is not the same as an active one for Conditional Access. When a role-based policy does not apply, check the assignment type first.
- Test with accounts that are not excluded, and read the reason column in What If before changing a policy.
- The What If tool has limits: guests need the guest identity type, and group-based targeting is not evaluated for it.
- I skipped the pilot step for CA02 and CA05. For CA05, a location block can lock users out, so a pilot would have been the safer choice.
- Replacing my phone made it hard to use the Authenticator app for the test accounts. This shows why a recovery route matters: a second MFA method, a Temporary Access Pass or an emergency account.
- Exclusions are easier to maintain in one group than as individual accounts per policy. Some of my older policies excluded individual accounts. At the end I removed those and excluded only the group `CA-Exclusion-Emergency-Access` everywhere, so a change to the exclusions needs one edit.

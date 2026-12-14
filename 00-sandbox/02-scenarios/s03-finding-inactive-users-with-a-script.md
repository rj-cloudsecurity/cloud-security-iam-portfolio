# S03 — Finding inactive users with a script

- **Area:** IAM
- **Type:** Automation
- **Status:** Planned
- **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Oceanic Airlines pays for a Microsoft 365 licence for every user. Last quarter the finance department asked the IT manager how many of those licences are actually used. Nobody knows: accounts of people who left, of contractors whose project ended and of guests who were invited once are still active. The cyber insurance questionnaire also asks how the company finds accounts that are no longer needed.

The manager asks you, the IAM specialist, for a repeatable way to find inactive accounts. It must be a report that can be produced every month without clicking through the portal, and it must be safe: nothing may be changed or removed by accident.

## Assignment
Write a PowerShell script that finds inactive user accounts in Microsoft Entra ID and produces a report for the IT manager.

**Requirements**
1. **Find inactive users.** Use Microsoft Graph PowerShell to list all users with their last sign-in. Define "inactive" as no sign-in for a number of days that is set by a parameter (default 90).
2. **Handle users who never signed in.** Report them separately from users who stopped signing in, and use the creation date to avoid flagging brand-new accounts.
3. **Separate members and guests.** Show the user type in the report. Guests are reviewed separately because they often have no sign-in at all.
4. **Exclude what must not be flagged.** Skip the emergency access accounts and any service or shared accounts. Keep the exclusion list in one place (a parameter or a group), not scattered through the script.
5. **Produce a clear report.** Write a CSV with at least: display name, user type, account enabled, created date, last sign-in (interactive and non-interactive), days inactive and assigned licences. Add a short summary on screen (counts per category).
6. **Read-only by default.** The script only reads. Any action (for example disabling an account) must be a separate, optional step that supports `-WhatIf` and writes a log of what it did or would do.
7. **Run without a person.** Show how the script can run unattended: an app registration with only the permissions it needs, and a note on how the credential is stored. Describe the least-privilege choice.
8. **Prove it works.** Test with accounts of which I know the real sign-in history, and show that each category in the report is correct.

**Out of scope:** Azure Automation or scheduled cloud runs (my tenant has no Azure subscription), deleting accounts, licence removal at scale, access reviews (covered by other scenarios).

**Deliverable:** the script, a sample report (with names and identifiers replaced by the fictional tenant users), and a short note for the IT manager with the numbers and a recommendation on what to do with the result.

## Questions to answer in the write-up
- Which sign-in date does the script use? The `lastSignInDateTime` value shows the last interactive sign-in, so what does that miss, and which other sign-in values exist?
- Why can "last sign-in" be empty, and why is an empty value not the same as "never used"?
- Why should the first version only read, and what could go wrong with an automatic "disable inactive users" job?
- Which permissions does the script need, and why is read-only access enough for the report?
- How do guests and service accounts change what "inactive" means?
- What does this report not tell you, and what would you check before disabling an account?

## Prerequisites
- A Microsoft Entra ID P1 or P2 licence: the last sign-in information (`signInActivity`) is only available with it (Microsoft documentation, 'How to detect and investigate inactive user accounts'). My Entra Suite trial ends on 25 January 2027
- Microsoft Graph permissions `AuditLog.Read.All` and `User.Read.All` for the script or the app that runs it (same documentation)
- PowerShell 7 and the Microsoft Graph PowerShell SDK
- The emergency access accounts and a list of service or shared accounts
- Test users with a different history: some who signed in recently, some a long time ago, some who never signed in, and at least one guest

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. Sign-in dates cannot be set by hand: the data comes from real sign-ins. My test tenant has few users and a short history, so the threshold for "inactive" has to be lowered for the test (for example 7 or 30 days), and I write that down as a limitation. If a test user or group that the scenario needs is missing, I create it first and note it here.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

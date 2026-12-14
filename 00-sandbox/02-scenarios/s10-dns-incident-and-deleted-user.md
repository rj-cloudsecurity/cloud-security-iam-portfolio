# S10 — Incident: a DNS problem and a deleted user

- **Area:** SYS
- **Type:** Incident
- **Status:** Planned
- **Environment:** the lab domain from S08 (and S09 if it is already connected)

---

## Situation
On Monday morning three employees at Oceanic Airlines report that they cannot reach the file server by name, and one of them also says that a colleague's account 'is gone'. A change was made on Friday, but nobody knows which. The helpdesk escalates to you.

You have to find the cause of the name resolution problem, fix it, and restore the account that was deleted by mistake, and write an incident report that the IT manager can read.

## Assignment
Cause, find and fix a name resolution problem in the lab domain, and restore a deleted user account, with an incident report.

**Requirements**
1. **Prepare the failure.** Without looking at the fix, introduce a DNS problem into the lab (for example a wrong or missing record, a wrong DNS server on the client, or a broken forwarder). Write down in a sealed note what you did, so the investigation is honest.
2. **Investigate.** Find the cause with the standard tools (network configuration, name lookup, DNS server logs and the domain controller diagnostics). Document each step and what it showed, including the wrong turns.
3. **Fix and verify.** Fix the problem and show with a test that the name resolves again from the client.
4. **Prepare recovery.** Enable the Active Directory Recycle Bin before the incident, and describe why this must be done in advance and that it cannot be undone.
5. **Restore.** Delete a test user, restore it from the Recycle Bin and verify the group memberships and attributes.
6. **What the Recycle Bin cannot do.** Show or describe what cannot be restored this way (for example objects deleted before the feature was enabled) and what you would use instead (a backup).
7. **Sync effect.** If S09 is done: describe what happens to the user in Entra ID when it is deleted in the domain and when it is restored.
8. **Report.** Write the incident report: timeline, cause, fix, impact, prevention.

**Out of scope:** DHCP, authoritative restore from a backup, replication problems, monitoring and alerting (S11).

**Deliverable:** an incident report of one page (timeline, cause, fix, restore, prevention) and the investigation notes per requirement.

## Questions to answer in the write-up
- How do you recognise a DNS problem, and what is the first thing you check?
- Why must the Recycle Bin be enabled before something is deleted?
- What is the difference between restoring from the Recycle Bin and restoring from a backup?
- What should have prevented this incident (change process, permissions, monitoring)?
- How did you avoid looking for the cause in the wrong place?
- What would you do differently in a production environment with several domain controllers?

## Prerequisites
- The domain and client from S08
- Rights to enable optional features in the forest. The forest and domain functional level must be Windows Server 2008 R2 or higher; the feature cannot be switched off once enabled, and only objects deleted afterwards can be restored (Microsoft documentation, 'Active Directory Recycle Bin')
- A snapshot of the lab machines before the failure is created, so that I can go back

## Preparation
I carry out this scenario in the lab from S08. I write down the starting situation, take snapshots, and then introduce the problem in a way that I do not remember in detail when I start investigating (for example by writing the change down and not looking at it).

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

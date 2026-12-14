# S06 — Managing guests

- **Area:** IAM
- **Type:** Request
- **Status:** Planned
- **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Over the years Oceanic Airlines has invited many guests: partners, auditors, former contractors. Nobody knows how many there are, who invited them or whether they still need access. Any employee can invite a guest, and guests can see more of the directory than anyone intended. The cyber insurance questionnaire asks how external accounts are controlled.

The IT manager asks you to bring the guests under control: set the rules for who may invite, make sure every guest has an owner, and clean up the ones that are no longer needed.

## Assignment
Bring external guests under control: review the external collaboration settings, assign responsible people, and review and clean up the existing guests.

**Requirements**
1. **Inventory.** List all guests with their creation date, last sign-in (if available), group memberships and the person who invited them.
2. **Settings.** Review the external collaboration settings: what guests can see, who may invite guests, and whether collaboration restrictions are needed. Decide per setting what you keep and what you change, with a reason.
3. **Sponsors.** Make sure every guest has a sponsor. Explain what the sponsor is for and who becomes sponsor by default.
4. **Find inactive guests.** Reuse the script from S03 to find guests without recent sign-in, and describe how guests differ from members in this report.
5. **Review.** Set up an access review of the guests (for example for the groups they are in) with the sponsor or group owner as reviewer. Run it and describe the outcome.
6. **Act.** Block or remove the guests that the review did not approve, in a controlled way, and show the result. Keep a list of what was removed.
7. **Interaction with the baseline.** Describe how the guest MFA policy from S02 applies to the guests that remain.

**Out of scope:** Cross-tenant access settings, B2B direct connect, entitlement management (S05), external users with a Microsoft 365 licence.

**Deliverable:** a short note for the IT manager with the numbers (guests before and after), the decisions on the settings, and a recommendation for a recurring review.

## Questions to answer in the write-up
- Why is 'anyone can invite' a risk, and who should be allowed to invite?
- What is a sponsor and how is it different from the owner of a group?
- Why can 'last sign-in' for guests be empty, and what does that mean for the clean-up?
- What can go wrong if you remove a guest who still owns a group or a file?
- Why can you not combine an allow list and a block list for collaboration restrictions?
- How often should guests be reviewed, and by whom?

## Prerequisites
- Test guests with a different history: recently active, long inactive and never signed in
- The script from S03, or at least its approach, for the inactive guests
- Microsoft Entra ID P2 or Microsoft Entra ID Governance for access reviews (check the current licensing documentation). My Entra Suite trial ends on 25 January 2027
- The Guest Inviter or User Administrator role to invite guests and assign sponsors (Microsoft documentation, 'Sponsors for B2B guest users')

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. The sandbox already contains guests from earlier exercises. I note here which guests are used and which test guests I add. Real external accounts stay private in my notes.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

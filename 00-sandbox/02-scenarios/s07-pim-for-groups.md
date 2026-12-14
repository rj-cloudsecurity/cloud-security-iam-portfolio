# S07 — PIM for Groups

- **Area:** IAM
- **Type:** Request
- **Status:** Planned
- **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Six helpdesk employees at Oceanic Airlines need to reset passwords and manage users, but only now and then. Today they are all permanent members of a group that has the User Administrator role. The auditor writes this up as standing privilege and asks for just-in-time access, without a separate role assignment for each person.

The IT manager asks you to give the helpdesk the access they need only when they need it, with a clear trail of who activated what and why.

## Assignment
Replace permanent group membership with just-in-time membership by using Privileged Identity Management for Groups.

**Requirements**
1. **Role-assignable group.** Create a role-assignable security group for the helpdesk role. Explain why this setting must be chosen at creation.
2. **Role to the group.** Assign the role to the group as an active assignment, and check that members of the group receive the role.
3. **Eligible membership.** Make the helpdesk users eligible members of the group through PIM for Groups instead of permanent members. Remove the permanent membership.
4. **Activation settings.** Configure the activation: maximum duration, justification, MFA, and approval for one chosen user or group (and explain the choice).
5. **Test the activation.** Activate as a helpdesk user, show what the user can and cannot do before and after activation, and show when the access ends.
6. **Audit trail.** Show in the PIM and audit logs who activated, when, with what reason, and who approved.
7. **Interaction with S02.** Find out whether the Conditional Access policy for administrators from S02 applies to a user who gets a role through group activation. Test it and document the result, including what you did not expect.
8. **Compare with S01.** Describe when you would use an eligible role assignment directly and when you would use a group.

**Out of scope:** PIM for Azure resource roles (no subscription in my tenant), access reviews of the group, nested groups.

**Deliverable:** a short note for the IT manager with the before and after situation, the activation settings and the reason for each, and the test results per requirement.

## Questions to answer in the write-up
- What is the difference between giving a user an eligible role and making the user an eligible member of a role-assignable group?
- Why can a role-assignable group not be created from an existing group?
- What is the risk of keeping a permanent member next to the eligible ones?
- Which settings make activation safer, and what is the cost for the helpdesk?
- Did the administrator policy from S02 apply when the role came through a group? What does that tell you about policy design?
- What does this setup still not protect against?

## Prerequisites
- Microsoft Entra ID P2 or Microsoft Entra ID Governance: every user who is eligible for a group needs one of these licences (Microsoft documentation, 'Assign eligibility for a group in PIM'). My Entra Suite trial ends on 25 January 2027
- At least the Privileged Role Administrator role to create a role-assignable group (Microsoft documentation, 'Use Microsoft Entra groups to manage role assignments')
- Six test users or fewer for the helpdesk, one of them as approver
- The baseline from S02 and the eligible-versus-active lesson from that scenario

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. PIM is already configured from S01, so I note here which settings I reuse. If the test users or the approver are missing, I create them first.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

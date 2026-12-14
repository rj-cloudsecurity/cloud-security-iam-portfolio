# S05 — Contractors: temporary access

- **Area:** IAM
- **Type:** Request
- **Status:** Planned
- **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Oceanic Airlines hires a consulting firm for an eight-week project. Three contractors need access to a project group and one application. Until now IT invites them as guests and adds them to groups by hand, and nobody removes the access when the project ends. Last year a contractor still had access six months after the contract finished.

The project manager asks IT for a way to give the contractors access that expires automatically, with an internal person who approves. The IT manager wants to see that access disappears on time, without somebody having to remember it.

## Assignment
Set up time-limited access for external contractors with entitlement management, and show that it works from request to expiry.

**Requirements**
1. **Connected organization.** Add the contractor company as a connected organization, so that only people from that organization can request access.
2. **Access package.** Create an access package in a catalog with a project group and one application as resources.
3. **Request and approval.** Allow users of the connected organization to request the package. An internal sponsor or the project manager approves. Describe who approves and why.
4. **Expiry.** Give the assignment a fixed duration of eight weeks. For the test, use a short duration so that expiry can be observed, and describe the difference.
5. **Extension.** Decide whether an extension is possible and under which conditions, and document the choice.
6. **What happens at the end.** Show what happens to the access, and what happens to the guest account after the last assignment has ended (see the lifecycle setting for external users).
7. **Interaction with the baseline.** Sign in as the contractor and describe which Conditional Access policies from S02 apply (for example the MFA requirement for guests and the country block).
8. **Prove it works.** Show the request, the approval, the access, the expiry and the removal in the logs or in the assignment overview.

**Out of scope:** Access reviews (covered in S06), cross-tenant access settings, self-service sign-up flows, paid licences for guests.

**Deliverable:** a one-page procedure for the project manager (how a contractor gets access and when it ends), the settings of the access package in text form, and the test results per requirement.

## Questions to answer in the write-up
- Why is an access package with an expiry date safer than adding a guest to a group by hand?
- What happens to the guest account when the access package assignment ends?
- Who should approve, and what is the risk of a sponsor approving his own team?
- What can still go wrong if the contractor already has access through another route?
- How do the Conditional Access policies from S02 treat a contractor, and did you see this in the sign-in logs?
- What would you check before extending a contractor's access?

## Prerequisites
- Microsoft Entra ID P2 or Microsoft Entra ID Governance for entitlement management (Microsoft documentation, 'Tutorial - Onboard external users'). My Entra Suite trial ends on 25 January 2027
- The Identity Governance Administrator role, or a role that can manage catalogs and access packages
- A real external identity for the test, kept private in my notes (in the write-up only as `<my.ext.user.account>`)
- If an 'all users' policy is used for new external users: email one-time passcode must be enabled for the directory
- The baseline from S02 in place, so that the interaction can be observed

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. I have already worked with access packages in the sandbox, so I note here what is different in this scenario. If a catalog, group or application that the scenario needs is missing, I create it first.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

# S04 — Joiner, mover, leaver

- **Area:** IAM
- **Type:** Automation
- **Status:** Planned
- **Tenant:** Oceanic Airlines (my own test tenant)

---

## Situation
Oceanic Airlines hires a few people each month. Today HR sends an email to IT, and IT creates the account, adds the groups and assigns the licence by hand. When someone changes department the old access is rarely removed. When someone leaves, the account often stays active for weeks. The auditor asked how the company makes sure that access follows the person through the whole lifecycle.

The IT manager asks you to automate the three moments: joiner, mover and leaver. The automation must be understandable and every step must leave a trace.

## Assignment
Build a joiner, mover and leaver process in Microsoft Entra with Lifecycle Workflows, and test it with three test users.

**Requirements**
1. **Prepare the data.** Give the test users the attributes that the workflows rely on (for example hire date, department and manager). Write down which attribute drives which workflow.
2. **Joiner.** Create a workflow from the built-in onboarding template that adds the new user to the right groups and assigns a licence. Add one more task of your own choice (for example a Temporary Access Pass for the first sign-in) and describe what it needs to work.
3. **Mover.** Create a workflow that runs when the department changes: it removes access of the old department, adds access of the new one and notifies the manager.
4. **Leaver.** Create a workflow that disables the account, removes it from all groups and removes the licence. The account is not deleted.
5. **Scope and exclusions.** Limit each workflow with a scope rule so that the emergency access accounts and service accounts can never be affected.
6. **Run and prove it.** Run each workflow on a test user. Show the result per task in the workflow history and verify the outcome in the user object (groups, licence, account status).
7. **Failure handling.** Cause one task to fail on purpose (for example a user without a manager) and describe what the history shows and how to recover.
8. **Compare.** Describe for the leaver step how the same result could be achieved with a script, and when you would choose each option.

**Out of scope:** HR-driven provisioning from an HR system, on-premises Active Directory, deleting accounts, custom task extensions with Logic Apps.

**Deliverable:** a short process description for the IT manager (what triggers what, who owns it, what leaves a trace), the workflow settings in text form (without screenshots of real data), and the test results per requirement.

## Questions to answer in the write-up
- What starts each workflow, and why is the hire date or department attribute so important?
- What can go wrong if an attribute is wrong or missing, and how would you notice?
- Why disable and not delete a leaver account first?
- How does a mover workflow differ from a leaver workflow, and what is the risk of a missing mover process?
- Who should own the workflows, and who may change them?
- What does this process not cover, for example access that was given outside the workflows?

## Prerequisites
- A Microsoft Entra ID Governance or Microsoft Entra Suite licence: Lifecycle Workflows need it (Microsoft documentation, 'Lifecycle workflows deployment'). My Entra Suite trial ends on 25 January 2027, so this scenario must be done before then
- The Lifecycle Workflows Administrator role, or a higher role, for myself
- Three test users (joiner, mover, leaver) with a manager and the attributes from requirement 1
- Groups and a licence group for the joiner and mover steps
- If a Temporary Access Pass is used: the method must be enabled in the authentication methods policy

## Preparation
I carry out this scenario in my existing test tenant, which is already in use. I create the three test users, the groups and the manager relations first and note them here. Check the current documentation for the exact attributes and trigger options of the templates before building.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

# Scenarios

Preparation for work and job applications. A scenario is a realistic work situation, as you meet it in an IAM or Microsoft administration role: a request from a department, an incident, an audit or something that needs to be automated.

This is separate from the [SC-300 exercises](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/01-oceanic-airlines). There I try things out; here I work through a situation from start to finish.

## How it works

- The assignment is drafted with the help of AI, as a situation that matches what happens in a real workplace
- Each scenario stands on its own and is carried out in my existing test tenant, which is already in use. If a scenario needs something that is not there yet (for example administrators with certain roles), I prepare the tenant first and note that in the scenario under Preparation
- The infrastructure scenarios (S08 to S11) are carried out in virtual machines on my own computer, with a small Windows domain that I connect to the same test tenant where needed
- I carry it out myself in Microsoft Entra ID and, for the infrastructure scenarios, on Windows Server, and write scripts where needed
- I record what I did, what the result was and what I would do differently next time
- What is not possible in my setup, I describe as a limitation

## Structure of a scenario

- **Situation:** what is going on and who is asking
- **Assignment:** what needs to happen and which requirements it must meet
- **Preparation:** what I set up to create the starting situation
- **Approach:** what I chose and why
- **Result:** what was built and what happened, described per requirement, with log entries or script output where useful
- **Limitations:** what I could not test or confirm
- **Retrospective:** what went well, what did not, what I would do differently

## Types

- **Request:** a department asks for something, for example access for contractors
- **Incident:** something goes wrong, for example an account that is being misused
- **Audit:** proving that something is correct, for example who has administrator rights
- **Automation:** a recurring task with a script or workflow

## Overview

| # | Scenario | Type | Status |
|---|----------|------|--------|
| S01 | [No standing Global Administrators (PIM)](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md) | Audit | ✅ Done |
| S02 | [Conditional Access baseline](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s02-conditional-access-baseline.md) | Request | ✅ Done |
| S03 | Finding inactive users with a script | Automation | Planned |
| S04 | Joiner, mover, leaver | Automation | Planned |
| S05 | Contractors: temporary access | Request | Planned |
| S06 | Managing guests | Request | Planned |
| S07 | PIM for Groups | Request | Planned |
| S08 | New office: set up a Windows domain (AD DS, DNS, OUs, Group Policy, join a client) | Request | Planned |
| S09 | Connect the domain to Entra ID with Cloud Sync (hybrid identity) | Request | Planned |
| S10 | Incident: DNS problem and a deleted user (troubleshoot and restore) | Incident | Planned |
| S11 | Monitoring and a change record (Event Viewer, one documented change) | Request | Planned |

The list grows: new scenarios are added as I complete or receive them.

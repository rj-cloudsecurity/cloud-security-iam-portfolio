# Scenarios

Preparation for work and job applications. A scenario is a realistic work situation, as you meet it in an IAM or Microsoft administration role: a request from a department, an incident, an audit or something that needs to be automated.

This is separate from the [SC-300 exercises](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/01-oceanic-airlines). There I try things out; here I work through a situation from start to finish.

## How it works

- The assignment is drafted with the help of AI, as a situation that matches what happens in a real workplace
- Each scenario stands on its own and is carried out in my existing test tenant, which is already in use. If a scenario needs something that is not there yet (for example administrators with certain roles), I prepare the tenant first and note that in the scenario under Preparation
- The SYS scenarios (S08 to S11) are carried out in virtual machines on my own computer, with a small Windows domain that I connect to the same test tenant where needed
- I carry it out myself in Microsoft Entra ID and, for the SYS scenarios, on Windows Server, and write scripts where needed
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

## Areas and types

**Area** is the subject of the scenario:

- **IAM:** Identity & Access Management
- **SYS:** Windows systems and hybrid identity
- **AZ:** Azure administration (added when the first scenario exists)

**Type** is the kind of situation:

- **Request:** a department asks for something, for example access for contractors
- **Incident:** something goes wrong, for example an account that is being misused
- **Audit:** proving that something is correct, for example who has administrator rights
- **Automation:** a recurring task with a script or workflow

## Overview

| # | Area | Scenario | Type | Status |
|---|------|----------|------|--------|
| S01 | IAM | [No standing Global Administrators (PIM)](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s01-no-standing-global-administrators.md) | Audit | ✅ Done |
| S02 | IAM | [Conditional Access baseline](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s02-conditional-access-baseline.md) | Request | ✅ Done |
| S03 | IAM | [Finding inactive users with a script](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s03-finding-inactive-users-with-a-script.md) | Automation | Planned |
| S04 | IAM | [Joiner, mover, leaver](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s04-joiner-mover-leaver.md) | Automation | Planned |
| S05 | IAM | [Contractors: temporary access](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s05-contractors-temporary-access.md) | Request | Planned |
| S06 | IAM | [Managing guests](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s06-managing-guests.md) | Request | Planned |
| S07 | IAM | [PIM for Groups](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s07-pim-for-groups.md) | Request | Planned |
| S08 | SYS | [New office: set up a Windows domain (AD DS, DNS, OUs, Group Policy, join a client)](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s08-new-office-windows-domain.md) | Request | Planned |
| S09 | SYS | [Connect the domain to Entra ID with Cloud Sync (hybrid identity)](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s09-connect-domain-to-entra-id-cloud-sync.md) | Request | Planned |
| S10 | SYS | [Incident: DNS problem and a deleted user (troubleshoot and restore)](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s10-dns-incident-and-deleted-user.md) | Incident | Planned |
| S11 | SYS | [Monitoring and a change record (Event Viewer, one documented change)](https://github.com/rj-cloudsecurity/cloud-security-iam-portfolio/blob/main/00-sandbox/02-scenarios/s11-monitoring-and-change-record.md) | Request | Planned |

The list grows: new scenarios are added as I complete or receive them.

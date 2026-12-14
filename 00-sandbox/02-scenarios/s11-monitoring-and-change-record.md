# S11 — Monitoring and a change record

- **Area:** SYS
- **Type:** Request
- **Status:** Planned
- **Environment:** the lab domain from S08

---

## Situation
Oceanic Airlines wants to know that its domain controller and DNS work, before the users report that they do not. The IT manager also wants every change to the domain to be traceable: what was changed, why, by whom and how to undo it. Currently nothing is written down.

You are asked to set up basic monitoring and to show the change process on one real change.

## Assignment
Set up basic monitoring for the lab domain controller, and carry out and document one change with a change record.

**Requirements**
1. **Baseline.** Record the normal situation: a short measurement of processor, memory, disk and network at rest, and the status of the main services.
2. **Logs.** Find the event logs that matter for a domain controller and for DNS. Describe which events show a sign-in failure, a service problem and a configuration change.
3. **Check script.** Write a script that checks the main services, name resolution of one record and the free disk space, and writes the result with a timestamp to a log file. Run it on a schedule and show the log.
4. **Change.** Make one real change to the domain (for example a new Group Policy setting or a DNS forwarder) after writing the change record.
5. **Change record.** The record has: reason, requester, risk, test plan, rollback plan, planned time, result and evidence.
6. **Verify and roll back.** Verify the change, then roll it back with the rollback plan, and verify again.
7. **Find the change in the logs.** Show where the change is visible in the event logs.
8. **Document.** Describe what is monitored, what is not, and which alert you would add first in production.

**Out of scope:** Central monitoring systems, alerting by email or chat, Azure Monitor and Log Analytics (no subscription), patch management.

**Deliverable:** the check script, a sample of its log, the filled-in change record and a short note for the IT manager about what is monitored and what is missing.

## Questions to answer in the write-up
- Which three things would you always monitor on a domain controller?
- How does a baseline help when someone says 'the server is slow'?
- Why does a change need a rollback plan before it is made?
- Where can you see afterwards that a change was made, and by whom?
- What does a simple check script not tell you that a monitoring system would?
- Which alert would you add first in production, and why?

## Prerequisites
- The domain from S08
- Rights to read the event logs and to create a scheduled task on the server
- PowerShell on the server (included in Windows Server)
- A template for the change record, which I make myself and describe in the write-up

## Preparation
I carry out this scenario in the lab from S08. I take a snapshot before the change so that the rollback is safe, and I note the time of each step so that the changes can be found in the logs.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

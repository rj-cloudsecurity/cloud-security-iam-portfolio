# S09 — Connect the domain to Entra ID with Cloud Sync

- **Area:** SYS / IAM
- **Type:** Request
- **Status:** Planned
- **Environment:** the lab domain from S08, connected to the Oceanic Airlines test tenant

---

## Situation
The new office from S08 has its own domain, but the company uses Microsoft 365 and Entra ID for email and applications. Employees now have two accounts with two passwords, and IT creates every user twice. The IT manager wants users to be created once, in the domain, and to appear in Entra ID automatically.

You are asked to connect the domain to the tenant, for a few test users first, and to describe what happens with the identities.

## Assignment
Connect the lab domain to Microsoft Entra ID with Microsoft Entra Cloud Sync, synchronise a limited set of users, and document how accounts and sign-in names end up in the tenant.

**Requirements**
1. **Design choice.** Decide which sync method to use (Cloud Sync, or Entra Connect Sync) and explain the choice for this lab. Check the current prerequisites before you start.
2. **Domain names.** Check whether the tenant has a verified custom domain. Describe what happens to the sign-in name (UPN) of users from a non-routable domain and what you decide to do about it.
3. **Cloud account.** Create a cloud-only account with the Hybrid Identity Administrator role for the configuration, so that you cannot lock yourself out.
4. **Agent.** Install the provisioning agent on a supported, domain-joined server, and verify that it is active in the admin center.
5. **Scope.** Create the configuration so that only one OU with test users is synchronised, not the whole domain.
6. **Test.** Create, change and disable a user in the domain, and show how each change arrives in Entra ID and how long it takes.
7. **Source of authority.** Show what happens when you try to change a synchronised attribute in the cloud, and explain why.
8. **Document.** Describe the design, the risks (the agent server is a sensitive server) and how to remove the configuration again.

**Out of scope:** Password hash synchronisation settings beyond the defaults, writeback, group provisioning, a second agent for high availability, Seamless SSO.

**Deliverable:** a short note for the IT manager with the design, the sync scope, the result of the tests and the risks, and the decision on domain names.

## Questions to answer in the write-up
- What is the difference between Cloud Sync and Entra Connect Sync, and why would you choose one over the other?
- What happens to a user whose domain name cannot be verified in the tenant?
- Why is the server with the agent a sensitive server?
- Where is the source of authority for a synchronised user, and what does that mean for who can change what?
- What happens in Entra ID when a user is disabled or deleted in the domain?
- What would you check before synchronising a whole production domain?

## Prerequisites
- The finished domain and client from S08
- A cloud-only account with at least the Hybrid Identity Administrator role (Microsoft documentation, 'Prerequisites for Microsoft Entra Cloud Sync')
- A domain-joined server for the agent: Windows Server 2022, 2019 or 2016, with at least 4 GB of memory and .NET Framework 4.7.1 or later. Installation on Server Core is not supported. Windows Server 2025 is not supported without a specific update, so I use Windows Server 2022 (same documentation)
- Check the licence needs of Cloud Sync in the current documentation before starting
- Optionally a verified custom domain in the tenant; if there is none, the non-routable domain effect has to be documented

## Preparation
I carry out this scenario with the domain from S08 and my existing test tenant. I use a dedicated test OU and test users so that the other users of the tenant are not affected. I take a snapshot of the domain controller before installing the agent.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

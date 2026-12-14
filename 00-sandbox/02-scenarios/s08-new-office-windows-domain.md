# S08 — New office: set up a Windows domain

- **Area:** SYS
- **Type:** Request
- **Status:** Planned
- **Environment:** two virtual machines on my own computer (a domain controller and a client), separate from the Oceanic Airlines tenant until S09

---

## Situation
Oceanic Airlines opens a small office with ten employees. The office needs its own sign-in: accounts, groups, name resolution and a few basic rules for workstations. Until now everything was done with individual local accounts on each computer, which nobody can manage.

The IT manager asks you to build a small Windows domain for the office: a domain controller with Active Directory and DNS, an organisational structure, a few Group Policies and one workstation that joins the domain.

## Assignment
Build and document a small Windows domain in a virtual lab, and show that a client can sign in with a domain account and receives the policies.

**Requirements**
1. **Server.** Install Windows Server 2022 (evaluation edition) in a virtual machine. Give it a fixed IP address and a clear name, and document the choices.
2. **Domain.** Install Active Directory Domain Services and DNS and create a new forest. Choose a domain name and write down why; note the consequence of a non-routable name for S09.
3. **Structure.** Create an organisational unit structure for two departments, user accounts (script or CSV import) and security groups, and describe the naming convention.
4. **Group Policy.** Create at least two policies and link them to the right OU: for example a password and lockout rule for the domain and a restriction for one department. Do not use the default policies for this.
5. **Client.** Join a Windows 11 virtual machine to the domain. Sign in with a domain account and show that the policies apply (with the policy results tool and a screenshot-free text description).
6. **Name resolution.** Show that the client finds the domain controller through DNS, and add one record of your own.
7. **Document.** Write down the design: names, IP plan, OU structure, policies and how to rebuild it.

**Out of scope:** DHCP, a second domain controller, certificates, file shares with permissions (S10), the Entra connection (S09).

**Deliverable:** a short build document for the IT manager with the design, the steps and the test results per requirement, and a list of what is different from a production environment.

## Questions to answer in the write-up
- What does a domain controller do, and why is DNS needed for a domain?
- Why is a non-routable domain name a problem when you later connect to Entra ID?
- How does a Group Policy get from the server to the client, and in which order are policies applied?
- Why create your own policy instead of editing the default domain policy?
- What would you do differently in production (second domain controller, backup, hardening)?
- What can you not conclude from a lab with one domain controller?

## Prerequisites
- A computer with enough memory for two or three virtual machines (about 4 GB for the server and 4 GB for the client) and enough free disk space; virtualisation switched on in the BIOS
- Virtualisation software: VirtualBox, or Hyper-V on Windows Pro
- The Windows Server 2022 evaluation ISO from the Microsoft Evaluation Center. The evaluation expires after 180 days and has to be activated over the internet in the first 10 days (information on the download page)
- A Windows 11 ISO that can join a domain (Windows 11 Home cannot; use an evaluation or Pro edition)
- Read the terms on the download pages: evaluation versions are meant for testing and learning, not for production

## Preparation
I carry out this scenario on my own computer in virtual machines. I decide where to store the virtual machines and how much memory each one gets, and I note that here. I take a snapshot of each machine after the base installation so that I can start again.

---

## Approach
*To be written after carrying out the scenario.*

## Result
*To be written after carrying out the scenario. Describe per requirement what was built and what the test showed, with log or script output where useful (without real names or identifiers).*

## Limitations
*To be written after carrying out the scenario.*

## Retrospective
*To be written after carrying out the scenario: what went well, what did not, what I would do differently.*

# AI-Assisted GRC Automation (Vanta-ready design)

By Adam Alme | Gaashaan Cyber

![Status](https://img.shields.io/badge/Status-Design%20phase-orange)
![Data](https://img.shields.io/badge/Data-Synthetic%20only-blue)
![Vanta](https://img.shields.io/badge/Vanta%20access-None%20yet-lightgrey)

> **This is a learning and portfolio project.** Nimbus SaaS Co., every record and every result are fictional or synthetic. It is not client work and not a Gaashaan Cyber service. It is not affiliated with or endorsed by Vanta.

> **Status: design phase.** I do not have a Vanta account yet, so nothing has been connected, run or tested. This page describes what I plan to build and how I will keep it safe. Every result field stays empty until I produce real results myself.

## What this project is

Compliance teams spend a lot of time on repeat work: chasing evidence, checking which controls are failing, updating the risk register and reviewing vendors. This project designs a small set of **AI-assisted workflows** that help a GRC analyst do that work faster, with a human approving every change.

I work as the GRC analyst for **Nimbus SaaS Co.**, the same fictional company as in my [GRC risk register](https://github.com/Adamalme/grc-risk-register), [third-party risk assessment](https://github.com/Adamalme/third-party-risk-assessment) and [data classification and DLP lab](https://github.com/Adamalme/data-classification-dlp-lab). [Vanta](https://www.vanta.com/) is a compliance automation platform. Its developer documentation describes an API and an MCP server, so it is the intended platform if I can get authorized access.

## Planned workflows

| ID | Workflow | What the AI does | What the human does | Status |
|---|---|---|---|---|
| W-01 | Failing-control triage | Reads the list of failing tests and writes a short summary by control and owner | Decides what to fix first | Planned |
| W-02 | Evidence gap check | Lists controls with missing or old evidence and drafts a request message | Reviews and sends the message | Planned |
| W-03 | Risk register drafts | Turns a finding into a draft risk entry with a suggested score | Approves, edits or rejects the entry | Planned |
| W-04 | Vendor review draft | Compares a vendor's answers with my checklist and flags gaps | Makes the final vendor decision | Planned |
| W-05 | Policy gap check | Compares a policy with a control requirement and lists gaps | Rewrites the policy in their own words | Planned |

## Guardrails

- **Read only first.** Nothing is written back to any system until the read-only workflows have been tested.
- **A human approves every write.** The AI proposes. The analyst decides.
- **Least privilege.** Use the lowest role that works, never an admin account for testing.
- **No secrets in prompts.** No passwords, keys or tokens, and no real personal data.
- **Treat retrieved content as untrusted.** Text pulled from a tool could contain instructions meant to trick the AI. I will test this before connecting anything.
- **Log every AI action** so a reviewer can see what was read and proposed.
- **Synthetic or sanitized data only** in this public repository.

## Build phases

| Phase | What | Needs a Vanta account? | Status |
|---|---|---|---|
| 0 | Write the design, guardrails and test plan | No | In progress |
| 1 | Build the workflows against **synthetic sample files** I write myself (for example fake failing tests and fake evidence lists) | No | Not started |
| 2 | Connect to Vanta through its API or MCP server | Yes, with authorized access | Blocked until I have access |
| 3 | Record real results and limits | Yes for Phase 2 results | Not started |

Phase 1 lets me prove the workflows and the guardrails without any vendor account. I will label the results "synthetic data" and will not call them Vanta results.

## About Vanta access

Vanta's help pages say the MCP server works with a Vanta account and follows that user's role, so I need real access before Phase 2. Possible routes: an account owned by me or my company, or written permission from an organization that already uses it. I will not use another organization's Vanta data, or put anything from it in this public repository, without written approval.

## Measures (to define after I have results)

I will define the measurement before I report any number, for example: how long a workflow takes by hand and with AI help, how many AI drafts a human accepts without changes, and how many were wrong. No performance is claimed now.

## Planned repository layout

- `docs/` for design notes and the test plan
- `sample-data/` for synthetic inputs
- `workflows/` for the scripts, once built
- `results/` for sanitized results and screenshots

## Limits

- Design only. Nothing has been built, connected or tested.
- AI summaries can be wrong, so the human check is part of the design.
- Compliance automation does not make an organization compliant. It supports the people who do the work.
- Vanta features, plans and tools change. I will follow its current documentation when I build.

## Related projects

- [GRC Risk Register and Control Mapping](https://github.com/Adamalme/grc-risk-register)
- [Third-Party Risk Assessment](https://github.com/Adamalme/third-party-risk-assessment)
- [Data Classification and DLP Lab](https://github.com/Adamalme/data-classification-dlp-lab)

## About

**Adam Alme** | Founder, Gaashaan Cyber | [GitHub](https://github.com/Adamalme)

I used Claude (an AI assistant) to help draft this page. I am editing it into my own words and will check it before anything is presented as finished.

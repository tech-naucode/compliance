---
schema: agentcompanies/v1
kind: company
slug: compliance
name: NAUCode Compliance
description: >
  Contract templates (MSA, NDA, IP assignment, fellow-team agreements),
  compliance calendar, data protection policies, regulatory references.
  Every NAUCode company that signs anything or processes personal data
  reads from here. Templates are starting points — Principal signs after
  external counsel review for novel contract types.
version: 0.1.0
license: proprietary
tags:
  - compliance
  - legal
  - contracts
  - infrastructure
metadata:
  parent_org: NAUCode
  primary_language: en
  approval_required: true
  asset_type: shared-infrastructure
  owner_role: managing-consultant   # drafting + maintenance
  signer_role: principal-consultant  # contract signing
  external_counsel_required_for:
    - novel-contract-types
    - litigation
    - regulatory-disputes
    - cross-border-tax
  read_by:
    - consult
    - gtm-au
    - ip-com
    - sales-pipeline
    - all-engagement-spawns
    - all-vendor-spawns
---

# NAUCode Compliance

Contract templates + compliance calendar + policies. Not legal advice — these
are operational starting points. Novel situations escalate to external counsel.

## Files

| File | Purpose |
|---|---|
| [`contracts/msa-template.md`](contracts/msa-template.md) | Master Services Agreement template |
| [`contracts/nda-template.md`](contracts/nda-template.md) | NDA template (mutual + one-way variants) |
| [`contracts/ip-assignment-template.md`](contracts/ip-assignment-template.md) | IP assignment clause for fellow teams |
| [`contracts/fellow-team-msa.md`](contracts/fellow-team-msa.md) | Fellow team agreement (non-circumvent + IP) |
| [`contracts/sow-template.md`](contracts/sow-template.md) | Statement of Work template |
| [`calendar.md`](calendar.md) | Compliance deadlines (tax, license renewal, etc.) |
| [`policies/data-protection.md`](policies/data-protection.md) | PII handling policy |
| [`policies/security.md`](policies/security.md) | Security policy |
| [`external-counsel.md`](external-counsel.md) | Contact list + when to engage |

## Read paths

```
Operating company needs a contract
        │
        ▼
Read compliance/contracts/<type>.md
        │
        ▼
Copy template into engagement / vendor / IP repo
        │
        ▼
Fill specifics (client name, scope, dollar amount, dates)
        │
        ▼
Managing review → Principal sign (or external counsel if novel)
        │
        ▼
Signed copy stored in engagement / vendor repo + audit trail in this repo's signed/
```

## Update protocol

- Template changes require Managing draft + Principal review + (for new contract
  types) external counsel review
- Calendar updates: anyone can add a deadline, Managing reviews weekly
- Policy changes (data-protection, security): Principal sign-off mandatory

## Status

**Skeleton.** Templates are placeholder structures based on common patterns.
Before first use of any template:

1. Engage external counsel for review (Vietnam + AU jurisdictions at minimum)
2. Counsel-revised template replaces placeholder
3. Annotated commit history preserves rationale for clauses
4. Quarterly review with counsel for regulatory updates

## Do NOT do

- ❌ Sign contracts directly from placeholder templates without counsel review
- ❌ Sign first-time-use contract type without external counsel sign-off
- ❌ Use AI-generated contract language as final form (drafting aid only)
- ❌ Skip jurisdiction clause negotiation — defaults favor unfavorable forums

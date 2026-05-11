# Data Protection Policy

How NAUCode handles personal data and customer-confidential data. Every
operating company adheres. **Not a substitute for jurisdiction-specific
counsel review.**

## Scope

Applies to:
- Customer PII (names, emails, contact, business info)
- Employee / Fellow Team personal data
- Engagement-confidential data (technical, financial, strategic info shared by clients)
- AI worker training data sourced from real engagements

## Principles

### 1. Minimization

Collect only what's needed. If we don't need it for the engagement, don't ask.

### 2. Purpose-bound

Data collected for purpose X used only for X. Repurposing requires explicit
consent.

### 3. Retention-bound

- Active engagement data: retained while engagement active + [TODO — typical
  7 years for tax/audit, or per Client contract]
- Inactive lead data: purged after 24 months unless explicit re-consent
- AI worker training data: only sanitized per `knowledge/02-structured/`
  promotion rules — see `knowledge/03-ai-ready/`

### 4. Access controls

- Customer data: only Principal + Managing + assigned engagement AI workers
- PII never appears in `mkt-branch/` or any external-facing repo
- Repo visibility: any repo containing PII = private (no exceptions)

### 5. Encryption

- At rest: provider-managed (Supabase, Cloudflare R2 — see n-clerk config)
- In transit: HTTPS / TLS required for any data movement
- Client deliverables containing sensitive info: encrypted before transmission
  (PGP for files, password-protected sharing links)

### 6. Cross-border transfer

- Vietnam client data → typically stored in Vietnam infrastructure when
  practical (Decree 13/2023 — counsel verify)
- Australian client data → Australian or comparable-jurisdiction storage
  (Privacy Act 1988 — counsel verify)
- US/EU client data: GDPR / state law specifics — counsel verify before
  engagement signing

### 7. Subprocessor management

Tools NAUCode uses that process PII (TODO — current list):

- [Tool] — purpose, data categories, DPA in place yes/no, certification status
- ...

Quarterly review: subprocessor list, DPA status, certifications.

### 8. Incident response

If suspected data breach:

1. Containment (immediate — Managing leads)
2. Assessment (within 24 hours — both operators)
3. Notification per jurisdiction requirements (GDPR: 72 hours; Australian
   Notifiable Data Breaches scheme: as soon as practicable; Vietnam: per
   Decree 13/2023)
4. Affected party notification
5. Post-incident review captured in `knowledge/01-raw/`

External counsel + cyber insurance contacts in `external-counsel.md`.

## Data subject rights

NAUCode supports:
- Access — data subjects can request what we have on them
- Correction — fix inaccuracies
- Deletion — when retention period over or consent withdrawn
- Portability — provide structured export when requested

Response SLA: per jurisdiction (typically 30 days).

## AI-specific data rules

### 8.1 AI worker prompts may NOT contain

- Customer names (use pseudonyms)
- Specific dollar amounts (use ranges)
- PII of any individual
- Client trade secrets

### 8.2 AI worker training / fine-tuning

- Only on data explicitly consented for training
- Sanitization per `knowledge/` tier promotion rules
- Document training data lineage

### 8.3 AI output review

Outputs containing customer-mentioned info pass quality gate (see
`tech-naucode/hq/quality-gates.md`) before reaching customer.

## Status

Skeleton. Counsel review mandatory before first engagement involving
significant PII.

## Changelog

| Date | Change | Approver |
|---|---|---|
| 2026-05-11 | Initial skeleton | (TODO) |

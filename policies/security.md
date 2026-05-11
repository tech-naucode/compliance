# Security Policy

Baseline security practices for NAUCode operations. Aligned with common
frameworks (NIST CSF, ISO 27001 principles) but not formally certified —
see `compliance/contracts/` if formal certification needed for a client.

## Principles

### 1. Least privilege

- Repo access: only operators + assigned AI worker tokens
- Tool access: per-role minimum scopes (e.g., Paperclip token has only what
  it needs)
- Vendor access: scoped to active engagement only

### 2. Defense in depth

Multiple layers of controls. Failure of one shouldn't compromise everything.

### 3. Auditable

Every privileged action logs. Logs retained per `data-protection.md` retention
rules.

## Account security

### 3.1 GitHub

- 2FA mandatory for both operators
- SSO if available
- Personal access tokens: scoped minimum, expiry set, rotated quarterly
- Org-level audit log reviewed monthly
- Repo visibility audited monthly (no accidentally-public repos containing PII)

### 3.2 Cloud services

- 2FA mandatory: Cloudflare, Supabase, Railway, Stripe, all admin consoles
- Service accounts: rotated quarterly minimum
- Service account credentials: never committed to git (use Railway / hosted
  secrets only)

### 3.3 LLM API keys

- Per-provider keys with usage quotas
- Rotate quarterly
- Separate keys for dev / production / experimental
- Anomaly alerts on usage spikes

## Code & repo security

### 4.1 Secrets

- Never commit secrets (use `.env`, never `.env.example` with real values)
- `.gitignore` patterns enforced
- Pre-commit hook to detect common secret patterns (TODO — set up gitleaks or similar)
- If accidentally committed: rotate immediately + history rewrite

### 4.2 Dependencies

- Lockfiles committed
- Dependabot / equivalent enabled on critical repos (n-clerk, propozel)
- Major version updates: review changelog + run tests before merge

### 4.3 Code review

- Production-touching changes: 2-operator review minimum
- Operational repo changes (templates, content): 1 operator review acceptable
- Emergency fixes: post-fix review with retrospective

## Infrastructure security

### 5.1 Network

- Production services behind Cloudflare WAF
- Admin interfaces: restricted to operator IPs where possible, or 2FA gated
- VPN / Tailscale for any internal-only services

### 5.2 Storage

- R2 / S3 buckets: not public unless explicitly required (assets, public docs)
- Database: not internet-exposed; access via Supabase pooler only
- Backups: encrypted, tested restore quarterly

### 5.3 Logging & monitoring

- Application logs: 30-day minimum retention
- Auth logs (failed login, privilege change): 12-month retention
- Anomaly alerts: failed auth burst, unusual API usage, large data egress

## Incident response

Refer to `policies/data-protection.md` Section 8 for breach response.

Other incident types:
- Service outage → status page + customer notification per engagement SLA
- Compromised credential → immediate rotation + audit of recent activity
- Suspected social engineering attempt → log + train + share pattern in
  `knowledge/01-raw/`

## Physical / device security

Even though NAUCode is remote-first:

- Devices used for NAUCode work: full-disk encryption (FileVault / BitLocker)
- Screen lock with timeout
- No unencrypted USB transfer of client data
- Lost device: report immediately, remote-wipe if MDM available

## Third-party access

Fellow Teams accessing NAUCode tools:

- Time-bound access (per engagement duration)
- Audit access on engagement closure
- No shared accounts — each Fellow Team member has own credentials

## Status

Baseline policy. Reviews:
- Annual: full policy review
- Quarterly: control effectiveness review
- On incident: targeted re-review of relevant section

For client requirements beyond this baseline (e.g., SOC 2 attestation,
ISO 27001 certification), engagement-specific addendum required.

## Changelog

| Date | Change | Approver |
|---|---|---|
| 2026-05-11 | Initial skeleton | (TODO) |

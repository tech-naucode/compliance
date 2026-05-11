# Fellow Team Master Services Agreement — Template

**⚠️ Template only.** Counsel review before first use.

Specifically for engaging external dev teams ("Fellow Teams") to deliver work
under NAUCode engagements. Combines MSA-style scope with IP assignment +
non-circumvention + quality SLA.

---

## Parties

**Prime:** NAUCode [legal entity]
**Fellow:** [Fellow team legal entity]

## 1. Scope

Fellow performs work as directed by NAUCode under specific Engagement Orders
("EO" — equivalent to SOW). Each EO references this MSA.

## 2. Margin and pricing

2.1 NAUCode pays Fellow per EO. NAUCode's relationship and pricing with end
Client is separate and not Fellow's concern.

2.2 Fellow shall not directly invoice end Client.

2.3 [TODO — payment terms — typical Net 30 from milestone acceptance]

## 3. Non-circumvention

**Critical clause. Counsel review mandatory.**

3.1 During the term of this Agreement and for [TODO — typical 24 months] after
termination, Fellow shall not:

(a) Directly or indirectly solicit any Client introduced through this Agreement
    or any engagement
(b) Accept work from such Client outside of this Agreement
(c) Bypass NAUCode to offer services Fellow performed under this Agreement

3.2 If approached directly by Client, Fellow shall:
- Inform NAUCode within 5 business days
- Decline or route through NAUCode

3.3 Breach: liquidated damages of [TODO — typical 2× of expected NAUCode
margin on bypassed engagement] plus NAUCode's right to injunctive relief.

## 4. IP and confidentiality

4.1 All Work Product assigned to NAUCode per the IP Assignment Clause
(see `ip-assignment-template.md`). NAUCode methodology IP carve-out applies.

4.2 Fellow shall not reuse Work Product or NAUCode methodology for any other
client without written consent.

4.3 Mutual confidentiality per terms in NDA (see `nda-template.md`).

## 5. Quality SLA

5.1 Fellow delivers per EO specifications. NAUCode's QA AI worker (see
`tech-naucode/consult/agents/deliverable-qa/`) reviews before Client release.

5.2 Defect resolution: Fellow remedies defects identified by QA within
[TODO — typical 5 business days] at no additional charge.

5.3 SLA targets per EO. Persistent SLA breach (3+ in 6 months) triggers
scorecard review and possible termination.

## 6. Fellow Team scorecard

NAUCode maintains monthly scorecard in `vendor-<fellow-slug>/scorecard-current.md`
covering:

- Quality (QA pass rate)
- Time (on-time delivery rate)
- Margin (gross margin to NAUCode after Fellow payment)
- Communication / responsiveness

Fellow is entitled to scorecard transparency. Disputes resolved at monthly
sync.

## 7. Term

7.1 Initial 12 months, auto-renews 12-month terms unless either Party
terminates with 60 days notice.

7.2 Termination for cause: 30-day cure period for material breach.

## 8. Indemnification

[TODO — mutual indemnification with caps — REQUIRES COUNSEL REVIEW for
jurisdiction-specific limits]

## 9. Governing law / disputes

[TODO — JURISDICTION + forum — COUNSEL REVIEW, considering Fellow's
jurisdiction may differ from NAUCode's]

## 10. Specific anti-patterns banned

10.1 Fellow shall NOT:

(a) Reference NAUCode methodologies (LIFT, Certainty Units, Certainty Engine)
    in marketing to other clients without written consent
(b) Use NAUCode-developed prompts, templates, or AI worker configurations for
    other clients
(c) Discuss NAUCode pricing or margin with any third party
(d) Take screenshots of NAUCode internal tools (Propozel, dashboards, etc.)
    for external use

10.2 Breach of these patterns: material breach under Section 7.2.

---

## Signatures

NAUCode: _____________ Date: _____
Fellow: _____________ Date: _____

## Drafting notes

- Non-circumvention clause (Section 3) — most important; counsel-tune for
  enforceability in Fellow's jurisdiction
- IP carve-out for LIFT (Section 4.1) — non-negotiable from NAUCode side
- Margin transparency (Section 6) — gives Fellow visibility, builds trust,
  but NAUCode reserves discretion on Client pricing
- Liquidated damages amount (3.3) — counsel-set for enforceability

## Changelog

| Date | Change | Approver |
|---|---|---|
| 2026-05-11 | Initial skeleton | (TODO) |

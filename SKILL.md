---
name: legal-docs
description: Generate comprehensive Terms of Service and Privacy Policy documents through systematic verification. Use when creating legal documents for a new app/service, auditing existing legal docs for gaps, preparing for App Store submission (Apple/Google), or ensuring regulatory compliance (FTC, CCPA, state laws). NOT for non-US businesses (EU/GDPR needs local counsel), highly regulated industries (HIPAA, SEC, gambling), or when you already have legal counsel.
---

# Legal Docs Skill

Generate bulletproof Terms of Service and Privacy Policy documents through systematic 8-phase verification.

## Philosophy

**Brainstorming ≠ Systematic Audit**

Never claim documents are "bulletproof" based on what you can think of. Verify against:
1. Actual regulatory requirements (FTC, state laws)
2. Competitor documents (25+ apps)
3. Lawsuit settlements and enforcement actions
4. App store requirements
5. Comprehensive legal checklists
6. Adversarial scenarios (think like a plaintiff's attorney)

## Process Overview

```
Phase 1: Research & Context (30 min)
    ↓
Phase 2: Initial Draft (1-2 hours)
    ↓
Phase 3: Feature Audit (30 min)
    ↓
Phase 4: Regulatory Checklist (1 hour)
    ↓
Phase 5: Competitor Analysis (1-2 hours)
    ↓
Phase 6: Adversarial Review (30 min)
    ↓
Phase 7: Edge Case Audit (30 min)
    ↓
Phase 8: Final Verification (30 min)
```

---

## Phase 1: Research & Context

Before writing anything, document the app profile:

```markdown
## App Profile
- **App Name:**
- **Platform:** (iOS / Android / Web / PWA)
- **Business Model:** (subscription / freemium / one-time / free)
- **Target Market:** (US only / international)
- **User Age:** (18+ / 13+ / all ages)

## Features Inventory
[ ] User accounts    [ ] Subscriptions    [ ] Free trial
[ ] AI/ML features   [ ] User content     [ ] Location data
[ ] Camera/photos    [ ] Document scanning [ ] Push notifications
[ ] SMS messaging    [ ] Affiliate links   [ ] Social features

## Third-Party Services
- Auth: (Google, Apple, etc.)
- Backend: (Firebase, Supabase, AWS)
- Payments: (Stripe, App Store, Google Play)
- Analytics: (Mixpanel, Amplitude)
- AI: (OpenAI, Anthropic)
```

---

## Phase 2: Initial Draft

Use templates in `templates/` folder:
- `templates/TERMS_OF_SERVICE_TEMPLATE.md`
- `templates/PRIVACY_POLICY_TEMPLATE.md`

### Essential ToS Sections
1. Agreement to Terms
2. Description of Service
3. Eligibility
4. Account Registration
5. Subscription & Pricing
6. Free Trial Terms
7. Payment & Billing
8. Cancellation & Refunds
9. User Content
10. Feature Disclaimers (AI, scanning)
11. Prohibited Uses
12. Intellectual Property
13. Third-Party Services
14. Disclaimers & Liability Limits
15. Dispute Resolution / Arbitration
16. Indemnification
17. Termination
18. Service Continuity
19. Changes to Terms
20. General Provisions
21. Contact Information

### Essential Privacy Policy Sections
1. Information We Collect
2. How We Use Information
3. How We Share Information
4. Third-Party Services
5. Data Security
6. Data Retention
7. Your Rights (CCPA, state laws)
8. Children's Privacy
9. International Transfers
10. Changes to Policy
11. Contact Information

---

## Phase 3: Feature Audit

For EVERY app feature, verify:
- [ ] Described in ToS
- [ ] Data collection disclosed
- [ ] Appropriate disclaimers added
- [ ] Third parties disclosed
- [ ] Liability limitations cover it

See `references/feature-requirements.md` for feature-specific requirements (AI, subscriptions, scanning, affiliates, etc.)

---

## Phase 4: Regulatory Checklist

Run the **complete 150+ item checklist** in `references/regulatory-checklist.md`

Key regulations covered:
- FTC Negative Option Rule (subscriptions)
- California ARL (auto-renewal)
- CCPA/CPRA (privacy)
- Apple App Store requirements
- Google Play requirements
- State privacy laws (Virginia, Colorado, Nevada)

**Do NOT skip items. Every checkbox matters.**

---

## Phase 5: Competitor Analysis

Research **25+ similar apps**:
- 10 direct competitors
- 5 subscription apps with similar pricing
- 5 apps with similar features
- 5 apps from related industries

See `references/competitor-analysis-guide.md` for detailed process.

Look for:
- Clauses you don't have
- Stronger wording
- Unique disclaimers
- Regulatory statements you missed

---

## Phase 6: Adversarial Review

Think like a plaintiff's attorney. For each scenario, verify protective clause exists:

**Physical Harm:** User follows advice → injury/death/property damage
**Financial Harm:** Auto-renewal disputes, refunds, chargebacks
**Data Harm:** Breach, identity theft, stalking via shared accounts
**Regulatory:** FTC enforcement, class actions, PAGA claims
**Contract:** "Never agreed" claims, unconscionability, minors

---

## Phase 7: Edge Case Audit

Run the complete edge case audit in `references/edge-case-audit.md`

Categories:
- Account security (hacking, lost device, dormant accounts)
- Billing (chargebacks, proration, failed payments)
- Technical (permissions, cellular data, battery)
- Legal (PAGA waiver, jury waiver, survival clauses)
- User situations (deceased users, domestic abuse, shared devices)

---

## Phase 8: Final Verification

### Automated checks:
```bash
# Check for required terms
grep -ic "auto.*renew\|cancel\|arbitrat\|class action\|as is\|wrongful death\|PAGA" TERMS_OF_SERVICE.md

# Check Privacy Policy
grep -ic "ccpa\|right to delete\|do not sell\|third party\|data retention" PRIVACY_POLICY.md
```

### Final questions:
1. All app features covered?
2. All third-party services disclosed?
3. All data types disclosed?
4. All regulatory requirements met?
5. Competitor gaps addressed?
6. Adversarial scenarios covered?
7. Edge cases addressed?
8. Documents readable by normal humans?

### Fill all placeholders:
`[DATE]` `[COMPANY NAME]` `[STATE]` `[SUPPORT EMAIL]` `[PRIVACY EMAIL]` `[COMPANY ADDRESS]`

---

## Output Artifacts

After completing all phases:
1. **TERMS_OF_SERVICE.md** — 10,000-15,000 words, 150+ sections
2. **PRIVACY_POLICY.md** — 4,000-6,000 words, 60+ sections
3. **LEGAL_AUDIT_REPORT.md** — Competitor analysis findings
4. **CHECKLIST_VERIFICATION.md** — Completed checklist

---

## Common Pitfalls

1. **Claiming "done" too early** — Always run full checklist
2. **Brainstorming instead of researching** — Use external sources
3. **Generic templates** — Customize for your features
4. **Missing state laws** — Not just federal/CCPA
5. **Weak AI disclaimers** — AI apps need extra protection
6. **Skipping competitor analysis** — 25+ apps minimum

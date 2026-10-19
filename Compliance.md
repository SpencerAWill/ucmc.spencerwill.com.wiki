# Compliance Matrix

This is the **obligation → site behavior** map. Each row connects an external requirement (federal/state law, UC policy, the club's own constitution, accessibility standards) to the file or route in `apps/ucmc-web/` that satisfies it. The point is to make a future audit fast — "did we satisfy obligation X?" should be answerable by reading this table, not by re-deriving it from git history.

When you add a compliance-shaped feature (a new legal route, a retention rule, an accessibility gate, an audit trail), update the relevant row here. When you change one of the source documents (a constitutional amendment, a UC policy revision, a new state law), revisit every row that cites it.

## Source documents

| Code | Document |
| --- | --- |
| `R40-03-01` | UC Rule 40-03-01 / Policy 1.13.1 — registered student organizations and use of UC marks. See [UC Trademark and Licensing for RSOs](./UC%20Trademark%20and%20Licensing%20for%20RSOs.md). |
| `SUBBRAND` | Subset of `R40-03-01` — sub-brand disambiguation (UCMC ≠ UC Health, etc.) |
| `OH-SB1` | Ohio SB 1 (2025) — Advance Ohio Higher Education Act |
| `CL` | Collin's Law (Ohio) — anti-hazing |
| `OH-SB29` | Ohio SB 29 — student data privacy in K-12, referenced for posture |
| `FERPA` | Family Educational Rights and Privacy Act (federal) |
| `EIT921` | UC EIT Accessibility Policy 9.2.1 — WCAG 2.1 AA on official surfaces |
| `CAMPUS` | Federal CAMPUS Act (effective 7/29/2025) |
| `TRAVEL` | UC Student Travel Policy 1.10.2 |
| `WAIVER` | UCMC Constitution Article VI §6.4 — waiver of liability as condition of membership |
| `ANTIHAZE` | UCMC Constitution Article XII — anti-hazing stance |
| `MEMOPEN` | UCMC Constitution Article III §3.2 — open membership eligibility |
| `ROSTER` | UC RSO Handbook — CampusLINK as canonical roster authority |
| `BYLAW1.3` | UCMC Bylaws §1.3 — Treasurer's custody of paper waivers + medical info |
| `CSA` | Federal Clery Act — Campus Security Authority obligations |

Files are linked relative to repo root unless noted otherwise.

---

## Public-facing disclosures

### `R40-03-01` — Registration disclaimer on every page using the UC name
**Obligation:** every page of an RSO's website that uses the University name must carry the verbatim Rule 40-03-01 disclaimer in Arial or Times New Roman.

**Implementation:** rendered by the `<RegistrationDisclaimer />` component in [`apps/ucmc-web/src/components/layouts/app-layout.tsx`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/components/layouts/app-layout.tsx) — appears in the footer of every authenticated and unauthenticated page. Text comes from the `REGISTRATION_DISCLAIMER` constant in [`apps/ucmc-web/src/config/legal.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/config/legal.ts). Font is forced via inline `style={{ fontFamily: 'Arial, "Helvetica Neue", sans-serif' }}` to survive Tailwind class purging.

A standalone `/disclaimer` route renders the same text on its own page.

### `SUBBRAND` — UCMC vs. UC Health disambiguation
**Obligation:** if the sub-brand could be confused with another UC entity, disambiguate.

**Implementation:** `SUBBRAND_DISAMBIGUATION` constant in `legal.ts`, rendered in the same footer block as the registration disclaimer and on `/disclaimer`.

### `OH-SB1` + `CAMPUS` + UCMC Const Art XII — Non-discrimination
**Obligation:** mirror UC's Notice of Non-Discrimination (protected categories), Ohio SB 1 (2025), and the federal CAMPUS Act (EO 2022-06D antisemitism definition).

**Implementation:** [`/nondiscrimination`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/nondiscrimination.tsx). Body comes from `NON_DISCRIMINATION_BODY` in `legal.ts`. Linked from the footer's "Legal" nav.

### `CL` + UCMC Const Art XII — Anti-hazing
**Obligation:** UC's hazing policy + Maxient report form + Ohio anonymous tip line must be reachable; UCMC must affirm its own anti-hazing stance.

**Implementation:** [`/anti-hazing`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/anti-hazing.tsx). Body comes from `ANTI_HAZING_BODY` in `legal.ts`. Linked from the footer.

### UCMC Const Art III §3.2 — Open membership
**Obligation:** state eligibility (open to any UC student), dues, and the verification-not-gatekeeping framing of the approval queue.

**Implementation:** [`/membership`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/membership.tsx). Body in `legal.ts`.

---

## Waiver flow (`WAIVER`, `BYLAW1.3`)

### Constitutional requirement
Article VI §6.4 makes a signed waiver of liability a **condition of membership** — UCMC is a high-risk-activity club and the waiver is the legal artifact that survives an injury incident. Bylaw §1.3 keeps medical info / emergency-contact custody with the Treasurer **off-platform**.

### Implementation
Paper-in-hand model — chosen specifically so medical PII never touches Cloudflare:

1. The canonical PDF lives at [`apps/ucmc-web/public/legal/ucmc-waiver-v1.pdf`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/public/legal/ucmc-waiver-v1.pdf) and is served as a static asset. Filename version-pinned via `WAIVER_PDF_PATH` and `WAIVER_VERSION` in `legal.ts`.
2. [`/waiver`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/waiver.tsx) renders the transcribed waiver text (accessible reference copy — PDFs alone fail WCAG) plus a "Download blank waiver PDF" button and printing instructions.
3. The member prints, signs, and physically hands the paper to an officer.
4. The Treasurer or President opens [`/members/waivers`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/members.waivers.tsx) and marks the member attested for the current club season. Permission gate: `waivers:verify`, granted by [migration `0016_officer_roles_seed.sql`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/drizzle/migrations/0016_officer_roles_seed.sql) to seeded officer roles `role_president` and `role_treasurer`.
5. The attestation row in `waiver_attestations` is non-PII metadata: `(userId, cycle, version, attestedAt, attestedBy)`. No medical info, no signature image, no R2 object.
6. The `requireCurrentWaiver` guard in [`apps/ucmc-web/src/features/auth/guards.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/features/auth/guards.ts) requires a non-revoked row matching `(userId, currentSeason(), WAIVER_VERSION)` — bumping `WAIVER_VERSION` invalidates every existing attestation.

### Cycle convention
Annual. [`src/config/club-season.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/config/club-season.ts) is the only place that should compute the current season (`"YYYY-YY"`).

**The waiver term is the club season: Aug 1 → Jul 31, Cincinnati-local.** A member attested for season `"2025-26"` is covered from Aug 1 2025 through Jul 31 2026, and signing mid-season covers the whole season — `attestWaiver` stamps the season at attest time, so someone back from a fall co-op who signs in January gets the season that opened the previous August.

**There is no grace window.** Collection is continuous — paper can be handed to an officer any day of the year — so there is no collection period for grace to bridge, and the club runs trips in early August, which a grace window would let ride on the previous season's waiver.

Constitution Article VI §6.4 makes the signed waiver a condition of membership but sets **no term**, so the annual re-collection cadence is club operating policy, stricter than what the constitution requires.

> **History.** The boundary was **Aug 21** until Oct 2026 — a fake-precise proxy for UC's first day of classes, a date that moves every year. It was moved to Aug 1 in [#266](https://github.com/SpencerAWill/ucmc.spencerwill.com/issues/266): classes start in the last week of August, but club trips go out earlier in the month, so the season has to open before the semester does. This page previously said **August 15**, which was never the value in the code.

**Do not confuse the season with the officer term.** Bylaws §2.1 and §2.4 elect officers at the tenth meeting of Spring Semester and seat them "during the first week of the Summer Semester," for a one-year term — roughly May → May. `historical_officers.school_year` uses the same `"YYYY-YY"` label format as the season but denotes that different window.

---

## Identity & roster (`ROSTER`, `FERPA`)

### M-numbers are not collected
The site **never** collects UC's student/staff ID number — schema, registration form, exports, admin tooling. Removed from schema in [migration `0013_drop_m_number.sql`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/drizzle/migrations/0013_drop_m_number.sql).

This avoids a FERPA-adjacent edge case (UC student records implications) and is stated plainly on `/privacy`. Privacy section lives in `PRIVACY_BODY` in `legal.ts`.

### CampusLINK is canonical
The site is **additive**, not the canonical roster. The Treasurer maintains the canonical UCMC roster on CampusLINK per Bylaw §1.3. Stated on [`/about`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/about.tsx).

---

## Privacy posture (`FERPA`-aware, plus CCPA-style operational hygiene)

### Self-serve data export
Promise: members can download a JSON copy of everything we have on them.

**Implementation:** `exportMyDataAction` in [`apps/ucmc-web/src/features/auth/server/magic-link-actions.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/features/auth/server/magic-link-actions.server.ts), HTTP envelope at [`apps/ucmc-web/src/routes/api/account.export.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/api/account.export.ts). Includes user, profile, emergency contacts, role memberships, session metadata, waiver-attestation history. **Excludes** passkey credentials and magic-link token hashes — dumping authenticator material makes account-takeover scenarios worse.

### Self-serve hard delete
Promise: members can immediately delete their account; the deletion is irreversible.

**Implementation:** `deleteMyAccountAction` (same module). Cascades through profile/sessions/passkeys/role assignments/emergency contacts/waiver attestations via FK. Avatars in R2 deleted explicitly. Authored announcements remain (anonymized via `createdBy` SET NULL) so the timeline doesn't tear. Self-protection: refuses to delete the only remaining `system_admin` (must promote a successor first).

UI lives on [`/my/account/preferences`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/my._tabs.preferences.tsx) — confirmation dialog requires re-typing the email on file.

### Automated retention
Promise: rejected registrations purged after 30 days, deactivated accounts after 12 months, revoked waiver attestations after 90 days, orphan R2 objects reconciled daily.

**Implementation:** Cloudflare cron trigger (`0 12 * * *` UTC = 08:00 EDT / 07:00 EST; moved from 08:00 UTC when gear reminders started riding the same tick, so the emails don't land overnight) in [`apps/ucmc-web/wrangler.jsonc`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/wrangler.jsonc) → custom worker entry [`apps/ucmc-web/src/server-entry.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server-entry.ts) → [`apps/ucmc-web/src/server/cron/retention.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/cron/retention.server.ts). The R2 orphan sweep has a 5-minute upload-race age guard so an in-flight avatar upload can't be clipped. Pre-migration NULL timestamps are skipped so historical state isn't auto-purged retroactively.

### Privacy notice
[`/privacy`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/routes/privacy.tsx) (body in `PRIVACY_BODY` in `legal.ts`) inventories exactly what's collected, names every processor (Cloudflare, Resend), states what's *not* collected (M-numbers, medical info, payments), lists retention windows that match the cron, documents the deletion path, and lists every cookie set.

### Dev email outbox (dev only, never prod)
Promise: email from the **dev** environment is not sent to anyone. It is held for one day where only the developer can read it, and production has no equivalent. ([ADR 0001](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/docs/adr/0001-dev-email-outbox.md), #297.)

**What it holds:** `email_outbox` stores each message's recipient address, subject and full plain-text body. For a magic link the body **is a working sign-in credential** for up to 15 minutes. It is the only table in the schema that holds correspondence; `email_sends` deliberately carries no recipient.

**Where it can exist:**
- **Dev only.** [`infra/outbox.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/infra/outbox.ts) throws if `emailOutbox` is set on the `prod` stack.
- **Refused without its locks.** The app refuses `EMAIL_OUTBOX` without the Access settings it verifies against ([`email-tier.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/email/email-tier.ts)).
- **On prod** the table exists, because migrations are shared, and stays empty.

**Who can read it:** `/dev/outbox` sits behind a Cloudflare Access application whose allow list is one address, the developer's. The page also verifies the Access token itself ([`outbox-page.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/email/outbox-page.server.ts)): signature, issuer, audience, expiry and an email claim. Service tokens are refused. The Worker answers on its custom domain only (`workers_dev` and `preview_urls` are off), so there's no other route to it. Anyone with D1 read access to the dev database can also read the table: the deploy and infra tokens, and the dashboard.

**Retention:** one day. Rows are pruned on every page read and swept by the daily retention cron ([`outbox.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/email/outbox.server.ts), [`retention.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/cron/retention.server.ts)).

**Export and delete:** outbox rows are not part of `exportMyDataAction` and are not cascaded by `deleteMyAccountAction`. They're keyed by address, not by user, and exist only on dev, for at most a day. The 1-day window is the bound.

**`/privacy`:** deliberately unchanged. The privacy notice describes the production service, which neither writes nor sends outbox mail; prod's processors (Cloudflare, Resend) are unchanged. **Turning the outbox on for prod would be a compliance change** — privacy notice, export, delete, and this row — not a config flag.

---

## Security headers (defense-in-depth)

[`apps/ucmc-web/src/server/headers.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/headers.server.ts) middleware sets:
- `Content-Security-Policy` (currently enforced; Turnstile + Cloudflare frame allowed)
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`

---

## Accessibility (`EIT921`)

### Static lint gate
[`apps/ucmc-web/eslint.config.js`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/eslint.config.js) wires `eslint-plugin-jsx-a11y` with a curated rule set at error level (alt-text, label-has-associated-control, no-noninteractive-element-interactions, role-has-required-aria-props, etc.). Curated rather than the plugin's full recommended config so a plugin upgrade can't silently widen the gate.

### Runtime gate
[`apps/ucmc-web/e2e/a11y.spec.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/e2e/a11y.spec.ts) runs axe-core against every public + auth-entry route on every PR via the `a11y` job in [`.github/workflows/ci.yml`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/.github/workflows/ci.yml). Fails on `serious` or `critical` violations under tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`.

### App-shell affordances
- Skip link as the first focusable element on every page (`apps/ucmc-web/src/components/layouts/app-layout.tsx`)
- `<main id="main" tabIndex={-1}>` landmark wrapping route content
- `<nav aria-label="Primary">` on the app header
- Form fields wire `aria-describedby` to their description and error nodes via stable IDs (`apps/ucmc-web/src/lib/form/fields.tsx`)

---

## RBAC + governance (Constitution Art IV / V / VI)

### Role separation
`system_admin` is the technical operator role (platform mechanics). Officer roles for **Treasurer**, **President**, and **Advisor** seeded by [`migration 0016_officer_roles_seed.sql`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/drizzle/migrations/0016_officer_roles_seed.sql) handle constitutional duties. `system_admin` keeps every permission via the bypass at [`apps/ucmc-web/src/server/auth/principal.server.ts`](https://github.com/SpencerAWill/ucmc.spencerwill.com/blob/main/apps/ucmc-web/src/server/auth/principal.server.ts), so a single human can hold both technical and officer roles without losing capability.

Other elected officer roles in the constitution (Vice President, Secretary, Equipment Officer, Outings Officer) can be created at runtime through `/members/roles` when the website needs to gate something on them — no point seeding empty roles.

### Permission map (today)
- `roles:manage`, `roles:assign`, `members:view_private`, hard-delete, audit access — `system_admin`
- `waivers:verify` — `system_admin`, `role_president`, `role_treasurer`
- `members:manage` — `system_admin`, future approver/officer roles. Gates the `/members/management` surface (pending approve/reject, unclaimed pre-add, rejected un-reject, deactivated reactivate)

---

## Operational obligations (off-platform)

These are **operator action items**, not engineering items. Tracked separately because they require human follow-through outside the codebase.

| Obligation | Status |
| --- | --- |
| File CSI Name/Brand/Logo Use Requests (3 forms via GetInvolvedUC) for `R40-03-01` approval | **Pending** — must be filed with 30-day lead time before public launch |
| UCMC waiver legal review | **Done** — UCMC has an approved waiver PDF; v1 placed |
| Advisor CSA acknowledgment recorded in officer runbook | **Pending** |
| Privacy contact alias (real reachable mailbox) | **Pending** — currently `ucmountaineering@gmail.com` placeholder |
| Travel authorization workflow definition (`TRAVEL`) | **Pending** |

---

## What's NOT here yet (gaps to track)

- **Audit log** (`CSA` paper trail). Constitutionally important — the retention cron now deletes user rows, so without an audit log there's no surviving record of who approved/rejected/deactivated a member that later auto-purged. Tracked in the Phase C roadmap.
- **Officer runbook** (`CSA`, `TRAVEL`). The "what's automated vs. what stays manual" guide — filing CSI forms, Travel Authorization workflow, advisor's CSA reporting obligation. Tracked.
- **Cookie inventory page section.** Privacy page already enumerates cookies; a dedicated `/privacy#cookies` anchor section is a Phase D nice-to-have.
- **Privacy & threat model document.** A more thorough `.wiki/Privacy and Threat Model.md` with data flow diagrams. Tracked.

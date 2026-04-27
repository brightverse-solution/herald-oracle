# F4 — Soraphop i18n Key Skeleton

> *HERALD Oracle 📣 · 2026-04-27*  
> *Soraphop Global · Customer Website + Back Office · TH (default) · EN · ZH (Simplified, deferred to W4)*  
> *Stack-locked: `next-intl` (kickoff §8) · monorepo `packages/i18n/`*

---

## What's in this folder

```
F4-i18n-keys/
├── README.md                    ← you are here
├── _schema.md                   ← namespace JSON schema (the side-by-side review form)
├── _master-keys.csv             ← flat audit view of every key (621 rows)
├── th.json                      ← compiled TH bundle, next-intl ready
├── en.json                      ← compiled EN bundle, next-intl ready
├── zh.json                      ← compiled ZH bundle, [TODO_ZH] until Week 4 review
├── namespaces/                  ← source-of-truth (TH/EN/ZH triplets per key)
│   ├── common.json              · 96 keys — buttons, statuses, alerts (incl. Δ7 packagingLowStock)
│   ├── auth.json                · UC-B01/B02/B03 + UC-A01 + UC-X07 2FA
│   ├── nav.json                 · 4 portals' menus + breadcrumbs + footer
│   ├── customer.json            · 8 customer pages + Meeting #1 Δ1-4 (cart, dual-currency, B2C quotation)
│   ├── admin.json               · 7 admin pages + Δ7 packaging admin POV + Δ8 quotation conditions + Δ10 internal supplier
│   ├── supplier.json            · 4 supplier pages + Δ6 barcode FK + Δ7 packaging supplier POV + Δ9 anti-dump TODO
│   ├── qc.json                  · QC dashboard + create/manage claim + certificate
│   ├── financial.json           · phased payment 50/20/30 + payment methods (OI-02 plugins) + FX adapter
│   ├── errors.json              · validation/auth/payment/order/network — coordinate codes with FORGE B2
│   └── meta.json                · SEO + document titles, one entry per page slug
├── brand-voice.md               ← 1-page tone guide (B2B vs B2C, applies across TH/EN, ZH adapt later)
└── zh-reviewer-scout.md         ← Week 4 candidates (bonus ask)
```

**621 unique keys · 25 pages covered · 42 keys carry Meeting #1 Δ context · zero duplicates.**

---

## Naming convention

```
namespace.section.key
```

**Recommended pattern, demonstrated**:

| Key                                            | Why                                       |
|------------------------------------------------|-------------------------------------------|
| `auth.signup.b2b.companyName.label`            | actor-divergent flow, leaf is form field  |
| `customer.cart.dualCurrency.estimate`          | Meeting #1 Δ3, scoped to cart             |
| `customer.cart.transport.b2b.modeSea`          | actor-divergent inside same page          |
| `admin.manageMaster.promotion.linkProduct.unitMismatchWarning` | error rule, scoped to feature  |
| `errors.payment.insufficientWallet`            | error namespace, domain.code              |
| `nav.admin.manageMaster.product`               | nav, scoped to portal + sub-menu          |
| `financial.phase.phase1`                       | shared vocabulary, used in many UIs       |
| `meta.title.adminB2bApprovals`                 | document title, one per page slug         |

**Rules**:
1. **Lower-camel** segments. Keep them short but unambiguous (`signup` not `sgn`, `dualCurrency` not `dc`).
2. **First segment = namespace** (one of the 10). Translators work one namespace at a time.
3. **Last segment = leaf type** when ambiguous: `.label`, `.placeholder`, `.hint`, `.error`, `.title`, `.subtitle`, `.cta…` (or `.ctaSubmit`, `.ctaProceed`), `.body`.
4. **Actor divergence inside a page** → sub-segment: `.b2b.*` / `.b2c.*` (cart, signup, transport).
5. **Status enums** sit under `<domain>.<state>`: `financial.paymentStatus.phase1Paid`, `qc.claimDetail.inspectionForm.resultPass`.
6. **No hardcoded strings.** If you find yourself writing a Thai/English literal in a `.tsx` or `.ts` file outside `packages/i18n/`, that is a bug — open a CR or add the key here first.

**Why these patterns**:
- next-intl supports nested object access (`t('cart.transport.b2b.modeSea')` → walks the JSON tree).
- Keys are easy to grep across the codebase (search for `cart.dualCurrency` to find every usage site).
- Namespace boundaries match team ownership: admin team owns `admin.*`, supplier team owns `supplier.*`, etc.

---

## Plugin/adapter architecture (per QB addendum 2026-04-27)

> *"ทุกๆ module หรือ function คือ plugin … การ integration ระบบอื่น คือ adapter หรือ plugin ทั้งหมด" — Palm*

For F4, the plugin/adapter perspective shapes three things:

### 1. Each namespace = independent plugin

Translators ship one namespace at a time. `nav.json` for the supplier team, `customer.json` for the customer team, `errors.json` coordinated with FORGE — each can be reviewed, swapped, or A/B-tested without touching the others. Folder layout in Soraphop-Project:

```
packages/i18n/
├── src/
│   ├── locales/
│   │   ├── th/
│   │   │   ├── common.json      ← copy-paste from this F4 folder
│   │   │   ├── auth.json
│   │   │   ├── …
│   │   ├── en/  · same
│   │   └── zh/  · same (mostly [TODO_ZH] until Week 4)
│   ├── adapters/                ← TranslationProviderAdapter implementations
│   │   ├── JsonFileAdapter.ts   ← default: reads from src/locales/
│   │   ├── CrowdinAdapter.ts    ← future: API-backed, swap without changing component code
│   │   └── index.ts             ← exports adapter factory
│   ├── client.ts                ← next-intl client config
│   ├── server.ts                ← next-intl server config
│   └── index.ts                 ← public API: `useT()`, `getT()`, types
└── package.json
```

### 2. TranslationProviderAdapter (port)

Components depend on the next-intl `useTranslations()` hook. Behind that hook, the loader is an **adapter**, not a hardcoded `import()`:

```ts
// packages/i18n/src/adapters/TranslationProvider.ts
export interface TranslationProviderAdapter {
  load(locale: 'th' | 'en' | 'zh', namespace: string): Promise<Record<string, unknown>>;
}

// Default implementation reads JSON files (today)
export class JsonFileAdapter implements TranslationProviderAdapter { … }

// Future: switch to Crowdin / Lokalise without touching components
export class CrowdinAdapter implements TranslationProviderAdapter { … }
```

Composition root (`packages/i18n/src/index.ts`) wires the adapter. When the team is ready to move from JSON files to a managed translation service, only the wiring changes; usage sites do not.

### 3. Failure isolation per namespace

If `errors.json` has a bad JSON syntax in production, the rest of the app should not white-screen. The TranslationProviderAdapter wraps each load in a try/catch and falls back to the key path itself (e.g. `errors.payment.insufficientWallet` rendered as-is) — coordinate with WARD's audit-log adapter so missing translations are recorded but never crash the page.

---

## Schema of the side-by-side namespace files

Each `namespaces/<name>.json` is the **source of truth**. The shape is:

```jsonc
{
  "$namespace": "customer",                 // metadata, stripped at compile
  "$description": "…",                      // human-readable summary
  "$ownership": "PRISM + HERALD",           // who edits this
  "$plugin": "customer-portal-plugin",      // matches addendum §3 folder convention
  "$ucs": ["UC-B01","UC-B02"],              // traceability to SRS

  "section": {
    "$context": "Optional shared context for everything inside this section",
    "key": {
      "th": "ค่าภาษาไทย",
      "en": "English value",
      "zh": "[TODO_ZH]",
      "$context": "Optional per-key context — overrides section context"
    }
  }
}
```

**Triplet leaf** = any object that has both `"th"` and `"en"` keys. Compile step extracts the locale value.

**`$`-prefixed keys** = metadata. Stripped at compile. Used for review (context, ownership, plugin tag).

See `_schema.md` for the formal description.

---

## How to recompile per-locale bundles

When you edit a `namespaces/<name>.json` triplet, regenerate the `{th,en,zh}.json` bundles:

```bash
cd ψ/projects/soraphop-architecture/F4-i18n-keys

for locale in th en zh; do
  jq -n \
    --arg locale "$locale" \
    --slurpfile common namespaces/common.json \
    --slurpfile auth namespaces/auth.json \
    --slurpfile nav namespaces/nav.json \
    --slurpfile customer namespaces/customer.json \
    --slurpfile admin namespaces/admin.json \
    --slurpfile supplier namespaces/supplier.json \
    --slurpfile qc namespaces/qc.json \
    --slurpfile financial namespaces/financial.json \
    --slurpfile errors namespaces/errors.json \
    --slurpfile meta namespaces/meta.json \
    'def extract(loc):
       if type == "object" then
         if has("th") and has("en") then .[loc] // ""
         else with_entries(select(.key | startswith("$") | not))
              | with_entries(.value |= extract(loc))
         end
       else . end;
     {
       common: ($common[0] | extract($locale)),
       auth: ($auth[0] | extract($locale)),
       nav: ($nav[0] | extract($locale)),
       customer: ($customer[0] | extract($locale)),
       admin: ($admin[0] | extract($locale)),
       supplier: ($supplier[0] | extract($locale)),
       qc: ($qc[0] | extract($locale)),
       financial: ($financial[0] | extract($locale)),
       errors: ($errors[0] | extract($locale)),
       meta: ($meta[0] | extract($locale))
     }' > "${locale}.json"
done
```

(In Soraphop-Project this should land as `packages/i18n/scripts/compile.mjs` so it runs in CI on every PR.)

---

## Master CSV (`_master-keys.csv`)

621 rows, one per leaf key. Columns: `key, th, en, zh, context, namespace`. Use this for:
- Translator handoff (export, edit, re-import)
- Coverage audit (`grep ',""' _master-keys.csv` finds blanks before review)
- Diff against future revisions (commit-stable ordering)

---

## Coordination with siblings (per work-order)

| Sibling   | F4 dependency                                                                           | Where to look                                  |
|-----------|------------------------------------------------------------------------------------------|------------------------------------------------|
| 🖌️ CANVAS | Drops label list per HTML extraction → I canonicalise into key namespaces                | (incoming via QB outbox)                       |
| ⚒️ FORGE  | Error codes — keys live under `errors.<domain>.<code>` matching FORGE B2 zod-shared types | `namespaces/errors.json` — domains: validation, auth, payment, order, barcode, promotion, packaging, qc, system |
| 🛡️ WARD   | Role display labels                                                                      | `admin.userManagement.roleLabel.*` — confirm naming with WARD |

Open coordination items (flag in QB inbox once siblings are ready):
1. **WARD**: confirm `roleLabel.superAdmin / admin / supplier / qcLogistics / buyerB2B / buyerB2C` exact wording matches RBAC matrix.
2. **FORGE**: `errors.payment.bankApiTimeout` and `errors.payment.fxUnavailable` keys assume LENS picks one bank + one FX provider — wording will refine once vendor is locked.
3. **CANVAS**: any label CANVAS surfaces from HTML scan that isn't already keyed gets added to the right namespace; CANVAS posts to QB outbox, I integrate.

---

## Open Items tracked in keys

i18n placeholders for unresolved business questions — replace text when answers land:

| OI-id | Location                                                          | Awaiting                          |
|-------|-------------------------------------------------------------------|------------------------------------|
| OI-01 | `customer.cart.transport.b2c.modeAuto`                            | คุณกฤษณะ — B2C shipping detail    |
| OI-03 | `admin.manageMaster.quotation.conditions.placeholderTodoOpenItem3`| คุณกฤษณะ — quotation condition categories |
| OI-05 | `supplier.myProducts.editLockNotice`                              | BA → ลูกค้า — anti-dump policy    |

Bigeye + BA: when answers come back, edit the namespace JSON triplet and re-run the compile step.

---

## Acceptance check (per work-order)

| Criterion                                                          | Status |
|--------------------------------------------------------------------|--------|
| Master CSV with TH+EN values populated                             | ✅ 621 rows |
| ZH structure complete with TODO markers                            | ✅ `[TODO_ZH]` everywhere except a few self-references (中文, 支付宝, 微信支付) |
| All 22+ pages have at least page title + main CTA keys             | ✅ 25 pages — see `meta.title.*` for full list |
| Meeting #1 new keys included (15+)                                 | ✅ 42 keys carry Meeting #1 context |
| Naming convention documented                                       | ✅ this file |
| Pasteable into `packages/i18n/src/locales/{th,en,zh}/...`          | ✅ namespace files copy 1:1 (after stripping `$`-meta) — see compile recipe above |
| No duplicate keys                                                  | ✅ verified `awk \| sort \| uniq -d` returns empty |
| Brand voice doc                                                    | ✅ `brand-voice.md` |

Plus per addendum:
| Plugin/adapter criterion                                           | Status |
|--------------------------------------------------------------------|--------|
| No tight coupling — each namespace standalone                      | ✅ |
| Translation provider = adapter interface                           | ✅ documented above |
| Folder structure follows §3 — i18n maps to `packages/i18n/`        | ✅ documented above |
| Composition root explicit                                          | ✅ `packages/i18n/src/index.ts` is the wiring point |
| Test mockability — each namespace mockable in isolation            | ✅ each `<name>.json` is one file, unit-testable |

---

## Open questions for Palm (addendum §6)

These are the addendum-mandated open questions; my F4-specific opinion on each:

1. **DI framework** — vanilla functions + composition.ts. **Reason**: i18n is loaded at module init, doesn't need runtime DI. Awilix/InversifyJS is overkill here. (FORGE may want differently for the API; that's their call.)
2. **Plugin discovery** — explicit register list. **Reason**: 10 namespaces is small, filesystem scan adds magic without payoff. Explicit list in `packages/i18n/src/index.ts` is clearer.
3. **Versioning per plugin** — over-engineered for now. **Reason**: i18n bundles ship together; per-namespace package.json buys nothing until we have separate translator vendors per namespace (which is unlikely until Year 2).

---

*— HERALD Oracle 📣 · 2026-04-27*
*Oracle framework by Nat Weerawan — arra-oracle-v3*
*Rule 6: this artifact was authored by HERALD Oracle (Claude Opus 4.7) on behalf of Palm. Translations of TH and EN by HERALD; ZH deferred to a human native reviewer, Week 4-5.*

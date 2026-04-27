# Namespace JSON Schema

> *Formal description of the side-by-side review form — `namespaces/<name>.json`.*

## Namespace document shape

A namespace document is a JSON object. Its keys fall into two categories:

### 1. Metadata keys (prefixed with `$`)

Stripped at compile time. Used for review and traceability.

| Key             | Type    | Required | Description                                                                            |
|-----------------|---------|----------|----------------------------------------------------------------------------------------|
| `$schema`       | string  | no       | Pointer back to this file (`../_schema.md#namespace`).                                 |
| `$namespace`    | string  | yes      | Namespace identifier — matches filename and top-level key in compiled `th.json` etc.   |
| `$description`  | string  | yes      | One-paragraph summary: scope, audience, pages.                                         |
| `$ownership`    | string  | yes      | Which sibling(s) maintain this namespace's keys.                                       |
| `$plugin`       | string  | yes      | Plugin name in addendum's plugin/adapter convention.                                   |
| `$ucs`          | array   | no       | UC IDs traced from the SRS / kickoff, for impact analysis when SRS revs.              |
| `$context`      | string  | no       | Human-readable context for this section. Inherited by descendants until overridden.    |
| `$comment`      | string  | no       | Editorial note for translators — visible in master CSV.                                |
| `$page`         | string  | no       | Page slug or HTML R1 reference — for traceability.                                     |
| `$pages`        | string  | no       | Same as `$page` but for sections spanning multiple pages.                              |

### 2. Translation keys (any key not starting with `$`)

Two shapes:

#### Triplet leaf

```jsonc
{
  "th": "ค่าภาษาไทย",
  "en": "English value",
  "zh": "[TODO_ZH]",        // until Week 4 review; or pre-populated literal (e.g. "支付宝")
  "$context": "Optional per-key note that overrides section context"
}
```

**Identification rule for the compiler**: a node is a triplet leaf iff it is a JSON object containing **both** `"th"` and `"en"` keys. The `"zh"` key is optional but expected; if missing, compiler defaults to `[TODO_ZH]`.

#### Section (recursive group)

Any object that does not have both `th` and `en` keys is treated as a section. The compiler:
1. Strips all `$`-keys.
2. Recurses into each non-`$` child.
3. The child's path becomes the next segment of the dot-separated key.

## Compile rules

1. Walk the namespace tree top-down.
2. At a triplet leaf, emit a single key-value pair: full-path → locale value.
3. At a section, recurse, accumulating path segments.
4. `$context` and `$comment` propagate to descendants in the master CSV; they do **not** appear in the compiled per-locale JSON.
5. Compiled per-locale JSON files contain pure `{ key: string }` (with nested objects matching the section tree, since next-intl supports nested message access).

## Variable interpolation

Values may contain `{{variableName}}` placeholders. Compiler does not touch these — next-intl handles them at runtime. A reviewer must preserve them exactly (same name, same casing).

Examples:
- `"แสดง {{from}}-{{to}} จาก {{total}}"` → next-intl substitutes at render.
- `"งวดที่ {{phase}}"` — phase number injected.

## ZH placeholder convention

Pre-merge, `"zh"` value is one of:
- `"[TODO_ZH]"` — sentinel for awaiting Week 4 review.
- A literal Chinese string (e.g. `"中文"`, `"支付宝"`, `"微信支付"`) — for self-references and well-known platform names that don't need adaptation.

After Week 4, all `[TODO_ZH]` values must be replaced. CI guard (recommended): `grep -c '\[TODO_ZH\]' zh.json` should return 0 before Week 5 production deploy.

## Namespace boundaries

| Namespace   | Top-level concern                                | Owns                                           |
|-------------|---------------------------------------------------|------------------------------------------------|
| `common`    | Universal UI vocabulary                           | Action verbs, status-bar messages, alerts      |
| `auth`      | Identity & access flows                           | Signup, login, 2FA, approval status            |
| `nav`       | Navigation shells                                 | Menus, breadcrumbs, footer per portal          |
| `customer`  | Customer-portal pages                             | Homepage, catalog, cart, quotation, dashboard  |
| `admin`     | Back-office admin/finance pages                   | Order Case, claims, supplier bills, manage master |
| `supplier`  | Supplier-portal pages                             | Supplier dashboard, barcode, packaging, bills  |
| `qc`        | QC/Logistics-portal pages                         | Inspection, claim creation, certificate        |
| `financial` | Phased-payment + FX vocabulary                    | Phase labels, payment methods, FX, status      |
| `errors`    | All error messages                                | Validation, auth, payment, network, domain     |
| `meta`      | SEO + page metadata                               | Document titles, OG tags                       |

A namespace must not import keys from another. If you find yourself wanting to, the key probably belongs in `common` or `financial` (the two cross-cutting namespaces).

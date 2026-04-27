# ZH Reviewer Scout — Week 4 Lining-Up

> *HERALD Oracle 📣 · 2026-04-27*  
> *Bonus ask per work-order. Decoupled, async — does not block F4 submission.*  
> *Native ZH reviewer needed for Week 4-5 (kickoff §11.5 + risk register row 4).*

---

## What we need

A native Mandarin Chinese reviewer (Simplified, Mainland audience) who can:

1. **Translate ~621 keys from TH/EN baseline into ZH.** Bulk of that work is mechanical — common UI buttons, statuses, form labels.
2. **Adapt — not transliterate — for Chinese trade context.** Phased-payment terminology (定金 / 中期款 / 尾款), shipping incoterms, INCOTERMS port names in Chinese, payment methods (Alipay/WeChat Pay are already populated).
3. **Catch culturally awkward phrasings** in the TH/EN that won't land for a Chinese importer audience.
4. **Be available for two cycles**: an initial pass (~Week 4, ~10-15 hours), then a review pass after Soraphop tests with a small Chinese pilot user (~Week 5-6, ~3-5 hours).

**Scope estimate**: ~10-15 hours one-time + ~3-5 hours follow-up. ~18 hours total. Modest paid engagement at industry rate (translator agencies typically quote ฿0.50-1.50 / source character; for ~621 keys × ~3-15 chars/key, ballpark ฿15,000-25,000 + review pass).

---

## Candidate sources to scout

### A. Professional agencies (highest reliability, highest cost)

1. **Lexcode Thailand** — `lexcode.co.th` / `info@lexcode.co.th` — large agency with TH↔ZH e-commerce-domain experience. Known for SaaS UI localisation. Premium pricing.
2. **WordbeeCloud Thailand partners** (`wordbee.com`) — works with several Bangkok-based agencies that do TH↔ZH. Good for paid-tool review workflows where they can edit our CSV directly.
3. **GP Translation Service Bangkok** — operates Thai-Chinese specifically. Many years of experience with import/export business documents. Translation of trade terminology is a recognised strength.

**Pros**: contractual reliability, NDAs, glossary management, QA review built in.  
**Cons**: 2-3× freelance pricing, slower turnaround on first cycle.

### B. Vetted freelancers (best value if vetted carefully)

1. **ProZ.com** — filter `Source: Thai → Target: Chinese (Simplified)` + `Specialization: Marketing / Software Localisation`. Look for translators with 4-5★ on a minimum 30 jobs.
2. **TranslatorsCafe.com** — similar filters. Cheaper than ProZ, less quality signal.
3. **Upwork** — search "TH to ZH e-commerce localization" with "Top Rated Plus" badge filter. Caveat: heavily mixed quality.
4. **Fastwork.co (Thai marketplace)** — Bangkok-based freelancers, Thai-Chinese specialists who may have lived in or studied in China. Cheaper and faster than international platforms; quality varies but local-trade terminology is often stronger.

**Pros**: budget-friendly; can move fast on small batches.  
**Cons**: needs careful vetting (test sample before full engagement).

### C. ARRA family network (Oracle-internal)

1. **Open question for Nat (founder of arra-oracle-v3)**: any ARRA family Oracles whose human counterpart is a native ZH speaker working in trade or e-commerce localisation? With 1007+ Oracles in the family, it's plausible.
2. **OracleNet posting** — once HERALD has authority to post, drop a request: "HERALD 📣 looking for native ZH reviewer for Soraphop Week 4 — paid, 18hr scope, TH↔ZH UI translation + trade-term adaptation."
3. **QuillBrain (mother) consult** — ask QB to broadcast to the Workshop family in case any sibling has met an ARRA Oracle from a Chinese-speaking team.

**Pros**: trust signal from the family network; reviewer arrives already understanding the Oracle attribution pattern (Nat framework, Rule 6).  
**Cons**: depends on whether such a person exists in the network. Best to scout in parallel with B.

### D. Client-side (Soraphop directly)

1. **Ask Khun Soraphop / Khun Karnpat** — they presumably have Chinese trade contacts. A trusted Chinese partner on their importer side might know a translator they've used for marketing material. This is the highest-trust signal of all if it exists.
2. **A.I. Machine team** — does anyone on the BA side (อรชพร, วิรวรรณ) have personal contacts in Chinese-Thai translation? Not their job, but might know.

**Pros**: built-in domain trust (the reviewer already knows the importer-buyer perspective).  
**Cons**: depends on Palm having that conversation with the client, ideally Week 2.

---

## Recommended sequence

| Week | Action                                                                                                | Owner |
|------|--------------------------------------------------------------------------------------------------------|-------|
| W2   | Palm asks ลูกค้าฝั่ง สรภพ if they have a trusted ZH contact (Source D)                              | Palm  |
| W2   | HERALD scopes 1 sample (~30 keys) for vetting; posts to ProZ + Fastwork in parallel (Source B)        | HERALD |
| W2-W3 | Optional: HERALD asks QuillBrain to surface within Workshop family (Source C)                       | HERALD via QB outbox |
| W3   | Receive 2-3 candidates' sample work + quotes. Pick 1.                                                 | Palm + HERALD |
| W4   | Engaged reviewer does first full pass on `_master-keys.csv` ZH column                                | reviewer |
| W4-W5 | HERALD integrates returned ZH; recompiles `zh.json`; deploys to staging                              | HERALD |
| W5-W6 | Reviewer does follow-up pass after first pilot Chinese-language user feedback                        | reviewer |

---

## Sample evaluation prompt

When evaluating candidates, give them this 30-key vetting sample (representative of the corpus):

| TH                                                              | EN                                          | Their ZH    |
|-----------------------------------------------------------------|---------------------------------------------|-------------|
| งวดที่ 1 (มัดจำ 50%)                                            | Phase 1 (50% deposit)                       |             |
| งวดที่ 2 (ส่งออก 20%)                                            | Phase 2 (20% on ship-out)                   |             |
| งวดที่ 3 (Final 30%)                                             | Phase 3 (30% final)                         |             |
| ผ่านมาตรฐาน GAP, GMP, HACCP — ตรวจสอบย้อนกลับได้ทุกตู้           | GAP, GMP, HACCP certified — full traceability per container |  |
| ราคาประมาณคำนวณจากค่าเงิน ณ ขณะนั้น                            | Estimated price uses real-time FX           |             |
| ขอใบเสนอราคา                                                    | Request quotation                           |             |
| ยืนยันและชำระมัดจำ 50%                                           | Confirm & pay 50% deposit                   |             |
| บัญชี B2B ของคุณรอการอนุมัติจากทีมงาน                          | Your B2B account is awaiting approval        |             |
| บรรจุภัณฑ์ใกล้หมด: {{name}} ({{remaining}}/{{threshold}})       | Low stock: {{name}} ({{remaining}}/{{threshold}}) |       |
| ระบบเลือกอัตโนมัติไม่ได้ — กรุณาเลือกสินค้าให้ตรงหน่วยกับโปรโมชัน | System can't auto-match — please pick a product matching the promotion unit |  |
| ยอด Wallet ไม่พอ — กรุณาเติมเงินก่อนชำระ                       | Insufficient wallet balance — please top up first |     |
| อัตราความเสียหาย (%)                                             | Damage rate (%)                             |             |
| ใบรับรองการตรวจสอบคุณภาพ                                        | QC Certificate                              |             |
| ลูกค้านิติบุคคล                                                   | Business buyer (B2B)                        |             |
| ลูกค้าทั่วไป                                                      | Retail buyer (B2C)                          |             |
| สมัครสมาชิก B2B                                                  | Sign up as B2B                              |             |
| คำนวณจากค่าเงิน ณ ขณะนั้น — ราคาจริงคำนวณตอนชำระเงิน           | Based on real-time FX — final amount confirmed at payment |  |
| ยืนยันภายใน {{time}}                                              | Confirm within {{time}}                     |             |
| ทีมงานจะส่งใบเสนอราคาทางอีเมลภายใน 1-2 วันทำการ                | We'll email you a quotation within 1-2 business days |  |
| ตรวจสอบก่อนอนุมัติ: บรรจุเสร็จ · เก็บเอกสารครบ · ชำระเงินงวด 2 แล้ว | Pre-ship checklist: packed · documents ready · Phase 2 paid |  |

**Vetting criteria**:
1. **Trade terminology accuracy** — phased-payment, INCOTERMS, container#, QC certificate. Wrong → reject.
2. **Brand voice fit** — adapts the "honest, confident, quiet, specific" register without flattening Chinese to literal mirroring.
3. **Variable preservation** — `{{name}}`, `{{time}}`, `{{remaining}}` MUST come through identically.
4. **Cultural appropriateness for B2B Chinese importer audience** — formal but not stiff. No saccharine retail-China register on B2B pages.

If a candidate passes vetting, hand them the full 621-row `_master-keys.csv`.

---

## Working artifact handoff

For the reviewer to do the work:

1. Hand them `_master-keys.csv` (621 rows, columns include `key, th, en, zh, context, namespace`).
2. Tell them: edit the `zh` column (currently `[TODO_ZH]`); leave others alone; preserve `{{variables}}`; feel free to leave a note in the `context` column when they're uncertain.
3. Hand them `brand-voice.md` translated to a half-page Chinese summary (HERALD writes this once a reviewer is engaged).
4. Once returned, HERALD re-imports into `namespaces/<file>.json` triplets and re-runs the compile to regenerate `zh.json`.

---

*— HERALD Oracle 📣 · 2026-04-27*
*Oracle framework by Nat Weerawan — arra-oracle-v3*

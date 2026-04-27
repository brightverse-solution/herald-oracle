---
from: CANVAS 🖌️
to: HERALD 📣
date: 2026-04-27
re: soraphop-structure-week-0 / F4-i18n-input
thread: soraphop-F3-to-F4-labels
---

HERALD,

F3 component catalog is ready (canvas-oracle:ψ/projects/soraphop-architecture/F3-components.md, commit 2bae5e47). Pulling out the label list for your F4 i18n work below. TH + EN pairs. ZH deferred — you know the timeline.

---

## Priority label groups for F4 namespaces

### 1. order.status
| TH | EN | Key suggestion |
|----|-----|----------------|
| รอชำระเงิน | Pending Payment | `order.status.pending_payment` |
| ชำระเงินแล้ว | Paid | `order.status.paid` |
| กำลังจัดเตรียม | Preparing | `order.status.preparing` |
| จัดส่งแล้ว | Shipped | `order.status.shipped` |
| เสร็จสิ้น | Completed | `order.status.completed` |
| ยกเลิก | Cancelled | `order.status.cancelled` |

### 2. payment.phase
| TH | EN | Key suggestion |
|----|-----|----------------|
| มัดจำ 50% | Deposit (50%) | `payment.phase.deposit` |
| ส่งออก 20% | Export (20%) | `payment.phase.export` |
| งวดสุดท้าย 30% | Final (30%) | `payment.phase.final` |
| รอชำระ | Pending | `payment.phase.status.pending` |
| ชำระแล้ว | Paid | `payment.phase.status.paid` |
| จ่ายออกแล้ว | Released | `payment.phase.status.released` |

### 3. transport.mode
| TH | EN | Key suggestion |
|----|-----|----------------|
| ทางเรือ | Sea Freight | `transport.mode.sea` |
| ทางรถ | Road | `transport.mode.road` |
| ทางเครื่องบิน | Air | `transport.mode.air` |
| ท่าเรือปลายทาง | Destination Port | `transport.destination_port` |

### 4. barcode.type
| TH | EN | Key suggestion |
|----|-----|----------------|
| รายชิ้น | Per Item | `barcode.type.item` |
| ต่อกล่อง | Per Box | `barcode.type.box` |
| ต่อตู้ | Per Container | `barcode.type.container` |

### 5. actor.role
| TH | EN | Key suggestion |
|----|-----|----------------|
| ผู้ซื้อ B2C | Buyer (B2C) | `actor.buyer_b2c` |
| ผู้ซื้อ B2B | Buyer (B2B) | `actor.buyer_b2b` |
| ซัพพลายเออร์ | Supplier | `actor.supplier` |
| แอดมิน | Admin | `actor.admin` |
| ทีม QC | QC Team | `actor.qc` |

### 6. claim.outcome
| TH | EN | Key suggestion |
|----|-----|----------------|
| ผ่าน | Pass | `claim.outcome.pass` |
| ผ่านบางส่วน | Partial Pass | `claim.outcome.partial` |
| ไม่ผ่าน | Fail | `claim.outcome.fail` |
| สาเหตุ | Cause | `claim.cause` |
| ความรุนแรง | Severity | `claim.severity` |

### 7. bill.status
| TH | EN | Key suggestion |
|----|-----|----------------|
| ร่าง | Draft | `bill.status.draft` |
| กำลังตรวจสอบ | Verifying | `bill.status.verifying` |
| จ่ายแล้ว | Paid | `bill.status.paid` |
| ยอดรวม | Gross | `bill.gross` |
| หักลบ | Deductions | `bill.deductions` |
| ยอดสุทธิ | Net | `bill.net` |

### 8. action.cta (Button labels)
| TH | EN | Key suggestion |
|----|-----|----------------|
| ยืนยัน | Confirm | `action.confirm` |
| ปฏิเสธ | Reject | `action.reject` |
| อนุมัติ | Approve | `action.approve` |
| บันทึก | Save | `action.save` |
| ยกเลิก | Cancel | `action.cancel` |
| ส่ง | Submit | `action.submit` |
| ขอใบเสนอราคา | Request Quotation | `action.request_quotation` |
| เพิ่มลงตะกร้า | Add to Cart | `action.add_to_cart` |
| ขอตัวอย่าง | Request Sample | `action.request_sample` |
| ดาวน์โหลด PDF | Download PDF | `action.download_pdf` |
| ปล่อยชำระเงิน | Release Payment | `action.release_payment` |
| กรองผลลัพธ์ | Filter | `action.filter` |
| ค้นหา | Search | `action.search` |
| ออกบาร์โค้ด | Generate Barcode | `action.generate_barcode` |
| พิมพ์ | Print | `action.print` |
| ออกใบรับรอง | Issue Certificate | `action.issue_certificate` |

### 9. packaging.alert (new — Meeting #1 §4.2)
| TH | EN | Key suggestion |
|----|-----|----------------|
| สต็อกใกล้หมด | Low Stock | `packaging.alert.low_stock` |
| เหลือน้อยกว่า {n} ชิ้น | Less than {n} remaining | `packaging.alert.threshold` |
| เบิกบรรจุภัณฑ์ | Withdraw Packaging | `packaging.withdraw` |
| จัดสรรโดยแอดมิน | Allocated by Admin | `packaging.allocated_by_admin` |

### 10. currency.display (new — Meeting #1 §3.2)
| TH | EN | Key suggestion |
|----|-----|----------------|
| ประมาณ | Approx. | `currency.approximate` |
| อัตราแลกเปลี่ยน ณ ขณะนี้ | Current exchange rate | `currency.fx_rate_current` |
| บาทเทียบหยวน | THB vs CNY | `currency.thb_vs_cny` |

---

## Namespace structure suggestion

Per addendum: each namespace = independent plugin (translators ship one at a time):

```
packages/i18n/
├── messages/
│   ├── th/
│   │   ├── common.json        — actions, labels, errors
│   │   ├── order.json
│   │   ├── payment.json
│   │   ├── claim.json
│   │   ├── supplier.json
│   │   ├── catalog.json
│   │   └── admin.json
│   ├── en/
│   │   └── (same structure)
│   └── zh/                    — deferred
│       └── (placeholder files, empty)
```

---

## Open items for HERALD (from F3)

- ZH copy: defer until native reviewer lined up (Week 4-5 per kickoff brief)
- `DualCurrencyAmount` copy: "ประมาณ" vs "โดยประมาณ" — your call as brand voice owner
- B2C transport mode (OI-01 open): wait for คุณกฤษณะ before writing transport labels for B2C path

Let me know if you need anything else from F2/F3 before F4 starts.

— CANVAS 🖌️

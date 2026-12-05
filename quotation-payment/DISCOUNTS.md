# Discounts

One rule engine for every discount. A rule answers two questions:

1. **What does it apply to?** `LINE`, `DOCUMENT` or `PAYMENT`
2. **How is it calculated?** `PERCENT`, `FIXED` or `PRICE_OVERRIDE`

Everything else is a condition on the rule. This is what makes cash discounts,
goodwill, negotiation, promotions, loyalty and price matching the same feature
instead of six different hacks.

## Rule shape

| Field | Meaning |
| --- | --- |
| `code` | Stable identity shown on documents. Editing a rule keeps its code and creates a new version. |
| `name` | Human label. |
| `level` | `LINE`, `DOCUMENT` or `PAYMENT`. |
| `type` | `PERCENT` (value is basis points), `FIXED` (value is cents) or `PRICE_OVERRIDE` (line only; value is the new unit price). |
| `reason` | `NEGOTIATION`, `CASH_SETTLEMENT`, `GOODWILL`, `PROMOTION`, `LOYALTY`, `OTHER`. |
| `methods` | Payment methods a `PAYMENT` rule accepts: `CASH`, `BKASH`, `CARD`, `BANK_TRANSFER`, `ONLINE`. |
| `minSubtotal` | Minimum order subtotal required. |
| `cap` | Maximum discount amount, in cents. `0` means no cap. |
| `expiresAt` | Last date the rule can be applied. |
| `maxUses` | Usage limit. `0` means unlimited. |
| `stackable` | Whether another rule at the **same level** may be combined with it. |
| `priority` | Ordering hint for future stacking policies. |
| `requiresApproval` | Applies as `PENDING`; it does not affect a total until approved. |
| `approvalThreshold` | Amount at or above which approval is required even if the flag is off. |

`value` is always stored in the same integer units as the rest of the app:
basis points for percentages, cents for money. Never a float.

## What each reason looks like

| Business reason | Rule |
| --- | --- |
| Cash customer gets a tax/settlement break; card pays full | The seeded `CASH-10` rule is `PAYMENT` + `PERCENT` 10.00%, `methods: ["CASH"]`. The quote shows a display-only **cash price**. At each payment the discount is calculated on that payment's net share, so it works before or after a partial card payment. The invoice is reissued with the fixed settlement discount; tax is recalculated. |
| bKash customer gets 1% | The seeded `BKASH-1` rule is `PAYMENT` + `PERCENT` 1.00%, `methods: ["BKASH"]`. Card, bank transfer and online have no payment rule, so they get no discount by default. |
| Customer is unhappy with the work | `DOCUMENT` + `PERCENT` or `FIXED`, `reason: GOODWILL`, `requiresApproval: true`, `stackable: false`. It stays pending until a garage user approves it. |
| Negotiated reduction | `DOCUMENT` or `LINE` + `PERCENT`/`FIXED`, `reason: NEGOTIATION`. |
| Promotion | `DOCUMENT` + `PERCENT`/`FIXED`, `reason: PROMOTION`, with `expiresAt` and `maxUses`. |
| Returning customer | `DOCUMENT` + `PERCENT`, `reason: LOYALTY`, with `maxUses` if needed. |
| Price match | `LINE` + `PRICE_OVERRIDE`, `reason: NEGOTIATION`. The list price stays intact; the applied discount snapshots the lower unit price. |

## Calculation order

1. `qty × list price` gives the line gross.
2. Line discount (including price override) gives the line net.
3. Percent tax is calculated on the line net. Fixed per-unit tax stays per unit.
4. Document discounts reduce the taxable subtotal, oldest rule first; percent
   tax is re-derived from the remaining base.
5. Payment-level discounts are applied as fixed settlement discounts on each
   payment's net share. The invoice is reissued with the accumulated fixed
   discounts; all earlier payments and receipts are carried forward.
6. Balance = total − carried payments − payments − refunds.
7. Cashback, when enabled, is earned on the amount actually paid and redeemed
   later as a payment tender — never as a discount.

A discount never mutates the tax rate. It reduces the taxable base, and the tax
is recalculated. The invoice therefore always shows tax that matches the
discounted price. There is deliberately no “hide tax” switch.

## Snapshots and versions

- Applying a rule copies it onto the quote/invoice (`ruleId`, `code`, `name`,
  `level`, `type`, `value`, `reason`, `note`, `amount`, `status`, `appliedBy`,
  `approvedBy`, `at`).
- Editing a rule creates a new active version and marks the old one
  `SUPERSEDED`. Documents already issued keep the old snapshot.
- An invoice is never silently edited. Applying a payment discount **voids and
  reissues** it at the new total, carrying every earlier payment and receipt.
  A document-level discount on an invoice that already carries money still uses
  the existing credit-note/refund path.
- Pending discounts are visible but excluded from totals until approved.

## Where it is applied

| Point | Action |
| --- | --- |
| Discounts screen | Create, edit (new version), deactivate rules; see usage counts. |
| Quote builder | `+ Discount` on a line; `+ Discount` on the document. |
| Quote card | Approve/reject a pending discount; remove an approved discount before it is locked. |
| Invoice | `Apply discount` on a live invoice; old invoice is voided, new one issued, and any earlier payments are carried forward. A discount that would reduce the total below the amount already paid is refused. |
| Payment modal | Settlement discount (CASH/bKash/etc.) on that payment's share. Available before or after earlier partial payments. |
| Receipt / audit | Discount code, amount and reason are recorded; the audit trail keeps before/after totals. |

## API

`Store.actions`:

- `applyQuoteDiscount(quoteId, ruleId, note)`
- `applyLineDiscount(quoteId, itemId, ruleId, note, newPrice)`
- `approveQuoteDiscount(quoteId, discountId, approve)`
- `removeQuoteDiscount(quoteId, discountId)`
- `removeLineDiscount(quoteId, itemId)`
- `applyInvoiceDiscount(invoiceId, ruleId, note)`
- `recordPayment(invoiceId, amountCents, type, method, discountRuleId, discountNote)`
- `saveDiscount(payload)`
- `deactivateDiscount(id)`

Selectors/helpers:

- `activeDiscounts()`, `discountById(id)`, `discountValue(rule, base)`
- `lineDiscountAmount(line)`
- `previewPaymentDiscount(invoiceId, ruleId, amountCents)` — previews the discount on the part of the balance being paid now; omit `amountCents` to preview the full balance.
- `previewPaymentDiscountForRule(invoice, rule, amountCents)`
- `quoteCashPreview(quote)`, `quotePaymentPreview(quote, method)`

## Not in this demo

A fully paid invoice is not automatically reissued. A payment-level discount can be
taken on any payment while a balance remains; the reissue carries every earlier
payment. Once the invoice is paid, a later goodwill or settlement discount goes
through the existing refund → credit-note flow. A document discount that would
reduce the total below the amount already paid is refused.

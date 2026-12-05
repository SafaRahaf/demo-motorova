# Cashback

Cashback is a customer wallet, not a discount. It is earned on successful
payments and redeemed later as a **payment tender**. That keeps the invoice's
price and tax untouched: the customer owes less because they used store credit,
not because the garage changed the price.

## Campaigns

A campaign is a row on the **Cashback** screen:

| Field | Meaning |
| --- | --- |
| `name` | Campaign label shown in the wallet ledger. |
| `rate` | Basis points earned on the amount actually paid. `200` = 2.00%. |
| `methods` | Payment methods that earn. Empty means every method. `CASH`, `BKASH`, `CARD`, `BANK_TRANSFER`, `ONLINE`. |
| `customerEmail` | Blank = every customer. Set an email to run the campaign for one customer. |
| `earnExpiryMonths` | How long each EARN entry stays available. `0` = never expires. |
| `maxEarnPerPayment` | Cap per payment. `0` = no cap. |
| `expiresAt` | Campaign end date. Existing EARN entries keep their own expiry. |
| `priority` | Higher wins when two campaigns match. A customer-specific campaign wins over a generic one regardless of priority. |

The seeded demo campaign is **Loyalty cashback 2%**, all methods, all customers,
no expiry. Edit it or deactivate it; existing wallet entries keep the rate and
expiry they were earned with.

## Ledger

`S.cashbackLedger` is append-only:

| Type | Effect |
| --- | --- |
| `EARN` | Adds cashback after a successful payment. Stores the rate, campaign name, payment, invoice, method and expiry. |
| `REDEEM` | Subtracts cashback when it is used as a tender on an invoice. |
| `REVERSAL` | Subtracts cashback when a payment is refunded. The reversal is proportional to the refunded share. |

Available balance = EARN (not expired) − REDEEM − REVERSAL, floored at zero.
Expired EARN entries stay in the ledger for audit but are not spendable.

## Earning

Every successful non-cashback payment looks up the best matching campaign for
the customer and method:

1. Campaign active and not past its end date.
2. Customer email matches, or the campaign is for all customers.
3. Method matches, or the campaign accepts every method.
4. Highest priority wins; a customer-specific campaign beats a generic one.
5. Earned amount = `round(amount paid × rate / 10000)`, capped by
   `maxEarnPerPayment`.

Cashback is earned on the cash actually received after any settlement discount.
It is never earned on a cashback redemption.

## Redeeming

On any invoice with a balance, the garage sees **Redeem cashback (£X)** when the
customer has a wallet. The modal caps the amount at the smaller of the wallet
balance and the invoice balance.

Redeeming creates a normal `CASHBACK` payment and receipt. It reduces
`amountPaid`/`balance` like any other tender, but it does **not** add an invoice
discount row and does not recalculate tax. The rest of the invoice can still be
paid by card, cash or bKash, in as many payments as needed.

## Refunds

A cashback redemption cannot be refunded as cash. Refunding a normal payment
claws back the cashback earned on the refunded share as a `REVERSAL` entry, so a
customer cannot keep the reward after getting the money back.

## Where it lives

- **Cashback** nav screen: campaigns, customer wallets, ledger modal.
- Invoice footer: **Redeem cashback** for the customer's available balance.
- Payment modal: shows the wallet balance in the subtitle.
- Receipts/payments ledger: `CASHBACK` tender.
- Audit trail: `CASHBACK_EARNED`, `CASHBACK_REDEEMED`, `CASHBACK_REVERSED`,
  `CASHBACK_RULE`.

## API

`Store.actions`:

- `saveCashbackRule(payload)`
- `deactivateCashbackRule(ruleId)`
- `recordPayment(invoiceId, amountCents, type, method, null, note)` with
  `method: "CASHBACK"` to redeem.

Helpers:

- `cashbackRuleFor(email, method)`
- `cashbackFor(amount, rule)`
- `cashbackBalance(email)`
- `cashbackSummary(email)`
- `cashbackLedgerFor(email)`
- `cashbackCustomers()`

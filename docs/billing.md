---
title: Billing
summary: How plans, per-minute pricing, usage, and invoices work for your clients.
tags:
  - billing
  - plans
  - usage
  - invoices
  - clients
keywords:
  - billing
  - plan
  - pricing
  - subscription
  - per minute
  - usage
  - invoice
  - overage
  - currency
help_key: billing.overview
help_keys:
  - billing.payment_method
  - billing.staging_tools
  - billing.staff_money
  - billing.staff_operator
  - billing.staff_switches
  - billing.staff_readiness
---

# Billing

callcat.ai bills **per minute** against a **subscription plan** on each
[client](clients.md). This page is the operator-facing view of how charges are made
up.

## Plans

Each client is on a plan that defines:

- a **monthly base fee**,
- an amount of **included minutes**,
- a **per-minute rate** for usage,
- an **overage rate** for minutes beyond the included bundle,
- a **forwarding rate** for transferred minutes, and
- **limits** on agents and phone numbers.

Operators have a **plan catalog** they can tune per their own needs, and pricing is
**multi-currency** (the client's currency is set when the client is approved).

!!! note "Test clients aren't billed"
    Clients in `testing` status, and `test` calls, are excluded from charges. Move a
    client to `active` when you're ready to bill it.

## How a charge is built

For a full month a client's charge is:

```
base fee
+ included-minutes bundle
+ overage      (extra minutes × overage rate)
+ forwarding   (transferred minutes × forwarding rate)
```

Partial months and mid-cycle plan changes are prorated:

- **Upgrades** take effect immediately and are prorated.
- **Downgrades** take effect at the start of the next month.

## The Billing area

The **Billing** tab shows, per period:

- a **summary strip** — base, usage, overage, and forwarding totals,
- a **per-client breakdown** you can search and export, and
- **billing history** you can drill into month by month.

All amounts are shown in each client's currency.

## Payment method

Operator admins save a card under **Billing > Payment method**. **Save card** (or
**Replace card**) sends you to our payment partner's page to enter the card, then
returns you to callcat.ai, which confirms it. The saved card is charged for your
monthly invoices. Your card details are never stored by callcat.ai. Operators billed
by bank transfer see "Bank transfer" instead. Users without the admin role see the
invoices only. The panel appears once billing by card is switched on for your account.

You can also **Remove card** (open invoices are then no longer charged automatically) and
set the **billing email** that invoice notices go to (up to 50 characters).

## Invoices

The **Invoices** table lists each invoice with its status. An open invoice shows
its due date, the reason of the last declined charge and when the next charge
attempt will run. A paid invoice has a receipt you can download. Every invoice has an **invoice PDF**. Admins see **Pay now**
on an open invoice when a card is saved and the amount is within the card limit; it charges
the saved card at once.

## Staging tools

Only on the staging environment, and only for staff. **Create test invoice** adds
an invoice of the amount you enter for the selected operator. **Create test invoice
due now** does the same and schedules its first charge attempt immediately.
**Run next attempt now** on an open invoice moves its next charge attempt to now;
the normal charge rules still apply. **Run daily step now** runs the daily collections step
and **Reconcile today** asks the payments service to reconcile today.

## Staff: money actions

Staff only. Every action asks for a note of 10 to 500 characters, which is kept in the audit trail.

### Payments list

Lists payments, filtered to **Needs review**, **Declined** or **All**.

### Mark paid

Records a bank transfer against an open invoice. If the amount is less than the invoice you must
tick **Write off the shortfall**. If a payment with the same reference, date and amount exists you
must confirm it is a different payment.

### Write off and void

**Write off** stops collecting an invoice. **Void** cancels an invoice that should not exist.

### Resolve

For a payment whose outcome is unknown: state whether it was paid, give the document number and
confirm you checked with the payment provider.

### Refund

Refunds all or part of a succeeded payment.

### Payment fees

Fees, tax and document fees per month, by provider and currency. Unknown values show as "unknown".

## Staff: operator controls

### Operator controls

On the Billing page with an operator selected.

### Pay method

Switches the operator between card and bank transfer and sets the billing time zone.

### Payment provider

Shows the provider in use and lets staff choose one of the allowed providers, or **default**.

### Money notes

Records a chargeback (with the provider's fee) or a bank refund made outside the system.

## Staff: switches

### Switches

Each change needs a note and emails the payments alert list.

### Collections paused

When on, no card charges are made.

### Operator billing UI

When off, operators do not see the payment method panel or Pay now.

## Staff: billing readiness

### Billing readiness

Lists every operator with its pay method, card, currency, time zone and billing email.

### Confirm billing

Confirms an operator from a chosen month, or excludes it with a note.

## Free weeks

Each operator has a small number of **free-week packages** (5 by default; a
super-admin can change this per operator). From a client's **Info** tab you can give
an `active` client **one** free week:

- it starts the moment you give it and ends **exactly 7 days later**, used or not;
- calls placed in that window are **not charged**, until the waived usage reaches the
  cap (10 in your billing currency by default, e.g. £10 / $10; a super-admin can set a
  different cap for your operator). The call that crosses the cap is split, and later
  calls bill normally;
- a client can only ever receive **one** free week, and it can't be taken back;
- only a super-admin can **extend** a free week (by 7 days at a time, from its current end,
  or from now if it has already ended) or **void** it early. A week whose cap is already
  reached can't be extended.

A super-admin sets the allowance and the cap from the operator's **Free weeks**
settings. The **Use the default cap** box keeps the platform cap (10 in the operator's
currency). Untick it to type a different cap for that operator only.

When a free week reaches **90% of its cap**, the operator's contact email and the
platform team get one warning email, and the client shows an amber "almost used up"
note on its Info tab and in the clients list.

Waived minutes never count against the plan's included bundle or overage. They show
on the Billing tab and as an informational line on the invoice. Because calls are
metered once a day, the "waived so far" figure lags by up to a day.

## Usage & reconciliation

Completed calls are metered into the current billing cycle automatically. The figures
you see reflect real usage at the client's effective pricing, so you can track charges
without having to generate invoices first.

## What's next

- Set up and manage clients → [Clients](clients.md)
- Operator-wide options → [Settings](settings.md)

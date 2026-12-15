---
type: Policy
title: Payments and payouts on Tempfind
description: How shift payments work on Tempfind - payment through the platform by card, hours approval
  within 24 hours, Stripe Connect payouts, 3.9% Shift Handling Fee for clinics, $3.99 Shift Admin Fee for
  professionals.
resource: https://tempfind.com/payment-policy/
tags:
- payments
- payouts
- stripe
- handling-fee
- hours-approval
language: en-CA
sources:
- id: payment
  resource: https://tempfind.com/payment-policy/
  title: Payment Policy (Version 3.2, effective 2026-12-01)
- id: professionals
  resource: https://tempfind.com/dental-professionals/
  title: For Dental Professionals
- id: clinics
  resource: https://tempfind.com/dental-clinics/
  title: For Dental Clinics
generated:
  by: claude/okf-recheck
  at: '2026-12-15T15:00:00Z'
status: stable
audience: public
verified:
- by: claude/source-review
  at: '2026-12-15T15:00:00Z'
approval_scope: Automated reading of the cited public pages on 2026-12-15; no human Tempfind approval implied.
stale_after: '2027-01-14T15:00:00Z'
id: tempfind:policies/payment-policy
---

# Payments and payouts on Tempfind

Clinics pay for shifts through Tempfind, and Tempfind pays professionals through its payment system. Direct payments between clinics and professionals are prohibited unless Tempfind approves them in writing. The current Payment Policy is Version 3.2, effective December 1, 2026.[^payment][^professionals][^clinics]

## How does the payment flow work?

1. The professional completes the shift and submits worked hours.
2. The clinic has 24 hours to approve or dispute the hours. Without a response, the hours count as approved. Disputed shifts are not billed until resolved.
3. The clinic is charged the professional's pay, the 3.9% Shift Handling Fee and any placement fee.
4. For bookings confirmed on or after December 1, 2026, the professional is paid through Stripe Connect after a one-time account setup and verification. Payout timing depends on settlement and banking.

Shifts confirmed before December 1, 2026 keep their original e-transfer arrangement.[^professionals]

## Which payment methods are accepted?

Credit cards and other methods Tempfind expressly approves, processed through Stripe or another authorized provider. The clinics page also lists debit and direct deposit.[^payment][^clinics]

## Which fees apply?

| Fee | Who pays | Amount |
|---|---|---|
| Placement fee (Pay Per Hire) | Clinic | $69 per shift |
| Business Unlimited membership | Clinic | $149 per month per location, 12-month initial term |
| Shift Handling Fee | Clinic | 3.9% of the professional's confirmed payable compensation |
| Shift Admin Fee | Professional | $3.99 per payable shift; dentists 1.5% of payable compensation; deducted at payout |

The Shift Admin Fee applies to bookings confirmed on or after December 1, 2026. All prices are in Canadian dollars and exclude taxes.[^payment][^professionals]

Example from the Payment Policy: 7 hours at $50 is $350; the Shift Handling Fee is $13.65, total $363.65 before placement fees and taxes.

The policy describes the $69 placement fee both as per completed shift (section 2.2) and per confirmed shift (section 3.1); see [open questions](../governance/open-questions.md).

## Can payments be refunded or disputed?

- Subscription fees, placement fees and Shift Handling Fees are non-refundable unless the policy, an agreement or the law requires otherwise. Unused subscription periods are not refunded pro rata.
- Disputed charges must be reported within 10 business days of the transaction. Tempfind aims to respond within 10 business days.
- Renewal cancellations must be submitted at least 30 days before renewal.
- After a failed payment Tempfind may retry, ask for another method or restrict features. Improper chargebacks may lead to an account review.

## What are booking credits?

When a clinic cancels a fully paid Pay Per Hire booking, it receives one complimentary booking credit. Credits are single-use, non-transferable, have no cash value and do not cover professional pay, Shift Handling Fees or taxes.[^payment]

## Related concepts

- [Clinic plans and fees](../products/pricing.md)
- [Services for professionals](../products/for-professionals.md)
- [Cancellation rules](cancellation-policy.md)
- [Payments FAQ](../faq/payments.md)

[^payment]: Payment Policy (Version 3.2, effective 2026-12-01), https://tempfind.com/payment-policy/, checked 2026-12-15.
[^professionals]: For Dental Professionals, https://tempfind.com/dental-professionals/, checked 2026-12-15.
[^clinics]: For Dental Clinics, https://tempfind.com/dental-clinics/, checked 2026-12-15.

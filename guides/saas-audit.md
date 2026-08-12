# SaaS Audit Workflow

Last updated: 2026-08-12

A SaaS audit is a structured review of software subscriptions, owners, renewal dates, licenses, invoices, and recurring costs. The goal is not only to cancel tools. The goal is to make every recurring software cost visible and intentional.

## 1. Choose The Audit Scope

Start with one clear scope:

- Personal/freelance software subscriptions
- One department
- One workspace or business unit
- The full company software stack

Avoid trying to fix everything in one sitting if nobody has maintained a subscription inventory before.

## 2. Collect Subscription Sources

Check multiple sources because no single source is complete:

- Gmail or Outlook billing receipts
- Bank and card statements
- PayPal billing agreements
- Apple App Store subscriptions
- Google Play subscriptions
- Accounting software
- Expense reports
- SSO or identity provider app lists
- Team interviews
- Browser bookmarks and password manager records

## 3. Build The First Inventory

Use `templates/saas-inventory.csv` and add every tool you find.

At minimum, record:

- Tool name
- Vendor
- Owner
- Monthly or annual cost
- Currency
- Billing cycle
- Renewal date
- Status
- Cancellation URL

## 4. Assign Owners

Every tool needs a human owner. If a tool has no owner, it is difficult to review, downgrade, cancel, or renew responsibly.

Use `templates/software-owner-register.csv` for owner tracking.

## 5. Normalize Costs

Convert annual, quarterly, and weekly charges into a monthly equivalent so the team can compare tools fairly.

Examples:

- Annual cost / 12 = monthly equivalent
- Quarterly cost / 3 = monthly equivalent
- Weekly cost * 52 / 12 = monthly equivalent

Keep the original billing cycle too. Monthly equivalent is for comparison; renewal timing still matters.

## 6. Review Each Tool

For every subscription, decide:

- Keep
- Cancel
- Downgrade
- Consolidate
- Renegotiate
- Review later

Use `templates/renewal-review-checklist.md` before large annual renewals.

## 7. Create A Renewal Calendar

Add reminders before renewal dates:

- 7 days before small monthly renewals
- 30 days before annual renewals
- 60-90 days before contracts or negotiated plans

## 8. Repeat The Process

Recommended cadence:

- Monthly: add new subscriptions and review upcoming renewals
- Quarterly: review unused tools and owners
- Annually: full SaaS stack audit

## Helpful CostLoop Resources

- [CostLoop email scanner guide](https://costloop.app/extension-guide/)
- [Finding subscriptions by email](https://costloop.app/blog/manage-my-subscriptions-email-scanner/)


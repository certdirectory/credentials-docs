# Billing & Plans

CertDirectory Credentials has three plans. Each organization has its own plan: you can own several organizations on different plans.

## Plan comparison

| | **Free** | **Professional** | **Enterprise** |
|---|---|---|---|
| Price, paid monthly | **$0** | **$49** a month | **$250** a month |
| Price, paid yearly | **$0** | **$529** a year | **$250** a month |
| How to get it | Start free | Pay by card | [Contact us](https://credentials.certdirectory.io/contact) |
| Recipients a month | 1,000 | 1,000 | 10,000 |
| Badge templates | 1,000 | Unlimited | Unlimited |
| Owners per organization | 1 | 2 | Unlimited |
| Signed Open Badges 3.0 credentials | ✅ | ✅ | ✅ |
| Skills on credentials | ✅ | ✅ | ✅ |
| Expiry dates and renewals | ✅ | ✅ | ✅ |
| Emails with your logo | ✅ | ✅ | ✅ |
| [QR code for events](event-claim-qr.md) | ✅ | ✅ | ✅ |
| Analytics | ✅ | ✅ | ✅ |
| [Bulk CSV issuance](bulk-issuance.md), people in one file | – | 1,000 | 10,000 |
| [QR code on credentials](../verification/qr-codes.md) | – | ✅ | ✅ |
| [Verified issuer mark](domain-verification.md) | – | ✅ | ✅ |
| [API keys](../api/authentication.md) | – | 1 | Unlimited |
| Support | Contact form | Priority email | Priority email |

**Coming soon on Enterprise:** automatic expiry reminders, an export of all credentials to CSV, and an activity log.

The "monthly recipients" metric counts **unique recipient emails per organization per calendar month**. Re-issuing or revoking-and-reissuing the same email in the same month does **not** count again.

## What "Unlimited owners" means on Enterprise

You can promote any number of members to **Owner**. Useful when multiple co-leads need full administrative control (billing, signing keys, member management).

## Upgrading to Professional

1. Go to [**Pricing**](https://credentials.certdirectory.io/pricing), or click **Upgrade Plan** in the **Subscription** section of your organization page.
2. Choose **Monthly** or **Yearly**, then click **Choose Professional**.
3. Choose the organization. The list shows the organizations that you **own** and that are on the Free plan.
4. Click **Continue to payment**. You go to Stripe's payment page.
5. Enter your payment details and confirm. Stripe brings you back, and the new plan starts within a few seconds.

If you leave Stripe's page without paying, nothing is charged and your organization stays on the Free plan.

Only an organization's **owner** can change its plan.

## Getting Enterprise

Click **Contact us** on the [pricing page](https://credentials.certdirectory.io/pricing). We set it up with you.

## Managing your subscription

On the organization page, the **Subscription** section shows:

- Your **current plan** with a coloured badge.
- Your **subscription status** (for example Active or Payment Due).
- Your **next billing date**, or the date on which a cancelled subscription ends.
- A **Manage Billing** button (owners only) that opens the Stripe Customer Portal — change card, view invoices, cancel.

Other members see the plan, but only an owner can change it.

## Subscription statuses

| Status | What it means |
|---|---|
| **Free Tier** | The organization is on the Free plan. |
| **Active** | The subscription is paid and current. |
| **Payment Due** | The last payment failed. Update your card in **Manage Billing**. Stripe tries again. |
| **Cancelled** | The subscription has ended, and the organization is on the Free plan. |

## Cancelling

Cancel any time in **Manage Billing**. You keep the paid features until the end of the period that you have paid for. Then your organization goes back to the Free plan by itself.

After that:

- **Everything you have issued stays valid** and can still be verified.
- **Bulk issuance** and the **QR code on credentials** are no longer available.
- You **can't create new API keys**.
- **Badge templates** above the Free limit are kept. You can't create new ones until you are below it.
- **Owners** above the Free limit stay. You can't add more.
- Your **verified issuer mark** stays.

## Plans that we gave you

We can also give an organization a plan, for example to a partner. You don't pay for it, so there is no **Manage Billing** button. [Contact us](https://credentials.certdirectory.io/contact) to change it.

## Receipts & invoices

All receipts and invoices are issued by Stripe. Access them through the Stripe Customer Portal:

1. Click **Manage Billing**.
2. Open **Invoice history**.
3. Download PDFs for any past invoice.

## Tax & VAT

Stripe automatically calculates and collects applicable taxes based on the billing address you provide.

## Need help?

- Plan questions: see the [pricing page](https://credentials.certdirectory.io/pricing).
- Billing problems: use **Contact us** on the platform, or email support directly.
- Enterprise, or more than 10,000 recipients a month: [contact us](https://credentials.certdirectory.io/contact).

## Next

- [Members & Roles](members-and-roles.md)
- [API Authentication](../api/authentication.md)

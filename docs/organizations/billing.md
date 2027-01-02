# Billing & Plans

CertDirectory Credentials has three plans. Each organization has its own plan: you can own several organizations on different plans.

## Plan comparison

| | **Free** | **Professional** | **Enterprise** |
|---|---|---|---|
| Price, paid monthly | **$0** | **$49** a month | **$250** a month |
| Price, paid yearly | **$0** | **$529** a year | **$3,000** a year |
| How to get it | Start free | Pay by card | Pay by card |
| Recipients a month | 1,000 | 1,000 | 10,000 |
| Badge templates | 1,000 | Unlimited | Unlimited |
| Owners per organization | 1 | 2 | Unlimited |
| Signed Open Badges 3.0 credentials | ✅ | ✅ | ✅ |
| Skills on credentials | ✅ | ✅ | ✅ |
| Expiry dates and renewals | ✅ | ✅ | ✅ |
| Emails with your logo | ✅ | ✅ | ✅ |
| [QR code for events](event-claim-qr.md) | ✅ | ✅ | ✅ |
| [Analytics](analytics.md) | ✅ | ✅ | ✅ |
| [Bulk CSV issuance](bulk-issuance.md), people in one file | – | 1,000 | 10,000 |
| [QR code on credentials](../verification/qr-codes.md) | – | ✅ | ✅ |
| [Verified issuer mark](domain-verification.md) | – | ✅ | ✅ |
| [API keys](../api/authentication.md) | – | 1 | Unlimited |
| Support | Contact form | Priority email | Priority email |

**Coming soon on Enterprise:** automatic expiry reminders, an export of all credentials to CSV, and an activity log.

The "monthly recipients" metric counts **unique recipient emails per organization per calendar month**. Re-issuing or revoking-and-reissuing the same email in the same month does **not** count again.

## What "Unlimited owners" means on Enterprise

You can [make any number of members an owner](members-and-roles.md#make-someone-an-owner). This helps when several people need full control: the plan, the API keys and the team.

## Upgrading

1. Go to [**Pricing**](https://credentials.certdirectory.io/pricing), or open your organization and click **Settings → Plan and billing → See plans**.
2. Choose **Monthly** or **Yearly**, then click **Choose Professional** or **Choose Enterprise**.
3. Choose the organization. The list shows the organizations that you **own** and that are on a smaller plan. If yours is new, wait until we have approved it.
4. Click **Continue to payment**. You go to Stripe's payment page.
5. Enter your payment details and confirm. Stripe brings you back to your organization's overview. It says, for example, **You are on the Enterprise plan now** as soon as the plan has changed, usually within a few seconds.

If you leave Stripe's page without paying, nothing is charged and your plan does not change.

Only an organization's **owner** can change its plan.

### From Professional to Enterprise

Enterprise starts as soon as you pay. Stripe's page shows the amount before you confirm:

- **What is left of your last payment is taken off.** In the middle of a month, for example, you pay half of Enterprise, less half of Professional.
- If you pay **monthly** and stay with monthly, your renewal date stays the same.
- If you change between monthly and yearly, a new period starts on that day. When more is left than the new plan costs, you pay nothing that day, and the rest is used for your next payments.
- If your card is declined, or your bank needs a confirmation that you don't give, you stay on Professional. You can try again.

If your last payment did not work, the list says **Payment failed**. [Pay that bill first](#if-a-payment-fails).

## Going back to Professional

1. In **Settings → Plan and billing**, click **Manage plan**. Stripe's page opens.
2. Open your plan, click **Update plan**, and choose **Professional**.

You keep Enterprise until the end of the period that you have paid for. After that, everything you have issued stays valid, and your API keys keep working. You can't add owners or API keys until you are below the [limits of Professional](#plan-comparison).

## Managing your subscription

Open your organization and go to **Settings → Plan and billing**. It shows:

- Your **plan**, and how many recipients you have used this month.
- The date on which it **renews**, or on which a cancelled plan **ends**.
- **Payment failed**, if we could not take the last payment or it waits for your confirmation.
- A **Manage plan** button (owners only) that opens Stripe's page: change your card, see invoices, change your plan, or cancel.

Other members see the plan, but only an owner can change it.

## If a payment fails

Sometimes a renewal does not go through. Then every **owner** gets an email, and your organization's overview says **Your last payment did not work**. Your plan keeps working for about two weeks, so you have time to fix it.

| Email | What happened | What to do |
|---|---|---|
| **We could not take your payment** | Your card was declined. The email says when we try again. | Before that day, change your card, or click **Pay now** as described below. |
| **Confirm your payment** | The payment needs your approval, for example because your bank asks for it. We do not try again by ourselves. | Click **Confirm the payment** in the email, and follow the steps within 14 days. |
| **Your organization is on the Free plan now** | Nobody paid in time, so the plan has ended. | Upgrade again if you want it back. See [what stays and what stops](#when-your-plan-ends). |

You can also start from your organization:

1. On the overview, click **Open billing**, then **Manage plan**. Stripe's page opens.
2. Next to the open bill, click **Pay now** or **Confirm**.

When the payment has gone through, **Payment failed** disappears and you see the next renewal date again.

Most renewals need nothing from you. When you buy a plan, there is no such email: if your bank asks for a confirmation, you see it at once on Stripe's page.

## Cancelling

Cancel any time: click **Manage plan** in **Settings → Plan and billing**. You keep the paid features until the end of the period that you have paid for. Then your organization goes back to the Free plan by itself.

## When your plan ends

This is the same whether you cancelled the plan or a payment failed:

- **Everything you have issued stays valid** and can still be verified.
- **Bulk issuance** and the **QR code on credentials** are no longer available.
- Your [**API keys** stop working](../api/authentication.md#when-your-plan-ends). They work again if you upgrade later.
- **Badge templates** above the Free limit are kept. You can't create new ones until you are below it.
- **Owners** above the Free limit stay. You can't add more.
- Your **verified issuer mark** stays.

## Plans that we gave you

We can also give an organization a plan, for example to a partner. You don't pay for it, so there is no **Manage plan** button. [Contact us](https://credentials.certdirectory.io/contact) to change it.

## Receipts & invoices

All receipts and invoices are issued by Stripe. Access them through the Stripe Customer Portal:

1. In **Settings → Plan and billing**, click **Manage plan**.
2. Open **Invoice history**.
3. Download PDFs for any past invoice.

## Tax & VAT

Stripe automatically calculates and collects applicable taxes based on the billing address you provide.

## Need help?

- Plan questions: see the [pricing page](https://credentials.certdirectory.io/pricing).
- Billing problems: use **Contact us** on the platform, or email support directly.
- More than 10,000 recipients a month, or questions about Enterprise: [contact us](https://credentials.certdirectory.io/contact).

## Next

- [Members & Roles](members-and-roles.md)
- [API Keys](../api/authentication.md)

# Troubleshooting

Common issues and how to resolve them.

## Sign-up & email verification

### "The email to confirm my address never arrived"

1. Check your spam/junk folder.
2. Wait 1–2 minutes — email delivery can be slightly delayed.
3. Click **Resend link** on the "Check your email" page (allowed 3 times per 15 minutes). If you have closed that page, sign in with your email and password, and it opens again.
4. Add `notifications@credentials.certdirectory.io` to your contacts.
5. Some corporate email systems block external senders. Try a personal email if it's available.

### "This link no longer works"

- The link to confirm your email works for 24 hours. The link to reset your password works for 1 hour, and only once.
- Only the link in the newest email works. If you asked for more than one, open the last one.
- Click **Send new link** on the page. If the page offers **Sign in** instead, sign in with your email and password. If your email isn't confirmed yet, the "Check your email" page opens, and **Resend link** sends you a new one.

### "This password is not right" when I confirm my email

The page asks for the password you chose when you created the account. If you forgot it, or never chose one, click **Choose a new password** on the same page.

### "Your email is already confirmed"

There is nothing left to do. Click **Sign in**.

### The email to reset my password never arrived

Check your spam folder, and check that you used the address of your account. For privacy, the page doesn't say whether an address has an account. If you signed up with Google, you can use **Continue with Google** instead.

### I see "Check your email" when I sign in

You haven't confirmed your email address yet. Open the link in the email "Confirm your email for CertDirectory Credentials" and enter your password there. If the email isn't there, see above.

### "You already have an account"

Someone, probably you, has used this email address here before. Sign in, or click **Set a new password** to get a link by email. If you signed up with Google, use **Continue with Google**.

### "There were too many tries"

Wait as long as the message says, then try again.

---

## Issuing credentials

### "Organization not approved"

While we review your organization you can create badges, but you cannot issue credentials or invite people. Wait for approval (typically one business day). If your organization was rejected, you'll get an email with the reason, and your dashboard shows it. Open the organization, click **Change the details**, and send it to us again.

### "They already have this badge"

The person has a valid credential of this badge, and the badge does not expire, so each person can receive it once. The form links to their credential. If you really need a new one, for example to correct the name:

1. Revoke the existing credential first ([Revoking Credentials](../organizations/revoking-credentials.md)).
2. Then issue the new one — it'll be linked as a renewal of the revoked credential.

If people should earn it again and again, [make a copy](../organizations/creating-a-badge.md#make-a-copy-of-a-badge) of the badge, choose **Expires** under **Validity**, and issue the copy. You cannot add an expiry to a badge that you have already issued. See [Renewal & Re-issuance Strategy](../organizations/planning-renewals.md).

### "The recipient did not get the email"

Open your organization, click **Credentials**, and search for the person. The **Email** column shows what became of the email, and [Email statuses](../organizations/managing-credentials.md#email-statuses) says what to do.

- **Delivered**, but they can't find it: ask them to look in their spam folder. Then [send it again](../organizations/managing-credentials.md#send-an-email-again), or send them the link yourself.
- **Bounced** or **Invalid address**: ask for another address, and [issue the credential to that one](../organizations/issuing-a-credential.md#issue-to-another-address).

The credential is valid either way.

### "Possible from" a later date under "Resend email"

You can send the same email once every 7 days. Until then, click **Copy link** in the same menu and send the link yourself.

### "We cannot email this address" under "Resend email"

An email to this address bounced, or the person marked one as spam. Send them the link yourself, or [issue the credential to another address](../organizations/issuing-a-credential.md#issue-to-another-address).

### "Claiming is not open yet" or "Claiming is closed" when people scan the QR code

The QR code of a badge works only while claiming is open. Open the badge, click **Event QR code**, and click **Open claiming**. The form then appears on their phones by itself, within a minute.

If they see "This QR code does not work any more", the code was replaced. Show them the new one. See [Event QR Code](../organizations/event-claim-qr.md).

### "You already have this badge" at an event

Someone claimed the badge with this email address before, or you issued it to them. The link is in the email from that day. If they can't find it, search for them under **Credentials** and [send the email again](../organizations/managing-credentials.md#send-an-email-again), or copy the link for them.

### "We cannot send email to" a domain

The address has a typing mistake, or its domain cannot get email. If the form asks **Do you mean** another address, click it to use it. Nothing is issued until the address is right.

### "We did not get an answer" when you issue a credential

The connection broke while we issued it, so the credential may be issued already. Check your internet connection, then look in your list of **Credentials** before you try again.

### "You have reached 1,000 recipients this month"

You've reached your monthly recipient quota. Options:

- Wait until the 1st of the next month for the quota to reset.
- [Upgrade to Enterprise](../organizations/billing.md#upgrading), which has 10,000 recipients a month. Professional has the same 1,000 as Free.
- Note that re-issuing to recipients you've already issued to *this month* doesn't count again — only new emails do.

---

## Bulk issuance

### "Bulk issue is part of Professional"

On the Free plan you can issue one credential at a time, or let people [claim at an event](../organizations/event-claim-qr.md). An owner can [change the plan](../organizations/billing.md).

### The page does not take my file

The message below the file says what is wrong:

| Message | What to do |
|---|---|
| **This is an Excel file** | In Excel, choose **Save as**, then **CSV UTF-8**, and upload that file. |
| **We cannot find the column** "name" or "email" | The first line needs the headings `name` and `email`. |
| **We cannot read some letters** | Save the file as **CSV UTF-8**. Otherwise a name would be wrong on the credential. |
| **We cannot read this file from line** a number **on** | Look at the quotation marks on that line. Often one is missing. |
| **There are no people in this file** | Put one person on each line, below the headings. |
| **This file has** more **people** than your plan takes | Split it. One file can have 1,000 people on Professional, and 10,000 on Enterprise. |
| **This file is larger than 5 MB** | Split it, or remove the columns that we do not need. |
| **This file was changed or moved after you chose it** | Choose the file again. |

See [The file](../organizations/bulk-issuance.md#the-file).

### "There is nobody to issue to"

Everyone in the file has the badge already, or needs a correction.

- **They have the badge, and it expires:** tick **Renew these people too** to [renew them](../organizations/bulk-issuance.md#renew-people-who-still-have-a-valid-credential) now.
- **They have the badge, and it never expires:** each person can receive it once. If people should earn it again and again, [make a copy](../organizations/creating-a-badge.md#make-a-copy-of-a-badge) of the badge and choose **Expires** under **Validity**. You cannot add an expiry to a badge that you have already issued.

### "This file needs" more recipients than you have left

Nobody gets a credential until the whole file fits. Choose a file with fewer new people, or wait until the 1st of the next month. People who already got a credential from you this month do not count again.

### "We did not get an answer" in a bulk issue

It may have started already. Check your internet connection and press the button again: the same list never starts twice.

### A bulk issue did not work for some people

Open it under **Earlier bulk issues** and click **Try these again**. The others keep their credentials and do not get a second email. If a bulk issue makes no progress for an hour, the same button appears for everyone who is still waiting.

---

## Verification

### "Credential not found" (404)

- Double-check the URL — credential IDs look like `CRD-ZBUYQMTA` (8 alphanumeric chars after `CRD-`).
- The credential may have been deleted (rare; only happens if the issuing organization was removed entirely).

### "This credential is private" (403)

The issuer made this credential private. Only the recipient and members of the issuing organization can open it, when signed in. To let others see it, ask the issuer to issue it again as a public credential.

### "We could not confirm this credential"

This is rare and indicates the credential's signature doesn't match the issuer's published public key. Causes:

- Tampered credential data (someone modified the JSON after issuance).
- The issuer rotated keys (we don't currently support rotation in the UI).
- A bug — please report it.

### "This credential has no signature"

The credential is in our records but was never signed, so we can't prove who issued it. Ask the issuer to issue it again.

### "We could not check this credential"

Something went wrong on our side, or too many checks came from your network at once. It says nothing about the credential. Wait a minute and click **Try again**.

### Verification page is slow to load

Common causes:

- Cold start after a period of low traffic — try again, it should be fast on subsequent loads.
- Rate limit hit — wait a minute and reload.

---

## Team

### "This person is invited already"

The invitation is in the list under **Invitations** on the **Team** page. After a day you can click **Send again** there. To change the role, click **Cancel invitation** and invite them again. See [Invite someone](../organizations/members-and-roles.md#invite-someone).

### The invitation did not arrive

Ask them to look in their spam folder. They don't need the email: they can sign in with the invited address and accept on their **Dashboard**. If the invitation says **Not delivered**, check the address, cancel the invitation, then invite them again.

### They cannot see the invitation

It is only there for the account with the invited address. If they use another address, cancel the invitation and invite that one.

### "Make someone else an owner before you leave"

You are the only owner who has joined, and an organization needs one. See [Leave an organization](../organizations/members-and-roles.md#leave-an-organization).

---

## Domain verification

### "We cannot see the record yet"

- A new record usually works within a few minutes. With some providers it takes up to 48 hours.
- Compare the **name** with the page. For a website on a subdomain it is [longer](../organizations/domain-verification.md#your-website-is-on-a-subdomain), and your domain must not be in it twice.
- Look at the record with `dig +short TXT _certdirectory.acme.example`, or on [whatsmydns.net](https://www.whatsmydns.net/).

More about each message is in [If the check doesn't find the record](../organizations/domain-verification.md#if-the-check-doesnt-find-the-record).

### "The verified issuer mark is part of Professional"

You are on the Free plan. [Upgrade to Professional](../organizations/billing.md) to verify your domain. A mark that you already have stays when a paid plan ends.

### "You cannot verify the domain"

Only owners can do this. Ask an owner of your organization, or see [Members & Roles](../organizations/members-and-roles.md).

### "The website address of our organization is wrong"

The address is fixed once the organization exists, and domain verification uses it. Create a new organization with the right address.

---

## API

### "401 Unauthorized" on every request

- Check the `Authorization: Bearer <key>` header is set correctly.
- Look at the key on the **API keys** page of your organization. It may be revoked.
- If someone replaced the key, your system must use the new one. The old one stops after 24 hours. See [Replace a key](../api/authentication.md#replace-a-key).
- "Organization is not approved" means that your organization is in review or suspended.

### "403 Forbidden" on every request

Your organization is on the Free plan, where API keys don't work. The same key works again after you [upgrade](../organizations/billing.md#upgrading). See [When your plan ends](../api/authentication.md#when-your-plan-ends).

### "We do not know if we created your key"

Your internet connection stopped before we could show you the key. If there is a new key in the list, revoke it and create another one. We can show a key only once.

### "429 Too Many Requests"

- Check the `X-RateLimit-Reset` header for when the window resets.
- Implement exponential backoff (see [Rate Limits](../api/rate-limits.md)).
- For sustained high throughput, contact us about raising your per-key limit.

### "A credential for this badge has already been issued"

The API answers `400`. The recipient has an active, non-expiring credential of the same badge. Revoke it first, or issue from a different badge. See [Renewing Credentials](../organizations/renewing-credentials.md).

---

## Billing

### "I upgraded but the new features aren't showing"

- Wait a minute. Your organization's overview says **You are on the Professional plan now**, or **Enterprise**, as soon as the plan has changed.
- Refresh the page.
- If you've waited more than a minute, check Stripe — the subscription should be active. If it isn't, the payment might have failed; check email and your card.

### "Invoice / receipt not received"

All invoices come from Stripe. In your organization, open **Settings → Plan and billing**, click **Manage plan**, and find **Invoice history** on Stripe's page. If invoices aren't there, the most recent payment may have failed.

### "Wrong amount charged"

Our prices are in US dollars, without tax. Stripe adds tax where it applies, and can show the price in your own currency. When you change from Professional to Enterprise, [what is left of your last payment is taken off](../organizations/billing.md#from-professional-to-enterprise). If the amount still looks wrong, [contact us](https://credentials.certdirectory.io/contact).

---

## Still stuck?

- Check the [FAQ](faq.md).
- Use **Contact us** in the [main app](https://credentials.certdirectory.io/contact).
- Open an issue on the [docs repo](https://github.com/certdirectory/credentials-docs/issues) for documentation problems.

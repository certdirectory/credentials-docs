# Issuing Credentials

Issue one signed credential to one person. For many people at once, see [Bulk Issuance](bulk-issuance.md) or the [Event QR Code](event-claim-qr.md).

## Before you start

- Your organization is **approved**.
- It has a [signing key](creating-an-organization.md). An owner creates it once.
- It has at least one active [badge](creating-a-badge.md).
- Your role is **Owner**, **Admin** or **Issuer**.

When something is missing, the page says what it is and who can do it.

## Issue a credential

Click **Issue credential** on your dashboard, on the list of credentials, or on the page of a badge. From the page of a badge, the badge is already chosen.

![The form to issue a credential, with a preview and the email that the person gets](../images/issue-form.png)

| Field | What to enter |
|---|---|
| **Badge** | What they earned. Type a part of the name to find a badge. Only active badges are in the list. |
| **Full name** | The name on the credential. |
| **Email** | We send the credential to this address, and they need it to claim it. It is not shown on the credential. The form [checks the address](#recipient-check-states) while you type. |
| **Evidence** (optional) | A link to what they made or passed, such as a project or a result. It must start with `https://` or `http://`. Everyone who sees the credential can open it. |
| **Public credential** | Who can see it. See [Public vs private](#public-vs-private). |

The preview shows the badge, the name and the dates. Below it you see who the email comes from, and its subject.

Check the name before you click **Issue credential**. You cannot change it afterward.

## What the form says about the person { #recipient-check-states }

| The form says | What it means |
|---|---|
| **They do not have this badge yet** | They get a new credential. |
| **This renews their credential** | The old one has expired. The new one replaces it. |
| **They have this badge until** a date | Their credential is still valid. If you issue it again, the new one replaces it, and the old one is no longer valid. |
| **They get a new credential** | You revoked the old one. It stays revoked, and links to the new one. |
| **They already have this badge** | The badge does not expire, so each person can receive it once. You cannot issue it again, unless you [revoke](revoking-credentials.md) the old one first. |
| **We cannot send email to** a domain | The address has a typing mistake, or its domain cannot get email. If the form asks **Do you mean** another address, click it to use it. |
| **We cannot email this address** | An earlier email bounced or was marked as spam. Use another address, or issue the credential and send the link yourself. |
| **We could not check if this person has the badge** | The check did not work. Read what the message says before you issue it. |

[Renewing Credentials](renewing-credentials.md) explains what happens to the old credential.

## After you issue it

![The page after a credential is issued](../images/issue-done.png)

- **Copy link** copies the address of the credential.
- **View credential** opens its [verification page](../verification/verifying-a-credential.md).
- **Issue another** keeps the badge and the choice between public and private, so you only enter the next person.

The person gets an email with a **View your credential** button. Your [list of credentials](managing-credentials.md#email-statuses) shows whether it arrived.

If the page says **we did not send an email**, copy the link and send it yourself. This happens when emails are turned off for your organization, or when we cannot email this address. To turn emails off, for example because you want to send the links yourself, [contact us](https://credentials.certdirectory.io/contact).

If the page says **We did not get an answer**, the credential may be issued already. Check your internet connection, and look in your list of credentials before you try again.

## Issue to another address

The email did not arrive because the address was wrong or does not work? Owners and admins can issue the credential to another address.

1. Open **Credentials** and find the person.
2. Click the three dots at the end of the row, then **Issue to another address**.

    ![The menu of a credential whose email bounced](../images/credentials-menu-bounced.png)

3. The badge, the name and the evidence link are filled in. Enter the new address.
4. Click **Issue credential**.

The old credential is revoked as soon as the new one is issued. The new address counts as one more recipient this month.

You see this choice only when the email was not delivered, and while the credential is valid and not claimed. When the address is right and the email **Failed**, [send it again](managing-credentials.md#send-an-email-again) instead.

## Public vs private

**Public credential** is on when you open the form.

- **Public:** anyone with the link can open the credential and check it. It can be on the person's public profile, and they can share it.
- **Private:** only this person and the members of your organization can open it, after they sign in. It is not on the public profile, and the badge image, the JSON file and the embed code are not available.

You cannot change this later. To change it, revoke the credential and issue a new one.

## API alternative

To automate issuance, use the v1 API:

```
POST https://credentials.certdirectory.io/api/v1/credentials
Authorization: Bearer crd_live_...
Content-Type: application/json

{
  "badgeId": "BADGE_UUID",
  "recipient": {
    "name": "Jane Doe",
    "email": "jane@example.com"
  }
}
```

See the [Credentials API](../api/credentials.md).

## Quota

Free and Professional have 1,000 recipients a month, and Enterprise has 10,000. Each unique **recipient email per organization per calendar month** counts as one. Re-issuing or revoking + re-issuing for the same email in the same month does **not** consume an additional slot. The counter resets at the start of each month.

When you are close to the limit, the form says how many more people can get a credential this month.

## Next

- [Bulk Issuance](bulk-issuance.md)
- [Event QR Code](event-claim-qr.md): people at your event claim the badge themselves.
- [Managing Credentials](managing-credentials.md)
- [Renewing Credentials](renewing-credentials.md)
- [Revoking Credentials](revoking-credentials.md)

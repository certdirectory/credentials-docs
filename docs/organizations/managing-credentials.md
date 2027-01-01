# Managing Credentials

**Credentials** in the menu of your organization lists everything you have issued, the newest first. Everyone in your organization can open it. What you can do there depends on your [role](members-and-roles.md).

![The list of credentials of an organization](../images/credentials-list.png)

## Find a credential

| Filter | What it finds |
|---|---|
| **Search** | A part of a name, an email address or a credential ID. |
| **Badge** | The credentials of one badge. |
| **Status** | One [status](#credential-statuses). **Not claimed** finds the valid credentials that nobody has claimed yet. |
| **Email** | What became of the email: **To review**, **Delivered**, **On the way**, **Not delivered** or **Turned off**. See [Email statuses](#email-statuses). |

You can use several filters together. They are in the address of the page, so you can bookmark it or send it to a colleague. The search is not in the address, because it can be someone's email address.

The list shows only a part of each email address. To see all of it, open the menu at the end of the row and click **Show email address**.

### People who claimed at an event

Open the badge, click **Event QR code**, and click **View people** beside a session. The list then shows only the people who claimed in that session, and says so at the top. You can use the filters together with it, for example **Email** to see which emails did not arrive. **Show all credentials** brings you back to the whole list.

Their credentials can say **Not claimed**. It means that the person has not signed in yet to add the credential to an account. The credential is valid all the same.

### People from one bulk issue

Click **Bulk issue**, open one under **Earlier bulk issues**, and click **View these credentials**. The list then shows only the people from that [file](bulk-issuance.md#the-result).

## Credential statuses

| Status | What it means |
|---|---|
| **Valid** | The credential counts, whether it was claimed or not. **Renewal** below it means that it renewed an earlier one. |
| **Expired** | Its expiry date has passed. You can [renew it](renewing-credentials.md). |
| **Replaced** | The person has a newer one. **Open the newer one** takes you there. |
| **Revoked** | You [withdrew it](revoking-credentials.md). Your reason is below it. |

## The menu of a credential

Click the three dots at the end of a row.

![The menu of a credential](../images/credentials-menu.png)

| Choice | What it does | Who can do it |
|---|---|---|
| **Open credential** | Opens its [verification page](../verification/verifying-a-credential.md). | Everyone |
| **Copy link** | Copies the address of that page, so you can send it yourself. | Everyone |
| **Copy credential ID** | Copies the ID, such as `CRD-ZBUYQMTA`. | Everyone |
| **Show email address** | Shows the whole address in the list. | Everyone |
| **Resend email** | [Sends the email again](#send-an-email-again). | Owners, admins and issuers |
| **Issue to another address** | [Issues it again](issuing-a-credential.md#issue-to-another-address) when the email did not arrive, and revokes the old one. | Owners and admins |
| **Revoke credential** | [Withdraws the credential](revoking-credentials.md). | Owners and admins |

## Email statuses

| Status | What it means | What you can do |
|---|---|---|
| **Delivered** | The recipient's mail server accepted the email, or we heard nothing back within 3 days. | Nothing. If the person can't find it, ask them to look in their spam folder. |
| **Sent** | Their server has not answered yet. | Wait. |
| **Queued** | The email is waiting to go out. | Wait. |
| **Bounced** | The address does not work. | Ask for another address, then [issue the credential to that one](issuing-a-credential.md#issue-to-another-address). |
| **Marked as spam** | We will not email this address again. | Send them the link to the credential yourself. |
| **Blocked address** | An earlier email to this address did not work. | Ask for another address, then [issue the credential to that one](issuing-a-credential.md#issue-to-another-address). |
| **Invalid address** | A typing mistake, or a domain that cannot get email. | [Issue the credential to the right address](issuing-a-credential.md#issue-to-another-address). |
| **Failed** | The email did not get through, for example because the mailbox was full. | [Send it again](#send-an-email-again). |
| **Turned off** | Emails were turned off when you issued it. | Send them the link yourself. |

The credential is valid in every case, whether the email arrived or not.

If too many of your emails bounce or are marked as spam, we pause your credential emails. Every owner gets an email about it, and your organization's pages say so. You can still issue credentials, but people don't get an email about them.

To turn emails on again:

1. Click **See which emails did not arrive** in our email, or choose **Not delivered** under **Email** in your list of credentials.
2. Check your list of people for wrong addresses, and for people who did not expect a badge.
3. Reply to our email, or [contact us](https://credentials.certdirectory.io/contact).

People who got a credential during the pause show as **Turned off**. Send them the link yourself.

## Emails that were not delivered

A red number beside **Credentials** in the menu shows how many people may not know about their credential. They are the credentials of the last 30 days that are valid, not claimed yet, and whose email did not arrive.

To see them, click the link in the notice at the top of the list, or choose **To review** under **Email**. The [overview](overview-and-settings.md#overview) lists them under **Action required**.

For each one, ask the person for another address and [issue the credential to it](issuing-a-credential.md#issue-to-another-address), or click **Copy link** and send them the link yourself. A credential drops off when the person claims it, or when it is no longer valid.

## Send an email again

Open the menu of the credential and click **Resend email**.

- You can do this once every 7 days. The menu shows from when it is possible. If the email **Failed**, you can send it again straight away.
- We cannot send another email to an address that bounced, is blocked, or marked your email as spam. Send the link yourself, or [issue the credential to another address](issuing-a-credential.md#issue-to-another-address).
- You cannot resend the email of a credential that was revoked or replaced.
- You cannot resend emails while your organization is [suspended](creating-an-organization.md#approval-flow).

## Next

- [Renewing Credentials](renewing-credentials.md)
- [Revoking Credentials](revoking-credentials.md)
- [Overview & Settings](overview-and-settings.md)

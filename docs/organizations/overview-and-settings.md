# Overview & Settings

Click **Open** beside your organization on the dashboard. Its pages have a menu at the side. On a smaller screen the menu is behind the button at the top right.

What you see depends on your [role](members-and-roles.md): everyone sees **Team**, and only owners see **API keys**. **Credentials** and [**Analytics**](analytics.md) show up once your organization is approved.

If you belong to more than one organization, click its name at the top of the menu to change to another one.

## Overview

![The overview of an organization](../images/organization-overview.png)

The first page shows how this month is going:

| Number | What it means |
|---|---|
| **Recipients** | How many different people you issued to this month, and your plan's limit. |
| **Credentials issued** | This month, compared with last month. |
| **Claimed** | How many of this month's credentials the recipients have claimed. |
| **Emails not delivered** | How many of this month's credential emails did not arrive, and why. |

Below the numbers:

- **Action required** lists what needs you: a payment that failed, credential emails from the last 30 days that were not delivered, or a [contact email](#contact-email) that you have not added yet. Click **Review** to see [the credentials whose emails did not arrive](managing-credentials.md#emails-that-were-not-delivered). A red number beside **Credentials** in the menu shows how many there are.
- **Next steps** leads a new organization to its first badge and its first credential. If your organization has no logo yet, it also asks owners and admins to add one.
- **Credentials issued each month** goes back twelve months, or six on a phone. [Analytics](analytics.md) has the numbers for each month, and the earlier years.
- **Recent credentials** shows the last five, with the [status of each email](managing-credentials.md#email-statuses). **View all** opens the [whole list](managing-credentials.md).

## Settings

![The profile, the contact email, the domain, the plan and the signing key in the settings](../images/organization-settings.png)

| Part | What is there | Who can change it |
|---|---|---|
| **Organisation profile** | Logo, name, website and description. They are on your public page. | Owners and admins |
| **Credential emails** | The [contact email](#contact-email): where replies to your credential emails go. | Owners and admins |
| **Domain verification** | Whether your domain is [verified](domain-verification.md). | Owners |
| **Plan and billing** | Your plan, this month's recipients, and when the plan renews or ends. See [Billing & Plans](billing.md). | Owners |
| **Credential signing** | Your [signing key](creating-an-organization.md#your-signing-key). We make it when we approve your organization. | – |
| **Details** | Your role, the date the organization was created, and its ID for the [API](../api/overview.md). | – |

**View public page** at the top opens the page that everyone can see.

### Logo and description

You can change these at any time. The logo can be a PNG, JPEG or WebP picture of up to 5 MB. A square one looks best.

You can replace the logo, but not remove it. New organizations choose one when they are created. An older organization without a logo works as before, and we show the first letter of its name until you add one.

### Contact email

People can reply to the email that tells them about their credential. Add a contact email, and their replies go to you. Until then, they go to CertDirectory.

You can add one as soon as your organization is approved:

1. Under **Credential emails**, type the address and click **Save**. We send a link to it.
2. Open the link in that email within 24 hours, and click **Confirm this address**. Anyone who reads that mailbox can do this, and they need no account.

The address of your own account needs no link. It works at once.

To use another address later, click **Change**. Replies go to the old address until someone confirms the new one. To have no contact email, click **Change** and then **Remove**.

| If Settings says | What to do |
|---|---|
| **Not confirmed yet** | Open the link in our email, or click **Send link again**. We send at most 3 links a day to the same address. |
| **The link is too old** | Click **Send link again**. A link works for 24 hours. It also stops working when the person who asked for it leaves your team, or is no longer an owner or admin. |
| **Not delivered** | Our email to this address did not arrive. Click **Change** and use another one. |

**Who sees it:** your team, and the people who reply to your emails. It is not on your public page, in your credentials or in the API.

**When someone leaves your team:** if the contact email is the address of their own account, we remove it. Replies then go to CertDirectory until you add another one.

### Name and website

We approve your organization by its name and its website, so **neither can be changed after the approval**, or while we review it. [Contact us](https://credentials.certdirectory.io/contact) if one of them is wrong.

If we did not approve your organization, you can change the name before you send it to us again. The website address always stays the same. See [Approval flow](creating-an-organization.md#approval-flow).

## Next

- [Creating a Badge](creating-a-badge.md)
- [Issuing Credentials](issuing-a-credential.md)
- [Analytics](analytics.md)
- [Billing & Plans](billing.md)

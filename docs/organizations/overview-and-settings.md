# Overview & Settings

Click **Open** beside your organization on the dashboard. Its pages have a menu at the side. On a smaller screen the menu is behind the button at the top right.

What you see depends on your [role](members-and-roles.md): only owners and admins see **Team**, and only owners see **API keys**. **Credentials** and **Analytics** show up once your organization is approved.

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

- **Action required** lists what needs you: a payment that failed, or credential emails from the last 30 days that were not delivered. A credential drops off the list when its recipient claims it, or when it is no longer valid.
- **Next steps** leads a new organization to its first credential: the signing key, the first badge and the logo.
- **Credentials issued each month** goes back twelve months, or six on a phone.
- **Recent credentials** shows the last five, with the status of each email.

### Email statuses

| Status | What it means | What you can do |
|---|---|---|
| **Delivered** | The recipient's mail server accepted the email. | Nothing. |
| **Sent** | Their server has not answered yet. | Wait. |
| **Queued** | The email is waiting to go out. | Wait. |
| **Bounced** | The address does not work. | Ask for another address, then issue the credential to that one. |
| **Marked as spam** | We will not email this person again. | Send them the link to the credential yourself. |
| **Blocked address** | An earlier email to this address did not work. | Ask for another address. |
| **Invalid address** | A typing mistake, or a domain that cannot get email. | Issue the credential to the right address. |
| **Failed** | Something went wrong on our side. | [Send the email again](issuing-a-credential.md#email-notifications). |
| **Turned off** | Emails were turned off when you issued it. | Send them the link yourself. |

The credential is valid in every case, whether the email arrived or not.

If too many of your emails bounce or are marked as spam, we pause your credential emails, and the overview says so. You can still issue credentials. [Contact us](https://credentials.certdirectory.io/contact) to turn emails on again.

## Settings

![The plan, the domain and the signing key in the settings](../images/organization-settings.png)

| Part | What is there | Who can change it |
|---|---|---|
| **Organisation profile** | Logo, name, website and description. They are on your public page. | Owners and admins |
| **Domain verification** | Whether your domain is [verified](domain-verification.md). | Owners |
| **Plan and billing** | Your plan, this month's recipients, and when the plan renews or ends. See [Billing & Plans](billing.md). | Owners |
| **Credential signing** | Your [signing key](creating-an-organization.md#create-your-signing-key). | Owners |
| **Details** | Your role, the date the organization was created, and its ID for the [API](../api/overview.md). | – |

**View public page** at the top opens the page that everyone can see.

### Logo and description

You can change these at any time. The logo can be a PNG, JPEG or WebP picture of up to 5 MB. A square one looks best. Without a logo we show the first letter of your name.

### Name and website

We approve your organization by its name and its website, so **neither can be changed after the approval**, or while we review it. [Contact us](https://credentials.certdirectory.io/contact) if one of them is wrong.

If we did not approve your organization, you can change the name before you send it to us again. The website address always stays the same. See [Approval flow](creating-an-organization.md#approval-flow).

## Next

- [Creating a Badge](creating-a-badge.md)
- [Issuing Credentials](issuing-a-credential.md)
- [Billing & Plans](billing.md)

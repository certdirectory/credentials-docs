# Creating an Organization

Organizations are the **issuers** in CertDirectory. Every credential is signed by an organization — never by an individual user — so before you can issue, you need to create one.

## Prerequisites

- A signed-in account with a **verified email address**. Email verification is required before you can create an organization.

## Create the organization

1. From your dashboard, click **Create organisation** (or go to `/organizations/new`).
2. Fill in:
    - **Name** — your organization's display name. Shown on credentials, the public profile, and emails. Check it carefully: **you cannot change it after we approve it**.
    - **Slug** — auto-generated from the name; appears in your public URL `/o/{slug}`. Edit if needed.
    - **Website** — your organization's primary website. Check it carefully: **you cannot change it later**. Domain verification uses the same address.
    - **Description** — a short blurb shown on your public profile.
3. Click **Create**.

You'll be taken to your organization's [overview](overview-and-settings.md) (`/organizations/{id}`).

## Approval flow

New organizations start with status **`pending_review`**. While in this state you can:

- Create badge templates.
- Add your logo.
- Invite team members.
- Configure billing & domain verification.

You **cannot** issue credentials until you're **approved**. Approval is typically completed within one business day; you'll get an email when the status changes.

If your organization is **rejected** (e.g. because the website doesn't load or the description is unclear), you'll get an email with the reason. Your dashboard shows it too. Open your organization, click **Change the details**, and then **Save and send for review**. You can change the name and the description, or save them as they are if you repaired your website.

You cannot change the website address. If it is wrong, create a new organization with the right one.

If your organization is **suspended** later (for policy violations), issuance is paused but existing credentials remain verifiable. Your dashboard shows the reason and a link to contact us.

## Your organization on the dashboard

The dashboard lists every organization that you belong to under **Your organisations**.

![The organizations of someone who issues credentials](../images/dashboard.png)

| Column | What it shows |
|---|---|
| **Your role** | What you may do there. See [Members & Roles](members-and-roles.md). |
| **Plan** | Free, Professional or Enterprise. |
| **Recipients this month** | How many people you issued to this month, and your plan's limit. The bar turns amber at 80 % and red at the limit. |
| **Status** | **In review**, **Approved**, **Rejected** or **Suspended**. |

- **Issue credential** goes straight to the form. You see it when the organization is approved and your role is Owner, Admin or Issuer.
- **Open** goes to the organization's own pages. See [Overview & Settings](overview-and-settings.md).

## Your signing key

Every credential is signed with your organization's Ed25519 key, so anyone can check that it is real. **We make this key when we approve your organization.** You do not need to do anything.

**Settings → Credential signing** then says **Active**, and shows the public key under **Technical details**. The public key is also published at:

```
https://credentials.certdirectory.io/issuers/{slug}/did.json
```

The private key stays on our servers. No page and no API shows it.

The key is never replaced, so the credentials you issued can always be verified.

!!! info "Approved before 31 December 2026"
    If we approved your organization earlier and it has no key yet, you can issue as usual. We make the key with your first credential.

## Public profile

Your organization automatically gets:

| URL | What it serves |
|---|---|
| `/o/{slug}` | Your public page: who you are, your totals, and your badges with how long each one is valid. |
| `/issuers/{slug}` | OB3 issuer profile (JSON-LD). |
| `/issuers/{slug}/did.json` | DID document with your public key. |
| `/issuers/{slug}/achievements` | Public catalogue of your badges (JSON-LD). |

Make the page your own with a **logo** and a clear **description**. You can change both at any time in [Settings](overview-and-settings.md#logo-and-description).

## Subscription tier

Every new organization starts on the **Free** plan. You can upgrade when we have approved your organization. See [Billing & Plans](billing.md).

Each organization is billed independently. A user can own multiple organizations on different tiers.

## Next

- [Overview & Settings](overview-and-settings.md)
- [Domain Verification](domain-verification.md)
- [Creating a Badge](creating-a-badge.md)
- [Members & Roles](members-and-roles.md)
- [Issuing Credentials](issuing-a-credential.md)

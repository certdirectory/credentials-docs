# Creating a Badge

A **badge** (a.k.a. an *Achievement* in Open Badges 3.0 terms) is a reusable template that defines *what* you award. Once created, you can issue many credentials from the same badge.

## Prerequisites

- You're an **owner**, **admin** or **issuer** of the organization. You can create badges while we still review your organization.
- Your plan allows another badge template (Free: 1,000; Professional and Enterprise: unlimited).

## Create a badge

1. Open your organization, click **Badges** in the menu, and then **Create badge**.
2. Fill in the form:

    | Field | Notes |
    |---|---|
    | **Image** | Required. PNG, JPEG, WebP, or SVG. Max 5 MB. Square images work best (recommended 512×512). |
    | **Name** | The credential title. Appears in emails, on the verification page, and on LinkedIn. |
    | **Slug** | Auto-generated from the name. Forms part of the public badge URL `/o/{org-slug}/badges/{badge-slug}`. |
    | **Description** | What this badge represents. Markdown is *not* rendered — keep to plain text. |
    | **Criteria** | What a recipient did to earn it. Shown on the public verification page. |
    | **External URL** *(optional)* | A link to your own page about this badge. |
    | **Expires in days** *(optional)* | If set, every credential issued from this badge will expire that many days after issuance (e.g. `730` for a two-year cert). Leave blank for non-expiring credentials. |
    | **Skills** | Tags representing the skills the badge covers (e.g. `kubernetes`, `cloud-native`). Shown on the verification page and the public profile. |

3. Click **Create badge**.

## Where badges show up publicly

An active badge has these public URLs:

| URL | Purpose |
|---|---|
| `/o/{org-slug}/badges/{badge-slug}` | Marketing-style badge page with description, criteria, skills, and stats. |
| `/achievements/{org-slug}/{badge-slug}` | Open Badges 3.0 JSON-LD definition (machine-readable). |

The badge image is uploaded to Google Cloud Storage and served from a stable URL.

## Find a badge

**Badges** in the menu of your organization lists your badges, the newest first. Everyone in your organization can open it.

![The list of badges of an organization](../images/badges-list.png)

Each card shows how long a credential from this badge is valid, how many you have issued, and whether the badge is active. Click a card to open the badge.

| Filter | What it finds |
|---|---|
| **Search** | A word in the name or the description of a badge. |
| **Status** | **Active** shows the badges you can issue. Choose **Inactive** or **All** to see the others. |

## The page of a badge

Click a badge in the list to open its page.

![The page of a badge, with its buttons, details and newest credentials](../images/badge-detail.png)

| Part | What it is for |
|---|---|
| **Issue credential**, **Bulk issue**, **Event QR code** | Issue this badge to [one person](issuing-a-credential.md), to [many people](bulk-issuance.md), or [at an event](event-claim-qr.md). |
| **Edit**, **Deactivate** | Change the badge, or stop using it. Only owners and admins see these buttons. |
| **Details** | How long a credential is valid, how many you have issued, the link to the public page, and the badge ID. |
| **Recent credentials** | The five newest credentials from this badge. **View all** opens the [list of credentials](managing-credentials.md) with only this badge. |

Owners, admins and issuers see the three buttons to issue when the badge is active, your organization is approved, and it has a [signing key](creating-an-organization.md#create-your-signing-key). If something is missing, the page says what to do first.

### Find the badge ID

The [API](../api/credentials.md) needs the ID of the badge. On the page of the badge, go to **Details** and click **Copy** next to **Badge ID**.

## Edit a badge

Owners and admins can edit a badge. Open the badge and click **Edit**.

- **Before you issue the first credential** you can change everything except the name and the slug.
- **After that** you can only change the external URL. The rest is part of the credentials that people already hold. See [Changing your mind later](planning-renewals.md#changing-your-mind-later).

If a new badge has no description or criteria, its page reminds you to add them before you issue it.

## Deactivate a badge

Badges cannot be deleted on the website. If you no longer need one, deactivate it: open the badge, click **Deactivate** and confirm. Owners and admins can do this.

- Nobody can issue the badge any more, and nobody can claim it with its [event QR code](event-claim-qr.md).
- The badge disappears from your public page, and its own public page is no longer there.
- The credentials that people already have stay valid.

To use the badge again, choose **Inactive** under **Status**, open the badge and click **Reactivate**. It is active again at once.

## Plan limits

| Tier | Max badge templates per organization |
|---|---|
| **Free** | 1,000 |
| **Professional** | Unlimited |
| **Enterprise** | Unlimited |

Inactive badges count too. If you reach the limit, the form says so when you create another one.

## Tips

- **Use a recognizable image** — the badge image is what recipients share to LinkedIn and Twitter. Make it on-brand.
- **Set `expiresInDays` thoughtfully** — recipients can renew expired credentials, but a credential that never expires can also never need renewal. Pick what fits your program.
- **Add specific skills** — recruiters and ATS systems pick up the skills tags from the OB3 JSON. Be precise.

## Next

- [Issuing Credentials](issuing-a-credential.md)
- [Bulk Issuance](bulk-issuance.md)
- [Event Claim QR](event-claim-qr.md) — attendee self-claim at live events.

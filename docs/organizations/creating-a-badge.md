# Creating a Badge

A **badge** (a.k.a. an *Achievement* in Open Badges 3.0 terms) is a reusable template that defines *what* you award. Once created, you can issue many credentials from the same badge.

## Prerequisites

- You're an **owner**, **admin** or **issuer** of the organization. You can create badges while we still review your organization.
- Your plan allows another badge template (Free: 1,000; Professional and Enterprise: unlimited).

## Create a badge

1. Open your organization, click **Badges** in the menu, and then **Create badge**.
2. Fill in the form. **Preview** shows how the badge looks on a credential.
3. Click **Create badge**. If something is missing, the form says what it needs. If not, the page of the new badge opens, with the buttons to issue it.

![The form to create a badge, with a preview of the badge](../images/badge-form.png)

| Field | What to enter |
|---|---|
| **Name** | The title of the credential. People see it in emails, on the verification page and on LinkedIn. You cannot change it later. |
| **Image** | A PNG, JPEG or WebP image, up to 5 MB. Use a square one of at least 400 by 400 pixels. |
| **Description** | What the badge stands for. Plain text, up to 2,000 characters. Search engines and previews of shared links show the start of it, so begin with what matters most. |
| **Earning criteria** | What someone did to earn it. Plain text, up to 5,000 characters. |
| **Skills** *(optional)* | Up to 20 skills, such as `Kubernetes`. Type one and click **Add**, or press Enter. |
| **Validity** | **Does not expire**, or **Expires** a number of years or days after the credential is issued. This also decides whether someone can receive the badge again: see [Planning for Renewal & Re-issuance](planning-renewals.md). |
| **Page address** | The last part of the address of the badge's public page. We make it from the name, and you can write your own with small letters, numbers and hyphens. You cannot change it later. |
| **More information** *(optional)* | A link to your own page about this badge. People see it on the public page of the badge and on the verification page. |

!!! warning "Check it before you issue it"
    After the first credential, only the link under **More information** can change. See [Edit a badge](#edit-a-badge).

## Where badges show up publicly

An active badge has these public URLs:

| URL | Purpose |
|---|---|
| `/o/{org-slug}/badges/{badge-slug}` | The public page of the badge, with its description, criteria, skills and validity. `{badge-slug}` is what you entered as **Page address**. |
| `/achievements/{org-slug}/{badge-slug}` | Open Badges 3.0 JSON-LD definition (machine-readable). |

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

Owners, admins and issuers see the three buttons to issue when the badge is active and your organization is approved. If something is missing, the page says what to do first.

### Find the badge ID

The [API](../api/credentials.md) needs the ID of the badge. On the page of the badge, go to **Details** and click **Copy** next to **Badge ID**.

## Edit a badge

Owners and admins can edit a badge. Open the badge and click **Edit**.

- **Before the first credential** you can change everything, including the validity, except the name and the page address.
- **After the first credential** you can only change the link under **More information**. The page shows what is locked. To change something else, [make a copy](#make-a-copy-of-a-badge). See also [Changing your mind later](planning-renewals.md#changing-your-mind-later).

![The edit page of a badge that people already have: the link can change, the rest is locked](../images/badge-edit.png)

If someone issues the badge while you are changing it, you can no longer save your changes. **Make a copy** then starts with what you wrote.

Some older badges have no description or criteria. Their page reminds you to add them before you issue the badge.

## Make a copy of a badge

A copy saves time when you need almost the same badge again: for the next event, or because the old one is locked. Owners and admins can make one.

1. Open the badge, click **Edit** and then **Make a copy**. If nobody has the badge yet, the link **make a copy** is below **Page address**.
2. The form opens with everything filled in, and a new page address. Change what you need.
3. Click **Create badge**.

The old badge stays as it is. If you no longer need it, [deactivate it](#deactivate-a-badge).

If the old badge has an SVG image, choose a new image for the copy. New badges have a PNG, JPEG or WebP image, because many email programs do not show SVG images.

## Deactivate a badge

Badges cannot be deleted on the website. If you no longer need one, deactivate it: open the badge, click **Deactivate** and confirm. Owners and admins can do this.

- Nobody can issue the badge any more, and nobody can claim it with its [event QR code](event-claim-qr.md). **See the event sessions** on the page of the badge still shows who claimed it.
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
- **Choose the validity with care** — a badge that expires can be issued to the same person again, and a badge that does not expire cannot. See [Planning for Renewal & Re-issuance](planning-renewals.md).
- **Add specific skills** — recruiters and ATS systems pick up the skills tags from the OB3 JSON. Be precise.

## Next

- [Issuing Credentials](issuing-a-credential.md)
- [Bulk Issuance](bulk-issuance.md)
- [Event QR Code](event-claim-qr.md): people at your event claim the badge themselves.

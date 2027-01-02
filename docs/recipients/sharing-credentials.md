# Sharing Your Credentials

Every credential has its own public page, `https://credentials.certdirectory.io/verify/{credential-id}`, where anyone can check that it is real. You can share it in several ways.

Open the page while you are signed in. For a credential you have claimed, a bar at the top says **This is your credential**. Only you see it.

![The bar that the holder sees on the verification page](../images/verify-page-share.png)

The bar isn't shown for a credential that was revoked or replaced by a newer one.

## LinkedIn

### Add it to your profile

**Add to LinkedIn profile** opens LinkedIn's form for licenses and certifications, already filled in with:

- The credential's **name** and **issuing organization**.
- The **issue date** and the **expiration date**, if there is one.
- The **credential URL** and **credential ID**.

Save it, and your LinkedIn profile links back to the verification page.

### Share it as a post

**Share on LinkedIn** opens a new post with the link to the page.

## X

**Share on X** opens a new post with a short text and the link.

## What people see in a preview

LinkedIn, Slack and many other sites and apps show a preview of a link, with a picture. For your credential, the picture has the badge, your name and the issuer.

![The picture for the link of a credential: the badge, the name of the person and the issuer](../images/share-picture.png)

- If the credential is **expired** or **replaced** by a newer one, the picture and the text say so.
- If it is **revoked**, the text says so, and the picture has no badge and no names.
- For a **private** credential, the preview only says that it is private.

Badges, issuers and public profiles have their own pictures too. The picture of a profile shows up to five credentials that are still valid.

The site or app decides how the preview looks, and it can show an older one for a while. Names in some alphabets, such as Chinese, Arabic or Sinhala, are not in the picture yet. They are in the text of the preview.

## Embed it on your website

**Embed** gives you code to copy:

| Kind | Use it for |
|---|---|
| **Image** | The badge image, linked to the page. Works almost anywhere. |
| **Badge card** | A small card with the badge, the issuer and the date. |
| **Markdown** | GitHub READMEs and other places that use Markdown. |
| **JSON-LD** | Structured data for search engines. It goes in the head of your page. |

!!! warning "Widget"
    The **Widget** code doesn't load on other websites at the moment. Use **Image** or **Badge card** until it is fixed.

The embed code is only available for public credentials.

## Copy and download

These are on every credential's page, for everyone who can see it.

### Link

**Copy link** copies the address of the page. Paste it anywhere: an email signature, a resume, a portfolio or a message.

### Badge image

**Download badge** saves the badge as a PNG with the signed credential inside it. It looks like a normal image, and other Open Badges 3.0 tools can read and check it. You can also upload it on the [lookup page](../verification/verifying-a-credential.md#2-look-it-up).

### JSON file

**Download JSON** saves the signed Open Badges 3.0 credential, to import into another wallet or to keep.

### QR code

**Show QR code** is there when the issuing organization is on the [Professional or Enterprise plan](../organizations/billing.md). Scan it from the screen, or download it for printed certificates and conference badges. See [QR Codes](../verification/qr-codes.md).

## Public profile

Your public profile at `/u/{page-address}` shows all the credentials you've claimed, except private ones. **Copy profile link** on that page copies its address, and **Edit profile** lets you change it. Search engines can find it too. See [Public Profile](public-profile.md#search-engines).

## What about private credentials?

If the issuer made your credential **private**, only you and members of the issuing organization can open its page. People you share the link with see "This credential is private", and the badge image, the JSON file and the embed code are not available.

# Public Profile

Everyone with an account has a public profile at `https://credentials.certdirectory.io/u/{page-address}`: one page with all the credentials you have claimed. Anyone with the link can open it, without an account.

![Your own public profile, with the bar that only you can see](../images/public-profile.png)

To find yours, sign in and choose **Your profile** in the menu under your initials, or **View public profile** on your dashboard. **Copy profile link** copies its address.

## What it shows

- Your **name**, your **photo** (or your initials) and the month you joined.
- A link to your **LinkedIn profile** or your **website**, if you added one.
- How many **credentials** you have, and how many of them are **current**.
- **Credentials** issued through CertDirectory, the newest first. Click one to open its [verification page](../verification/verifying-a-credential.md).
- Credentials **from other platforms** that you imported.

Each credential says what state it is in:

| State | What it means |
|---|---|
| **Valid** | You can rely on it. |
| **Expired** | It was genuine, but it is out of date. |
| **Replaced** | The issuer renewed it, so there is a newer one. |
| **Revoked** | The issuer withdrew it. |
| **Imported** | You added it from another platform. We do not check it. |

## Which credentials show

A credential shows on your profile when both are true:

1. You have **claimed** it.
2. The issuer made it **public**.

When a credential is waiting for you, your profile tells you so. Only you see that message. Choose **Open dashboard** and claim it there. See [Claiming a Credential](claiming-a-credential.md).

A **renewed** credential has to be claimed again. Until you do, your profile only shows the old one, marked **Replaced**.

**Private** credentials never show on your profile, but you can always find them on your **dashboard**.

!!! note "Public or private is the issuer's choice"
    The issuer decides this when they issue the credential, and it cannot be changed afterwards.

## Search engines

Search engines such as Google can show your profile and the pages of your credentials in their results. They decide themselves if and when they do.

These stay out of search engines:

- **Private** and **revoked** credentials.
- Credentials that you have **not claimed** yet.
- A profile with no credentials on it.

## Edit your profile

Choose **Edit profile** in the menu under your initials, or in the bar on your profile.

![The page to edit your profile](../images/edit-profile.png)

| Field | What it is for |
|---|---|
| **Photo** | PNG, JPEG or WebP, up to 5 MB. We cut it to a square, around the middle. It is saved as soon as you choose it. Without a photo, your profile shows your initials. |
| **First name** and **last name** | The title of your profile, and the name on your credentials. When you change it, the pages of the credentials you already have show the new name too. The last name is optional. |
| **Page address** | The last part of your profile's address. We make one from your name when you create your account. It has at least 3 lowercase letters, numbers or hyphens, and a hyphen cannot be the first or the last. |
| **LinkedIn or website** | Optional. The full address, such as `https://linkedin.com/in/your-name`. |
| **Email** | The address you sign in with. It does not show on your profile, and you cannot change it here. |

Click **Save changes** when you are done. **Cancel** takes back what you have not saved yet.

!!! warning "Before you change your page address"
    Links to your old address stop working as soon as you save, and someone else can take that address. Change it where you shared it, such as on LinkedIn or in your CertDirectory profile.

## Import credentials from other platforms

You can show a badge from another platform on your profile. It has to be an Open Badges 3.0 credential, so look for that name where you download the badge.

1. Choose **Import credential** on your profile or your dashboard.
2. Choose the PNG or JSON file that the other platform gave you, up to 5 MB, or drop it anywhere on the page. If you only have the text, choose **Paste the JSON text instead**.
3. Look at what is in the file. Nothing is on your profile yet.
4. Click **Add to profile**.

![The page shows what is in a badge file before you add it](../images/import-credential.png)

Imported credentials show under **From other platforms**. Your profile says that we do not check them, because we do not check their signature. When the credential contains a web address, its card links there.

A file can hold up to 100 credentials. The page then lists them, and says for each one if it will be added.

!!! tip "Use the PNG file if you have both"
    We keep a copy of the picture from a PNG file. A JSON file often has only a link to the picture, and our pages don't load pictures from most other websites. The credential then shows a plain icon.

    A badge that you imported earlier can have a plain icon too. Remove it, and import the PNG file.

### If you can't import a file

| What the page says | What to do |
|---|---|
| **There is no credential in this image** | It is only a picture, such as a screenshot. Download the badge again from the other platform. |
| **This is an older kind of badge** | It uses Open Badges 2.0 or older. Ask the issuer if they can give you an Open Badges 3.0 badge. |
| **This credential is not complete** | The file doesn't have a name, an issuer or a date that we can read. Ask the issuer for a new file. |
| **We cannot read this file** | A part may be missing. Download it again. |
| **This credential is from CertDirectory** | You don't need to import it. [Claim it](claiming-a-credential.md), and it shows on your profile. |
| **Do not rely on this file** | It says that it was issued here, but it doesn't match our records. |

**This badge is for another email address** is only a warning. Add the badge if the other address is yours too.

### Remove an imported credential

Choose **Import credential**. Your imported credentials are at the bottom of the page. Click **Remove** next to the one you don't want to show. It is gone from your profile and your dashboard, and you can import it again later.

## Download your credentials

**Download credentials** on your profile saves one JSON file with your public credentials from CertDirectory, as a [Verifiable Presentation](../verification/open-badges.md#exporting-your-wallet). Keep it as a copy, or use it in another Open Badges 3.0 wallet.

Private and imported credentials are not in the file. A private credential cannot be downloaded. You can get an imported one from the platform that issued it.

## Next

- [Sharing Your Credentials](sharing-credentials.md)
- [Verifying a Credential](../verification/verifying-a-credential.md)

# Public Profile

Everyone with an account has a public profile at `https://credentials.certdirectory.io/u/{profile-slug}`: one page with all the credentials you have claimed. Anyone with the link can open it, without an account.

![Your own public profile, with the bar that only you can see](../images/public-profile.png)

To find yours, sign in and choose **My Profile** at the top of your dashboard. On the public pages, it is **Your profile** in the menu under your initials. **Copy profile link** copies its address.

## What it shows

- Your **name**, your **photo** (or your initials) and the month you joined.
- A link to your **LinkedIn profile**, if you added one.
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

## Edit your profile

Choose **Edit profile** in the bar on your profile.

| Field | What it does |
|---|---|
| **Photo** | PNG, JPEG or WebP, up to 5 MB. Without one, your profile shows your initials. |
| **First name** and **last name** | The title of your profile. The name on a credential comes from its issuer and does not change. |
| **Profile URL** | The last part of your profile's address. We make one from your name when you create your account. Lowercase letters, numbers and hyphens, at least 3 characters. |
| **LinkedIn profile** | The full address, such as `https://linkedin.com/in/your-name`. |

!!! warning
    When you change your profile URL, links to the old one stop working.

## Import credentials from other platforms

Choose **Import credential** on your profile. You can upload the badge image (PNG) or the JSON file that the other platform gave you, or paste the JSON. It has to be an Open Badges 3.0 credential.

Imported credentials show under **From other platforms**. Your profile says that we do not check them, because we do not check their signature. When the credential contains a web address, its card links there.

## Download your credentials

**Download credentials** on your profile saves one JSON file with your public credentials from CertDirectory, as a [Verifiable Presentation](../verification/open-badges.md#exporting-your-wallet). Keep it as a copy, or use it in another Open Badges 3.0 wallet.

Private and imported credentials are not in the file. A private credential cannot be downloaded. You can get an imported one from the platform that issued it.

## Next

- [Sharing Your Credentials](sharing-credentials.md)
- [Verifying a Credential](../verification/verifying-a-credential.md)

# Frequently Asked Questions

## General

### Is this Open Badges 3.0 compatible?

Yes. Every credential is a fully signed Open Badges 3.0 JSON-LD document, signed with `eddsa-rdfc-2022` over Ed25519, and the issuer profile is published as a `did:web` DID document. See [Open Badges 3.0](../verification/open-badges.md).

### Is the platform free to use?

There's a generous **Free** tier — you get 1,000 unique recipients per month, up to 1,000 badge templates, and one organization owner. Paid plans add bulk CSV issuance, API access, QR codes, domain verification, and more. See [Billing & Plans](../organizations/billing.md).

### Where is the source?

The product is currently closed-source. The documentation site you're reading is open and lives at [github.com/certdirectory/credentials-docs](https://github.com/certdirectory/credentials-docs).

---

## For recipients

### Do I need an account to receive a credential?

No. The credential email contains a verification link that anyone can open. You only need an account if you want to **claim** the credential to your wallet, build a public profile, or import external credentials.

### The page says I haven't claimed my credential. Is it still valid?

Yes. It is valid from the moment it is issued. Claiming adds it to your profile and lets you share it from its page. Open the link in your email, click **Sign in to claim** and sign in. You can also claim it on your dashboard. (The API calls an unclaimed credential "pending".)

### I claimed the credential — but it's not showing up on my public profile.

The issuer made it **private**. Private credentials never show on your public profile, but you can find them on your dashboard. Only the issuer can change this, by issuing a new one.

### My public profile says that my credential is "Replaced".

The issuer renewed it, so there is a newer one. If your profile does not show the newer one, it is waiting for you: a renewed credential has to be claimed again. Open your **Dashboard** and claim it. The old one stays on your profile, marked "Replaced".

### The email I was issued to is no longer my main email. Can I still claim it?

You'll need to sign in with the email the credential was sent to. Either sign in to that account (if you have one), or ask the issuer to re-issue to your current email. The platform deliberately doesn't let you claim a credential issued to someone else's address.

### Can I make a credential private after it's been issued?

Not from the recipient side. Public/private is currently set by the issuer at issue time. Contact the issuer to revoke and re-issue if needed.

### Can I import credentials from Credly, Badgr, or other Open Badges platforms?

Yes, when they are Open Badges 3.0 credentials. Choose **Import credential** on your public profile, and choose the PNG or JSON file from the other platform. You see what is in it before you add it, and you can remove it again later. They show on your profile under **From other platforms**, which says that we do not check them. See [Public Profile](../recipients/public-profile.md#import-credentials-from-other-platforms).

---

## For organizations

### How do I get my organization approved?

Submit your organization with a clear name, working website, and accurate description. Approval is typically completed within one business day.

### Can I issue credentials before approval?

No. You can create badges while you wait. You can issue credentials and invite people to your team once you're approved.

### What counts toward my monthly recipient quota?

Each **unique recipient email per organization per calendar month** counts as one. Re-issuing or revoking-and-reissuing the same email in the same month does **not** count again. The counter resets on the 1st of each month.

### Can I issue from multiple organizations?

Yes. A user can own and operate any number of organizations, each with its own subscription, members, and badges.

### How do I migrate from another credentialing platform?

Export your existing credentials in OB3 JSON-LD format from your current platform. Recipients can self-import via [Import credentials](../recipients/public-profile.md#import-credentials-from-other-platforms). For bulk migration of historical credentials issued under your own organization, contact us — we have tooling to ingest your existing data.

### Why does my badge image look pixelated?

We save each image at 400 by 400 pixels. Use a square image of at least that size, because a smaller one is enlarged. PNG with transparency works best.

### Can I customize the credential email?

On every plan the email comes in your organization's name and shows your logo. The subject and the text are the same for all organizations. Sending from your own domain is on the [roadmap](changelog.md#roadmap).

### Can I have a credential automatically expire and renew?

When you create the badge, choose **Expires** under **Validity**. When the credential expires, you (or your integration) can re-issue to the same recipient — that creates a renewal that supersedes the expired one. There's no automatic re-issuance trigger built in; integrate via the API if you need scheduled renewals.

---

## API

### How do I get an API key?

API keys are part of the **Professional** and **Enterprise** plans. An owner creates one on the **API keys** page of the organization. See [API Keys](../api/authentication.md#create-a-key).

### Can I change a key without stopping my system?

Yes. Click **Replace** beside the key. You get a new one, and the old one works for 24 more hours. See [Replace a key](../api/authentication.md#replace-a-key).

### What's the difference between the credential ID and the credential UUID?

- **Credential ID** (`CRD-ZBUYQMTA`) — the human-friendly short identifier shown on emails, URLs, and certificates.
- **Credential UUID** (`f1d2c3b4-...`) — the internal database identifier. Used in API responses (`id` field) and required when fetching `/api/v1/credentials/{credentialId}`.

The public verification page and `GET /api/verify/{credential-id}` accept only the short ID.

### Can I bulk-issue via the API?

Today, loop the `POST /api/v1/credentials` endpoint, respecting your per-key rate limit (60/min by default). A first-class bulk endpoint is on the roadmap. For one-off batches, use the [Bulk CSV upload](../organizations/bulk-issuance.md) in the UI — it doesn't consume API quota.

### What happens if I issue the same credential twice?

The platform detects an existing credential of the same badge for the same recipient and behaves accordingly:

- If the prior credential is **expired**, **time-bound** (active), or **revoked** → a renewal is created (linked via `supersedesCredentialId`).
- If the prior credential is **active and non-expiring** → the request is rejected with `400 BAD_REQUEST`.
- In a [bulk issue](../organizations/bulk-issuance.md), people whose credential is still valid are left out, unless you choose to renew them too.

See [Renewing Credentials](../organizations/renewing-credentials.md).

### Are there SDKs?

Not yet. The API is small enough to use directly with `fetch`/`axios`/`requests`. SDKs in JavaScript and Python are on the roadmap.

---

## Verification

### Can I verify a credential offline?

Once you've fetched the issuer's public key (from `/issuers/{slug}/did.json`) and the OB3 JSON for the credential, you can verify the signature with any Ed25519 library — no internet connection needed for that step. To check current revocation/expiration status, you'd still need to query our API or the issuer.

### Someone sent me a badge image. How do I check it?

Drop the original PNG file on the [lookup page](https://credentials.certdirectory.io/verify-lookup). It tells you whether we gave out that file, and whether the credential is still valid. A screenshot can't be checked. Ask the person for their credential link instead. See [Verifying a Credential](../verification/verifying-a-credential.md#2-look-it-up).

### What does the "Verified" mark next to an issuer mean?

The organization has [shown that it owns the domain of its website](../organizations/domain-verification.md). Anyone can type a name, but only the owner of a domain can change its DNS settings. A credential without the mark is valid too.

### Why can't I see a credential's page?

Either the issuer made it **private**, and then only the recipient and members of the issuing organization can open it when signed in, or there is no credential with that ID. The page tells you which. If it's your own credential, sign in with the email address it was sent to.

---

## Still have questions?

Reach out via **Contact us** on the [main app](https://credentials.certdirectory.io/contact), or open an issue on the [docs repository](https://github.com/certdirectory/credentials-docs/issues).

# Verifying a Credential

Anyone can check a CertDirectory credential. You don't need an account. The page answers three questions: **did it come from this issuer**, **has it expired**, and **has the issuer withdrawn it**.

![The verification page of a valid credential](../images/verify-page.png)

## Two ways to check

### 1. Open the link

Every credential has its own page:

```
https://credentials.certdirectory.io/verify/{credential-id}
```

The credential ID looks like `CRD-ZBUYQMTA`. The page opens in any browser, without signing in (unless the credential is private).

### 2. Look it up

If you only have the ID, for example from a printed certificate, or a badge image, go to:

```
https://credentials.certdirectory.io/verify-lookup
```

- **Credential ID:** type it in to open its page.
- **Badge image:** upload a PNG that was downloaded from CertDirectory. We read the credential inside it and link to its page. Always open that page, because it shows the current result.

!!! note "Badges from other platforms"
    The lookup page can read an Open Badges 3.0 image from another platform, but it can't check its signature. Check it with the platform that issued it.

## What the result means

The colour, the icon and the sentence at the top of the page all say the same thing.

| The page says | What it means |
|---|---|
| **This credential is valid** | The signature matches the issuer, it has not expired, and it has not been revoked. If the holder hasn't claimed it yet, the page says so. It is just as valid. |
| **There is a newer version** | The issuer renewed it. The page links to the newer credential. |
| **This credential has expired** | It was genuine, but its end date has passed. |
| **This credential was revoked** | The issuer withdrew it. Do not rely on it. The issuer's reason is shown if there is one. |
| **We could not confirm this credential** | Its signature does not match the issuer. Do not rely on it. |
| **This credential has no signature** | It is in our records, but we can't prove who issued it. |
| **This credential is private** | It isn't shown to the public. See [Private credentials](#private-credentials). |
| **We cannot find this credential** | There is no credential with that ID. Check it for typing mistakes. |
| **We could not check this credential** | Something went wrong on our side. This says nothing about the credential. Try again in a minute. |

## What's on the page

- **The credential:** the badge, who it was awarded to, and who issued it. Click the issuer's name or logo to see its public page. **Verified issuer** means it has [proved that it owns its web domain](../organizations/domain-verification.md).
- **Dates and ID:** when it was issued, when it expires, when it was claimed, and its ID. Dates are in UTC, so everyone sees the same day.
- **What it means, how it was earned, and skills,** as the issuer described them. There may be a link to the evidence.
- **Verification:** each check with its own result, and the technical details.
- **Copy and download:** the link, the badge image, the JSON file and, on paid plans, a [QR code](qr-codes.md).

## What we check

1. **Signature:** the Ed25519 signature must match the issuer's public key, which is published at `/issuers/{slug}/did.json`.
2. **Expiry:** the end date, if the credential has one, must not have passed.
3. **Revocation:** the issuer must not have withdrawn it.

The signature covers the badge, the issuer, the dates and a hash of the recipient's email address. The recipient's **name** is not part of it.

## Private credentials

An issuer can make a credential private when issuing it. Its page then opens only for the recipient and for members of the issuing organization, when they are signed in. Everyone else sees "This credential is private". The badge image, the JSON file and the embed code are not available for private credentials.

## What we record

We record each check: the time, the IP address, the browser and the referring page. Issuers see only how many times their credentials were checked.

## Check it from your own code

```http
GET https://credentials.certdirectory.io/api/verify/{credential-id}
```

Use the short ID (`CRD-…`). Response, shortened:

```json
{
  "status": "valid",
  "credential": {
    "id": "CRD-ZBUYQMTA",
    "badge": {
      "name": "AWS Fundamentals",
      "slug": "aws-fundamentals",
      "skills": ["AWS"]
    },
    "issuer": {
      "name": "Acme Academy",
      "slug": "acme-academy",
      "isVerified": true
    },
    "recipient": { "name": "Jane Doe", "profileSlug": "jane-doe" },
    "issuedAt": "2026-01-15T10:00:00.000Z",
    "expiresAt": "2027-01-15T10:00:00.000Z",
    "claimedAt": "2026-01-16T08:30:00.000Z",
    "revokedAt": null,
    "revocationReason": null,
    "supersedes": null,
    "supersededBy": null
  },
  "verification": {
    "verifiedAt": "2026-06-01T09:00:00.000Z",
    "signed": true,
    "signatureValid": true,
    "notExpired": true,
    "notRevoked": true
  },
  "ob3Credential": { "...": "Open Badges 3.0 JSON-LD" },
  "features": { "qrCodeEnabled": true }
}
```

| `status` | Meaning |
|---|---|
| `valid` | Claimed, not expired and not revoked |
| `pending` | The same, but not claimed yet. The page shows it as valid |
| `expired` | Its end date has passed |
| `revoked` | The issuer withdrew it, or renewed it before it expired (then `supersededBy` is set) |

!!! warning "Check the signature too"
    `status` doesn't include the signature check. Rely on a credential only if `status` is `valid` or `pending` **and** `verification.signatureValid` is `true`.

A private credential returns `403`, and an unknown ID returns `404`.

For the raw [Open Badges 3.0](open-badges.md) file, or the badge image with the credential inside:

```http
GET https://credentials.certdirectory.io/credentials/{credential-id}/ob3
GET https://credentials.certdirectory.io/api/credentials/{credential-id}/baked
```

## Verifying offline

Download the JSON file and the issuer's `did.json` ahead of time. With both, any library that supports the `eddsa-rdfc-2022` proof type can check the signature without a connection. Expiry is in the file, but you need our page or API to know whether the credential has been revoked since.

## Next

- [QR Codes](qr-codes.md)
- [Open Badges 3.0](open-badges.md)

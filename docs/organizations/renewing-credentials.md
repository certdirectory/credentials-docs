# Renewing Credentials

Re-issue a credential to the same recipient for the same badge. The new credential **supersedes** the original, preserving the full history while making the latest one canonical.

!!! note "The recipient has to claim the new one"
    On their [public profile](../recipients/public-profile.md) the old credential is marked **Replaced**, and the new one shows once they have claimed it. The verification page of the old one links to the new one straight away.

## When to renew

- A credential has **expired** and you want the recipient to have a current one.
- A time-bound credential is still valid but you're reissuing early (e.g. recipient passed re-certification).
- A credential was previously **revoked** and you want to issue a new one (e.g. after correcting an error).

## How renewal works

There's no separate "Renew" button — renewal is just **issuing again** to the same email and the same badge. The platform detects the prior credential and creates the renewal automatically.

When you enter an address on the [Issue credential](issuing-a-credential.md#recipient-check-states) page, or upload a file with [Bulk Issue](bulk-issuance.md), you see whether the person already has this badge:

| Prior state | What renewal does |
|---|---|
| **Expired** | Issues a new credential. New credential's `supersedesCredentialId` points to the expired one; expired credential's `supersededByCredentialId` points to the new one. |
| **Active, time-bound** | Issues a new credential, and **revokes** the one that was still valid. Same supersession links. |
| **Revoked** | Issues a new credential. Supersession links record the lineage; the revoked credential remains revoked but visible. |
| **Active, non-expiring** | **Blocked.** Renewal would create a duplicate. Revoke the existing one manually first. |

## What recipients see

The email says that the credential is renewed:

- Subject: "Your AWS Fundamentals credential is renewed". A first credential has "Jane, you earned AWS Fundamentals". If you replace a **revoked** credential, it is "You have a new AWS Fundamentals credential".
- The text says why there is a new one, and gives the ID of the credential it replaces.

On the verification pages:

- The **new** credential has a **Renewal** section with a link to the one it renews.
- The **old** one says "There is a newer version" and has a button, **Open newer credential**. If you had revoked it yourself, it still says "This credential was revoked", with a link to the new one.

## What you see

In your [list of credentials](managing-credentials.md), the old one says **Replaced**, with a link to the newer one. The new one says **Renewal** below its status. If you had revoked the old one yourself, it still says **Revoked**.

## Linking metadata

The two credentials are linked in our records:

- `supersedesCredentialId` — the credential that this one renews.
- `supersededByCredentialId` — the credential that renewed this one.

The API uses these names, and the public [verification API](../verification/verifying-a-credential.md#check-it-from-your-own-code) returns the links as `supersedes` and `supersededBy`. They are not part of the signed Open Badges file.

## Bulk renewal

To renew many people at once, upload a file with [Bulk issue](bulk-issuance.md):

- People whose credential has **expired**, or that you **revoked**, get a new one.
- People whose credential is **still valid** are left out, so nobody is renewed by accident. Tick [Renew these people too](bulk-issuance.md#renew-people-who-still-have-a-valid-credential) to include them.
- People whose credential **never expires** are always left out.

## Renewal at an event

When someone whose credential has **expired** scans the [event QR code](event-claim-qr.md) of the badge and claims it, they get a new credential that renews the old one. While their credential is still valid, scanning does not renew it: issue it again yourself.

## What renewal *doesn't* do

- It does **not** change what the credential says. A badge is [locked after its first credential](planning-renewals.md#changing-your-mind-later), so the new credential has the same name, image, description, criteria and skills as the old one.
- It does **not** change the address. If the email did not arrive, use [Issue to another address](issuing-a-credential.md#issue-to-another-address).
- It does **not** unrevoke a revoked credential — the prior credential stays revoked, it's just linked.

## API alternative

To renew programmatically, just call the issue endpoint again with the same recipient email and badge. The platform handles the supersession automatically.

```
POST /api/v1/credentials
{
  "badgeId": "BADGE_UUID",
  "recipient": { "name": "Jane Doe", "email": "jane@example.com" }
}
```

If the recipient has an `active_non_expiring` credential, you'll get a `400 BAD_REQUEST` and need to revoke first.

## Next

- [Issuing Credentials](issuing-a-credential.md)
- [Revoking Credentials](revoking-credentials.md)

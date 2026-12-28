# Revoking Credentials

Revoke a credential when it should no longer be considered valid — for example because the recipient violated a policy, a mistake was made at issue time, or the underlying achievement was reversed.

## What revocation does

- Sets `revokedAt` on the credential and stores your **reason**.
- Updates the credential's status to **Revoked**, surfaced everywhere it appears: the verification page, the public profile, the dashboard, and the OB3 JSON.

The credential **remains accessible** at its verification URL — that's the whole point of a tamper-evident system: you can always see that something *was* a credential, but the platform clearly marks it as no longer valid.

## Who can revoke

**Owners** and **Admins** of the issuing organization. Issuers and Viewers cannot revoke.

## How to revoke

1. Open your organization and click **Credentials** in the menu.
2. [Find the credential](managing-credentials.md#find-a-credential).
3. Click the three dots at the end of its row, then **Revoke credential**.
4. Write the **reason**. You cannot revoke without one. Examples:
    - `Recipient withdrew from program.`
    - `Issued in error — wrong recipient email.`
    - `Re-certification failed.`
5. Click **Revoke credential**.

The reason is stored on the credential and **shown publicly** on the verification page, so don't put personal details in it.

## What recipients & verifiers see

On the **public verification page** (`/verify/{credential-id}`):

- The top of the page turns red and says "This credential was revoked", with the date and "Do not rely on it".
- Your reason is shown under **Reason from the issuer**.
- Under **Verification**, the last check says "It was revoked".
- The holder no longer sees the buttons to share it, add it to LinkedIn or embed it.
- If you issued a new one since, the page links to it.

On the holder's **public profile** (`/u/{slug}`) and on their **dashboard**, the credential is marked **Revoked** in red. If they had not claimed it yet, it shows on neither.

A credential that was revoked only because you **renewed** it is marked **Replaced** in both places. You did not withdraw it.

## Revocation is intentional and durable

There's currently no UI to **un-revoke** a credential. If you revoke by mistake, you'll need to **issue a new credential** to the same recipient — the platform treats that as a renewal that supersedes the revoked one (see [Renewing Credentials](renewing-credentials.md)).

## Email notifications

The recipient is **not** automatically notified by email when a credential is revoked. If you need to inform them, please send a separate communication. (A revocation-notification email is on the roadmap.)

## Bulk revocation

There's no built-in bulk-revoke UI. For programmatic bulk revocation, loop the API:

```
DELETE /api/organizations/{orgId}/credentials/{credentialId}
Content-Type: application/json
Authorization: Bearer <session JWT>

{ "reason": "Program ended early." }
```

(Note: revocation requires session JWT auth, not API key auth — currently a session-only operation.)

## After revocation

Revoked credentials:

- **Stay** in your list of credentials. Choose **Revoked** under **Status** to see them.
- **Don't free up** monthly quota — the recipient was already counted that month.
- **Can no longer be claimed from the verification page** if the recipient hadn't claimed them yet.
- **Can be replaced** by issuing again, which creates a renewal-style supersession link.

## Next

- [Renewing Credentials](renewing-credentials.md)
- [Issuing Credentials](issuing-a-credential.md)

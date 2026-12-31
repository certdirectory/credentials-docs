# Open Badges 3.0

CertDirectory issues credentials that conform to the [Open Badges 3.0 (OB3)](https://www.imsglobal.org/spec/ob/v3p0) specification published by 1EdTech. This means our credentials are interoperable with any OB3-compatible wallet, viewer, or verifier.

## What OB3 gives you

- **A standard JSON-LD payload** for each credential — recipient, issuer, achievement, dates.
- **Cryptographic signing** — each credential carries a signature linked to the issuer's published public key.
- **Linked Data resolution** — issuers, achievements, and credentials all have public URLs that return JSON-LD.
- **Independent verification** — anyone with the credential payload and access to the issuer's public key can verify it without contacting CertDirectory.

## How CertDirectory implements OB3

### Credential format

Every issued credential includes a full OB3 `OpenBadgeCredential` JSON-LD document with:

- `@context` — standard W3C VC + OB3 contexts.
- `type` — `["VerifiableCredential", "OpenBadgeCredential"]`.
- `issuer` — full Issuer profile, with the issuer's URL, name, type, and DID.
- `validFrom` — issuance timestamp.
- `validUntil` (optional) — expiration timestamp.
- `credentialSubject` — recipient identity: a hash of their email address. The name is not included.
- `credentialSubject.achievement` — the embedded Achievement.
- `proof` — the Ed25519 signature using `eddsa-rdfc-2022`.

You can fetch any credential's raw OB3 JSON-LD at:

```
GET https://credentials.certdirectory.io/credentials/{credential-id}/ob3
```

(Returns `403` for private credentials.)

The file is the credential as we signed it. If the issuer changes its name, logo or website later, the file stays the same, so its signature still matches. Credentials signed before 30 January 2026 are an exception: other tools may not confirm their file, so check those on their [verification page](verifying-a-credential.md).

### Issuer profile (DID)

Each organization publishes:

- An **OB3 Profile** at `/issuers/{slug}` — JSON-LD describing the issuer.
- A **DID document** at `/issuers/{slug}/did.json` — contains the organization's public Ed25519 key as a verification method.
- An **Achievements collection** at `/issuers/{slug}/achievements` — JSON-LD listing all the issuer's badge templates.

The DID method used is `did:web` — the issuer's identifier is derived from the URL itself. This means anyone with the issuer URL can resolve the public key without trusting CertDirectory's API.

### Achievement format

Each badge template is published as a public OB3 Achievement at:

```
GET https://credentials.certdirectory.io/achievements/{org-slug}/{badge-slug}
```

The Achievement document includes:

- `@context`, `id`, `type` (`Achievement`).
- `name`, `description`, `criteria.narrative`.
- `image` (URL).
- `tag` array (skills).
- (Optionally) `creator` linking back to the Issuer.

### Signing algorithm

Credentials are signed with **Ed25519** using the **`eddsa-rdfc-2022`** Data Integrity proof suite. This is one of the OB3-conformant proof formats, and it's broadly supported across OB3 wallets and verifiers.

The signing happens server-side; private keys are encrypted at rest and never leave the API.

### Baked badge images

A baked PNG is the badge image with the OB3 credential JSON embedded as a PNG `iTXt` chunk. This is the OB3-recommended way to make a credential portable as a single file: someone can email or upload the PNG, and any OB3 verifier can extract and verify it.

Download a baked PNG at:

```
GET https://credentials.certdirectory.io/api/credentials/{credential-id}/baked
```

Check a baked PNG (smaller than 5 MB):

```
POST https://credentials.certdirectory.io/api/credentials/verify-image
Content-Type: multipart/form-data
```

We read the credential inside the image and compare it with our own copy. Response, shortened:

```json
{
  "isBaked": true,
  "extracted": true,
  "credential": { "...": "what the file says" },
  "credentialId": "CRD-ZBUYQMTA",
  "genuine": true,
  "saysIssuedHere": true
}
```

| Field | Meaning |
|---|---|
| `genuine` | `true` only if CertDirectory gave out this file and nobody has changed it |
| `credentialId` | The credential in our records that the file names. Missing if there is none |
| `saysIssuedHere` | The file says that a CertDirectory issuer issued it. On its own this proves nothing |
| `credential` | The content of the file. Don't rely on it unless `genuine` is `true` |

`genuine` doesn't tell you whether the credential has expired or was revoked. For that, [ask for the credential by its ID](verifying-a-credential.md#check-it-from-your-own-code). We don't check the signature of PNGs from other platforms.

If there is no credential to read, the answer is `400` with one of these in `error`: `not_png`, `not_baked` or `invalid_credential`.

### Importing external OB3 credentials

Users can import OB3 credentials issued by other platforms (Credly, Badgr, Accredible, etc.) into their CertDirectory wallet. The file can be a PNG with the credential inside, or JSON with one credential, a list, or a Verifiable Presentation. Open Badges 2.0 and older can't be imported.

We check that the file has Open Badges 3.0 credentials with a name, an issuer and a date, and store them in the user's wallet. We do not check the signature, so verify imported credentials with the platform that issued them. They show on the user's [public profile](../recipients/public-profile.md) under **From other platforms**, which says that we do not check them.

### Exporting your wallet

A user can download their public credentials as a single **Verifiable Presentation (VP)** JSON file, with **Download credentials** on their public profile. The VP wraps the credentials and is itself a standard W3C VC payload — useful for migrating to another OB3-compatible wallet. Private credentials, and ones imported from other platforms, are not in it.

```
GET https://credentials.certdirectory.io/api/credentials/export
Authorization: Bearer <session JWT>
```

## Interoperability notes

- The CertDirectory issuer/achievement/credential URLs are all dereferenceable (return JSON-LD). External verifiers can resolve the chain entirely from URLs.
- We follow the OB3 specification for the credential subject identifier — by default, recipient identity is hashed for privacy. We use the OB3 [`IdentityObject`](https://www.imsglobal.org/spec/ob/v3p0/#identityobject) with a SHA-256 hash and no salt. The address can't be read from the file, but someone who already knows an address can check whether it matches.
- We do **not** currently issue OB3 credentials in the JWT-VC format — only in the JSON-LD Data Integrity format. JWT support is on the roadmap.

## Resources

- [Open Badges 3.0 specification](https://www.imsglobal.org/spec/ob/v3p0)
- [W3C Verifiable Credentials Data Model](https://www.w3.org/TR/vc-data-model/)
- [DID Web specification](https://w3c-ccg.github.io/did-method-web/)

## Next

- [Verifying a Credential](verifying-a-credential.md)
- [API Reference](../api/overview.md)

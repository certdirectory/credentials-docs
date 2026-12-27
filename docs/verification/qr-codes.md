# QR Codes

QR codes encode the credential's verification URL, so anyone can scan a printed certificate, conference badge, or screen and land directly on the verification page.

!!! info "Plan requirement"
    QR codes are available when the issuing organization is on the **Professional** or **Enterprise** plan. Credentials from issuers on the Free plan can be verified in the same way, but their page has no QR code.

## Get the QR code

1. Open the credential's verification page (`/verify/{credential-id}`). Anyone who can see the page can do this, without signing in.
2. Under **Copy and download**, click **Show QR code**.
3. Scan it from the screen, or click **Download QR code** to save it as a PNG.

## What the QR encodes

The QR encodes the address of the verification page:

```
https://credentials.certdirectory.io/verify/CRD-ZBUYQMTA
```

Scanning it with any phone camera opens the page in the browser. No special app or wallet is required.

## What you get

A square PNG, at least 800 × 800 pixels, with a white margin for printing. It uses the highest error-correction level (H), so it still scans when it is printed small or partly damaged.

## Recommended uses

- **Printed certificates** — embed the QR next to the credential ID. Anyone holding the paper can verify it.
- **Conference badges & ID cards** — print a small QR with the wearer's primary credential.
- **Email signatures** — though most signatures use the verification URL directly, a QR is helpful when sending PDFs that may be printed.
- **LinkedIn cover images / portfolios** — visual confirmation that scales well.

## Generating QR codes programmatically

If you need to generate QR codes for many credentials at once, build them yourself from the verification URL pattern. Any QR library will do:

```bash
# Example with `qrencode` (Linux/macOS, install via brew/apt)
qrencode -o cred.png "https://credentials.certdirectory.io/verify/CRD-ZBUYQMTA"
```

Or in Node.js:

```javascript
import QRCode from 'qrcode';
await QRCode.toFile('cred.png', `https://credentials.certdirectory.io/verify/${credentialId}`);
```

## Limits

- The QR encodes the verification URL only — not the full credential payload. This keeps the QR small and ensures the recipient always sees the most up-to-date status (including expiry/revocation), since scanning re-fetches.
- For **private** credentials, the QR still opens the page, but only the recipient and members of the issuing organization can see the credential, after signing in.

## Next

- [Verifying a Credential](verifying-a-credential.md)
- [Open Badges 3.0](open-badges.md)

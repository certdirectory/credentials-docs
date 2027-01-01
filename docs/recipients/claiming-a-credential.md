# Claiming a Credential

When an organization issues a credential to your email address, it becomes immediately public and verifiable — but **claiming** it permanently links it to your account. Claiming takes two clicks.

## You'll receive an email

The email comes from the organization that issued the credential, for example "Acme Academy via CertDirectory". It shows:

- The organization's name, and its logo if it has one.
- The badge, your name, the issue date, the expiry date and the credential ID (e.g. `CRD-ZBUYQMTA`).
- A button, **View your credential**, which opens `https://credentials.certdirectory.io/verify/{credential-id}`.

If the credential replaces an older one, the email says so. The subject is then "Your AWS Fundamentals credential is renewed" instead of "Jane, you earned AWS Fundamentals".

If you have a question, or did not expect the email, reply to it. The last line says who gets your reply.

## Claim flow

![The verification page of a credential that has not been claimed](../images/verify-page-claim.png)

1. Click **View your credential** in the email. The page shows the credential as **valid** and says that you haven't claimed it yet.
2. Click **Sign in to claim**, or **Create account** if you're new. Use the email address that got the email.
3. Sign in. You come back to the same page, and the credential is claimed.

The page then says "You have claimed this credential" and shows the date under **Claimed**.

If you are signed in already, click **Claim this credential** instead.

The credential now also appears on your **Dashboard** under **Credentials you have earned** and, unless the issuer made it private, on your public profile.

### Claim on your dashboard

You don't need the email. Sign in with the address the credential was sent to and open your **Dashboard**. Credentials that you haven't claimed are listed under "A credential is waiting for you". Click **Claim** next to the credential.

## What happens if…

### …you sign in with a different email?

You can only claim a credential with the email address it was sent to. If you are signed in with another one, the page tells you so.

**Fix it by either:**

- Clicking **Use another account** and signing in with the address the credential was sent to.
- Asking the issuer to issue it again to your current address.

### …the credential has already been claimed?

Each credential can only be claimed once. If the page says "Someone has already claimed this credential" and it wasn't you, contact the issuing organization.

### …the credential is private?

If the issuer made the credential private, the page says "This credential is private" until you sign in. Click **Sign in** and use the email address the credential was sent to. The page then opens, and you can claim the credential there.

If you're new, click **Sign in** and then **Create an account**, and use that email address. You come back to the credential afterwards.

### …you don't have an account yet?

Click **Create account** on the credential's page.

- With **Continue with Google**, you come back to the credential and it is claimed straight away.
- With an email and password, you confirm your email address first. Open the link in that email and enter your password. You are signed in and come back to the credential. Click **Claim this credential**.

See [Creating an Account](creating-an-account.md).

### …the credential has expired or been revoked before you claimed it?

Its page stays online and shows that it has expired or was revoked, but it no longer offers to claim it.

You can still claim an **expired** credential on your dashboard. Unless the issuer made it private, it then shows on your profile, marked **Expired**. A **revoked** credential is not listed there.

## After claiming

- The credential appears on your **Dashboard** and on your **Public Profile** (if the issuer made it public).
- When you open its page signed in, a bar at the top offers **Add to LinkedIn profile**, **Share on LinkedIn**, **Share on X** and **Embed**. See [Sharing Your Credentials](sharing-credentials.md).
- Under **Copy and download** you can copy the link, and download the badge image, the JSON file and (on the issuer's paid plans) a QR code.

## Next

- [Sharing Your Credentials](sharing-credentials.md)
- [Public Profile](public-profile.md)

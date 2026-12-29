# Quickstart

Issue your first verifiable credential in about five minutes.

## 1. Create your account

![The page to create an account](../images/register-page.png)

1. Go to [credentials.certdirectory.io](https://credentials.certdirectory.io) and click **Get Started**.
2. Click **Continue with Google**, or enter your name, email and a password.
3. If you chose a password, open the email we send you, click **Confirm your email** and enter the password. You are signed in then. (You can't create organizations until your email is confirmed.)

## 2. Create an organization

![create an org](../images/certdirectory-create-org.gif)

Organizations are the issuers. Every credential is signed by an organization, not a personal account.

1. From the dashboard, click **Create organisation**.
2. Fill in your organization's **name**, **website**, and a short **description**. Check the name and the website: they are fixed once we approve them. The slug is generated automatically and forms part of your public organization URL: `/o/your-slug`.
3. Submit. Your organization enters **`pending_review`** status while we verify it.

!!! info "Approval"
    During the review you can create badges, add your logo and invite your team. You can create your signing key and issue credentials once you're approved. Approval is typically completed within one business day.

## 3. Create your signing key

![The next steps of a new organization](../images/organization-next-steps.png)

Credentials are signed with your organization's Ed25519 key.

1. Once you're approved, open your organization from the dashboard. **Next steps** shows what is left to do.
2. Click **Create key**, then **Create signing key**, and confirm. (Owner only.)
3. Your public key is now published at `/issuers/{slug}/did.json`. The private key is stored encrypted on the server and never leaves it.

!!! warning "One-time action"
    You create the key once. You cannot replace it, so that the credentials you issued can always be verified.

## 4. Create a badge

![The form to create a badge, with a preview of the badge](../images/badge-form.png)

Badges are templates — the *thing* you award.

1. Under **Next steps**, click **Create badge**, or go to **Badges** in the menu.
2. Enter a name, choose an image (PNG, JPEG or WebP, up to 5 MB), and fill in the description and the earning criteria.
3. Under **Validity**, choose **Does not expire** or **Expires**. Not sure? See [Planning for Renewal & Re-issuance](../organizations/planning-renewals.md).
4. Click **Create badge**. The page of the new badge opens.

Check the badge before you issue it: after the first credential, almost everything is locked. See [Creating a Badge](../organizations/creating-a-badge.md).

## 5. Issue your first credential

![issue credential](../images/certdirectory-issue-credential.gif)

1. On the page of your badge, click **Issue credential**.
2. Enter the recipient's **name** and **email**.
3. The form runs a real-time **recipient check** — if the recipient has previously received this badge, you'll see a banner explaining whether the action is a fresh issue, a renewal, or blocked. (See [Issuing Credentials](../organizations/issuing-a-credential.md).)
4. Check **Make this credential publicly verifiable** if you want anyone with the link to view it (recommended).
5. Click **Issue credential**.

The recipient receives an email with a **View your credential** button that opens `/verify/{credential-id}`.

## 6. Verify the credential

![The verification page of a valid credential](../images/verify-page.png)

Open the verification link. The top of the page says **This credential is valid**. Below it are the badge, the recipient, the issuer, the dates, the skills and the result of each check. See [Verifying a Credential](../verification/verifying-a-credential.md).

That's it — your first verifiable credential is live.

## Next steps

- Invite teammates: [Members & Roles](../organizations/members-and-roles.md).
- Issue many at once: [Bulk Issuance](../organizations/bulk-issuance.md).
- Build an integration: [API Reference](../api/overview.md).
- Understand the model: [Key Concepts](concepts.md).

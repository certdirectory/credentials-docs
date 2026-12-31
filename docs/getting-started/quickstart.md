# Quickstart

Issue your first verifiable credential in about five minutes.

## 1. Create your account

![The page to create an account](../images/register-page.png)

1. Go to [credentials.certdirectory.io](https://credentials.certdirectory.io) and click **Get Started**.
2. Click **Continue with Google**, or enter your name, email and a password.
3. If you chose a password, open the email we send you, click **Confirm your email** and enter the password. You are signed in then. (You can't create organizations until your email is confirmed.)

## 2. Create an organization

![The form to create an organization, with a preview of how people see it](../images/create-organization.png)

Organizations are the issuers. Every credential is signed by an organization, not a personal account.

1. From the dashboard, click **Create organisation**.
2. Enter your organization's **name** and **website**, and choose its **logo**. Check the name and the website: you cannot change the website later, and the name is fixed once we approve it. We make the address of your public page from the name.
3. Click **Create organisation**. We review it, and email you when it is approved.

!!! info "Approval"
    During the review you can create badges and invite your team. You can issue credentials once you're approved. Approval is typically completed within one business day.

## 3. Create a badge

Open your organization from the dashboard. **Next steps** shows what is left to do.

![The next steps of a new organization](../images/organization-next-steps.png)

Badges are templates — the *thing* you award.

![The form to create a badge, with a preview of the badge](../images/badge-form.png)

1. Under **Next steps**, click **Create badge**, or go to **Badges** in the menu.
2. Enter a name, choose an image (PNG, JPEG or WebP, up to 5 MB), and fill in the description and the earning criteria.
3. Under **Validity**, choose **Does not expire** or **Expires**. Not sure? See [Planning for Renewal & Re-issuance](../organizations/planning-renewals.md).
4. Click **Create badge**. The page of the new badge opens.

Check the badge before you issue it: after the first credential, almost everything is locked. See [Creating a Badge](../organizations/creating-a-badge.md).

## 4. Issue your first credential

![The form to issue a credential, with a preview and the email that the person gets](../images/issue-form.png)

1. On the page of your badge, click **Issue credential**.
2. Enter the recipient's **name** and **email**.
3. Read what the form says below the address. It finds typing mistakes, and says if the person already has this badge.
4. Keep **Public credential** on if anyone with the link should be able to open it (recommended).
5. Click **Issue credential**.

See [Issuing Credentials](../organizations/issuing-a-credential.md) for every field.

We sign the credential with your organization's [signing key](../organizations/creating-an-organization.md#your-signing-key). The recipient receives an email with a **View your credential** button that opens `/verify/{credential-id}`.

## 5. Verify the credential

![The verification page of a valid credential](../images/verify-page.png)

Open the verification link. The top of the page says **This credential is valid**. Below it are the badge, the recipient, the issuer, the dates, the skills and the result of each check. See [Verifying a Credential](../verification/verifying-a-credential.md).

That's it — your first verifiable credential is live.

## Next steps

- Invite teammates: [Members & Roles](../organizations/members-and-roles.md).
- Issue many at once: [Bulk Issuance](../organizations/bulk-issuance.md).
- Build an integration: [API Reference](../api/overview.md).
- Understand the model: [Key Concepts](concepts.md).

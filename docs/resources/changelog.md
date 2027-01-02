# Changelog

A high-level log of platform releases and notable changes. The most recent entries are at the top.

!!! note
    This changelog is curated for end-users. For day-to-day commit history, see the source repository (private).

## 2027

### Q1 2027

- **A picture for every shared link.** When someone shares a credential, a badge, an issuer or a profile on LinkedIn, Slack or X, the preview has a large picture with the badge, the person and the issuer. Before, it was only the badge image. An expired credential says so in the picture too. See [What people see in a preview](../recipients/sharing-credentials.md#what-people-see-in-a-preview).
- **Every public page has its own title.** Browser tabs, search results and previews of shared links now name the badge, the issuer or the person. Before, almost every page had the same title. See [What people see in a preview](../recipients/sharing-credentials.md#what-people-see-in-a-preview).
- **Search engines can read public pages.** That is the pages of approved organizations, their badges, and profiles and credentials of people. Credentials that are private, revoked or not claimed yet stay out. See [Search engines](../recipients/public-profile.md#search-engines).
- **Buy Enterprise by yourself.** Click **Choose Enterprise** on the pricing page. If you are on Professional, what is left of your last payment is taken off, and you see the amount before you pay. You can go back to Professional at the end of the period that you have paid for. See [Upgrading](../organizations/billing.md#upgrading).
- **Honest previews of shared links.** When someone shares the link of a credential that is expired, revoked or replaced by a newer one, the preview says so, like the page itself. For a private credential it only says that it is private.
- **An email when a payment fails.** Every owner gets an email when the card is declined at a renewal, when a payment needs your confirmation, and when a plan has ended because nobody paid. See [If a payment fails](../organizations/billing.md#if-a-payment-fails).
- **Choose where replies to your credential emails go.** Owners and admins can add a contact email in Settings. Until you add one, replies go to CertDirectory, as before. See [Contact email](../organizations/overview-and-settings.md#contact-email).
- **A suspended organization cannot resend credential emails.** It is the same rule as for issuing. Credentials that were issued before stay valid. See [Send an email again](../organizations/managing-credentials.md#send-an-email-again).
- **An email when your credential emails are paused.** When too many of your emails bounce or are marked as spam, every owner now gets an email with a link to the ones that did not arrive. See [Emails](../organizations/managing-credentials.md#email-statuses).
- **Invitations start when your organization is approved.** While we review it you can create your badges. Once it is approved you can invite your team: up to 100 invitations a day, and 3 a day to the same address. Invitations that you sent earlier still work.

## 2026

### Q4 2026

- **New page to import a credential.** You see what is in a badge file before you add it to your profile, and you can remove an imported credential again. We keep the picture from a PNG file. The same badge is only added once, a file can hold several credentials, and the page says why a file can't be used. See [Import credentials from other platforms](../recipients/public-profile.md#import-credentials-from-other-platforms).
- **New page to edit your profile.** Your photo is cut to a square, so an upright one fills the circle. If yours has empty strips at the sides, upload it again. The page says at each field what is wrong, and warns you before you change your page address, because links to the old one stop working. See [Edit your profile](../recipients/public-profile.md#edit-your-profile).
- **New page to create an organization.** You choose your logo right there, so your public page and your credentials have it from the start. A preview shows how people will see you, and the form says at once when something is missing or an address is taken. Organizations that already exist without a logo work as before, and their overview asks for one. A logo can be replaced, but no longer removed. See [Creating an Organization](../organizations/creating-an-organization.md).
- **New page to verify your domain.** Three steps lead you to the **Verified issuer** mark. The page names your DNS provider if we recognize it, has a message to send to the person who looks after your domain, and says what is wrong when we don't find the record. A website on a subdomain can now be verified too, and the value to add no longer changes. See [Domain Verification](../organizations/domain-verification.md).
- **New page for API keys.** **Replace** gives you a new key while the old one works for 24 more hours, so your system doesn't stop. You see who created a key, when it was last used and how many requests it sent, and there are two examples for your first request. See [API Keys](../api/authentication.md).
- **API keys stop on the Free plan.** When a paid plan ends, the keys of the organization stop working. The same keys work again after an upgrade. See [When your plan ends](../api/authentication.md#when-your-plan-ends).
- **New analytics page.** Choose a period: the last 12 months, one year, or all time. You see how many credentials you issued, to how many people, how many were claimed, and what has become of them. **Show the numbers** lists every month. "Verifications" is now called **Views**, and coming back to an open tab no longer counts again. See [Analytics](../organizations/analytics.md).
- **No more signing key to create.** We make your organization's signing key when we approve it, so you can create a badge and issue at once. Organizations that already have a key keep it, and their credentials stay valid. See [Your signing key](../organizations/creating-an-organization.md#your-signing-key).
- **New team page.** Members and invitations are in their own lists. The form finds typing mistakes in the address, an invitation can be sent again after a day, and you see when one was not delivered. Everyone in the organization can open the page and leave by themselves. See [Members & Roles](../organizations/members-and-roles.md).
- **Hand over an organization.** When your plan has no free place for another owner, you can give yours to someone else and become an admin. Admins can remove issuers and viewers, and only owners can remove admins and owners. See [Hand over the organization](../organizations/members-and-roles.md#hand-over-the-organization).
- **New page for bulk issue.** The file is checked first, and you see who gets a credential, who has the badge already and who needs a correction. You correct mistakes on the page, without a new file. The file can have a link to evidence for each person, and you choose public or private for everyone in it. Every bulk issue has its own page with the result and the emails that did not arrive. See [Bulk Issuance](../organizations/bulk-issuance.md).
- **Bulk issue no longer renews people by accident.** People whose credential is still valid are left out, unless you tick **Renew these people too**. Before, everyone in the file got a new credential and a new email.
- **New page to issue a credential.** You see the credential and the email before you issue it. The form finds typing mistakes in the address, says if the person already has the badge, and takes an optional link to evidence. **Issue another** keeps the badge for the next person. See [Issuing Credentials](../organizations/issuing-a-credential.md).
- **Issue to another address.** When an email did not arrive, owners and admins can issue the credential to another address from the list of credentials. The old one is revoked. See [Issue to another address](../organizations/issuing-a-credential.md#issue-to-another-address).
- **Safer renewals.** The old credential is replaced only once the new one is signed. If something goes wrong, the person keeps the one they have. This works for single credentials, bulk issue, events and the API.
- **New page for people who scan your event QR code.** It says until when they can claim, notices typing mistakes in the email address before the credential is issued, and works better on a weak internet connection. Scanning now also renews a badge that has expired. See [What people see on their phone](../organizations/event-claim-qr.md#what-people-see-on-their-phone).
- **Renew as often as you need.** Issuing a badge again could fail when it had been renewed before. This works now for single credentials, bulk upload and the API.
- **New page for the event QR code.** It has a full screen for the projector, shows the time left and how many people claimed, and lists every session. **View people** opens the credentials of one session, so you also see which emails did not arrive. Replacing the code now asks first. QR codes that you already use keep working. See [Event QR Code](../organizations/event-claim-qr.md).
- **New form for badges.** It shows a preview, says what is missing, and asks how long a credential is valid. A description and earning criteria are now required, and new images are PNG, JPEG or WebP. **Make a copy** starts a new badge from an old one. Until the first credential you can also change the validity, and after it the edit page shows what is locked. See [Creating a Badge](../organizations/creating-a-badge.md#create-a-badge).
- **New page for each badge.** It shows the newest credentials from the badge, links to its public page, and has a button to copy the badge ID for the API. You only see the buttons that you can use, and a new badge without a description or criteria reminds you to add them. See [The page of a badge](../organizations/creating-a-badge.md#the-page-of-a-badge).
- **New list of badges.** Click a card to open the badge. Search the names and the descriptions, and choose which badges you see: active, inactive or all. Viewers no longer see a button that they cannot use. See [Find a badge](../organizations/creating-a-badge.md#find-a-badge).
- **New list of credentials.** Search and filter all your credentials by badge, status and email. Each one has a menu to open it, copy its link, send the email again or revoke it. The list also shows which emails did not arrive, with a number in the menu. See [Managing Credentials](../organizations/managing-credentials.md).
- **New pages for your organization.** **Overview** shows this month in numbers, what needs your attention, and whether your credential emails arrived. **Settings** has the logo, the plan and the signing key in one place, and you can now change the description at any time. See [Overview & Settings](../organizations/overview-and-settings.md).
- **New dashboard.** Your organizations are in one table with your role, the plan, the recipients this month and the status, and **Issue credential** goes straight to the form. If you only earn credentials, yours come first. A credential that is waiting for you is listed once, and a renewed one says **Replaced** instead of "Revoked". See [Your organization on the dashboard](../organizations/creating-an-organization.md#your-organization-on-the-dashboard) and [Creating an Account](../recipients/creating-an-account.md#after-signing-in).
- **Clearer plans.** Enterprise is $250 a month with 10,000 recipients a month (it was $150 with 5,000). Analytics and your logo in emails are on every plan. Webhooks, single sign-on and advanced permissions are no longer listed, because they do not exist yet. See [Billing & Plans](../organizations/billing.md).
- **New public pages.** The public pages of an issuer, a badge and a person who earned credentials have a new look, and work well on phones.
- **Public profiles show claimed credentials only.** A new credential shows on your [public profile](../recipients/public-profile.md) once you have claimed it. After a renewal, the old credential says **Replaced** instead of "Revoked", and imported credentials say that we do not check them.
- **Your LinkedIn link stays.** Saving **Edit profile** used to remove the LinkedIn link from your profile. If yours is gone, add it again.
- **New sign-in and sign-up pages.** Create an account from a credential's page and you come back to that credential. **Sign in to claim** now claims it as soon as you are signed in. See [Creating an Account](../recipients/creating-an-account.md).
- **New lookup page.** Look up a credential by its ID or its link, or check a badge file. Only a badge file that we gave out is confirmed. See [Verifying a Credential](../verification/verifying-a-credential.md).
- **New verification page.** One clear answer at the top (valid, expired, revoked, replaced by a newer one, and more), a cleaner view of the credential, and a layout made for phones. An unclaimed credential is now shown as valid. Holders can add it to LinkedIn, share it and embed it from the same page. See [Verifying a Credential](../verification/verifying-a-credential.md).
- **The signature counts first.** A credential whose signature doesn't match the issuer is never shown as valid.
- **New emails.** All emails have a new, simpler design. Credential emails come in the issuer's name, with its logo, and show the dates and the credential ID.

### Q1 2026

- **Event QR code (self-claim at events).** Each badge now has a reusable QR code that issuers can activate for short, time-bound windows (1–60 minutes). Attendees scan and self-claim by entering their name and email — no account needed to start — on a mobile-first, org-branded claim page. Includes early-disable, a whole-QR kill switch (void / reactivate / rotate), and a per-window audit with claimant drill-down. See [Event QR Code](../organizations/event-claim-qr.md).
- **Differentiated email templates for renewals.** Renewal credential emails now use distinct subjects and copy ("Your credential has been renewed 🔄") to avoid confusing recipients with a generic "you've earned" message when they were actually receiving a renewal.
- **Revoked tagline on public profile and dashboard.** Revoked credentials now display a clear `Revoked <date>` tagline under the credential card, mirroring the existing `Expired <date>` UI for expired credentials.
- **Credential linking via supersession.** Renewing a credential now creates explicit OB3 supersession links (`supersedesCredentialId` / `supersededByCredentialId`) between the old and new credentials. Both verification pages display callouts pointing to the related credential.
- **Phase 4 of the credential renewal plan complete.** All four credential lifecycle states — expired, active time-bound, revoked, active non-expiring — are now handled correctly during issuance with appropriate UI banners and back-end behaviour.
- **Pre-issue recipient check.** The single-issue and bulk-issuance forms now run a real-time check against existing credentials for the recipient + badge combination, with coloured banners (green/blue/amber/red) and clear behaviour for each state.
- **Bulk issuance enhancements.** The bulk validation table now shows per-recipient status (new / renewal / skipped / invalid) before submission, so issuers can review exactly what will happen.
- **Documentation site launched.** This site (`docs.credentials.certdirectory.io`) is now live, built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) and deployed via GitHub Actions.

## 2025

### Earlier in 2025

- **Open Badges 3.0 issuance.** All credentials are issued as fully-signed OB3 JSON-LD with Ed25519 + `eddsa-rdfc-2022`.
- **Issuer DID documents.** Each organization publishes a `did:web` DID document at `/issuers/{slug}/did.json`.
- **Domain verification (Pro+).** Verify ownership of your organization's domain via DNS TXT record.
- **QR codes (Pro+).** Verification pages display a QR download button for paid-tier issuers.
- **Embed widgets.** Recipients of public credentials can embed a small verification widget on any web page.
- **Stripe billing.** Subscriptions for Free / Professional / Enterprise plans, with self-service upgrade and the Stripe Customer Portal for management.
- **Public organization profiles.** Each org has a public marketing-style page at `/o/{slug}` with their badge gallery.
- **Public user profiles.** Each user has a public profile at `/u/{slug}` showcasing their claimed credentials.
- **Imported credentials.** Users can import OB3 credentials from external platforms (Credly, Badgr, etc.) into their wallet.

---

## Roadmap

Things we're actively building or considering. (No commitments on dates.)

- **For Enterprise: expiry reminders, CSV export and an activity log.** Automatic emails before a credential expires, an export of all credentials, and a list of who did what, and when.
- **Outbound webhooks.** Real-time event notifications to customer-controlled URLs.
- **First-class bulk issuance API.** A dedicated `POST /api/v1/credentials/bulk` endpoint.
- **Credential revocation via v1 API.** Currently revocation is session-only.
- **JS and Python SDKs.** Wrappers around the v1 API.
- **Emails from your own domain.** Today they come from our address, in your name and with your logo.
- **OB3 JWT-VC format.** Alternative to the current Data Integrity (Ed25519 / `eddsa-rdfc-2022`) format.
- **Recipient-side public/private toggle.** Recipients controlling visibility of their own claimed credentials.

Suggestions or requests? Use **Contact us** in the [main app](https://credentials.certdirectory.io/contact).

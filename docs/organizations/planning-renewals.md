# Planning for Renewal & Re-issuance

How you set up a badge when you first create it decides what you can do later. Can the same person receive this badge more than once? Can recipients renew it when it expires? Pick the right pattern up front and everything else falls into place. Pick the wrong one and you'll be stuck working around it for months.

This page walks through the trade-offs, with concrete patterns for the two most common use cases on the platform: **meetups** and **exams/certifications**.

!!! tip "Running a meetup group? Start here."
    Most of our customers are meetup organizers, and meetups are where people get this wrong most often. Jump straight to [Meetup scenarios](#meetup-scenarios) for the exact pattern we recommend.

## How renewal behaviour works

When you create a badge, the most important choice is its **Validity**: **Does not expire** or **Expires**. It changes everything downstream.

![The two choices under Validity in the form for a badge](../images/badge-validity.png){ width=598 }

| Validity | Can the same recipient receive it more than once? | Can it be renewed? | Best for |
|---|---|---|---|
| **Does not expire** | ❌ No — the platform blocks issuing the same badge to the same recipient twice. | No renewal needed. | One-time achievements — a passed exam, a completed course, a conference attended. |
| **Expires**, for example 1 year after it is issued | ✅ Yes, but the new credential **supersedes** (replaces) the old one via Open Badges 3.0 linking. The old credential is marked "Replaced" on their profile. | Yes. You issue it again to the same person, before or after it expires. | Time-sensitive qualifications — security certs, role-based credentials, annually-renewed memberships. |

!!! note "The platform enforces this automatically"
    If you try to issue a no-expiry badge to a recipient who already has one, the form says **They already have this badge** and does not issue it. You don't have to police it yourself.

For the mechanics of the supersession UX (what recipients and organizers see), check [Renewing Credentials](renewing-credentials.md) and [Issuing Credentials](issuing-a-credential.md).

## Meetup scenarios

Meetups generate the **most re-issuance traffic** on the platform — people come back month after month, speakers return, organizers recur every year. A bad template design falls apart quickly at this volume. Here's what works.

### Attendee badges — one template per event

The tempting shortcut is to create a single "Meetup Attendee" template with no expiry and issue it for every meetup. **Don't.** Once someone has attended even one event, the platform will block you from issuing the same template to them again.

Setting an expiry date doesn't rescue you either — the *next* month's issuance would **supersede** the earlier one, so the attendee would lose their standalone proof of attending the previous event.

!!! note "About the examples below"
    We use **"CertDirectory"** throughout the examples on this page as a stand-in for your own organization or meetup group. Substitute your own name — e.g. *"YourOrg Meetup Attendee"*, page address `yourorg-meetup-attendee-april-2026`, and so on.

**Recommended pattern:**

- Use a **unique display name** for every event's attendee badge — e.g. `CertDirectory Meetup Attendee April 2026`. Note: Names are not required to be unique, but it's a good idea to use a unique name so that we can easily identify the badge by its name.
- Give each badge its own **page address**, like `certdirectory-meetup-attendee-april-2026`, `certdirectory-meetup-attendee-may-2026`, and so on. Two badges of your organization cannot have the same one. We make it from the name, so a unique name gives a unique address.
- Give each badge a **unique image** — design a base template and overlay the event's month and year. Recipients end up with a clean collage of per-event badges on their public profile.
- Under **Validity**, choose **Does not expire**. Each event's attendance is a permanent record.

For the next event, [make a copy](creating-a-badge.md#make-a-copy-of-a-badge) of the last badge, and change the name, the page address and the image.

With this pattern:

- A regular attendee can have 12+ distinct attendee badges per year, all visible on their profile.
- No "already issued" errors for returning attendees.
- Each event stays as a separate, verifiable record.

![Example: a monthly attendee badge with the event month on the image](../images/meetup-attendee-badge-example.png){ width=220 }

*Example: the image shows the month of the event.*

### Speaker badges — same pattern as attendees

Speakers who return to speak again shouldn't lose their badge from the previous event. Apply the exact same pattern:

- Shared display name such as `CertDirectory Meetup Speaker`.
- Its own page address and image per event (e.g. `certdirectory-meetup-speaker-april-2026`).
- Validity: **Does not expire**.

### Organizer & volunteer badges — yearly is usually enough

Organizer and volunteer roles are stable across a year, and the same person rarely holds the role multiple times in the same year. A **yearly template** works well here and keeps your badge list tidy.

- Name: `CertDirectory 2026 Organizer`, page address `certdirectory-2026-organizer`.
- Validity: **Does not expire**. The year is in the name. (An expiry always counts from the day you issue the credential, so it cannot be a fixed date such as 31 December.)
- The following year, make a copy: `CertDirectory 2027 Organizer`.

Recipients accumulate one organizer badge per year on their profile — a clean timeline of contributions.

## Exam & certification scenarios

### One-time achievement — no expiry

If your badge represents passing a specific exam, finishing a specific course, or attending a specific conference, **and** the content of the achievement doesn't get outdated, choose **Does not expire**. The credential becomes a permanent record.

!!! warning "Remember the one-per-recipient rule"
    A recipient can receive a badge that does not expire **only once**. That's usually exactly what you want for a one-time exam — the same exam shouldn't be taken twice, and the credential should be a permanent proof.

### Time-sensitive certification — with expiry

If your badge represents a certification whose content changes over time (e.g. a Kubernetes admin exam that gets revised every two years, or an annual workplace-safety recertification), choose **Expires** and enter how long it is valid, for example 2 years.

Then:

- Recipients can retake the updated exam and earn a fresh credential.
- The fresh credential automatically **supersedes** the old one, with a linked chain visible on the verification page.
- Employers verifying the credential can see both the current credential and the full history.

## Quick decision helper

Still unsure? Ask yourself these questions in order:

1. **Can the same person legitimately earn this more than once?**
    - *Yes* → choose **Expires** (with supersession) **or** create a separate template per instance (the attendee pattern).
    - *No* → choose **Does not expire**.
2. **If they can earn it multiple times, is each earning a distinct event?**
    - *Yes, distinct events (meetups, conferences)* → follow the attendee pattern: one badge per event, each with its own page address and image.
    - *No, it's the same qualification being renewed* → use a single badge that expires.
3. **Does the content become outdated over time?**
    - *Yes* → choose **Expires**. Everyone who checks the credential then sees when it is out of date.
    - *No* → choose **Does not expire**; no renewals needed.

## Changing your mind later

Badge templates are **deliberately strict** about what can be edited. This way a badge always says the same as the signed credentials that people hold.

### Before any credential is issued

You can edit everything, including the validity, *except* the badge's **name** and **page address**. Those two are always locked so that a template can't be silently repurposed to mean something different, and so that public URLs don't change underneath anyone.

### After the first credential is issued

Once the template has been used to issue **even one credential**, almost everything becomes immutable:

| Field | After first issuance | Why |
|---|---|---|
| **Name** | 🔒 Locked | Prevents silent repurposing. |
| **Page address** | 🔒 Locked | Preserves existing public URLs like `/o/{org-slug}/badges/{badge-slug}`. |
| **Image** | 🔒 Locked | Part of the signed OB3 credential payload. |
| **Description** | 🔒 Locked | Part of the signed OB3 credential payload. |
| **Earning criteria** | 🔒 Locked | Part of the signed OB3 credential payload. |
| **Skills** | 🔒 Locked | Part of the signed OB3 credential payload. |
| **Validity** | 🔒 Locked | Protects the expiry terms of existing credentials. |
| **More information** | ✅ Editable | Not part of any signed credential. It is only a link on the public pages. |

!!! info "Why the lock exists"
    Each credential is signed when you issue it, together with the name, image, description, criteria and skills of the badge. A signed credential cannot change.

    If the badge could change later, its page would say something else than the credentials that people already hold. The lock makes sure that they always say the same.

### If you realise a template is set up wrong

[Make a copy](creating-a-badge.md#make-a-copy-of-a-badge) of the badge, change what is wrong, and [deactivate the old one](creating-a-badge.md#deactivate-a-badge). Nobody can issue the old badge any more, and the credentials that people already have stay valid.

This is also why the meetup patterns above use one badge per event: each badge can stay as it is.

## Next

- [Creating a Badge](creating-a-badge.md) — the mechanics of the form itself.
- [Issuing Credentials](issuing-a-credential.md) — what the pre-issue recipient check looks like.
- [Renewing Credentials](renewing-credentials.md) — what recipients see when they renew.

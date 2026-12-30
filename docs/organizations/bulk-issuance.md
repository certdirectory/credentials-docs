# Bulk Issuance

Issue one badge to many people from a file. We check the file first, and you see who gets a credential before anything is issued.

!!! info "Part of Professional and Enterprise"
    One file can have up to 1,000 people on **Professional**, and up to 10,000 on **Enterprise**. On the Free plan you can [issue one at a time](issuing-a-credential.md), or let people [claim at an event](event-claim-qr.md).

## Before you start

- Your organization is **approved**, and has a [signing key](creating-an-organization.md).
- It has at least one active [badge](creating-a-badge.md).
- Your role is **Owner**, **Admin** or **Issuer**.

When something is missing, the page says what it is.

## The file

A CSV file with one person on each line:

```csv
name,email,evidence
Maya Fernando,maya@example.com,https://example.com/projects/maya
Tom Okafor,tom@example.com,
```

| Column | What to enter |
|---|---|
| **name** | The name on the credential. |
| **email** | We send the credential to this address, and they need it to claim it. |
| **evidence** (optional) | A link to what this person made or passed. It must start with `https://` or `http://`. Everyone who sees the credential can open it. |

- The first line has the headings. The order of the columns does not matter, and we ignore other columns.
- The file can be up to 5 MB. Commas, semicolons and tabs between the columns all work.
- **From Excel:** choose **Save as**, then **CSV UTF-8**.
- **From Google Sheets:** choose **File**, **Download**, then **Comma Separated Values (.csv)**.

**Download template** on the page gives you a file to start from.

## Issue to everyone in a file

### 1. Upload the file

Open **Credentials** and click **Bulk issue**. You can also start on the page of a badge, and the badge is already chosen.

![The first step of a bulk issue, with the badge, the file and an example](../images/bulk-form.png)

1. Choose the **badge**.
2. Choose the **file**, or drop it on the page.
3. Decide if the credentials are **public**. It is the same for everyone in the file. See [Public vs private](issuing-a-credential.md#public-vs-private).
4. Click **Check the file**. Nothing is issued yet.

### 2. Review the people

![The second step, with the people who need a correction, who have the badge already, and who get it](../images/bulk-review.png)

| List | Who is in it |
|---|---|
| **Need a correction** | People with a mistake in their line. We leave them out unless you correct them here. |
| **Already have it** | People whose credential of this badge is still valid. We leave them out, unless you [renew them](#renew-people-who-still-have-a-valid-credential). |
| **Will be issued** | Everyone who gets a credential now. **New** is their first one. **Renewal** replaces one that has expired or that you revoked. |

**To correct a mistake**, click **Edit** and change the name, the address or the link. You do not need a new file. When we know which address they probably meant, such as `gmail.com` for `gmial.com`, click it to use it.

| The page says | What to do |
|---|---|
| **The name is missing**, **The email address is missing** | Add it. |
| **This is not an email address** | Correct the address. |
| **We cannot send email to** a domain | The address has a typing mistake, or its domain cannot get email. |
| **This address is in the file twice** | Nothing, if it is the same person: they get one credential, with the name from the first line. If it is someone else, enter their address. |
| **The evidence link must start with https://** | Enter the whole link. |

Below **New** or **Renewal** it can say **We cannot email this address**. An earlier email to this person bounced or was marked as spam. They get a credential, and you send them the link yourself.

### 3. Issue and send

Check the names, and then click **Issue**. The button says how many credentials it issues. You cannot change a name afterward.

Each person gets their email as soon as their credential is signed. We send up to ten emails a second, so 1,000 people take about two minutes or more. You can close the page, and it goes on without you.

## Renew people who still have a valid credential

If the badge expires, you can renew everyone in the file before their credentials run out. In the box **Already have it**, tick **Renew these people too** above the names.

The new credential replaces the one they have, which is then no longer valid. See [Renewing Credentials](renewing-credentials.md).

When the badge never expires, this choice is not there. Each person can receive such a badge once.

## The result

![The page of a finished bulk issue, with one email that was not delivered](../images/bulk-result.png)

Every bulk issue has its own page. You find it again under **Earlier bulk issues** on the **Bulk issue** page, together with who issued it and when.

- **View these credentials** opens your [list of credentials](managing-credentials.md) with only these people.
- **Emails that were not delivered** lists the people who may not know about their credential. Owners and admins can click [Issue to another address](issuing-a-credential.md#issue-to-another-address). Issuers can open the credential and send the link.
- **Try these again** appears when something went wrong on our side with some of the people. They did not get a credential or an email yet, and an older credential of theirs did not change.
- **We left out** counts the people who got nothing because they have the badge already, are in another bulk issue that is still running, or cannot get email.

If the page says **we did not send emails**, emails are turned off for your organization. Open the credentials, copy the links and send them yourself.

## Recipients this month

Each email address counts once a month, in the same way as when you [issue one at a time](issuing-a-credential.md#quota). The review step says how many of your recipients the file takes.

If the file needs more recipients than you have left, you cannot start it, and nobody gets a credential. Choose a file with fewer new people, or wait until the next month.

## API alternative

There is no bulk endpoint yet. To automate it, call the [Credentials API](../api/credentials.md) once for each person, and stay below its [rate limit](../api/rate-limits.md).

## Next

- [Issuing Credentials](issuing-a-credential.md)
- [Event QR Code](event-claim-qr.md): people at your event claim the badge themselves.
- [Managing Credentials](managing-credentials.md)
- [Renewing Credentials](renewing-credentials.md)

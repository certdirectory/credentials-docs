# Members & Roles

**Team** in the menu of your organization shows who can work in it, and what each role can do. Owners and admins invite people here, and owners also change roles.

![The team of an organization, with its members and an invitation](../images/team-page.png)

## Roles

| Role | Typical use |
|---|---|
| **Owner** | Controls everything, including the team, API keys and the plan. |
| **Admin** | Runs the organization from day to day: badges, credentials and invitations. |
| **Issuer** | Creates badges and issues credentials. |
| **Viewer** | Sees the badges, credentials, analytics and members, but cannot change anything. |

## What each role can do

| Action | Owner | Admin | Issuer | Viewer |
|---|:-:|:-:|:-:|:-:|
| View badges, credentials, [analytics](analytics.md) and the members | ✅ | ✅ | ✅ | ✅ |
| Create badges and upload their images | ✅ | ✅ | ✅ | – |
| Edit, copy and deactivate badges | ✅ | ✅ | – | – |
| Issue credentials, one at a time or in bulk | ✅ | ✅ | ✅ | – |
| Use the [event QR code](event-claim-qr.md) of a badge | ✅ | ✅ | ✅ | – |
| [Issue to another address](issuing-a-credential.md#issue-to-another-address) when an email did not arrive | ✅ | ✅ | – | – |
| Revoke credentials | ✅ | ✅ | – | – |
| Change the logo, the description and the [contact email](overview-and-settings.md#contact-email) | ✅ | ✅ | – | – |
| Send a rejected organization for review again | ✅ | ✅ | – | – |
| Invite admins, issuers and viewers | ✅ | ✅ | – | – |
| Remove issuers and viewers | ✅ | ✅ | – | – |
| Invite owners | ✅ | – | – | – |
| Remove admins and other owners | ✅ | – | – | – |
| [Change roles](#change-a-role) and [hand over](#hand-over-the-organization) the organization | ✅ | – | – | – |
| Manage API keys, domain verification and the plan | ✅ | – | – | – |
| [Leave](#leave-an-organization) the organization | ✅* | ✅ | ✅ | ✅ |

*An owner can leave when at least one other owner has joined.

## Invite someone

You can invite people once we have approved your organization. Until then the **Team** page has no **Invite member** button.

1. Open **Team** and click **Invite member**.
2. Enter their **email address** and choose a **role**.
3. Click **Send invitation**.

If the address has a typing mistake, such as `gmial.com`, the page asks "Do you mean …" and nothing is sent. Click the right address to use it.

They get an email, and you see the address under **Invitations** until they accept. Issuers and viewers don't see the invitations.

### Send an invitation again

After a day, **Send again** appears beside the invitation. You can use it once a day.

### How many invitations you can send

An organization can send 100 invitations a day, and 3 a day to the same address. **Send again** counts too.

If the invitation says **Not delivered**, an earlier email to this address did not arrive, so we no longer send to it. Check the address, click **Cancel invitation**, then invite them again with the right one.

### Cancel an invitation

Click **Cancel invitation** and confirm. They can no longer accept it, and we don't email them about it. To give an invited person another role, cancel the invitation and invite them again.

## Accept an invitation

The person you invited:

1. Signs in with the address that got the invitation. Someone who is new creates an account with this address and confirms it first.
2. Sees "Acme Academy invited you" and the role on the **Dashboard**.
3. Clicks **Accept invitation** or **Decline**.

They can open the organization once they have accepted. It is then under **Your organisations** on their dashboard, and they are in the list of members. Someone who declined can only join if you invite them again.

## Change a role

Only owners can do this, and only for someone who has joined.

1. Click **Change role** beside the member.
2. Choose the new role.
3. Click **Change role**. We email them about it.

### Make someone an owner

![Choosing "Owner" shows a warning before the change](../images/team-change-role.png){ width="420" }

Choose **Owner** and click **Make owner**. **You cannot change this back:** nobody can change the role of an owner. Another owner can only remove them.

### Hand over the organization

When every place for an owner in your plan is taken, the button says **Hand over** instead. On the Free plan this is always so, because it has one owner. The person you choose then takes your place, and **you become an admin**. Only an owner can make you an owner again.

## Owners in each plan

| Plan | Owners |
|---|---|
| **Free** | 1 |
| **Professional** | 2 |
| **Enterprise** | Unlimited |

An owner who is only invited takes a place too. The list of members shows how many places are taken. There is no limit on admins, issuers and viewers.

## Remove someone

Click **Remove** beside the member and confirm. They can no longer open the organization, and we email them. The badges and credentials that they made stay.

- Owners can remove everyone else, also other owners.
- Admins can remove issuers and viewers.

If their own address is the [contact email](overview-and-settings.md#contact-email) of your organization, we stop sending replies there. Add another one in **Settings**.

When you remove an owner, your API keys keep working, and the owner may have a copy. [Replace each key](../api/authentication.md#replace-a-key) that they should not use, then revoke the old one: it works for another 24 hours after you replace it.

## Leave an organization

Click **Leave** in your own row and confirm. You can only come back if someone invites you again. Credentials that you earned stay yours.

If you are the only owner, make someone else an owner first, or [hand over](#hand-over-the-organization) the organization. If the other owner is only invited, wait until they accept. To close an organization, [contact us](https://credentials.certdirectory.io/contact).

## Emails about the team

We email someone when:

- they are **invited**
- their **role changes**, or they **become an owner**
- they are **removed**
- another **owner leaves** (to the owners who stay).

These emails come from us, not from your organization's address.

## Next

- [Billing & Plans](billing.md)
- [API Keys](../api/authentication.md)

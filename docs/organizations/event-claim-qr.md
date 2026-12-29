# Event QR Code

People at your event scan a QR code with their phone and claim the badge themselves. You don't need to collect names and email addresses, and they don't need an account to start.

Each badge has one QR code. It stays the same at every event, but it only works while you have **opened claiming**. A photo of your slide is of no use after the event.

!!! info "On every plan"
    Event QR codes work on every plan. Everyone who claims counts as one of your [recipients this month](billing.md), like a credential that you issue yourself.

## When to use it

- **Workshops, meetups and talks:** show the code on the last slide and open claiming for 10 or 15 minutes.
- **Booths and training days:** use the same code all day, and open claiming for each group.
- **Online events:** put the link in the chat while claiming is open.

## Before you start

- Your organization is **approved** and has a [signing key](creating-an-organization.md#create-your-signing-key).
- The badge is **active**.
- Your role is **Owner**, **Admin** or **Issuer**.
- Your plan has enough recipients left this month. The page tells you when there are only a few left.

If something is missing, the page says what to do first.

## Run an event

1. Click **Badges** in the menu of your organization, and open the badge.
2. Click **Event QR code**.
3. The first time, click **Create QR code**.
4. Show the code: click **Full screen** for a projector, or **Download** for a slide or a poster. **Copy link** copies the address behind the code.
5. When it is time, choose how long under **Open for**, and click **Open claiming**. You can choose 5 to 60 minutes.

![The event QR code of a badge while claiming is open](../images/event-qr-code.png)

While claiming is open, you see the time left and how many people have claimed. Both change by themselves.

Claiming closes by itself when the time is over. To stop earlier, click **Close now**. You can open it again at any time, with the same code.

!!! tip "Try it before the event"
    Open claiming for 5 minutes, show the full screen on the projector, and scan the code from the back of the room. If your phone shows the form, it works. You don't need to send it.

### Full screen

**Full screen** shows the badge, a large code and the time left. The code fades while claiming is closed, and the screen says so.

![The QR code in full screen, for the people in the room](../images/event-qr-code-full-screen.png)

You can open claiming on your phone while the laptop shows the full screen. The laptop follows within about 15 seconds. To leave, click **Exit full screen** or press Escape.

## What people see on their phone

1. They scan the code and see the badge, your logo, and until when they can claim.
2. They enter their **full name** and **email**, and tap **Claim badge**.
3. They can open the credential straight away with **View your credential**, and they get the same email as for any other credential. To add it to their profile or to LinkedIn, they sign in with that email address.

![The page that people see on their phone while claiming is open](../images/event-claim-phone.png){ width=300 }

If claiming isn't open, the page says so. They don't need to scan again: the form appears by itself, within a minute after you open claiming.

### When something is different

| What happens | What they see |
|---|---|
| The email address has a typing mistake, such as `gmial.com` | "We cannot send email to gmial.com", and for common mistakes also the address that they probably mean. Nothing is issued until they correct it. |
| They already have the badge | "You already have this badge". They don't get a second one. The page tells them to look for the link in their email. |
| They have the badge, but it has **expired** | They get a new one that [renews](renewing-credentials.md) the old one. |
| You **revoked** their credential | They get a new one. |
| They scan again on the same phone, on the same day | "You have claimed this badge", with the link to their credential. |
| Several people use one phone or tablet | **Claim for someone else** opens an empty form, while claiming is open. |
| No email can go out to them | The page says so, and has a **Copy link** button to save the link. |
| Their internet connection fails | The page says so, and what they typed stays. They can safely try again: nobody gets the badge twice. |

## See who claimed

**Sessions** lists every time you opened claiming: when, for how long, and how many people claimed. Click **View people** to see them in your [list of credentials](managing-credentials.md#people-who-claimed-at-an-event).

The sessions of an [inactive badge](creating-a-badge.md#deactivate-a-badge) stay there too. Open the badge and click **See the event sessions**.

## Replace or turn off the code

You find both under **Change the code**.

| Choice | What it does | When to use it |
|---|---|---|
| **Turn off** | Nobody can claim with the code until you click **Turn on**. The code stays the same. | You don't want to use it for now. |
| **Replace** | You get a new code. The old one stops working for good, also on slides and posters. | The link was shared with people who should not have it. |

If claiming is open, both close it. People who already claimed keep their credentials.

Between events you don't need to do anything. Closed is enough: nobody can claim until you open claiming again.

## Common questions

**Can I give people more time?**
Yes. Wait until claiming closes, or close it, and open it again. The code stays the same. It becomes a second session in the list.

**Can everyone claim at the same time?**
Yes, a whole room can, also on the same Wi-Fi. If someone in a very large room reads "Many people are claiming now", they can try again a minute later.

**Do you count how many people scan the code?**
No, only how many people claimed.

**Who can claim?**
Anyone who has the code or the link while claiming is open. Open it only for as long as you need.

**Can two colleagues work with the same code?**
Yes. Both see the same page, and only one session can be open at a time.

**What happens when we reach the limit of our plan?**
New people cannot claim until the 1st of the next month, and the page tells them that you have reached your limit. People who already got a credential from you this month still can.

## Next

- [Managing Credentials](managing-credentials.md)
- [Issuing Credentials](issuing-a-credential.md)
- [Planning for Renewal & Re-issuance](planning-renewals.md): one badge for each event

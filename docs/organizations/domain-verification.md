# Domain Verification

Anyone can type a name. The **Verified issuer** mark shows that you own the website behind it. To get it, you add one record to the DNS settings of your domain, and we check it once.

![The three steps to verify a domain](../images/domain-verification.png)

People see the mark beside your name:

- on your public page
- on every credential and badge
- in our [list of customers](https://credentials.certdirectory.io/customers), where verified organizations come first

Your credentials are valid with or without the mark.

!!! info "Plans"
    Domain verification is part of the **Professional** and **Enterprise** plans. A mark that you already have [stays when your plan ends](#when-your-plan-ends).

Only **owners** can verify the domain or remove the mark.

## Verify your domain

We verify the domain of the **website** that you entered when you created the organization. [Nobody can change it later](overview-and-settings.md#name-and-website).

1. Open your organization, click **Settings**, and then **Verify your domain**.
2. Open the **DNS settings** of your domain. You find them where you bought it, for example at GoDaddy or Namecheap. If we recognize the provider, the page names it.
3. Add a new record. Copy the name and the value from the page, and leave your other records as they are.

    | Field | What to enter |
    |---|---|
    | **Type** | `TXT` |
    | **Name** (or Host) | `_certdirectory`, or [a longer name](#your-website-is-on-a-subdomain) for a website on a subdomain |
    | **Value** | The text from the page. It starts with `certdirectory-verify=` |
    | **TTL** | Leave it as it is |

4. Click **Check the record**.

The record doesn't change your website or your email. The value stays the same, so you can close the page and come back later.

**Does someone else look after your domain?** Click **Copy as a message** and send them the text. It has everything they need.

### Your website is on a subdomain

For a website such as `academy.acme.example`, the DNS settings are usually those of `acme.example`, and the record has a longer name. Copy it from the page:

| Your website | Name of the record |
|---|---|
| `acme.example` or `www.acme.example` | `_certdirectory` |
| `academy.acme.example` | `_certdirectory.academy` |

Most providers add your domain to the name by themselves. Enter the full name, such as `_certdirectory.academy.acme.example`, only if yours asks for it.

!!! note "Addresses on a platform"
    An address that belongs to a platform, such as `acme.wordpress.com`, can't be verified, because only the platform can change its DNS settings.

## If the check doesn't find the record

| The page says | What to do |
|---|---|
| **We cannot see the record yet** | A new record usually works within a few minutes. With some providers it takes up to 48 hours. If it takes longer than you expect, compare the name and the value with the page. |
| **The record has a different value** | The page shows what we found. Copy the value again. If you have just corrected it, wait a few minutes. |
| **The DNS servers of your domain did not answer** | Try again in a few minutes. If it stays like this, ask your DNS provider. |
| **Another organisation has already verified this domain** | One domain belongs to one organization. If it is yours, [contact us](https://credentials.certdirectory.io/contact). |

To look at the record yourself, use this command with your own domain:

```bash
dig +short TXT _certdirectory.acme.example
```

If the answer is empty, check that the domain is not in the name twice, as in `_certdirectory.acme.example.acme.example`. Enter the short name from the page instead.

## After that

![The page of a verified domain](../images/domain-verified.png)

The mark appears at once. There is nothing more to do: we don't check the domain again, so you can keep the record or delete it.

### Remove the mark

1. Open **Settings** and click **Manage** beside your domain.
2. Click **Remove the mark** and confirm.

Your credentials stay valid. On Professional and Enterprise you can verify the domain again at any time, with the same record.

### When your plan ends

The mark stays when a paid plan ends. If you remove it on the Free plan, you need Professional to get it back.

!!! note "Moving to another domain"
    The website of an organization is fixed, so you can't verify another domain for it. If you move to a new domain, create a new organization with the new address. The credentials that you have issued stay valid.

## Next

- [Overview & Settings](overview-and-settings.md)
- [Billing & Plans](billing.md)
- [Issuing Credentials](issuing-a-credential.md)

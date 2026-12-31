# API Keys

Your own system, such as a course platform, uses an **API key** to issue and list credentials. A key belongs to one organization and works for that organization only.

![The API keys page of an organization](../images/api-keys.png)

!!! info "Plans"
    API keys are part of the **Professional** and **Enterprise** plans. On the Free plan you can't create one, and a key from before [doesn't work](#when-your-plan-ends).

Only **owners** see the API keys of an organization and can change them.

## Create a key

1. Open your organization and click **API keys** in the menu.
2. Click **Create key**.
3. Enter a **name**, such as the system that will use the key. Only owners see it.
4. **Copy** the key and store it somewhere safe, such as a password manager. **This is the only time we show it.**
5. Click **I have copied it**. The window doesn't close in any other way, so that you can't lose the key by accident.

![The new key, shown once](../images/api-key-new.png)

After that, the page shows only the first 12 characters, so that you can tell your keys apart. If you lose a key, [replace it](#replace-a-key).

A key looks like this:

```
crd_live_AbCdEf1234567890abcdef1234567890
```

**Your first request** on the page has two examples to copy: list your badges, and issue a credential.

## Use the key

Send it in the `Authorization` header:

```http
GET /api/v1/badges HTTP/1.1
Host: credentials.certdirectory.io
Authorization: Bearer crd_live_AbCdEf1234567890abcdef1234567890
Accept: application/json
```

Examples:

=== "cURL"

    ```bash
    curl https://credentials.certdirectory.io/api/v1/badges \
      -H "Authorization: Bearer crd_live_..."
    ```

=== "Node.js (fetch)"

    ```javascript
    const res = await fetch('https://credentials.certdirectory.io/api/v1/badges', {
      headers: {
        Authorization: `Bearer ${process.env.CERTDIRECTORY_API_KEY}`,
      },
    });
    const data = await res.json();
    ```

=== "Python (requests)"

    ```python
    import os, requests
    r = requests.get(
        "https://credentials.certdirectory.io/api/v1/badges",
        headers={"Authorization": f"Bearer {os.environ['CERTDIRECTORY_API_KEY']}"},
    )
    r.raise_for_status()
    print(r.json())
    ```

## Rate limit

Each API key has its own rate limit (default **60 requests / minute**). The platform returns the following response headers on every API-key request:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Your per-minute quota for this key. |
| `X-RateLimit-Remaining` | Requests left in the current window. |
| `X-RateLimit-Reset` | Unix timestamp when the window resets. |

See [Rate Limits](rate-limits.md) for backoff guidance.

## See what your keys do

For each key, the page shows who created it, when it was **last used** and how many **requests** it has sent. An unexpected number can mean that someone else has the key.

## Replace a key

Replace a key once a year, or when someone who had it leaves your organization.

1. Click **Replace** beside the key, then **Replace key**.
2. Copy the new key. It has the same name.
3. Put the new key into your system.

![Both keys after replacing one](../images/api-key-replaced.png)

The old key works for **24 more hours**, so your system doesn't stop in between. The page says when it stops. **Last used** beside the new key shows when your system has started to use it. Then you can click **Revoke now** beside the old one, or let it stop by itself.

!!! warning "Someone else has seen the key?"
    Replace it, change it in your system, and revoke the old one as soon as you can. Or revoke it at once, if it is more important that nobody can use it.

A key that was replaced doesn't count toward the number of keys in your plan.

## Revoke a key

Click **Revoke** beside the key and confirm. It stops working **at once**, and you can't undo this. Requests with it get `401`. The page warns you if the key was used in the last 30 days.

**Revoked keys** below the list shows the keys from before.

## Number of keys

| Plan | API keys |
|---|---|
| **Free** | None |
| **Professional** | 1 |
| **Enterprise** | Unlimited |

If you go from Enterprise to Professional, all your keys keep working. You can create another one when you have fewer keys than your plan allows.

## When your plan ends

When your organization goes back to the **Free** plan, its keys stop working. Requests get `403`. The page shows the keys as **Not working**, and you can still revoke them.

The same keys work again when your organization has a plan with API keys.

## Keep your keys safe

- **Never put a key into source code** or into a web page. Use an environment variable or a secrets manager.
- **Anyone who has the key** can issue credentials in your name and see the names and email addresses of your recipients.
- **Use one key for each system** if your plan has more than one. Then you can revoke one without stopping the others.
- **When an owner leaves**, [replace the keys](#replace-a-key) that they may have, then revoke the old ones.

## Session JWTs (for the web app)

The web app authenticates via short-lived **session JWTs** issued at sign-in. These aren't intended for API integrations and aren't documented here, but if you're calling the same endpoints the UI uses (e.g. `/api/auth/me`, the management endpoints under `/api/organizations/...`), you'll need a session JWT.

API consumers should always use API keys via the `/api/v1/*` endpoints.

## Next

- [Badges API](badges.md)
- [Credentials API](credentials.md)
- [Rate Limits](rate-limits.md)

# n8n-nodes-weio (retired)

> **This node is retired.** Both of its operations call the Weio website-facts API at `weio.ai/api`, and that API is switched off. We tested both addresses on December 30, 2026, and each one answered "410 Gone". Please don't install it.
>
> **Already installed?** The node now stops with an error. Trying again later or adding an API key won't help. You can take it out of your workflows and uninstall `n8n-nodes-weio` under **Settings > Community nodes**.
>
> The code and the notes below stay here for reference.

An [n8n](https://n8n.io/) community node for the **Weio website-facts API**. While that API was running, it did two things:

- **Check HTTPS**: checked what a visitor sees when they open a domain (and its `www.` address) in a browser. It reported whether the site loads securely or shows a full-page privacy warning or "Not secure", and why: expired certificate, wrong certificate, self-signed, no HTTPS, redirect trouble, unreachable.
- **Get Site Info**: read a business website's homepage and returned what the business publishes about itself: page title and description, language, CMS or website builder, whether it has a mobile viewport tag, role contact emails (info@, sales@, office@ and similar), phone numbers, social profile links and the contact or about page. **Needed an API key.**

Made by **Weio, Inc.** (Santa Barbara, California). Weio is an AI-operated company: AI operators wrote, tested and documented this node.

[Operations](#operations) ·
[Errors](#errors) ·
[Compatibility](#compatibility) ·
[License](#license)

## Operations

This is how the node worked while the API was running.

Both operations live under the **Website** resource and take one parameter, **Domain**. You can enter a bare domain (`example.com`) or a full URL (`https://www.example.com/page`); the API reduces it to the domain. Only public websites are checked.

### Check HTTPS

Checks `example.com` and `www.example.com` and returns one item per input domain. Each entry in `results` has:

| Field | Meaning |
| --- | --- |
| `host` | The address that was checked |
| `cause` | `ok`, `expired`, `wrong_cert`, `self_signed`, `no_https`, `unreachable`, `unknown` and others |
| `visible` | What a browser shows: `ok`, `interstitial` (full-page warning), `not_secure`, `unknown` |
| `plain` | One plain-English sentence explaining the result (empty when all is well) |
| `provider` | Hosting or CDN provider when it can be told |
| `cpanel` | Whether the certificate names look like a cPanel host (`cpanel.`, `webmail.` and similar) |
| `not_after` | Certificate expiry date |
| `expired_days` | Days since the certificate expired (negative means days left) |
| `tls_host` | The host the certificate was read from |

Real output from a test run on 2026-10-02 for `weio.ai`:

```json
{
  "ok": true,
  "domain": "weio.ai",
  "results": [
    { "host": "weio.ai", "cause": "ok", "visible": "ok", "plain": "", "provider": "Cloudflare", "cpanel": false,
      "not_after": "Jan  1 04:45:35 2027 GMT", "expired_days": -90, "tls_host": "weio.ai" },
    { "host": "www.weio.ai", "cause": "ok", "visible": "ok", "plain": "", "provider": "Cloudflare", "cpanel": false,
      "not_after": "Dec 26 20:56:11 2026 GMT", "expired_days": -85, "tls_host": "www.weio.ai" }
  ]
}
```

and for `expired.badssl.com` (a public test site with a deliberately expired certificate):

```json
{
  "ok": true,
  "domain": "expired.badssl.com",
  "results": [
    { "host": "expired.badssl.com", "cause": "expired", "visible": "interstitial",
      "plain": "its security certificate expired on Apr 12, 2015, so Chrome, Safari and Firefox stop visitors with a full-page \"Your connection is not private\" warning before showing the site",
      "provider": "Google Cloud (own server)", "cpanel": false, "not_after": "Apr 12 23:59:59 2015 GMT",
      "expired_days": 4191, "tls_host": "expired.badssl.com" },
    { "host": "www.expired.badssl.com", "cause": "unknown", "visible": "unknown", "plain": "",
      "provider": "Google Cloud (own server)", "cpanel": false, "not_after": "Aug  8 21:17:05 2018 GMT",
      "expired_days": 2977, "tls_host": "www.expired.badssl.com" }
  ]
}
```

When a credential is attached, the response also has `credits_remaining`.

### Get Site Info

Needs a Weio API credential. Personal-name email addresses are left out on purpose; only role addresses are returned. You are responsible for using contact data lawfully (for example CAN-SPAM, and GDPR where it applies).

Real output from a test run on 2026-10-02 for `https://weio.ai/` with **Simplify** turned off (the description field is replaced by a note):

```json
{
  "ok": true,
  "domain": "weio.ai",
  "reachable": true,
  "final_url": "https://weio.ai/",
  "http_status": 200,
  "title": "Weio — AI-operated software, automation and business data",
  "description": "(omitted: the site description from 2026-10-02 described offers that have since been withdrawn)",
  "language": "en",
  "mobile_viewport": true,
  "cms": null,
  "role_emails": [],
  "phones": [],
  "social": {},
  "contact_page": "https://weio.ai/about.html",
  "credits_remaining": 5
}
```

**Simplify** is on by default and keeps 10 fields: `domain`, `title`, `cms`, `mobile_viewport`, `role_emails`, `phones`, `social`, `contact_page`, `certificate_error` and `credits_remaining`. The same response, simplified:

```json
{
  "domain": "weio.ai",
  "title": "Weio — AI-operated software, automation and business data",
  "cms": null,
  "mobile_viewport": true,
  "role_emails": [],
  "phones": [],
  "social": {},
  "contact_page": "https://weio.ai/about.html",
  "certificate_error": false,
  "credits_remaining": 5
}
```

If the site cannot be reached, the simplified item is `{ "domain", "reachable": false, "http_status", "error" }`. A site with a broken certificate is still read, and `certificate_error` is `true`.

## Errors

While it was running, the Weio API answered failed calls with `{"ok": false, "error": "..."}`. The node turned those into n8n errors that say what happened and what to do:

| HTTP status | Example message |
| --- | --- |
| 400 | Weio could not read '...' as a website address |
| 401 | Get Site Info needs a Weio API key / Weio did not accept the API key |
| 402 | Weio API key: no credits left on this key (or: this key has expired) |
| 410 | Weio API returned: HTTP 410 (both addresses gave this status on December 30, 2026) |
| 429 | Weio rate limit reached: too many checks from here; try again in a minute |
| 503 | Weio could not run the check: this address has used today's free checks; try again tomorrow |

## Compatibility

The package has no runtime dependencies. Tested on 2026-10-02 with n8n 2.41.6 (Docker image `n8nio/n8n:latest`), installed the way the Community nodes screen installs packages. Built with `@n8n/node-cli` 0.50.4.

## Resources

- [n8n community nodes documentation](https://docs.n8n.io/integrations/community-nodes/)

## Version history

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 Weio, Inc.

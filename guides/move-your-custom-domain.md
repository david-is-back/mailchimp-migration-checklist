# Move Your Custom Domain Away from Mailchimp

"Custom domain" means two different things in a Mailchimp migration, and they move in different ways:

1. **Your authenticated sending domain** — the SPF and DKIM records that let Mailchimp send email as `you@yourdomain.com`. Almost every Mailchimp account that sends from its own domain has this. This is the one that affects deliverability.
2. **A custom domain on Mailchimp-hosted pages** — if you connected a domain or subdomain to Mailchimp landing pages or a Mailchimp website. Only some accounts have this.

The golden rule for both: **set everything up on the new platform first, and remove the Mailchimp side last.**

> Mailchimp's interface and DNS record names may change over time — verify the current values in your account and with your new platform.

## Part 1: Re-authenticate your sending domain

Your SPF/DKIM authentication with Mailchimp is tied to Mailchimp's sending infrastructure. It does not transfer. On the new platform you authenticate fresh, with new records — and this must be done **before** your first real send, not after.

### Before you touch anything

- [ ] Log in to your DNS provider (Cloudflare, Namecheap, GoDaddy, your registrar) and screenshot all current records, including the Mailchimp CNAME/TXT entries for DKIM and any SPF include.
- [ ] Confirm who controls the DNS. If someone else set it up years ago, find the login now, not on migration day.
- [ ] Identify which records are Mailchimp's (they typically reference Mailchimp's sending infrastructure in the value) versus records used by your regular email (Google Workspace, Microsoft 365, etc.). You will keep the latter untouched.

### Add the new platform's authentication

- [ ] In the new platform, start its custom sending domain / domain authentication flow and note the exact DNS records it asks for (usually DKIM CNAMEs or TXT records, sometimes an SPF include and a return-path/tracking CNAME).
- [ ] Add the new records **alongside** the Mailchimp ones — sending-domain records for different services generally coexist without conflict, with one exception: a domain can only have **one SPF record**. If both platforms need an SPF include, merge them into a single TXT record rather than creating a second one.
- [ ] Complete the platform's verification and confirm it shows the domain as authenticated.
- [ ] Set up DMARC if you have not already — see the [deliverability checklist](deliverability-checklist.md) for the walkthrough.

### Remove the Mailchimp records — later

- [ ] Keep Mailchimp's DNS records in place as long as you might still send from Mailchimp (final announcement, automations finishing their last cohort).
- [ ] Once you have fully stopped sending from Mailchimp and the post-migration audit is done, remove Mailchimp's DKIM records and its SPF include (keeping the SPF record itself valid for your remaining senders).
- [ ] There is no urgency — leftover records are untidy, not harmful. Removing them too early, while Mailchimp still sends for you, breaks authentication on those sends.

## Part 2: Move a domain pointing at Mailchimp-hosted pages

Skip this part if no domain or subdomain of yours points at Mailchimp landing pages or a Mailchimp website.

- [ ] List every Mailchimp-hosted page the domain serves, and everything that links to those pages (ads, social posts, QR codes) — your [automation inventory](../templates/automation-inventory.md) work should already have this.
- [ ] Build the replacement pages first — on the new platform, your website, or a page builder.
- [ ] Lower the DNS **TTL** on the relevant records to something short (300–600 seconds) a day or two before the switch, if your provider allows it. Low TTL means the change propagates fast — and can be rolled back fast.
- [ ] Add the domain to the new platform (or your website host) and note the records it requires — usually a CNAME, sometimes A records for a root domain.
- [ ] Pick a low-traffic moment and update the records to point at the new destination.
- [ ] Wait for SSL to be issued and verify `https://` loads without warnings.
- [ ] Test every page and form on the repointed domain, including from a second network (phone on cellular) to rule out DNS caching.
- [ ] Set up redirects if the URL paths changed, so old links land somewhere useful.
- [ ] Monitor propagation for 24–48 hours, then raise the TTL back to a normal value.

If your landing pages lived on Mailchimp's own domains (no custom domain), you cannot redirect those URLs — Mailchimp controls them. Rebuild the pages at a new URL and update every link you control.

## Update links everywhere else

- [ ] Social media bios (X/Twitter, LinkedIn, Instagram, Bluesky, YouTube)
- [ ] Link-in-bio pages
- [ ] Email signature
- [ ] Your personal or company website (especially embedded signup forms — see [Rebuild Your Mailchimp Automations and Forms](rebuild-automations-and-forms.md))
- [ ] Running ads pointing at Mailchimp-hosted landing pages
- [ ] Directories, podcast show notes, speaker bios

## Quick-reference template

A condensed version of this guide for migration day: [domain-switch-checklist.md](../templates/domain-switch-checklist.md).

## Next steps

- [Deliverability Checklist After Migrating from Mailchimp](deliverability-checklist.md)
- Back to the full [Mailchimp Migration Checklist](../checklist.md)

---

## Need help migrating?

This guide is maintained by [LetterBucket](https://letterbucket.com). If you want help authenticating your sending domain on your new platform, [contact us](https://letterbucket.com/contact).

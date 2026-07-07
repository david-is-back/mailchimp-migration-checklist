# Domain Switch Checklist

A condensed, fill-in checklist for moving your sending domain authentication (and any Mailchimp-hosted page domains) away from Mailchimp. For the full walkthrough and the reasoning behind the order of operations, see [Move Your Custom Domain Away from Mailchimp](../guides/move-your-custom-domain.md).

## Record your current setup

| Item | Value |
|---|---|
| DNS provider | |
| Sending domain (e.g. `yourdomain.com`) | |
| From address (e.g. `hello@yourdomain.com`) | |
| Mailchimp DKIM/SPF records currently in DNS | |
| Any domain pointing at Mailchimp landing pages / website? | |
| New platform | |
| DNS records required by new platform | |
| Screenshot of current DNS records saved? | |

## Sending domain — before first send from the new platform

- [ ] New platform's domain authentication flow started
- [ ] New DKIM records added (alongside Mailchimp's — they coexist)
- [ ] SPF handled: **one** SPF record total, includes merged if both platforms need one
- [ ] DMARC record in place (start with `p=none` and a `rua` reporting address)
- [ ] New platform shows the domain as verified/authenticated
- [ ] Test send to Gmail: SPF, DKIM, DMARC all show `PASS` in "show original"
- [ ] Mailchimp's DNS records left in place while Mailchimp may still send

## Hosted-pages domain (only if a domain points at Mailchimp pages)

- [ ] Replacement pages built and tested at the new destination
- [ ] TTL lowered to 300–600 seconds at least 24 hours in advance
- [ ] Old records documented but **not** deleted
- [ ] Switch scheduled at a low-traffic time
- [ ] CNAME / A records updated to point at the new destination
- [ ] SSL certificate issued — `https://` loads with no warnings
- [ ] Every page and form tested on the repointed domain
- [ ] Tested from a second network (phone on cellular) to rule out DNS caching
- [ ] Redirects tested, if URL paths changed

## Afterwards

- [ ] DNS propagation monitored for 24–48 hours
- [ ] Social bios, link-in-bio pages, email signature, website links, and ad destinations updated
- [ ] Embedded Mailchimp signup forms replaced everywhere (see the [automation inventory](automation-inventory.md))
- [ ] Mailchimp DKIM records and SPF include removed — only after you have fully stopped sending from Mailchimp
- [ ] TTL raised back to a normal value (e.g. 3600+)

---

Part of the [Mailchimp Migration Checklist](../checklist.md), maintained by [LetterBucket](https://letterbucket.com). Need help migrating? [Contact us](https://letterbucket.com/contact).

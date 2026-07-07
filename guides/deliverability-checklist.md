# Deliverability Checklist After Migrating from Mailchimp

On Mailchimp, a lot of deliverability was handled for you — established sending infrastructure, enforced compliance, automatic bounce handling. After migrating, some of it becomes your responsibility — and the first sends from a new platform are exactly when inbox providers are deciding how to treat your mail. This checklist covers what to verify before and after your first real send.

## Sender identity

- [ ] **Sender name** is set and matches what readers expect — if your campaigns always came from your brand or your name, keep it. A changed sender name plus new sending infrastructure is a recipe for "who is this?" spam reports.
- [ ] **Reply-to email** is a real address you monitor. Replies are both a reader-service and a deliverability signal.
- [ ] **From address** — keep sending from the same domain you used on Mailchimp (e.g. `hello@yourdomain.com`) if you can. The address readers recognize, on a domain you own, is your most durable reputation asset through the switch.

## Authentication: SPF, DKIM, DMARC

These are DNS records that prove your email is really from you. Your SPF/DKIM setup with Mailchimp was tied to Mailchimp's infrastructure — it does not carry over. You authenticate fresh on the new platform (full walkthrough: [Move Your Custom Domain Away from Mailchimp](move-your-custom-domain.md)). The new platform will give you the exact records to add — this is standard setup, not optional.

- [ ] **SPF** — authorizes the new platform's servers to send on behalf of your domain. Usually merged into an existing TXT record; note that a domain can only have one SPF record, so merge includes rather than adding a second record.
- [ ] **DKIM** — cryptographically signs your emails. Usually one or more CNAME or TXT records from the platform.
- [ ] **DMARC** — tells inbox providers what to do with mail that fails SPF/DKIM. Gmail and Yahoo require DMARC for bulk senders. A minimal starting record: `v=DMARC1; p=none; rua=mailto:you@yourdomain.com` — start with `p=none` and monitor before tightening.
- [ ] **Custom sending domain** — complete the new platform's verification flow so mail is sent and authenticated under your domain rather than a shared one.
- [ ] Leave Mailchimp's DNS records in place until you have fully stopped sending from Mailchimp — the two setups coexist fine (except SPF, which must be merged).
- [ ] Verify all records with the platform's built-in checker (or a free DNS/DMARC checker) before sending anything.

## List hygiene is deliverability

Your first send's bounce rate is set before you ever hit send:

- [ ] Confirm you [cleaned your contact list](clean-your-contact-list.md) — no cleaned (bounced) addresses imported as active, no unsubscribed contacts re-activated, non-subscribed contacts handled deliberately.
- [ ] If your Mailchimp list had a large inactive segment, plan to send to your engaged core first rather than the full list.

## Test sends

- [ ] Send a test to a **Gmail** account — check the Primary/Promotions tab placement and open the "show original" view to confirm SPF, DKIM, and DMARC all show `PASS`.
- [ ] Send a test to an **Outlook / Hotmail** account.
- [ ] Send a test to **Apple Mail / iCloud**.
- [ ] Check the **spam folder** in each. A test landing in spam is a warning to fix authentication before the real send, not a fluke to ignore.
- [ ] Check rendering on mobile.
- [ ] Trigger each rebuilt automation with a test contact and check those emails against the same standards — automations are sends too, and a misconfigured welcome email hits every new subscriber.

## Your first real sends

- [ ] In your [announcement](../templates/migration-announcement-email.md), ask readers to **reply** to the email or **move it to their primary inbox** — both are strong positive signals to inbox providers, and the migration announcement is the natural moment to ask.
- [ ] If you are sending from a brand-new domain or subdomain, **avoid blasting your full list at once**. New sending domains have no reputation; a sudden large volume looks like spam. Warm up: send to your most engaged segment first, then expand over a few sends. (If your platform sends from its own established infrastructure, this matters less — ask them.)
- [ ] Consider a small, low-stakes **warm-up send** before your first major campaign, so the first send from the new setup isn't also your most important one.

## Monitor after each send

- [ ] **Bounce rate** — should be very low if you cleaned your list. A spike means bad addresses got imported.
- [ ] **Unsubscribe rate** — a small bump after a migration is normal; a large one suggests readers don't recognize the new emails.
- [ ] **Spam complaints** — the metric to watch most closely. Keep it well under 0.1%. Gmail's Postmaster Tools is free and shows your domain's spam rate directly.
- [ ] **Open rate vs your Mailchimp baseline** — expect some noise (different platforms measure opens differently), but a collapse means inbox placement problems.
- [ ] **Automation sends** — check that automated emails are going out and performing, not just campaigns. Silent automation failures are the classic post-Mailchimp-migration bug.

Record all of this in the [post-migration audit template](../templates/post-migration-audit.md).

## Next steps

- [Post-migration audit template](../templates/post-migration-audit.md)
- Back to the full [Mailchimp Migration Checklist](../checklist.md)

---

## Need help migrating?

This guide is maintained by [LetterBucket](https://letterbucket.com). If you want help getting authentication and deliverability right on your new setup, [contact us](https://letterbucket.com/contact).

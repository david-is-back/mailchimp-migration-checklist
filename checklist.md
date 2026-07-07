# Mailchimp Migration Checklist

The complete checklist for migrating your newsletter and email list from Mailchimp to another platform. Work through the sections in order. Each section links to a detailed guide where one exists.

Before you start: read the [Quick warning](README.md#quick-warning). Do not close your Mailchimp account or cancel your plan until your data is exported, your automations are inventoried, and your new setup is tested.

## 1. Before you migrate

- [ ] Decide why you are migrating (contact-based pricing, features, complexity, deliverability, design) and write it down — it will shape your platform choice.
- [ ] Choose your new platform (LetterBucket, Substack, Ghost, Buttondown, Kit, Beehiiv, WordPress, or another Mailchimp alternative).
- [ ] Confirm the new platform supports what you actually need: CSV contact import, tags/segments, automations, signup forms, custom sending domain, and (if you need one) a public archive.
- [ ] Create your account and publication/workspace on the new platform **before** touching anything in Mailchimp.
- [ ] Make a list of all current Mailchimp assets: audiences, tags, segments, automations, customer journeys, signup forms, pop-ups, landing pages, templates, and connected integrations.
- [ ] Note where your Mailchimp assets live outside Mailchimp: embedded signup forms on your website, hosted signup pages linked from social bios, landing page URLs in ads, archive links in old campaigns.
- [ ] List every integration and API connection (e-commerce store, CRM, Zapier, website plugins) — these all need re-connecting on the new platform.
- [ ] Check your Mailchimp billing date so you can time the migration before the next renewal, without rushing it.
- [ ] Pick a migration date with buffer time on both sides.
- [ ] Avoid migrating right before a major send, launch, sale, or seasonal campaign.
- [ ] Read [Rebuild Your Mailchimp Automations and Forms](guides/rebuild-automations-and-forms.md) before scheduling anything — rebuilding automations is usually the biggest hidden cost of leaving Mailchimp.

## 2. Export your Mailchimp data

Detailed guide: [How to Export Your Data from Mailchimp](guides/export-from-mailchimp.md)

- [ ] Export each audience's contacts as CSV (Mailchimp exports contacts per audience — if you have multiple audiences, export every one).
- [ ] Verify the export includes merge fields (name, etc.), tags, and subscription status for each contact.
- [ ] Export important segments separately if you want to preserve them as distinct lists.
- [ ] Export unsubscribed and cleaned (bounced) contacts too — you need them as a suppression record, not for mailing.
- [ ] Export or save the campaigns you want to keep (HTML content and reports — see section 5).
- [ ] Export campaign reports if you want your analytics baseline in a file.
- [ ] Screenshot or document every automation, journey, signup form, pop-up, and landing page (see section 4 and the [automation inventory template](templates/automation-inventory.md)).
- [ ] Download all export files to your computer.
- [ ] Store one untouched backup of every file somewhere safe (cloud storage plus local copy).
- [ ] Create a working copy of each contact CSV for cleanup — never edit the original export.
- [ ] Open each file and verify it actually contains your data before moving on.

## 3. Review your contact list

Detailed guide: [Clean Your Contact List Before Import](guides/clean-your-contact-list.md)

- [ ] Check that the email column exists and every row has a valid-looking address.
- [ ] Check the subscription status column — Mailchimp uses subscribed, unsubscribed, non-subscribed, and cleaned (bounced).
- [ ] Do **not** import unsubscribed or cleaned contacts as active — either exclude them or import them as suppressed if your new platform supports it.
- [ ] Decide what to do with non-subscribed contacts (people who interacted but never opted in to marketing) — in most cases they should not receive your newsletter.
- [ ] Identify long-inactive contacts and decide whether to import, exclude, or re-permission them.
- [ ] Preserve tags (translate them into a tags column your new platform can import).
- [ ] Preserve signup dates.
- [ ] Preserve source fields if present (signup form, import, integration).
- [ ] Merge multiple audiences carefully — remove duplicate email addresses across audiences, keeping the row with the most recent or most complete data.
- [ ] Check GDPR / consent requirements for your audience — you can generally keep emailing people who opted in to your emails, but keep the untouched export as your consent record.
- [ ] Save a clean CSV formatted for import (see the [contact import template](templates/contact-import-template.csv)).

## 4. Prepare your new platform (and rebuild what does not transfer)

Detailed guide: [Rebuild Your Mailchimp Automations and Forms](guides/rebuild-automations-and-forms.md) · Template: [Automation inventory](templates/automation-inventory.md)

- [ ] Set your publication or sender name (the "from" name readers will see).
- [ ] Set your reply-to address — use one you actually check.
- [ ] Apply your branding: colors, fonts, header.
- [ ] Upload your logo.
- [ ] Rebuild your main email template (Mailchimp templates do not export in a portable format — recreate the layout).
- [ ] Set up your homepage or archive page if the new platform has one.
- [ ] Configure your email footer.
- [ ] Add a physical mailing address (CAN-SPAM requires one, and most platforms enforce it).
- [ ] Configure unsubscribe settings and verify the unsubscribe link works.
- [ ] Fill in the [automation inventory](templates/automation-inventory.md): every automation and journey, its trigger, and every email in the sequence.
- [ ] Rebuild each automation you decided to keep on the new platform.
- [ ] Rebuild your signup forms and embed the new ones on your website.
- [ ] Rebuild or replace pop-ups and landing pages, and update every link that pointed at Mailchimp-hosted pages.
- [ ] Reconnect integrations (e-commerce, CRM, Zapier) and issue new API keys on the new platform.
- [ ] Set up analytics and UTM tracking if you use them.
- [ ] Import your cleaned contact CSV.
- [ ] Recreate tags and segments after import and spot-check that contacts landed in the right ones.
- [ ] Import or recreate the campaigns you are keeping (see section 5).

## 5. Migrate your campaign archive

Detailed guide: [Migrate Your Mailchimp Campaign Archive](guides/migrate-your-campaign-archive.md)

- [ ] Decide whether your campaign archive matters at all — many Mailchimp senders never shared archive links and can skip most of this section.
- [ ] List the campaigns worth keeping: campaigns with traffic, shared archive links, evergreen value, or content you reference.
- [ ] Save the HTML of each campaign you are keeping (Mailchimp lets you view and save sent campaigns as HTML — there is no one-click blog-style archive export).
- [ ] Export campaign reports for your analytics baseline.
- [ ] Recreate the selected campaigns as posts or pages on the new platform.
- [ ] Re-upload images so they are hosted on the new platform, not loading from Mailchimp's servers.
- [ ] Check embeds, buttons, and merge-tag remnants (`*|FNAME|*` and friends) — clean them out of recreated content.
- [ ] Fix internal links so they point to the new home, not Mailchimp-hosted archive URLs.
- [ ] Update or redirect any public archive links you shared (social posts, your website) where possible.
- [ ] Test a sample of migrated campaigns on desktop and mobile.

## 6. Understand your Mailchimp plan and billing

- [ ] Note your current plan, monthly cost, and contact count as billed by Mailchimp.
- [ ] Understand what you are paying for: Mailchimp bills by total contacts, and on many plans unsubscribed and non-subscribed contacts count toward the bill — verify how yours is calculated in your account.
- [ ] Check your next billing/renewal date and plan the migration so you are not paying for two platforms longer than needed — but do not let the billing date rush the migration.
- [ ] Check whether you have unused credits, annual prepayment, or a legacy plan you would lose by downgrading — factor that into timing.
- [ ] Decide the wind-down path: keep the paid plan during the transition, downgrade to a cheaper or free tier (verify your data and audience size still fit), or close the account after the 30-day audit.
- [ ] Do **not** close the account or delete audiences until the [post-migration audit](templates/post-migration-audit.md) is complete — closing an account can delete your data permanently.
- [ ] If you sell paid newsletter subscriptions through another tool (Stripe, Memberful, your website), plan that transition separately — it is independent of Mailchimp billing.
- [ ] Cancel auto-renewal only once you are sure you no longer need account access.

## 7. Move your custom domain

Detailed guide: [Move Your Custom Domain Away from Mailchimp](guides/move-your-custom-domain.md) · Template: [Domain switch checklist](templates/domain-switch-checklist.md)

- [ ] Identify what "domain" means in your setup: an authenticated sending domain (SPF/DKIM records for Mailchimp), and possibly a custom domain on Mailchimp-hosted landing pages or a Mailchimp website.
- [ ] Log in to your DNS provider and screenshot the current records, including the Mailchimp SPF/DKIM entries.
- [ ] Authenticate your sending domain on the new platform (add its SPF/DKIM records) **before** removing anything Mailchimp-related.
- [ ] Verify authentication passes on the new platform before your first send.
- [ ] Do not remove Mailchimp's DNS records until you have fully stopped sending from Mailchimp.
- [ ] If a custom domain points at Mailchimp landing pages or a Mailchimp website, set up the replacement pages first, then repoint the domain.
- [ ] Lower DNS TTL a day or two before any website/landing-page domain switch, if your provider allows it.
- [ ] Verify SSL on any repointed domain.
- [ ] Test every page and form on the repointed domain.
- [ ] Monitor DNS propagation for 24–48 hours after changes.

## 8. Test before launch

- [ ] Send a test email to a Gmail account.
- [ ] Send a test email to an Outlook account.
- [ ] Send a test email to Apple Mail.
- [ ] Confirm SPF, DKIM, and DMARC show PASS in Gmail's "show original" view.
- [ ] Check mobile rendering in at least one mail app.
- [ ] Click every link in the test email.
- [ ] Test the unsubscribe link end to end.
- [ ] Test the signup flow as a new reader on every rebuilt form.
- [ ] Verify the confirmation / welcome email arrives and reads correctly.
- [ ] Trigger each rebuilt automation with a test contact and verify every email in the sequence sends.
- [ ] Verify reconnected integrations are passing data (place a test order, submit a test form, run the Zap).
- [ ] Verify analytics are recording opens, clicks, and site visits.
- [ ] Ask two or three trusted readers to sign up, receive a test send, and report anything odd.
- [ ] Run the [deliverability checklist](guides/deliverability-checklist.md).

## 9. Announce the migration

Template: [Migration announcement email](templates/migration-announcement-email.md)

- [ ] Send the announcement to your list (from Mailchimp as a final send, or from the new platform as the first send — pick one and be consistent).
- [ ] Ask readers to reply to the first email from the new platform, or to move it to their primary inbox — this helps deliverability.
- [ ] Pause or turn off Mailchimp automations at the cutover so nobody gets emails from both platforms.
- [ ] Update your website, social bios, email signature, and link-in-bio pages with the new signup URL.
- [ ] Replace Mailchimp-hosted signup and landing page links everywhere you control (ads, pinned posts, directories).
- [ ] If you had a public campaign archive readers used, tell them where the archive lives now.

## 10. Post-migration audit

Template: [Post-migration audit](templates/post-migration-audit.md)

- [ ] Compare contact count before and after the import (per audience, and total after de-duplication).
- [ ] Verify tags and segments survived the import.
- [ ] Review your first real send from the new platform.
- [ ] Check open rate against your Mailchimp baseline.
- [ ] Check click rate against your Mailchimp baseline.
- [ ] Check unsubscribe rate (a small spike is normal; a large one is not).
- [ ] Check bounce rate.
- [ ] Check spam complaints.
- [ ] Verify every rebuilt automation has fired correctly for real contacts, not just tests.
- [ ] Verify integrations are still syncing data.
- [ ] Spot-check migrated campaign content for broken images and links.
- [ ] Verify analytics are complete and consistent.
- [ ] Do a structured review 7 days after migration.
- [ ] Do a final review 30 days after migration — only then consider downgrading or closing your Mailchimp account.

---

## Need help migrating?

This checklist is maintained by [LetterBucket](https://letterbucket.com), a simple newsletter platform for creators. If you want help moving your contacts, campaign archive, and automations from Mailchimp, [contact us](https://letterbucket.com/contact).

The checklist itself is platform-neutral — use it wherever you are headed.

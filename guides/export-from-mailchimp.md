# How to Export Your Data from Mailchimp

Exporting your data is the first real step of any Mailchimp migration, and the one you should do before anything else. Once you have complete exports — contacts, segments, campaign content, and reports — plus a documented inventory of your automations and forms, everything else in the migration becomes reversible.

This guide covers:

- How Mailchimp export contacts works (per audience, as CSV)
- Exporting segments separately
- Exporting unsubscribed and cleaned contacts as a suppression record
- Saving campaign content and reports
- What does **not** export — and what to do about it
- Storing backups properly

> Mailchimp's interface may change over time, so use this guide as a practical reference and always verify the current export options in your own account.

## What Mailchimp lets you export

Mailchimp exports contacts **per audience** as a CSV. The export typically includes email addresses, merge fields (first name, last name, and any custom fields), tags, and subscription status. Segments can be exported separately. Campaign reports can be exported, and sent campaigns can be viewed and saved as HTML.

What is **not** included in any export: automations, customer journeys, signup forms, pop-ups, landing pages, and email templates in a portable format. These must be inventoried and rebuilt by hand — see [Rebuild Your Mailchimp Automations and Forms](rebuild-automations-and-forms.md). Do that inventory while your account is fully active, because once the account closes, it is gone.

## Export your audience as CSV

To do a Mailchimp export audience CSV (in the current UI — verify in your account):

1. Open your Mailchimp account and go to the **Audience** page.
2. Select the audience you want to export (if you have more than one).
3. Open **View Contacts** (sometimes labelled All Contacts).
4. Use the **Export** option (often under an Export Audience or Export Segment button).
5. Wait for the export to be prepared, then download the ZIP/CSV.
6. Repeat for **every** audience — Mailchimp exports do not combine audiences.

Open the CSV and confirm it contains:

- The email address column
- Merge fields you rely on (first name, last name, custom fields)
- Tags
- Subscription status (subscribed, unsubscribed, non-subscribed, cleaned)
- Signup date and source, if present

If tags or statuses are missing, check the export options — some exports split contacts by status into separate files (e.g. `subscribed.csv`, `unsubscribed.csv`, `cleaned.csv`). Keep all of them.

## Export unsubscribed and cleaned contacts too

It feels counterintuitive to export people you will never email again, but do it:

- **Unsubscribed** contacts are your suppression record. If your new platform supports importing suppressed contacts, doing so prevents ever accidentally re-mailing them.
- **Cleaned** contacts (hard bounces) tell you which addresses are dead — importing them as active would hurt deliverability immediately.

You will exclude both groups from your active import (see [Clean Your Contact List Before Import](clean-your-contact-list.md)), but the record itself is valuable.

## Export segments

If you built segments you care about (engaged readers, customers, event attendees), export each one separately from the audience page, or make sure the fields the segment is built on (tags, merge fields) are present in the full export so you can rebuild the segment on the new platform. Dynamic segments based on Mailchimp-only data (campaign activity, e-commerce activity) cannot be rebuilt from a CSV — export the current membership of those segments while you still can.

## Save campaign content and reports

There is no one-click export of your campaign archive as a blog-style backup. What you can do:

- **Campaign HTML** — open each sent campaign and view/save it as HTML. Do this for every campaign you want to keep (see [Migrate Your Mailchimp Campaign Archive](migrate-your-campaign-archive.md) for how to decide which ones).
- **Reports** — export campaign reports (opens, clicks, bounces, unsubscribes) so you have an analytics baseline to compare your new platform against. This also feeds the [post-migration audit](../templates/post-migration-audit.md).

## Document what cannot be exported

While your account is active, walk through and capture:

- [ ] Every automation and customer journey: trigger, steps, delays, and the full content of each email — screenshot each one and fill in the [automation inventory template](../templates/automation-inventory.md).
- [ ] Every signup form and pop-up: fields, wording, where it is embedded.
- [ ] Every landing page: URL, content, and what links to it.
- [ ] Your email template layout (screenshot a recent campaign as a reference for rebuilding).
- [ ] Connected integrations and API keys (list them; the keys themselves will be re-issued on the new platform).

## Store your backups properly

- [ ] Keep the original CSV and HTML files exactly as downloaded — never edit them.
- [ ] Store one copy in cloud storage (Google Drive, Dropbox, iCloud) and one locally.
- [ ] Name files with the audience and export date, e.g. `mailchimp-main-audience-2026-07-06.csv`.
- [ ] Make a **working copy** of each contact CSV for cleaning — all edits happen on the copy.
- [ ] Keep the backups until at least 30 days after the migration is complete and audited.

The untouched original matters more than it seems: if an import goes wrong, or a contact disputes their status, the original export is your record of exactly what Mailchimp held on export day.

## Next steps

- Clean your working copy: [Clean Your Contact List Before Import](clean-your-contact-list.md)
- Start the highest-effort part early: [Rebuild Your Mailchimp Automations and Forms](rebuild-automations-and-forms.md)
- Back to the full [Mailchimp Migration Checklist](../checklist.md)

---

## Need help migrating?

This guide is maintained by [LetterBucket](https://letterbucket.com). If you are moving from Mailchimp and want help importing your contacts and campaign archive, [contact us](https://letterbucket.com/contact).

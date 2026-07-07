# Clean Your Contact List Before Import

Importing your Mailchimp contact CSV into a new platform without cleaning it first is one of the most common migration mistakes. A dirty import can hurt your deliverability from day one — bounced addresses and re-mailed unsubscribers are exactly what spam filters watch for. And because Mailchimp bills by total contacts, many Mailchimp lists have accumulated years of contacts nobody has looked at closely. The migration is the moment to look.

Work on a **copy** of your export, never the original (see [How to Export Your Data from Mailchimp](export-from-mailchimp.md)).

## Understand Mailchimp's contact statuses first

Mailchimp contacts carry one of four statuses, and the whole cleanup hinges on them:

- **Subscribed** — opted in to receive your marketing emails. These are your list.
- **Unsubscribed** — opted out. Never import as active.
- **Non-subscribed** — interacted with your business (e.g. bought something, was synced from an integration) but never opted in to marketing. In most cases these should **not** receive your newsletter.
- **Cleaned** — hard-bounced or repeatedly soft-bounced. The address is dead or rejecting mail. Never import as active.

If your export split contacts into separate files by status, keep the files separate. If everything is in one file, the status column is the most important column in the sheet.

## What to check, column by column

### Missing email addresses

Sort by the email column and delete any rows with an empty or obviously malformed address (no `@`, trailing spaces, commas inside the address). One bad row can break an entire import on some platforms.

### Subscription status

Filter by status and split the sheet:

- **Subscribed** → your active import.
- **Unsubscribed** → exclude, or import as suppressed if your new platform supports it (useful so they can never be accidentally re-added as active).
- **Cleaned** → exclude entirely. Addresses that bounced for Mailchimp will bounce for your new platform, and a high bounce rate on your first send from a new platform is a strong negative deliverability signal.
- **Non-subscribed** → default to excluding them from newsletter sends. If some of them are customers you have a lawful, expected reason to email, treat that as a separate decision (and possibly a separate re-permission campaign) — do not quietly fold them into your subscriber list.

### Duplicates across audiences

If you exported multiple audiences, the same person may appear in several files — possibly with different statuses. Merge carefully:

- Remove duplicate email addresses across all files.
- If statuses conflict, the safest rule wins: unsubscribed or cleaned anywhere means excluded everywhere.
- Otherwise keep the row with the most recent or most complete data, and merge tags from all rows.

In Google Sheets, `Data → Data cleanup → Remove duplicates` handles the mechanical part; the status-conflict rule you have to apply yourself.

### Tags

Mailchimp exports tags with each contact. Keep them — translate the tag column into whatever format your new platform's importer expects. Tags are how you will rebuild segments after import.

### Segments

Static segment exports become tags on import (e.g. tag everyone from `engaged-2026.csv` with `engaged-2026`). Dynamic segments based on Mailchimp-only activity data cannot be recreated from a CSV — you imported their current membership as a tag, and that snapshot is what you have.

### Signup date

Keep the original signup date if your new platform can import it. It preserves your consent record and lets you segment by contact age later.

### Source

If the export includes a signup source (form, import, integration, API), keep it. Knowing which contacts came from which channel is hard to reconstruct later — and if any part of your list came from an old import you are not sure about, the source column is how you find it.

### Language and location

If available, keep them — useful for send-time optimization, localized content, and knowing which privacy laws apply to parts of your list.

### Long-inactive contacts

If you have engagement data (Mailchimp's contact ratings, or a "last engaged" segment you exported), consider what to do with contacts who have not opened anything in a year or more: import and send normally, import but exclude from the first sends (send to your engaged core first — better for deliverability), or run a re-permission campaign. There is no single right answer, but "import everyone and blast the full list from a brand-new sending setup" is the wrong one.

### Consent / GDPR notes

You can generally continue emailing people who opted in to your emails — the consent moves with your business, not the platform. But keep your untouched export as the consent record, and if part of your audience is in the EU/UK, make sure your new platform's signup flow and privacy policy meet GDPR requirements going forward. When in doubt about a specific group (non-subscribed contacts, an old imported list), err on the side of excluding it.

## Recommended columns for import

Most platforms accept a CSV with columns along these lines:

```csv
email,first_name,last_name,status,tags,segments,signup_date,source,language
```

A ready-to-use file with example rows is in the templates folder: [contact-import-template.csv](../templates/contact-import-template.csv). Map your Mailchimp export columns onto this structure, then export the cleaned sheet as CSV (UTF-8).

## Final checks before import

- [ ] No empty or malformed email addresses
- [ ] No duplicates across audiences
- [ ] Unsubscribed and cleaned contacts excluded (or imported as suppressed, never active)
- [ ] Non-subscribed contacts handled deliberately, not imported by accident
- [ ] Tags preserved and mapped to the new platform's format
- [ ] Signup dates preserved
- [ ] Source fields preserved
- [ ] File saved as CSV, UTF-8, with a header row
- [ ] Untouched original exports still stored safely

## Next steps

- Continue with section 4 of the [Mailchimp Migration Checklist](../checklist.md#4-prepare-your-new-platform-and-rebuild-what-does-not-transfer)
- Start the automation inventory: [Rebuild Your Mailchimp Automations and Forms](rebuild-automations-and-forms.md)

If you are migrating to LetterBucket, you can import your cleaned CSV from the Subscribers section.

---

## Need help migrating?

This guide is maintained by [LetterBucket](https://letterbucket.com). If you want a second pair of eyes on your list cleanup before import, [contact us](https://letterbucket.com/contact).

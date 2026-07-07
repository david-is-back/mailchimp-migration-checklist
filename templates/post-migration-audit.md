# Post-Migration Audit

Fill this in after your migration to confirm nothing was lost and your new setup performs at least as well as Mailchimp did. Do a first pass after your first real send, a structured review at 7 days, and a final review at 30 days. Only after the 30-day review should you consider downgrading or closing your Mailchimp account — closing an account can delete your data permanently.

Related: [Deliverability checklist](../guides/deliverability-checklist.md) · [full checklist](../checklist.md#10-post-migration-audit)

## Contact counts

| Metric | Value |
|---|---|
| Total contacts in Mailchimp before migration (all audiences) | |
| Subscribed contacts before migration | |
| Contacts after import (new platform) | |
| Difference explained? (excluded unsubscribed / cleaned / non-subscribed / duplicates across audiences) | |
| Tags present and correct after import? | |
| Segments recreated? | |

- [ ] Import difference matches the contacts you deliberately excluded during [list cleaning](../guides/clean-your-contact-list.md)
- [ ] Unsubscribed contacts are suppressed (or excluded), not active, on the new platform
- [ ] Spot-checked a handful of known contacts for correct tags and fields

## First send from the new platform

| Metric | New platform | Mailchimp baseline |
|---|---|---|
| First send date | | — |
| Open rate | | |
| Click rate | | |
| Bounce rate | | |
| Unsubscribe rate | | |
| Spam complaints | | |

- [ ] Open and click rates within a reasonable range of your Mailchimp baseline (platforms measure differently — look for collapses, not small deltas)
- [ ] Bounce rate very low (a spike means bad addresses got imported)
- [ ] Spam complaint rate well under 0.1%
- [ ] SPF, DKIM, DMARC passing on the real send (check "show original" in Gmail)

## Automations, forms, and integrations

| Item | Status |
|---|---|
| Automations rebuilt (count vs [inventory](automation-inventory.md)) | |
| Automations verified firing for real contacts | |
| Forms live and submitting (which pages checked) | |
| Landing pages live at new URLs | |
| Integrations reconnected and syncing | |
| Mailchimp automations paused | |

- [ ] Every **keep** row in the automation inventory is live and has fired for at least one real contact
- [ ] No Mailchimp form still embedded anywhere on your website
- [ ] Test signup completed on the live site; welcome sequence arrived correctly

## Content, domain, and analytics

| Item | Status |
|---|---|
| Sending domain authenticated on new platform | |
| Hosted-pages domain repointed (if applicable) | |
| Migrated campaigns spot-checked (images, links, merge-tag remnants) | |
| Old public links you control updated | |
| Analytics recording opens, clicks, and site visits | |

## 7-day review

Date: ______

Notes (deliverability trend, automation sends, reader replies, anything broken):

-
-
-

## 30-day review

Date: ______

Notes (list growth vs pre-migration, open-rate trend, automation performance, remaining loose ends):

-
-
-

- [ ] All loose ends from the 7-day review resolved
- [ ] Every automation has now fired for real contacts without issues
- [ ] Decision made about the Mailchimp account (downgrade / close)
- [ ] Backups of the original exports still stored safely
- [ ] Only now: cancel or close the Mailchimp account, if that is the plan

---

Part of the [Mailchimp Migration Checklist](../checklist.md), maintained by [LetterBucket](https://letterbucket.com). Need help migrating? [Contact us](https://letterbucket.com/contact).

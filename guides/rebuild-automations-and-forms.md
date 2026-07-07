# Rebuild Your Mailchimp Automations and Forms

Here is the part of a Mailchimp migration that surprises people: **automations, customer journeys, signup forms, pop-ups, and landing pages do not export.** There is no file to download and no importer on the other side. Every welcome sequence, abandoned-cart email, birthday send, and embedded form has to be inventoried by hand and rebuilt on the new platform.

This is usually the single biggest effort in leaving Mailchimp — bigger than the contact export, bigger than the domain move. It is also the easiest part to get silently wrong: a contact list that imports incompletely fails loudly, but a welcome email that simply stops sending fails silently, and you may not notice for weeks. Start this guide early, budget real time for it, and do the inventory **while your Mailchimp account is fully active** — once the account closes, the only record of your automations is whatever you captured.

## Step 1: Inventory everything

Use the [automation inventory template](../templates/automation-inventory.md) and walk through your account systematically (UI may change — verify locations in your account):

**Automations and customer journeys**

- [ ] List every automation and journey, including paused ones — paused often means "seasonal", not "dead".
- [ ] For each, record: the **trigger** (signup, tag added, date, purchase, API call), every **step** (emails, delays, branches, conditions), and the **goal** it serves.
- [ ] Copy the full content of every email in every sequence into a document — subject line, body, links.
- [ ] Screenshot the journey map / automation flow for each one, so the logic survives even if your notes miss a branch.
- [ ] Note which merge fields and tags each automation depends on.

**Signup forms and pop-ups**

- [ ] List every embedded form, hosted signup page, and pop-up.
- [ ] Record where each is embedded or linked (which website pages, which bios, which ads).
- [ ] Record the fields each form collects and any tags it applies.
- [ ] Screenshot each form's design and copy.

**Landing pages**

- [ ] List every Mailchimp-hosted landing page and its URL.
- [ ] Record everything that links to each page (ads, social posts, QR codes on printed material).
- [ ] Save the content and screenshot the layout.

**Integrations and API**

- [ ] List every connected integration: e-commerce platform, CRM, Zapier, website plugins, custom API usage.
- [ ] For each, note what data flows in which direction, and which automations it feeds.
- [ ] Find every place a Mailchimp API key is used — each becomes a new key on the new platform.

## Step 2: Decide what deserves to be rebuilt

An inventory of fifteen automations does not mean fifteen rebuilds. Migration is a natural pruning moment:

- **Rebuild as-is:** automations that demonstrably work — your welcome sequence, anything tied to revenue.
- **Rebuild simplified:** journeys that grew branches nobody remembers the reason for. Rebuild the trunk, drop the dead branches.
- **Drop:** automations with no sends in the last year, or whose trigger no longer exists.

Also check what your new platform actually supports before promising yourself feature parity. Simpler platforms may not have multi-branch journeys — which is sometimes exactly why you are moving. If a Mailchimp journey cannot be replicated, decide whether the branch logic mattered or whether one good email does the job.

## Step 3: Rebuild on the new platform

Work from your inventory, one row at a time:

- [ ] Recreate each kept automation: trigger, emails, delays, conditions.
- [ ] Recreate signup forms and generate new embed codes.
- [ ] Replace the Mailchimp embed code on your website with the new platform's embed — check every page from your inventory.
- [ ] Rebuild or relocate landing pages (on the new platform, your website, or a page builder) and update every link that pointed at the Mailchimp-hosted versions.
- [ ] Reconnect each integration to the new platform and issue new API keys; update any custom code that called the Mailchimp API.
- [ ] Mark each inventory row as rebuilt as you go — the inventory doubles as your progress tracker.

## Step 4: Test every automation end to end

Do not assume a rebuilt automation works because it looks right:

- [ ] Trigger each automation with a test contact (sign up through the real form, apply the tag, simulate the purchase).
- [ ] Verify **every email in the sequence** arrives, with correct timing, working links, and correct personalization.
- [ ] Test each branch/condition if the platform supports them.
- [ ] Verify tags are applied and integration data flows as expected.
- [ ] Submit every rebuilt form once yourself, from the live page it is embedded on.

## Step 5: Plan the cutover

Two platforms running automations at once means double emails; zero platforms running them means silence. Sequence it:

1. New platform's forms live and automations active.
2. Old Mailchimp forms removed or repointed (an embedded Mailchimp form left on a forgotten page keeps feeding an audience you no longer check).
3. Mailchimp automations **paused** — after the new ones are verified, not before.
4. Contacts mid-sequence in Mailchimp at cutover: decide whether to let their sequence finish on Mailchimp or accept the cutoff. For a welcome series, letting the last cohort finish on Mailchimp is usually cleanest.

## Automations and forms checklist

- [ ] Every automation, journey, form, pop-up, and landing page inventoried (with screenshots) while the account is active
- [ ] Email content of every sequence saved in a document
- [ ] Keep / simplify / drop decision made per automation
- [ ] New platform's capabilities checked against the inventory
- [ ] Kept automations rebuilt
- [ ] Forms rebuilt and embed codes replaced on every page
- [ ] Landing pages rebuilt or replaced, links updated
- [ ] Integrations reconnected, new API keys issued
- [ ] Every automation tested end to end with a test contact
- [ ] Cutover sequence planned (no double emails, no silent gaps)

## Next steps

- [Move Your Custom Domain Away from Mailchimp](move-your-custom-domain.md)
- Back to the full [Mailchimp Migration Checklist](../checklist.md)

---

## Need help migrating?

This guide is maintained by [LetterBucket](https://letterbucket.com). If you are trying to rebuild Mailchimp automations on a new platform and want help mapping what to keep, [contact us](https://letterbucket.com/contact).

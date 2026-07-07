# Migrate Your Mailchimp Campaign Archive

Your campaign archive — the emails you have already sent — is the part of a Mailchimp migration with the most room for judgment calls. Unlike a blog platform, Mailchimp has no one-click export of your sent campaigns as a blog-style archive: sent campaigns can be viewed and saved as HTML one at a time, and reports can be exported, but reassembling an archive is manual work. This guide helps you decide whether that work is worth doing, and how to do it efficiently if it is.

## First question: does your archive matter?

Be honest about this one — it can save you days.

Your campaign archive matters if:

- You shared **public archive links** to campaigns (on social media, your website, in other emails) and people still visit them.
- Campaigns contain **evergreen content** — guides, resources, essays — that you want readable on your new site.
- You reference old campaigns in new ones ("as I wrote in March…") and want those links to keep working.
- You are moving to a platform with a **public archive** (Substack-style) and want it to launch with history, not empty.

Your archive probably does not matter if you used Mailchimp mainly for promotions, product updates, and time-bound sends nobody revisits. In that case: export the reports for your analytics baseline, save the HTML of a handful of campaigns as a design reference, and skip the rest of this guide. Many Mailchimp migrations legitimately need zero archive migration.

## Decide which campaigns to migrate

If the archive does matter, do not migrate everything. Most accounts have a long tail of campaigns with no traffic and no ongoing value.

Migrate first:

- **Campaigns with live public links.** Anything you shared that still gets clicks.
- **Evergreen content.** Guides, resource lists, and reference material readers return to.
- **Campaigns that convert.** Anything linked from your website, bios, or ads as an entry point.
- **Your best work.** The campaigns you would show a new reader.

Time-bound sends (old promotions, event invites, expired offers) can stay behind.

## How to get campaign content out of Mailchimp

Mailchimp's options here are limited but workable (UI may change — verify in your account):

1. Open the campaign from your campaigns/reports list.
2. View the sent campaign and save the page, or use the view/export-as-HTML option where offered.
3. Save images separately if you want originals — HTML saved from Mailchimp often references images on Mailchimp's servers, which you should not rely on long-term.
4. Export the campaign report while you are there (opens, clicks) — it is your analytics baseline and your evidence of which campaigns still get engagement.

For a large archive, budget real time: this is a per-campaign process. A practical approach is one spreadsheet row per campaign — title, send date, archive URL, keep/skip decision, migrated yes/no.

## Recreate campaigns on the new platform

Campaign HTML is email HTML — tables, inlined styles, and Mailchimp-specific markup. Pasting it directly into a new platform usually produces a mess. For each campaign you keep:

- [ ] **Recreate the content** as a post or page in the new platform's editor, rather than importing raw email HTML. Copy the text, restructure with the new editor's headings and blocks.
- [ ] **Re-upload images** to the new platform. Do not leave images loading from Mailchimp's servers — those can break after your account closes.
- [ ] **Strip merge tags.** Leftover `*|FNAME|*`, `*|UNSUB|*`, and similar Mailchimp merge tags render as literal text elsewhere. Search each recreated piece for `*|`.
- [ ] **Fix internal links.** Links to your other campaigns should point to the recreated versions, not to Mailchimp-hosted archive URLs.
- [ ] **Remove email-only furniture.** "View in browser" links, unsubscribe footers, and the physical mailing address block do not belong on an archive page.
- [ ] **Set the original date** if the platform allows it, so the archive reads chronologically.
- [ ] **Check rendering** on desktop and on a phone.

## Handle old public links

Mailchimp-hosted campaign archive URLs live on Mailchimp's domain — you cannot redirect them, and they may stop working after your account closes.

- Update every link you control (your website, pinned social posts, link-in-bio pages, other campaigns you migrate) to point at the recreated content.
- For links you do not control, there is no perfect fix. Prioritize recreating the campaigns those links point to, so at least a search for the title finds the new home.
- If a custom domain pointed at Mailchimp-hosted landing pages, see [Move Your Custom Domain Away from Mailchimp](move-your-custom-domain.md) — that domain you *can* repoint and redirect.

## Campaign archive migration checklist

- [ ] Decided whether the archive matters (and skipped ahead honestly if not)
- [ ] Listed all campaigns and marked which to migrate
- [ ] Saved HTML and reports for every campaign worth keeping
- [ ] Recreated priority campaigns on the new platform
- [ ] Re-uploaded images; nothing loads from Mailchimp's servers
- [ ] Merge tags and email-only furniture stripped
- [ ] Internal links point at the new home
- [ ] External links you control updated
- [ ] Sample of recreated campaigns tested on desktop and mobile

## Next steps

- [Rebuild Your Mailchimp Automations and Forms](rebuild-automations-and-forms.md)
- Back to the full [Mailchimp Migration Checklist](../checklist.md)

---

## Need help migrating?

This guide is maintained by [LetterBucket](https://letterbucket.com). If you want help turning your Mailchimp campaign archive into a proper newsletter archive, [contact us](https://letterbucket.com/contact).

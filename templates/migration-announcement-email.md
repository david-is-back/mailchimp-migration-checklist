# Migration Announcement Email

Send this to your list around the time of the switch — either as one of your last sends from Mailchimp, or as the first send from your new platform. Replace the `{{placeholders}}` with your platform's merge tags and adapt the "why" paragraph to your actual reasons.

Related: [full checklist](../checklist.md#9-announce-the-migration) · [deliverability checklist](../guides/deliverability-checklist.md)

---

**Subject:**

```txt
A small update about this newsletter
```

**Body:**

```md
Hi {{first_name}},

I'm moving this newsletter from Mailchimp to a new sending setup.

Nothing important changes for you. You will still receive the newsletter in your inbox, and you do not need to re-subscribe.

Why the move?

I want a simpler setup with more control over the email experience, the archive, and the long-term direction of this newsletter.

The next issue will come from the new setup. To make sure it lands in your inbox, you can reply to this email or move the next issue to your primary inbox if it ends up somewhere weird.

Thanks for reading.

{{sender_name}}
```

---

## Tips

- Keep it short. Readers care about "do I need to do anything?" (no) far more than the platform details.
- The reply/move-to-inbox ask is doing real work — replies and inbox moves are strong deliverability signals for your new sending setup. Don't cut it.
- If your signup page or archive URL is changing, add one line with the new address.
- If the "from" address is changing, say so explicitly and ask readers to add the new address to their contacts.
- Most Mailchimp lists have no paid subscribers, so one announcement covers everyone. But if you sell paid newsletter subscriptions through another tool (Stripe, Memberful, your website), plan that transition separately and send those readers a dedicated email about billing and access — do not fold it into this announcement.
- Pause your Mailchimp automations at the cutover so nobody receives emails from both platforms (see [Rebuild Your Mailchimp Automations and Forms](../guides/rebuild-automations-and-forms.md)).

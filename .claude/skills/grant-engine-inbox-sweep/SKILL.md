---
name: grant-engine-inbox-sweep
description: "Grant Engine: Two-hourly inbox sweep for Jun during work days. Use when asked to sweep the inbox. Catches new mail since the last triage, chases Sam's introductions and finds funding opportunities to post to Slack."
---

# Grant Engine: 2-hour inbox sweep

Apply every rule of the `grant-engine-inbox-triage` skill and CLAUDE.md. Report in chat only.

## Steps
1. **New mail.** Pull `in:inbox is:unread newer_than:1d` plus unread Primary of any age. Classify as in `grant-engine-inbox-triage`, and remove UNREAD only from threads that don't need Jun.
2. **Sam-intro chase.** For each external contact Sam introduced to Jun with a request that Jun take the lead:
   - **Contact replied:** flag it as NEEDS JUN with what they said, and stop chasing.
   - **No reply after 3 business days since Jun's last message, and Jun has already sent the earlier follow-up:** draft the next chase on the latest message. Keep it to 2 or 3 sentences and vary the wording. Keep Sam cc'd. Include "grab a time on my calendar" linked to https://meetings.hubspot.com/jun-wang-gregg, and mention the April 5 cycle.
   - **Never** stack a new chase draft on an unsent one.
   - **Trent (CTEX):** keep it gentle, and no more than once every 2 weeks.
   - **New intro emails from Sam:** add them to the chase list.
3. **Funding opportunities.** Scan mail since the last sweep for new calls with a future deadline where for-profit companies can apply as lead. Hand them to the `grant-engine-funding-opportunity-post` skill, which builds one combined Slack draft in #helpful-links.
4. **Report.** List:
   - Numbered NEEDS JUN items with a/b/c options
   - Chase replies received and chase drafts created
   - The Slack draft, with titles and deadlines
   - The count marked read

   If nothing changed: "Sweep: nothing new".
5. **Push.** Send a PushNotification only for a client reply, a deadline today or a meeting change.

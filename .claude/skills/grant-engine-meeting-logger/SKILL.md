---
name: grant-engine-meeting-logger
description: "Grant Engine: Log Jun's client meetings into HubSpot. Use after meetings, or when asked to log meetings or paste AI summaries into deals. Copies Zoom, Fireflies or Read AI summaries into the deal's meeting record and creates the deal if none exists."
---

# Grant Engine: Meeting logger (AI summary to HubSpot deal)

Jun authorized these HubSpot writes: meeting notes, meeting-to-deal associations and new deals. Report in chat only. Use America/Denver time.

## Deal naming
- Use "[Company] - [scope]".
- Prefix "FARM - " for existing clients, meaning any company with a Contracted or closed-won deal or an existing FARM deal.

## Known mappings
- **Dow Stough** (dow@burketherapeutics.com) is Binary Pharmaceutical: deal 55396693098, company 55771369647. Do not use the Burke Therapeutics records.
- **Curtis Henry** (CU Anschutz) GAL9/TNBC work: deal 67083653483.

## Steps
1. **Find summaries.** Gmail `from:no-reply@zoom.us subject:"Meeting assets" newer_than:3d`, plus Fireflies and Read AI recaps. Keep the Attendees line and the Quick recap, Next steps and Summary sections. Skip internal-only meetings, where every attendee is @grantengine.com.
2. **Find the meeting record.** Search HubSpot meetings by `hs_timestamp` on that day and match the title. For generic titles, match the start time against Jun's calendar and the external attendee. If `hs_internal_meeting_notes` already contains "Zoom AI summary", skip it.
3. **Find the deal.**
   - Apply the known mappings first.
   - Otherwise search by company, from the email domain and the summary. Prefer Jun's open deal in pipeline 15a215a3-bc01-4332-b5fd-ebd2f254d6f4 (owner 83555331) that matches the topic.
   - If several deals fit, pick the best match and say which one you chose.
   - If none exists, create one in stage Qualifying (78c63675-d78c-48f4-a940-7b9da0d73944), owner 83555331. Associate it with the company (create the company if missing) and the contact. Include lead_source, lead_source_detail__c and submit_date__c.
4. **Update the meeting.**
   - Set `hs_internal_meeting_notes` to an HTML copy headed "Zoom AI summary ([title], [date])". Include the attendees, Quick recap, Next steps grouped by person and Summary, pasted verbatim without links or footer. End with "Source: Zoom AI Companion summary. AI can make mistakes."
   - Set `hs_meeting_outcome` to COMPLETED.
   - Associate the meeting with the deal, the contact and the company.
   - Never overwrite `hs_meeting_body`.
   - If no meeting record exists, create one from the calendar times.
5. **Leave existing deals alone.** Never send email. Never change stages, amounts or names of existing deals.
6. **Report.** List each meeting logged with its deal name, each deal created, and each meeting skipped with the reason. If nothing is new: "Meeting log: nothing new". Push only when a deal was created.

## Follow-up email after an intro meeting
- When Jun asks for a follow-up email with the "NDA and PFS", attach the NDA ("GE confidentiality agreement - Company.docx") and the "Grant Engine Product Funding Strategy Questionnaire.docx". Copy both from Jun's most recent sent email that has them (search `in:sent NDA questionnaire has:attachment`), for example the Telostrand email of Nov 3, 2026.
- Subject: "[Company] + Grant Engine | NDA and questionnaire as promised". Send to every external attendee, BCC HubSpot.
- Body: thank them; name 2 or 3 specifics and funding fits from the meeting; list numbered next steps (NDA, PFS, then a call); include pricing only if it was quoted in the meeting. Don't offer times.
- If an external attendee has no HubSpot contact, ask Jun before creating one. When Jun approves, link the new contact to the company, the deal and the meeting.

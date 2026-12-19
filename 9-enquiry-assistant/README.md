<img src="./header.svg" alt="" width="100%" />

# Enquiry Assistant

An n8n workflow that answers a new customer enquiry straight away, including after office hours, books a call, and gives the team a manager bot so a person stays in control.

**Status:** WhatsApp workflow, built and tested on sample data. Not piloted with a real business; production use requires the business's WhatsApp Business API setup. **Workflow:** not published

## What it does

1. **Instant reply.** A customer messages the client bot and gets a reply at once, in a natural tone, at any hour.
2. **Approved answers.** Common doubts and objections are answered from a Business Knowledge sheet that the business controls. Anything the sheet does not cover goes to the team.
3. **Booking.** The assistant offers a time and books the call on the calendar.
4. **Lead log.** Every enquiry is saved to a leads sheet.
5. **Manager bot.** A second bot shows the team what came in, so a person can step in at any point.

## Stack

n8n · Groq · Google Sheets · Google Calendar · WhatsApp

## Sheets

- `Business Knowledge`: the approved information the assistant answers from. The business edits this, not the workflow.
- `Demo Leads`: one row per enquiry.

Screenshots in the portfolio use sample data only.

## Design choices

- **Answers come from the business, not from the model's imagination.** The assistant is limited to the Business Knowledge sheet.
- **A person stays in control.** The manager bot sees every enquiry, and anything outside the approved information goes to the team.
- **Portable per business.** A new business means a new knowledge sheet and calendar, not a new workflow.

## Known limitations

- Production use requires the business's WhatsApp Business API credentials and setup. If the business wants to keep using its current WhatsApp Business app number, the provider must support app and API coexistence.
- Tested on sample data, not on real customer conversations.
- Not tested in languages other than English.
- The workflow file is private. Email me for a walkthrough.

---

Samhita - Edit Theory

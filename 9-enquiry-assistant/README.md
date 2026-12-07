<img src="./header.svg" alt="" width="100%" />

# Enquiry Assistant

An n8n workflow that answers a new customer enquiry straight away, including after office hours, books a call, and gives the team a manager bot so a person stays in control.

**Status:** Demo on Telegram, built and tested on sample data. Not piloted with a real business. A WhatsApp version is the next step. **Workflow:** not published

## What it does

1. **Instant reply.** A customer messages the client bot and gets a reply at once, in a natural tone, at any hour.
2. **Approved answers.** Common doubts and objections are answered from a Business Knowledge sheet that the business controls. Anything the sheet does not cover goes to the team.
3. **Booking.** The assistant offers a time and books the call on the calendar.
4. **Lead log.** Every enquiry is saved to a leads sheet.
5. **Manager bot.** A second bot shows the team what came in, so a person can step in at any point.

## Stack

n8n · Groq · Google Sheets · Google Calendar · Telegram

## Sheets

- `Business Knowledge`: the approved information the assistant answers from. The business edits this, not the workflow.
- `Demo Leads`: one row per enquiry.

Screenshots in the portfolio use sample data only.

## Design choices

- **Answers come from the business, not from the model's imagination.** The assistant is limited to the Business Knowledge sheet.
- **A person stays in control.** The manager bot sees every enquiry, and anything outside the approved information goes to the team.
- **Portable per business.** A new business means a new knowledge sheet and calendar, not a new workflow.

## Known limitations

- Runs on Telegram only. WhatsApp needs the WhatsApp Business API set up first, and a business keeping its current number needs a provider that supports using the Business app and the API together.
- Tested on sample data, not on real customer conversations.
- Not tested in languages other than English.
- The workflow file is private. Email me for a walkthrough.

---

Samhita - Edit Theory

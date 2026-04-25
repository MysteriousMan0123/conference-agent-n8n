# Conference Agent (n8n)

An n8n workflow that turns a raw photo or PDF of a conference attendee list into a fully-enriched, deduplicated lead database — ready for the SDR team to action within minutes of the conference ending.

Built during my Growth Internship at Toddle to power the APAC outbound pipeline.

## What it does

A typical post-conference workflow used to take a day of manual work: photograph the attendee board, retype names into a sheet, look each person up on Apollo, push qualified leads into HubSpot, validate emails, mark the rest. This agent compresses that into a single drop-in step.

1. **OCR**: Google Vision extracts text from the uploaded image or PDF.
2. **Structuring**: GPT-4o-mini parses the raw OCR output into clean rows of `name | role | school`.
3. **Org search**: Apollo's `mixed_companies/search` finds each school's organization record.
4. **Lifecycle check**: HubSpot is queried to see whether the school is already a known account and at what lifecycle stage.
5. **Bulk enrichment**: Apollo's `people/bulk_match` pulls verified emails and phone numbers for the matched contacts.
6. **Email validation**: A separate sub-workflow (`email_verification_subworkflow.json`) routes every email through ZeroBounce and writes the verification status back.
7. **Output**: Enriched, validated leads are appended to a shared Google Sheet that the SDR team works directly out of.

## Stack

- **Orchestration**: n8n (self-hosted)
- **OCR**: Google Cloud Vision API
- **LLM**: OpenAI `gpt-4o-mini`
- **B2B data**: Apollo.io (`mixed_companies/search`, `people/bulk_match`)
- **CRM**: HubSpot
- **Email validation**: ZeroBounce
- **Storage**: Google Sheets

## Files

- `conference_agent.json` — main workflow
- `email_verification_subworkflow.json` — ZeroBounce verification sub-workflow that the main flow calls via webhook

## How to import

1. In your n8n instance, go to **Workflows → Import from File** and import both JSONs.
2. In each imported workflow, re-link the credentials for OpenAI, Google Vision (HTTP), Apollo (HTTP header auth), HubSpot, ZeroBounce (HTTP), and Google Sheets. The credential references in the JSON are placeholders from my instance and won't resolve.
3. Replace the placeholder `YOUR_GOOGLE_SHEET_ID` values with your own sheet ID.
4. Replace the webhook URL `https://your-n8n-instance.example.com/webhook/...` in the main workflow with the URL of the email verification sub-workflow on your own n8n instance.
5. Activate both workflows.

## Sanitization note

This is a sanitized export of a workflow that ran in production. All API keys, internal webhook URLs, Google Sheet IDs, and sample lead data have been replaced with placeholders before publishing. The workflow logic and prompt design are intact.

## Author

Kshitij Bhavsar — built as part of the Toddle Growth Internship (Jul 2025 – Apr 2026).
[LinkedIn](https://www.linkedin.com/in/kshitij-bhavsar-baaa2625a/) · [GitHub](https://github.com/MysteriousMan0123)

# AI Lead Generation and Outreach Automation (n8n)

Finds local businesses for each campaign (niche + location), writes a personalised cold email for each lead with Gemini, logs it to Google Sheets and saves it as a **Gmail draft** for human review. Nothing is sent automatically.

## How it works

```mermaid
flowchart TD
    subgraph Parent["Parent: Campaigns Loop"]
        A[Manual trigger] --> B[Read campaigns from Google Sheets]
        B --> C{Loop over campaigns}
        C --> D[Apify: Google Maps Email Extractor]
        D --> E[Normalise fields]
        E --> F[Keep leads with email and website]
        F --> G[Add niche, location, keyword]
        G --> H[Limit to 5 leads]
        H --> I[Run child once per lead]
        I --> C
    end
    subgraph Child["Child: Lead Processor"]
        J[Receive one lead] --> K[Wait 25s]
        K --> L[Gemini 2.5 Flash writes email]
        L --> M[Parse JSON and clean text]
        M --> N[Append to Leads sheet]
        N --> O{Email present?}
        O -->|Yes| P[Create Gmail draft]
        O -->|No| Q[Skip]
    end
    I -.-> J
```

## Design decisions

- **Parent / child split.** The parent handles campaigns and sourcing; the child handles exactly one business. Each can be changed and debugged on its own.
- **Campaigns live in a sheet.** A new niche or city is a new row, with no workflow edit.
- **Drafts, not sends.** A person reviews every email before it goes out.
- **Rate limiting.** A 25 second wait before each model call.
- **Failure handling.** The Gemini node retries and continues on error, and non-JSON replies fall back safely.

## Stack

n8n, Apify (`poidata/google-maps-email-extractor`), Google Gemini 2.5 Flash, Google Sheets, Gmail.

## Repository layout

| Path | Contents |
|---|---|
| `workflows/01-main-campaigns-loop.json` | Parent workflow |
| `workflows/02-lead-processor.json` | Child workflow |
| `sheet-templates/` | Column headers and sample campaigns |
| `docs/SETUP.md` | Setup steps |

## Known limitations and next steps

- Duplicates are not checked across runs. Next step: look up the email in the `Leads` sheet before generating.
- If a campaign returns no usable lead, the loop stops there. Next step: route the empty case back to the loop.
- A failed Gemini call can still log a row and create a draft with an empty body. Next step: check the body before drafting.
- The website is not passed to the child workflow, so it is missing from the prompt and the Leads sheet. Next step: map it in the Execute Workflow node.
- Lead fields are not re-attached after the Gemini step, so the code that fills in the business name falls back to a generic value. Next step: merge the trigger data back in.
- Apify search is set to country `us`. Next step: make country a campaign column.
- Cold outreach is regulated (for example CAN-SPAM). Add sender identity and an opt-out line before sending.

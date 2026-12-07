# Setup

1. **n8n**: use n8n Cloud or self-hosted. Install the community node `@apify/n8n-nodes-apify`.
2. **Google Sheet**: create a spreadsheet with two tabs named `Compaigns` and `Leads`. Import the matching CSV from `sheet-templates/` into each. (`Compaigns` is spelled this way in the workflow.)
3. **Import workflows**: import `02-lead-processor.json` first, then `01-main-campaigns-loop.json`.
4. **Credentials**: add Apify, Google Sheets, Gmail and Google Gemini credentials and select them on each node.
5. **Replace placeholders**:
   - `YOUR_GOOGLE_SHEET_ID` in both Google Sheets nodes
   - `YOUR_CHILD_WORKFLOW_ID`: select the child in the Execute Workflow node
   - `YOUR_NAME` in the Gemini prompt signature
6. **Run**: execute the parent workflow, then check the `Leads` tab and Gmail drafts.

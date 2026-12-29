# Topic 18 — Browserflow Product Data Extraction and Notification

Tools Hands-On Course · Lesson 5 Assessment

## Scope
Browserflow visually automates login to an authorized demo website, waits for the inventory, loops over product cards, extracts the name and price, and sends each product in a separate authenticated JSON POST. n8n validates the data, appends a row to Google Sheets, then posts to Slack. This is the product-extraction assessment, not the earlier supplier-invoice requirement.

## Architecture
```mermaid
flowchart LR
 A[Browserflow login] --> B[Wait for inventory]
 B --> C[Loop Elements]
 C --> D[Extract name and price]
 D --> E[POST webhook per product]
 E --> F{Valid JSON?}
 F -->|Yes| G[Google Sheets append]
 G -->|Success| H[Slack notification]
 H -->|Success| I[HTTP 201]
 F -->|No| J[HTTP 422]
 G -->|Failure| K[HTTP 502]
 H -->|Failure| K
```

## 1. Prepare the integrations
- Install the Browserflow extension in Chrome and sign in. Create a flow named **Product-Data-Extraction**.
- Import the accompanying n8n JSON from file. Configure Webhook Header Auth: name `X-Browserflow-Token`; value a strong random secret. Do not put the secret in source control.
- Create a Google spreadsheet with a tab named **Products**. In A1:E1 put these exact headers: `product_name`, `product_price`, `currency`, `extracted_at`, `execution_id`. Use no blank columns or rows between records.
- Configure Google Sheets OAuth credentials, choose the document by its ID and select the Products tab. Refresh and verify each manually mapped column if required by the editor.
- Connect a Slack credential with permission to post (chat:write for a bot); invite it to the intended channel if required. Choose the channel ID.
- Use a deployed HTTPS n8n endpoint or an authorized HTTPS tunnel. In Browserflow, store the webhook secret securely wherever your version supports it; never publish screenshots of secret values.

## 2. Configure the visual Browserflow flow
Example target: https://www.saucedemo.com/ (public demonstration site). Verify selectors with the Browserflow element picker and use the demo credentials shown on its login page.

| Order | Browserflow command | Configuration |
|---|---|---|
| 1 | Visit URL | https://www.saucedemo.com/ |
| 2 | Wait for Element | #user-name, visible |
| 3 | Type Text | #user-name, demo username |
| 4 | Type Text | #password, demo password |
| 5 | Click | #login-button |
| 6 | Wait for Element | .inventory_list, visible |
| 7 | Loop Elements | .inventory_item; current element selector variable $itemSelector; no limit |
| 7a | Get Element Text (inside loop) | $itemSelector .inventory_item_name; store as $productName |
| 7b | Get Element Text (inside loop) | $itemSelector .inventory_item_price; store as $productPrice |
| 7c | Make HTTP Request (inside loop) | POST to published n8n production webhook URL; Header X-Browserflow-Token; Body Type JSON; store response as $response |
| 7d | Inspect response (inside loop) | Verify 201 and SUCCESS; stop and investigate any errors before retrying to prevent duplicates |

Use the n8n production URL once the workflow is published for a complete loop; its test URL is typically for a single incoming request. Keep the HTTP request inside the loop. The selectors are example CSS selectors and have not been live-verified in this session; use the selector picker if the page has changed. The loop variable represents the current card, not a global first matching product.

Request body (Browserflow variable substitution):
```json
{
  "product_name": "$productName",
  "product_price": "$productPrice"
}
```
Do not send portal credentials to n8n. Confirm that Browserflow substitutes actual values in the request rather than literal variable names.

## 3. Test from Postman
Method POST; use the webhook Test URL after clicking Listen for test event. Headers: Content-Type application/json and X-Browserflow-Token with the configured secret. Body raw JSON:
```json
{
  "product_name": "Sauce Labs Backpack",
  "product_price": "$29.99"
}
```
Expected: HTTP 201, status SUCCESS, stored true, notified true, numeric product_price 29.99, currency USD and an execution_id. Inspect the actual Sheets row and Slack message. In the full Browserflow run, compare the number of visible product cards against separate n8n executions, new sheet rows, and Slack messages; do not assume a fixed product count.

## 4. Test and evidence matrix
| Test | Expected result | Status |
|---|---|---|
| T01 Browserflow login | Inventory page displayed | Live pending |
| T02 Wait for Element | Inventory visible before extraction | Live pending |
| T03 Loop and extraction | Each name and price paired with its own card | Live pending |
| T04 Valid sample | 201, Sheets row and Slack message | Validation logic tested locally; integration pending |
| T05 Blank name / malformed price / negative price / non-USD / array / formula-like name | 422 and no write | Local mocked validation passed; live pending |
| T06 Invalid or missing token | Request rejected by Header Auth | Live pending |
| T07 Sheets failure | 502, write not confirmed, no Slack success message | Live pending |
| T08 Slack failure | 502 with stored=true; do not resend product | Live pending |
| T09 Full run | One successful execution and row per product, matching Slack notifications | Live pending |

Eight local mocked validation cases passed; all JavaScript in the export compiled and node references were checked. The live n8n import and external integrations have not been executed here. HTTP 502 after a Sheets error may mean the append outcome is ambiguous; inspect the sheet before resending.

## 5. Submission deliverables
- [ ] Record Loom/YouTube demo: extension, dashboard, flow, login, waits, loop, variables, webhook results, n8n nodes, sheet rows and Slack messages.
- [ ] Capture real Browserflow screenshots (mandatory), n8n successful execution screenshots and Google Sheets/Slack evidence. Mask credentials and private data.
- [ ] Create a public GitHub repository and include this README, n8n export, architecture diagram (above), project screenshots and .gitignore.
- [ ] Verify public access to the repository and video before submitting LMS.
- [ ] Record actual execution IDs, product count and test results. Do not mark tests as passed without evidence.

Suggested .gitignore:
```gitignore
.env
.env.*
!.env.example
credentials/
*.key
*.pem
private-evidence/
node_modules/
```

## 6. Additional comments
Design assumptions: the demo product prices are USD and the target portal is authorized. The workflow accepts one product per request and normalizes names and numeric prices; it rejects malformed values. The n8n JSON does not automate Chrome itself; Browserflow visual configuration must be completed separately. Successful executions are retained for assessment evidence; review execution retention and do not use sensitive production data. The workflow appends on every valid request, so duplicate submissions may create duplicate rows. Do not automatically retry a request where storage may have succeeded. Use the actual error and execution evidence to describe challenges and resolutions in the LMS.

## References
- https://docs.browserflow.app/reference/browserflow-commands/control-flow/loop-elements
- https://docs.browserflow.app/reference/browserflow-commands/extract-data/get-element-text
- https://docs.browserflow.app/reference/browserflow-commands/utilities/make-http-request
- https://docs.browserflow.app/guides/variables
- https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/sheet-operations/

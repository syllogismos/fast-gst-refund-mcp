# Fast GST Refund

Generate Statement 3 and Annexure 3 (formerly Annexure B) Indian GST refund JSON, check records and get cited
preparation guidance without the GST offline Excel utilities. Version: **1.5.2**.

## Tools

| Tool                          | What it does                                                               |
| ----------------------------- | -------------------------------------------------------------------------- |
| `get_refund_checklist`        | Build a preparation checklist.                                             |
| `search_refund_guides`        | Find public preparation guidance.                                          |
| `read_refund_guide`           | Read a guide with sources and source-check dates.                          |
| `explain_upload_error`        | Explain Statement 3 and Annexure 3 upload issues.                          |
| `check_receipt_allocation`    | Check anonymous invoice-to-receipt allocation arithmetic.                  |
| `get_statement3_requirements` | List Statement 3 fields and the source records they need.                  |
| `validate_statement3`         | Check export invoices and bank-realisation records before generation.      |
| `generate_statement3`         | Create Statement 3 JSON from checked records.                              |
| `get_annexure_b_requirements` | List Annexure 3 fields and the source records they need.                   |
| `validate_annexure_b`         | Check purchase entries and reviewed ITC/reversal totals before generation. |
| `generate_annexure_b`         | Create Annexure 3 JSON from checked records.                               |

Try: “Help me check my Statement 3 entries and create the JSON”, “Tell me which
records Annexure 3 needs”, or “Check these anonymous invoice-to-receipt allocations”.
The included skill explains the requirements → validate → generate workflow. The
tools follow the revised RFD-01 of December 2026: Statement 3 JSON version 5.0
(one row per HSN/SAC line with its BRC/FIRC) and Annexure 3 version 1.0.

Guidance and checks are free. Downloads cost **₹499 + GST once per GSTIN and
refund period**, including both files and further downloads after corrections.
With OAuth and access for that GSTIN and period, the generator returns the file
directly. Otherwise it gives a 24-hour browser link for signing in and completing
the download. The user handles payment on the website. The assistant does not
charge a card, retrieve billing details or log into the GST portal. The taxpayer
reviews and uploads the files themselves.

## Connection and package contents

The endpoint is **https://fastgstrefund.com/mcp**, using Streamable HTTP. The
bundle holds manifests for Claude Code, Grok Build and OpenClaw, one usage skill
and the connection to that endpoint. It runs no code on your machine.

Add the bundle through your client's plugin directory or marketplace. Use a
client that supports the bundle's skill and a remote MCP connection.
[Direct MCP setup](https://fastgstrefund.com/for-agents/) is also available.

Sign-in is optional and happens only in the client's own connection flow. It
gives the generator tools access to files the account has paid for, and nothing
else on the account. Never put a sign-in code or a GST password in a tool input.

## Data and permissions

Only the validation and generation tools accept their documented taxpayer fields, with the
user's permission. Validation stores no records. Browser links expire after
24 hours. Keep identifiers and source documents out of the
five guidance/arithmetic tools; allocation checks use anonymous row references
and integer INR paise. Arithmetic validity does not determine tax eligibility.

The configured tool endpoint is `fastgstrefund.com`. Reading citations may also
involve the linked public sources. Operational analytics exclude tool arguments,
results and taxpayer identity; random request IDs are not persistent user IDs.
The [privacy page](https://fastgstrefund.com/privacy/) explains how to turn
analytics off.

## Updates, ownership and support

Maintained by Fast GST Refund, through the owner's
GitHub account, `syllogismos`. The public distribution repository contains no
hosted implementation or taxpayer records.

Package updates receive a new version. Marketplace records that pin a commit or
package version need their own update. Clients discover remote tool changes at
the stable endpoint. See the [connection guide](https://fastgstrefund.com/for-agents/)
for the current tools, authentication and pricing.

The [connector distribution licence](https://github.com/syllogismos/fast-gst-refund-mcp/blob/main/plugins/fast-gst-refund/LICENSE) permits installation, use and
unmodified redistribution of this bundle. The hosted implementation remains
proprietary and is not included.

[Support](https://fastgstrefund.com/support/) ·
[Privacy](https://fastgstrefund.com/privacy/) ·
[Terms](https://fastgstrefund.com/terms/)

Contact: support@fastgstrefund.com.

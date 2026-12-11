# Fast GST Refund

Generate Statement 3 and Annexure 3 (formerly Annexure B) Indian GST refund JSON, check records and get cited
preparation guidance without the GST offline Excel utilities. Version: **1.5.4**.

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

Guidance and checks are free. The files cost **₹499 + GST once per GSTIN and
refund period**, including both files and new copies after corrections.
With OAuth and access for that GSTIN and period, the generator returns the file
directly. Otherwise it gives a 24-hour browser link for signing in and getting
the files on the website. The user handles payment on the website. The assistant
does not charge a card, retrieve billing details or log into the GST portal. The
taxpayer reviews and uploads the files themselves.

## Connection and contents

The bundle connects to the Fast GST Refund MCP server over Streamable HTTP. It
holds manifests for Claude Code, Grok Build and OpenClaw, one usage skill and
that connection. It runs no code on your machine.

Add the bundle through your client's plugin directory or marketplace, in a
client that supports the bundle's skill and a remote MCP connection. The Fast GST
Refund website also explains a direct MCP connection.

Sign-in is optional and happens only in the client's own connection flow. It
gives the generator tools access to files the account has paid for, and nothing
else on the account. Never put a sign-in code or a GST password in a tool input.

## Data and permissions

Only the validation and generation tools accept their documented taxpayer fields, with the
user's permission. Validation stores no records. Browser links expire after
24 hours. Keep identifiers and source documents out of the
five guidance/arithmetic tools; allocation checks use anonymous row references
and integer INR paise. Arithmetic validity does not determine tax eligibility.

The tools run on the Fast GST Refund server. Reading citations may also involve
the linked public sources. Operational analytics exclude tool arguments, results
and taxpayer identity; random request IDs are not persistent user IDs. The Fast
GST Refund privacy page explains how to turn analytics off.

## Updates, ownership and support

Maintained by Fast GST Refund, through the owner's GitHub account,
`syllogismos`. The public distribution repository contains no hosted
implementation or taxpayer records.

Package updates receive a new version. Marketplace records that pin a commit or
package version need their own update. Clients discover remote tool changes at
the stable endpoint. The connection guide on the Fast GST Refund website lists
the current tools, authentication and pricing.

This bundle comes with a distribution licence that permits its use and
unmodified redistribution. The hosted implementation remains proprietary and is
not included. Support, privacy and terms pages are on the Fast GST Refund
website.

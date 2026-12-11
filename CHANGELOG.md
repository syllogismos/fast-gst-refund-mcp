# Changelog

## Connector bundle 1.5.6 — 12 December 2026

For the Claude plugin directory's policy: the Grok Build manifest leaves the
bundle. Its link fields were outside the Claude manifest and named the same
fields as the Claude manifest and the MCP connection. The Grok marketplace entry
stays pinned to an earlier commit. Skill, endpoint, tools and prices are
unchanged.

## Connector bundle 1.5.5 — 11 December 2026

For the Claude plugin directory's policy: the skill describes the generator's
browser page in plain words instead of naming its response and input fields, so
no plugin text names a link field. Behaviour, endpoint, tools and prices are
unchanged.

## Connector bundle 1.5.4 — 11 December 2026

For the Claude plugin directory's policy: no file inside the plugin names
another, and only the link fields and the MCP connection carry addresses. The
manifests drop the licence field that named the licence file; the plugin README
carries no addresses or file names (its links are in this README); the licence
names the website's Terms and Privacy pages instead of their addresses, with
the same permissions. Skill, endpoint, tools and prices are unchanged.

## Connector bundle 1.5.3 — 11 December 2026

The Claude manifest names the plugin "Fast GST Refund" again (displayName), the
name on its directory listing. Nothing else changes.

## Connector bundle 1.5.2 — 11 December 2026

No commands, settings-file names or web addresses inside the plugin files, for
the Claude plugin directory's policy. The skill and the manifests' descriptions
carry no addresses: links stay in the manifests' link fields and in this
repository's README files. The Claude manifest drops its listing-only fields and
contact email, the Grok manifest its email and logo, and the npm package file
is removed. Skill workflow, endpoint, tools and prices are unchanged.

## Connector bundle 1.5.1 — 8 December 2026

No image files in the bundle, so that every file can be reviewed as text: the
icon PNGs are removed, and the Grok manifest's logo points to
https://fastgstrefund.com/logo-512.png. The Claude manifest gains a display
name and support, terms and documentation links. Skill, endpoint, tools and
prices are unchanged.

## Connector bundle 1.5.0 — 6 December 2026

Follows the revised RFD-01 of December 2026. Statement 3 is written in JSON
version 5.0: one row per HSN/SAC line with its BRC/FIRC, and no separate
receipts list. Annexure B is now called Annexure 3 (formerly Annexure B). The
skill and README describe the new layout. The endpoint, tool names, sign-in and
prices are unchanged. The registry manifest in `server.json` stays at 1.3.1.

## Connector bundle and registry metadata 1.3.1 — 8 October 2026

Adds Statement 3 and Annexure B JSON preparation to the original five guidance
and arithmetic tools. Each document has separate requirements, validation and
generation tools, for eleven tools in total. The skill follows that order and
uses the host-managed MCP connection for OAuth.

Guidance and validation are free and need no account. File downloads use an
account with access for the GSTIN and refund period, either through OAuth or a
24-hour browser handoff. Both files and corrections cost ₹499 + GST once per
GSTIN and refund period. The taxpayer reviews and uploads the files to the GST
portal. The hosted service remains at https://fastgstrefund.com/mcp.

## Registry metadata 1.0.0 — 3 October 2026

Initial public distribution metadata: five free tools, Streamable HTTP and no
account or API key. Registry identity: `com.fastgstrefund/fast-gst-refund`.

## Connector bundle 1.0.0 — 3 October 2026

Initial skill and remote MCP connector bundle for compatible Grok Build,
OpenClaw and Claude Code clients. This version covered preparation checklists,
cited guides, upload-error explanations and anonymous allocation arithmetic.

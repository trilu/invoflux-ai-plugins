# Invoflux AI plugins

The Invoflux connector and skills for AI assistants. The connector itself works with any MCP client by URL; this repo carries the packaging an assistant needs on top (today: the Claude Code plugin). Invoflux collects a company's invoices from email, e-Factura (ANAF SPV) and uploads, files them, and matches them with bank transactions.

## What you get

- **The Invoflux connector** (`https://mcp.invoflux.com/mcp`). You choose what it may do when you connect: read only, read and act, and (separately, off by default) prepare invoices.
  - **Read:** invoices, bank transactions, suppliers, spending and what you owe.
  - **Act on your books:** send documents to Invoflux, link or unlink a payment and its invoice, record or undo a cash payment, edit invoice fields, tag, note, mark duplicates, ignore a document (and restore it), move an invoice to another of your companies, start an e-Factura or bank sync, run automatic matching and build period exports.
  - **Share:** create a link to an invoice PDF that anyone with the link can open for 7 days, short-lived download links, and a link for uploading a document.
  - **Issue invoices:** the assistant prepares a draft and asks for your confirmation. Nothing is issued until you open the link, signed in to Invoflux, and confirm that exact draft. On your confirmation the invoice gets its number and, when the request says so, is sent to e-Factura (ANAF) and emailed to your client. An issued invoice is final; only a credit note reverses it.
  - **For accounting firms** (these tools appear only for an accountant's account): see each client's missing documents and month-close status, mark an invoice reviewed, invite a client by email (the email is sent at once), revoke a pending invitation, and set up a client company your firm manages.
  - **Limits:** it never deletes invoices, never sends or receives payments, and never issues an invoice or sends one to e-Factura without your confirmation in Invoflux. Every action is recorded.
- **Skills:**
  - `month-end-close`: check that a month is complete.
  - `find-missing-invoices`: payments with no invoice, by supplier.
  - `send-receipts-to-invoflux`: the right way to send a document from the chat.
  - `accountant-monday-status`: a weekly status across an accountant's clients.

## Install

In Claude Code:

```
/plugin marketplace add trilu/invoflux-ai-plugins
/plugin install invoflux@invoflux
```

The first tool call opens the Invoflux sign-in and consent screen.

## Links

- Setup and tool list: https://invoflux.com/en/developers
- Privacy policy: https://invoflux.com/en/privacy
- Terms: https://invoflux.com/en/terms
- Support: hello@invoflux.com

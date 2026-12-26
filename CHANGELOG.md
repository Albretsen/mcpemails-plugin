# Changelog

## 2.0.1 - 2026-12-26

- Each draft is sent with a key made from the mailbox and the draft, so two emails to the same person on one day cannot be mistaken for each other. The skill also says what to do when a send is still running or has failed.
- Cc and Bcc are read back after a new draft is saved.
- The descriptions of the reply, cleanup and follow-up skills say more clearly when to load them. A request to delete emails, also a single one, loads the cleanup skill, which shows a plan first.
- The daily brief and triage name notices about your own accounts, and the brief says that it covers the inbox only.
- Connection help covers Claude Code.

## 2.0.0 - 2026-12-26

- The plugin now uses the MCPEmails Mailboxes connector at `https://inbox.mcpemails.com/mcp`.
- Mailboxes are connected by signing in on the provider's own page: Microsoft, Fastmail or Zoho.
- All six skills are rewritten for the tools of this connector.
- It replaces MCPEmails' general connector (`https://mcpemails.com/api/mcp`), where many mailboxes are connected with an app password. Mailboxes at Gmail, iCloud and other IMAP providers are not supported in this version.

## 1.1.0 - 2026-12-07 and 1.0.0 - 2026-11-11

- Earlier versions, built on the general connector.

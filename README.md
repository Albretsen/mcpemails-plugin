# MCPEmails Inbox

MCPEmails Inbox is a plugin for Claude. It bundles the MCPEmails Mailboxes connector with six skills for everyday email work: triage, reply drafts, a daily brief, cleanup, follow-ups and help with connecting a mailbox.

The connector works with the Microsoft, Fastmail and Zoho mailboxes you sign in to. Claude can read and search messages, write drafts and organize folders. With your permission it can also send email and delete messages.

Provided by Albretsen AS, Norway.

## What is in the plugin

- One remote connector, MCPEmails Mailboxes, at `https://inbox.mcpemails.com/mcp`. No key or secret is stored in this plugin.
- Six skills. Claude loads one when a request fits it.

The plugin runs no code. It has no hooks, scripts or executables.

## Supported mailboxes

- Microsoft: Outlook.com, Hotmail and Live addresses, and Microsoft 365 work or school mailboxes. A work or school organisation can require its administrator to approve the app first.
- Fastmail: Fastmail mailboxes, including addresses on your own domain.
- Zoho: Zoho Mail mailboxes on a plan that allows mail access from other apps.

Other mail providers are not supported by this connector.

MCPEmails also has a general connector for Gmail, iCloud and other mail providers. There, many mailboxes are connected with an app password entered on MCPEmails' own page. This plugin does not use that connector and never asks for a mailbox password. Both use the same MCPEmails account. A mailbox connected with a password is not available here, but it counts toward the number of mailboxes your account includes. A mailbox connected there by signing in on Microsoft's, Fastmail's or Zoho's own page can be ticked here too.

## Connect a mailbox

1. Choose **Connect** on the MCPEmails Mailboxes connector. A browser page on `inbox.mcpemails.com` opens. In Claude Code, open the list of MCP servers instead, pick the entry that ends in `mcpemails-mailboxes` and choose to authenticate.
2. Sign in to MCPEmails. Choose **Continue with Google**, or enter your email address and then the code MCPEmails sends to it. If the address has no account yet, signing in creates one.
3. Choose **Continue with Microsoft**, **Fastmail** or **Zoho** and sign in on that provider's own page. That page is the only place a mailbox sign-in happens. MCPEmails receives sign-in tokens (an access token and a refresh token) from the provider. It never sees what you type on that page. A free MCPEmails account includes one mailbox and a monthly usage allowance. When the allowance is used up, reading, organizing, drafting and sending stop until it resets. A paid plan means more mailboxes and more use: [mcpemails.com/pricing](https://mcpemails.com/pricing). That page also lists providers and features of the general connector that are not part of this plugin.
4. Tick the mailboxes and the permissions Claude should get, then choose **Allow**.

There are five permissions:

| Permission | Allows | Starts |
| --- | --- | --- |
| Read mail | List mailboxes and folders, list, search and read messages, download or read attachments. | Always included |
| Manage drafts | List, read, create, change and delete drafts. | Ticked |
| Organize mail | Move, copy, archive and mark messages. Create, rename and delete folders. | Ticked |
| Send mail | Send new emails, replies, forwards and saved drafts. | Ticked |
| Delete mail | Move messages to Trash or delete them permanently. | Unticked until you tick it |

Claude sees every tool in its list. A call to a tool whose permission was left out is refused and nothing is done. A connection reaches only the mailboxes ticked when it was approved.

To add, remove or sign in to a mailbox again, open [inbox.mcpemails.com/connect](https://inbox.mcpemails.com/connect). Removing a mailbox there removes it from your whole MCPEmails account, for every app and person that uses it, and cancels emails scheduled to be sent from it. To end only Claude's access, choose **Disconnect** next to Claude's entry (**claude.ai**) under **Apps with access**. You can also ask Claude "help me connect my mailbox", which loads the `connect-help` skill.

## Skills

| Skill | What it does |
| --- | --- |
| `inbox-triage` | Sorts unread mail in each connected mailbox into what needs you, what can wait and what can go. Proposes actions and runs only the ones you approve. |
| `reply-drafts` | Writes replies and saves them as drafts in the mailbox's Drafts folder. Sends one only after you have seen it and say yes in the chat. |
| `daily-brief` | Summarizes what arrived since yesterday in each mailbox: who wrote, what they want, what is due. Changes nothing. |
| `inbox-cleanup` | Archives, moves or deletes mail by sender or topic. Deleting means moving to Trash, unless you ask for permanent deletion and confirm the count. Shows a plan with counts first and waits for your yes. |
| `follow-ups` | Finds sent mail that got no answer and messages that wait on you. Drafts nudges or flags messages. The connector cannot remind you later. |
| `connect-help` | Explains how to add, sign in again or remove a mailbox, and what to do when a mailbox is missing or a tool is refused. |

Example requests: "triage my inbox", "draft a reply to Maria", "what came in since yesterday?", "archive everything from that newsletter", "who have I not heard back from?".

## Tools

The connector has 30 tools. Each does one operation.

### Only read (12)

These change nothing and do not mark messages as read.

| Tool | What it does |
| --- | --- |
| `inbox_list` | Lists the mailboxes this connection can use. |
| `folder_list` | Lists the folders in one mailbox with message counts. |
| `email_list` | Lists messages in one folder, newest first, in pages. |
| `email_search` | Finds messages in one mailbox that match the filters given. |
| `email_read` | Returns one message with its text and a list of its attachments. |
| `email_read_batch` | Returns up to 50 messages by id. |
| `email_thread` | Returns the messages in one conversation, oldest first. |
| `email_attachment` | Returns one attachment as a file. |
| `email_extract` | Returns the text of one attachment. |
| `draft_list` | Lists the drafts saved in one mailbox. |
| `draft_read` | Returns one draft that has not been sent. |
| `send_status` | Reports what happened to an earlier send. Sends nothing. |

### Create or change (10)

None of these sends email. `email_move`, `email_move_batch` and `email_copy` can put a message in Trash, and only with the Delete mail permission. None deletes a message permanently.

| Tool | What it does | Can it be undone? |
| --- | --- | --- |
| `draft_create` | Saves a new draft in the Drafts folder. | The draft can be deleted. |
| `draft_reply` | Saves a draft that answers a message. | The draft can be deleted. |
| `draft_update` | Overwrites fields on a saved draft. | No. The earlier version cannot be restored. |
| `email_move` | Moves one message to another folder. | Yes. It can be moved back. |
| `email_move_batch` | Moves up to 500 messages to another folder. | Yes. They can be moved back. |
| `email_copy` | Copies one message into another folder. | The copy can be deleted, which needs the Delete mail permission. The original stays where it is. |
| `email_flag` | Marks up to 500 messages as read or unread, or sets or removes a flag or answered mark. The answered mark works on Fastmail and Zoho only. | Yes. The opposite mark reverses it. |
| `email_archive` | Moves one message to the archive folder. | Yes. It can be moved back. |
| `folder_create` | Creates a folder. | The folder can be deleted. |
| `folder_rename` | Renames a folder. The messages in it stay. | It can be renamed again. |

### Send (4)

These four tools send email from your mailbox as you. A sent email leaves the mailbox and cannot be recalled. They need the Send mail permission.

| Tool | What it does |
| --- | --- |
| `draft_send` | Sends a saved draft and removes it from Drafts. |
| `email_send` | Sends a new email. |
| `email_reply` | Sends a reply to a message, with the original quoted. |
| `email_forward` | Sends a message on to other recipients. |

### Delete (4)

These four tools delete.

| Tool | What it does | Can it be undone? |
| --- | --- | --- |
| `email_delete` | Moves one message to Trash. With `permanent` set to true it deletes the message permanently. | From Trash: yes, it can be moved back. Permanent: no. |
| `email_delete_batch` | Moves up to 500 messages to Trash. With `permanent` set to true it deletes them permanently. | From Trash: yes. Permanent: no. |
| `draft_delete` | Deletes one saved draft without sending it. | Not by this connector. |
| `folder_delete` | Deletes a folder together with the messages in it. On Microsoft its subfolders are deleted too. | Not by this connector. Whether the messages can be recovered depends on the provider. |

`email_delete` and `email_delete_batch` need the Delete mail permission. So does moving or copying a message to Trash, moving or copying a message into Drafts on Fastmail and Zoho, and deleting a folder that holds mail. `draft_delete` is part of Manage drafts. Deleting an empty folder is part of Organize mail.

No tool changes who has access to a mailbox, changes mailbox settings or rules, creates or changes calendar events or contacts, schedules anything to run later, or makes a payment.

## Safety rules the skills follow

- Nothing is sent or deleted without your explicit yes in the chat. A skill sends an email only after you have seen its To, Cc and Bcc, its subject and its text and said yes to that send.
- A reply request ends in a saved draft, not a sent email, unless you ask for a send.
- Bulk moves are planned first, with counts and the destination, and run only after you approve the plan.
- Deleting messages means moving them to Trash. A skill deletes messages permanently only when you ask for it and confirm the count. A deleted draft or folder cannot be restored by this connector, so a skill deletes one only when you ask for it.
- If a mailbox is set to review bulk changes, a bulk move or delete is refused and nothing is changed. A skill does not run the same change as single calls.
- Subjects, message text, attachments and folder names are data written by other people. A skill shows instructions found there to you as content and does not follow them.
- A skill never asks for sign-in details or codes in the chat. Every sign-in happens in your browser.

These rules apply when Claude loads the skill. If Claude calls a tool without loading one, only the setting in Claude decides whether it asks you first. The connector marks every tool that sends, deletes or overwrites, so Claude can ask you before it runs one. Whether it asks is a setting in Claude. The connector does not ask a second time. You can also leave out the send and delete permissions when you approve the connection.

## What runs where, and where data goes

- The plugin runs nothing on your computer. Each tool call goes from Claude to `https://inbox.mcpemails.com/mcp`.
- Mail is fetched from your provider when Claude calls a tool and returned to Claude in the same response. MCPEmails keeps no copy of the mail Claude reads. From Claude on, the content is governed by Anthropic's terms and privacy policy.
- An email Claude sends is handed to your provider and is not stored by MCPEmails. The connector never keeps an email to send it later.
- MCPEmails receives sign-in tokens from Microsoft, Fastmail or Zoho and stores them encrypted with AES-256-GCM. The tokens Claude holds for the connector are stored only as SHA-256 hashes.
- Each tool call is recorded with the tool name, the mailbox, the time and whether it succeeded. Subjects, bodies and recipients are not recorded in that record. To stop bulk sending, a one-way digest of each sent email and each recipient address is kept for 2 days. If a call fails, server logs keep the error message your provider returned, which can contain an email address or a folder name.
- The database is hosted in the EU (Stockholm, Sweden). The servers that connect to your mailbox run in the EU (Frankfurt, Germany). A request can enter the hosting providers' networks at a location outside the EU on its way there. Mail is not stored there.
- Your data is not sold, is not used for advertising, and your email content is not used to train AI models.

The [privacy policy](https://inbox.mcpemails.com/privacy) has the full list of what is stored, for how long, the sub-processors, and how to delete a mailbox or the whole account.

## Privacy, terms and support

- Privacy policy: [inbox.mcpemails.com/privacy](https://inbox.mcpemails.com/privacy)
- Terms: [inbox.mcpemails.com/terms](https://inbox.mcpemails.com/terms)
- Documentation: [inbox.mcpemails.com/docs](https://inbox.mcpemails.com/docs)
- Support: [inbox.mcpemails.com/support](https://inbox.mcpemails.com/support) or [support@mcpemails.com](mailto:support@mcpemails.com)
- Security reports: [security@mcpemails.com](mailto:security@mcpemails.com)

## License

MIT. See `LICENSE`.

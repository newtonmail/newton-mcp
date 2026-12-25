<p align="center">
  <a href="https://newtonhq.com">
    <img src="https://account.newtonhq.com/newton-icon.png" alt="Newton Mail" width="96">
  </a>
</p>

<h1 align="center">Newton Mail MCP server</h1>

<p align="center">
  Let Claude, ChatGPT, Cursor and other AI assistants read, search, send and organize your email.<br>
  Gmail, Outlook and IMAP through one connection, with access you approve and can take back.
</p>

<p align="center">
  <a href="https://newtonhq.com">newtonhq.com</a> ·
  <a href="https://newtonhq.com/help/supercharge/connect-newton-to-claude-or-chatgpt-mcp">Setup guide</a> ·
  <a href="https://x.com/newtonmailapp">X (Twitter)</a> ·
  <a href="https://chat.whatsapp.com/BSkhEO62SNn4PHygYC52tA">Community</a> ·
  <a href="https://newtonhq.com/privacy">Privacy</a>
</p>

<p align="center">
  <a href="https://newtonhq.com">
    <img src="https://raw.githubusercontent.com/newtonmail/newton-mcp/main/assets/newton-mail.png" alt="The Newton Mail inbox" width="880">
  </a>
</p>

---

[Newton](https://newtonhq.com) is an email app for Mac, Windows, iOS and Android. Its MCP
server gives an AI assistant the same mailbox you use in the app: every Gmail, Outlook and
IMAP account you have linked in Newton, reached through one server.

## Server URL

```
https://account.newtonhq.com/mcp
```

It is a remote server (Streamable HTTP) with OAuth sign-in. There is nothing to install and
no API key to manage.

You need a Newton account with at least one email account linked. [Get Newton](https://newtonhq.com).

## Connect

### Claude

1. Open Claude and select **Plugins** in the sidebar.
2. Click **Add** and choose **Add custom connector**.
3. Paste the server URL and confirm.
4. Click **Connect**. A browser window opens.
5. Sign in to your Newton account and approve the access request.
6. Newton now appears in your connector list. Enable it in a chat to use it.

[Anthropic's guide to custom connectors](https://support.anthropic.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)

### ChatGPT

1. Open ChatGPT and select **Plugins** in the sidebar.
2. Click **+** and choose **Add custom MCP server** (needs a plan where custom connectors are available).
3. Paste the server URL and confirm.
4. Sign in to your Newton account and approve the access request.
5. Newton is now available from the tools menu in a chat.

[OpenAI's guide to connectors](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt)

### Cursor

Add Newton to `~/.cursor/mcp.json`, then sign in when Cursor asks:

```json
{
  "mcpServers": {
    "newton": {
      "url": "https://account.newtonhq.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http newton https://account.newtonhq.com/mcp
```

Then run `/mcp` inside Claude Code and sign in.

### Other clients

Add a remote (HTTP) MCP server with the URL above. The client needs to support OAuth
sign-in; it registers itself with Newton the first time you connect.

## What an assistant can do

**Read** (permission: read your email)

| Tool             | What it does                                                   |
| ---------------- | -------------------------------------------------------------- |
| `list_accounts`  | See which email accounts are connected to Newton               |
| `search_emails`  | Find email by sender, recipient, subject, date, or attachments |
| `get_email`      | Open a specific message or a full thread                       |
| `get_attachment` | Open a file attached to an email                               |
| `list_labels`    | See an account's labels or folders                             |
| `get_schedule`   | List or inspect scheduled emails                               |

**Send and organize** (permission: send email, manage drafts, and organize your inbox)

| Tool              | What it does                                         |
| ----------------- | ---------------------------------------------------- |
| `send_email`      | Send a new email, a reply or a forward               |
| `create_draft`    | Write a draft without sending it                     |
| `update_draft`    | Change a draft's recipients, subject, or body        |
| `delete_draft`    | Remove a draft                                       |
| `schedule_email`  | Queue an email to go out at a future time            |
| `update_schedule` | Reschedule, edit, or cancel a pending send           |
| `archive_thread`  | Archive a conversation, or move it back to the Inbox |
| `move_to_label`   | File a conversation under a label or folder          |
| `mark_read`       | Change whether a conversation is read                |
| `star_thread`     | Star or unstar a conversation (flag in Outlook)      |

Email an assistant sends looks like email you send from Newton: it carries your default
signature, can go out from your send-as aliases, quotes the original on a reply, and can
include attachments.

The server also offers four ready-made prompts to clients that show them:

| Prompt            | What it does                                                           |
| ----------------- | ---------------------------------------------------------------------- |
| `catch_me_up`     | Summarize email since a given time and surface what needs attention    |
| `draft_reply`     | Draft a reply to the latest email from a sender, in context            |
| `find_attachment` | Find the email carrying an attachment you describe                     |
| `triage_unread`   | Walk through unread email one at a time and suggest an action for each |

## Try it

> Catch me up on today's email. What needs a reply from me?

> Find the invoice Acme sent last month and tell me the amount due.

> Draft a reply to Priya's last email: say yes to Thursday and ask for the agenda. Don't send it yet.

> Archive this week's unread newsletters.

> Schedule that reply for Monday at 9am.

## Access and control

- **You approve every connection.** Connecting opens Newton's sign-in and a consent screen
  that names the assistant and what it is asking for. The assistant gets a Newton access
  token; it never sees your email password or your Google or Microsoft sign-in.
- **Two permissions.** Read (read your email), and Send (send email, manage drafts and
  organize your inbox).
- **Disconnect whenever you like.** In Newton, open Settings → Supercharge → MCP Server, or
  go to [account.newtonhq.com/connected-apps](https://account.newtonhq.com/connected-apps).
  The assistant loses access right away.
- **No deleting mail.** An assistant cannot delete your email or move it to Trash or Spam.
  It can delete drafts.

See the [privacy policy](https://newtonhq.com/privacy) and [terms](https://newtonhq.com/terms).

## Help

- [Connect Newton to Claude or ChatGPT](https://newtonhq.com/help/supercharge/connect-newton-to-claude-or-chatgpt-mcp)
- Email [hello@newtonhq.com](mailto:hello@newtonhq.com)
- Join the [Newton community](https://chat.whatsapp.com/BSkhEO62SNn4PHygYC52tA) on WhatsApp
- Follow [@newtonmailapp](https://x.com/newtonmailapp) on X

---

<p align="center">
  Built by the <a href="https://newtonhq.com">Newton Mail</a> team.
</p>

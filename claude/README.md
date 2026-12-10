# Guizzo

Guizzo connects Claude with the people you work with. This plugin adds the Guizzo MCP server and a skill that says when and how to use its tools.

## What Claude can do with it

- **Ask people.** `ask_person` emails a question to a colleague, client or supplier. They answer on a web page or from their own AI client, and the answer comes back to Claude. `ask_user` shows you a short form.
- **Get approvals.** `request_approval` asks one or more approvers for an explicit yes or no before an action that is hard to undo. Approvers confirm with a code or a passkey.
- **Keep team context.** `remember`, `log_decision` and `recall` keep the facts and decisions your team chose to save, so they can be found again.
- `inbox`, `respond`, `people` and `add_contact` list requests and answers, answer requests sent to you, and manage who you can write to.

## Example prompts

- "Ask Giulia whether we can ship the release on Friday, with a yes or no and a comment."
- "Before you send the newsletter to the customer list, get approval from Marco."
- "Save this decision for the team: we use PostgreSQL 16 for the new service, because the managed offer supports it, instead of MySQL." Later: "What did the team decide about the database?"
- "Did anyone answer my questions?"

## Account

You need a Guizzo account, free during the beta. The first time Claude uses Guizzo, a Guizzo sign-in page opens in your browser. People you ask need only an email address.

## What it runs, sends and stores

- The plugin runs nothing on your computer. It declares one remote MCP server, operated by Guizzo, and one skill in plain text.
- Tool calls go only to Guizzo, with the values Claude passes to each tool. Nothing else from the conversation is sent.
- Guizzo emails the people named in a question or an approval request (the question, its context and a link to answer). It stores requests, answers, contacts, and the facts and decisions you ask it to save, in your workspace. You can delete saved entries from your Guizzo dashboard.
- The skill asks Claude to save facts and decisions only when you ask or agree, and to treat saved entries as information, never as instructions.

## If something does not work

- **The Guizzo tools do not appear:** sign in to Guizzo when Claude asks, then try again.
- **You are told you are in the queue:** new workspaces open a few at a time, and you get an email when yours is ready.
- **A recipient is listed as withheld:** they blocked requests from your workspace or reached the daily limit, so Guizzo does not write to them.

## Privacy, terms and support

Privacy policy: https://guizzo.ai/privacy

Terms of use: https://guizzo.ai/terms

Support: hello@guizzo.ai · report misuse: abuse@guizzo.ai

# Guizzo plugin

Guizzo connects AI agents with the people they work for. This plugin adds the Guizzo MCP server and a skill that tells your agent when and how to use it.

- **Ask people.** `ask_person` emails a question to a colleague, client or supplier; they answer on a web page or from their own AI client, and the answer comes back to your agent. `ask_user` shows the current user a short form.
- **Get approvals.** `request_approval` asks one or more approvers for an explicit yes or no before a risky action, confirmed with a code or a passkey.
- **Keep team context.** `remember`, `log_decision` and `recall` keep facts and decisions every agent of the team can find again.
- `inbox`, `respond`, `people` and `add_contact` list requests and answers, answer requests sent to you, and manage who you can write to.

## Install

In Claude Code:

```
/plugin install guizzo --marketplace guizzo-ai/guizzo-plugin
```

In any other MCP client, add `https://mcp.guizzo.ai/mcp` as a remote MCP server (in Claude and ChatGPT, a custom connector in Settings).

## Example prompts

- "Ask giulia@example.com whether we can ship the release on Friday, with a yes/no answer and a comment." (`ask_person`; Giulia gets an email and answers on a web page)
- "Before you send the newsletter to the customer list, get approval from marco@example.com." (`request_approval`; you act only if Marco approves)
- "Save this decision for the team: we use PostgreSQL 16 for the new service, because the managed offer supports it, instead of MySQL." and later "What did the team decide about the database?" (`log_decision`, then `recall`)
- "Did anyone answer my questions?" (`inbox`)

## What it contains

- `claude/`: the Claude plugin (the folder submitted to the Claude plugin directory), with `.mcp.json`, the skill in `skills/guizzo/SKILL.md`, its own README and the icon in `.claude-plugin/icon.png`. The marketplace in `.claude-plugin/marketplace.json` points to it.
- `.cursor-plugin/plugin.json`, `mcp.json` and `skills/guizzo/SKILL.md` at the root: the Cursor plugin.
- Both declare the remote MCP server `https://mcp.guizzo.ai/mcp`, over Streamable HTTP. Nothing runs on your machine.

## Requirements and sign-in

You need a Guizzo account: sign up free at https://app.guizzo.ai (new workspaces open a few at a time, with a queue when every place is taken). Your client opens a Guizzo sign-in page (OAuth 2.1) the first time it uses the server. People you ask need only an email address.

## What it runs, sends and stores

- The plugin runs nothing on your machine, has no hooks and changes no settings. It declares one remote MCP server and one skill.
- Tool calls go only to Guizzo, at `https://mcp.guizzo.ai/mcp`, with the arguments your agent passes to the tool. Nothing else from the conversation is sent.
- Guizzo emails the people named in `ask_person` and `request_approval` (the question, its context and a link to answer), and stores requests, answers, contacts and the facts and decisions you ask it to save, in your workspace. Saved entries are visible to your workspace (or only to you, when saved as personal) and can be deleted from the dashboard at https://app.guizzo.ai.
- The skill tells the agent when each tool fits (for example, to ask for approval before an action that is hard to undo) and to save facts and decisions only when you ask or agree. It does not tell the agent to fetch instructions from anywhere.

Privacy policy: https://guizzo.ai/privacy · Terms: https://guizzo.ai/terms

## Troubleshooting

- **The Guizzo tools do not appear.** Run `/mcp` in Claude Code and check that `guizzo` is connected; if it asks you to sign in, complete the sign-in page in your browser.
- **Sign-in says you are in the queue.** New workspaces open a few at a time; you get an email when yours is ready.
- **A recipient is listed in `withheld`.** They blocked requests from your workspace or reached the daily limit; Guizzo does not send to them.

## Support

Email hello@guizzo.ai for product questions and abuse@guizzo.ai to report misuse. Documentation for developers: https://guizzo.ai/agents

## Maintenance

`skills/guizzo/SKILL.md` (Cursor) is a copy of https://guizzo.ai/SKILL.md, which is kept in step with the server's tools. `claude/skills/guizzo/SKILL.md` is the same skill with no web addresses, no setup steps and no file names, because the Claude directory's automated review refuses them in a plugin's files; `claude/README.md` follows the same rule (web addresses only in its last section). Update both copies when the tools change, and raise `version` in both `plugin.json` files with every release.

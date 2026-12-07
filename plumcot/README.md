# PlumcotAI for Claude

PlumcotAI is the AI workforce for construction companies: Agents that read bid packages, level vendor quotes, build
scope sheets and keep what the company learns. This plugin brings your PlumcotAI projects and your organization's
memory into Claude.

## What it does

- **Your projects, in the chat.** Ask what needs you, open a project, and see its steps, its Agent sessions and their
  results in PlumcotAI's own panel.
- **Reviews you can question.** Open an Agent's review (a scope sheet, vendor quotes, bid items) and ask Claude what to
  check: which supplier is lowest on each item, which lines have no quantity, what a flag means.
- **Acts for you when you ask.** Create a project, start an Agent on a step, comment on a line, message your team, or
  approve or reject an Agent's work. Each one runs as you, with your permissions, and only when you ask.
- **Your company's memory, with sources.** Ask about a past job, a trade or a sub, and Claude answers from the facts,
  notes and documents PlumcotAI keeps, citing where each came from. When you tell Claude something worth keeping, it
  can send it to PlumcotAI, where a person approves it before it is kept.

## How to use it

1. In Claude, add it from Customize, Plugins (or your organization's plugins). In Claude Code:
   `/plugin marketplace add plumcot-ai/claude-plugins`, then `/plugin install plumcot@plumcot`.
2. Connect **PlumcotAI** on the plugin's Connectors tab and sign in with your PlumcotAI account. On Team and
   Enterprise plans an owner adds the connector for the organization.
3. Ask, for example: "What's waiting on me in PlumcotAI?", "Open the vendor quote review for Cedar Ridge. Who is
   lowest on each item?" or "What did we carry for curtain wall on our last school job?"

## What data it sends

Claude sends PlumcotAI only the arguments of each tool call: your search words, a project, session or record id, and
what you asked it to add or change (a project's details, a note, a comment, a message, a decision). Files reach
PlumcotAI only when you pick them with Upload files in the panel. The plugin never reads Claude's memory, your other
chats or the files you share with Claude. PlumcotAI applies your account's access: you see and change only what you
may in PlumcotAI, and your organization's administrators can turn AI apps off or end any connection.

Privacy policy: https://plumcot.ai/privacy. Support: alicia@plumcot.ai.

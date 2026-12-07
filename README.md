# PlumcotAI plugins for Claude

PlumcotAI is the AI workforce for construction companies. This repository is the PlumcotAI plugin marketplace for
Claude: install the `plumcot` plugin to work with your PlumcotAI projects in Claude (open projects, question an
Agent's review, start Agents, approve or reject their work) and to ask what your company knows, with sources.

| Plugin | What it does |
|---|---|
| [`plumcot`](plumcot/) | The PlumcotAI connector and two skills: `plumcot-projects` and `plumcot-memory` |

## Install

- **Claude (web, desktop, Cowork):** Customize, Plugins, add a marketplace, `plumcot-ai/claude-plugins`, then install
  **PlumcotAI** and connect it on its Connectors tab. On Team and Enterprise plans an owner can add it for everyone.
- **Claude Code:** `/plugin marketplace add plumcot-ai/claude-plugins`, then `/plugin install plumcot@plumcot`.

You sign in with your PlumcotAI account. PlumcotAI shows what Claude may do and asks before connecting.

Privacy policy: https://plumcot.ai/privacy. Support: alicia@plumcot.ai.

License: MIT, copyright SNY AI, Inc. The PlumcotAI name and logo are not licensed.

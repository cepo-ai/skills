# Choose a connection

Use the host's available integrations, tool discovery or connector instructions. A skill installation by itself grants no access.

- **Plugin or MCP server.** Look for a CEPO service identity, tool descriptions and compatible inputs and outputs. Names such as `kb_search` are hints. Server aliases and tool prefixes vary. Generic task tools alone do not establish that the service is CEPO.
- **Another provider or connector skill.** Read its documented interface and use the operations it actually exposes. If it offers an authenticated way to act, keep the same account and scope. If it only explains setup, treat it as setup guidance. Do not delegate back to this skill.
- **Several connections.** Honor an explicit choice. Otherwise use the unambiguous connection established for this request. If the target is unclear, ask which account or workspace to use before reading records. Never combine accounts or silently switch to a more privileged connection.
- **No usable connection.** Explain which capability is missing. For MCP, direct the user to create or select a connection in CEPO's MCP Hub with the needed tools, then connect it through the host's authentication flow. Keep credentials out of chat and skill files. Offer a draft when useful.

On a change of account, endpoint or permissions, discard prior tool mappings, guides and record IDs. Resolve the target again before continuing.

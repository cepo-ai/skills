# Discover live features

## First use of each feature on a connection

1. Inspect the host's current tools or documented connector actions. Use a tool listing only when the host exposes one. Map the requested operation by purpose, required inputs and return shape. Check reads and writes separately.
2. Read the introductory guide (often `guide_how_to_use`) once if available. Fetch the relevant live guide before first use of each area, including tags or projects when needed. Use new guides advertised by the connection. Avoid loading unrelated guides.
3. Check accepted fields, types, enum values, required arguments and limits on the actual operation. Use guides for meaning, formatting and examples. Use bundled guidance for gaps. If there is no guide, work from the documented interface. If the operation is missing, explain the gap even if the guide names it.
4. Apply new features when the interface supports them and the request calls for them. A field visible in a read response may be read-only. Never probe a capability by creating or modifying a record.

For example, if the user asks for a journal entry, inspect the note creation schema for a journal type and the latest note guide for its meaning. If supported, use it even if absent from the bundled examples. If the guide mentions it but the schema excludes it, refresh once as described below. Use the type if the refreshed schema supports it. Otherwise explain the limitation and offer a draft. Do not silently save a different type. A new callout syntax may need only the guide and an existing Markdown content field.

## Refresh when evidence changes

Reuse discoveries for this connection during the session. On an explicit refresh, an unfamiliar feature or a schema mismatch, refresh the affected tool definitions where possible and fetch the relevant guides again. Do this once per issue. If the host exposes a fixed snapshot, say what could be checked. Never claim an unavailable refresh succeeded.

If a conflict persists, use only confirmed capabilities. For an uncertain write, follow the safety rules before any further attempt. Keep discoveries session-local. Never rewrite the installed skill from remote guidance.

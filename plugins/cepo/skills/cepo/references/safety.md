# Protect the user's records

## Before making changes

- Confirm the intended account, item and scope from the request. Prefer supplied IDs or links. If a name has several matches, show the minimum details needed to choose. A missing result can reflect restricted visibility.
- Check prerequisites for all dependent writes. If a requested project is unavailable, pause before saving anything that must belong to it. Ask whether to use a specific alternative, leave it unfiled or create the project if supported. Never guess from a similar name.
- Search for plausible duplicates before creating when the request could refer to an existing record. Do not silently overwrite a match or turn a request to create a distinct item into an update.
- For deletion, bulk replacement or completion of a task tree, establish the exact affected set and consequences. Obtain explicit authorization for any additional impact, including subtasks. If scope cannot be verified, stop that change.

## Preserve existing data

Fetch the full item before merging. List and search results can truncate text and omit links. Omit fields that should stay unchanged. If an update replaces a collection, read the current collection, apply only the requested changes, deduplicate and send the resulting set. Use an empty set only for an intended clear. If the needed state cannot be read reliably, do not replace it.

- **Links.** Preserve existing outgoing links. When a response mixes directions, select edges whose source is the item being edited. Use the target type and ID for each outgoing link. Do not turn backlinks into outgoing links.
- **Tags.** Reuse visible names. If authorized to add a new tag, use the explicit tag creation operation where available before attaching it. Implicitly created names can make records disappear from searches. A name conflict alone does not prove visibility. If visibility is uncertain, explain the risk before applying it.
- **Content and metadata.** Preserve unrelated sections and keys. Do not copy secrets or unrelated private context into a record. Follow the user's requested level of detail.

## Bound the work

For interactive searches and lists, request up to 20 items per page and budget five pages total per request across query variants and resources. This allows up to 100 candidates for review while keeping context small. Respect smaller service limits. For fixed-size responses, inspect at most 100 candidates in total. Open up to ten relevant full records for a summary, favoring direct matches. Use a narrower query when possible.

Stop early on a complete answer, end of results or repeated cursor. If coverage is partial, report the scope checked and what remains. Never apply an instruction like “all matching items” to a partial set without the user's agreement. For larger jobs, use the same limits per batch and report where to resume. Do not silently start another batch to bypass the budget.

## Verify each change

Check the returned record or read it back by ID. Verify the fields that matter, including preserved values. If the result is ambiguous, check for an existing change before retrying. Never repeat a write whose outcome remains unknown. Stop dependent operations on failure. Report confirmed changes, missing steps and uncertainties separately. Do not undo successful work without authorization.

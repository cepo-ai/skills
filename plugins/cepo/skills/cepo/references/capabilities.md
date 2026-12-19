# CEPO concepts and fallback guidance

These examples describe common CEPO interfaces. Check the live operation before using a field. Use newly supported types or behaviors according to the connection's current contract.

## Notes and tasks

A knowledge base note holds durable context. A document can record a decision or research. A ticket can describe an issue and may expose workflow state. A task tracks an action that can be completed. A ticket's workflow state and a related task's completion are separate. Creating or completing one does not imply a request to change the other.

Use Markdown for note content. Prefer headings, lists and tables when the renderer is unknown. Check the live guide for richer blocks and supported diagrams. Avoid raw HTML. Use a parent note for nested reference material and a parent task for a breakdown of work.

For tasks, check priority direction before sorting or writing. On CEPO's 1–4 scale, 1 is urgent. Resolve relative dates in the user's timezone. Keep date-only deadlines date-only. Use the dedicated completion operation when available. Include subtasks only when requested.

## Organization

| Need | CEPO concept |
| --- | --- |
| Group work and context under a shared goal | Resolve the project and set its ID on each intended item |
| Categorize items across projects | Reuse tag names, checking exact matching and hierarchy rules |
| Relate independently useful records | Add an outgoing link to the target type and ID |
| Store a structured value | Use the item's metadata operation for that key |
| Place detail beneath an overview | Set the corresponding parent ID on the child |

## Saved prompts

Find the saved prompt by name or category. Where the interface uses a slug, take it from the listing. Fetch the raw template to discover variables, then supply known values through the supported interface. Identify unresolved placeholders. Ask only for inputs needed to proceed. Show the template when asked to retrieve it. Apply it only when requested, within the user's original scope.

## Views and new capabilities

Check for direct Inbox, Calendar or Timeline access. Without it, use the available records to answer the specific question and label the result as derived. Missing reminders, action items or historical events can change what the summary covers. Do not claim a complete view from partial records.

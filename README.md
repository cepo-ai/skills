# Cepo skills

[cepo](plugins/cepo/skills/cepo/SKILL.md) helps your agent save notes, find past decisions, plan tasks, organize projects and use saved prompts in Cepo.ai.

The skill uses your agent's existing CEPO connection. Installing the skill alone gives it no account access. Connect CEPO through a plugin, a custom MCP server from CEPO's MCP Hub, or a connector skill that can perform the requested operations. Available features depend on that connection.

## Claude Code

```text
/plugin marketplace add cepo-ai/skills
/plugin install cepo@cepo-plugins
```

After activation, try a read-only request.

```text
/cepo:cepo What did we decide about the launch date? Cite the notes.
```

## npx skills

Run this in your project and select your agent.

```sh
npx skills add cepo-ai/skills --skill cepo
```

## Example requests

- “Use CEPO to show my overdue tasks and what's due today.”
- “Save this discussion as a decision record in CEPO under the Atlas project.”
- “In CEPO, add the release tag to my launch checklist and keep its other tags.”
- “Find my weekly review prompt in CEPO and show me which inputs it needs.”

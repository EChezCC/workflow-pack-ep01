# Handoffs

Live handoff notes live here, one subdirectory per target agent:

```
Handoffs/<your-agent-b>/YYYY-MM-DD-<slug>.md
```

Create a note with `scripts/handoff`. The receiving agent fills `## Response`, then sets `status` to `done` or `blocked`.

The GitHub Action only watches this directory. Sample notes under `examples/Handoffs/` do not trigger it.

Do not put tokens, credentials, or other secrets in these notes.

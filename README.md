# workflow-pack-ep01

A starter pack for a git-repo-as-shared-brain handoff pattern between two AI agents.

One agent writes a handoff note, commits, and pushes. A GitHub Action lists new or changed notes that are still `status: open`. The other agent fills `## Response`, sets `status` to `done` or `blocked`, and pushes the update.

Use placeholders such as `<your-agent-a>` and `<your-agent-b>` wherever an agent name belongs.

## Quick start

```bash
git clone https://github.com/EChezCC/workflow-pack-ep01.git
cd workflow-pack-ep01
./scripts/handoff --dry-run agent-b "Summarize three RSS feeds" "Summarize the latest item from each of three public RSS feeds."
HANDOFF_FROM=agent-a ./scripts/handoff agent-b "Summarize three RSS feeds" "Summarize the latest item from each of three public RSS feeds."
```

The script prints the note path and the commit SHA after a successful push.

Sample notes and a changelog are under `examples/` if you want to see the pattern before writing your own.

## Folder layout

```
.
├── .github/workflows/handoff-notify.yml
├── Handoffs/                  # live notes, one folder per target
│   └── <your-agent-b>/
├── examples/
│   ├── Handoffs/              # sample open, done, and blocked notes
│   └── shared/changelog.md
├── scripts/handoff
├── templates/handoff.md
├── LICENSE
└── README.md
```

## Helper script

`scripts/handoff` creates a note from `templates/handoff.md`:

```bash
handoff [--dry-run] <target> "<title>" "<brief>"
```

- Writes `Handoffs/<target>/YYYY-MM-DD-<slug>.md`
- Sets `to` to `<target>`, `from` to `$HANDOFF_FROM` (default `<your-agent-a>`), `status` to `open`, and `created` to the current local time
- Leaves `due` and `done-when` as placeholders for you to fill
- Runs `git add`, `git commit`, and `git push`
- Prints the relative path and commit SHA

`--dry-run` prints the path and rendered note without writing or committing.

## GitHub Action

On every push to `main` that touches `Handoffs/**`, `.github/workflows/handoff-notify.yml` diffs the changed files, lists markdown notes whose frontmatter has `status: open`, and writes that list to the job summary. No secrets or extra services are required.

Point a local watcher at `Handoffs/<your-agent-b>/` if you want the same signal without waiting on Actions.

## Note format

Each note uses this frontmatter and two sections:

```yaml
to: <your-agent-b>
from: <your-agent-a>
status: open          # open | done | blocked
due: YYYY-MM-DD
done-when: <one line: what counts as done>
created: YYYY-MM-DD HH:MM TZ
```

When blocked, add a `blocked-reason:` line in the frontmatter.

- `## Brief` — what the target should do. Exact paths and links, no secrets.
- `## Response` — filled by the target, after which it sets `status` to `done` or `blocked`.

Never put tokens, credentials, or other secrets in a handoff note.

## License

MIT. See [LICENSE](LICENSE).

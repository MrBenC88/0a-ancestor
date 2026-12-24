# Skills

One line per skill. Maintained by /create-skill. Company skills are indexed in `company/skills/INDEX.md` (never committed).

| Skill | When to use |
| --- | --- |
| `create-skill` | After any task whose procedure could recur: capture it as a generic or company-tagged skill |
| `create-agent` | A recurring role would be better as a subagent: pick tier, tools, output; generate per-tool files |
| `caveman` | User wants terse replies / fewer tokens: compressed fragments, full accuracy; never for code, commits or PRs |
| `handoff` | Before ending a session or switching agents (write); when continuing someone's work (read) |
| `worklog` | End of a session: append shipped / learned / blocked lines to `me/worklog.md` |
| `new-project` | Starting or adopting a repo: scaffold agent files, fill `SPEC.md` with the user |
| `jira-read` | A ticket key comes up: summarize goal, AC, linked PRs, open questions |
| `jira-write` | Draft a ticket from context; create only after confirmation |
| `pr-create` | Branch ready for review: checks, conventional title, description + test plan, `gh pr create` |
| `pr-review` | Review a PR or diff against `AGENTS.md`; findings ranked by severity |
| `prod-investigate` | Something is wrong in prod: read-only symptom → scope → changes → logs → k8s → hypothesis |
| `k8s-triage` | Check cluster/namespace health via `k8s-summary`; suggest next read-only command |
| `prod-logs` | What errors is a service logging: `logs-errors`, dedupe, link to code |
| `fe-best-practices` | Frontend implementation/review: components, a11y, state, styling, testing |
| `vercel-react-best-practices` | React/Next.js performance: waterfalls, bundle, server/client, re-renders |

## Third-party packs

Committed unmodified in `external/`, at the commits pinned in `skills/external.txt`; refresh with `scripts/fetch-skills --update`, never edit by hand. Our own skills win a name clash, then `mattpocock`, then `pstack`; the loser is linked as `<pack>-<skill>`.

| Pack | Start with | Skills |
| --- | --- | --- |
| [`mattpocock`](https://github.com/mattpocock/skills) (MIT) | `ask-matt` to pick one; `setup-matt-pocock-skills` once per repo | Grilling (`grill-me`, `grill-with-docs`), specs and tickets (`to-spec`, `to-tickets`, `implement`, `triage`), `tdd`, `code-review`, `diagnosing-bugs`, `codebase-design`, `domain-modeling`, `research`, `prototype`, `teach`, `mattpocock-handoff` and more |
| [`pstack`](https://github.com/cursor/plugins/tree/main/pstack) (MIT) | `poteto-help`; `setup-pstack` once per machine | `poteto-mode` (runs the rest), `architect`, `arena`, `interrogate`, `swarm`, `how`, `why`, `reflect`, `unslop`, `principle-*`, `pstack-tdd`, `pstack-teach` and more |

- Handoffs always go through our own `handoff`, never `mattpocock-handoff`.
- pstack comes from upstream's Claude Code build; its skills point Claude Code at the adapter that maps Cursor tool and model names. Its two subagents (`poteto-agent`, `comment-sicko`) are not installed by this repo; use `general-purpose` and point it at the matching file in `external/pstack/harness/pstack/claude-code/agents/`.

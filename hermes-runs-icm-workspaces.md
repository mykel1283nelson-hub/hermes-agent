# Hermes Agent Is a Native ICM Runtime

A new paper from Van Clief and McDermott, [*Interpretable Context Methodology: Folder Structure as Agent Architecture*](https://github.com/RinDig/Interpretable-Context-Methodology-ICM-) (arXiv:2603.16021), makes a case we agree with: for sequential, human-reviewed workflows, you don't need a multi-agent framework. You need one agent, a well-organized folder, and plain markdown files that tell it what to do at each stage. Numbered folders are the pipeline. Files are the state. Local scripts handle the mechanical work.

The paper demonstrates ICM on Claude Code with Claude models. But ICM is a protocol, not a product — it's folder structure, file formats, and naming conventions. Any agent that reads files, follows context, and runs scripts can execute an ICM workspace.

Hermes Agent is that runtime — and it ships the pieces ICM assumes, plus the ones the paper lists as future work.

---

## The Five-Layer Hierarchy, Mapped to Hermes

ICM structures context as five layers: workspace identity, task routing, stage contracts, reference material, and working artifacts. Here's how each maps onto what Hermes already does:

| ICM layer | What the paper specifies | Hermes mechanism — works today |
|---|---|---|
| **Layer 0** — workspace identity (`CLAUDE.md`) | Loaded when the agent enters the workspace | Context file discovery: `.hermes.md` → `AGENTS.md` → `CLAUDE.md` → `.cursorrules`, auto-loaded from the working directory. An existing ICM workspace's `CLAUDE.md` loads as-is. |
| **Layer 1** — task routing (`CONTEXT.md`) | Points the agent to the right stage | Root context file + progressive subdirectory discovery: nested `AGENTS.md`/`CLAUDE.md` files are injected the moment the agent touches that directory — no system-prompt bloat, cache-friendly |
| **Layer 2** — stage contracts | Inputs / Process / Outputs per stage | Same progressive discovery per stage folder, or skills-as-stages: a `SKILL.md` is a stage contract with a slash command attached |
| **Layer 3** — reference material | Voice guides, conventions, style rules | Skills' `references/` directories with progressive disclosure — `skills_list()` costs ~3k tokens, full content loads only when a stage needs it |
| **Layer 4** — working artifacts | Stage outputs, handed off through `output/` folders | Plain files via `read_file`/`write_file`/`patch` — the filesystem is already the handoff surface |

The paper's core token argument — each stage should see 2,000–8,000 focused tokens instead of a 40,000-token monolith — is exactly what Hermes' progressive disclosure and subdirectory discovery are built for. Context files load when they become relevant, not all at startup.

---

## The Parts ICM Assumes — Also Built In

### Local scripts for the mechanical work

ICM's third pillar: "local scripts handle the parts that do not need AI." Hermes has this in two forms.

The agent can write Python that calls tools over RPC — intermediate results never touch the context window, only the final `print()` comes back:

```python
# execute_code: the agent collapses a multi-step stage into one turn
from hermes_tools import read_file, write_file, search_files
# fetch, filter, format — mechanically, off-context
```

And scheduled jobs can run a script *before* the agent, injecting its stdout as context — or skip the LLM entirely with `--no-agent`:

```bash
hermes cron create "0 6 * * *" \
  "Run stage 01: research today's topic per the stage contract." \
  --script ~/.hermes/scripts/fetch-sources.py \
  --workdir ~/workspaces/video-pipeline
```

### Sub-agent delegation driven by folder context

The paper describes the orchestrating agent reading the workspace's own context files to fill prompts for its sub-agents. That's `delegate_task`: isolated child agents with fresh context, where the parent packs the goal and context — sourced straight from the stage's contract files — into the call. Up to N stages' sub-tasks run in parallel; only summaries return.

### Repeatable pipelines

ICM workspaces are "configure the factory, not the product" — the same pipeline runs weekly with new input. `hermes cron create --workdir` points a scheduled run at the workspace folder and injects its `AGENTS.md`/`CLAUDE.md` automatically. Attach stage skills with `--skill`, deliver the review-gate ping to wherever you live:

```bash
hermes cron create "0 9 * * 1" \
  "Run the pipeline through stage 02, then stop for review." \
  --workdir ~/workspaces/weekly-report \
  --skill report-style \
  --deliver telegram
```

The human review gate — ICM's central interaction pattern — becomes a message on your phone: read the stage output, edit the file (or tell Hermes what to change), say "continue."

---

## What Hermes Adds That the Paper Leaves Open

**Cross-model evaluation.** The paper is explicit (§4.6): all testing used a single model family, and running the same workspace across models is "a clear next step." Hermes is model-agnostic by design — the same ICM workspace can run stage 1 on Claude, stage 2 on GPT, and cost-sensitive stages on DeepSeek or a local model, switching with `/model`. If you want to answer the paper's open question, this is the harness to do it with.

**The edit-source loop, closed.** Section 6.3 proposes that workspaces should improve their own source files over time — recurring human edits to stage output are "debugging information" pointing at fixable contract or reference-file problems, and a future system "could surface that pattern and suggest a source-level change." That future system is Hermes' learning loop, shipping today: skills self-improve during use, the agent creates skills from experience, and session search gives it recall over past runs to notice exactly those recurring corrections. In ICM terms: Hermes doesn't just run the factory, it maintains it.

**Delivery and residency.** ICM workspaces are local-first folders. So is Hermes — your infrastructure, your models, your data, MIT-licensed. Review gates reach you on Telegram, Discord, Slack, SMS, or email instead of requiring a terminal.

---

## Running an ICM Workspace on Hermes

Nothing to install beyond Hermes itself:

```bash
cd ~/workspaces/my-icm-workspace   # folder with CLAUDE.md, stages/, _config/
hermes
```

The workspace's root context file loads automatically. Stage folders' nested context files inject progressively as the agent works through them. Two optional upgrades for a workspace that lives on Hermes:

1. **Name stage contracts `AGENTS.md`** (or keep `CLAUDE.md`) instead of `CONTEXT.md` — they'll be injected automatically the moment the agent enters the stage folder, rather than relying on the root file's instructions to read them.
2. **Promote Layer 3 references to skills** — a `SKILL.md` plus `references/` and `scripts/` folders follows the [agentskills.io](https://agentskills.io) open standard, gets progressive disclosure for free, becomes a slash command, and can be attached to scheduled runs with `--skill`.

Both are optional. The point of ICM — and the point of Hermes — is that the control surface is a folder of plain text files that anyone with a text editor can inspect, edit, and version.

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
hermes setup
```

Documentation: [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com)

GitHub: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

*Hermes Agent is built by [Nous Research](https://nousresearch.com). Open source, model-agnostic, runs on your infrastructure.*

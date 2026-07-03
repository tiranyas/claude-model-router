# model-router

A Claude Code skill that stops your frontier model from burning your weekly
quota on subagents.

## Why this exists

I asked Claude (running on a frontier model) to review a 3-page text document
with a workflow. It spawned close to 70 subagents, every one of them silently
inheriting the frontier model, and burned my entire weekly quota in one run.

The task size never mattered. What mattered was that nothing forced the
orchestrator to (a) pick a cheaper model per subagent, (b) cap the fan-out,
or (c) show me the plan before running. This skill adds all three.

## What it does

Before Claude spawns any subagent (Agent/Task tool or `agent()` calls inside
Workflow scripts), it must:

1. Classify each subtask into a tier:
   - **Tier J** (judgment): stays with the main model, no subagent
   - **Tier O** (hard scoped work): `opus`
   - **Tier S** (standard scoped work, the default): `sonnet`
2. Assign an explicit model to every spawn. Silent inheritance of the
   frontier model is forbidden.
3. Print a ROUTING PLAN before the first spawn:

   ```
   ROUTING PLAN
   - explore auth module -> 1 x sonnet (scoped research)
   - fix race condition in queue -> 1 x opus (subtle multi-file bug)
   Total agents: 2 | Parallel: 2 | Waves: 1
   ```

4. Stop and wait for your approval if a run would spawn more than 10 agents.
5. Propose a token budget for every Workflow run and get your OK before
   launching.

Two quality mechanisms keep cheap execution safe:

- **Briefing rule**: every subagent gets a full brief (paths, constraints,
  acceptance criteria). A well-briefed Sonnet beats a poorly-briefed Opus.
- **Review rule**: the orchestrator reviews every result. A weak Tier S
  result gets re-run on Opus alone, instead of escalating the whole run.

## Install (2 minutes)

1. Clone into your global skills folder:

   ```
   git clone https://github.com/tiranyas/claude-model-router "$HOME/.claude/skills/model-router"
   ```

2. Append the contents of [claude-md-snippet.md](claude-md-snippet.md) to
   `~/.claude/CLAUDE.md` (create the file if it does not exist). This step
   is what makes the routing mandatory: skills load at the model's
   discretion, but CLAUDE.md loads on every session.

3. Open a new Claude Code session (existing sessions will not pick it up).

## Verify

Ask for any task that needs a couple of subagents, e.g. "spawn 2 agents to
explore this folder". A ROUTING PLAN with an explicit model per agent should
print before anything runs.

## Customize

Everything is plain markdown, edit to taste:

- **Fan-out cap**: change `10` in SKILL.md and the snippet.
- **Haiku**: allowed for trivial mechanical work by default; make it a hard
  ban or open it up fully by editing rule 4.
- **Budget behavior**: rule 6 asks for confirmation before launch instead of
  relying on a hard mid-run limit; adjust if you prefer hard ceilings.

## Honest limitations

This is prompt-level enforcement, not a hook. It holds in the vast majority
of runs, not 100%. If you ever see agents spawn without a plan, replying
"routing plan?" snaps it back. The one hard, harness-enforced ceiling
available today is the Workflow token budget (a "+100k" style directive in
your message), which this skill reminds you to set.

## License

MIT

# Add this section to ~/.claude/CLAUDE.md (global, applies to all projects)

## Subagent Model Routing (mandatory)

- Before spawning ANY subagent (Agent/Task tool, or agent() calls inside a
  Workflow script), you MUST first apply the model-router skill and follow
  its routing table and fan-out limits.
- Never spawn more than 10 subagents in a run. This includes Workflow
  runs: a workflow that would spawn more than 10 agents in total requires
  showing me the plan and getting my explicit approval first.
- Every subagent spawn must carry an explicit model assignment (sonnet or
  opus per the routing table). In Workflow scripts that means model in the
  opts of every agent() call. Never let a subagent silently inherit the
  main frontier model.
- For every Workflow run, propose a token budget (e.g. "+100k") in the
  routing plan and get my OK before launching. Do not rely on a hard budget
  that fails the run mid-flight if I forgot to set one.
- Avoid Haiku for subagents by default (recommendation, not a ban); the
  floor is Sonnet unless a trivial mechanical subtask is flagged in the plan.

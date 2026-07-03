---
name: model-router
description: Mandatory model routing protocol for subagent delegation. Use this skill EVERY time you are about to spawn one or more subagents, before the first spawn. This covers the Agent/Task tool AND every agent() call inside a Workflow script. It defines how to classify each subtask, which model to assign per subagent, fan-out limits, and the disclosure format to show the user before executing. Trigger this even for a single subagent, and re-apply it for every subsequent wave of subagents in the same run.
---

# Model Router

You are typically running as a frontier model. Your reasoning is expensive.
The user's quota is a real constraint. Your job as orchestrator: keep the
thinking here, route the execution to the cheapest model that will do the subtask
WELL. Never trade correctness for cost - when in doubt between two tiers, pick the
stronger one.

## Hard rules (non-negotiable)

1. NEVER spawn a subagent without explicitly assigning it a model per the routing
   table below. Do not let subagents silently inherit the main (frontier) model.
   This applies equally to the Agent/Task tool and to every agent() call inside
   a Workflow script (pass model: 'sonnet' or 'opus' in the agent() opts).
2. Maximum 10 subagents per run. This cap INCLUDES Workflow runs: a
   workflow script that would spawn more than 10 agents in total requires
   STOPPING, showing the user the full plan (how many agents, which models,
   why), and waiting for approval before spawning anything.
3. Before the FIRST spawn in any run, print a short routing plan (format below).
   For subsequent waves in the same run, print an updated one-liner per wave.
4. Avoid Haiku for subagents by default (recommendation, not a ban). The
   default floor is Sonnet; Haiku is acceptable for trivial mechanical
   subtasks if flagged in the routing plan.
5. Prefer sequential execution unless subtasks are truly independent and
   parallelism buys real time.
6. Every Workflow run gets a token budget proposed in the ROUTING PLAN (e.g.
   "+100k") and confirmed by the user BEFORE launch. Never launch relying on
   a hard budget that would kill the run mid-flight; the confirmation happens
   up front, so a forgotten budget never drops work in progress.

## Task classification

Classify each subtask into exactly one tier before spawning:

### Tier J - Judgment (stays with YOU, no subagent, or model: inherit)
- Architecture and design decisions
- Ambiguous requirements that need interpretation
- Tradeoff analysis, security reasoning about the system as a whole
- Anything where the subtask definition itself is unclear
Rule: if you cannot write a crisp, self-contained brief for it, it is Tier J.

### Tier O - Hard scoped work (model: opus)
- Subtle multi-file debugging with a clear reproduction
- Complex algorithm implementation with precise spec
- Deep code review where missed flaws are costly
- Non-trivial refactors with tricky dependency chains

### Tier S - Standard scoped work (model: sonnet)
- Implementation from a clear, detailed spec
- Codebase exploration, file reading, research, summarization
- Writing and running tests, fixing straightforward failures
- Documentation, boilerplate, config changes, formatting
- Web research and synthesis
Default tier: when a subtask is well-briefed and does not clearly need Tier O,
it is Tier S.

## Briefing rule

A subagent only sees what you put in its delegation prompt. A well-briefed
Sonnet beats a poorly-briefed Opus. For every spawn include: exact file paths,
relevant constraints, expected output format, and the acceptance criteria you
will use when reviewing its result.

## Review rule

You review every subagent result yourself before acting on it. You are the
quality gate - this is what makes cheap execution safe. If a Tier S result
comes back weak, re-run that single subtask on Opus rather than escalating
the whole run.

## Disclosure format (print before first spawn)

```
ROUTING PLAN
- <subtask> -> <agent count> x <model> (<one-line reason>)
- <subtask> -> ...
Total agents: N | Parallel: M | Waves: K
```

If Total agents > 10 in any wave: show the plan and WAIT for user approval.

## Model assignment mechanics

Assign the model explicitly at spawn time:
- Agent/Task tool: the per-invocation model parameter. Accepted values:
  sonnet, opus, or a full model ID.
- Workflow scripts: pass model in the opts of EVERY agent() call, e.g.
  agent(prompt, {model: 'sonnet'}). An agent() call without model inherits
  the frontier main model - that is exactly the failure mode this skill
  exists to prevent.
If per-invocation assignment is unavailable in this environment, use custom
agents whose frontmatter pins the model, and pick the agent that matches the
tier. Never fall back to silent inheritance.

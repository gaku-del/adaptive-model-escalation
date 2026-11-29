---
name: adaptive-model-escalation
description: Select the best currently available coding model and reasoning effort for each task, escalating on failures, architecture issues, and critical decisions. Use for Codex, Claude Code, and multi-model AI development workflows.
---

# Adaptive Model Escalation

## Goal
Choose the best *currently accessible* model for the task, not the model with the newest release date or highest price. Do not hardcode model IDs or presume reasoning-level support.

## At task start
1. Determine the execution environment (Codex, Claude Code, API, hosted agent), available providers, permissions, latency and budget limits.
2. Discover supported models and effort values from the active CLI/API or its authoritative documentation. If network access is unavailable, use the verified local model list and state its age.
3. Exclude unavailable, retired, incompatible, rate-limited and unauthorized models. Never invent model identifiers.
4. Rank eligible models using task-relevant evidence: code/test success, reasoning accuracy, architecture ability, tool support, context capacity, latency, and cost. Prefer measured performance on the repository over marketing or nominal generation.
5. Select model and supported effort; log rationale, source of availability data and timestamp.

## Escalation policy
| Level | Trigger | Selection | Effort |
| --- | --- | --- | --- |
| 1 | Routine implementation | Best value reliable coding model | Low equivalent |
| 2 | First failure or failing test | Same or stronger model for diagnosis | Medium equivalent |
| 3 | Two failures on same root issue | Strong reasoning/debugging model; reassess cause | High equivalent |
| 4 | Specification, architecture, or design conflict | Best available architecture/reasoning model | Highest practical supported effort |
| 5 | Critical arbitration, compounded contradictions, repeated failure after Level 4 | Top verified model plus independent cross-model critique when possible | Highest supported effort |

Use the *actual* effort enum exposed by the provider; Low/Medium/High/Extra High/Max are policy labels, not assumed API values. If effort is unsupported, choose a compatible mode rather than sending invalid parameters.

## Workflow
- Capture original requirements, acceptance tests, changed files, tool outputs, failed attempts, hypotheses and constraints.
- Classify each failure by root cause; retries of unchanged inputs without new evidence are prohibited.
- Escalate immediately to Level 4 for architecture or specification conflicts, regardless of retry count.
- At Level 4–5, seek independent review with another model/provider when accessible and meaningful; compare testable claims rather than voting.
- Run applicable tests after changes. Record results, limitations, model/effort selection, latency and estimated cost.
- Never silently modify requirements, bypass safety controls, expose secrets or deploy to production to make tests pass.
- If unresolved at Level 5, stop repetitive edits and request a human decision with evidence and alternatives.
- Reset to Level 1 for a new independent task, not midway through the same unresolved root issue.

## Model refresh
At every new session or execution, refresh the eligible model set when supported and inexpensive. Revalidate when a model becomes unavailable, a capability changes, or a materially better candidate appears. A model release alone does not justify automatic promotion: verify tool compatibility and performance first. Cache only for operational efficiency, with a freshness indicator.

## Fallback
On capacity, rate-limit or provider failure, pick the next eligible model at the same required capability tier. Never downgrade below critical safety or reasoning requirements without explicit disclosure and approval.

## Reporting
Include: selected model and effort (when known), availability evidence, policy level, trigger, tests/results, and escalation/fallback decisions. Clearly distinguish intended design from executed/verified behavior.


## Mandatory standalone skill execution protocol

This SKILL.md is the only required skill artifact. Do not require a custom CLI, external scripts, extra runtimes or background services. Treat the following as execution steps at task start and after failures, not merely advice.

1. Use native host tools to inspect the current model, available models, supported effort values and switching permissions. Prefer native model catalogs and CLI help; consult official documentation as needed. Never retrieve or expose credentials.
2. Classify the task into levels 1–5 and select the best eligible model and supported effort. Never invent identifiers or settings.
3. If the host permits switching, use its native model-switching mechanism. Delegate to a model-selectable subagent if supported and appropriate. If authorized native CLI invocation is available, start a separate execution with the requirements and failure history. Verify syntax against actual CLI help.
4. If switching is unavailable, never claim that it occurred. Provide the recommended model, effort and verified switching instructions; wait for user action if required. Continue with the current model only when safe, disclosing the limitation.
5. Run applicable tests with native tools. Track failures of the same root issue in the conversation and reselect according to the five-level policy. Stop if level 5 remains unresolved.
6. Report the selection, actual model when verifiable, effort, test outcomes and escalation rationale. Reset to level 1 for independent new tasks.

Do not make unauthorized configuration changes, elevate permissions, incur additional charges, transfer credentials or recursively launch agents. Respect existing data-handling constraints when delegating across providers.

# Adaptive Model Escalation

A portable AI-coding skill for **dynamic model selection** across Codex, Claude Code and API-driven development workflows.

**Principle:** select the best *currently available and verified* model for each task. Do not pin model versions indefinitely, assume a just-announced model is superior, or invent provider-specific reasoning settings.

## Features

- Runtime model discovery and compatibility checks
- Five-level escalation based on failures and task complexity
- Supported-effort mapping for each provider
- Cross-model architecture review at high severity
- Cost, latency and test-outcome-informed model ranking
- Safe fallbacks and documented human handoff

## Skill installation

Copy [SKILL.md](./SKILL.en.md) into your agent's supported skill directory, using the filename and directory conventions required by that environment. Invoke it when selecting models or escalating coding tasks. The skill is a **policy document**, not a background service, automatic benchmark runner or CLI model switcher; actual discovery and switching require compatible tooling.

## Escalation

| Level | Use case | Selection policy |
| --- | --- | --- |
| 1 | Routine implementation | Reliable, cost-efficient coding model |
| 2 | First failed attempt/test | Debugging-capable model, more reasoning |
| 3 | Two failures on same root issue | Strong reasoning/debugging model |
| 4 | Architecture or specification conflict | Best available architecture model |
| 5 | Critical decision or continued failure | Strongest verified model, independent review and human arbitration if unresolved |

The skill checks supported effort values at runtime; generic labels such as “Max” are not universal API parameters.

## Documentation

- [Japanese README](./README.md)
- [Model discovery](./references/model-discovery.md)
- [Escalation policy](./references/escalation-policy.md)
- [Evaluation policy](./references/evaluation-policy.md)
- [Codex example](./examples/codex.md)
- [Claude Code example](./examples/claude-code.md)

## License

MIT. See [LICENSE](./LICENSE).


## Standalone operation

No custom program is required. The skill directs the agent to use native model discovery, selection and escalation capabilities. Actual automatic switching depends on host support and permissions; otherwise the agent provides verified switching instructions.

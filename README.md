# Gustavo Okamoto

**AI Security & AppSec · Agent Runtime Security · Detection Engineering**

I build and test controls that decide whether an AI agent can execute a specific action. My focus is tool authorization, fail-closed behavior, and telemetry that distinguishes an attempted action from an executed one.

[LinkedIn](https://www.linkedin.com/in/gustavo-okamoto-de-carvalho-ti/) · [Okamoto Security Labs](https://github.com/okamoto-security-labs) · [Email](mailto:gugaokamoto1@gmail.com)

## Selected work

| Project | What to look at |
| --- | --- |
| [Vortex DFS](https://github.com/okamoto-security-labs/Vortex-DFS) | An experimental Rust authorization layer that checks policy before an agent reaches a tool and records the decision. Start with the [booking example](https://github.com/okamoto-security-labs/Vortex-DFS#booking-example) or the [runtime-failure conformance harness](https://github.com/okamoto-security-labs/Vortex-DFS/blob/main/docs/runtime-failure-conformance-harness.md). |
| [Terminal-Bench Agent Evaluation](https://github.com/gustavo89587/terminal-bench-agent-evaluation) | A hands-on evaluation using positive and negative controls to distinguish agent performance from verifier or infrastructure failures. |

## Open-source contributions

- **OpenTelemetry GenAI:** [Issue #239, reference-test proposal](https://github.com/open-telemetry/semantic-conventions-genai/issues/239#issuecomment-7534640358). I built a synthetic test for approval revoked before dispatch. It checks that telemetry consumers don't mistake a tool span for execution.
- **OpenTelemetry Collector:** [Merged PR #45390](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/45390). Clarified how the redaction processor resolves allowlist and blocklist precedence.
- **Elastic Detection Rules:** [Merged PR #5547](https://github.com/elastic/detection-rules/pull/5547). Improved investigation and false-positive guidance for an encrypted-archive detection rule.

Based in Brazil. Open to remote work in AI Security, AppSec, and Detection Engineering.

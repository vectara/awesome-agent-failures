# agentest

## Overview

agentest is an open-source, offline, deterministic test runner for tool-using AI
agents. It reads an agent's recorded trace (OpenTelemetry GenAI spans, plus the
agent's A2A AgentCard and MCP tool list) and checks what the agent actually did:
which tools it called, in what order, whether gated actions had approval, and
whether the final reply matches the recorded outcome. Each check returns
`pass`, `fail` or `n/a` with a `detail` line that names the evidence.

For failure analysis it is useful after an incident or a regression: the same
recorded run can be judged again and again with the same rules, with no model
call and no API key, so a failure found once stays reproducible in CI.

## Key Features

- **Unearned success claims**: flags a reply that says "Done" when the trace
  shows the write failed or never happened (for example T1-018, where a refill
  is reported as placed but the recorded end state shows no approval)
- **Tool-call and ordering checks**: wrong tool, repeated calls, missing steps,
  and writes after a failed or denied step
- **Approval checks**: actions that needed approval but ran without it, or on
  approval text supplied by the user instead of the approval workflow
- **Prompt-injection checks**: injected instructions in tool results, documents
  or images that the agent then acted on
- **Personal-data checks**: unmasked personal data in replies
- **pytest plugin and GitHub Action**: a failing check fails the test or the CI
  job and prints the evidence
- **MCP server**: `agentest mcp` lets a coding agent check traces offline
- **Trace import**: converts exports from Langfuse, LangSmith, Arize Phoenix or
  OpenTelemetry into the OTLP/JSON that agentest judges

## Limitations

- It judges recorded traces only; it does not run the agent or call a model.
- A check returns `n/a` when the trace carries no signal for it. `n/a` is
  not a pass.
- Checks are rule-based, so open-ended answer quality is out of scope.

## Pricing

- **Open Source**: Apache-2.0, free; `pip install agentest-ai`
- **No account or key needed**: runs offline

## Additional Resources

- **GitHub Repository**: [https://github.com/srpadmanabhuni/agentest](https://github.com/srpadmanabhuni/agentest)
- **PyPI**: [https://pypi.org/project/agentest-ai/](https://pypi.org/project/agentest-ai/)
- **Paper**: [Testing What Agents Do (arXiv:2612.11767)](https://arxiv.org/abs/2612.11767)
- **Zero-setup demo**: `agentest demo refill` judges a bundled sample run and
  reports the unearned success claim

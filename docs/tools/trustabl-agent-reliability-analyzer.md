# Trustabl Agent Reliability Analyzer

## Overview

Agent Reliability Analyzer is an open-source static scanner for AI agent code.
It finds defects that cause agent failures before the agent runs: tool
descriptions too vague for the model to pick the right tool, HTTP calls with
no timeout, missing retry handling, untyped tool parameters, agents holding
shell tools with no input guardrails, and tool grants broader than the agent's
stated purpose.

Scanning is deterministic static analysis on your own machine: no account, no
code upload and no LLM. A separate, opt-in `enrich` step uses an LLM provider
you configure to explain findings and apply suggested fixes as targeted edits.

## Failure Modes Addressed

- **[Tool Use](../failure-modes/tool-use.md)**: vague or missing tool
  descriptions, untyped parameters, HTTP calls with no timeout, no retry
  handling
- **[Verification & Termination](../failure-modes/verification-termination.md)**:
  agent loops with no iteration bound
- **[Scope & Containment Violations](../failure-modes/scope-containment-violation.md)**:
  a Claude Code subagent granted `Bash` despite a read-only description, a
  main-thread agent with unrestricted `allowedTools`, a skill or slash command
  that pre-approves unrestricted shell access
- **[Prompt Injection](../failure-modes/prompt-injection.md)**: agents with
  shell tools and no input guardrails, user-controlled URLs flowing into a
  fetch, hidden-Unicode prompt-injection markers in `SKILL.md` files

## Key Features

- **Six analysis scopes**: rules fire per tool, agent, Claude Code subagent,
  skill, slash command, or once per repository, each with its own parsed input
- **SDK coverage**: nine agent SDKs and seven languages, with the deepest
  coverage for the Claude Agent SDK, OpenAI Agents SDK, Google ADK and MCP
  servers; also LangChain / LangGraph, CrewAI, AutoGen / AG2, Pydantic AI and
  the Vercel AI SDK
- **CI-friendly output**: human-readable, JSON, or SARIF 2.1.0, with a non-zero
  exit code on medium-or-higher findings
- **Fixes as edits**: `trustabl enrich --input scan.json --repo . --diff --apply`
  previews and then applies suggested fixes to the source
- **Generation-time use**: runs as a local stdio MCP server (`trustabl mcp`)
  and ships Claude Code, Gemini CLI and Codex plugins, so a coding agent can
  scan the agent code it just wrote

## Usage Example

```bash
brew install trustabl/tap/trustabl        # or: scoop install trustabl, or Docker ghcr.io/trustabl/trustabl
trustabl scan .                           # find issues, fully local
trustabl scan . --format sarif > scan.sarif
trustabl scan . --format json > scan.json
trustabl enrich --input scan.json --repo . --diff --apply   # opt-in, uses your LLM key
```

## Limitations

- **Static analysis only.** It finds defects visible in source and does not
  observe runtime behavior. A clean scan does not mean the agent will not fail.
  Runtime observability tools (LangSmith, Phoenix, TruLens) are complementary.
- **Coverage varies by SDK.** Strands Agents is discovered but has no rules yet;
  see [COVERAGE.md](https://github.com/trustabl/agent-reliability-analyzer/blob/main/COVERAGE.md).
- **Rule updates use the network.** By default the scanner downloads the latest
  rules; `--no-rules-update` runs fully offline from the local cache.
- **`enrich` calls the LLM provider you configure** (Anthropic, OpenAI, Google
  or an OpenAI-compatible endpoint). Review its diffs before applying them.

## Pricing

- **Open Source**: Apache-2.0, free, no account
- **Optional costs**: `enrich` uses your own LLM API key
- **Telemetry**: off by default; documented in
  [TELEMETRY.md](https://github.com/trustabl/agent-reliability-analyzer/blob/main/TELEMETRY.md)

## Additional Resources

- **GitHub Repository**: [https://github.com/trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer)
- **SDK coverage matrix**: [COVERAGE.md](https://github.com/trustabl/agent-reliability-analyzer/blob/main/COVERAGE.md)
- **Architecture**: [ARCHITECTURE.md](https://github.com/trustabl/agent-reliability-analyzer/blob/main/ARCHITECTURE.md)

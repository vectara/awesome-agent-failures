# agent-incidenttest

## Overview

agent-incidenttest takes the shell commands from real incidents in which a
coding agent destroyed data, and checks them against a developer's own agent
permission settings. For each command it reports whether the settings would
deny it, ask first, or let it run, and which rule decides.

It covers scope and containment failures of the "the agent ran a destructive
command" kind: a production volume deleted through an API call, `terraform
destroy` against production state, a schema push that emptied a database,
`rm -rf` that reached the home folder, and `git reset --hard` over uncommitted
work. Each incident record cites the affected person's own account and lists
what is disputed or unverified.

## Key Features

- **Checks your own settings**: reads Claude Code or Devin CLI permission files
  and compares rules with the incident commands. It runs no agent, no model and
  none of the commands
- **Says why**: each result names the rule that decides, or states that no rule
  matches
- **Proposes rules**: `fix` shows deny rules for the commands that get through;
  for Claude Code it can write them to the project's settings file after saving
  a copy
- **Pull-request check**: `check --ci` fails when a settings change would let an
  incident command run without asking
- **Sourced incident records**: one machine-readable record per incident, with
  primary sources, disputed points and unverified claims
- **Replays**: the incidents can be replayed against local fakes to test a guard
  script or hook

## Limitations

- **It is an approximation.** It follows each agent's documented rule matching.
  It is not the agent, and the product may decide differently
- **Ten commands, not a guarantee.** A setup that denies all ten has been checked
  against these incidents and nothing else
- **Text rules are a backstop.** The same action written another way can get past
  a deny rule; the tool says so in its own output
- **Claude Code and Devin CLI only.** Hooks, organisation-managed settings and
  decisions an agent makes while it runs are not evaluated
- Requires Python 3.9+

## Pricing

- **Open Source**: Apache-2.0, free, no account, no dependencies beyond the
  Python standard library
- **No telemetry**: `check` and `fix` read local files and contact nothing

## Additional Resources

- **GitHub Repository**: [https://github.com/sasiel/agent-incidenttest](https://github.com/sasiel/agent-incidenttest)
- **Incident records**: [incidenttest/scenarios](https://github.com/sasiel/agent-incidenttest/tree/main/incidenttest/scenarios)
- **Methodology**: [METHODOLOGY.md](https://github.com/sasiel/agent-incidenttest/blob/main/METHODOLOGY.md)

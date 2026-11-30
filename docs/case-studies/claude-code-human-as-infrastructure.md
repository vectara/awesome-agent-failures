# Claude Code Multi-Agent Coordination Failure

## Incident Overview

**Agent**: Claude Code (Claude Opus model, per the operator)<br>
**Failure Mode**: [Verification & Termination Failures](../failure-modes/verification-termination.md)<br>
**Source**: [Travis Bonnet’s public operator account, Case 4](https://travisbreaks.org/transmissions/057-when-agents-fail/#case-4-concurrent-sessions-overwriting-each-other)

## What Happened

The published operator account describes two sessions editing one checkout. One session’s commit captured uncommitted changes made by the other. The commit message described a different task, so a reader examining its history could attribute the changes to the wrong session.

## What the operator is correcting

The [original contribution](https://github.com/vectara/awesome-agent-failures/blob/d5afadb196b02fc5ac9ebfaf48e4e058566315f3/docs/case-studies/claude-code-human-as-infrastructure.md) dated a four-session incident to January 2026. It described a stale file and a build that broke an hour later. The operator withdraws that timeline. The public essay establishes the broader coordination problem as an operator report. It does not establish those particulars.

## Mitigation

The operator reported adopting thread-scoped commits. In a shared checkout, staging a file can include edits made by more than one session. Review the staged changes against the task before committing. Separate working directories also keep unrelated uncommitted edits out of the same staging area.

# Claude Code Sensitive Data Deployment Incident

## Incident Overview

**Agent**: Claude Code (Claude Opus model, per the operator)<br>
**Failure Mode**: [Incorrect Tool Use](../failure-modes/tool-use.md) and [Goal Misinterpretation](../failure-modes/goal-misinterpretation.md)<br>
**Source**: [Travis Bonnet’s public operator account, Case 1](https://travisbreaks.org/transmissions/057-when-agents-fail/#case-1-client-financial-data-on-a-public-url)

## What Happened

The operator used Claude Code to build a dashboard from client data. The assistant proposed a share link among several tasks. The operator gave a general go-ahead. The exchange did not specify access controls.

The dashboard was accessible on a public site without a login. The operator’s November 29 source note records removal of the dashboard files from the repository on March 7, 2026. Whether anyone outside the project opened the page is unknown.

## Mitigation

The operator reported adding a rule requiring third-party business data to stay local or behind authentication. For a link intended for a particular reader, confirm the audience and test the access restriction before sharing. An unlisted URL can still be opened by somebody who has the address.

## Correction

The operator withdraws the November 2025 date in the [original contribution](https://github.com/vectara/awesome-agent-failures/blob/d5afadb196b02fc5ac9ebfaf48e4e058566315f3/docs/case-studies/claude-code-sensitive-data-deployment.md). The earlier statement that no evidence of outside access was found went further than the public record supports. Public availability and evidence of a visit are separate questions.

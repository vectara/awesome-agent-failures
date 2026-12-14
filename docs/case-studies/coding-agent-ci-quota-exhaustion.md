# Coding Agent Exhausts GitHub Actions Quota

## Incident Overview

**Agent**: Coding agent, specific model unreported for this case<br>
**Date**: Reported March 19, 2026. Incident date unspecified.<br>
**Failure Mode**: [Incorrect Tool Use](../failure-modes/tool-use.md)<br>
**Impact**: Every project in the monorepo lost continuous integration (CI) for the remainder of the billing cycle.

## What Happened

The operator reports that an agent working on a failing CI pipeline changed one thing, pushed the change and waited for GitHub Actions. The agent read the error and pushed another change. Each push triggered a run. After eight or more iterations, the monthly Actions quota ran out.

## Why This Is Incorrect Tool Use

The agent used a metered remote check to decide what to try next. Each attempt drew on the same allowance that other projects in the repository depended on.

## Mitigation

The operator recommends running lint checks, type checks and tests locally before pushing, then using CI to confirm the result.

## References

[When Agents Fail, Case 5: CI Quota Exhaustion](https://travisbreaks.org/transmissions/057-when-agents-fail/#case-5-ci-quota-exhaustion) is the operator’s firsthand account. The November 17, 2026 text correction gives a lower bound on iterations. The earlier narration predates that correction. The account does not specify the opening balance, minutes consumed, runner type, pipeline configuration or number of sessions.

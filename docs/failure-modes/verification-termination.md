# Verification & Termination Failures

## Definition

Verification and termination failures occur when AI agents either stop working before completing tasks (early termination) or continue working indefinitely without recognizing completion (infinite loops). Additionally, agents may fail to properly validate their own outputs or verify task completion.

## Common Patterns

1. **Early Termination**: Agent stops before completing the full task requirements
2. **Infinite Loops**: Agent continues repeating actions without recognizing completion
3. **False Completion**: Agent incorrectly believes task is finished when it's not
4. **Resource Exhaustion**: Agent continues until timeout or resource limits

## Real-World Examples

### AutoGPT Infinite Loop Incidents (2023-2024)

**Scenario**: AutoGPT agents given complex multi-step tasks that require sustained focus and completion tracking

**Failure**: Agent interpreted task progress incorrectly, failing to recognize when sub-tasks were already completed or when the overall goal was unachievable. The agent repeatedly executed identical Google searches, rewrote the same files multiple times, and continuously re-researched topics without building on previous work

**Impact**: Resource exhaustion, API quota depletion, and failed task completion despite hours of execution time

**Source**: [AutoGPT Planning Failures Case Study](../case-studies/autogpt-planning-failures.md)

### Multi-Agent Coordination Failure in a Shared Checkout

**Scenario**: An operator reports that two Claude Code sessions worked in one checkout.

**Failure**: One session’s commit picked up uncommitted changes from the other session.

**Impact**: A commit message for one task attributed another task’s changes to that commit. The operator withdrew the more detailed January 2026 timeline in the original collection entry.

**Source**: [Multi-Agent Coordination Failure Case Study](../case-studies/claude-code-human-as-infrastructure.md)

### Personal Agent Gets User Banned From Resy (September 2026)

**Scenario**: A New York venture capitalist told Instinct, a personal AI assistant, to get him a table at 4 Charles Prime Rib on Resy, without saying how, and encouraged it to keep trying when it couldn't.

**Failure**: The agent kept polling for about two days until Resy deactivated the account. Its own activity summary, which the user posted after the ban, listed an availability sweep every 10 minutes around the clock plus a burst every 0.4 seconds at the 9am release, "roughly 200 API requests per hour" in total. The user said he didn't know it was doing this. The reporting does not establish its request budget or stopping conditions, and the summary's itemized figures do not reconcile with its reported total.

**Impact**: Resy deactivated the account for violating its Terms of Service and canceled all of its future reservations. It reinstated the account two days later with a warning that a repeat could cost him his Resy account and his American Express cards. A month earlier, another user's Hermes-based agent, built without a rate limit, got his Resy account suspended the same way.

**Source**: [The user's posted activity log](https://x.com/jbahrdestefano/status/2096676801204404604), [Business Insider via Yahoo](https://tech.yahoo.com/ai/deals/articles/vc-used-ai-try-snag-164417524.html) ([case study](../case-studies/resy-instinct-agent-ban.md))

## Why It Happens

1. **Unclear Completion Criteria**: Vague task definitions without specific success conditions
2. **Context Window Limitations**: Loss of earlier context (if context windows is saturated) leads to repetitive actions
3. **Overconfidence in Output**: Agent assumes its work is correct without validation

## Detection and Mitigation Strategies

1. **Clear Success Criteria**: Define for your agent explicit, measurable completion conditions with specific criteria that must be met before termination
2. **Progress Monitoring**: Track measurable progress indicators throughout task execution with regular progress checkpoints
3. **Timeout Mechanisms**: Implement time and resource limits for all tasks with computational resource monitoring
4. **Duplicate Action Detection**: Identify when agent repeats the same unsuccessful actions and enable failure recognition
5. **Adaptive Termination**: Adjust completion criteria based on task complexity and learn from past incomplete tasks

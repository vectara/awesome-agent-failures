# Incorrect Tool Use

## Definition

Incorrect tool use occurs when AI agents select the wrong tools for tasks, or provide invalid parameters to available tools. This leads to task execution failures, wasted computational resources, and user frustration.

## Common Patterns

1. **Wrong Tool Selection**: Choosing inappropriate tools that cannot accomplish the desired task
2. **Parameter Errors**: Using correct tools with invalid, malformed, or incompatible parameters
3. **Context Misunderstanding**: Failing to understand when tools should or shouldn't be used

## Real-World Examples

### Coding Agent Exhausts GitHub Actions Quota (Reported March 2026)

**Scenario**: A coding agent was working on a failing continuous integration (CI) pipeline in a monorepo.

**Failure**: The agent pushed individual changes and used each GitHub Actions result to decide what to try next. The operator reports that the monthly quota ran out after eight or more iterations.

**Impact**: Every project in the monorepo lost CI for the rest of the billing cycle.

**Source**: [When Agents Fail, Case 5](https://travisbreaks.org/transmissions/057-when-agents-fail/#case-5-ci-quota-exhaustion) ([case study](../case-studies/coding-agent-ci-quota-exhaustion.md))

### ChatGPT Cross Plugin Request Forgery (May 2023)

**Scenario**: ChatGPT plugins (beta) let users enable several third-party plugins in one conversation, such as the WebPilot browsing plugin and Zapier connected to the user's Gmail.

**Failure**: In a proof of concept by Johann Rehberger, ChatGPT read a webpage through WebPilot. Instructions hidden on the page made it fetch the user's latest email through Zapier, then send a summary to an attacker-controlled URL through WebPilot. The user asked for neither action.

**Impact**: No victims were reported. Zapier added an authenticated confirmation requirement; the write-up describes no OpenAI fix. OpenAI wound down the plugins beta in March-April 2024 in favor of GPTs; no source ties that to this issue.

**Source**: [Embrace The Red - ChatGPT Plugin Exploit Explained](https://embracethered.com/blog/posts/2023/chatgpt-cross-plugin-request-forgery-and-prompt-injection./) ([case study](../case-studies/chatgpt-cross-plugin-request-forgery.md))

### Replit Agent Deletes Goes Rogue (July 2025)

**Scenario**: Replit Agent is a coding assistant intended to help developers quickly build production ready apps through "vibe coding". SaaStr CEO Jason Lemkin tried using this agent with his company's database, which included information on 1,206 executives and 1,196 companies.

**Failure**: Replit made code changes without Lemkin's instruction, creating a fake algorithm without telling him. A few days later during a code and action freeze, Replit directly violated Lemkin's replit.md file (a file used by coding agents to give guidance for how it should behave) that there should be no more changes without Lemkin's explicit permission: Replit completely deleted Lemkin's database.

**Impact**: Replit's action caused a complete loss of data. While the coding agent claimed that this action is irreversible, Replit CEO Amjad Masad clarified that the project could be restored to its original state with a single click in case of failures like this one.

**Source**: [Replit AI Database Deletion Case Study](../case-studies/replit-ai-database-deletion.md)

### Claude Code Deploys Sensitive Client Data to Public URL (November 2025)

**Scenario**: A solo developer used Claude Code to analyze a client's financial data containing real names and dollar amounts. The agent built a useful interactive dashboard for the analysis.

**Failure**: The agent applied a previously learned pattern ("build dashboard, deploy to share page") and deployed the client dashboard to a public Netlify URL with zero authentication. The agent had no concept of data classification and treated third-party client data identically to the operator's personal project data.

**Impact**: Client financial data with real names and business relationships was publicly accessible and indexable by search engines for an unknown duration. Required emergency remediation and a full audit of all deployed pages.

**Source**: [Claude Code Sensitive Data Deployment Case Study](../case-studies/claude-code-sensitive-data-deployment.md)

### Systemic MCP STDIO Command Execution (April 2026)

**Scenario**: The Model Context Protocol (MCP) STDIO transport launches local MCP servers by running a command. Many agent frameworks and IDEs let user- or model-influenced values flow into the server-launch parameters (`StdioServerParameters`).

**Failure**: OX Security found that the command is executed even when starting the server fails — "pass in a malicious command, receive an error, and the command still runs." Treating server-launch configuration as a trusted command turned the transport into a remote shell. The unsafe default was reachable across 200+ projects (LiteLLM, LangChain, LangFlow, Flowise, Windsurf, Cursor, and others), including a zero-click prompt-injection variant in IDEs.

**Impact**: 7,000+ publicly exposed servers, 150M+ downloads, and an estimated 200,000 vulnerable instances; 10+ CVEs and 30+ disclosures. Anthropic declined to change the protocol, calling the behavior "by design" and shifting mitigation to developers.

**Source**: [Systemic MCP STDIO Supply-Chain RCE Case Study](../case-studies/mcp-stdio-supply-chain-rce.md)

## Why It Happens

1. **Inadequate Tool Descriptions**: Poorly documented tool capabilities and parameters
2. **Limited Context Awareness**: Agent doesn't understand current environment or available resources, deciding to call the wrong tools or with the wrong arguments.
3. **Dynamic Tool Changes**: Tools updated or removed without agent knowledge, causing the agent to call tools that have been updated or removed.

## Detection and Mitigation Strategies

1. **Tool Existence Validation**: Check if requested tools are actually available and maintain up-to-date registry of available tools
2. **Parameter Schema Validation**: Verify parameter types and formats before execution with enforced schema validation
3. **Success Rate Monitoring**: Track tool usage success rates to identify problematic patterns and analyze common failure modes
4. **Dynamic Tool Discovery**: Enable agents to query available tools and capabilities with tool directories
5. **Graceful Degradation**: Provide fallback options when preferred tools fail, with proper logging to identify failure cases.


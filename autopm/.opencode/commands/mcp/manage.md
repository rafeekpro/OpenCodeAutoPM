---
allowed-tools: Task, Bash, Read, Write, Edit, MultiEdit, Glob, Grep, WebFetch
command: manage
description: "Manages MCP server context setup and documentation refresh."

---

# MCP Management

Manages MCP server context and documentation through the mcp-context-manager agent.

## Required Documentation Access

**MANDATORY:** Before MCP management, query Context7 for best practices:

**Documentation Queries:**
- `mcp://context7/mcp/protocol` - protocol best practices
- `mcp://context7/mcp/servers` - servers best practices
- `mcp://context7/ai/context-management` - context management best practices
- `mcp://context7/mcp/integration` - integration best practices

## Subcommand: context-setup

**Usage**: `/mcp:manage setup [--server=context7|filesystem|custom] [--pool-name=pool] [--agents=agent1,agent2] [--max-size=100MB]`

**What this does**:
- Configures MCP server connections and authentication
- Sets up shared context pools between specified agents
- Implements context compression and optimization strategies
- Creates context handoff protocols for agent coordination
- Establishes monitoring and debugging capabilities
- Configures context security and access controls

Requirements for the agent:
- Configure MCP server connections with proper authentication
- Implement shared context pools with size and retention limits
- Set up context compression and deduplication mechanisms
- Create agent coordination protocols for context handoffs
- Add context monitoring and performance metrics
- Implement security controls for context access and isolation

## Subcommand: docs-refresh

**Usage**: `/mcp:manage refresh [--agent=agent-name] [--tech=technology] [--force] [--validate]`

**Examples**:
- `/mcp:manage refresh --agent=python-backend-engineer --tech=fastapi`
- `/mcp:manage refresh --tech=azure-devops --force`
- `/mcp:manage refresh --validate`

**What this does**:
- Fetches latest documentation from context7 servers
- Updates agent-specific documentation caches
- Validates documentation integrity and accessibility
- Reports cache status and refresh timestamps
- Clears stale or corrupted documentation entries

Requirements for the agent:
- Connect to context7 documentation servers using MCP protocol
- Fetch latest documentation for specified technologies/agents
- Update local documentation caches with version tracking
- Validate documentation integrity and format consistency
- Report refresh status, timestamps, and any errors encountered
- Clean up stale documentation entries and optimize cache usage

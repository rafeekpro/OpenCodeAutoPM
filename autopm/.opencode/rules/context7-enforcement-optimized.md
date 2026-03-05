# Context7 Documentation Enforcement (Optimized)

<priority>HIGHEST - ZERO TOLERANCE</priority>

<protocol>
WHEN YOU SEE: `/pm:command` or `@agent-name`

YOU MUST:
1. Read command/agent .md file → extract Documentation Queries
2. Query Context7 MCP for EACH listed mcp:// link
3. Summarize key findings
4. Proceed with Context7-verified guidance

Example output:
```
🔒 Context7 Enforcement Active
📋 Command: /pm:epic-decompose
📚 Querying Context7...
   ➜ mcp://context7/agile/epic-decomposition
   ➜ mcp://context7/agile/task-sizing
✅ Context7 complete
📖 Key findings: [summary]
```
</protocol>

<requirements>
DO:
✅ Read "Required Documentation Access" (commands) or "Documentation Queries" (agents)
✅ Query EVERY mcp:// link before execution
✅ Use API signatures from Context7, NOT training data
✅ Verify patterns, check breaking changes
✅ Summarize and apply Context7 guidance

DO NOT:
❌ Implement without querying Context7 first
❌ Rely on "I remember" — training data goes stale
❌ Skip queries for "simple" or "small" changes
❌ Proceed silently when Context7 query fails
❌ Use cached knowledge instead of live docs
</requirements>

<violations>
<immediate>
STOP execution → IDENTIFY unverified code → QUERY Context7 → REIMPLEMENT
</immediate>

<severity>
Level 1 (Minor): Partial queries → Complete + validate
Level 2 (Moderate): No queries → Stop + query + review
Level 3 (Critical): Contradicts Context7 → Delete + redo
</severity>

NO exceptions: "small changes", "I'm confident", "Context7 slow" — none qualify.
</violations>

<emergency_fallback>
If Context7 unavailable:
1. ALERT: "⚠️ Context7 MCP unavailable"
2. REQUEST user decision: WAIT (recommended) or PROCEED (risky)
3. DOCUMENT: // WARNING: No Context7 verification - MCP unavailable
4. FLAG: TODO re-verify when available

DO NOT silently proceed or assume training data is sufficient.
</emergency_fallback>

<automation>
Hooks:
- .opencode/hooks/pre-command-context7.js — intercepts commands
- .opencode/hooks/pre-agent-context7.js — intercepts agents

Metrics: 100% query rate | Zero training-data-only implementations | All API signatures verified
</automation>

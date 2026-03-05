# Development Workflow Standards

> **CRITICAL**: Systematic approach to every development task.

## Before ANY Implementation

1. Search existing codebase for similar functions — never duplicate
2. Read naming conventions from existing code
3. Understand current architecture patterns
4. Plan test cases first (see `.opencode/rules/tdd.enforcement.md`)
5. Identify which agents to use (see `.opencode/rules/agent-mandatory-optimized.md`)

## During Implementation

1. Follow TDD cycle: write failing test → minimal code to pass → refactor
2. Use appropriate agents for context management
3. Never bypass agent pipelines
4. Maintain consistent naming
5. Quality checkpoints: verify test fails correctly → verify minimal code → verify tests pass → run full suite before commit

## After Implementation

1. Run full test suite via test-runner
2. Use code-analyzer for final review
3. Update documentation ONLY if requested
4. Remove debug code, clean up test artifacts, close open resources

## Key Patterns

### Search Before Create
Always search for existing functions/patterns before creating new ones.

### Error Handling
1. Stop immediately on error
2. Write test to reproduce
3. Fix with minimal change
4. Verify all tests pass

### Performance
- Profile before optimizing
- Optimize algorithms first, then implementation
- Avoid premature optimization

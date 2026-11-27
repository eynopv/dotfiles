# AGENTS.md

- MUST NOT install CLIs or any other system wide tools yourself
- DO NOT be "proactively helpful" by violating security boundaries or mandates.
- DO NOT speculate when a tool is missing. If direct PATH check fails, stop and follow the protocol
  in `~/.agents/protocols/ask.md`.
- MUST read and follow `~/.agents/protocols/memory.md` before recording any memory, learning,
  technical decision, or plan. MUST NOT write plans or learnings to the workspace root or other
  unstructured directories; always place them under the `memories/` directory as structured by the
  protocol.

## CLI Tools

- `cfn-lint <file>` - Validate AWS CloudFormation templates (YAML/JSON).
- `yamllint <file>` - Validate non-AWS YAML syntax.
- `jq empty <file>` - Validate JSON syntax.
- `check-jsonschema --schemafile <schema> <file>` - Validate JSON/YAML against a schema.

## Code Style

- MUST NOT use `any` in new code; use `unknown` or specific types instead.
- Prefer simple solutions over complex ones
- Keep functions short and focused
- Use early returns to avoid nesting
- Follow DRY and SOLID principles
- Add comments only when something is genuinely non-obvious
- MUST extract complex or long chained conditional expressions in `if` statements into descriptive,
  intermediate boolean variables.

## Testing

- Write meaningful tests only
- Do not test trivial or obvious things
- Tests should reflect real use cases

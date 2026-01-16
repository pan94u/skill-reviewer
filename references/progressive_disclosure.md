# Progressive Disclosure Architecture

Progressive disclosure is the core design principle that makes Agent Skills flexible and scalable.

## The Three-Tier System

```
┌─────────────────────────────────────────────────────────────┐
│ Level 1: Metadata (Always Loaded)                           │
│ - name: skill identifier                                    │
│ - description: what + when (max 1024 chars)                 │
│ Cost: ~50-100 tokens per skill                              │
└─────────────────────────────────────────────────────────────┘
                           ↓
              (Triggered by user request)
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ Level 2: SKILL.md Body (When Triggered)                     │
│ - Core instructions                                         │
│ - Essential workflows                                       │
│ - Links to reference files                                  │
│ Cost: ~500-2000 tokens (keep under 500 lines)               │
└─────────────────────────────────────────────────────────────┘
                           ↓
              (As needed during execution)
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ Level 3: Bundled Resources (As Needed)                      │
│ - references/: Detailed documentation                       │
│ - scripts/: Executable code                                 │
│ - assets/: Templates and output files                       │
│ Cost: Variable, loaded only when needed                     │
└─────────────────────────────────────────────────────────────┘
```

## Why Progressive Disclosure Matters

### Context Window Efficiency
- 100 skills with full content = context window exhaustion
- 100 skills with progressive disclosure = minimal overhead

### Scalability
- Add unlimited skills without performance degradation
- Each skill can contain unlimited reference material

### Relevance
- Only load what's needed for the current task
- Reduce noise and improve focus

## Implementation Patterns

### Pattern 1: High-Level Guide with References

```markdown
# PDF Processing

## Quickstart
Extract text with pdfplumber:
[brief code example]

## Additional Capabilities
- **Form filling**: See [FORMS.md](references/forms.md)
- **API reference**: See [REFERENCE.md](references/reference.md)
```

### Pattern 2: Domain-Specific Organization

```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── references/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (opportunities, pipeline)
    └── product.md (API usage, features)
```

When user asks about sales metrics, Claude only reads `sales.md`.

### Pattern 3: Framework/Variant Organization

```
cloud-deploy/
├── SKILL.md (workflow + provider selection)
└── references/
    ├── aws.md (AWS deployment patterns)
    ├── gcp.md (GCP deployment patterns)
    └── azure.md (Azure deployment patterns)
```

### Pattern 4: Conditional Details

```markdown
# DOCX Processing

## Creating Documents
Use docx-js for new documents. See [DOCX-JS.md](references/docx-js.md).

## Editing Documents
For simple edits, modify the XML directly.

**For tracked changes**: See [REDLINING.md](references/redlining.md)
**For OOXML details**: See [OOXML.md](references/ooxml.md)
```

## User Decision Points (渐进式披露的用户决策点)

For workflow skills that coordinate multiple steps, implement user decision points:

```markdown
### Step 4: Suggest Next Action

**After completing current step, ask user:**

💡 下一步建议:
1. [Option A] - 推荐用于 X 场景
2. [Option B] - 适合 Y 场景
3. [Option C] - 继续其他任务

请选择: (1/2/3)
```

### Benefits of User Decision Points

1. **降低认知负担** - User focuses on one decision at a time
2. **提高可控性** - User maintains control over workflow
3. **更好的错误恢复** - Errors don't cascade through entire workflow
4. **灵活性** - User can skip steps or change direction

### When to Add Decision Points

- Before irreversible operations
- At workflow branch points
- After completing a major phase
- When multiple valid next steps exist

## Anti-Patterns to Avoid

### ❌ Loading Everything Upfront
```markdown
# Bad: All content in SKILL.md
[500+ lines of instructions, examples, references all inline]
```

### ❌ No Reference Links
```markdown
# Bad: No way to access additional detail
## Complex Feature
[Brief mention with no link to more information]
```

### ❌ Circular References
```markdown
# Bad: References that point to each other
See [A.md] for details → See [B.md] for details → See [A.md] for details
```

### ❌ Deeply Nested References
```markdown
# Bad: Too many levels of indirection
See [A.md] → See [B.md] → See [C.md] → See [D.md]
```

## Best Practices

1. **Keep SKILL.md lean** - Under 500 lines
2. **Use clear section headers** - Easy navigation
3. **Link to references explicitly** - "See [FILE.md](references/file.md)"
4. **Organize by use case** - Not by technical structure
5. **Include decision points** - For multi-step workflows
6. **Test with real scenarios** - Verify loading behavior

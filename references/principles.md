# Anthropic Skill Design Principles

Based on official Anthropic documentation and best practices.

## Principle 1: Concise is Key

The context window is a shared resource. Skills share it with:
- System prompt
- Conversation history
- Other skills' metadata
- User requests

**Default assumption**: Claude is already very smart. Only add context Claude doesn't already have.

**Challenge each piece of information**:
- Does Claude already know this?
- Is this essential for the task?
- Can this be moved to a reference file?

**Best Practice**: Prefer concise examples over verbose explanations. A single well-crafted example communicates more than paragraphs of description—and costs fewer tokens.

## Principle 2: Set Appropriate Degrees of Freedom

Match the level of specificity to the task's fragility and variability:

| Freedom Level | When to Use | Implementation |
|---------------|-------------|----------------|
| High | Multiple valid approaches, context-dependent decisions | Text-based instructions |
| Medium | Preferred pattern exists, some variation acceptable | Pseudocode or parameterized scripts |
| Low | Fragile operations, consistency critical | Specific scripts, few parameters |

**Analogy**: Think of Claude as exploring a path:
- Narrow bridge with cliffs → needs specific guardrails (low freedom)
- Open field → allows many routes (high freedom)

## Principle 3: Progressive Disclosure

Skills use a three-level loading system to manage context efficiently:

### Level 1 - Metadata (Always Loaded)
- `name`: Skill identifier
- `description`: What it does and when to use it

### Level 2 - SKILL.md Body (When Triggered)
- Core instructions
- Essential workflows
- Links to reference files

### Level 3 - Bundled Resources (As Needed)
- `scripts/`: Executable code
- `references/`: Detailed documentation
- `assets/`: Templates and output files

**Key Insight**: The amount of context that can be bundled into a skill is effectively unbounded because Claude only loads what it needs.

## Principle 4: Single Responsibility

Each skill should focus on one domain or task type:
- ✅ "PDF Processing" - focused on PDF operations
- ✅ "Code Review" - focused on reviewing code
- ❌ "Everything Tool" - too broad, unfocused

## Principle 5: Model-Invoked Discovery

Skills are triggered automatically based on context, not explicitly called:
- The `description` field is the primary triggering mechanism
- Include WHAT the skill does AND WHEN to use it
- Include trigger contexts, file types, task types, keywords

## Principle 6: Composability

Skills should work together without conflicts:
- Clear boundaries between skills
- No overlapping responsibilities
- Explicit handoff points when needed

## Principle 7: Testability

Skills should be verifiable:
- Test all bundled scripts
- Validate with real usage scenarios
- Iterate based on actual performance

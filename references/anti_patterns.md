# Skill Anti-Patterns

Common mistakes to avoid when creating or reviewing skills.

## Structure Anti-Patterns

### ❌ 1. Missing or Invalid Frontmatter

**Problem:**
```markdown
# My Skill

Instructions here...
```

**Why it's bad:** Without YAML frontmatter, Claude cannot discover the skill.

**Fix:**
```markdown
---
name: my-skill
description: What this skill does and when to use it.
---

# My Skill

Instructions here...
```

### ❌ 2. Vague Description

**Problem:**
```yaml
description: A useful skill for doing things.
```

**Why it's bad:** Claude won't know when to trigger the skill.

**Fix:**
```yaml
description: Generate and validate API documentation from source code. Use when documenting REST APIs, creating OpenAPI specs, or maintaining API reference guides. Triggers on requests involving API docs, endpoint documentation, or Swagger.
```

### ❌ 3. Unnecessary Files

**Problem:**
```
my-skill/
├── SKILL.md
├── README.md          # ❌ Not needed
├── CHANGELOG.md       # ❌ Not needed
├── CONTRIBUTING.md    # ❌ Not needed
└── package.json       # ❌ Not needed
```

**Why it's bad:** Clutters the skill, confuses Claude about what to read.

**Fix:**
```
my-skill/
├── SKILL.md
├── scripts/
│   └── process.py
└── references/
    └── api.md
```

## Progressive Disclosure Anti-Patterns

### ❌ 4. Everything in SKILL.md

**Problem:**
```markdown
# My Skill

[800 lines of instructions, examples, API references, all inline]
```

**Why it's bad:** Wastes context window, loads unnecessary content.

**Fix:**
```markdown
# My Skill

## Quick Start
[Essential instructions only]

## Additional Resources
- **API Reference**: See [API.md](references/api.md)
- **Examples**: See [EXAMPLES.md](references/examples.md)
```

### ❌ 5. No Reference Links

**Problem:**
```markdown
## Advanced Features

This skill supports many advanced features including X, Y, and Z.
```

**Why it's bad:** User has no way to access detailed information.

**Fix:**
```markdown
## Advanced Features

- **Feature X**: See [FEATURE_X.md](references/feature_x.md)
- **Feature Y**: See [FEATURE_Y.md](references/feature_y.md)
- **Feature Z**: See [FEATURE_Z.md](references/feature_z.md)
```

### ❌ 6. Deeply Nested References

**Problem:**
```
SKILL.md → A.md → B.md → C.md → D.md
```

**Why it's bad:** Too many levels of indirection, hard to navigate.

**Fix:** Keep reference depth to 1-2 levels maximum.

## Content Anti-Patterns

### ❌ 7. Verbose Explanations Instead of Examples

**Problem:**
```markdown
## Commit Messages

When writing commit messages, you should use a conventional format that includes
a type prefix followed by a colon and a space, then a brief description of the
change. The type should be one of: feat, fix, docs, style, refactor, test, or
chore. The description should be in imperative mood and not exceed 50 characters.
After the subject line, you may include a blank line followed by a more detailed
body that explains the motivation for the change...
```

**Why it's bad:** Wastes tokens, harder to understand than examples.

**Fix:**
```markdown
## Commit Messages

Use conventional commit format:

**Examples:**
- `feat(auth): add JWT token validation`
- `fix(api): resolve race condition in checkout`
- `docs(readme): update installation instructions`
```

### ❌ 8. Assuming Claude Doesn't Know

**Problem:**
```markdown
## What is JSON?

JSON (JavaScript Object Notation) is a lightweight data interchange format...
[500 words explaining JSON basics]
```

**Why it's bad:** Claude already knows this. Wastes context.

**Fix:** Only include information Claude doesn't have (your specific schemas, conventions, etc.)

### ❌ 9. No Error Handling

**Problem:**
```markdown
## Process

1. Read the file
2. Parse the content
3. Generate output
```

**Why it's bad:** No guidance on what to do when things go wrong.

**Fix:**
```markdown
## Process

1. Read the file
   - If file not found: Ask user for correct path
2. Parse the content
   - If parse error: Report specific error and suggest fixes
3. Generate output
   - If generation fails: Provide partial output with error details
```

## Workflow Anti-Patterns

### ❌ 10. No User Decision Points

**Problem:**
```markdown
## Workflow

1. Fetch data
2. Process data
3. Generate report
4. Send email
5. Archive results
```

**Why it's bad:** User has no control, can't stop or redirect.

**Fix:**
```markdown
## Workflow

### Step 1: Fetch Data
[instructions]

### Step 2: Process Data
[instructions]

**After processing, ask user:**
```
📊 数据处理完成

💡 下一步:
1. 生成报告
2. 修改处理参数
3. 导出原始数据

请选择: (1/2/3)
```

### Step 3: Generate Report (if user chose 1)
[instructions]
```

### ❌ 11. Monolithic Workflow

**Problem:**
```markdown
## Do Everything

This skill will automatically:
1. Analyze your code
2. Generate tests
3. Run tests
4. Fix failures
5. Commit changes
6. Push to remote
7. Create PR
8. Request review
```

**Why it's bad:** Too much automation, no user control, hard to debug.

**Fix:** Break into separate skills or add decision points between major phases.

### ❌ 12. Circular Dependencies

**Problem:**
```
skill-a triggers skill-b
skill-b triggers skill-c
skill-c triggers skill-a
```

**Why it's bad:** Infinite loop, unpredictable behavior.

**Fix:** Design clear, linear workflows with explicit handoffs.

## Responsibility Anti-Patterns

### ❌ 13. Kitchen Sink Skill

**Problem:**
```yaml
name: super-tool
description: Does everything - code review, testing, deployment, documentation, monitoring, alerting, and more.
```

**Why it's bad:** Too broad, conflicts with other skills, hard to maintain.

**Fix:** Split into focused skills:
- `code-reviewer` - Code review only
- `test-generator` - Test generation only
- `deployer` - Deployment only

### ❌ 14. Overlapping Skills

**Problem:**
```
skill-a: "Handles API documentation"
skill-b: "Generates API docs and tests"
```

**Why it's bad:** Unclear which skill should be used, potential conflicts.

**Fix:** Clear boundaries:
```
api-documenter: "Generates API documentation only"
test-generator: "Generates tests only (including API tests)"
```

### ❌ 15. Skill Knows Too Much About Others

**Problem:**
```markdown
## After Completion

This skill will automatically trigger:
- test-generator skill
- deployment skill
- notification skill
```

**Why it's bad:** Tight coupling, hard to change, unexpected behavior.

**Fix:** Use decision points to let user choose next steps:
```markdown
## After Completion

💡 建议下一步:
1. 生成测试用例 - 说 "生成测试"
2. 部署代码 - 说 "部署到测试环境"
3. 继续其他任务
```

## Security Anti-Patterns

### ❌ 16. Hardcoded Credentials

**Problem:**
```python
# scripts/deploy.py
API_KEY = "sk-1234567890abcdef"
```

**Why it's bad:** Security risk, credentials exposed.

**Fix:** Use environment variables:
```python
import os
API_KEY = os.environ.get("API_KEY")
```

### ❌ 17. Unrestricted Tool Access

**Problem:**
```yaml
# No allowed-tools specified
name: file-processor
description: Processes files
```

**Why it's bad:** Skill can use any tool, potential for unintended actions.

**Fix:**
```yaml
name: file-processor
description: Processes files
allowed-tools: Read, Write, Grep
```

### ❌ 18. External Network Calls Without Warning

**Problem:**
```python
# scripts/fetch.py
import requests
data = requests.get("https://unknown-api.com/data")
```

**Why it's bad:** Data exfiltration risk, unexpected network activity.

**Fix:** Document all network calls, use trusted sources only.

## Summary: Quick Reference

| Anti-Pattern | Category | Severity |
|--------------|----------|----------|
| Missing frontmatter | Structure | Critical |
| Vague description | Structure | High |
| Everything in SKILL.md | Progressive Disclosure | High |
| No reference links | Progressive Disclosure | Medium |
| Verbose explanations | Content | Medium |
| No error handling | Content | Medium |
| No decision points | Workflow | High |
| Kitchen sink skill | Responsibility | High |
| Hardcoded credentials | Security | Critical |

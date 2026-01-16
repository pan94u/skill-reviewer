---
name: skill-optimizer
description: Optimize and improve Claude skills based on Anthropic's official best practices and progressive disclosure principles. Use when auditing existing skills, improving skill quality, ensuring compliance with standards, or helping users create better skills. Triggers on requests involving skill optimization, skill review, skill audit, skill improvement, or skill quality check.
version: 1.0.0
---

# Skill Optimizer

Optimize and improve Claude skills based on Anthropic's official standards and progressive disclosure architecture.

## Trigger Conditions

Activate when user:
- Asks to optimize, review, or audit a skill
- Wants to improve an existing skill
- Is creating a new skill and wants guidance
- Mentions "skill quality", "skill standards", "skill best practices", "skill optimization"

## Optimization Workflow

### Step 1: Identify Target Skill

Ask user which skill to optimize, or identify from context.

```
🔍 Skill Optimization Started

Please provide the skill to optimize:
1. Specify skill path (e.g. .claude/skills/my-skill/)
2. Paste SKILL.md content
3. Optimize all skills in current directory

Choose: (1/2/3)
```

### Step 2: Load and Analyze

Read the target skill's SKILL.md and any bundled resources.

**Check for:**
- YAML frontmatter validity
- Required fields (name, description)
- Directory structure
- Reference files

### Step 3: Evaluate Against Checklist

Run through the quality checklist in [CHECKLIST.md](references/checklist.md).

**Key evaluation areas:**
1. Structure (15%)
2. Progressive Disclosure (20%)
3. Content Quality (20%)
4. Degrees of Freedom (10%)
5. Single Responsibility (15%)
6. User Decision Points (10%)
7. Security (5%)
8. Testability (5%)

### Step 4: Generate Optimization Report

Output a structured report following [REPORT_FORMAT.md](references/report_format.md).

**Report includes:**
- Overall score and rating
- Category-by-category evaluation
- Critical issues list
- Improvement suggestions
- Before/after examples

### Step 5: Offer Improvement Options

```
📋 Optimization Complete

Next steps:
1. Auto-fix critical issues
2. View detailed improvement suggestions
3. Generate optimized SKILL.md
4. Optimize other skills

Choose: (1/2/3/4)
```

**If user chooses 1:** Apply automatic fixes for critical issues
**If user chooses 2:** Provide detailed improvement guidance
**If user chooses 3:** Generate a rewritten, optimized version
**If user chooses 4:** Return to Step 1

## Quick Commands

| Command | Action |
|---------|--------|
| "Optimize {skill-name}" | Optimize specific skill |
| "Optimize all skills" | Optimize all skills in .claude/skills/ |
| "Generate optimized {skill-name}" | Generate optimized version |
| "Check progressive disclosure" | Focus on progressive disclosure issues |

## Reference Documents

| Document | Purpose |
|----------|---------|
| [PRINCIPLES.md](references/principles.md) | Anthropic's official design principles |
| [PROGRESSIVE_DISCLOSURE.md](references/progressive_disclosure.md) | Three-tier loading architecture |
| [CHECKLIST.md](references/checklist.md) | Complete quality checklist |
| [REPORT_FORMAT.md](references/report_format.md) | Review report template |
| [ANTI_PATTERNS.md](references/anti_patterns.md) | Common mistakes to avoid |

## Key Principles Summary

1. **Concise is Key** - Only add what Claude doesn't know
2. **Progressive Disclosure** - Three-tier loading (metadata → body → resources)
3. **Single Responsibility** - One skill, one purpose
4. **User Decision Points** - Let users control workflow
5. **Appropriate Freedom** - Match specificity to task fragility

## Common Issues Quick Reference

| Issue | Severity | Quick Fix |
|-------|----------|-----------|
| Missing frontmatter | Critical | Add YAML with name + description |
| Vague description | High | Add WHAT + WHEN + triggers |
| No reference links | High | Move details to references/ |
| No decision points | High | Add user choice prompts |
| Too verbose | Medium | Replace with examples |
| Kitchen sink scope | High | Split into focused skills |

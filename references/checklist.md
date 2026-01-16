# Skill Quality Checklist

Use this checklist to evaluate skill quality. Each item should be marked as:
- ✅ Pass
- ⚠️ Warning (minor issue)
- ❌ Fail (must fix)
- N/A (not applicable)

## 1. Structure (结构)

### 1.1 Required Elements
- [ ] Has SKILL.md file
- [ ] Has valid YAML frontmatter
- [ ] Has `name` field (lowercase, hyphens, max 64 chars)
- [ ] Has `description` field (max 1024 chars)
- [ ] Description includes WHAT the skill does
- [ ] Description includes WHEN to use it (triggers)

### 1.2 Directory Structure
- [ ] Follows standard structure: `skill-name/SKILL.md`
- [ ] Scripts in `scripts/` directory (if any)
- [ ] References in `references/` directory (if any)
- [ ] Assets in `assets/` directory (if any)
- [ ] No unnecessary files (README, CHANGELOG, etc.)

### 1.3 File Organization
- [ ] SKILL.md under 500 lines
- [ ] Large content moved to reference files
- [ ] Clear links to reference files
- [ ] No duplicate content between SKILL.md and references

## 2. Progressive Disclosure (渐进式披露)

### 2.1 Level 1 - Metadata
- [ ] Name is descriptive and unique
- [ ] Description is comprehensive but concise
- [ ] Description includes trigger keywords
- [ ] Description includes file types (if applicable)
- [ ] Description includes task types

### 2.2 Level 2 - SKILL.md Body
- [ ] Contains only essential instructions
- [ ] Has clear section structure
- [ ] Links to reference files for details
- [ ] No verbose explanations (use examples instead)
- [ ] Appropriate use of code examples

### 2.3 Level 3 - Bundled Resources
- [ ] Reference files are well-organized
- [ ] Scripts are tested and working
- [ ] Assets are necessary (not just nice-to-have)
- [ ] Clear naming conventions

## 3. Content Quality (内容质量)

### 3.1 Instructions
- [ ] Uses imperative/infinitive form
- [ ] Clear and actionable steps
- [ ] Appropriate level of detail
- [ ] No assumptions about user knowledge
- [ ] Handles edge cases

### 3.2 Examples
- [ ] Includes concrete input/output examples
- [ ] Examples are realistic and useful
- [ ] Examples demonstrate key patterns
- [ ] Not too many examples (quality over quantity)

### 3.3 Workflows
- [ ] Multi-step tasks have clear sequence
- [ ] Decision points are explicit
- [ ] Conditional branches are clear
- [ ] Error handling is addressed

## 4. Degrees of Freedom (自由度)

### 4.1 Appropriate Specificity
- [ ] High freedom for context-dependent tasks
- [ ] Medium freedom for preferred patterns
- [ ] Low freedom for fragile operations
- [ ] Scripts for deterministic tasks

### 4.2 Flexibility vs Consistency
- [ ] Templates for strict output formats
- [ ] Guidelines for flexible outputs
- [ ] Clear indication of required vs optional

## 5. Single Responsibility (单一职责)

### 5.1 Focus
- [ ] Skill has one clear purpose
- [ ] No overlapping with other skills
- [ ] Clear boundaries defined
- [ ] Appropriate scope (not too broad/narrow)

### 5.2 Composability
- [ ] Works well with other skills
- [ ] No conflicting instructions
- [ ] Clear handoff points (if applicable)

## 6. User Decision Points (用户决策点)

### 6.1 Workflow Skills
- [ ] Has decision points at key junctures
- [ ] Options are clearly presented
- [ ] Recommendations are provided
- [ ] User can skip or change direction

### 6.2 Decision Point Quality
- [ ] Clear question format
- [ ] Numbered options
- [ ] Brief explanation of each option
- [ ] Indication of recommended option

## 7. Security (安全性)

### 7.1 Script Safety
- [ ] No hardcoded credentials
- [ ] No unexpected network calls
- [ ] No file system modifications without purpose
- [ ] Dependencies are minimal and trusted

### 7.2 Tool Restrictions
- [ ] `allowed-tools` specified if needed
- [ ] Minimal permissions requested
- [ ] Destructive operations require confirmation

## 8. Testability (可测试性)

### 8.1 Verification
- [ ] Scripts have been tested
- [ ] Examples produce expected output
- [ ] Workflows have been validated
- [ ] Edge cases have been considered

### 8.2 Iteration
- [ ] Skill has been used in real scenarios
- [ ] Feedback has been incorporated
- [ ] Known limitations are documented

## Scoring Guide

| Score | Rating | Action |
|-------|--------|--------|
| 90-100% | Excellent | Ready for production |
| 75-89% | Good | Minor improvements recommended |
| 60-74% | Acceptable | Several improvements needed |
| 40-59% | Poor | Significant rework required |
| <40% | Failing | Major redesign needed |

## Priority of Fixes

1. **Critical** (must fix before use):
   - Missing required elements
   - Security issues
   - Broken scripts

2. **High** (fix soon):
   - Poor progressive disclosure
   - Missing decision points
   - Unclear instructions

3. **Medium** (improve when possible):
   - Verbose content
   - Missing examples
   - Suboptimal organization

4. **Low** (nice to have):
   - Style improvements
   - Additional examples
   - Documentation polish

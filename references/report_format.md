# Skill Optimization Report Format

Use this format when generating skill optimization reports.

## Report Template

```markdown
# Skill Optimization Report

## Basic Info

| Item | Content |
|------|---------|
| Skill Name | {skill_name} |
| Optimization Date | {date} |
| Optimizer | Claude Skill Optimizer |
| Overall Score | {score}/100 |
| Rating | {Excellent/Good/Acceptable/Poor/Failing} |

## Executive Summary

{2-3 sentences summarizing the skill's purpose, strengths, and main issues}

## Scoring Details

### 1. Structure - {score}/15

| Check Item | Status | Notes |
|------------|--------|-------|
| YAML frontmatter | ✅/⚠️/❌ | {brief note} |
| name field | ✅/⚠️/❌ | {brief note} |
| description field | ✅/⚠️/❌ | {brief note} |
| Directory structure | ✅/⚠️/❌ | {brief note} |
| File organization | ✅/⚠️/❌ | {brief note} |

### 2. Progressive Disclosure - {score}/20

| Check Item | Status | Notes |
|------------|--------|-------|
| Level 1 metadata | ✅/⚠️/❌ | {brief note} |
| Level 2 body | ✅/⚠️/❌ | {brief note} |
| Level 3 resources | ✅/⚠️/❌ | {brief note} |
| Reference linking | ✅/⚠️/❌ | {brief note} |

### 3. Content Quality - {score}/20

| Check Item | Status | Notes |
|------------|--------|-------|
| Instructions clarity | ✅/⚠️/❌ | {brief note} |
| Examples quality | ✅/⚠️/❌ | {brief note} |
| Workflow structure | ✅/⚠️/❌ | {brief note} |

### 4. Degrees of Freedom - {score}/10

| Check Item | Status | Notes |
|------------|--------|-------|
| Appropriate specificity | ✅/⚠️/❌ | {brief note} |
| Flexibility balance | ✅/⚠️/❌ | {brief note} |

### 5. Single Responsibility - {score}/15

| Check Item | Status | Notes |
|------------|--------|-------|
| Clear focus | ✅/⚠️/❌ | {brief note} |
| Scope appropriateness | ✅/⚠️/❌ | {brief note} |
| Composability | ✅/⚠️/❌ | {brief note} |

### 6. User Decision Points - {score}/10

| Check Item | Status | Notes |
|------------|--------|-------|
| Decision points exist | ✅/⚠️/❌/N/A | {brief note} |
| Options clarity | ✅/⚠️/❌/N/A | {brief note} |
| Recommendations provided | ✅/⚠️/❌/N/A | {brief note} |

### 7. Security - {score}/5

| Check Item | Status | Notes |
|------------|--------|-------|
| Script safety | ✅/⚠️/❌/N/A | {brief note} |
| Tool restrictions | ✅/⚠️/❌/N/A | {brief note} |

### 8. Testability - {score}/5

| Check Item | Status | Notes |
|------------|--------|-------|
| Scripts tested | ✅/⚠️/❌/N/A | {brief note} |
| Real-world validation | ✅/⚠️/❌/N/A | {brief note} |

## Main Issues

### Critical Issues (Must Fix)

{List critical issues that must be fixed before use}

1. **{Issue Title}**
   - Problem: {description}
   - Impact: {impact}
   - Recommendation: {recommendation}

### High Priority Issues (Fix Soon)

{List high priority issues}

1. **{Issue Title}**
   - Problem: {description}
   - Recommendation: {recommendation}

### Medium Priority Issues (Suggested Improvements)

{List medium priority issues}

1. **{Issue Title}**
   - Problem: {description}
   - Recommendation: {recommendation}

## Improvement Suggestions

### Quick Wins

{List quick improvements that can be made immediately}

1. {Improvement 1}
2. {Improvement 2}

### Structural Improvements

{List structural changes recommended}

1. {Improvement 1}
2. {Improvement 2}

### Progressive Disclosure Improvements

{List progressive disclosure improvements}

1. {Improvement 1}
2. {Improvement 2}

### Decision Point Improvements

{List decision point improvements if applicable}

1. {Improvement 1}
2. {Improvement 2}

## Optimized Example

{If applicable, provide a rewritten example of a key section}

### Before

```markdown
{original content}
```

### After

```markdown
{improved content}
```

## Summary

| Dimension | Current State | Target State |
|-----------|---------------|--------------|
| Structure | {status} | {target} |
| Progressive Disclosure | {status} | {target} |
| Content Quality | {status} | {target} |
| User Decision Points | {status} | {target} |

**Next Steps**: {1-2 sentences on recommended next steps}
```

## Scoring Weights

| Category | Weight | Max Score |
|----------|--------|-----------|
| Structure | 15% | 15 |
| Progressive Disclosure | 20% | 20 |
| Content Quality | 20% | 20 |
| Degrees of Freedom | 10% | 10 |
| Single Responsibility | 15% | 15 |
| User Decision Points | 10% | 10 |
| Security | 5% | 5 |
| Testability | 5% | 5 |
| **Total** | **100%** | **100** |

## Status Icons

- ✅ Pass - Meets or exceeds standards
- ⚠️ Warning - Minor issue, improvement recommended
- ❌ Fail - Does not meet standards, must fix
- N/A - Not applicable to this skill

## Rating Thresholds

| Score Range | Rating | Description |
|-------------|--------|-------------|
| 90-100 | Excellent | Production-ready, exemplary skill |
| 75-89 | Good | Ready for use, minor improvements possible |
| 60-74 | Acceptable | Functional but needs improvement |
| 40-59 | Poor | Significant issues, rework required |
| 0-39 | Failing | Major redesign needed |

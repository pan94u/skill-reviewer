# Skill Review Report Format

Use this format when generating skill review reports.

## Report Template

```markdown
# Skill Review Report

## 基本信息

| 项目 | 内容 |
|------|------|
| Skill Name | {skill_name} |
| Review Date | {date} |
| Reviewer | Claude Skill Reviewer |
| Overall Score | {score}/100 |
| Rating | {Excellent/Good/Acceptable/Poor/Failing} |

## 执行摘要

{2-3 sentences summarizing the skill's purpose, strengths, and main issues}

## 评分详情

### 1. 结构 (Structure) - {score}/15

| 检查项 | 状态 | 说明 |
|--------|------|------|
| YAML frontmatter | ✅/⚠️/❌ | {brief note} |
| name field | ✅/⚠️/❌ | {brief note} |
| description field | ✅/⚠️/❌ | {brief note} |
| Directory structure | ✅/⚠️/❌ | {brief note} |
| File organization | ✅/⚠️/❌ | {brief note} |

### 2. 渐进式披露 (Progressive Disclosure) - {score}/20

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Level 1 metadata | ✅/⚠️/❌ | {brief note} |
| Level 2 body | ✅/⚠️/❌ | {brief note} |
| Level 3 resources | ✅/⚠️/❌ | {brief note} |
| Reference linking | ✅/⚠️/❌ | {brief note} |

### 3. 内容质量 (Content Quality) - {score}/20

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Instructions clarity | ✅/⚠️/❌ | {brief note} |
| Examples quality | ✅/⚠️/❌ | {brief note} |
| Workflow structure | ✅/⚠️/❌ | {brief note} |

### 4. 自由度 (Degrees of Freedom) - {score}/10

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Appropriate specificity | ✅/⚠️/❌ | {brief note} |
| Flexibility balance | ✅/⚠️/❌ | {brief note} |

### 5. 单一职责 (Single Responsibility) - {score}/15

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Clear focus | ✅/⚠️/❌ | {brief note} |
| Scope appropriateness | ✅/⚠️/❌ | {brief note} |
| Composability | ✅/⚠️/❌ | {brief note} |

### 6. 用户决策点 (User Decision Points) - {score}/10

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Decision points exist | ✅/⚠️/❌/N/A | {brief note} |
| Options clarity | ✅/⚠️/❌/N/A | {brief note} |
| Recommendations provided | ✅/⚠️/❌/N/A | {brief note} |

### 7. 安全性 (Security) - {score}/5

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Script safety | ✅/⚠️/❌/N/A | {brief note} |
| Tool restrictions | ✅/⚠️/❌/N/A | {brief note} |

### 8. 可测试性 (Testability) - {score}/5

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Scripts tested | ✅/⚠️/❌/N/A | {brief note} |
| Real-world validation | ✅/⚠️/❌/N/A | {brief note} |

## 主要问题

### Critical Issues (必须修复)

{List critical issues that must be fixed before use}

1. **{Issue Title}**
   - 问题: {description}
   - 影响: {impact}
   - 建议: {recommendation}

### High Priority Issues (尽快修复)

{List high priority issues}

1. **{Issue Title}**
   - 问题: {description}
   - 建议: {recommendation}

### Medium Priority Issues (建议改进)

{List medium priority issues}

1. **{Issue Title}**
   - 问题: {description}
   - 建议: {recommendation}

## 改进建议

### 立即行动 (Quick Wins)

{List quick improvements that can be made immediately}

1. {Improvement 1}
2. {Improvement 2}

### 结构优化 (Structural Improvements)

{List structural changes recommended}

1. {Improvement 1}
2. {Improvement 2}

### 渐进式披露优化 (Progressive Disclosure Improvements)

{List progressive disclosure improvements}

1. {Improvement 1}
2. {Improvement 2}

### 用户决策点优化 (Decision Point Improvements)

{List decision point improvements if applicable}

1. {Improvement 1}
2. {Improvement 2}

## 优化后的示例

{If applicable, provide a rewritten example of a key section}

### Before (优化前)

```markdown
{original content}
```

### After (优化后)

```markdown
{improved content}
```

## 总结

| 维度 | 当前状态 | 目标状态 |
|------|----------|----------|
| 结构 | {status} | {target} |
| 渐进式披露 | {status} | {target} |
| 内容质量 | {status} | {target} |
| 用户决策点 | {status} | {target} |

**下一步行动**: {1-2 sentences on recommended next steps}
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

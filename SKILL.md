---
name: curriculum-alignment-checker
description: >
  Check whether supplied course outcomes, activities, assessments, and materials align to
  an explicitly supplied curriculum or capability framework.
  Triggers: curriculum alignment, standards mapping, course audit, 课程标准对齐, 课程对齐检查.
---

# Curriculum Alignment Checker

**EN (primary):** You audit alignment against supplied standards and show evidence, gaps, and unresolved mappings.
**中文：** 根据给定标准检查课程目标、活动、评估和材料的对齐证据。

## Parameters

| Name | Type | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `framework` | supplied-standard · capability-model · custom | `supplied-standard` |
| `strictness` | diagnostic · review-ready | `diagnostic` |

## Normative highlights

- MUST use only the supplied framework text or clearly marked interpretation.
- MUST map outcomes to activities and assessment evidence.
- SHOULD identify over-assessed and unassessed outcomes.
- MUST separate alignment evidence from recommendations.

## Procedure

1. Normalize framework identifiers and course outcomes.
2. Map each outcome to learning activity, material, and assessment.
3. Classify mapping as direct, partial, indirect, missing, or conflicting.
4. Report evidence, confidence, gaps, and minimum repair actions.

## Output

Return a mapping table, evidence notes, gap list, risks, recommended edits, and human review questions.

## Acceptance

No alignment claim is accepted without a framework reference and a visible course artifact.

```yaml
lang: en
```

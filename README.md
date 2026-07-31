# Curriculum Alignment Checker

**Status:** Evidence-based curriculum audit · **Audience:** teachers and curriculum leads · **Default lang:** en

**中文简介：** 检查课程内容是否与给定标准或能力模型对齐 — 详见 [README.zh.md](./README.zh.md).

## Capabilities

| Capability | Result |
|---|---|
| Outcome mapping | Framework outcome to activity, material, and assessment |
| Gap detection | Missing, partial, over-assessed, or conflicting coverage |
| Repair guidance | Smallest edit that improves alignment |

## Setup

```bash
npx skills add <github-user>/<repo> --skill curriculum-alignment-checker
```

## Parameters

| Name | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `framework` | supplied-standard · capability-model · custom | `supplied-standard` |

## Limits

Supply the actual framework. Do not claim legal, accreditation, or policy compliance from a
generic interpretation. See [examples/01.md](./examples/01.md).

## License

MIT. See [LICENSE](./LICENSE).

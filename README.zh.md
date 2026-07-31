# 课程对齐检查器

English primary — [README.md](./README.md)

## 能力

根据提供的课程标准、能力模型或自定义框架，把课程目标分别映射到活动、材料和评估证据，
标记直接、部分、间接、缺失或冲突关系，并给出最小修复建议。

## 安装与参数

```bash
npx skills add <github-user>/<repo> --skill curriculum-alignment-checker
```

`lang` 默认 `en`；`framework` 支持 supplied-standard、capability-model、custom。

## 边界

必须提供实际框架文本或稳定标识。没有依据时不声称完成课程标准、认证或政策合规检查。

## 示例

查看 [examples/01.md](./examples/01.md)。

## 许可

MIT 许可，详见 [LICENSE](./LICENSE)。

# Skills

每个 skill 一个子目录，**目录名即 slug**（lowercase + hyphen，
正则 `^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?$`）。

## 目录结构

```
skills/
  <slug>/
    SKILL.md          必需
    scripts/          可选 — Python / Bash 辅助脚本
    references/       可选 — 文档 / 参考资料
    assets/           可选 — 图片等
```

## SKILL.md 格式

每个 skill 都是 Anthropic-style 的 markdown bundle：YAML frontmatter
打头，后面是 agent 会读到的指令正文。

```yaml
---
name: 显示名（可中文）
description: 一句话描述
tags: [tag1, tag2]
kind: workflow
---

主体 markdown，agent 会读这部分作为指令。
```

### 字段

| key | 必填 | 说明 |
|---|---|---|
| `name` | 否 | 客户端列表展示；未填用 slug |
| `description` | 否 | 列表卡片副文案 |
| `tags` | 否 | 字符串数组，用于筛选 |
| `kind` | 否 | `workflow`（用户面工作流）或 `capability`（外部能力）；默认 `capability` |

其它任意字段都会被透传到客户端（agent runtime 可能用到）。

## 示例

见 [`hello-world/SKILL.md`](hello-world/SKILL.md)。

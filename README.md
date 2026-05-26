# Corivo Skill 市场（公开）

Corivo Desktop 的公开 skill 内容源。本仓库的内容会被 Corivo 后端
（[`corivo-app/apps/api`](https://github.com/Principle-Labs)）镜像，
按 commit SHA 钉死提供给桌面客户端。

## 仓库结构

每个 skill 是 `skills/<slug>/` 下的一个目录，必须含 `SKILL.md`。
详见 [`skills/README.md`](skills/README.md)。

## 贡献

PR 欢迎。新 skill 应当：

- 不依赖私有 / 闭源工具
- 不包含任何凭据、内部链接或敏感信息
- 遵循 [SKILL.md 格式](skills/README.md)

合并到 `main` 后，已配置的 GitHub webhook 会即时通知 Corivo API 拉新版本，
桌面客户端下次刷新市场即可看到。

## License

[MIT](LICENSE)

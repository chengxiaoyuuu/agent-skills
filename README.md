# agent-skills

个人技能仓库，用于存放可复用的 Agent 技能，通过 `ais`（ai-rules-sync）分发到各个项目。

## 目录约定

`ais init` 已按工具生成源目录，技能放在对应目录下：

```
agent-skills/
├── ai-rules-sync.json         # 源目录映射（ais init 生成）
├── .agents/skills/<name>/     # DeepSeek Harness
├── .cursor/skills/<name>/     # Cursor
└── .trae/skills/<name>/       # Trae
```

每个技能一个子目录，内含 `SKILL.md`：

- `name` / `description`：技能名与一句话用途（便于自动匹配）
- 适用场景（When to use）
- 执行步骤（Steps）
- 注意事项与示例

## 在项目中使用

```bash
ais use https://github.com/chengxiaoyuuu/agent-skills.git
ais deepseek skills add demo
```

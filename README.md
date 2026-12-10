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

## 已有技能

| 技能 | 位置 | 用途 |
| --- | --- | --- |
| `demo` | `.agents/skills/demo/` | 测试用示例 |
| `用户视角模块讲解` | `.cursor/skills/用户视角模块讲解/` | 用业务用户听得懂的话讲清一个模块：是什么、怎么点、怎么验证 |

## 常用命令

命令名是 `ais`，不是 `ai-rules-sync`。

### 1. 建仓库（只做一次）

```bash
npm install -g ai-rules-sync --cache "$HOME/.npm-cache"
ais --version                                   # 确认装好

mkdir -p ~/yyq/agent-skills && cd ~/yyq/agent-skills
ais init --only cursor trae deepseek            # 生成三套源目录 + ai-rules-sync.json
```

`ais init` 的可选项：

```bash
ais init --only cursor trae deepseek    # 只生成指定工具
ais init --exclude trae                 # 排除某工具
ais init --no-dirs                      # 只写 ai-rules-sync.json，不建目录
ais init --force                        # 覆盖已有 ai-rules-sync.json
```

### 2. 在项目里接入本仓库

```bash
cd 你的项目
ais use https://github.com/chengxiaoyuuu/agent-skills.git
# 也可以直接用本地路径，改完技能不必推远端就能同步：
# ais use ~/yyq/agent-skills

ais deepseek skills add demo            # 装单个技能到 .agents/skills/
ais deepseek skills add-all             # 装全部 deepseek 技能
ais install                             # 按 ai-rules-sync.json 全量安装
```

`ais use` 会在项目里写 `ai-rules-sync.json`，记录仓库地址与已装条目。

### 3. 把项目里的技能收进仓库

比手工 `cp` + `git commit` 更靠谱，它会同步更新 `ai-rules-sync.json` 并提交。

```bash
ais cursor skills import 用户视角模块讲解        # 收进仓库并提交
ais cursor skills import 用户视角模块讲解 -p     # 收进仓库并推送
ais import <文件或目录> --dry-run                # 通用版，自动识别工具，先预览
ais import <文件或目录> -m "feat: 说明" -p       # 自定义提交信息
```

> 导入的是**项目里**的 `.cursor/skills/xxx`；如果源文件在别处（比如另一个项目的 skills 目录），先 `cp` 进目标项目的对应目录，再 `import`。

### 4. 日常维护

```bash
ais status                              # 当前项目的仓库 + 配置状态
ais status --json                       # 机器可读
ais ls                                  # 列出已知仓库
ais search 用户视角                      # 搜仓库里有哪些条目
ais search --unconfigured               # 只看本项目还没装的
ais check                               # 检查仓库远端有没有更新
ais update                              # 拉取更新并重装已装条目
ais cursor skills remove demo --dry-run # 先预览再删
ais cursor skills remove demo           # 从项目移除（不删仓库里的）
```

### 5. 各工具的差别

技能是**按工具分目录**的，互相不通：

```bash
ais cursor   skills add|remove|import|add-all|install
ais trae     skills add|remove|import|add-all|install
ais deepseek skills add|remove|import|add-all|install
```

- `ais cursor skills add X` 从 `.cursor/skills/X` 取，装到项目的 `.cursor/skills/`
- `ais deepseek skills add X` 从 `.agents/skills/X` 取，装到项目的 `.agents/skills/`
- 同一个技能想给多个工具用，得在每个工具目录下各放一份

`deepseek` 目前只有 `install` 和 `skills` 两个子命令，没有 rules/commands/agents。

## 注意事项

- 安装的条目是**符号链接**，指回仓库；仓库一动，项目里的技能跟着变。
- `ai-rules-sync.local.json` 是本机私有配置，`--local` 写入，不进版本库。
- 想验证装好没有：在项目里 `ls -l .agents/skills/`，应看到指向 `~/yyq/agent-skills/.agents/skills/xxx` 的软链。

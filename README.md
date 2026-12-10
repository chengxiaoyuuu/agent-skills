# agent-skills

个人技能仓库，用于存放可复用的 Agent 技能，通过 `ais`（ai-rules-sync）分发到各个项目。

## 目录约定

所有技能统一放在根目录的 `skills/` 下，一份源供所有工具共用（`ai-rules-sync.json` 里用通配符 `"*"` 配置）：

```
agent-skills/
├── ai-rules-sync.json          # { "*": { "skills": "skills" } }
└── skills/
    ├── demo/SKILL.md
    └── 用户视角模块讲解/SKILL.md
```

每个技能一个子目录，内含 `SKILL.md`：

- `name` / `description`：技能名与一句话用途（便于自动匹配）
- 适用场景（When to use）
- 执行步骤（Steps）
- 注意事项与示例

> 装到项目里时，`ais` 会按工具自动落到 `.cursor/skills/`、`.agents/skills/`、`.trae/skills/`，源目录只有一个。

## 已有技能

| 技能 | 位置 | 用途 |
| --- | --- | --- |
| `demo` | `skills/demo/` | 测试用示例 |
| `用户视角模块讲解` | `skills/用户视角模块讲解/` | 用业务用户听得懂的话讲清一个模块：是什么、怎么点、怎么验证 |

## 常用命令

命令名是 `ais`，不是 `ai-rules-sync`。

### 1. 建仓库（只做一次）

```bash
npm install -g ai-rules-sync --cache "$HOME/.npm-cache"
ais --version                                   # 确认装好

mkdir -p ~/yyq/agent-skills && cd ~/yyq/agent-skills
ais init                                        # 生成 ai-rules-sync.json + 各工具源目录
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

# 指向仓库：远端地址，或本地路径（本地路径是软链，改完技能立即生效、不用推）
ais use https://github.com/chengxiaoyuuu/agent-skills.git
ais use ~/yyq/agent-skills

# 确认接上了
ais status
ais ls
ais search                       # 列出仓库里所有可装条目
```

### 3. 安装技能（最常用）

技能装到哪个目录由**工具**决定，源都是 `skills/`：

```bash
# —— Cursor ——
ais cursor skills add 用户视角模块讲解           # 单个，装到 .cursor/skills/
ais cursor skills add demo 我的示例               # 单个 + 别名：装成 .cursor/skills/我的示例
ais cursor skills add-all                        # 仓库里全部 cursor 技能
ais cursor skills add-all --dry-run              # 先看会装哪些
ais cursor skills add-all --interactive          # 逐个确认
ais cursor skills install                        # 按 ai-rules-sync.json 里已登记的批量装

# —— Trae ——
ais trae skills add 用户视角模块讲解
ais trae skills add-all

# —— DeepSeek Harness ——
ais deepseek skills add 用户视角模块讲解
ais deepseek skills add-all
ais deepseek skills install

# —— 通用写法（自动识别工具）——
ais add 用户视角模块讲解
ais install                                      # 项目配置里登记的全部装一遍
```

进阶用法：

```bash
ais cursor skills add demo --local               # 只写本地配置，不进版本库
ais cursor skills add demo --user                # 装成全局，所有项目共享
ais cursor skills add demo --target-dir 自定义路径  # 指定落点
ais install --user                               # 安装所有全局登记的条目
```

装完验证（装的是软链，指回仓库）：

```bash
ls -l .cursor/skills/          # 应看到 xx -> ~/.config/ai-rules-sync/repos/agent-skills/skills/xx
ls -l .agents/skills/
cat ai-rules-sync.json         # 能看到本次新增的登记
```

> 项目里被装进去的技能目录会自动写进该项目的 `.gitignore`（软链指向本机仓库路径，不该提交）。

### 4. 把项目里的技能收进仓库

比手工 `cp` + `git commit` 更靠谱，它会同步更新 `ai-rules-sync.json` 并提交。

```bash
ais cursor skills import 用户视角模块讲解        # 从项目收进仓库并提交
ais cursor skills import 用户视角模块讲解 -p     # 收进仓库并推送
ais cursor skills import 用户视角模块讲解 -f     # 仓库里已存在则覆盖
ais import <文件或目录> --dry-run                # 通用版，自动识别工具，先预览
ais import <文件或目录> -m "feat: 说明" -p       # 自定义提交信息
```

> 导入的是**当前项目里**的 `.cursor/skills/xxx`；源文件在别处时，先 `cp` 进项目对应目录再 `import`。

### 5. 日常维护

```bash
ais status                              # 当前项目的仓库 + 配置状态
ais status --json                       # 机器可读
ais ls                                  # 列出已知仓库
ais search 用户视角                      # 搜条目
ais search --unconfigured               # 只看本项目还没装的
ais search --tools cursor               # 按工具过滤
ais check                               # 检查仓库远端有没有更新
ais update                              # 拉取更新并重装已装条目
ais cursor skills remove demo --dry-run # 先预览再删
ais cursor skills remove demo           # 从项目移除（不删仓库里的）
ais cursor skills remove demo --user    # 从全局配置移除
```

### 6. 各工具的子命令对照

```bash
ais <tool> skills add|remove|import|add-all|install
```

```bash
ais cursor    skills ...    # .cursor/skills/
ais trae      skills ...    # .trae/skills/
ais deepseek  skills ...    # .agents/skills/
ais claude    skills ...    # Claude
ais codex     skills ...    # Codex
ais opencode  skills ...    # OpenCode
```

`deepseek` 目前只有 `install` 和 `skills` 两个子命令，没有 rules/commands/agents。

## 注意事项

- 安装的是**符号链接**，指回 `~/.config/ai-rules-sync/repos/agent-skills`；仓库一改，项目里的技能跟着变。
- `ais use ~/yyq/agent-skills` 这种本地路径写法会把仓库软链进 `~/.config/ai-rules-sync/repos/`，改完不必推远端。
- `ai-rules-sync.local.json` 是本机私有配置（`--local` 写入），不进版本库。
- git 默认转义中文路径，`git ls-files` 看不到中文名时加 `-c core.quotePath=false`。

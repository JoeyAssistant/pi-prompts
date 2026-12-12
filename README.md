# pi-prompts

我的 [pi coding agent](https://github.com/earendil-works/pi-coding-agent) 个人提示词仓库：管理 pi 的全局追加系统提示词和 prompt 模板（斜杠命令）。

## 文件说明

| 文件 | 部署位置 | 作用 |
|---|---|---|
| `APPEND_SYSTEM.md` | `~/.pi/agent/APPEND_SYSTEM.md` | 追加到 pi 默认系统提示词之后的全局指令（当前为空） |
| `prompts/cn.md` | `~/.pi/agent/prompts/cn.md` | `/cn` 命令：要求模型的 thinking 与回复均使用简体中文 |

## 部署

部署目录为 pi 的 agent 目录（默认 `~/.pi/agent/`）。

方式一：直接复制

```bash
cp APPEND_SYSTEM.md ~/.pi/agent/APPEND_SYSTEM.md
cp prompts/*.md ~/.pi/agent/prompts/
```

方式二：软链接（推荐，仓库改动即生效）

```bash
mkdir -p ~/.pi/agent/prompts
ln -sf "$(pwd)/APPEND_SYSTEM.md" ~/.pi/agent/APPEND_SYSTEM.md
ln -sf "$(pwd)/prompts/cn.md" ~/.pi/agent/prompts/cn.md
```

## 生效方式

- 新会话：自动加载
- 已打开的会话：运行 `/reload`

## 相关说明

- `APPEND_SYSTEM.md` 是**追加**，不覆盖 pi 内置的系统提示词；如需完全替换默认系统提示词，使用 `~/.pi/agent/SYSTEM.md`
- 经实测，`APPEND_SYSTEM.md` 中"使用中文"的指令对模型回复有效，但对 thinking 语言基本无效；以 user message 形式注入的 `/cn` 模板效果更好，因此系统提示词保持为空，语言控制靠 `/cn` 手动触发
- agent 目录位置可通过环境变量 `PI_CODING_AGENT_DIR` 修改

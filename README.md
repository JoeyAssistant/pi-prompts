# pi-prompts

我的 [pi coding agent](https://github.com/earendil-works/pi-coding-agent) 个人全局追加系统提示词仓库。

## 文件说明

| 文件 | 作用 |
|---|---|
| `APPEND_SYSTEM.md` | 追加到 pi 默认系统提示词之后的全局指令（当前：思考与回复均使用中文） |

## 部署

部署目录为 pi 的 agent 目录（默认 `~/.pi/agent/`），目标文件：

```
~/.pi/agent/APPEND_SYSTEM.md
```

方式一：直接复制

```bash
cp APPEND_SYSTEM.md ~/.pi/agent/APPEND_SYSTEM.md
```

方式二：软链接（推荐，仓库改动即生效）

```bash
ln -sf "$(pwd)/APPEND_SYSTEM.md" ~/.pi/agent/APPEND_SYSTEM.md
```

## 生效方式

- 新会话：自动加载
- 已打开的会话：运行 `/reload`

## 相关说明

- `APPEND_SYSTEM.md` 是**追加**，不覆盖 pi 内置的系统提示词；如需完全替换默认系统提示词，使用 `~/.pi/agent/SYSTEM.md`
- agent 目录位置可通过环境变量 `PI_CODING_AGENT_DIR` 修改
- 备份原文件可先执行：`cp ~/.pi/agent/APPEND_SYSTEM.md ~/.pi/agent/APPEND_SYSTEM.md.bak`

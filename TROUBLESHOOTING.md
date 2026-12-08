# Claude Code & MCP 2026 高频报错与排障速查表（Troubleshooting）

## 1. `Error: spawn npx ENOENT`（MCP Server 启动失败）
- **根因**：使用 `nvm` / `fnm` / `volta` 管理 Node.js 时，GUI 客户端或非交互子进程未加载 `~/.zshrc`，找不到 `npx`。
- **修复**：
  1. 终端运行 `which npx` 与 `which node` 获取绝对路径；
  2. 在 `mcp.json` 中将 `"command"` 改为绝对路径（或在 `"env"` 中显式传入包含 Node bin 目录的 `"PATH"`，见 [`examples/mcp.starter.json`](./examples/mcp.starter.json)）。

## 2. 会话进行一半突然响应极慢、反复改坏旧代码
- **根因**：单会话累积大量报错栈与全文读取输出，上下文超过 65% 后注意力稀释。
- **修复**：
  1. 先让 Agent 将当前进度与待办以 10 行以内写入本地 `TODO.md`；
  2. 执行 `/clear` 清空上下文（比连续多次 `/compact` 更彻底、Token 成本更低）；
  3. 新会话首句直接指定：`读取 TODO.md 第 2 项并仅修改对应模块`。

## 3. MCP 工具挂载过多导致首轮对话即消耗上万 Token
- **根因**：每个启用的 MCP Server 都会把全部 Tool JSON Schema 注入系统提示词。
- **修复**：日常开发同时启用的 MCP 控制在 **2~3 个以内**，低频工具用按需 CLI 脚本替代常驻 MCP。

## 4. Agent 顺手重排无关代码导致 Git Diff 难以 Code Review
- **根因**：缺少最小化改动约束。
- **修复**：在根目录 `CLAUDE.md` 写入最小化 Diff 铁律（参考 [`examples/CLAUDE.fullstack-nextjs.md`](./examples/CLAUDE.fullstack-nextjs.md)），并挂载 [`skills/claude-token-guard/SKILL.md`](./skills/claude-token-guard/SKILL.md)。

---

> 需要完整 **8 页全彩图文排版 PDF + 全套企业级 `CLAUDE.md` / 代码审校指令 / WorkBuddy 5 套办公自动化 Skill 压缩包**？
> - **双册超值全家桶（¥7.9 自动秒发）**：https://mbd.pub/o/bread/YZaXk5ZvbQ==
> - **Claude Code 单册套装（¥4.9）**：https://mbd.pub/o/bread/YZaXkp5vaw==
> - **WorkBuddy 办公自动化单册套装（¥4.9）**：https://mbd.pub/o/bread/YZaXkp5vZQ==

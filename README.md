# Claude Code & WorkBuddy 2026 中文实战避坑指南（附 CLAUDE.md / MCP / 办公 Skill 试读模板）

| 版本对比 | 本仓开源入门版（`git clone` 试读） | 完整生产级套装（微信/支付宝 24h 自动秒发 ZIP） |
| :--- | :--- | :--- |
| **包含内容** | 2 份单文件基础 `CLAUDE.md` 骨架 + 1 个基础 Skill + 4 条常见报错速查 | **双 8 页杂志级全彩排障 PDF + 全套 9 个工程/办公生产级模板**（Monorepo `CLAUDE.md`、严苛 Code Review `review.md`、零报错 `mcp.json`、Excel 多表清洗/合同审校/周报/归档等 5 套完整办公 Skill + 20 条万能指令） |
| **一键获取** | 直接浏览下方 `examples/` 目录 | 🔥 **[双册全家桶 ¥7.9（省 ¥1.9）](https://mbd.pub/o/bread/YZaXk5ZvbQ==)** ｜ 📘 **[Claude Code 完整版 ¥4.9](https://mbd.pub/o/bread/YZaXkp5vaw==)** ｜ 📗 **[WorkBuddy 完整版 ¥4.9](https://mbd.pub/o/bread/YZaXkp5vZQ==)** ｜ 📊 **[Shopify 243款样表+脚本 ¥9.9](https://mbd.pub/o/bread/YZaXkp9ybQ==)** ｜ 📱 **[App Store 差评导Excel包 ¥9.9](https://mbd.pub/o/bread/YZaXk51vZg==)** |

> **在线图文内页实拍试读**：https://little7-qaq.github.io/claude-code-workbuddy-2026-guide/ · **最新实测表**：[1 个 $20 Claude Pro 顶 4 个用：20 项 Token 暴烧根因对照表](https://little7-qaq.github.io/claude-code-workbuddy-2026-guide/samples/claude-pro-token-burn-diagnostic.html) · [跨境 Shopify 美区 $20–$40 手机壳 250 款 Shop 冷启动真表](https://little7-qaq.github.io/shopify-store-intelligence-scraper/samples/us-phonecase-velvetcaviar-250-sku-teardown.html)

本仓库提炼自一线工程与自动化办公实测，专门解决 **Claude Code 烧 Token 太快、上下文越聊越乱、MCP 配置路径报错**，以及 **WorkBuddy 新手不知如何自动化清洗 Excel 多表、整理杂乱文件夹与提炼高管周报** 的核心痛点。

## 本仓库免费开源模板与 Skill 目录（复制即用）

- [`examples/CLAUDE.starter.md`](./examples/CLAUDE.starter.md) — 通用单仓库 `CLAUDE.md` 记忆骨架（中文）
- [`examples/CLAUDE.fullstack-nextjs.md`](./examples/CLAUDE.fullstack-nextjs.md) — Next.js 15 + TypeScript + Prisma 全栈最小 Diff 规范模板
- [`examples/mcp.starter.json`](./examples/mcp.starter.json) — 防 `spawn npx ENOENT` 跨平台只读 MCP 配置参考
- [`skills/claude-token-guard/SKILL.md`](./skills/claude-token-guard/SKILL.md) — 可直接装入 `.claude/skills/` 的省 Token 与单文件测试护栏 Skill
- [`examples/workbuddy-weekly-report.starter.md`](./examples/workbuddy-weekly-report.starter.md) — WorkBuddy 高管双版本周报自动提炼 Skill
- [`TROUBLESHOOTING.md`](./TROUBLESHOOTING.md) — Claude Code & MCP 2026 高频报错排障速查表

---

## 一、Claude Code 2026 核心避坑干货（前 2 章公开试读）

![Claude Code 2026 全彩手册](./docs/assets/claudecode-hero.jpg)

### 避坑 1：为什么你的 Claude Code 一上午就把额度烧空了？
90% 的新手在项目根目录没放精简的 `CLAUDE.md`，导致每次新开会话 Agent 都要盲扫整个仓库、`node_modules` 构建产物甚至几万行日志。
- **黄金 150 行法则**：根目录 `CLAUDE.md` 严格控制在 **120~150 行以内**，只写 4 件事：① 核心目录映射 ② 单文件测试命令（如 `npx vitest run path/to/test`） ③ 代码风格与最小 Diff 禁令 ④ 禁止读取的大型产物目录。
- **及时切会话（`/clear` 优于死扛 `/compact`）**：当同一个会话连续完成 1 个独立 Feature 或上下文超过 60% 时，先把阶段结论落盘到任务文档，直接 `/clear` 新开干净上下文——准确度更高且单轮 Token 消耗立降 50%+。

### 避坑 2：MCP Server 配置最常见的 3 个启动失败死穴
1. **Node / npx 多版本路径丢失**：GUI 客户端或子进程常找不到 NVM 下的 `npx`，报 `spawn npx ENOENT`。排障最快解法是用 `which node` 查出绝对路径写入配置，或在环境变量显式声明 `PATH`。
2. **一次挂载超过 5 个重型 MCP**：每个 MCP Server 的 Tool Schema 都会常驻占用系统提示词上下文！日常编码只保留最核心的 2~3 个（如文档检索 + 数据库只读），按需启停。
3. **缺少只读护栏**：连接数据库或线上 API 的 MCP 务必默认使用只读账号/只读模式，防止 Agent 误执行写操作。

- 免费入门骨架试读：[examples/CLAUDE.starter.md](./examples/CLAUDE.starter.md)
- **完整 8 页杂志级全彩 PDF + 4 套生产级模板（通用项目 `CLAUDE.md` + 严苛代码审校 `review.md` + 标准 `mcp.json` + 省 Token 防爆速查卡）**：👉 **[点击前往面包多 ¥4.9 自动发货](https://mbd.pub/o/bread/YZaXkp5vaw==)**

---

## 二、WorkBuddy 2026 零基础办公自动化干货（前 2 章公开试读）

![WorkBuddy 2026 全彩手册](./docs/assets/workbuddy-hero.jpg)

### 实战 1：不写一行 VBA / Python，30 秒清洗合并 10 张脏数据 Excel 表
把多个部门交上来的格式不一 Excel 放进同一个工作目录后，不要笼统说“帮我合并表格”，直接按 **「输入源 + 字段映射 + 异常值处理 + 输出格式」四步指令法** 下达：
1. **指定表头对齐规则**（如把“客户名/甲方名称/公司”统一映射为 `客户名称`）；
2. **声明去重主键与空白填充规则**（如按手机号/订单号保留最新一条，金额为空填 `0`）；
3. **要求输出 UTF-8 BOM CSV 或标准 `.xlsx` + 一页异常数据核对清单**，确保直接双击打开绝不乱码。

### 实战 2：把重复办公动作固化成可复用 `SKILL.md`
每周都要写的周报、每月都要审的合同条款、每天下载堆满桌面的零散文件——全部可以写成不到 30 行的结构化 `SKILL.md`，以后拖进文件夹一句话触发。

- 免费入门 Skill 试读：[examples/workbuddy-weekly-report.starter.md](./examples/workbuddy-weekly-report.starter.md)
- **完整 8 页全彩零基础图文 PDF + 5 套高频办公 Skill 源文件（周报提炼 / Excel 清洗汇总 / 合同审校 / 文件夹整理 / 会议纪要转行动表）+ 20 条万能指令**：👉 **[点击前往面包多 ¥4.9 自动发货](https://mbd.pub/o/bread/YZaXkp5vZQ==)**

---

## 三、GeoFix Labs 完整工具与实战包一览（24h 自动发货）

| 编号 | 适用人群 | 名称与核心交付物 | 价格 / 直达链接 |
| :---: | :--- | :--- | :---: |
| **#1** | AI 程序员 / Cursor & Claude 用户 | **Claude Code 2026 实战避坑与效率翻倍全彩手册**（8 页高清 PDF + 4 套 `CLAUDE.md`/Skill/MCP 模板） | **[¥4.9 自动发货](https://mbd.pub/o/bread/YZaXkp5vaw==)** |
| **#2** | 职场办公 / 运营 / 财务 / 行政 | **WorkBuddy 2026 零基础从入门到精通全彩手册**（8 页高清 PDF + 5 套办公 Skill + 20 条万能指令） | **[¥4.9 自动发货](https://mbd.pub/o/bread/YZaXkp5vZQ==)** |
| **#3** | 跨境电商 / Shopify 选品运营 | **跨境 Shopify 竞品全店 SKU 定价与折扣清洗实战包**（243 款真样表 CSV + 本地一键导出脚本） | **[¥9.9 自动发货](https://mbd.pub/o/bread/YZaXkp9ybQ==)** |
| **#4** | 产品经理 / 出海 App / ASO 运营 | **苹果 App Store 竞品差评批量导出 Excel 与版本痛点清洗包**（3 套真样表 + 150 国一键抓取脚本） | **[¥9.9 自动发货](https://mbd.pub/o/bread/YZaXk51vZg==)** |
| **#5** | 出海品牌 / 独立站 SEO 负责人 | **GeoFix Studio v1.0 独立站 AI 收录（`/llms.txt`）与欧盟无障碍自检修复工具箱** | **[¥39.9 自动发货](https://mbd.pub/o/bread/YZaWm5hpaA==)** |

## License
MIT（本仓库公开试读模板可自由用于个人与商业项目开发）

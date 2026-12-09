<!--
  [开源入门骨架 vs 完整生产级套装（微信/支付宝 24h 自动秒发 ZIP）]
  本文件为单项目基础入门版。如需企业级多模块 Monorepo CLAUDE.md + 严苛代码审校 review.md + 零报错 mcp.json + 8 页全彩排障 PDF：
  - Claude Code 单册完整套装 (¥4.9): https://mbd.pub/o/bread/YZaXkp5vaw==
  - Claude Code + WorkBuddy 双册 9 套模板全家桶 (¥7.9 省 ¥1.9): https://mbd.pub/o/bread/YZaXk5ZvbQ==
  - 跨境 Shopify 竞品 243 款 SKU 真样表 + 一键导 Excel 脚本包 (¥9.9): https://mbd.pub/o/bread/YZaXkp9ybQ==
-->
# 项目开发规范与记忆骨架（CLAUDE.md 免费入门试读版）

> 使用方法：将本文件重命名为 `CLAUDE.md` 放到你的项目根目录，Claude Code 启动时会自动读取，减少 50% 以上的重复背景解释与无效扫盘消耗。

## 1. 项目概览
- **技术栈**：`[填写：如 Next.js 15 / TypeScript / Tailwind CSS / PostgreSQL]`
- **目录结构**：
  - `src/app`：页面与 API 路由
  - `src/components`：公共 UI 组件
  - `src/lib`：核心业务逻辑与工具库

## 2. 标准开发与验证命令
- 本地启动：`npm run dev`
- 类型检查：`npm run typecheck`
- 单元测试：`npm test`（支持按单文件运行：`npx vitest run <path>`）

## 3. 执行与安全护栏
1. **先规划后动手**：改动超过 2 个文件前，先列出拟修改文件清单与影响点，确认后再写代码。
2. **最小化 Diff 原则**：只修改与当前任务直接相关的代码，严禁顺手格式化或重构无关历史文件。
3. **改完必跑测试**：每次修改完成后必须先跑单文件测试与 `typecheck`，全绿再汇报。
4. **敏感信息红线**：严禁读取或提交 `.env` 生产密钥、数据库密码与第三方 Token。

---

### 获取完整生产级 4 件套工程模板 + 8 页全彩精排避坑 PDF（¥4.9 自动发货）
本文件为基础入门骨架。完整实战包额外包含：
1. **《Claude Code 2026 实战避坑与效率翻倍全彩手册》（8 页杂志级高清无水印 PDF）**
2. **企业级多模块 `CLAUDE.md` 记忆架构模板**（含前后端分离与 Monorepo 写法）
3. **高严苛代码审校自定义指令 `review.md`**（上线前一键排雷）
4. **开箱即用 `mcp.json` 标准配置参考**（避免路径报错与权限死循环）
5. **省 Token 与上下文防爆速查清单**

👉 **立即获取完整版（¥4.9 · 24h 自动发货）**：https://mbd.pub/o/bread/YZaXkp5vaw==

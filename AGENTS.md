# Page Assist — 代理指南

## 命令

| 命令 | 用途 |
|------|------|
| `bun install` | 安装依赖。`pnpm install` 也可用（CI 使用）。 |
| `bun dev` | Chrome 开发服务器 |
| `bun dev:firefox` | Firefox 开发服务器 |
| `bun dev:edge` | Edge 开发服务器 |
| `bun run build` | 依次构建全部 3 个浏览器（Chrome→Firefox→Edge） |
| `bun run build:chrome/firefox/edge` | 单个浏览器构建 |
| `bun run compile` | 仅类型检查（`tsc --noEmit`） |
| `bun run zip` / `bun run zip:firefox` | 打包用于商店发布 |
| `bun run docs:dev` / `bun run docs:build` | VitePress 文档 |

**postinstall** 执行 `wxt prepare`（生成 `src/.wxt/`），必须在 `compile` 之前运行。**无 lint、无测试命令。**

**CI**（`.github/workflows/release.yml`）：使用 pnpm，通过 `v*` 标签或手动触发。执行 `pnpm install --frozen-lockfile`、`pnpm build`、`pnpm zip` + `pnpm zip:firefox`。

## 工具链与约定

- **WXT v0.19.6** — 浏览器扩展框架（基于 Vite）。配置在 `wxt.config.ts`。
- **React 18 + TypeScript 5.3 + Tailwind CSS（JIT，`class` 暗色模式）+ Ant Design**。
- 格式：**无分号、双引号、无尾随逗号**（Prettier + `@plasmohq/prettier-plugin-sort-imports`）。插件强制导入顺序：`@plasmohq/` → `~`（WXT 根目录）→ `./` 或 `../`。`importOrderSeparation: true`、`importOrderSortSpecifiers: true`。
- 路径别名：`@/` → `src/`，`~/` → WXT 根目录（同 `src/`）。
- `tsconfig.json` 继承 `./.wxt/tsconfig.json`，且 `strict: false`。
- `rollupOptions.external: ["langchain", "@langchain/community"]` — 不打包。
- `resolutions` 锁定 `@langchain/core` 为 `^1.1.31`。
- package.json 的 `version`（1.0.9）与 manifest 的 `version`（1.5.67）不同 — 发布时需保持同步。
- 键盘快捷键：`Ctrl+Shift+L`（Web UI）、`Ctrl+Shift+Y`（侧边栏）。

## 架构

### 双浏览器入口

`entrypointsDir` 根据 `TARGET=firefox` 切换 `src/entries/`（Chrome MV3）和 `src/entries-firefox/`（Firefox MV2）。

Firefox 关键差异：使用 `sidebarAction.open()` 而非 `sidePanel`，无 `host_permissions`，MV2 需要 `webRequest`/`webRequestBlocking`，manifest 包含 `browser_specific_settings.gecko.id`。

### 入口点

| 路径 | 作用 |
|------|------|
| `entries/background.ts` | 运行时消息、右键菜单、命令、MCP OAuth、模型拉取 |
| `entries/options/` | 全页 Web UI（`/options.html`），MemoryRouter，挂载时运行数据库迁移 |
| `entries/sidepanel/` | 侧边栏 UI |
| `entries/*.content.ts` | YouTube 摘要、HuggingFace/Ollama 拉取 UI |

### 源码布局（src/）

| 目录 | 用途 |
|------|------|
| `services/` | 业务逻辑 — ollama、搜索、TTS、OCR、设置 |
| `models/` | AI 模型集成 — ChatOllama、CustomChatOpenAI、ChatChromeAi 等 |
| `store/` | Zustand 状态管理（4 个文件：index、model、option、webui） |
| `db/` | 双层存储：Chrome storage（`db/index.ts`）+ Dexie 的 IndexedDB（`db/dexie/`）。迁移在 options 挂载时执行 |
| `routes/` | React Router 路由定义（区分 chrome/firefox、options/sidepanel） |
| `libs/` | MCP 客户端（`mcp/`）、向量存储、PDF 解析、导入/导出、OCR |
| `chain/` | LangChain 链 — `chat-with-website.ts`、`chat-with-x.ts` |
| `parser/` | 站点特定解析器 — amazon、twitter、wiki、google-docs/sheets、reader |
| `loader/` | 文档加载器 — csv、docx、html、pdf、txt |
| `components/` | React 组件 — Common、Option、Sidepanel、Layouts、MCP |
| `web/` | 搜索引擎集成 |
| `utils/` | 共享工具函数 — 模型工具、TTS、Markdown、文本分割、OCR |
| `types/` | 共享类型定义（`index.ts`、`message.ts`） |
| `i18n/` | 应用级 i18next 翻译（19 种语言，`.ts` 文件） |
| `public/_locales/` | WXT/manifest 级别国际化 — Chrome Web Store 列表 |

### 状态管理与路由
- Zustand + TanStack React Query。
- `MemoryRouter`（浏览器扩展限制 — 无 URL 导航）。
- DB 迁移（`src/db/dexie/migration.ts`）在 options 页面挂载时执行。

## MCP（模型上下文协议）

服务端：`src/libs/mcp/client.ts` + `http-client.ts`（远程服务器）。工具：`src/libs/mcp/tools/`（memory、web-fetch、web-search）。OAuth：`oauth-flow.ts` / `oauth.ts`。

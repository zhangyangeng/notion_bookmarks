# Wrysmile Nav

基于 Notion 的个人网址收藏与分享站：用 Notion 当内容后台，公开只展示已发布的条目，支持分类浏览、搜索、合集分享页与链接详情。

[在线访问](https://nav.wrysmile.cn) · [更新日志](https://github.com/zhangyangeng/notion_bookmarks/releases)

![Wrysmile Nav 预览：桌面端亮色与暗色、移动端](./docs/assets/readme/overview.webp)

## 特性

- **Notion 当后台**：链接、分类、合集、站点配置都存在 Notion 数据库里，不需要另建数据库；页面只展示「可见性」为公开的条目
- **分类浏览**：桌面折叠侧栏、平板侧栏、移动端底部抽屉；分类支持图标、排序与开关，只渲染有内容的分类
- **锚点深链**：分类导航与地址栏同步（`#分类短名`、`#分类短名/子分类短名`），短名取自分类库的 `Slug` 字段，复制链接即可定位
- **搜索**：`Cmd/Ctrl + K` 唤起命令面板，纯前端检索名称、描述、标签与分类；`?q=` 与地址栏同步，搜索结果可直接分享
- **合集分享页**：`/c/<slug>` 展示指定合集的条目与说明，适合在微信里直接发给朋友
- **链接详情弹层**：卡片单击仍直接打开官网，右下角入口打开详情；补充内容取自链接的 Notion 页面正文，点开时才按需拉取
- **分享卡片**：站点级 OG 图 + 合集封面覆盖，微信 / QQ / 飞书等平台分享时展示卡片
- **明暗主题**：跟随系统，或手动切换浅色 / 深色
- **降级提示**：Notion 数据拉取失败时显示提示，而不是白屏或伪装成空内容

## 技术栈

Next.js 15（App Router）· React 19 · TypeScript · Tailwind CSS 3 · @notionhq/client · pnpm · Vercel

## 快速开始

环境要求：Node.js 20+、pnpm 10。

```bash
pnpm install
cp .env.example .env   # 填入 Notion 配置
pnpm dev
```

Notion 侧的数据结构（链接库、分类配置、合集库、网站配置的字段与关系）见
[产品定位与架构设计](./docs/architecture/01-产品定位与架构设计.md)。

## 环境变量

完整清单与注释见 [`.env.example`](./.env.example)。

| 变量 | 必填 | 说明 |
| :--- | :--- | :--- |
| `NOTION_TOKEN` | 是 | Notion 集成令牌；需把链接、分类、合集、网站配置对应的库/页面连接到该集成 |
| `NOTION_LINKS_DB_ID` | 是 | 链接库 ID |
| `NOTION_CATEGORIES_DB_ID` | 是 | 分类配置库 ID |
| `NOTION_COLLECTIONS_DB_ID` | 是 | 合集库 ID（`/c/<slug>` 的数据源） |
| `NOTION_WEBSITE_CONFIG_ID` | 是 | 网站配置页面 ID（站点标题、社交链接、作者等） |
| `NEXT_PUBLIC_SITE_URL` | 推荐 | 站点公开地址（如 `https://nav.wrysmile.cn`），用于生成 `og:url` 与分享绝对链接；未配置时退回 Vercel 部署域名 |
| `NEXT_PUBLIC_CLARITY_ID` | 否 | 微软 Clarity 站点 ID，只从环境变量读取 |
| `GA_ID` | 否 | Google Analytics 测量 ID，只从环境变量读取 |
| `DEPLOY_URL` | 否 | Vercel Deploy Hook 地址，供外部触发部署；站点代码不读取 |

## 部署

1. 将仓库导入 Vercel，在项目设置里填入上表环境变量。
2. `NEXT_PUBLIC_SITE_URL` 填正式域名，避免分享卡片写入部署域名。
3. 页面使用 ISR：`revalidate = 600`（10 分钟）。Notion 改完后最多 10 分钟生效，或者在 Vercel 重新部署立即刷新。

## 常用命令

| 命令 | 说明 |
| :--- | :--- |
| `pnpm dev` | 本地开发 |
| `pnpm build` / `pnpm start` | 生产构建 / 启动 |
| `pnpm lint` | ESLint 检查 |
| `pnpm test` | 单元测试（`node --test`） |
| `pnpm format` / `pnpm format:check` | Prettier 格式化 / 检查 |

## 更新日志

推送 `v*` 标签时，[Release 工作流](./.github/workflows/release.yml) 会按提交信息（Conventional Commits）经 git-cliff 生成说明并发布到 [GitHub Releases](https://github.com/zhangyangeng/notion_bookmarks/releases)，规则见 [`cliff.toml`](./cliff.toml)。

## 文档

- [产品定位与架构设计](./docs/architecture/01-产品定位与架构设计.md)：定位、数据模型约定、分享卡片机制
- [改造路线](./docs/architecture/02-改造路线.md)：减法/加法清单、改造顺序
- [界面设计](./docs/architecture/03-界面设计.md)：设计令牌、玻璃体系、布局与组件约定
- [分类图标方案](./docs/architecture/04-分类图标方案.md)
- [docs/references/](./docs/references/)：内容溯源审计、原帖迁移记录等事实记录
- [.agents/AGENTS.md](./.agents/AGENTS.md)：参与开发前先读的规范入口

## 来源与致谢

项目最初 fork 自 [moyuguy/notion_bookmarks](https://github.com/moyuguy/notion_bookmarks)，2026 年 9 月起独立维护并重构：收敛为单一设计语言、移除小组件，新增搜索、合集分享页、链接详情弹层与分享卡片等。原项目的教程与演示站不代表本站现状。

## License

[MIT](./LICENSE)

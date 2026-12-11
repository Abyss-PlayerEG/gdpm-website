<div align="center">

[![English](https://img.shields.io/badge/English-gray?style=for-the-badge)](README.md) [![简体中文](https://img.shields.io/badge/简体中文-blue?style=for-the-badge)](README_CN.md)

</div>

---

# GDPM 网站

> [GDPM](https://github.com/Abyss-PlayerEG/godot-gdpm) 官方网站 — Godot 依赖包管理器。

---

## 功能特性

- **全屏滚动** — GSAP 动画 + Lenis 平滑滚动
- **多版本文档浏览** — 侧边目录（滑动高亮指示条）、版本切换、上/下页翻页、移动端抽屉
- **GitHub 集成** — 版本列表、下载，Release 说明以 Markdown 渲染
- **一键复制** — 安装命令与文档代码块带复制按钮
- **API 代理** — Cloudflare Functions 边缘缓存 GitHub 与文档流量
- **国际化** — 中英文全覆盖，文档语言与 URL 双向联动
- **暗色主题** — Godot 蓝 (#478CBF) 强调色
- **响应式 + 404** — 移动端优先布局，自带自定义 404 页

## 技术栈

- **Vue 3** + **TypeScript** + **Vite**
- **vue-router** / **vue-i18n** — 路由与国际化
- **GSAP** + **Lenis** — 动画与平滑滚动
- **marked** — Markdown 渲染（文档页与 Release 说明共用）
- **Tailwind CSS** — 样式
- **Cloudflare Pages** — 托管 & Functions

## 路由

| 路由 | 页面 |
|------|------|
| `/` | 首页 |
| `/version/list` | 版本列表 |
| `/version/:version` | 版本详情与下载 |
| `/docs/:version?/:lang?/:page?` | 文档 |
| `*` | 自定义 404 |

## 开发

```bash
pnpm install          # 安装依赖

pnpm dev              # Vite 开发服务器（本地代理与 Functions 行为一致）
pnpm dev:wrangler     # 本地运行 Cloudflare Pages + Functions

pnpm lint             # ESLint
pnpm typecheck        # vue-tsc 类型检查
pnpm build            # 类型检查 + 生产构建
pnpm run deploy       # 构建 + wrangler pages deploy
```

本地开发注意事项：

- 文档代理通过 Node 访问网络；文档页拉取为空时，用
  `NODE_USE_ENV_PROXY=1 pnpm dev` 启动。
- 把 GitHub token 放进 `.dev.vars`（复制 `.dev.vars.example`），
  避免 `Latest` 徽标被匿名限流（403）。该文件已 gitignore。

## 文档内容

文档页**不存放在本仓库**。Markdown 位于
[godot-gdpm 仓库](https://github.com/Abyss-PlayerEG/godot-gdpm/tree/main/docs)
（`docs/<tag>/<lang>/*.md` + `docs.json` 清单），经同源 `/api/docs` 代理
到达浏览器：优先 `raw.githubusercontent.com`（`main` 分支为事实源），
jsDelivr CDN 仅作可用性兜底。要修改文档内容请向 gdpm 仓库提 PR，
本站只负责渲染。

## API 代理

两个代理均为 Cloudflare Functions，Vite 开发服务器有同构镜像：

| 路径 | 上游 | 缓存 |
|------|------|------|
| `/api/releases` | GitHub Releases API | 浏览器 1 小时 / 边缘 2 小时 |
| `/api/docs` | raw.githubusercontent → jsDelivr CDN 兜底 | 浏览器 5 分钟 / 边缘 30 分钟 |

优势：

- 更高的速率限制（5000 次/小时 vs 60 次/小时）
- Token 安全存放于环境变量，绝不下发到浏览器
- 同源请求 — 无 CORS，客户端不直连 GitHub/jsDelivr
- 边缘缓存减少上游流量

## 环境变量

| 变量 | 说明 | 配置位置 |
|------|------|----------|
| `GITHUB_TOKEN` | GitHub API 令牌（Release 列表与 `Latest` 徽标） | Cloudflare Dashboard；本地 `.dev.vars` |

## 项目结构

```
├── functions/api/
│   ├── releases.ts       # GitHub releases 代理
│   └── docs.ts           # 文档代理（raw → CDN 兜底）
├── src/
│   ├── components/       # Vue 组件（含 docs/ 侧边栏与 MarkdownView）
│   ├── composables/      # 组合式函数（文档、Release、滚动、弹窗…）
│   ├── router/           # Vue Router 配置（含仅开发态路由）
│   ├── utils/            # Markdown 管线与文档拉取
│   ├── views/            # Home · Download · Versions · Docs · NotFound
│   └── i18n.ts           # 中英文文案
├── vite.config.ts        # Vite 配置（本地代理镜像 Functions）
└── wrangler.toml         # Cloudflare Pages 配置
```

## 许可证

GPL-3.0 许可证 — 详见 [LICENSE](LICENSE)。

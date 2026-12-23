# WebNav Hub（Mintlify 版）

由 [bbylw/p](https://github.com/bbylw/p) 的 `index.html` 迁移而来的网址导航站：**界面与交互保持原样**，由 Mintlify 承载、校验与发布。

- 6 个分类、198 个链接：Ai搜索、托管社交、实用工具、科技资讯、云存储、电子邮箱
- 原版外观：深色 + 橙色主题、吸顶分类导航、卡片网格、FontAwesome 图标、底部三个信息弹窗
- 滚动自动高亮当前分类，支持 `#ai-search` 这类锚点深链，适配手机 / 平板 / 桌面

## 目录结构

| 文件 | 作用 |
| --- | --- |
| `docs.json` | Mintlify 站点配置（名称、配色、强制深色、单页导航） |
| `index.mdx` | 入口页，只负责引入 `<WebNav />` |
| `snippets/webnav.jsx` | 页面 HTML 与全部链接数据（原文照搬，通过 `dangerouslySetInnerHTML` 原样渲染） |
| `style.css` | 原页面 CSS（作用域限定在 `#webnav-app`）+ 隐藏 Mintlify 文档外壳的布局适配 |
| `script.js` | 原页面行为脚本（滚动高亮、平滑滚动、弹窗兼容等），已适配 Mintlify 的客户端路由 |
| `favicon.svg` | 站点图标 |

## 本地预览

```bash
npm i -g mint   # 已全局安装可跳过
mint dev        # http://localhost:3000
```

## 校验

```bash
mint validate
mint broken-links
```

## 修改内容

- **增删链接 / 改分类**：编辑 `snippets/webnav.jsx` 里的 HTML（每张卡片是一个 `li.link-card`，图标用 Font Awesome 类名）。
- **调整配色 / 尺寸**：编辑 `style.css` 顶部的自定义属性（`--wn-primary`、`--wn-bg`、`--wn-card-bg`、`--wn-text`）。
- 其余 Mintlify 文档外壳（顶栏、侧边栏、页脚等）已在 `style.css` 的 “Mintlify integration” 段落中隐藏。

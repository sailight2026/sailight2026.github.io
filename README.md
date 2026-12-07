# 洗洗 · 一个安静的地方

一个简约风格的个人博客。纯静态 HTML / CSS / 原生 JavaScript，零依赖、零构建，直接由 GitHub Pages 托管。

## 特点

- **极简排版** — 单列文本流、克制的字距与留白，读起来像翻一本薄册子
- **深浅双色** — 跟随系统偏好，手动切换后记住选择
- **阅读进度条** — 文章页顶部一条细线，随滚动增长
- **入场淡入** — 列表条目依次浮现，尊重 `prefers-reduced-motion`
- **响应式** — 手机、平板、桌面均适配
- **无依赖** — 没有框架、没有 CDN、没有构建步骤，秒开

## 目录结构

```
.
├── index.html              # 首页 / 文章列表
├── about.html              # 关于
├── 404.html                # 自定义错误页
├── posts/                  # 文章
│   ├── rainy-market.html
│   ├── ten-thousand-steps.html
│   ├── empty-half-room.html
│   └── three-of-us.html
├── assets/
│   ├── style.css           # 全部样式
│   └── app.js              # 主题切换 / 进度条 / 淡入
├── robots.txt
└── .nojekyll               # 跳过 Jekyll 处理，加快部署
```

## 如何新增一篇文章

1. 复制 `posts/rainy-market.html`，改文件名（建议英文短横线命名）
2. 修改 `<title>`、`.article-title`、`.article-meta` 里的日期与分类、`.article-body` 正文
3. 在 `index.html` 的 `<ul class="post-list">` 里复制一个 `<li class="post-item reveal">`，改日期、标题、摘要和链接
4. 提交推送即可，GitHub Pages 会自动重新发布

## 本地预览

直接双击 `index.html` 即可；或起一个静态服务：

```bash
python -m http.server 4321
# 打开 http://localhost:4321
```

## 自定义

- 站点名 / 署名：全局搜索 `洗洗` 替换
- 主色调：改 `assets/style.css` 顶部的 `--accent`（浅色）/ `[data-theme="dark"]` 里的 `--accent`
- 正文宽度：改 `--maxw`（默认 660px）

## 部署

本站通过 GitHub Pages 发布。仓库 Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`，目录 `/ (root)`。

## License

内容（文章）版权归作者所有；代码部分可自由取用。

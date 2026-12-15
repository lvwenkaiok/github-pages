# 小页集

用于发布和分享日常制作的单页 HTML。网站根目录的 `index.html` 是导航首页，独立页面放在 `pages/` 中。

## 添加页面

1. 将单页 HTML 文件加入 `pages/`，例如 `pages/color-tool.html`。
2. 将“页面导航”区域的空状态替换为链接卡片，并更新页面数量。例如：

   ```html
   <a class="page-card" href="./pages/color-tool.html">
     <h3>颜色工具</h3>
     <p>快速查看和转换颜色。</p>
   </a>
   ```

   页面数量显示在 `index.html` 的 `.count` 元素中。
3. 将更改推送到 `main` 分支，GitHub Actions 会自动部署。

页面发布后可通过 `https://<用户名>.github.io/<仓库名>/pages/color-tool.html` 访问。若仓库名为 `<用户名>.github.io`，网址中不需要仓库名这一段。

## 启用 GitHub Pages

在 GitHub 仓库的 **Settings → Pages → Build and deployment** 中，将 **Source** 设为 **GitHub Actions**。首次推送到 `main` 后，可在 **Actions** 中查看部署状态及站点地址。

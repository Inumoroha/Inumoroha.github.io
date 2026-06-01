# 个人主页

一个 Claude 官网风格的静态个人主页，用于实习自我介绍。
纯 HTML + CSS + 一点点原生 JS，无需任何构建工具。

**特性**：深色 / 浅色模式切换（记忆选择）、滚动淡入动画、可放截图的项目卡片、移动端自适应。

## 本地预览

直接双击 `index.html` 用浏览器打开即可。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（建议命名为 `你的用户名.github.io`，这样可以用根域名访问）。
2. 把这个文件夹里的文件（`index.html`、`styles.css`）上传上去：

   ```bash
   git init
   git add .
   git commit -m "init: 个人主页"
   git branch -M main
   git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
   git push -u origin main
   ```

3. 打开仓库 **Settings → Pages**，Source 选择 `main` 分支、`/ (root)` 目录，保存。
4. 等一两分钟，访问 `https://你的用户名.github.io` 即可看到主页。

## 需要替换的占位内容

| 位置 | 替换成 |
| --- | --- |
| 标题 / 名字 "Claude" | 你的名字 |
| 关于我、技术栈、项目 | 你的真实信息 |
| 项目里的 `href="#"` | 你的 GitHub 仓库链接 |
| `mailto:you@example.com` | 你的邮箱 |
| `github.com/yourname` | 你的 GitHub 主页 |
| 简历 PDF 的 `href` | 你的简历链接 |
| `images/` 里的占位 | 你的项目截图（见 `images/README.txt`） |

所有文字都在 `index.html` 里，配色在 `styles.css` 顶部的 `:root` 变量中（深色模式配色在
`:root[data-theme="dark"]` 里），改起来很直观。

## 项目截图

把截图放到 `images/` 文件夹，命名为 `project1.png` ~ `project4.png` 即可自动显示；
没放图时卡片显示彩色渐变占位，不会裂图。每个卡片的渐变颜色在 `index.html` 里
`.project__media` 的 `style="--g1:...; --g2:..."` 处，可自行调整。

# SAND PLAY 沙画

在画布上按住鼠标或触摸屏幕倒沙，拖动可移动沙流。左下角铅笔按钮展开设置，可调节沙流宽度和速度，并切换色彩模式与五组调色板。顶部按钮可暂停或继续、清空画布、保存 PNG。

桌面端可用滚轮调整沙流宽度。按 K 暂停或继续，按 D 清空。在手动换色模式下按空格切换颜色。

## 本地预览

直接用浏览器打开 `index.html`，或在仓库根目录运行 `python3 -m http.server 8000` 后访问 `http://localhost:8000/`。网站的样式、图标和脚本均内嵌在 HTML 中，无需安装依赖或构建。

## 部署到 GitHub Pages

1. 在 GitHub 新建公开仓库，将解压后的文件上传到 `main` 分支根目录，包括隐藏文件 `.gitignore`。
2. 进入 **Settings → Pages**，在 **Source** 选择 **Deploy from a branch**。
3. 选择 **main** 和 **/ (root)**，点击 **Save**。
4. 发布完成后，从 Pages 设置页打开网站。项目仓库的默认地址为 `https://<用户名>.github.io/<仓库名>/`。

[GitHub Pages 官方部署说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

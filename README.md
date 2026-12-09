# GitHub Pages 部署说明

当前站点部署在用户站点域名 `https://nyhxiaoning.github.io/`。React Router 使用 history 路由，GitHub Pages 本身不支持将任意深层路径重写到 `index.html`。

仓库中的 `404.html` 会将未命中的路径转换为 hash 路由并重定向到站点根目录，因此直接打开或刷新 `/portfolio/showcase` 等路由时，应用仍能恢复对应页面。`.github/workflows/static.yml` 将入口、资源和回退页复制到 `_site` 后发布。

部署由推送到 `main` 分支触发。GitHub 仓库设置中应选择 **Settings → Pages → Build and deployment → GitHub Actions**。

如果改为部署到项目站点（例如 `https://用户名.github.io/仓库名/`），还需要同步调整 `404.html` 的根路径以及 `index.html` 中以 `/` 开头的资源地址；该配置针对当前用户站点根域名。
我的主页

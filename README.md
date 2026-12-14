# omel.site

个人主页源码，托管于 Cloudflare（回源 GitHub Pages）。

- 站点地址：https://omel.site
- 仓库地址：https://github.com/Nxxx-x/Nxxx-x.github.io

## 设计

暖白纸感底色、墨色与陶土色点缀的编辑风单页；拱形人像、编号作品列表、深色引言带。纯静态、零外部依赖（仅头像与 GitHub 公开接口），已做移动端适配与 `prefers-reduced-motion` 降级。

## 结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 单页主页（内联 CSS / JS） |
| `favicon.svg` | 站点图标（纸色底 + 墨线圆环） |
| `CNAME` | 自定义域名 `omel.site` |
| `.nojekyll` | 跳过 Jekyll 构建，加快发布 |

## 内容维护

- 作品列表打开页面时从 GitHub 公开接口实时拉取（新仓库、描述、语言、年份自动更新），接口不可用时回退到 `index.html` 内置的静态列表
- 文案、配色、版式直接改 `index.html`

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 更新

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布。

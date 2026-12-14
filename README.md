# omel.site

个人主页源码，托管于 GitHub Pages。

- 站点地址：https://omel.site
- 仓库地址：https://github.com/Nxxx-x/Nxxx-x.github.io

## 结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 单页主页（内联 CSS / JS，无外部依赖） |
| `favicon.svg` | 站点图标 |
| `CNAME` | GitHub Pages 自定义域名 `omel.site` |
| `.nojekyll` | 跳过 Jekyll 构建，加快发布 |

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 更新

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布。

# omel.site

只留下一行手写字的主页。

- 站点地址：https://omel.site
- 仓库地址：https://github.com/Nxxx-x/Nxxx-x.github.io

## 说明

- 整页只有暖白纸面、颗粒与暗角，以及一行倾斜的手写体：**你好，我是 Nxxx-x**
- 中文字体为 Long Cang、英文为 Caveat，均按所需字符裁剪成 2–3 KB 的 woff2 子集并 base64 内嵌，无任何外部请求，国内加载无字体依赖
- 打开页面时做一次从左到右的“书写”显现动画，`prefers-reduced-motion` 下自动关闭

## 结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 单页（内联 CSS 与字体） |
| `favicon.svg` | 纸底 + 手绘波浪线图标 |
| `CNAME` | 自定义域名 `omel.site` |
| `.nojekyll` | 跳过 Jekyll 构建 |

## 更新

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布。

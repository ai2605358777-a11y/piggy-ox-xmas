# 🐖 小猪 & 牛牛 · 圣诞树点灯夜

一个为手机竖屏打造的圣诞互动动画：极光雪夜、暖金圣诞树，小猪戴着圣诞帽挥手，牛牛抱着礼物站在树下。

## 怎么玩

- **点亮圣诞树**：点底部金色按钮、树顶星星或树身，彩灯会从树底一路亮到树顶，随后星星绽放、角色欢呼、烟花升空。
- **摸摸小猪 / 牛牛**：点左下小猪会哼唧、蹦跳并冒出爱心；点右下牛牛会哞哞叫、冒出小星星。
- **点空白处**：飘出爱心和小星星。
- **音乐按钮**：开启 Web Audio 合成的八音盒版《Jingle Bells》与角色音效。
- **雪花按钮**：一键切换小雪 / 大雪。

## 特点

- 单文件 `index.html`，CSS、SVG、Canvas、JS 全部内联，无图片和视频依赖。
- 纯手绘内联 SVG 场景 + Canvas 粒子（雪花、星空、流星、烟花、爱心、彩纸），无任何图片 / 视频素材。
- 适配 320×568 至 430×932 手机竖屏，也支持桌面居中预览；适配刘海安全区。
- 支持 `prefers-reduced-motion`，减少动态模式下自动收敛动画。
- 音乐与音效均在首次点击后创建，符合移动端自动播放限制。

## 本地预览

直接用浏览器打开 `index.html`，或：

```bash
npx serve .
```

## 源码结构

`index.html` 是最终的单文件成品。为了便于在网页端维护，源码按顺序拆在 `src/` 下，由 GitHub Actions 自动拼回根目录的 `index.html`：

- `src/01-head.html`：页面头部、样式与标题区
- `src/02-scene.html`：SVG 圣诞夜场景与底部按钮
- `src/03-app.html`：灯串生成、粒子、音乐盒与互动脚本

## 自动构建与部署

推送到 `main` 后，`.github/workflows/pages.yml` 会：

1. 按顺序拼接 `src/01-head.html`、`src/02-scene.html`、`src/03-app.html`，生成 `dist/index.html` 并同步回根目录 `index.html`；
2. 上传 `dist/` 作为 Pages 产物；
3. 尝试部署到 GitHub Pages。

如果仓库还未开启 Pages，请到 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**，然后重新运行该工作流。

## 技术栈

原生 HTML / CSS / JavaScript、SVG、Canvas 2D、Web Audio API，无第三方运行时依赖。

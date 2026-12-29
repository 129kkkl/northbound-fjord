# Northbound. / 北行

[在线体验](https://129kkkl.github.io/offline-interactive-works/北行_Northbound_峡湾航记.html) · [获取离线文件](https://github.com/129kkkl/offline-interactive-works/blob/main/北行_Northbound_峡湾航记.html)

在 GitHub 文件页选择 **Download raw file**，双击下载的 HTML 即可离线运行，无需安装 Node.js。

## 构建

1. 准备 Three.js r160 的 UMD 文件 `three.min.js`。
2. 在 [build.mjs](./build.mjs) 中，将 `destination` 改为本机的 HTML 输出路径，并把读取 `three.min.js` 的路径改为上一步的文件位置。
3. 在项目根目录运行 `node build.mjs`。脚本会将 Three.js、`scene.js` 和 `index.template.html` 打包，完成脚本语法与外部资源检查后生成单个 HTML 文件。

## 验收

`qa.mjs` 检查直接 `file://` 打开、转向、镜头、光照、划桨水痕、暂停、移动触控、近岸阻挡、声音启动、本地 HTTP 打开与控制台错误。`qa-gallery.mjs` 生成船侧、船首、聚落、瀑布及月光低机位截图。截图及 JSON 在 `qa/` 中。浏览器自动化使用本机 Chrome 与 Playwright 的软件 WebGL 后端；不同设备的实际帧率未作固定承诺。

## 资源

Three.js 版权属于 Three.js Authors，MIT 许可声明保留在成品的内嵌库中。木、岩、地面、布料贴图及声音由脚本程序生成；没有第三方图片、音频、字体或远程请求。

# 公众号像素风编辑器 · WeChat Pixel Editor

![React 19](https://img.shields.io/badge/React-19-61DAFB.svg)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6.svg)
![Gemini](https://img.shields.io/badge/AI-Gemini-purple)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-008C75)
[![Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

用 Markdown 写稿，在预览区切换排版主题，再把带样式的正文复制到微信公众号后台。常用的开场白、文末引导语和分隔线可以存成片段，下次写稿直接插入。基础排版不需要 AI 密钥。

[内置主题与配置](constants.ts) · [源码](App.tsx) · [反馈问题](https://github.com/Panda-995/wechat-editor/issues)

## 先排一篇试试

1. 新建文章，粘贴一段带二级标题、引用和列表的 Markdown。
2. 切换主题和手机预览，重点看标题间距、长链接和代码块。想调整局部样式，可以编辑自定义主题的 CSS。
3. 使用编辑器的复制功能，将结果粘贴到公众号后台正文区。发送手机预览，再确认图片已加载、样式没有被后台过滤。

复制的是排版结果，**不会自动发布文章**。如果复制失败，优先使用 `localhost` 或 HTTPS，并确认浏览器允许访问剪贴板。

## 启动方式

以下两种方式任选一种，都从仓库根目录开始：

```bash
git clone https://github.com/Panda-995/wechat-editor.git
cd wechat-editor
```

### Docker

```bash
docker build -t wechat-editor:local .
docker run -d --name wechat-editor -p 127.0.0.1:8080:80 wechat-editor:local
```

打开 [localhost:8080](http://localhost:8080)。[Nginx](nginx.conf) 在容器内监听 **80** 端口；要换访问端口，改映射里的 `8080`。

### 本地开发

建议使用 Node.js 22 LTS 和 npm。项目基于 React 19、TypeScript、Vite 6，使用 Prism.js 高亮代码。

```bash
npm install
npm run dev
```

默认访问 [localhost:3000](http://localhost:3000)，以终端输出为准。`npm run build` 生成静态文件，`npm run preview` 在本机预览构建结果。

## 换电脑前先备份

文章、自定义主题、片段和设置保存在浏览器本地。即使是同一台 NAS，用 IP、域名或不同端口打开，也可能看到不同的草稿列表。

切换访问地址或清理浏览器前，先导出 `用户数据备份.json`，再到新地址导入。备份包含文章、主题和片段，**不包含 AI 配置**。在新设备上确认内容完整后再清理旧数据。

## 可选：AI 辅助

在设置中选择 Gemini 或 OpenAI 兼容服务，填写密钥和模型。可以用来润色、生成摘要、调整排版或生成主题；绘图还需要服务商支持对应的图片模型。

调用 AI 时，所提交的内容会发送给所选服务。密钥保存在浏览器端，不要在公共设备上保存个人密钥，也不要把密钥写进公开镜像。

[历史版本说明](https://github.com/Panda-995/wechat-editor/blob/4c5e56038bf14269ea62b1a6c45da0a369af9621/README.md#更新日志)

## 许可证

[Apache License 2.0](LICENSE)

---

## Support | 支持

如果这个项目对你有帮助，欢迎赞赏支持！

<p align="center">
  <img src=".github/赞赏码.png" width="200" alt="赞赏码">
  <br>
  <sub>赞赏码</sub>
</p>

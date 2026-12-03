# Ferry 设计系统

做出来的，不是生成出来的。纸与墨为主，一点朱红：一套独立的通用网页视觉设计语言、设计 token 和 13 个纯 CSS 组件。

Ferry 适合希望多个页面具有一致视觉体系的项目；不需要采用 Interaction Lab，也不是 Lab 的主题或验收规范。

## 文件导航

| 文件 | 用途 |
| --- | --- |
| [DESIGN.md](./DESIGN.md) | 核心设计语言：内容、颜色、字体、中文排版、布局、组件及常规状态反馈 |
| [index.html](./index.html) | 组件与 token 展示页，可切换深浅主题 |
| [tokens.css](./tokens.css) | CSS 变量：颜色、间距、圆角、阴影、时长、曲线、层级和排版 |
| [components.css](./components.css) | 13 个组件样式，类名以 `fy-` 开头 |
| [tokens.json](./tokens.json) | token 源数据，对应已提供的 CSS 变量 |
| [INTERACTIONS.md](./INTERACTIONS.md) | 与 Interaction Lab 的可选搭配参考，单独选择使用 |
| [REVIEW.md](./REVIEW.md) | Ferry 原有的自查内容，按场景选用，不是 Interaction Lab 的规范 |
| [resources.md](./resources.md) | 参考的开源设计技能、出处与选型建议 |

## 使用组件

下载整个 `ferry/` 目录，可直接打开 `index.html` 预览，无需构建。样式引用了 Google Fonts；网络不可用时会使用配置的本地回退字体。

```html
<link rel="stylesheet" href="ferry/tokens.css">
<link rel="stylesheet" href="ferry/components.css">

<body class="fy-root">
  <button class="fy-btn">保存更改</button>
</body>
```

主题默认跟随系统，在 `<html>` 上设置 `data-theme="light"` 或 `data-theme="dark"` 可指定主题。

## 给 AI 用

将 `DESIGN.md` 作为项目的视觉设计参考，并提供 token / 组件样式。可按品牌、内容与产品需求调整。

如希望加入独特动效，可另外打开 [Interaction Lab](../interaction-lab.html) 复制对应提示词；[交互搭配参考](./INTERACTIONS.md) 只是组合灵感，不是固定限制。

## 许可证与鸣谢

原始实现代码与 token 文件：[MIT](../LICENSE)；Dumix 原创设计文档：[CC BY 4.0](../LICENSE-CONTENT.md)。第三方参考及外部字体仍遵循各自许可。

感谢引用时注明 Ferry / [Du Design Tools](https://github.com/Dumixlzx/Du-design-tools) — by Dumix。

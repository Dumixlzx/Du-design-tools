# Ferry

做出来的，不是生成出来的。

Ferry（渡）是一套通用的网页设计系统，给客户网页、作品页和小工具共用。它把十几个开源设计技能仓库里反复出现的原则——反模板感、反「AI 味」、细节打磨、可访问性——收成一套 token 和一份规则。没有品牌素材时直接用它；接手有品牌的项目时，保留这里的规则，把颜色和字体换成客户的。

> 第二版：token、规则和 13 个基础组件（纯 CSS，类名以 `fy-` 开头，见 `components.css`）。还没有 logo（名称用纯文字排版）。资源出处见 [资源索引](./resources.md)。本文件是独立的视觉与组件设计语言，可以按项目需求使用，不依赖 Interaction Lab。

## 怎么用

- **给 AI 用：** 把本文件作为项目根目录的 `DESIGN.md`（awesome-design-md 的做法），再告诉代码助手「按 DESIGN.md 做」。`DESIGN.md` 管外观，`AGENTS.md` 管构建。
- **给代码用：** 引用同目录的 `tokens.css` 和 `components.css`，组件里只写 `var(--signal)` 这类变量，不写任何字面颜色或 `font-family`。
- **换品牌：** 只改 `signal` / `signal-soft` / `on-signal` 和三个字体栈；其余规则不动。

## 先分清：营销页还是产品界面

两类页面共用 token，版式规则不同。开工前先定是哪一类。

| | 营销页（官网、落地页、活动页） | 产品界面（后台、工具、表单、数据页） |
|---|---|---|
| 目标 | 让人看懂并采取一个行动 | 让人高效完成反复做的事 |
| 节奏 | 一屏一件事，留白大，区块间 `space-24` | 信息密度优先，区块间 `space-8`–`space-12` |
| 首屏 | 标题 + 一句话 + 一到两个操作 | 直接是工作区，不要 hero |
| 动效 | 入场一次，悬停微动 | 几乎不动；只给状态变化反馈 |
| 重点 | 真照片、真产品截图 | 八种状态写齐、键盘可达、空 / 错 / 加载态、tabular-nums |

营销页的「一屏一节」「80 词」规则**不适用于**产品界面。

## 一、内容原则

页面先有内容，再有版式。

- **一屏一件事（营销页）。** 首屏只有：一个标题（≤7 个英文词 / ≤14 个汉字）、一句话（≤12 词 / ≤30 字）、一到两个操作。整屏文字约 80 词以内。
- **只用真东西。** 真截图、真照片、客户给的真数字和带署名的真引语。没有就留空位或去掉那一块——**绝不编造**指标、评价、合作 logo 墙或案例数。
- **展示，而不是描述。** 软件产品放它真实的界面在做真实的事；实体店铺放照片。
- **标题里要有名词，按钮是「动词 + 对象」：** 「预约看房」，不是「了解更多」。
- **不写 eyebrow**（标题上方那行全大写小字）。标签、表头、导航用正文字体小一号，句首大写，不加字距。
- **不用中点串起来的元信息**（「设计 · 开发 · 增长」），不把箭头粘在链接文字上，不放装饰性状态圆点。
- **图片下不加说明文字**；图片版权在页脚统一一行。
- **不在标题里给一个词单独上色**；不是每页结尾都放邮件订阅；表单没真发送就不显示「谢谢」。
- **界面文案：** 报错说清发生了什么、怎么办；空状态给下一步操作；确认按钮写具体动作（「删除 3 个文件」，不是「确定」）。

## 二、视觉基础

### 颜色

纸与墨为主，一点朱红。中性色占画面绝大部分，`signal` 是唯一的品牌色。

| 角色 | token | 规则 |
|---|---|---|
| 页面 | `paper` | 暖纸色，不用纯白 `#fff` |
| 浮起 | `paper-raised` | 只浮一层；卡片里不再套卡片 |
| 下沉 | `paper-sunk` | 代码、表头、整段色带 |
| 文字 | `ink` / `ink-muted` | 标题统一用 `ink`，一种颜色一种字重 |
| 品牌 | `signal` | 主按钮、当前态、链接、焦点；一屏一两处 |
| 状态 | `moss` / `ochre` / `danger` | 永远配图标或文字，不只靠颜色 |

- 所有文字在每个主题下对其背景 ≥4.5:1；控件边框（`line-strong`）和焦点环 ≥3:1。已逐对验证。
- 暗色主题不是反色：面用更深的暖灰，品牌色提亮降饱和。两套主题分别检查对比度。
- **禁止：** 紫到蓝的渐变、霓虹发光、任何颜色字面量写在 token 块以外。

### 字体

- **Newsreader**（衬线，显示用）+ **Hanken Grotesk**（无衬线，正文与界面）+ **JetBrains Mono**（代码）。中文回落到思源宋体 / 苹方 / 思源黑体。最多两个家族承担主要角色。
- 正文最小 16px，行高 1.75（中英混排统一按中文），行宽不超过 `measure`（68ch）。
- 标题 `text-wrap: balance`，正文 `text-wrap: pretty`；会变化的数字 `font-variant-numeric: tabular-nums`。
- macOS 上根元素加 `-webkit-font-smoothing: antialiased`。
- **禁止：** 在正体标题里插一个斜体词；标签全大写加字距；把 Inter 当默认字体不加思考地套用。

### 中文排版

依据 [中文文案排版指北](https://github.com/sparanoid/chinese-copywriting-guidelines)（15k★）与 W3C [中文排版需求](https://github.com/w3c/clreq)。

- **行高：** 中文正文 1.75（`body`），比英文松；标题 1.2–1.35。
- **中英文、中文与数字之间加空格：** 「用 Figma 画了 3 个版本」。数字与单位之间也加空格（「10 GB」），度数和百分比除外（「90%」）。全角标点前后不加空格。
- **标点：** 中文用全角标点，数字用半角；简体用直角引号「」；不重复使用标点（不写「！！！」）。
- **CSS：** 根元素加 `text-autospace: normal`（自动补中英间距，旧浏览器忽略，手打空格仍要保留）、`text-spacing-trim: trim-start`（压缩行首标点）、`line-break: strict`（行首不出现句号逗号）。
- **强调：** 中文不用斜体（浏览器会伪造倾斜，很难看），改用加粗或 `text-emphasis: filled dot`（着重号）。
- **字距：** 中文正文不加字距；只有 48px 以上的中文标题可收紧到 `-0.01em`。
- **字体加载：** 思源黑体 / 思源宋体走 Google Fonts，它会按字自动切片，只下载页面用到的字；不要自己托管整套几 MB 的中文字体。
- **专有名词大小写写对：** GitHub、iPhone、JavaScript，不写 github、Iphone。

### 间距与布局

- 4px 基数。区块之间用 `space-24`（桌面）/ `space-16`（移动），组内用 `space-2`–`space-6`。
- 容器 `container`（1200px）居中封顶：屏幕更宽时变大的是两侧留白。左右内容边缘相等。
- 整页不变量：一种主按钮样式、一种容器宽度、一种列间距、每层嵌套一种圆角；居中的标题组不多于左对齐的。
- 防溢出：`html, body { overflow-x: clip }`（不用 `hidden`，不用 `100vw`）；含图片的栅格轨道用 `minmax(0, 1fr)`；大标题加 `overflow-wrap: break-word; min-width: 0`。

### 圆角、阴影、边框

- **同心圆角：** 外层圆角 = 内层圆角 + 内边距。`radius-sm` 的按钮放在内边距 `space-1` 的容器里，容器用 `radius-md`（6 + 4 ≈ 10）。
- **阴影表达高度，边框表达结构。** 只为制造深度的边框换成 `shadow-1`；分隔线、选中态、焦点态保留边框。
- 图片加 1px 低透明描边：亮色 `oklch(0 0 0 / 0.1)`，暗色 `oklch(1 0 0 / 0.1)`，不用带色相的灰。

### 尺寸与密度

参照 [shadcn/ui](https://github.com/shadcn-ui/ui)（130k★）与 [Radix Themes](https://github.com/radix-ui/themes) 的控件尺寸：

| 场景 | 控件高度 | 表格行高 | 区块间距 |
|---|---|---|---|
| 营销页 | `control-lg` 44px | — | `space-24` |
| 产品界面默认 | `control-md` 40px | `row-default` 44px | `space-8`–`space-12` |
| 数据密集后台 | `control-sm` 32px | `row-compact` 36px | `space-6`–`space-8` |

同一屏只用一种密度。紧凑密度下点击区仍用伪元素扩到 40px。

### 图表

- 系列颜色按 `chart-1` → `chart-6` 顺序取，`chart-1` 留给最重要的那条。超过 6 个系列就合并成「其他」（`chart-6`）。
- 系列多于 4 个时，在线或柱旁直接标名称，不只靠图例；颜色之外再用线型或形状区分。
- 1px 发丝线做网格（`line`），不加阴影，不用 3D 和渐变；数字用 tabular-nums。

### 层级与断点

- 层级只用 `z-base` / `z-sticky` / `z-dropdown` / `z-overlay` / `z-toast`，不写 9999。
- 断点 `bp-sm` 640 / `bp-md` 768 / `bp-lg` 1024 / `bp-xl` 1440，移动优先（min-width）。

## 三、图标

- **指定图标库：[Lucide](https://github.com/lucide-icons/lucide)**（26k★，ISC 协议，可商用，2000+ 图标）。统一 24 网格，界面里 16 / 20px 显示，`stroke-width` 默认 1.5，与 600 字重文字相邻时用 2。缺图标时在 [Tabler Icons](https://github.com/tabler/tabler-icons) 找线宽一致的补，但同一页面不混用。
- 一个页面只用一套图标库，线性为默认，填充只表示「当前 / 选中」。
- 图标用 `currentColor`，状态靠 CSS 的颜色和透明度切换，不为每个状态做一张图。
- 描边粗细跟随旁边文字：400 字重配 1.5px，600 字重配 2px。
- 需要光学居中时手动微调（播放三角、带图标的按钮）。
- **禁止：** 用 emoji 当图标；手绘浏览器窗口或系统窗口框。

## 四、动效与交互

- 常规组件过渡优先使用 `transform` 和 `opacity`，避免 `transition: all`；特殊的内容尺寸变化可选择合适的测量与插值方式。
- 时长：悬停反馈 `duration-instant`，按下与小浮层 `duration-quick`，对话框 `duration-calm`；退出约为进入的 2/3。
- 曲线：默认 `ease-out`；对话框、抽屉、提示条进入用 `ease-out-strong`；已在屏上的元素移动用 `ease-in-out`；只有进度条和旋转用 `ease-linear`。**进入永远不用 ease-in**（开头慢，显得迟钝）。
- 按钮按下 `scale(0.96)`，不低于 0.95。可链接卡片悬停上移 2px；照片在框内放大 1.02。
- 交互状态用 CSS transition（可被打断）；关键帧只留给只播一次的入场。入场分段错开约 100ms，每页最多一处入场。
- 高频交互（打字、频繁悬停）不加自定义动画；动画从来不是唯一的反馈，必须同时有颜色、图标或文字变化。
- 每个可交互元素有 `:focus-visible`（2px `focus` 环，立即出现）。每个控件写齐八种状态：默认、悬停、按下、焦点、禁用、加载、错误、成功。
- 每个动画都有 `prefers-reduced-motion: reduce` 的降级；关掉脚本内容仍可见。
- 点击区不小于 `hit-target`（44px，桌面密集界面 40px），用伪元素扩展，两个点击区不重叠。
- 这部分只描述 Ferry 组件的日常反馈。需要更丰富的专用交互时，可另选 [交互搭配参考](./INTERACTIONS.md)，不改变 Interaction Lab 的创作原则。

## 五、可访问性底线

- 对比度见「颜色」；颜色不是唯一信息来源。
- 结构用语义标签（`nav`、`main`、`button`），图片有 alt。
- 宁可换行不截断；必须截断时用省略号并提供完整内容。
- 在 390、768、1024、1440 四个宽度下检查，没有横向滚动，没有空白的视觉占位。
- 用最坏数据压测：超长姓名、巨大数字、空列表、翻译后变长的文字。

## 六、让系统越用越准

每次纠正设计（「这里太空」「按钮太跳」），可以把纠正写成一条规则补进本文件对应章节。下次做的页面就不会再犯。

## 七、组件

所有组件是纯 CSS，在 `components.css` 里；外层元素加 `class="fy-root"` 获得基础排版。效果见 `index.html`。

### Button

触发一个动作的按钮；按钮文字写「动词 + 对象」。

- **变体：** `fy-btn`（主按钮，用 `signal`，一屏最多一个）、`fy-btn--secondary`、`fy-btn--ghost`、`fy-btn--danger`（破坏性操作，文字写清删什么）。
- **尺寸：** `fy-btn--sm`（32px，表格与工具栏）、默认（40px）、`fy-btn--lg`（44px，营销页与触屏）；只有图标时加 `fy-btn--icon` 并写 `aria-label`。
- **状态：** 按下缩到 0.96；焦点是 2px `focus` 环，立即出现；禁用用 `disabled`；加载时加 `aria-busy="true"`，放 Lucide `loader-circle` 图标并把文字改成进行时（「正在保存」）。
- **使用者提供：** 按钮文字、图标（Lucide，20px，stroke 1.5）。
- **不要：** 一屏两个主按钮；「确定 / 了解更多」这类空洞文字；把链接做成按钮。

### Input

单行文本输入，始终和可见的标签、说明一起用 `fy-field` 包起来。

- 结构：`.fy-field` > `.fy-label` + `.fy-input` + `.fy-help`。标签永远可见，占位文字只做示例，不代替标签。
- 带图标：外面包 `.fy-input-wrap`，图标 16px 放左侧。
- 错误：`.fy-field` 加 `data-invalid`，输入框加 `aria-invalid="true"` 和 `aria-describedby` 指向说明；说明前放 `circle-alert` 图标，写清哪里错、怎么改。
- 高度 `control-md`（40px）；边框 `line-strong`（≥3:1）；焦点时边框变 `signal` 并出现焦点环。
- 使用者提供：标签、说明、校验文案。

### Select

从 3–10 个固定选项里选一个；用原生 `<select>`，保证键盘、读屏和手机原生选择器都能用。

- 结构与 Input 相同：`.fy-field` > `.fy-label` + `.fy-select` + `.fy-help`。
- 两个选项用单选（Checkbox 页的 radio）；超过 10 个改成可搜索的组合框。
- 默认值放最常用的那项；不要用「请选择」作为可提交的值。

### Checkbox

复选（多选）与单选（radio）共用 `.fy-check`：整行 label 都可点击。

- 一组选项用 `<fieldset>` + `<legend>` 包起来。
- 选中填充 `signal`，勾号用 `on-signal`；勾选动画 `duration-quick` 的缩放。
- 立即生效的开关用 Switch，需要点「保存」才生效的用 Checkbox。

### Switch

一个立即生效的二元设置；改动不需要再点保存。

- 用 `<input type="checkbox" role="switch">`，标签写设置本身（「自动保存草稿」），不写「开启 / 关闭」。
- 圆形滑块平移 `duration-quick` + `ease-out`。
- 需要确认才生效的选项用 Checkbox。

### Card

把一组相关内容装在一块浮起的面上（`paper-raised` + `shadow-1`，圆角 `radius-lg`，内边距 `space-6`）。

- 卡片里不再套卡片；需要分组时用 `line` 分隔线或 `paper-sunk` 底。
- 整卡可点击时用 `<a class="fy-card">`：悬停上移 2px、阴影升到 `shadow-2`。卡片里不要再放第二个可点链接。
- 卡片内图片圆角 = `radius-lg` − 内边距（同心圆角），并带 1px 低透明描边；图片下不加说明文字。
- 使用者提供：标题（≤ 一行）、一两句正文、最多两个操作。

### Badge

一个短状态词（1–4 个字），放在表格单元格、卡片标题旁。

- 变体：默认（中性）、`--signal`（进行中 / 当前）、`--success`、`--warning`、`--danger`。
- 状态色永远配文字，成功 / 警告 / 失败再加 14px 图标；不用纯色圆点表示状态。
- 不全大写、不加字距；不当按钮用。

### Tabs

在同一页面内切换平级视图（2–6 个）。

- `role="tablist"` / `role="tab"` / `aria-selected`；左右方向键切换。
- 当前项：文字 `ink` + 2px `signal` 下划线；其余 `ink-muted`。下划线若要滑动用 `ease-in-out`。
- 不要用标签页做步骤流程；不要自动轮播切换。

### Table

展示可比较的行数据。

- 数字列加 `.num` 右对齐；全表 `tabular-nums`，数字不跳动。
- 表头 13px `ink-muted`，`paper-sunk` 底，句首大写，不全大写。
- 行高：默认 `row-default`（44px）；密集后台加 `fy-table--compact`（36px）。同一屏只用一种。
- 选中行 `aria-selected="true"`，底色 `signal-soft`。悬停只轻微变底，不加动画。
- 窄屏外层 `.fy-table-wrap` 横向滚动，不压缩列。
- 空表格换成 EmptyState，不留一张只有表头的表。

### Dialog

打断当前流程、要求做一个决定。能不用就不用：可撤销的操作改用 Toast 的「撤销」。

- `role="dialog"` + `aria-modal="true"` + `aria-labelledby`；打开时焦点进入，Esc 关闭，关闭后焦点回到触发按钮。
- 标题是问题（「删除这 3 份问卷？」），正文说后果，按钮重复动作（「删除 3 份问卷」），取消放左。
- 进入：`duration-calm` + `ease-out-strong`，从 0.96 缩放淡入；退出更短。阴影 `shadow-3`，层级 `z-overlay`。

### Toast

`fy-toast`：操作完成后的短暂反馈，几秒后自动消失；`fy-callout`：常驻在页面里的提示条。

- Toast 一句话说结果（「已保存 3 份问卷」），可撤销时给「撤销」。`role="status"`；层级 `z-toast`；进入从下方 8px 淡入。
- 错误不用会消失的 Toast，用 `fy-callout--danger` + `role="alert"`，写清原因和下一步。
- 提示条变体：默认（信息）、`--success`、`--warning`、`--danger`，图标必带。

### EmptyState

列表、表格、搜索没有内容时显示：说明为什么空，并给出下一步。

- 一个 40px 线性图标（Lucide），标题说现状，一句话说怎么开始，一个主按钮。
- 搜索无结果时，标题写「没有找到"关键词"」，按钮改成「清除筛选」。
- 不放插画和 emoji。

### Nav

`fy-nav`：营销页顶部导航；`fy-sidenav`：产品界面侧边导航。

- 顶部导航：品牌名（衬线）+ 3–5 个链接 + 一个主操作。链接 14px，不全大写、不加字距、不加箭头。当前页 `aria-current="page"`。吸顶时层级 `z-sticky`。
- 侧边导航：宽 240px，`paper-sunk` 底；当前项浮起（`paper-raised` + `shadow-1`），图标变 `signal`。图标 20px，stroke 1.5。
- 窄于 `bp-md` 时顶部链接收进菜单按钮，侧边导航变成抽屉。

## 独立的扩展资料

- [INTERACTIONS.md](./INTERACTIONS.md)：Ferry 与 Interaction Lab 的可选搭配思路，独立于核心设计语言。
- [REVIEW.md](./REVIEW.md)：原 Ferry 交付前检查清单，供选择使用的自查参考，不是 Interaction Lab 或全仓库的验收规范。
- [resources.md](./resources.md)：引用与资源索引。

[内容许可：CC BY 4.0](../LICENSE-CONTENT.md) · Dumix

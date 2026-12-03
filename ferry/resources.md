# 资源索引

Ferry 的规则来自下面 13 个仓库（原清单 11 个，审查文档补了 impeccable 和 emilkowalski/skills）。原则已整理进 DESIGN.md；做具体任务时按这里选工具。评分与判断来自 2026-12 的仓库审查。

## 先记住三件事

1. **它们是三个阵营，不是 13 个独立工具。**
   - 反 AI 味：taste、hallmark、impeccable、emil、jakub。前三个规则互相矛盾（hero 高度、页脚、动效预算各不同），**同一个项目只开一个主导**。
   - 图表：archify（可交互、可追溯）与 diagram-design（出版级静态）取向相反，按交付物选一个。
   - 借现成：awesome-design-md（借视觉语言）与网站克隆（借实现），同一类版权风险。
2. **有校验脚本的买「确定」，纯文字的买「词汇」。** taste、hallmark、impeccable、archify、diagram-design 的价值在于检查不过就不放行；jakub、emil、awesome-design-md 的价值在知识密度，装多少都不增加机器成本。
3. **大多围绕营销页。** 真正处理产品界面（状态、数据密度、键盘、性能）的只有 impeccable、emil、jakub。做后台和工具时别把它做成官网。

## 按活选组合

| 活 | 主用 | 辅助 |
|---|---|---|
| 产品界面 / 后台 / 工具 | impeccable（评审与精修） | emilkowalski（动效）+ jakubkrehel（微观数值） |
| 官网 / 落地页 | taste-skill（造） | impeccable（修）；hallmark 与 taste 二选一 |
| 技术沟通 | archify（要交互） | 或 diagram-design（要出版质感） |
| 演示与配图 | frontend-slides | diagram-design |
| 底座 | ui-ux-pro-max 打底 | awesome-design-md 只当审美词典查，不进流水线 |

默认不装：scroll-world（除非有品牌活动预算）、网站克隆（除非迁移自己的站）。

## 13 个仓库

| 仓库 | 形态 | 审查评分 | 用在哪 | Ferry 取了什么 / 注意 |
|---|---|---|---|---|
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 设计数据库 + 检索 CLI（需 Python 3） | ★★★★★ | 底座；按产品类型反推配色字体 | 对比度、行高行宽、语义色、退出短于进入。开源版是付费版入口；风格库本身也是预制审美 |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 130+ 份纯 MD | ★★★★☆ | 客户说「想要像某站那样」时查 | 「设计系统写成 DESIGN.md」的用法。只覆盖营销页；间距阴影多为推断值；**别把大牌视觉直接做成客户的商业视觉** |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Skill + Node 脚本 + 素材库 | ★★★★★ | 公司官网、店铺、落地页 | 一屏一节、左右等边、图片不加说明、按业务类型决定是否用特效。版式哲学单一，不适合信息密集页 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Skill + 引擎 + hook | ★★★★★ | 存量界面改版、评审、精修 | 「设计命令词表」思路（quieter / bolder / polish / audit）。需批准 hook，否则静默不生效 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | Skill + JSON IR + 校验器 | ★★★★☆ | 架构图、方案评审、复盘 | —（工具）。重，小需求不划算 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Skill，单文件 HTML/SVG | ★★★★☆ | 报告、长文配图 | 强调色只给一两处、1px 发丝线、零阴影、4px 网格。可抓站点配色，图表沿用 Ferry token |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Skill + 50 主题 + 授权照片 | ★★★★☆ | 新落地页；交付前跑 sloplint | 不可豁免底线、「AI 味」可执行清单（眉标、彩色词、假表单）。与 taste 二选一 |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 22 个纯 MD 技能 | ★★★★★ | 任何项目的动效与交互 | 曲线、时长、手势、性能硬知识；最坏数据压测；把纠正沉淀进 DESIGN.md |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | Next.js 模板仓库（非技能） | ★★★☆☆ | 自有站迁移、源码丢失重建、学习解剖 | —。**不用于复制他人设计交付客户** |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Skill | ★★★★☆ | 提案、汇报 | 固定 16:9 舞台；先出三张风格预览再选。长内容会挤 |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 14 个纯 MD 技能 | ★★★★☆ | 打磨与评审 | 同心圆角、阴影代替边框、按下 0.96、tabular-nums、图标描边跟随字重。无自动校验 |
| [oso95/scroll-world](https://github.com/oso95/scroll-world) | Skill + 付费视频流水线 | ★★★☆☆ | 品牌活动页 | 6 场景约 $27；页面重、文案无落点 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 3 插件 16 技能，Apache-2.0 | ★★★☆☆ | 只在用 Google Stitch 时 | 需 Stitch MCP 与 Google 凭据；可把本 README 当 DESIGN.md 上传 |

## 用法顺序

1. 接单：确认是营销页还是产品界面，业务类型、目标用户、唯一主操作、客户能给的真实素材。
2. 有参考站：awesome-design-md 查气质，只借参数，不搬品牌。
3. 搭：营销页 Ferry + taste（或 hallmark）；产品界面 Ferry + impeccable。
4. 打磨：jakubkrehel + emilkowalski；需要时可选用独立的 Interaction Lab，见 [交互搭配参考](./INTERACTIONS.md)。
5. 复查：根据项目需要参考 [可选自查](./REVIEW.md)。

> 外部仓库、字体、品牌及其内容保留各自的权利与许可；本索引为参考与出处说明。

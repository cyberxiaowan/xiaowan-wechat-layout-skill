# @小晚不在 · 公众号排版

仓库地址：https://github.com/cyberxiaowan/xiaowan-wechat-layout-skill

作者主页：[xiaowanbuzai.com](https://xiaowanbuzai.com/?utm_source=github&utm_medium=readme&utm_campaign=wechat-layout) · [Wan Studio 课程与咨询](https://xiaowanbuzai.com/studio?utm_source=github&utm_medium=readme&utm_campaign=wechat-layout) · [实验室更多开源工具](https://xiaowanbuzai.com/lab?utm_source=github&utm_medium=readme&utm_campaign=wechat-layout) · [群友星图](https://xiaowanbuzai.com/friends?utm_source=github&utm_medium=readme&utm_campaign=wechat-layout)

这是 @小晚不在 在实际制作公众号长文时，基于多年内容工作、多轮截图反馈、手机端修改和真实发布复盘沉淀出的公开 Skill。

它建立在甲木 × 摸鱼小李制作的
[gzh-design](https://github.com/isjiamu/gzh-design-skill) 之上：底层负责生成公众号兼容 HTML，本项目负责**任意来源长文的阅读判断、同款排版、配图、封面母图、简介与发布检查**。已有稿默认保留原文；只有用户要求才进行结构诊断或改稿。X只是输入来源之一。

## 两个版本，只区别有没有首屏

- **完整同款**：保留小晚发布版的首屏外框、刊头、右侧 IP、黑色编者按栏和导语结构。
- **无首屏**：直接进入正文，不制作首屏卡；首屏新增摘要省略，原文第一段与后文完整保留。

其他处理全部相同：字体、字号、字间距、两侧边距、段距、章节层级、标题与正文间距、图文上下间距、强调和结尾。首次可配置首屏、个人信息与主题配色；两版共享同一配置，无需填写字号段距。

AI呀与私人素材不随包分发，替换为使用者自己的 IP／署名。调用名仍为 `xiaowan-wechat-layout-lite`。

## 它真正提供什么

### 1. 内容逻辑诊断

按文章理解阅读路径；只有用户请求诊断时才展开以下分析：

- 文章写给谁，为什么值得继续看；
- 全文真正想让读者记住什么；
- 每个章节分别承担什么职责；
- 哪些内容重复，哪些判断缺少证据；
- 结尾应该完成理解、行动还是情绪收束。

它不会默认把所有文章套成品牌案例文，也不会未经允许直接重写全文。

### 2. 同款版式适配

它会结合用户自己的已发布文章、参考图、品牌资产和反馈，把“看起来不舒服”翻译成可执行的视觉判断：

- 层级是否清楚；
- 每屏信息是否过密；
- 文字、图片和重点句的节奏是否舒适；
- 横线、竖线、色块和外框是否过多；
- 标题是否出现 2～3 字孤行；
- 重点是否只高亮了半句；
- 图片是否真的解释了正文；
- 哪些调整值得写进自己的个人风格卡。

两版共用小晚同款规则，仅首屏模块不同。

### 3. 排版与发布执行

- 调用 `gzh-design` 生成公众号 HTML；
- 生成干净正文、带复制按钮的预览版和发布稳定版；
- 多图进入公众号前预先拼好；
- 检查约 390px 手机宽度；
- 粘贴到公众号后台检查丢图、乱码、错位和断行；
- 把最终人工调整区分为单篇特例或长期偏好。

## 实际案例

[![@小晚不在公众号排版案例](docs/wechat-layout-showcase.jpg)](https://mp.weixin.qq.com/s/EKjNjihmkXBYgao16m5ztQ?scene=1)

[查看完整公众号文章](https://mp.weixin.qq.com/s/EKjNjihmkXBYgao16m5ztQ?scene=1)

这张长图是 @小晚不在 使用底层排版能力，再经过多轮人工判断和修改得到的**共创案例**，用于展示“如何从反馈中建立自己的规则”，同款模式复用其中的版式语言、配色和阅读节奏，实际结构按正文适配，不保证逐像素复刻。AI呀、署名及文章素材需要换成使用者自己的资产。

示意图仅用于展示排版效果；文章中的品牌图片版权归原品牌及原媒体所有。

## 安装

### 方式一：一条提示词安装或更新两个 Skill

把下面整段复制给 Codex：

```text
请帮我安装并验证以下两个 Codex Skill：

1. gzh-design
   https://github.com/isjiamu/gzh-design-skill

2. xiaowan-wechat-layout-lite
   https://github.com/cyberxiaowan/xiaowan-wechat-layout-skill

要求：
- 先检查本机已安装的 Skills；
- 缺少哪个就从对应 GitHub 仓库安装；
- 如果 xiaowan-wechat-layout-lite 已存在，先备份旧目录，再用仓库最新版更新；
- gzh-design 已存在时不要覆盖用户自定义主题；只确认它结构完整、可以被调用；
- 安装到 Codex 的 Skills 目录；
- 检查两个目录都包含有效的 SKILL.md；
- 告诉我安装或更新结果，以及新开 Codex 任务后如何调用。
```

### 方式二：Mac 一键安装

下载并解压仓库后，双击 `install.command`。它会更新公开 Skill；若本机缺少 `gzh-design`，会自动安装底层依赖。

安装完成后，新开一个 Codex 任务即可使用。

## 直接使用小晚同款

```text
用 $xiaowan-wechat-layout-lite 按小晚同款排版这篇文章。
正文不要改，标题在左，我的 IP 在右；没有 IP 就省略。
生成可复制 HTML，检查 375px 和 390px 手机效果。
```

## 三种工作入口

### 完整共创：先理逻辑，再定审美，最后排版

```text
用 $xiaowan-wechat-layout-lite 处理这篇公众号文章。
先诊断内容逻辑，不要直接重写；再结合我的参考图和历史文章，
整理一张个人风格卡。等我确认后，再生成可复制的公众号 HTML。
```

### 正文已定稿：只排版

```text
用 $xiaowan-wechat-layout-lite 排版这篇公众号文章。
正文已经定稿，不要改文字。根据我的参考和个人风格卡完成手机端排版，
再生成可复制的 HTML，并检查 390px 预览和公众号粘贴稳定性。
```

### 已有 HTML：只做审美与发布检查

```text
用 $xiaowan-wechat-layout-lite 检查这份公众号 HTML。
先判断问题属于内容层级、阅读节奏、装饰、强调、图片还是平台兼容，
只修改对应层，不要重做已确认的部分。
```

## 默认视觉起点

用户尚未形成个人风格时，可以暂时从以下参数开始：

- 正文：`15px / #4f504b / 2` 行距、`0.05px` 字距；
- 页面边距：平台外层与正文内层分开核验，避免重复缩进；
- 章节强调：赭金 `#b17816`；
- 正文、首屏框、图片框和个人介绍区不添加背景色，随平台底色；首屏黑色小标栏保留；
- 少线条、少外框，优先靠层级与留白组织文章；
- 同一论点内保持紧凑，只在新论点、标题和图片之间拉开距离；
- 重点与正文同字号，只改变字重、颜色或下划线，并覆盖完整语义；
- 保留语义分段，只在大层级与连续长文的自然转折处增加留白；
- 同组多图按手机可读性决定是否预合成；
- 最终以公众号后台和手机预览为准。

完整同款与无首屏均沿用固定参数，仅是否生成首屏模块不同。

## 边界

- 它可以诊断内容逻辑，但不会替作者决定观点；
- 它可以在授权后调整结构或文字，但不会默认重写正文；
- 它可以分析参考图的层级、密度和节奏，但不会复制他人的 IP 与完整版式；
- 它不会把品牌案例、教程、访谈和个人复盘强行排成同一种文章；
- 它不包含 `gzh-design` 源码，也不包含 @小晚不在 的私人文章、AI呀素材或业务资料。

## 授权与致谢

- 排版底层：甲木 × 摸鱼小李的 `gzh-design`；
- 内容逻辑、审美共创与移动端工作流：@小晚不在；
- 本项目采用 `AGPL-3.0-or-later`；
- 使用者应替换为自己的合法图片、IP、署名和内容资产。

详见 [NOTICE.md](NOTICE.md)。

## 首次个人配置

提供文章和素材后，可选择首屏、栏目名称、自己的IP、个人介绍和配色。已确认配置保存在工作目录 `.wechat-layout/profile.json`，不进入公开Skill包。后续直接沿用；两种首屏共用配置。图文按阅读需要安排，资料来源按文章实际情况显示，转载保留原作者署名。

## 小晚的其他开源 Skill

- **[human-digest](https://github.com/cyberxiaowan/human-digest)**（MIT 开源）— 把又长又散的播客、深度访谈、多人 Space 和干货群聊，洗成清晰有逻辑、人味更重的阅读笔记与实用素材（支持一行安装，也带网页端免安装直用版）。
- **[cyber-xiaowan（赛博小晚 3.0）](https://github.com/cyberxiaowan/cyber-xiaowan)** — 装进 Personal Agent 的外挂思考主脑，帮 AI 对齐前提、判断内容与商业取舍。
- 更多开源工具与文章见个人官网：[xiaowanbuzai.com/lab](https://xiaowanbuzai.com/lab)

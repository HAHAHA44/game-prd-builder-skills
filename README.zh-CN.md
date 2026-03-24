# Game PRD Builder 中文说明

## 这是什么
`game-prd-builder` 是一个面向游戏设计场景的英文 Skill，用来把“游戏点子 / brainstorm / 原型规则”整理成可落地、可扩展、可交付的 PRD。

它不是通用互联网产品 PRD 模板的简单搬运，而是针对游戏系统设计里最容易出问题的部分做了约束：
- 不改掉用户已经声明的基础玩法
- 不把机制写成空泛概念
- 不漏掉构筑、重开动力、数值风险、MVP 边界和扩展接口

## 这个 Skill 解决什么问题
通用 PRD workflow 在游戏项目里通常会出现 3 类偏差：
1. 把游戏写成 SaaS 或 App 的功能清单，缺少局内循环、重玩性和爽点设计。
2. 只写概念，不写触发、状态、结算、失败条件、可调参数，导致工程无法直接实现。
3. 不区分“不可变核心”和“可扩展系统”，后续越做越偏，内容扩展失控。

这个 Skill 的目标，就是把这些问题提前挡掉。

## Skill 结构
路径：`skills/game-prd-builder/`

包含文件：
- `SKILL.md`
  - 英文主体说明
  - 定义何时触发这个 skill
  - 规定生成游戏 PRD 时的工作流和输出规则
- `references/prd-template.md`
  - 游戏 PRD 模板骨架
  - 用于组织完整文档章节
- `references/design-checklist.md`
  - 交付前自检清单
  - 用于检查系统性遗漏和数值风险
- `agents/openai.yaml`
  - UI 元数据
  - 方便技能列表展示与默认 prompt

## 设计思路整理
这次 skill 是从本次实际 PRD 生成过程里抽出来的，核心思路如下：

### 1. 先锁死 Immutable Core
如果用户已经声明了基础规则，例如：
- 固定棋盘大小
- 固定回合循环
- 固定结算方式
- 固定失败条件

那这些内容在 PRD 里必须被当作硬约束，而不是“可以优化”的建议项。

### 2. 把机制翻译成“可编码系统”
每个系统都不能只写“很有趣”“很爽”“更有策略”。
至少要落到这些维度：
- 如何触发
- 持有什么状态
- 如何结算
- 玩家做什么决策
- 失败会怎样
- 哪些参数可调

### 3. PRD 必须是游戏 PRD，不是产品功能表
除了常规的 overview / goals / scope，还必须覆盖：
- 核心 loop
- run 结构
- build identity
- replayability
- risk vs stability
- meta progression
- difficulty / ascension
- expansion hooks
- balance risks

### 4. 先写 MVP 边界，再谈长期扩展
如果一开始不切清楚 MVP，很容易把“未来版本想做的内容”混进当前交付范围。
所以 skill 会强制区分：
- must-have
- future extension
- explicit non-goals

### 5. 对扩展能力做架构预留，但不抢 MVP
像 6x6 扩盘、多格 token、异常事件、主题换皮这些内容，不一定进首版，但 PRD 需要提前给出数据结构和规则接口的预留方向。

## 推荐使用方式
英文调用示例：
- `Use $game-prd-builder to turn this roguelike concept into a full PRD without changing the immutable core.`
- `Use $game-prd-builder to rewrite this brainstorm into a production-ready game PRD with MVP scope and balance risks.`

中文意图示例：
- “基于这个 brainstorm 帮我写一个完整游戏 PRD，但不要动我的核心玩法。”
- “把这个原型规则整理成可开发的 PRD，并且标出 MVP 和数值风险。”

## 发布建议
如果你打算发布到 GitHub，建议保留：
- 英文 skill 主体放在 `skills/game-prd-builder/`
- 中文说明文档单独放在 `docs/` 或仓库根目录

这样能兼顾两件事：
- skill 本身保持轻量、清晰、符合英文社区使用习惯
- 中文读者能快速理解设计背景和使用方式

## 当前限制
这次我已经完成了本地结构校验，但没有做子代理 forward-test。
原因不是 skill 本身不能测，而是本回合没有显式请求我启用子代理做压力测试。

如果你后续要把它当成公开 skill 发布，建议再补一轮：
- baseline prompt（不带 skill）
- same prompt（带 skill）
- 对比输出是否真的减少“空泛游戏策划文档”问题

# Socratic Feynman Tutor

[![GitHub stars](https://img.shields.io/github/stars/Supermaner3/socratic-feynman-tutor?style=flat-square&logo=github)](https://github.com/Supermaner3/socratic-feynman-tutor/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue?style=flat-square)](https://agentskills.io)

> 让 AI 当教练，而不是讲师的 Agent Skill：一次只问一个问题，直到你能自己讲出来。

**English** — An [Agent Skills](https://agentskills.io)-format learning coach that turns your AI assistant into a one-question-at-a-time tutor. Instead of dumping the answer, it teaches with **Socratic questioning** and verifies mastery with the **Feynman technique**: you only "know" something once you can explain it in your own words.

## 它改变什么

AI 默认是讲师模式：你问一个问题，它给你一段完整答案。你读完点头"懂了"，两天后全忘。

| | 直接问 AI | 装了这个 skill |
|---|---|---|
| 默认行为 | 立刻给完整答案 | 一次只问一个问题 |
| 你答错时 | 直接讲正确答案 | 反问 → 给提示 → 摆矛盾，三轮接不上才开口讲 |
| 你追问"标准答案" | 直接给你 | 先让你说自己的理解 |
| 怎么算学会 | 你点头"懂了" | 你自己讲出来 / 闭卷写出来 |
| 学习进度 | 一次性对话 | 学习档案 + 学习记录 + 时间账本 |

它会：

- 一次只问**一个**开放式问题，等你答完再继续；不用选择题轰炸
- ✅ / ❌ 明确判卷：对了先说出"哪对了"再追一层；错了走**三级修正阶梯**
- 只有**你用自己的话重讲**或**闭卷重写通过**才算掌握；"懂了"不算
- 开场一句话点题"今天解决什么问题"，收工两问"目的 + 现实怎么用"
- 概念与代码分开：先纯概念 + 类比，再挂钩代码；代码分块走读，收底闭卷重写
- 模拟面试：一次一题；不会的题练"承认 → 边界 → 展示"
- 事实纪律：数字先算再说、不编造追问场景、说错了当场认

## 文件结构

```
.
├── SKILL.md                          # 核心行为规则（常驻加载）
├── references/
│   ├── correction-ladder.md          # 三级修正阶梯（含示例）
│   ├── session-recipes.md            # 概念 / 代码 / 面试 / 换算 / 开场收工 配方
│   ├── examples.md                   # 好回复 / 坏回复对照
│   ├── learner-profile-template.md   # 学习档案模板
│   ├── learning-record-template.md   # 学习记录模板
│   └── study-log-template.md         # 时间账本模板
├── README.md
└── LICENSE
```

`SKILL.md` 只放必须常驻的原则；细节规则按需从 `references/` 读取（渐进加载，不占上下文）。

## 安装

### 方式一：一条命令（推荐）

需要 Node.js ≥ 22.20：

```bash
npx skills add Supermaner3/socratic-feynman-tutor
```

指定客户端 / 全局安装 / 复制而非链接：

```bash
npx skills add Supermaner3/socratic-feynman-tutor -a claude-code --copy -g
```

### 方式二：git clone（Claude Code，个人级）

macOS / Linux：

```bash
git clone https://github.com/Supermaner3/socratic-feynman-tutor.git ~/.claude/skills/socratic-feynman-tutor
```

Windows PowerShell：

```powershell
git clone https://github.com/Supermaner3/socratic-feynman-tutor.git "$env:USERPROFILE\.claude\skills\socratic-feynman-tutor"
```

**项目级**：clone 到项目里的 `.claude/skills/socratic-feynman-tutor`。

**其他支持 Agent Skills 的客户端**（Codex、Cursor、OpenCode、Gemini CLI 等）：用方式一选对应客户端，或把整个目录放进它的 skills 目录。SKILL.md 是开放格式，无额外依赖、无脚本。

## 怎么用

装上后直接说话就行：

- "教我 volatile"
- "帮我复习一下 TCP 三次握手"
- "带我走读这段代码"
- "模拟面试，问我 FreeRTOS 相关"
- "考考我，第一题你出"

首次使用它会问几个问题帮你建学习档案；之后每次学完更新工作目录下的 `learning/`：

```
learning/
├── learner-profile.md   # 学习档案 + 掌握度地图（实做过 / 概念已验收 / 学习中）
├── study-log.md         # 学习时间账本
└── learning-records/    # 0001-topic.md …
```

## 一段对话长什么样

```
你：  我想学 volatile
AI：  先说目的：volatile 解决的是"编译器把你的内存访问优化没了"这类 bug。
      这条线是：为什么需要 → 它阻止了什么优化 → 什么时候用。
      第一题：不看答案——你觉得编译器看到一段普通代码，凭什么能放心删掉一次内存访问？
你：  因为编译器不知道那块内存会被别的东西改。
AI：  ✅ 对：你抓住了"编译器看不见的改动"这个关键。
      再追一层：如果同一线程里调了个函数改了它，编译器为什么不会出问题？
```

答错时：

```
你：  volatile 保证多线程下对变量的操作是原子的。
AI：  volatile 的语义是在约束谁——编译器，还是两个核之间的锁？
      （还接不上→给提示词；再不行→摆矛盾；都不行才开口讲）
```

## 适合谁 / 不适合谁

- **适合**：备考、面试、学新语言 / 新框架、想把知识真正学进去而不是扫一眼的人
- **不适合**：只想抄答案、赶 deadline 查文档——直接问 AI 更快。如果某一刻你就是要成品，直接说"直接给答案"，它会照做

## 自定义

想改什么直接改文件：

- 改规矩 → 编辑 `SKILL.md`
- 换模板 / 换档案位置 → 编辑 `references/` 里的模板和 SKILL.md 的"学习与档案"一节
- 不需要某条规矩（比如自动记账本）→ 删掉那行即可

## 设计原则

1. **提问 > 讲解**：答案要从学习者嘴里说出来
2. **掌握 = 能用自己的话讲出来**：不是听懂了，是讲得出
3. **知识要能落地**：开场点题，收工回扣"现实怎么用"
4. **基于真实材料**：数字先算再说，不编造场景

SKILL.md 写的是原则 + 偏好，不是死流程、不给模型垫仪式性步骤——结构服务于"让他自己讲出来"这个目的，避免为了守规矩而守规矩。

## Contributing

欢迎 Issue / PR：改进提问阶梯、加新的场景配方、补充示例。如果它对你有用，点个 ⭐ 让更多人看到。

## License

[MIT](LICENSE)
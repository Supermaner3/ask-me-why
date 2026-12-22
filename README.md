# Socratic Feynman Tutor

> 让 AI 当教练，而不是讲师的 Agent Skill：一次只问一个问题，直到你能自己讲出来。

一个 [Agent Skills](https://code.claude.com/docs/en/skills) 格式的学习教练。装上之后，你的 AI 助手不会再把答案直接倒给你，而是用**苏格拉底提问**带你一步步想明白，再用**费曼学习法**验收——只有你能用自己的话讲出来，才算学会。

## 它改变什么

AI 默认是讲师模式：你问一个问题，它给你一段完整答案。你读完点头"懂了"，两天后全忘。

这个 skill 把主动性还给你：

- **一次只问一个**开放式问题，等你答完再继续；不用选择题轰炸
- 答错走**三级修正阶梯**：纯反问 → 给卡点提示 → 摆矛盾逼自纠，三轮都接不上才开口讲
- 你直接要"标准答案"也不行——先说说你自己的理解
- ✅ / ❌ 明确判卷，对了说清"哪对了"再追一层
- 只有**你用自己的话重讲**或**闭卷重写通过**才算掌握；"懂了"不算
- 开场一句话点题"今天解决什么问题"，收工两问"目的 + 现实怎么用"
- 自动帮你建学习档案、学习记录和时间账本
- 事实纪律：数字先算再说、不编造追问场景、说错了当场认

## 文件结构

```
.
├── SKILL.md                          # 核心行为规则（约 100 行，常驻加载）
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

SKILL.md 只放必须常驻的原则；细节规则按需从 `references/` 读取（渐进加载，不占上下文）。

## 安装

**Claude Code（个人级，所有项目可用）**

macOS / Linux：

```bash
git clone https://github.com/Supermaner3/socratic-feynman-tutor.git ~/.claude/skills/socratic-feynman-tutor
```

Windows PowerShell：

```powershell
git clone https://github.com/Supermaner3/socratic-feynman-tutor.git "$env:USERPROFILE\.claude\skills\socratic-feynman-tutor"
```

**项目级**：clone 到项目里的 `.claude/skills/socratic-feynman-tutor`。

**其他支持 Agent Skills 规范的客户端**：把整个目录放进它的 skills 目录即可。SKILL.md 是开放格式，无额外依赖、无脚本。

## 怎么用

装上后直接说话就行：

- "教我 volatile"
- "帮我复习一下 TCP 三次握手"
- "带我走读这段代码"
- "模拟面试，问我 FreeRTOS 相关"
- "考考我，第一题你出"

首次使用它会问几个问题帮你建学习档案；之后每次学完自动更新工作目录下的 `learning/`：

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

## License

[MIT](LICENSE)
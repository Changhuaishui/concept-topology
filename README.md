# AI 学习 Skill

个性化学习配置 — 统一的费曼学习法回答模式。

## 是什么

这是一个 Claude Code 插件，包含一个 skill。加载后，当你询问技术概念、方案选型、架构决策等问题时，AI 会按照一致的 6 层递进结构组织回答：

1. **结论先行** — 一句话答案
2. **场景对比** — 有 X vs 没 X，带具体数字
3. **核心价值** — 一句话提炼本质
4. **决策框架** — 问自己 N 个问题，给出判断标准
5. **经验法则** — 可操作的启发式规则
6. **边界意识** — 什么时候不用，有什么代价

## 如何使用

### 方式一：单次加载

```bash
cc --plugin-dir ~/Desktop/ai-learning-skill
```

### 方式二：全局安装（推荐）

```bash
cc plugin install ~/Desktop/ai-learning-skill
```

安装后每次打开 Claude Code 自动生效。

### 方式三：仅加载 skill

```bash
cc --skill-dir ~/Desktop/ai-learning-skill/skills
```

## 什么时候生效

当你问这些问题时，skill 自动触发：

- "XXX 是什么？"
- "什么时候该用 XXX？"
- "XXX 和 YYY 怎么选？"
- "为什么需要 XXX？"
- "帮我解释一下 XXX"

纯粹写代码、修 bug 的请求不受影响。

## 迭代

如果你发现 AI 的回答风格还有不符合偏好的地方：

1. 继续和我对话，提供"你觉得好的回答"示例
2. 我会帮你更新 `skills/feynman-learning/SKILL.md`
3. 逐步收敛到最适合你的认知模式

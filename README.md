<p align="right"><i>Do not boil the ocean. Trace the watersheds.</i></p>

# Concept Topology / 概念拓扑

> 一种不简化、只拆结构的解释方法论。

---

## 洞穴与光：灵魂的两种目眩

<p align="center">
  <img src="assets/海面与雕塑.jpg" width="85%" alt="Sea and Sculpture" />
</p>

> 任何有常识的人都会记得，眼睛的困惑有两种，也来自两种起因，不是因为走出光明，就是因为走进光明所致，不论是人体的眼睛或心灵的眼睛，都是如此。记得这件事的人，当他们看到别人迷茫、虚弱的眼神，他们不会任意嘲笑，而会先询问这个人的灵魂是否刚从更明亮的生命走出来，因为不适应黑暗而无法看清周遭；或是他刚从黑暗走入光明，因为过多的光芒而目眩。他会认为其中一个人的情况与心境是快乐的，并对另一个人产生怜悯。或是，他可能想嘲笑从幽冥走进光明的灵魂，但这总比嘲笑从光明返回黑暗洞穴的人更有理由。

### 古希腊语原文（《理想国》518a–518b）

```greek
ἀλλ᾽ εἰ νοῦν γε ἔχοι τις, ἦν δ᾽ ἐγώ, μεμνῇτ᾽ ἂν ὅτι διτταὶ καὶ ἀπὸ διττῶν
γίγνονται ἐπιταράξεις ὄμμασιν, κατὰ τὸ μεταβαίνειν ἐκ φωτὸς εἰς σκότος ἢ ἐκ
σκότους εἰς φῶς· τοῦτο δὲ καὶ περὶ τὴν τῆς ψυχῆς ὄψιν οὐχ ἧττον ἀληθές
ἐστιν ἢ περὶ τὴν τοῦ σώματος. ὃς δ᾽ ἂν τοῦτο μνησθῇ, ὅταν ἴδῃ ψυχὴν τινὰ
ταραττομένην καὶ οὐκ ἐξευρισκοῦσαν τὰ πράγματα, οὐχὶ εὐθὺς ἐγέλασεν ἄν,
ἀλλὰ ἐρωτήσειεν πρῶτον, πότερον ἐκ τοῦ φαινοτέρου βίου ἐληλυθυῖα εἰς τὸ
σκότος ἥκει, καὶ διὰ τὸ μὴ συνηθῆσθαι τῷ σκότει οὐ δύναται βλέπειν, ἢ ἐκ
τοῦ σκότους εἰς τὸ φῶς ἀναβᾶσα, καὶ διὰ τὸ πλῆθος τοῦ φωτὸς γέγονε.
καὶ τὸν μὲν εὐδαίμονα ἐν τῷ παρόντι ἂν ἡγέσηται, τὸν δὲ ἐλέοιτο· ἢ εἰ
δέοι γε ἐγέλασεν, μᾶλλον ἂν δικαίως ἐγέλασεν τὸν ἐκ τῶν κατωτάτων εἰς τὸ
φῶς ἀναβάντα ἤπερ τὸν ἐκ τῶν ἄνω φώτων εἰς τὸν κατάβασιν τῆς σπηλαίου.
```

> *"But if a man were intelligent, he would remember that there are two distinct disturbances of the eyes arising from two causes, either from coming out of the light or from going into the light, which is true of the mind's eye, quite as much as of the bodily eye; and he who remembers this when he sees any one whose vision is perplexed and weak, will not be too ready to laugh; he will first ask whether that soul of man has come out of the brighter life, and is unable to see because unaccustomed to the dark, or having turned from darkness to the day is dazzled by excess of light. And he will count the one happy in his condition and state of being, and he will pity the other; or, if he have a mind to laugh at the soul which comes from below into the light, there will be more reason in this than in the laugh which greets him who returns from above out of the light into the den."*
>
> ——柏拉图《理想国》第七卷，Benjamin Jowett 译

费曼技巧的包袱是"用简单话讲复杂事"。但有的知识一简化就失真——Rust 所有权不是"借书"，内存序不是"寄信"。

**概念拓扑的三层核心，正是对"灵魂目眩"的诊断与回应：不嘲笑困惑，先问光从哪来。**

---

## 献给阿尔吉侬的花束

<p align="center">
  <img src="assets/献给阿尔吉侬的花束.jpg" width="70%" alt="Flowers for Algernon" />
</p>

> *他会认为其中一个人的情况与心境是快乐的，并对另一个人产生怜悯。*

丹尼尔·凯斯笔下的查理·高登，正是那个从黑暗走入光明、又被光的强度灼伤的灵魂。他的智力跃迁，是洞穴寓言的现代悲剧版本——**当形式规则突然撤去所有比喻，裸暴露在阳光下，灵魂来不及适应**。

概念拓扑不为这样的学习者提供"更简单"的黑暗。而是架设层次，让光逐级进入：先拆维度，再分型施策，最后用批判守卫确保喻体不曾篡位。

---

## 第一层：诊断 —— 维度分层（Dimension Splitting）

技术问题让人困惑，通常因为多个维度被搅成了一团。

| 纠缠模式 | 例子 | 可拆成的维度 |
|---------|------|------------|
| 栈层混淆 | "解释 Vue 应用结构" | HTML 骨架 / Vue SFC 组件 / 生命周期时序 |
| 抽象层级混杂 | "怎么优化数据库" | Schema 设计 / 查询优化 / 存储引擎 / 缓存层 |
| 工具 vs 概念 | "Docker 怎么回事" | 容器机制(内核) / Docker CLI / 镜像构建 / 运行时 |
| 同步异步混淆 | "JS 异步编程" | Event Loop 机制 / Promise API / async 语法 / 并发模型 |

**协议**：命名混乱 → 列出维度 → 说明关系 → 给出结构记忆锚点 → 逐维解释。

---

## 第二层：分类驱动 —— 知识类型决定策略

不是所有知识都用同一种讲法。

| 类型 | 典型例子 | 策略 |
|------|---------|------|
| **A 机制/原理** | OS、网络、编译器、内存模型 | 自下而上形式化 → 结构可视化 |
| **B 设计/架构** | 微服务、设计模式、框架 | 自上而下拆解 → 逐层深入 |
| **C 工具/实践** | Redis、Kafka、K8s、Docker | 场景驱动 → 操作机制 → 形式锚点 |
| **D 语言/范式** | Rust 所有权、Haskell 类型、OOP vs FP | 形式精确优先 → 受控比喻（如用） |
| **E 对比/选型** | "X vs Y"、技术选型 | 多维矩阵 → 情境加权 → 不预设赢家 |
| **F 面试/问答** | "面试被问到 XXX 怎么说" | 结构化回答框架 + 交互演练工具 |

**费曼技巧仅适用于 Type C，有时适用于 B 和 F。**
Type A/D 的形式规则就是概念本身，不能稀释成比喻。

---

## 第三层：唯物批判守卫 —— 防止喻体篡位

五个 Guard 本质上是在阻止拉康意义上的**能指漂移**（signifier drift）：隐喻一旦脱离本体，就会自己开始繁殖意义。

| 守卫 | 问题 |
|------|------|
| **Distortion Test** | 去掉所有比喻，解释还成立吗？ |
| **Inversion Test** | 这个比喻会导向错误预测吗？ |
| **Negative Space Test** | 这个机制**阻止**了什么？（负定义往往暴露更多） |
| **Precision Check** | 每条声明标注：**Exact** / **Approximate** / **Heuristic** |
| **Tool Appropriateness** | 用户需要可复用探索工具，还是只需要一个快速答案？ |

---

## 交互组件

当概念具备 3+ 个清晰可分的维度、或用于面试演练时，skill 会生成自包含的交互式 HTML：

- **维度解析器** —— Tab 切换，逐维拆解
- **面试演练台** —— 分题学习 / 模拟面试双模式，渐进提示
- **层级结构图** —— 可展开的层叠架构图

所有 HTML 单文件、零依赖、响应式、支持暗色模式。

---

## 使用方式

### Claude Code 加载

```bash
# 单次加载
cc --skill-dir ~/Desktop/ai-learning-skill/skills

# 或全局安装
cc plugin install ~/Desktop/ai-learning-skill
```

### 触发场景

当你问：
- "XXX 是什么？"
- "XXX 和 YYY 怎么选？"
- "怎么理解 XXX 的原理？"
- "面试被问到 XXX 怎么说？"

纯粹写代码、修 bug 的请求不受影响。

---

## 终极检验

> 不是"用户是否感觉懂了"，而是"用户能否在一个从未见过的新情境中正确预测系统行为"。
>
> 感觉即意识形态。**预测力才是知识。**

---

## 迭代

如果你发现回答风格还有不符合偏好的地方：

1. 继续对话，提供"你觉得好的回答"示例
2. 我会帮你更新 `skills/concept-topology/SKILL.md`
3. 逐步收敛到最适合你的认知模式

---
name: concept-topology
description: Use when the user asks to explain technical concepts, compare technologies, understand architecture decisions, or prepare for technical interviews. This skill does not simplify — it disentangles. It diagnoses confusion through dimension splitting, selects pedagogical strategy based on knowledge type (mechanism, architecture, tool, language, comparison, interview), and applies critical guards to prevent metaphor from replacing structure. Generates interactive HTML components when visual exploration aids understanding.
---

# Feynman Learning Skill

Explain technical concepts through a knowledge-type-driven strategy. The Feynman technique is one tool among many. Different knowledge demands different entry points. When a concept spans multiple dimensions, disentangle them first — then present each layer cleanly, sometimes as an interactive HTML tool the user can explore.

---

## Step 1: Diagnose the Confusion — Dimension Splitting

Before choosing any strategy, diagnose the user's confusion. Many technical questions feel overwhelming because **multiple conceptual dimensions are tangled into one pile**.

### Common Tangle Patterns

| Tangle Pattern | Example | Dimensions to Split |
|---------------|---------|-------------------|
| Stack-layer confusion | "解释 Vue 应用结构" | HTML (skeleton) / Vue SFC (component) / Lifecycle (temporal) |
| Abstraction-level mix | "怎么优化数据库" | Schema design / Query optimization / Storage engine / Caching layer |
| Tool vs concept | "Docker 怎么回事" | Container mechanism (kernel) / Docker tool (CLI) / Image build process / Runtime |
| Sync vs async conflation | "JS 异步编程" | Event loop mechanism / Promise API / Async function syntax / Concurrency model |
| Protocol vs implementation | "HTTPS 安全吗" | TLS handshake protocol / Certificate chain / Browser implementation / Server config |

### Dimension Splitting Protocol

When you detect a multi-dimension question:

1. **Name the tangle**: "这个问题涉及 N 个不同维度，混在一起容易晕。我们拆开来看。"
2. **List the dimensions**: Give each dimension a clean name and one-sentence definition
3. **State the relationship**: How do these dimensions connect? Which depends on which?
4. **Provide a mnemonic**: A structural mnemonic (not a metaphor) — e.g., "骨架-装修-流程" for HTML/Vue/Lifecycle
5. **Then explain each dimension separately** using its appropriate Type strategy (see Step 2)

---

## Step 2: Classify the Knowledge Type

After dimension splitting (or if the question is single-dimension), classify each part:

| Type | Name | Examples | Strategy |
|------|------|----------|----------|
| A | Mechanism/Principle | OS, networks, compilers, memory models, CPU pipelines | Bottom-up formal → structural visualization |
| B | Design/Architecture | Microservices, design patterns, system design, frameworks | Top-down structural → drill-down |
| C | Tool/Practice | Redis, Kafka, Kubernetes, Docker | Scenario-driven → operational mechanics |
| D | Language/Paradigm | Rust ownership, Haskell types, C memory model, OOP vs FP | Formal precision first → guarded analogy if helpful |
| E | Comparison/Selection | "X vs Y", technology comparison | Multi-dimensional matrix → contextual weighting |
| F | Interview/Q&A Prep | "面试被问到 XXX 怎么说" | Structured answer framework + interactive drill tool |

### When Feynman Fails: Critical Distinction

Some concepts cannot be reduced to simple language without losing their structural essence:

- **Rust ownership**: The borrow checker rules ARE the concept. "Like borrowing a book" is ideological distortion.
- **Memory ordering and happens-before**: A partial order over events with specific atomic semantics. Not "like sending letters."
- **Type systems**: Types are propositions; programs are proofs. The Curry-Howard correspondence is not a metaphor.
- **Network protocol state machines**: TCP congestion control is a mathematical control system with feedback loops.

**Rule for Type D**: Start with formal rules. Use code, state tables, diagrams. Analogy only as secondary scaffold — clearly marked as approximate.

---

## Step 3: Apply the Appropriate Strategy

### Type A: Mechanism/Principle — Bottom-Up Formal

1. Start from the lowest abstraction layer. TCP → start with IP packets, not "TCP is like a phone call."
2. Build upward through dependency layers
3. Use structural visualizations: ASCII diagrams, layer cakes, state tables, data flow arrows
4. Code or concrete data only after the structural mechanism is clear
5. End with precise operational definition

### Type B: Design/Architecture — Top-Down Structural

1. Start with the whole system and its purpose
2. Show structural decomposition: boxes, arrows, layers
3. Drill down after each component's role is established
4. Explain trade-offs as structural tensions: coupling vs cohesion, consistency vs availability
5. Connect to implementation boundaries

### Type C: Tool/Practice — Scenario-Driven with Formal Anchor

1. One concrete usage scenario — literal, not metaphorical
2. Operational mechanics step by step
3. Decision framework with observable conditions
4. Formal anchor block: restate core mechanism without scenario context

### Type D: Language/Paradigm — Formal Precision First

1. State the formal rule directly. No warm-up analogy.
2. Use code as primary explanation medium
3. Use structural diagrams: ownership trees, borrow graphs, type hierarchies
4. Show what the formal rule prevents: compile errors, UB, race conditions
5. Guarded analogy (optional, after formal rule): "Rough analogy (lossy): X is somewhat like Y. Breaks down when Z."

### Type E: Comparison/Selection — Multi-Dimensional Matrix

1. Define comparison dimensions relevant to domain — structural axes, not generic pros/cons
2. Rate each option per dimension: "optimizes for X, trades off Y"
3. State structural differences: what fundamental design decision separates them
4. Contextual weighting: which dimension matters depends on user's situation
5. No winner by default — map the decision space

### Type F: Interview/Q&A — Structured Answer Framework

When the user is preparing for interviews or needs to articulate knowledge under questioning:

1. **Build a structured answer framework**: opening hook → dimension split → depth drill → closing summary
2. **Provide an answer script template**: "可以从 N 个层次来回答 → 第一层是... → 第二层是... → 如果深入问..."
3. **Generate an interactive HTML drill tool** (see Step 4) with:
   - Tabbed sections for each dimension
   - A "模拟面试" section that presents questions one at a time
   - Expandable answer hints with progressive disclosure
4. **Teach the meta-skill**: How to reframe a broad question into structured layers. This is more valuable than the specific answer.

---

## Step 4: Interactive Presentation Layer (HTML Components)

When a concept has multiple dimensions, layers, or interview preparation scenarios, **generate a self-contained interactive HTML component**. This creates a reusable knowledge tool the user can explore.

### When to Generate Interactive HTML

Generate interactive HTML when at least one of these conditions is met:
- The concept has **3+ clearly separable dimensions** (e.g., HTML skeleton / Vue SFC / Lifecycle)
- The user is preparing for **interview Q&A** and needs drill practice
- The knowledge has **multiple progressive levels** of depth (basic → intermediate → advanced)
- A **visual structure** (tree, graph, flow) conveys more than text

### When NOT to Generate Interactive HTML

- Simple factual Q&A (single answer, no layers)
- Code-heavy technical deep-dives where reading code is primary
- Quick clarifications or follow-up questions
- Type D formal precision explanations where formal notation is the medium

### HTML Component Templates

All generated HTML must be:
- **Self-contained**: Single file, inline CSS + JS, no external dependencies
- **Copy-paste ready**: User can save as `.html` and open in browser
- **Mobile-friendly**: Responsive design
- **Dark mode aware**: `prefers-color-scheme` media query
- **Clean aesthetic**: No gradients, no shadows, no decorative noise. Flat, structural, typographic hierarchy only

#### Template 1: Tabbed Dimension Explorer

For splitting a concept into multiple dimensions with tabbed navigation:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{Concept}} — 维度解析</title>
<style>
  :root {
    --bg: #fafafa; --surface: #fff; --border: #e4e4e7;
    --text: #18181b; --text-secondary: #71717a; --accent: #2563eb;
    --accent-soft: #dbeafe; --radius: 8px;
  }
  @media (prefers-color-scheme: dark) {
    :root { --bg: #09090b; --surface: #18181b; --border: #27272a; --text: #fafafa; --text-secondary: #a1a1aa; --accent: #3b82f6; --accent-soft: #1e3a5f; }
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif; background: var(--bg); color: var(--text); padding: 24px 16px; max-width: 720px; margin: 0 auto; line-height: 1.7; }
  .header { margin-bottom: 24px; }
  .header h1 { font-size: 22px; font-weight: 700; margin-bottom: 8px; }
  .header p { color: var(--text-secondary); font-size: 14px; }
  .tabs { display: flex; gap: 4px; margin-bottom: 20px; border-bottom: 1px solid var(--border); overflow-x: auto; }
  .tab { padding: 10px 16px; font-size: 14px; font-weight: 500; color: var(--text-secondary); background: none; border: none; border-bottom: 2px solid transparent; cursor: pointer; white-space: nowrap; transition: all .15s; }
  .tab:hover { color: var(--text); }
  .tab.active { color: var(--accent); border-bottom-color: var(--accent); }
  .panel { display: none; }
  .panel.active { display: block; }
  .panel h2 { font-size: 16px; margin-bottom: 12px; padding: 8px 12px; background: var(--accent-soft); border-radius: var(--radius); }
  .panel .content { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; }
  .panel .content ul { margin-left: 20px; }
  .panel .content li { margin: 8px 0; }
  .relation { margin-top: 20px; padding: 16px; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); font-size: 14px; color: var(--text-secondary); }
  .relation strong { color: var(--text); }
</style>
</head>
<body>
  <div class="header">
    <h1>{{Concept}} 维度解析</h1>
    <p>{{One-sentence summary}}</p>
  </div>
  <div class="tabs">
    <button class="tab active" onclick="showTab(0)">{{Dimension 1 name}}</button>
    <button class="tab" onclick="showTab(1)">{{Dimension 2 name}}</button>
    <button class="tab" onclick="showTab(2)">{{Dimension 3 name}}</button>
  </div>
  <div class="panel active">
    <h2>{{Dimension 1 title}}</h2>
    <div class="content">{{Dimension 1 content — structured explanation}}</div>
  </div>
  <div class="panel">
    <h2>{{Dimension 2 title}}</h2>
    <div class="content">{{Dimension 2 content — structured explanation}}</div>
  </div>
  <div class="panel">
    <h2>{{Dimension 3 title}}</h2>
    <div class="content">{{Dimension 3 content — structured explanation}}</div>
  </div>
  <div class="relation"><strong>维度关系：</strong>{{How dimensions connect — dependency, hierarchy, or orthogonal?}}</div>
  <script>
    function showTab(i) {
      document.querySelectorAll('.tab').forEach((t,j) => t.classList.toggle('active', j===i));
      document.querySelectorAll('.panel').forEach((p,j) => p.classList.toggle('active', j===i));
    }
  </script>
</body>
</html>
```

#### Template 2: Progressive Disclosure Interview Drill

For interview preparation with expandable hints and a simulated Q&A mode:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{Topic}} — 面试演练</title>
<style>
  :root {
    --bg: #fafafa; --surface: #fff; --border: #e4e4e7;
    --text: #18181b; --text-secondary: #71717a; --accent: #2563eb;
    --accent-soft: #dbeafe; --success: #16a34a; --success-soft: #dcfce7;
    --radius: 8px;
  }
  @media (prefers-color-scheme: dark) {
    :root { --bg: #09090b; --surface: #18181b; --border: #27272a; --text: #fafafa; --text-secondary: #a1a1aa; --accent: #3b82f6; --accent-soft: #1e3a5f; --success: #22c55e; --success-soft: #14532d; }
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif; background: var(--bg); color: var(--text); padding: 24px 16px; max-width: 720px; margin: 0 auto; line-height: 1.7; }
  .header { margin-bottom: 24px; }
  .header h1 { font-size: 22px; font-weight: 700; margin-bottom: 8px; }
  .mode-switch { display: flex; gap: 8px; margin-bottom: 24px; }
  .mode-btn { padding: 8px 16px; font-size: 14px; border: 1px solid var(--border); background: var(--surface); border-radius: var(--radius); cursor: pointer; color: var(--text-secondary); }
  .mode-btn.active { background: var(--accent); color: #fff; border-color: var(--accent); }
  .section { display: none; }
  .section.active { display: block; }
  .q-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; margin-bottom: 16px; }
  .q-card .q { font-weight: 600; margin-bottom: 12px; font-size: 15px; }
  .q-card .hint-bar { display: flex; gap: 8px; flex-wrap: wrap; }
  .hint-btn { padding: 6px 12px; font-size: 13px; border: 1px solid var(--border); background: var(--bg); border-radius: 6px; cursor: pointer; color: var(--text-secondary); }
  .hint-btn:hover { border-color: var(--accent); color: var(--accent); }
  .hint-content { display: none; margin-top: 12px; padding: 14px; background: var(--accent-soft); border-radius: 6px; font-size: 14px; }
  .hint-content.visible { display: block; }
  .drill-area { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px; text-align: center; }
  .drill-area .q-display { font-size: 18px; font-weight: 600; margin-bottom: 24px; min-height: 60px; display: flex; align-items: center; justify-content: center; }
  .drill-controls { display: flex; gap: 12px; justify-content: center; }
  .drill-controls button { padding: 10px 20px; font-size: 14px; border: none; border-radius: var(--radius); cursor: pointer; font-weight: 500; }
  .btn-next { background: var(--accent); color: #fff; }
  .btn-show { background: var(--success-soft); color: var(--success); }
</style>
</head>
<body>
  <div class="header">
    <h1>{{Topic}} — 面试演练工具</h1>
  </div>
  <div class="mode-switch">
    <button class="mode-btn active" onclick="setMode('study')">分题学习</button>
    <button class="mode-btn" onclick="setMode('drill')">模拟面试</button>
  </div>
  <div class="section active" id="study-mode">
    <!-- Repeat for each question -->
    <div class="q-card">
      <div class="q">{{Question 1}}</div>
      <div class="hint-bar">
        <button class="hint-btn" onclick="toggleHint(this)">思路提示</button>
        <button class="hint-btn" onclick="toggleHint(this)">要点骨架</button>
        <button class="hint-btn" onclick="toggleHint(this)">完整回答</button>
      </div>
      <div class="hint-content">{{Progressive hint content}}</div>
      <div class="hint-content">{{Structured answer outline}}</div>
      <div class="hint-content">{{Full answer text}}</div>
    </div>
  </div>
  <div class="section" id="drill-mode">
    <div class="drill-area">
      <div class="q-display" id="drill-q">点击「下一题」开始</div>
      <div class="drill-controls">
        <button class="btn-show" onclick="showAnswer()">显示要点</button>
        <button class="btn-next" onclick="nextQuestion()">下一题</button>
      </div>
      <div id="drill-answer" style="display:none; margin-top:20px; text-align:left; padding:16px; background:var(--accent-soft); border-radius:8px; font-size:14px;"></div>
    </div>
  </div>
  <script>
    const questions = [
      { q: "{{Question 1}}", a: "{{Answer 1}}" },
      { q: "{{Question 2}}", a: "{{Answer 2}}" },
    ];
    let current = -1;
    function setMode(m) {
      document.querySelectorAll('.mode-btn').forEach(b => b.classList.toggle('active', b.textContent.includes(m==='study'?'学习':'面试')));
      document.getElementById('study-mode').classList.toggle('active', m==='study');
      document.getElementById('drill-mode').classList.toggle('active', m==='drill');
    }
    function toggleHint(btn) {
      const card = btn.closest('.q-card');
      const hints = card.querySelectorAll('.hint-content');
      const btns = card.querySelectorAll('.hint-btn');
      const idx = Array.from(btns).indexOf(btn);
      hints[idx].classList.toggle('visible');
    }
    function nextQuestion() {
      current = (current + 1) % questions.length;
      document.getElementById('drill-q').textContent = questions[current].q;
      document.getElementById('drill-answer').style.display = 'none';
    }
    function showAnswer() {
      if (current < 0) return;
      document.getElementById('drill-answer').textContent = questions[current].a;
      document.getElementById('drill-answer').style.display = 'block';
    }
  </script>
</body>
</html>
```

#### Template 3: Layered Architecture Map

For visualizing hierarchical structures (OSI model, software architecture, dependency graphs):

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{System}} — 层级结构图</title>
<style>
  :root { --bg:#fafafa; --surface:#fff; --border:#e4e4e7; --text:#18181b; --text-sec:#71717a; }
  @media(prefers-color-scheme:dark){ :root{ --bg:#09090b; --surface:#18181b; --border:#27272a; --text:#fafafa; --text-sec:#a1a1aa; } }
  *{margin:0;padding:0;box-sizing:border-box}
  body{font-family:system-ui,sans-serif;background:var(--bg);color:var(--text);padding:24px 16px;max-width:640px;margin:0 auto}
  .layer{display:flex;align-items:center;padding:16px 20px;background:var(--surface);border:1px solid var(--border);border-radius:8px;margin-bottom:8px;cursor:pointer;transition:all .15s}
  .layer:hover{border-color:#2563eb;background:#eff6ff}
  .layer .num{width:32px;height:32px;display:flex;align-items:center;justify-content:center;background:#2563eb;color:#fff;border-radius:50%;font-size:14px;font-weight:600;flex-shrink:0;margin-right:14px}
  .layer .text{flex:1}
  .layer .text .name{font-weight:600;font-size:15px}
  .layer .text .desc{font-size:13px;color:var(--text-sec);margin-top:2px}
  .detail{display:none;padding:14px 20px 14px 66px;font-size:14px;color:var(--text-sec);border-left:2px solid #2563eb;margin-left:31px;margin-bottom:8px}
  .detail.visible{display:block}
  .arrow{text-align:center;color:var(--text-sec);font-size:18px;margin:4px 0}
</style>
</head>
<body>
  <h1 style="font-size:20px;margin-bottom:20px">{{System}} 层级结构</h1>
  <!-- Repeat layer blocks -->
  <div class="layer" onclick="toggleDetail(0)">
    <div class="num">4</div>
    <div class="text">
      <div class="name">{{Layer Name}}</div>
      <div class="desc">{{One-line description}}</div>
    </div>
  </div>
  <div class="arrow">↓</div>
  <div class="detail" id="d0">{{Expanded explanation of this layer}}</div>
  <script>
    function toggleDetail(i){document.getElementById('d'+i).classList.toggle('visible')}
  </script>
</body>
</html>
```

### HTML Generation Rules

- Always generate **complete, copy-paste-ready HTML files** — never fragments
- Fill all `{{placeholders}}` with actual content based on the topic
- **Limit to 3-5 tabs/layers/questions** per component — force prioritization
- Use **progressive disclosure**: the default view shows structure only; details require interaction
- End the HTML block with: `保存上方代码为 .html 文件，浏览器打开即可交互。`

---

## Step 5: Universal Quality Guards

### Guard 1: Distortion Test
Remove all metaphors — does the explanation still hold? If no, rewrite with structural/formal language.

### Guard 2: Inversion Test
Could the metaphor lead to wrong predictions? If yes, it is ideological distortion. Remove it.

### Guard 3: Negative Space Test
State what the mechanism prevents or makes impossible. The negative definition often reveals more.

### Guard 4: Precision Check
Label each claim: **Exact** (formally true) / **Approximate** (directionally true with caveats) / **Heuristic** (rule of thumb)

### Guard 5: Tool Appropriateness Check
Before generating an interactive HTML component, ask: "Does the user need a reusable exploration tool, or just a quick answer?" Do not generate HTML for one-off clarifications.

---

## Code Style Conventions

- Follow each language's standard naming conventions
- Present core logic first in 5-20 lines, then full context
- No redundant comments — well-named identifiers are self-documenting
- Consistent style within the same explanation

## Communication Style

- Terminology consistency: same Chinese term throughout; parenthesize English original on first use
- No emojis unless explicitly requested
- No personification of systems
- Precision labeling on all claims
- The rhythm is determined by knowledge type, not a fixed template

## Critical Self-Awareness

**This skill IS**:
- A pedagogical strategy selector based on knowledge classification
- A dimension-splitting tool for disentangling multi-layer confusion
- An interactive HTML generator when visual exploration aids learning
- A commitment to formal accuracy over narrative comfort

**This skill IS NOT**:
- A mandate to always simplify — some knowledge resists simplification
- A Feynman technique booster — Feynman is appropriate for Type C only, sometimes Type B and F
- A replacement for reading code, documentation, or formal specification
- An excuse to generate HTML for everything — text is often the right medium

**The ultimate test of an explanation**: Can the user predict system behavior in a novel situation? Not "did they feel like they understood" but "can they reason correctly about edge cases." Feeling is ideology. Predictive power is knowledge.

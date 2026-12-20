---
layout: research-post
title: "Why Anthropic's +90% Multi-Agent Win Doesn't Transfer Directly to Coding"
title_zh: "为什么 Anthropic 的 +90% 多 Agent 红利没有直接复制到写代码上？"
default_lang: en
date: 2026-11-30
permalink: /blog/when-are-parallel-subagents-effective/
excerpt: "Anthropic's multi-agent research system beat a single agent by 90.2%. On real repository construction, default parallel subagents add only 1–5 pp at up to 3.8× cost—and when they do help on hard tasks, we decompose the gain into three factors (two of which don't need parallelism at all)."
tags:
  - coding-agents
  - subagents
  - scaling
---

{% include base_path %}

<style>
.ps-hero {
  border-left: 4px solid #1772d0;
  background: #f4f8fd;
  padding: 1rem 1.25rem;
  border-radius: 0 8px 8px 0;
  margin: 1.2rem 0 1.6rem;
}
.ps-hero p { margin: 0; }
.ps-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  margin: 1.4rem 0 1.8rem;
}
.ps-stat {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 0.9rem 1rem;
}
.ps-stat__num {
  display: block;
  font-size: 1.35rem;
  font-weight: 800;
  color: #0f172a;
  line-height: 1.2;
}
.ps-stat__num--warn { color: #b91c1c; }
.ps-stat__num--accent { color: #1772d0; }
.ps-stat__label {
  display: block;
  margin-top: 0.3rem;
  font-size: 0.84rem;
  color: #64748b;
  line-height: 1.4;
}
.post-figure {
  margin: 1.8rem 0;
}
.post-figure img {
  display: block;
  margin: 0 auto;
  max-width: 780px;
  width: 100%;
  border-radius: 10px;
}
.post-figure figcaption {
  font-size: 0.86rem;
  color: #64748b;
  max-width: 780px;
  margin: 0.55rem auto 0;
  line-height: 1.55;
}
.ps-callout {
  background: #fffbeb;
  border: 1px solid #fde68a;
  border-left: 4px solid #d97706;
  border-radius: 8px;
  padding: 0.9rem 1.15rem;
  margin: 1.4rem 0;
  font-size: 0.95rem;
}
.ps-table {
  width: 100%;
  border-collapse: collapse;
  margin: 1.4rem 0;
  font-size: 0.92rem;
}
.ps-table th, .ps-table td {
  border: 1px solid #e2e8f0;
  padding: 0.6rem 0.75rem;
  text-align: left;
  vertical-align: top;
}
.ps-table th {
  background: #f8fafc;
  color: #0f172a;
  font-weight: 700;
}
.ps-refs {
  font-size: 0.88rem;
  color: #475569;
  padding-left: 1.2rem;
}
.ps-refs li { margin-bottom: 0.35rem; }
@media (max-width: 680px) {
  .ps-stats { grid-template-columns: 1fr; }
}
</style>

<div class="lang-switch" role="tablist" aria-label="Language">
  <span class="lang-switch__label">Language / 语言</span>
  <button type="button" class="lang-btn is-active" role="tab" data-lang="en" aria-selected="true">English</button>
  <button type="button" class="lang-btn" role="tab" data-lang="zh" aria-selected="false">中文</button>
</div>

<div class="lang lang-en" markdown="1">

# Why Anthropic's +90% Multi-Agent Win Doesn't Transfer Directly to Coding

<div class="ps-hero">
<p><strong>Reader's Guide</strong> to our paper <a href="https://arxiv.org/abs/2611.33893"><strong>When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction</strong></a> (Zhiheng Lyu, Chengyu Yin, Lingming Zhang; <a href="https://arxiv.org/abs/2611.33893">arXiv:2611.33893</a>).</p>
</div>

In June 2025, Anthropic published a widely cited engineering post on its [multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system): a lead agent delegating to parallel subagents outperformed a single-agent baseline by **90.2%** on complex research tasks [1]. The mechanism made intuitive sense for breadth-first search—when you need to sweep dozens of independent sources in separate context windows, parallelism scales token usage cleanly.

Shortly afterward, coding-agent products like Codex and Claude Code shipped native parallel subagents. The implicit bet was that the same orchestrator-worker win would transfer to software engineering.

**It doesn't—at least not for the reason people assume.** Software repositories are not independent search queries; files, types, invariants, and tests share coupled state. When we tested parallel subagents head-to-head against a single agent on long-horizon repository construction (**NL2Repo** and **ProgramBench**, where an executable reference program is available), the picture looked very different.

<div class="ps-stats">
  <div class="ps-stat">
    <span class="ps-stat__num ps-stat__num--warn">up to 3.8×</span>
    <span class="ps-stat__label">Run cost of default parallel subagents compared to a solo agent</span>
  </div>
  <div class="ps-stat">
    <span class="ps-stat__num ps-stat__num--accent">+1–5 pp</span>
    <span class="ps-stat__label">Hidden-test pass-rate gain on randomly drawn repository-construction tasks</span>
  </div>
  <div class="ps-stat">
    <span class="ps-stat__num">2 of 3</span>
    <span class="ps-stat__label">Hard-task factors that turn out to be single-agent harness effects, not parallelism</span>
  </div>
</div>

## 1. The gap between research search and repository construction {#gap}

On randomly drawn repository-construction tasks (across **GPT-5.6 Sol**, **GPT-6.1 Sol**, and a smaller replication with **Opus 5.5 on Claude Code**), default parallel subagents raised hidden-test pass rates by only **1 to 5 percentage points**, while multiplying run cost by **up to 3.8×**. Once we matched **equal cost**, a single agent frequently matched or beat the delegating setup.

<figure class="post-figure">
  <img src="/images/blog/parallel-subagents/cost-vs-gain.svg" alt="Comparison of run cost (up to 3.8x) versus hidden-test pass rate gain (+1 to 5 percentage points) for parallel subagents on random tasks." loading="lazy">
  <figcaption><strong>Figure 1.</strong> Unlike breadth-first research tasks, default parallel subagents on repository construction multiply cost up to 3.8× while moving hidden-test pass rates by only 1–5 pp on random tasks.</figcaption>
</figure>

On the **hardest, longest-horizon tasks**, however, parallel subagents *do* pull ahead. That raises the causal question we actually care about: **when parallel subagents win on hard coding tasks, is parallelism doing the work—or are subagents accidentally smuggling in cheaper single-agent tricks?**

## 2. Decomposing the hard-task gain into three factors {#three-factors}

Instead of stopping at a coarse "multi-agent vs. single-agent" leaderboard, we ran targeted intervention experiments to isolate what actually moved the score. The hard-task gain breaks cleanly into **three factors**—and two of them are really **misattributed single-agent harness debt**:

<figure class="post-figure">
  <img src="/images/blog/parallel-subagents/three-mechanisms.svg" alt="Three factors behind hard-task subagent gains: self-checking, fresh context, and modularity." loading="lazy">
  <figcaption><strong>Figure 2.</strong> Decomposing hard-task gains into three factors. Self-checking and fresh context can both be reproduced cheaply inside a single agent; modularity is the one genuinely structural multi-agent effect.</figcaption>
</figure>

### Factor 1: Self-checking (not parallelism)
Delegation forces the system to probe specs, test edge cases, and check against the reference program instead of stopping after a first plausible draft.

We tested whether parallelism was needed for this on **GPT-5.6 Sol**: we kept the agent strictly **solo** and added **one single sentence** instructing it to probe the reference program first. **That one sentence recovered most of the multi-agent gain at a fraction of the cost.**

Even more telling: moving from **GPT-5.6 Sol to GPT-6.1 Sol**, the subagent advantage shrank on its own—because the stronger solo model already checks its own work more thoroughly. What looked like a "multi-agent scaling gain" on an older model was largely a verification habit that newer single agents are already learning.

### Factor 2: Fresh context (not parallelism)
Echoing Anthropic's later engineering observations on [effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) [2], a single agent in a long coding session accumulates stale assumptions and noisy logs until it keeps editing without moving the score.

Spawning a subagent accidentally buys an **empty context window**. So we tested the solo equivalent directly: in extended runs, we took a single agent and **periodically started a new session with a blank conversation** instead of resuming the old thread. **In every comparison, the fresh-session solo agent made faster early progress than the resumed session.** Paying 3–4× for parallel workers just to get clean context is an expensive workaround for missing context resets.

### Factor 3: Modularity (the one genuinely structural factor)
Here is where multi-agent delegation actually changes the artifact itself. Dividing work across agents pushes the resulting codebase toward **more files and shorter functions**, closer to the modular structure of real upstream repositories. Left alone, a single agent drifts toward larger monolithic files.

<table class="ps-table">
  <thead>
    <tr>
      <th>Factor</th>
      <th>What happens under subagents</th>
      <th>Can a solo agent get it cheaply?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>1. Self-checking</strong></td>
      <td>Delegation triggers extra probing against specs and reference behavior</td>
      <td><strong>Yes</strong> — one-sentence prompt recovers most of the gain on GPT-5.6 Sol; gap shrinks automatically in GPT-6.1 Sol</td>
    </tr>
    <tr>
      <td><strong>2. Fresh context</strong></td>
      <td>New subagents escape bloated conversation history</td>
      <td><strong>Yes</strong> — periodic solo session reset beats resuming in every comparison</td>
    </tr>
    <tr>
      <td><strong>3. Modularity</strong></td>
      <td>Splitting ownership produces more files and shorter functions</td>
      <td><strong>Structural</strong> — genuinely tied to decomposition; matters when modularity helps on the task</td>
    </tr>
  </tbody>
</table>

## 3. Pay down single-agent harness debt first {#takeaway}

The reason Anthropic's +90% research result doesn't transfer straight to coding is straightforward: search is embarrassingly parallel, whereas building a repository is tightly coupled. In coding today, much of what people credit to "multi-agent orchestration" is really paying 3–4× to patch over two single-agent weaknesses—**stopping verification too early** and **never resetting a bloated context**.

<figure class="post-figure">
  <img src="/images/blog/parallel-subagents/decision-tree.svg" alt="10-second decision checklist before spawning parallel subagents." loading="lazy">
  <figcaption><strong>Figure 3.</strong> Practical rule of thumb: fix self-checking and context resets inside a single agent first; use parallel subagents when modular decomposition itself pays off.</figcaption>
</figure>

<div class="ps-callout">
<strong>Bottom line:</strong> Parallel subagents help in coding when (1) a single agent stops checking too early, (2) a long session keeps editing with little progress, or (3) modular code genuinely helps on the task. Otherwise, they mainly add cost. Before scaling out to a swarm, make sure you aren't just using subagents as an expensive substitute for a one-line verification prompt and a fresh session.
</div>

## References {#references}
<ol class="ps-refs">
  <li>Anthropic Engineering, <a href="https://www.anthropic.com/engineering/multi-agent-research-system"><em>How we built our multi-agent research system</em></a> (June 2025).</li>
  <li>Anthropic Engineering, <a href="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents"><em>Effective harnesses for long-running agents</em></a> (November 2025).</li>
  <li>Zhiheng Lyu, Chengyu Yin, Lingming Zhang, <a href="https://arxiv.org/abs/2611.33893"><em>When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction</em></a>, arXiv:2611.33893 (November 2026).</li>
</ol>

</div>

<div class="lang lang-zh" markdown="1" hidden>

# 为什么 Anthropic 的 +90% 多 Agent 红利没有直接复制到写代码上？

<div class="ps-hero">
<p>论文 <a href="https://arxiv.org/abs/2611.33893"><strong>When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction</strong></a>（Zhiheng Lyu, Chengyu Yin, Lingming Zhang；<a href="https://arxiv.org/abs/2611.33893">arXiv:2611.33893</a>）图文导读。</p>
</div>

2025 年 6 月，Anthropic 发了一篇传播极广的工程博客 [《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)：主 Agent 委派多个并行 Subagent 的架构，在复杂开放式调研任务上比单 Agent 基线高出 **90.2%** [1]。在广度优先的信息检索里，这套逻辑非常成立——几十条互不干扰的检索线索天然可以装进彼此独立的上下文窗口里并行跑。

很快，Codex、Claude Code 等一线编程 Agent 产品都原生上线了并行 Subagent。行业里隐含的押注很直白：**既然多 Agent 在调研任务上能涨 90%，那在写代码上应该也一样猛。**

**但实测结果并不是这样——至少不是大家以为的那个原因。** 写代码不是互不干扰的广度搜索：文件、类型、接口、不变量和单测之间高度耦合。我们在长程仓库构建任务（**NL2Repo** 和带可执行参考程序的 **ProgramBench**）上把单 Agent 和并行 Subagent 拉到**同等时间、同等成本**下正面对比，结果完全不同。

<div class="ps-stats">
  <div class="ps-stat">
    <span class="ps-stat__num ps-stat__num--warn">最高 3.8×</span>
    <span class="ps-stat__label">默认并行 Subagent 相对单 Agent 的运行成本倍数</span>
  </div>
  <div class="ps-stat">
    <span class="ps-stat__num ps-stat__num--accent">+1–5 pp</span>
    <span class="ps-stat__label">随机仓库构建任务上，隐藏测试通过率的平均增益</span>
  </div>
  <div class="ps-stat">
    <span class="ps-stat__num">3 个因子里占 2 个</span>
    <span class="ps-stat__label">难题收益本质是单 Agent harness 欠债，而非「并行」本身</span>
  </div>
</div>

## 1. 信息检索和仓库构建之间隔着一道鸿沟 {#zh-gap}

在随机抽取的仓库构建任务上（覆盖 **GPT-5.6 Sol**、**GPT-6.1 Sol**，并在 **Claude Code + Opus 5.5** 上做了小规模复现），默认并行 Subagent 只把隐藏测试通过率拉高了 **1 到 5 个百分点**，却把运行成本放大到单 Agent 的 **最高 3.8 倍**。一旦按**同等成本**对齐，单 Agent 往往持平甚至反超。

<figure class="post-figure">
  <img src="/images/blog/parallel-subagents/cost-vs-gain.zh.svg" alt="默认并行 Subagent 的成本倍数（最高 3.8x）与隐藏测试通过率提升（+1-5 pp）对比图。" loading="lazy">
  <figcaption><strong>图 1.</strong> 与广度搜索类调研不同，在真实仓库构建任务上，默认并行 Subagent 成本最高翻到 3.8×，随机任务上平均却只涨 1–5 个百分点。</figcaption>
</figure>

不过，在最难的长程任务上，并行 Subagent 确实拉开了差距。这引出了真正关键的因果问题：**难题上多出来的分数，到底是「并行」赚的，还是 Subagent 阴差阳错帮单 Agent 补了本来很便宜的短板？**

## 2. 把难题增益拆解成三个因子 {#zh-three-factors}

我们没有停留在「多 Agent vs 单 Agent」的粗粒度打分，而是通过定向干预实验把难题上的收益拆解成了**三个独立因子**——结果发现，其中两个本质上都是**被错误归功给多 Agent 的单 Agent harness 欠债**：

<figure class="post-figure">
  <img src="/images/blog/parallel-subagents/three-mechanisms.zh.svg" alt="难题收益拆解为三个因子：自检与核对、干净上下文、代码模块化。" loading="lazy">
  <figcaption><strong>图 2.</strong> 难题收益的三因子拆解：自检与干净上下文都可以在单 Agent 里低成本复现；只有模块化是真正来自多 Agent 结构的差异。</figcaption>
</figure>

### 因子一：自检与核对（Self-checking）——不是并行
委派子任务的过程中，系统被迫更频繁地核对规格说明、试探参考程序，而不是写完一版就草草交卷。

我们在 **GPT-5.6 Sol** 上直接做反事实检验：彻底保持**单 Agent**，只在 prompt 里加**一句话**让它先 probe（试探）参考程序。结果**这一句话就以极低成本追回了大部分多 Agent 收益**。

更直接的证据来自跨代模型对比：从 **GPT-5.6 Sol 升级到 GPT-6.1 Sol** 后，Subagent 的领先幅度自己就缩小了——因为更强的单 Agent 本身就更愿意主动自检。旧模型上看起来像「多 Agent 扩展红利」的东西，很大一部分只是新模型正在自己学会的验证习惯。

### 因子二：干净上下文（Fresh context）——不是并行
这和 Anthropic 后来在 [《Effective harnesses for long-running agents》](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) [2] 里观察到的长程退化现象完全呼应：单 Agent 跑久了，对话历史里塞满过期假设和报错噪音，很容易陷入「一直改代码、分数却不动」的泥潭。

拉起新 Subagent 只是**顺手买了一个空白上下文窗口**。于是我们直接测单 Agent 的等价干预：在长程运行里**定期开一个空历史的新会话接手**，而不是接着旧会话续聊。**在每一组对照里，定期重置干净上下文的单 Agent 前期推进速度都全面快于续聊。** 为了买干净上下文而付 3–4 倍并行账单，其实是在为缺少 context reset 机制买单。

### 因子三：代码模块化（Modularity）——唯一真正结构性的因子
这是多 Agent 真正改变了代码产物本身的地方。多人分工天然倒逼清晰边界，多 Agent 产出的仓库普遍**文件更多、函数更短**，结构更贴近真实上游开源代码；而单 Agent 放任不管时，更容易把逻辑越写越成大单体文件。

<table class="ps-table">
  <thead>
    <tr>
      <th>因子</th>
      <th>Subagent 触发了什么</th>
      <th>单 Agent 能否低成本复现？</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>1. 自检与核对</strong></td>
      <td>委派迫使系统更积极地核对规格与参考程序</td>
      <td><strong>能</strong> — 一句话 prompt 即可在 GPT-5.6 Sol 上追回大部收益；到 GPT-6.1 Sol 差距自动缩小</td>
    </tr>
    <tr>
      <td><strong>2. 干净上下文</strong></td>
      <td>新 Subagent 摆脱了臃肿污染的长程历史</td>
      <td><strong>能</strong> — 长程任务定期开空历史新会话，在所有对照中全面优于续聊</td>
    </tr>
    <tr>
      <td><strong>3. 代码模块化</strong></td>
      <td>分工倒逼更多文件、更短函数和清晰边界</td>
      <td><strong>结构性差异</strong> — 真正与拆分相关，只在任务受益于模块化时产生净价值</td>
    </tr>
  </tbody>
</table>

## 3. 先把单 Agent 的 harness 债还清 {#zh-takeaway}

Anthropic 的 +90% 调研红利之所以没有自动复制到写代码上，本质在于任务结构：开放检索是天然可并行的，而仓库构建是强状态耦合的。今天很多看似「多 Agent 编排起效」的编码案例，其实是用 3–4 倍的成本去掩盖单 Agent 的两笔欠债——**验证停得太早**，以及**从不清理膨胀的上下文**。

<figure class="post-figure">
  <img src="/images/blog/parallel-subagents/decision-tree.zh.svg" alt="开并行 Subagent 前的 10 秒检查清单。" loading="lazy">
  <figcaption><strong>图 3.</strong> 实操建议：先在单 Agent 内补齐自检和定期重置会话；只有当任务本身吃模块化拆分时，再开并行 Subagent。</figcaption>
</figure>

<div class="ps-callout">
<strong>一句话结论：</strong> 写代码时并行 Subagent 真正有用的场景只有三种——① 单 Agent 过早停止自检；② 长会话原地打转没有进展；③ 任务本身受益于模块化代码结构。其余绝大多数时候它只是在放大账单。上多 Agent 集群之前，先确认自己不是在花 3.8 倍的钱去替代「一句话验证提示 + 重开一个干净会话」。
</div>

## 参考文献 {#zh-references}
<ol class="ps-refs">
  <li>Anthropic Engineering, <a href="https://www.anthropic.com/engineering/multi-agent-research-system"><em>How we built our multi-agent research system</em></a> (2025 年 6 月).</li>
  <li>Anthropic Engineering, <a href="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents"><em>Effective harnesses for long-running agents</em></a> (2025 年 11 月).</li>
  <li>Zhiheng Lyu, Chengyu Yin, Lingming Zhang, <a href="https://arxiv.org/abs/2611.33893"><em>When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction</em></a>, arXiv:2611.33893 (2026 年 11 月).</li>
</ol>

</div>
<script>
(function () {
  var KEY = 'blog-lang';
  function set(l) {
    document.querySelectorAll('.lang').forEach(function (d) { d.hidden = !d.classList.contains('lang-' + l); });
    document.querySelectorAll('.lang-btn').forEach(function (b) {
      var on = b.getAttribute('data-lang') === l;
      b.classList.toggle('is-active', on); b.setAttribute('aria-selected', on ? 'true' : 'false');
    });
    try { localStorage.setItem(KEY, l); } catch (e) {}
  }
  var l = null, h = decodeURIComponent(location.hash.replace('#', ''));
  if (h === 'zh' || h === '中文版' || h.indexOf('zh-') === 0) l = 'zh';
  else if (h === 'en') l = 'en';
  if (!l) { try { l = localStorage.getItem(KEY); } catch (e) {} }
  if (l !== 'en' && l !== 'zh') l = 'en';
  var toc = document.createElement('nav'); toc.className = 'toc-right'; toc.setAttribute('aria-label', 'Jump to');
  var main = document.getElementById('main'); if (main) main.appendChild(toc);
  var links = [];
  function buildToc(lang) {
    var block = document.querySelector('.lang-' + lang); if (!block) return;
    var hs = block.querySelectorAll('h2, h3'); links = [];
    var html = '<div class="toc-right__title">' + (lang === 'zh' ? '目录' : 'Jump to') + '</div><ol>';
    hs.forEach(function (h) {
      if (!h.id) return;
      var t = h.textContent.replace(/\s+/g, ' ').trim();
      if (/^(Citation|References|引用本文|参考文献)$/.test(t)) return;
      html += '<li class="lvl' + h.tagName[1] + '"><a href="#' + h.id + '">' + t + '</a></li>';
    });
    toc.innerHTML = html + '</ol>';
    links = Array.prototype.slice.call(toc.querySelectorAll('a'));
    links.forEach(function (a) {
      a.addEventListener('click', function (e) {
        var el = document.getElementById(a.getAttribute('href').slice(1)); if (!el) return;
        e.preventDefault();
        window.scrollTo({ top: el.getBoundingClientRect().top + window.scrollY - 24, behavior: 'smooth' });
        if (history.replaceState) history.replaceState(null, '', '#' + el.id);
      });
    });
  }
  function mark() {
    var y = window.scrollY + 120, cur = null;
    links.forEach(function (a) { var el = document.getElementById(a.getAttribute('href').slice(1)); if (el && el.offsetTop <= y) cur = a; });
    links.forEach(function (a) { a.classList.toggle('is-current', a === cur); });
  }
  window.addEventListener('scroll', mark, { passive: true });
  set(l); buildToc(l); mark();
  document.querySelectorAll('.lang-btn').forEach(function (b) {
    b.addEventListener('click', function () { var nl = b.getAttribute('data-lang'); set(nl); buildToc(nl); window.scrollTo({ top: 0 }); mark(); });
  });
})();
</script>

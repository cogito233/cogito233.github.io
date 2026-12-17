---
title: "Beyond Pass/Fail Coding Benchmarks"
date: 2026-12-16
permalink: /blog/why-we-built-endlessperf/
excerpt: "Pass/fail coding benchmarks cap out once a patch passes unit tests. Real software optimization has no ceiling: each rewrite exposes the next bottleneck, and gains compound across rounds."
tags:
  - agents
  - benchmarks
  - systems
  - performance
  - essays
classes:
  - wide
  - bilingual
---

{% include base_path %}

<style>
.draft-note {
  border-left: 4px solid #e8a33d;
  background: #fdf6ea;
  padding: 0.65rem 1rem;
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
  border-radius: 0 6px 6px 0;
}
.ps-hero {
  border-left: 4px solid #2F6DB5;
  background: #f4f8fd;
  padding: 0.95rem 1.2rem;
  border-radius: 0 8px 8px 0;
  margin: 1.1rem 0 1.5rem;
  line-height: 1.7;
}
.ps-hero p { margin: 0; }
.post-figure {
  margin: 1.7rem 0;
}
.post-figure img {
  display: block;
  margin: 0 auto;
  max-width: 780px;
  width: 100%;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  background: #fff;
}
.post-figure--compact img {
  max-width: 460px;
}
.post-figure--medium img {
  max-width: 520px;
}
.post-figure figcaption {
  font-size: 0.86rem;
  color: #57606a;
  max-width: 780px;
  margin: 0.55rem auto 0;
  line-height: 1.6;
}
.post-figure--compact figcaption {
  max-width: 520px;
  text-align: left;
}
.post-figure--medium figcaption {
  max-width: 560px;
  text-align: left;
}
.ps-callout {
  background: #ecfdf3;
  border: 1px solid #86d5a9;
  border-left: 4px solid #1b7f4c;
  border-radius: 8px;
  padding: 0.9rem 1.15rem;
  margin: 1.35rem 0;
  font-size: 0.96rem;
  line-height: 1.65;
}
.ps-note {
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-left: 4px solid #64748b;
  border-radius: 8px;
  padding: 0.85rem 1.1rem;
  margin: 1.4rem 0;
  font-size: 0.92rem;
  line-height: 1.6;
  color: #334155;
}
</style>

<div class="lang-switch" role="tablist" aria-label="Language">
  <span class="lang-switch__label">Language / 语言</span>
  <button type="button" class="lang-btn is-active" role="tab" data-lang="zh" aria-selected="true">中文</button>
  <button type="button" class="lang-btn" role="tab" data-lang="en" aria-selected="false">English</button>
</div>

<div class="lang lang-zh" markdown="1">

# 当 SWE-bench 饱和之后，代码性能的“串行复利”


过去几个月，我们一直在做 [EndlessPerf](https://tychoresearch.github.io/endlessperf/)，一个覆盖 9 种语言、46 个真实开源项目的代码性能优化基准。

想做这件事的原因很简单。现在 SWE-bench 这类“过单测就算做对”的榜单越来越快见顶了。顶级模型做到 80%–90% 之后，剩下丢的分大多是环境抖动、需求没写清，或者评测框架的小毛病。二元过/不过（pass/fail）只能测出模型能不能**一次性把题做对**——补丁一过测试，任务就结束了，最高就是 100 分。

<div class="ps-hero" markdown="1">
真实的代码优化没有满分线。只要对外行为完全一致，这一轮改完数据结构或算法，下一轮就会把原本藏在下面的新瓶颈露出来，让模型继续往上叠——也就是<strong>串行复利</strong>。把 100 分的天花板拆掉之后，各家 Coding Agent 写代码的风格、肯花多少轮去挖、以及在哪种边界上容易翻车，一眼就能看清。
</div>

## 一、怎么测才算靠谱：裸机跑分与冻结差分 Fuzz {#sec1-zh}

EndlessPerf 1.0 挑了 46 个成熟的开源仓库，覆盖 C、C++、C#、Go、Java、JavaScript、Kotlin、Rust、TypeScript 九种语言，分成 34 道库级 API 任务和 12 道完整的端到端服务任务。每道题都对应一条当年真实合入主干的人类性能优化 PR。

计分方式很直观：我们把人类维护者 PR 的加速比记作 **1,000 分**（Human-Fixed = 1,000，代表人类加速比的 1.0×）。如果一个模型拿到 1,900 分，意思就是它在 46 个仓库上的几何平均加速比做到了人类补丁的 1.9 倍。如果补丁没过测试、报错或者没改代码，就按优化前的原始基线 1.0× 计分（46 题整体未优化基线为 200.0 分）。

<div class="ps-callout" markdown="1">
<strong>跑赢人类维护者的补丁长什么样？</strong>在 Java 压缩库 <code>Apache Commons Compress</code> 里，LZ4 收尾匹配阶段原本要扫一整块 64 KiB 的历史窗口，人类维护者的 PR 通过缓存每块字面量长度提了速。Claude Fable 5.2 直接推导出收尾阶段只有最后 <strong>15 字节</strong>可能命中，干脆删掉了整块 64 KiB 窗口扫描并重写匹配循环。输出逐字节完全一致，速度是人类维护者补丁的 <strong>6.6 倍</strong>。
</div>

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig1_leaderboard_hero.png" alt="EndlessPerf 1.0 Leaderboard and Best-of-19 Ceiling">
  <figcaption><strong>图 1：</strong>EndlessPerf 1.0 总榜（19 个系统，46 个开源仓库，Human-Fixed = 1,000）。已经有 16 个系统跑赢了人类 PR，但把每道题最高分拼起来的 Best-of-19（2,604 分）仍然比第一名高出 33%。</figcaption>
</figure>

不设分数上限，就必须把计时和正确性卡死。我们把所有补丁放到物理裸机的独立 AMD EPYC 核心上，用隐藏负载做 A/B 配对测速，并且校验实际输出。更重要的是，补丁过完仓库单测和隐藏检查后，还要过一道**冻结差分模糊测试（Frozen Differential Fuzzing）**：把优化前的 Base 版本当作唯一标准答案，跑同一份冻结的随机输入语料，全程不用 LLM 当裁判。

这道门禁抓出了不少真问题。在单测全过的补丁里，它一共拦下了 **39 个静默语义 Bug**：33 个来自 19 个模型，另外 **6 个竟然来自当年已经合入主干的人类 PR**（其中 5 个后来被上游维护者发补丁修掉了）。在榜单上，Grok 4.6 因为踩了 6 次 Fuzz 失败直接从第 6 名掉到第 13 名；而 Claude Fable 5.2、Claude Opus 5.5 和 GPT-6.1 Sol 在全部 46 题上都做到了 **0 次 Fuzz 失败**。

<figure class="post-figure post-figure--compact">
  <img src="{{ base_path }}/images/blog/endlessperf/fig3_frozen_fuzz_gate.png" alt="Frozen Differential Fuzzing Gate Audit">
  <figcaption><strong>图 2：</strong>以优化前 Base 为参照的冻结差分 Fuzz 门禁。在单测全过的补丁里共抓出 39 个静默语义 Bug（模型 33 个、人类 PR 6 个），专门拦住那些改快了却把边界条件改坏的激进补丁。</figcaption>
</figure>

## 二、19 个系统看下来：工程性格、优化纵深与成本 {#sec2-zh}

把 19 个系统在 46 个仓库里写的 Diff 逐题翻完，各家模型写代码的“性格”差异比总分本身更明显：

- **Anthropic（Claude Fable 5.2、Claude Opus 5.5）** 喜欢大改架构和数据结构。Claude Fable 5.2 以 **1,956.6 分**排第一（46/46 全过、0 次 Fuzz 失败），在 API 和端到端两条赛道都排第 2。
- **OpenAI（GPT-6.3 Astra、GPT-6.1 Sol）** 更偏精准、稳妥的局部热点改造。GPT-6.3 Astra 拿下 API 赛道第 1 和总榜第 2（**1,853.5 分**，45/46 通过，仅 1 次 Fuzz 失败），但到了端到端服务赛道掉到第 5。GPT-6.1 Sol 单题只花 **$0.84**，却做到 46/46 全过、0 次 Fuzz 失败。
- **Google（Gemini 4 Neon*，Antigravity CLI xhigh）** 端到端爆发力很强，直接拿了端到端第 1（通过题均值高达 **2,375 分**），但 API 赛道排第 5，且有 3 次 Fuzz 失败，总分 **1,629.2**。

把全部 19 个系统离 Best-of-19（2,604.2 分）的对数差距拆开看：**71% 的上升空间都留在“已经过测试、但还能继续挖深”的补丁上**，前两名（Claude Fable 5.2 和 GPT-6.3 Astra）这一比例更是高达 **90.1%**（其中 81.2% 的补丁速度已经跑赢人类 PR）。顶级模型之间真正拉开差距的，是能不能接着往下挖，而不是能不能把单测跑通。

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig5_headroom_tracks.png" alt="Headroom Decomposition and API-vs-E2E Track Profiles">
  <figcaption><strong>图 3：</strong>左图：离 Best-of-19 的剩余空间里，全部 19 系统有 71%、前两名有 90.1% 来自已经通过测试但改得不够深的补丁。右图：拆成 34 道 API 任务和 12 道端到端任务后（Kendall τ = 0.57），GPT-6.3 Astra 和 Gemini 4 Neon 的擅长方向正好相反。</figcaption>
</figure>

把单题 API 成本画出来看，18 个有公开挂牌价的系统走出了一条很陡的 **6 点帕累托前沿**：DeepSeek V4.1 Flash (1017)（$0.12/题）→ GPT-6.1 Terra（$0.23）→ GPT-6.1 Sol（$0.84）→ Claude Opus 5.5（$2.32）→ GPT-6.3 Astra（$4.88）→ Claude Fable 5.2（$12.43）。从性价比很高的 GPT-6.1 Sol 往上爬到第一名 Claude Fable 5.2，多拿 **+26%** 的速度，单题成本要翻 **15 倍**。

<figure class="post-figure post-figure--medium">
  <img src="{{ base_path }}/images/blog/endlessperf/fig4_cost_pareto.png" alt="Cost vs EndlessPerf Score Pareto Frontier">
  <figcaption><strong>图 4：</strong>18 个公开定价系统的单题成本与得分帕累托前沿（横轴为对数坐标）。实心点为 6 个前沿模型；完整的 19 系统轮数与成本明细表放在论文附录与在线榜单。</figcaption>
</figure>

## 三、多轮串行迭代与代理指标对齐 {#sec3-zh}

为了搞清楚多花测试时算力到底怎么花最值，我们做了一组对照实验：在同样算力下，对比 **5 轮串行迭代** 和 **5 次独立并行重启**，并且分别测了**盲测**（只看可见测试）和 **+Hidden**（直接给模型看隐藏评测负载）。

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig6_iterative_depth.png" alt="Serial Refinement vs Parallel Restarts and Goodhart Proxy Drift">
  <figcaption><strong>图 5：</strong>左图：同等算力下，5 轮串行迭代明显好过 5 次并行重启，而且盲测 Opus（1,517，0 次 Fuzz 失败）反超可见隐藏负载的 +Hidden Opus（1,481 标准 / 1,049 含 3 次 Fuzz 失败）。右图：16 组模型-任务对里有 13 组在可见测试上提速比隐藏负载高得多。</figcaption>
</figure>

结果有三个挺有意思的现象：

1. **串行接力比并行抽卡强。** 同等算力下，两大家族都是 5 轮串行稳赢 5 次并行（Claude Opus 5.5：**1,517 vs. 1,250**；GPT-6.1 Sol：**1,249 vs. 1,179**）。并行抽卡最多碰巧撞对一个热点，串行才能让第 2 轮踩在第 1 轮改好的结构上继续往下挖。
2. **多轮深挖很容易把可见测试“刷过拟合”。** 16 组模型-任务对里，有 **13 组**可见 proxy 的加速比明显高于隐藏负载。比如在 `PdfPig` 上，可见测试快了 4× 以上，隐藏负载只快了 2×；在 `regex` 和 `kotlinx` 上，可见测试快了快 2×，隐藏负载几乎没涨。没有隐藏负载把关，模型跑久了很容易变成面向评测脚本调优。
3. **盲测 Opus 居然赢了可见隐藏负载的 +Hidden Opus——连边界都更稳。** 看到隐藏负载帮了 GPT-6.1 Sol（1,249 → 1,373，全程 0 次 Fuzz 失败），它拿着线索把局部热点扣得更细；但对 Claude Opus 5.5 反而帮了倒忙——**盲测 5 轮（1,517，0 次 Fuzz 失败）不仅在标准测速上赢了 +Hidden 版（1,481），在统一的冻结差分 Fuzz 门禁下，+Hidden 版还爆出 3 次边界回归，分数直接跌到 1,049**。看不到隐藏用例时，Opus 被迫从整体算法入手大改，泛化很好；一旦看到了具体输入，它反而把精力拆散去照顾个别用例，既慢又容易改坏边界。

## 四、EndlessPerf 1.1 Preview：当 100 轮不够用，以及为什么我们叫它 Endless {#sec4-zh}

先用一句话解释什么是**预算锚定（Prompt Anchoring）**：就是在 Prompt 里明确告诉模型“你有 N 步预算，请在用完前主动收尾”，而不是只让它“尽可能优化”。

当初定 EndlessPerf 1.0 时，我们在 Prompt 里统一给了 **100 步锚定**。像 Claude Sonnet 5.5（中位 11 轮）、GPT-6.3 Astra（61 轮）、Claude Fable 5.2（73 轮）几十轮就收工了；但对于 **MiniMax-M4、GLM-5.3、Grok 4.7** 这类擅长多轮深挖的模型，100 轮根本改不完、大量撞帽。

于是我们开启了 **EndlessPerf 1.1 Preview**（500–2,000 轮），结果呈现出两条很直白的主线：

1. **把锚定放宽到 500 步，收益极其惊人：** **MiniMax-M4（500 步预算锚定）** 全部 46 题均需超 100 轮（最小 124、中位 **257**、最大 411 轮，0% 撞帽），分数直接从 100 轮快照的 **893.9** 冲到 **1,615.6**（+80.7%，42/46 通过，单题 $4.27），追平海外前沿 1.0 水准。另一端的 **GPT-6.3 Astra** 则非常省 token，即使无锚定也仅中位 61 轮主动收尾（0% 撞帽）。

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig7_minimax_long_horizon_jump.png" alt="MiniMax-M4 Jumps From #17 (100T) Into the Frontier Tier (500T)">
  <figcaption><strong>图 6：</strong>EndlessPerf 1.1 长程跃升。左图：给出 500 步预算锚定后，MiniMax-M4 从 #17（894）直接冲到 1,616（+80.7%，42/46 通过），插进海外前沿第一梯队；右图：46 题分轮次深度跃升与稳健收口曲线。</figcaption>
</figure>
2. **拿掉锚定、只让模型“尽可能优化”时，连最强模型都停不下来：** 在 **Claude Fable 5.2、DeepSeek V4.1 Flash (1214) 甚至去锚定的 MiniMax-M4** 上，我们都看到了同一现象——每百轮裸机切片显示核心提速集中在 `t100 → t200`，到 `t300–t400` 收益已基本走平；但在上下文自动压缩（Auto-Compact）消除上下文墙后，模型并不会主动停手（比如 Fable 5.2 在 `jq` 第 `180–422` 轮发了 225 次 Bash、甚至用 `objdump` 反汇编 glibc 和连跑 21 轮私有 A/B 微基准，却只对仓库做了 1 次 Edit 直到 5 小时超时；DeepSeek-1214 续跑 2,000 轮已在 `jq` 挖过 1,600 轮；去锚定的 MiniMax-M4 在 `fmt` 上也撞了超时）。反过来，**GLM-5.4** 在无锚定 500 轮下反复震荡掉到 **662.6**，加上 **500 步锚定**后前 7 题立刻有 **5/7 主动收尾**（49–444 轮）。

说不清这算不算 Bad Pattern，但它非常真实——**某种意义上，这也是我们把它叫做 Endless 的原因**：优化没有尽头，所以 1.1 我们明确建议采用 **`500 步预算锚定 + 2,000 步兜底上限 + 强制披露轮数与成本`**。完整轨迹时间线与锚定对照见 [EndlessPerf 1.1 专题页](https://tychoresearch.github.io/endlessperf/long-horizon.html)。

## 五、一点坦白和下一步 {#sec5-zh}

人工复核最高分补丁时，我们碰到一个很现实的问题：**跑得快，不代表上游维护者愿意合进代码库**。

在 Java 工具库 `commons-lang` 上，Grok 4.7 写出了一个 **5.93×** 加速的线性时间解析器，单测、隐藏负载和冻结差分 Fuzz 全都过了——但它通过反射调了 Java 内部的 `sun.misc.Unsafe`，直接读写 `java.base` 的私有字段。这种补丁 Apache 社区几乎不可能收。怎么在裸机速度之外，把代码的可维护性和可合入性也量出来，是我们接下来在 EndlessPerf 2.0 里想解决的事。

<div class="ps-note" markdown="1">
<strong>说明：</strong>MiniMax 相关评测使用了 MiniMax 团队提供的免费 API 额度。所有厂商均未参与出题、框架或计分，全部模型都在同一套 AMD 裸机与冻结差分 Fuzz 门禁上独立测完。<br>
想看全部 46 个仓库的逐题模型 Diff、完整效率表或技术报告，可以直接访问 <a href="https://tychoresearch.github.io/endlessperf/">tychoresearch.github.io/endlessperf</a>。
</div>

</div>

<div class="lang lang-en" markdown="1" style="display:none;">

# Beyond Pass/Fail Coding Benchmarks


For the past few months, we have been building [EndlessPerf](https://tychoresearch.github.io/endlessperf/), an uncapped code-optimization benchmark across 46 production open-source repositories in 9 languages.

The motivation is simple. Pass/fail coding benchmarks like SWE-bench are running out of headroom. Once top models hit 80–90%, most remaining failures come from flaky tests, underspecified issues, or harness quirks. Binary pass/fail measures *one-shot completion*: the moment a patch passes unit tests, the task ends and the score caps at 100%.

<div class="ps-hero" markdown="1">
Real performance engineering has no ceiling. As long as external behavior stays identical, every algorithmic or data-structure rewrite uncovers the next bottleneck that was hidden one round earlier. <strong>Gains compound across serial rounds.</strong> Remove the 100% cap, and you immediately see how frontier coding agents differ—in how they edit code, how long they keep digging, and where they break.
</div>

## 1. Bare-Metal Timing and Frozen Differential Fuzzing {#sec1-en}

EndlessPerf 1.0 covers 46 mature repositories across 9 languages (C, C++, C#, Go, Java, JavaScript, Kotlin, Rust, and TypeScript), split into 34 API-level library tasks and 12 end-to-end service tasks. Each task starts from the parent commit of a real performance PR merged by the repository's maintainers.

We normalize the merged human PR's speedup to **1,000** (Human-Fixed = 1,000, i.e., 1.0× human speedup). A score of 1,900 means a geometric-mean speedup of 1.9× over the human PR across all 46 repositories. Failed, invalid, or empty patches fall back to the unoptimized 1.0× baseline (overall unoptimized Base = 200.0).

<div class="ps-callout" markdown="1">
<strong>What does a beyond-human patch look like?</strong> In the Java compression library <code>Apache Commons Compress</code>, the LZ4 tail-matching loop scanned a 64 KiB history window; the maintainer's PR sped it up by caching per-block literal lengths. Claude Fable 5.2 proved that only the last <strong>15 bytes</strong> can ever match in that tail phase, deleted the 64 KiB window scan, and rewrote the loop—running <strong>6.6× faster</strong> than the maintainer's patch with byte-identical output.
</div>

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig1_leaderboard_hero.png" alt="EndlessPerf 1.0 Leaderboard and Best-of-19 Ceiling">
  <figcaption><strong>Figure 1.</strong> EndlessPerf 1.0 leaderboard across 19 systems on 46 open-source repositories (Human-Fixed = 1,000). Sixteen systems already beat the merged human PR, yet the per-task Best-of-19 envelope (2,604) still sits 33% above #1.</figcaption>
</figure>

Uncapped speedups only mean something if you trust both the clock and the correctness check. Every patch runs in paired A/B bare-metal trials on isolated AMD EPYC cores over hidden, output-checked workloads. Then every patch that passes unit tests and hidden checks goes through **Frozen Differential Fuzzing** against the pre-fix Base commit—fully deterministic, with zero LLM judges.

That fuzzing gate caught real bugs immediately. Across patches that passed every unit test, it flagged **39 silent semantic bugs**: 33 from the 19 agent systems, plus **6 inside the merged human PRs themselves** (5 of which maintainers later fixed in follow-up commits). On the leaderboard, 6 fuzz failures dropped Grok 4.6 from #6 to #13, while Claude Fable 5.2, Claude Opus 5.5, and GPT-6.1 Sol finished all 46 tasks with **0 fuzz failures**.

<figure class="post-figure post-figure--compact">
  <img src="{{ base_path }}/images/blog/endlessperf/fig3_frozen_fuzz_gate.png" alt="Frozen Differential Fuzzing Gate Audit">
  <figcaption><strong>Figure 2.</strong> Frozen Differential Fuzzing against pre-fix Base catches 39 silent semantic bugs in unit-test-passing patches (33 agent, 6 human PRs), catching fast rewrites that quietly break edge cases.</figcaption>
</figure>

## 2. Nineteen Systems: Personalities, Headroom, and Cost {#sec2-en}

Reading diffs across all 19 systems shows distinct engineering styles that raw scores hide:

- **Anthropic (Claude Fable 5.2, Claude Opus 5.5)** leans into bold architectural and data-structure rewrites. Claude Fable 5.2 leads overall at **1,956.6** (46/46 pass, 0 fuzz fails), ranking #2 on both API-level and end-to-end slices.
- **OpenAI (GPT-6.3 Astra, GPT-6.1 Sol)** favors surgical, low-risk local edits. GPT-6.3 Astra takes #1 on API-level tasks and #2 overall (**1,853.5**, 45/46 pass, 1 fuzz fail) while dropping to #5 on end-to-end services. GPT-6.1 Sol passes 46/46 with 0 fuzz fails at just **$0.84/task**.
- **Google (Gemini 4 Neon*, Antigravity CLI xhigh)** shines on end-to-end services (#1 overall with a **2,375** average on passing tasks), offset by #5 on API-level tasks and 3 fuzz failures (1,629.2 overall).

Across all 19 systems, **71% of the remaining log-score gap to Best-of-19 (2,604.2) sits inside passing patches that stopped early**—and **90.1%** among the top two (Claude Fable 5.2 and GPT-6.3 Astra, with 81.2% already at or above human speed). At the frontier, the bottleneck is how deep an agent digs, not whether it can pass the test suite.

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig5_headroom_tracks.png" alt="Headroom Decomposition and API-vs-E2E Track Profiles">
  <figcaption><strong>Figure 3.</strong> Left: 71% of the remaining gap to Best-of-19 across all 19 systems—and 90.1% for the top two—comes from passing patches that left speedup on the table. Right: splitting 34 API-level vs. 12 end-to-end tasks (Kendall τ = 0.57) separates GPT-6.3 Astra and Gemini 4 Neon.</figcaption>
</figure>

Plotting all 18 publicly priced systems by mean API cost per task gives a steep **6-point Pareto frontier**: DeepSeek V4.1 Flash (1017) ($0.12/task) → GPT-6.1 Terra ($0.23) → GPT-6.1 Sol ($0.84) → Claude Opus 5.5 ($2.32) → GPT-6.3 Astra ($4.88) → Claude Fable 5.2 ($12.43). Moving from GPT-6.1 Sol to #1 Claude Fable 5.2 buys **+26% speed at 15× the per-task API cost**.

<figure class="post-figure post-figure--medium">
  <img src="{{ base_path }}/images/blog/endlessperf/fig4_cost_pareto.png" alt="Cost vs EndlessPerf Score Pareto Frontier">
  <figcaption><strong>Figure 4.</strong> Cost–performance Pareto frontier across 18 publicly priced systems (log-scale mean API cost per task). Filled points trace the 6-point frontier; full per-system turn counts and cost tables live in the paper appendix and live site.</figcaption>
</figure>

## 3. Serial Refinement and Proxy Alignment {#sec3-en}

To see how test-time compute scales when there is no ceiling, we ran a controlled study comparing **5 serial refinement rounds** against **5 independent parallel restarts** of equal compute, both **blind** (visible benchmark only) and **+Hidden** (shown the hidden workloads).

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig6_iterative_depth.png" alt="Serial Refinement vs Parallel Restarts and Goodhart Proxy Drift">
  <figcaption><strong>Figure 5.</strong> Left: 5 serial refinement rounds beat 5 parallel restarts of equal compute, and Blind Opus 5R (1,517, 0 fuzz fails) beats Opus 5R (+Hidden) (1,481 Standard / 1,049 Frozen Fuzz with 3 fuzz fails). Right: visible-proxy speedups outpace hidden-workload speedups on 13 of 16 model-task pairs.</figcaption>
</figure>

Three results stood out:

1. **Serial refinement beats parallel restarts.** At equal compute, 5 serial rounds beat 5 parallel restarts for both families (Claude Opus 5.5: **1,517 vs. 1,250**; GPT-6.1 Sol: **1,249 vs. 1,179**). Parallel sampling gets lucky on one bottleneck; serial iteration lets round 2 build on the layout unlocked in round 1.
2. **Deep search overfits visible proxies.** On **13 of 16** model-task pairs, visible-benchmark speedups outpaced hidden-workload speedups. On `PdfPig`, visible speedups passed 4× while hidden workloads improved only 2×; on `regex` and `kotlinx`, visible speedups approached 2× while hidden gains stayed near zero.
3. **Blind Opus beats Opus (+Hidden)—and stays bug-free.** Showing hidden workloads helped GPT-6.1 Sol (1,249 → 1,373, 0 fuzz failures across all arms), which used the hint to tighten local hotspots. On Claude Opus 5.5, it backfired on both speed and correctness: **Blind Opus 5R (1,517, 0 fuzz failures) beat Opus 5R (+Hidden) (1,481 Standard)**, and under the unified Frozen Fuzz gate, Opus (+Hidden) incurred **3 fuzz failures**, dropping to **1,049**. Without seeing the hidden test shapes, Opus had to do clean algorithmic rewrites that generalized; once shown the hidden targets, it split its effort into brittle case-specific tweaks.

## 4. EndlessPerf 1.1 Preview: Why 100 Turns Isn't Enough — and Why We Named It Endless {#sec4-en}

First, one sentence on **budget anchoring**: it simply means telling the model in the prompt *"you have an N-step budget; wrap up before it runs out,"* rather than leaving it open-ended (*"optimize as much as you can"*).

In EndlessPerf 1.0, every prompt used a **100-step anchor**. While models like Claude Sonnet 5.5 (median 11 turns), GPT-6.3 Astra (61 turns), and Claude Fable 5.2 (73 turns) wrapped up well inside 100 turns, deep-iterating models like **MiniMax-M4, GLM-5.3, and Grok 4.7** were cut off mid-refactor. Expanding to **500–2,000 turns** in **EndlessPerf 1.1 Preview** surfaced two clear findings:

1. **Raising the anchor to 500 steps unlocks huge gains:** **MiniMax-M4 (500-step anchored)** needed >100 turns on all 46 tasks (min 124, median **257**, max 411, 0% capped), jumping from **893.9** (100T snapshot) to **1,615.6** (+80.7%, 42/46 pass, $4.27/task)—matching frontier 1.0 scores. On the other end, **GPT-6.3 Astra** stays remarkably token-efficient, self-stopping at a median of 61 turns even unanchored.

<figure class="post-figure">
  <img src="{{ base_path }}/images/blog/endlessperf/fig7_minimax_long_horizon_jump.png" alt="MiniMax-M4 Jumps From #17 (100T) Into the Frontier Tier (500T)">
  <figcaption><strong>Fig. 6:</strong> EndlessPerf 1.1 long-horizon jump. Left: under a 500-step budget anchor, MiniMax-M4 climbs from #17 (894) to 1,616 (+80.7%, 42/46 pass), landing right beside frontier 1.0 models. Right: same-trajectory depth surge and clean convergence across all 46 tasks.</figcaption>
</figure>
2. **Without a step anchor, even top models don't know when to stop:** Across **Claude Fable 5.2, DeepSeek V4.1 Flash (1214), and unanchored MiniMax-M4**, bare-metal curves show the main speedup arrives in `t100 → t200` and flattens by `t300–t400`. Yet context auto-compaction removes the context wall: on `jq`, Fable spent turns 180–422 issuing **225 Bash calls** (including `objdump` on glibc and 21-round private A/B benchmarks) vs. **1 repo Edit** until hitting a 5-hour timeout; DeepSeek-1214 dug past **1,600 turns** on a 2,000T resume; unanchored MiniMax-M4 hit wall timeout on `fmt`. Conversely, unanchored 500-turn **GLM-5.4** churned to **662.6**, yet adding a **500-step anchor** immediately lifted it to **5/7 clean stops** (49–444 turns).

In a real sense, **that is the second meaning of Endless**: optimization has no ceiling, so for EndlessPerf 1.1 we recommend **`500-step Budget Anchoring + 2,000-step Fallback Cap + Mandatory Turn & Cost Reporting`**. Full timelines and anchoring controls: [EndlessPerf 1.1 Preview](https://tychoresearch.github.io/endlessperf/long-horizon.html).

## 5. An Honest Limit and What Comes Next {#sec5-en}

Auditing the fastest patches surfaced a simple limit: **speed does not equal upstream mergeability**.

On the Java utility library `commons-lang`, Grok 4.7 wrote a 5.93× faster linear-time parser that passed every unit test, hidden workload, and fuzz check—but it used Java's internal `sun.misc.Unsafe` API to read private `java.base` fields. No Apache maintainer would merge that. Measuring maintainability alongside bare-metal speed is what we plan to tackle in EndlessPerf 2.0.

<div class="ps-note" markdown="1">
<strong>Disclosure:</strong> Our MiniMax runs used API credits provided by MiniMax. No vendor had input on task selection, harness design, or scoring; every model ran independently on the same bare-metal AMD harness and Frozen Fuzz gate.<br>
Explore all 46 repositories, browse side-by-side model diffs, and read the full technical report at <a href="https://tychoresearch.github.io/endlessperf/">tychoresearch.github.io/endlessperf</a>.
</div>

</div>

<script>
(function () {
  var KEY = 'blog_lang';
  function set(lang) {
    document.querySelectorAll('.lang').forEach(function (el) { el.style.display = el.classList.contains('lang-' + lang) ? '' : 'none'; });
    document.querySelectorAll('.lang-btn').forEach(function (b) {
      var on = b.getAttribute('data-lang') === lang;
      b.classList.toggle('is-active', on);
      b.setAttribute('aria-selected', on ? 'true' : 'false');
    });
    try { localStorage.setItem(KEY, lang); } catch (e) {}
  }
  var h = (location.hash || '').replace('#', '');
  var l = (h === 'en' || h === 'zh') ? h : null;
  if (!l) { try { l = localStorage.getItem(KEY); } catch (e) {} }
  if (l !== 'en' && l !== 'zh') l = 'zh';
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

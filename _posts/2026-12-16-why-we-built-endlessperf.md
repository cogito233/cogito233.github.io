---
layout: research-post
title: "Beyond Pass/Fail Coding Benchmarks"
title_zh: "当 SWE-bench 饱和之后，代码性能的「串行复利」"
default_lang: zh
date: 2026-12-16
permalink: /blog/why-we-built-endlessperf/
excerpt: "Pass/fail coding benchmarks cap out once a patch passes unit tests. On 46 real open-source repositories, 16 of 19 frontier agents already beat merged human performance PRs—yet Best-of-19 sits 33% higher, and differential fuzzing catches 39 silent bugs."
subtitle_zh: "在 46 个真实开源仓库、9 种语言的无上限性能优化测试中，16 个前沿系统已跑赢人类维护者 PR；但 Best-of-19 仍高出第一名 33%，且冻结差分 Fuzz 在单测全过的补丁里抓出了 39 个静默语义 Bug（含 6 个人类主干 PR）。"
author: "Zhiheng Lyu & EndlessPerf Team"
affiliation: "UIUC & Collaborators"
links:
  - label: "Live Leaderboard"
    url: "https://tychoresearch.github.io/endlessperf/"
  - label: "Tech Report (PDF)"
    url: "https://tychoresearch.github.io/endlessperf/assets/endlessperf-tech-report.pdf"
  - label: "Code & Harness"
    url: "https://github.com/cogito233/EndlessPerf-Preview"
tags:
  - agents
  - benchmarks
  - systems
  - performance
  - essays
---

{% include base_path %}

<!-- Compact Interactive Hero Leaderboard (frameless, proportioned) -->
<figure class="rp-fig" id="fig-hero-lb">
  <div class="rp-fig-head">
    <p class="rp-fig-title">
      <span class="lang lang-zh">16 个系统已跑赢人类 PR，关掉冻结差分 Fuzz 后榜单名次会剧烈洗牌</span>
      <span class="lang lang-en" style="display:none;">16 of 19 systems beat human PRs—turning off Frozen Fuzz reshuffles the board</span>
    </p>
    <div class="rp-tabs" role="tablist" aria-label="Leaderboard Gate Mode">
      <button type="button" class="rp-tab is-active" role="tab" data-lb-mode="fuzz" aria-selected="true">
        <span class="lang lang-zh">含 Fuzz（官方）</span>
        <span class="lang lang-en" style="display:none;">Frozen Fuzz</span>
      </button>
      <button type="button" class="rp-tab" role="tab" data-lb-mode="std" aria-selected="false">
        <span class="lang lang-zh">仅单测</span>
        <span class="lang lang-en" style="display:none;">Unit Tests Only</span>
      </button>
    </div>
  </div>
  <p class="rp-fig-sub">
    <span class="lang lang-zh">EndlessPerf 1.0（46 仓库、9 语言、AMD EPYC 物理裸机；Human-Fixed = 1,000，Best-of-19 = 2,604）。淡红底条表示未开 Fuzz 时的虚高分。</span>
    <span class="lang lang-en" style="display:none;">EndlessPerf 1.0 (46 repos, 9 languages, bare-metal AMD EPYC; Human-Fixed = 1,000, Best-of-19 = 2,604). Pale red bars show score lost to Fuzz failures.</span>
  </p>
  <div class="rp-svg-wrap" id="ep-hero-svg"></div>
  <figcaption>
    <span class="lang lang-zh"><strong>变化亮点：</strong>仅看单测时 GPT-6.3 Astra（1,989）排第 1、Grok 4.6（1,544）排第 6；启用冻结差分 Fuzz 后，Grok 4.6 因 6 次静默 Bug 跌至第 13（1,112），0 失败的 Claude Fable 5.2（1,957）稳居第 1。</span>
    <span class="lang lang-en" style="display:none;"><strong>Key shift:</strong> Without fuzzing, GPT-6.3 Astra (1,989) leads at #1 and Grok 4.6 (1,544) sits #6. With Frozen Fuzz, 6 silent bugs drop Grok 4.6 to #13 (1,112), while zero-failure Claude Fable 5.2 (1,957) holds #1.</span>
  </figcaption>
</figure>

<div class="lang lang-zh" markdown="1">

<div class="rp-tldr">
  <span class="rp-tldr-label">TL;DR</span>
  <ul>
    <li><strong>拆掉 100 分天花板：</strong>SWE-bench 类二元（pass/fail）榜单过单测即满分，而真实软件性能优化没有上限——一轮改完算法或内存布局，下一轮会暴露新的底层瓶颈，形成<strong>串行复利</strong>。</li>
    <li><strong>确定性 Fuzz 抓出 39 个静默 Bug：</strong>在单测全过的补丁里，以优化前 Base 为唯一标准答案的冻结差分 Fuzz 拦下 33 个模型 Bug，外加 <strong>6 个当年已合入主干的人类 PR Bug</strong>（5 个后来被上游修补）。</li>
    <li><strong>差距在“挖多深”，不在“过不过单测”：</strong>19 个系统离 Best-of-19（2,604 分）的对数差距中，<strong>71%（前两名高达 90.1%）</strong>留在已经过测、但过早停手的补丁里。</li>
    <li><strong>信息越多未必越稳：</strong>把隐藏测速负载直接给模型看时，保守型 GPT-6.1 Sol 涨分（1,249 → 1,373），但激进型 Claude Opus 5.5 反而因过度特化爆出 3 次 Fuzz 失败（1,517 → 1,049）。</li>
  </ul>
</div>

## 一、为什么测性能优化，以及怎么把时钟和正确性卡死 {#sec1-zh}

二元过/不过的 Coding Benchmark 正在快速饱和。顶级模型在 SWE-bench 做到 80%–90% 之后，剩余失分大多来自环境抖动或需求歧义，而补丁一旦过单测任务就结束了。

我们在 [EndlessPerf 1.0](https://tychoresearch.github.io/endlessperf/) 中选取了 46 个成熟开源仓库（覆盖 C、C++、C#、Go、Java、JS、Kotlin、Rust、TS 九种语言，34 道库级 API 任务 + 12 道端到端服务任务），每道题都锚定一条当年真实合入主干的人类性能优化 PR：

- **统一计分尺：** 把合并的人类 PR 加速比记作 **1,000 分**（1.0× 人类加速比）；得分 1,900 意味着 46 题几何平均加速比做到人类补丁的 1.9×。失败、报错或空补丁回退到未优化基线 1.0×（46 题整体 Base = 200.0 分）。
- **物理裸机 A/B 测速：** 全部补丁部署在隔离的 AMD EPYC 物理核上，用隐藏且校验输出的负载做配对计时，排除容器邻居噪声。
- **冻结差分 Fuzz 门禁：** 过完单测与隐藏检查后，把优化前的 Base 提交当作唯一标准答案，跑同一份冻结随机输入语料——全程确定性校验，零 LLM 裁判。

在 Java 压缩库 `Apache Commons Compress` 上，可以看到前沿模型为什么能大幅跑赢人类维护者：LZ4 收尾匹配阶段原本要扫一整块 64 KiB 的历史窗口，人类维护者的 PR 通过缓存每块字面量长度提了速；而 Claude Fable 5.2 直接推导出收尾阶段只有最后 **15 字节**可能命中，干脆删掉了整块 64 KiB 窗口扫描并重写匹配循环——输出逐字节完全一致，速度是人类维护者补丁的 **6.6 倍**。

没有严格门禁，激进优化很容易把边界条件改坏。冻结差分 Fuzz 门禁在单测全过的补丁里共拦下 **39 个静默语义 Bug**（19 个模型贡献 33 个，已合入主干的人类 PR 竟然占了 6 个，其中 5 个后来被上游维护者发补丁修复）。Claude Fable 5.2、Claude Opus 5.5 和 GPT-6.1 Sol 在 46 题上均保持 **0 次 Fuzz 失败**。

<figure class="rp-fig">
  <p class="rp-fig-title">冻结差分 Fuzz 在单测全过的补丁里抓出 39 个静默 Bug，其中 6 个来自人类主干 PR</p>
  <p class="rp-fig-sub">以优化前 Base 提交为唯一标准答案，不依赖任何 LLM 裁判</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig3_frozen_fuzz_gate.png" alt="Frozen Differential Fuzzing Gate Audit">
  <figcaption>单测覆盖不到的边界条件往往在激进重写中悄悄损坏。Fuzz 门禁直接把 Grok 4.6 从第 6 名拉到第 13 名（6 次失败），把 GLM-5.3-Flash 从 1,008 拉到 754（7 次失败）。</figcaption>
</figure>

## 二、19 个系统的工程性格、优化纵深与成本前沿 {#sec2-zh}

逐题翻完 19 个系统在 46 个仓库里的 Diff，各家模型写代码的“性格”差异比总分本身更鲜明：

- **Anthropic（Claude Fable 5.2、Claude Opus 5.5）** 偏向大刀阔斧重构数据结构与算法。Claude Fable 5.2 以 **1,956.6 分**排第 1（46/46 全过、0 次 Fuzz 失败），在 API 和端到端两条赛道均排第 2。
- **OpenAI（GPT-6.3 Astra、GPT-6.1 Sol）** 更像谨慎的外科医生，聚焦局部热点。GPT-6.3 Astra 拿下 API 赛道第 1、总榜第 2（**1,853.5 分**，45/46 通过，1 次 Fuzz 失败），但在端到端赛道退居第 5；GPT-6.1 Sol 单题仅 **$0.84**，做到 46/46 全过、0 次 Fuzz 失败。
- **Google（Gemini 4 Neon*，Antigravity CLI xhigh）** 端到端爆发力最强（通过题均值 **2,375 分**，端到端第 1），但 API 赛道排第 5 且有 3 次 Fuzz 失败，总分 **1,629.2**。

把全部 19 个系统离 Best-of-19（2,604.2 分）的对数差距拆解后发现：**71% 的上升空间留在“已经过测、但还能继续挖深”的补丁里**；在前两名（Fable 5.2 和 GPT-6.3 Astra）中，这一比例高达 **90.1%**（其中 81.2% 的补丁已跑赢人类 PR）。

<figure class="rp-fig">
  <p class="rp-fig-title">前两名 90.1% 的剩余空间来自过早停手的有效补丁，且 API 与端到端赛道分化明显</p>
  <p class="rp-fig-sub">左：离 Best-of-19 的差距分解；右：34 道 API 任务 vs 12 道端到端服务任务（Kendall τ = 0.57）</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig5_headroom_tracks.png" alt="Headroom Decomposition and API-vs-E2E Track Profiles">
  <figcaption>顶级模型之间真正拉开分差的，不是能不能修通单测，而是修通之后还能不能继续发现下一层架构瓶颈。</figcaption>
</figure>

18 个有公开挂牌价的系统走出了一条陡峭的 **6 点帕累托前沿**：DeepSeek V4.1 Flash (1017)（$0.12/题）→ GPT-6.1 Terra（$0.23）→ GPT-6.1 Sol（$0.84）→ Claude Opus 5.5（$2.45）→ GPT-6.3 Astra（$4.88）→ Claude Fable 5.2（$12.73）。从高性价比的 GPT-6.1 Sol 爬到第 1 名 Claude Fable 5.2，多拿 **+26%** 的速度，单题成本要翻 **15 倍**。

<figure class="rp-fig">
  <p class="rp-fig-title">从第 5 名爬到第 1 名，多换 26% 加速比需要付出 15 倍单题 API 成本</p>
  <p class="rp-fig-sub">18 个公开定价系统的单题平均 API 成本（对数坐标）与 EndlessPerf 得分，实心点为 6 个帕累托前沿系统</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig4_cost_pareto.png" alt="Cost vs EndlessPerf Score Pareto Frontier">
  <figcaption>完整 19 系统的轮数与成本明细见论文附录及在线榜单。</figcaption>
</figure>

## 三、串行接力比并行抽卡强，但“看见隐藏题”反而可能坑了强模型 {#sec3-zh}

为了测测试时算力怎么花最值，我们在同等算力下对比了 **5 轮串行迭代** 与 **5 次独立并行重启**，并分别测试**盲测**（只看可见测试）和 **+Hidden**（直接展示隐藏评测负载）。

<figure class="rp-fig">
  <p class="rp-fig-title">同等算力下 5 轮串行稳赢 5 次并行；且盲测 Opus 反超看见隐藏负载的 +Hidden 版</p>
  <p class="rp-fig-sub">左：串行 vs 并行与隐藏负载消融；右：16 组模型-任务对中 13 组在可见 Proxy 上出现明显过拟合</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig6_iterative_depth.png" alt="Serial Refinement vs Parallel Restarts and Goodhart Proxy Drift">
  <figcaption>盲测 Opus 5R（1,517，0 次 Fuzz 失败）不仅标准分高于 +Hidden 版（1,481），在统一 Fuzz 门禁下 +Hidden 版还爆出 3 次边界回归，跌至 1,049。</figcaption>
</figure>

三个核心结论：
1. **串行复利胜过并行抽卡：** 两大家族均为 5 轮串行稳赢 5 次并行（Claude Opus 5.5：**1,517 vs. 1,250**；GPT-6.1 Sol：**1,249 vs. 1,179**）。第 2 轮踩在第 1 轮改好的结构上继续深挖，才能实现复利。
2. **多轮深挖会刷过拟合可见 Proxy：** 16 组模型-任务对里有 **13 组**可见测试提速远高于隐藏负载（如 `PdfPig` 可见 4×+ 但隐藏仅 2×；`regex` 与 `kotlinx` 可见近 2× 但隐藏几乎原地踏步）。
3. **看见隐藏负载对不同性格模型效果相反：** 保守型 GPT-6.1 Sol 借线索把局部热点扣得更细（1,249 → 1,373，0 次 Fuzz 失败）；但激进型 Claude Opus 5.5 拿到具体输入后反而精力分散、做脆弱特化，既跑得更慢又多出 3 次 Fuzz 回归（1,517 → 1,049）。

## 四、EndlessPerf 1.1 Preview：当 100 轮不够用，为什么叫它 Endless {#sec4-zh}

**预算锚定（Prompt Anchoring）** 指的是在 Prompt 里明确告知模型“你有 N 步预算，请在用完前收尾”，而不是泛泛要求“尽可能优化”。在 1.0 统一 100 步锚定下，MiniMax-M4、GLM-5.3、Grok 4.7 这类深挖型模型大量撞帽。我们把预算放宽到 **500–2,000 轮**后，看到了两个清晰现象：

- **放宽到 500 步锚定，深挖型模型大幅跃升：** MiniMax-M4 全部 46 题均超过 100 轮（中位 **257** 轮、0% 撞帽），分数从 100 轮快照的 **893.9** 直接冲到 **1,615.6**（+80.7%，42/46 通过，$4.27/题），追平海外前沿 1.0 第一梯队。
- **拿掉锚定后，连最强模型也不知道何时停手：** 上下文自动压缩消除长度墙后，核心提速往往在 `t100 → t200` 结束、`t300–t400` 走平，但模型仍停不下来——例如 Claude Fable 5.2 在 `jq` 第 180–422 轮连发 **225 次 Bash**（甚至用 `objdump` 反汇编 glibc 跑 21 轮私有微基准）却只做了 **1 次仓库 Edit** 直到 5 小时超时；无锚定的 GLM-5.4 震荡跌至 662.6，加上 500 步锚定后立刻恢复主动收口。

<figure class="rp-fig">
  <p class="rp-fig-title">放宽至 500 步预算锚定后，MiniMax-M4 从第 17 名跃升 80.7% 进入前沿梯队</p>
  <p class="rp-fig-sub">EndlessPerf 1.1 长程预览（46 题）：中位 257 轮、0% 撞帽，单题成本 $4.27</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig7_minimax_long_horizon_jump.png" alt="MiniMax-M4 Jumps From #17 (100T) Into the Frontier Tier (500T)">
  <figcaption>因此 1.1 我们明确建议采用「500 步预算锚定 + 2,000 步兜底上限 + 强制披露轮数与成本」。关于长程 Agent 为什么会在后半程把最好代码改丢，详见下一篇 <a href="{{ base_path }}/blog/why-long-horizon-agents-lose-their-best-code/">Wave 2 专题剖析</a>。</figcaption>
</figure>

## 五、坦白局限与下一步 {#sec5-zh}

人工审计最高分补丁时，我们碰到一个绕不开的现实：**跑得快，不等于上游维护者愿意合入**。

在 Java 工具库 `commons-lang` 上，Grok 4.7 写出了一个 **5.93×** 加速的线性时间解析器，单测、隐藏负载和冻结差分 Fuzz 全都过了——但它通过反射调了 Java 内部的 `sun.misc.Unsafe`，直接读写 `java.base` 的私有字段。这种补丁 Apache 社区几乎不可能收。怎么在裸机速度之外，把代码的可维护性和可合入性也量出来，是我们接下来在 EndlessPerf 2.0 里想解决的事。

<div class="rp-note">
  <strong>利益披露与资源：</strong>MiniMax 相关评测使用了 MiniMax 团队提供的免费 API 额度。所有厂商均未参与出题、框架或计分，全部模型都在同一套 AMD 裸机与冻结差分 Fuzz 门禁上独立测完。查看 46 个仓库逐题 Diff、完整效率表或 PDF 技术报告，请访问 <a href="https://tychoresearch.github.io/endlessperf/">tychoresearch.github.io/endlessperf</a>。
</div>

</div>

<div class="lang lang-en" markdown="1" style="display:none;">

<div class="rp-tldr">
  <span class="rp-tldr-label">TL;DR</span>
  <ul>
    <li><strong>Removing the 100% cap:</strong> Pass/fail benchmarks like SWE-bench stop the moment unit tests pass. Real performance engineering has no ceiling—each rewrite exposes the next bottleneck, compounding gains across serial rounds.</li>
    <li><strong>39 silent bugs caught deterministically:</strong> Frozen Differential Fuzzing against pre-fix Base flagged 33 bugs in unit-test-passing agent patches—plus <strong>6 bugs inside merged human PRs</strong> (5 later patched upstream).</li>
    <li><strong>Headroom sits in depth, not pass rate:</strong> <strong>71%</strong> of the remaining log-score gap to Best-of-19 (2,604)—and <strong>90.1%</strong> among the top two systems—lies inside passing patches that stopped early.</li>
    <li><strong>More target info can backfire:</strong> Revealing hidden workloads lifted conservative GPT-6.1 Sol (1,249 → 1,373), but caused aggressive Claude Opus 5.5 to over-specialize and incur 3 fuzz failures (1,517 → 1,049).</li>
  </ul>
</div>

## 1. Bare-Metal Timing and Frozen Differential Fuzzing {#sec1-en}

Pass/fail coding benchmarks are saturating rapidly. Once top models hit 80–90% on SWE-bench, remaining misses mostly reflect flaky tests or underspecified issues—and the task ends the instant tests turn green.

In [EndlessPerf 1.0](https://tychoresearch.github.io/endlessperf/), we curated 46 mature repositories across 9 languages (C, C++, C#, Go, Java, JS, Kotlin, Rust, TS; 34 API-level library tasks and 12 end-to-end services), each anchored to the parent commit of a real merged human performance PR:

- **Normalized scoring:** The merged human PR's speedup is **1,000** (1.0× human speedup). A score of 1,900 means a geometric-mean speedup of 1.9× over the human PR across all 46 repos; failed or empty patches fall back to 1.0× Base (overall Base = 200.0).
- **Isolated bare-metal A/B timing:** Every patch runs paired trials on dedicated AMD EPYC cores over hidden, output-checked workloads.
- **Frozen Differential Fuzzing:** Every unit-test-passing patch is checked against the unmodified Base commit over a frozen random corpus—fully deterministic, with zero LLM judges.

On `Apache Commons Compress`, a single structural insight shows how frontier agents beat merged maintainer patches by wide margins: the LZ4 tail-matching loop scanned a 64 KiB history window and the maintainer's PR sped it up by caching per-block literal lengths, whereas Claude Fable 5.2 proved only the last **15 bytes** can ever match in that phase, deleted the 64 KiB scan, and rewrote the loop—running **6.6× faster** than the maintainer's patch with byte-identical output.

Without a strict semantic gate, aggressive speedups quietly break edge cases. Frozen Differential Fuzzing caught **39 silent semantic bugs** across unit-test-passing patches: 33 from the 19 agent systems and **6 inside the merged human PRs themselves** (5 later fixed upstream). Claude Fable 5.2, Claude Opus 5.5, and GPT-6.1 Sol completed all 46 tasks with **0 fuzz failures**.

<figure class="rp-fig">
  <p class="rp-fig-title">Frozen differential fuzzing caught 39 silent bugs in test-passing patches—including 6 in human PRs</p>
  <p class="rp-fig-sub">Deterministic equivalence check against unmodified Base commit; zero LLM judges</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig3_frozen_fuzz_gate.png" alt="Frozen Differential Fuzzing Gate Audit">
  <figcaption>Edge cases missed by unit tests break easily under aggressive rewrites. Six fuzz failures dropped Grok 4.6 from #6 to #13; seven dropped GLM-5.3-Flash from 1,008 to 754.</figcaption>
</figure>

## 2. Nineteen Systems: Personalities, Headroom, and Cost {#sec2-en}

Reading diffs across all 19 systems exposes distinct engineering styles that aggregate scores hide:

- **Anthropic (Claude Fable 5.2, Claude Opus 5.5)** favors bold architectural and data-structure rewrites. Claude Fable 5.2 leads overall at **1,956.6** (46/46 pass, 0 fuzz fails), ranking #2 on both API and end-to-end slices.
- **OpenAI (GPT-6.3 Astra, GPT-6.1 Sol)** edits like a careful surgeon. GPT-6.3 Astra ranks #1 on API tasks and #2 overall (**1,853.5**, 45/46 pass, 1 fuzz fail) while dropping to #5 on end-to-end services; GPT-6.1 Sol passes 46/46 with 0 fuzz fails at **$0.84/task**.
- **Google (Gemini 4 Neon*, Antigravity CLI xhigh)** dominates end-to-end services (#1 overall, **2,375** mean on passing tasks), offset by #5 on API tasks and 3 fuzz failures (1,629.2 overall).

Across all 19 systems, **71% of the remaining log-score gap to Best-of-19 (2,604.2)**—and **90.1%** among the top two—sits inside valid, passing patches that stopped early.

<figure class="rp-fig">
  <p class="rp-fig-title">90.1% of top-two headroom sits inside passing patches, and API vs. E2E tracks diverge sharply</p>
  <p class="rp-fig-sub">Left: log-gap decomposition to Best-of-19; Right: 34 API-level vs. 12 end-to-end tasks (Kendall τ = 0.57)</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig5_headroom_tracks.png" alt="Headroom Decomposition and API-vs-E2E Track Profiles">
  <figcaption>At the frontier, the differentiator is how deep an agent digs after tests pass, not whether it can pass the test suite.</figcaption>
</figure>

Plotting the 18 publicly priced systems reveals a steep **6-point Pareto frontier**: DeepSeek V4.1 Flash (1017) ($0.12/task) → GPT-6.1 Terra ($0.23) → GPT-6.1 Sol ($0.84) → Claude Opus 5.5 ($2.45) → GPT-6.3 Astra ($4.88) → Claude Fable 5.2 ($12.73). Climbing from GPT-6.1 Sol to #1 Claude Fable 5.2 buys **+26% speed at 15× the per-task cost**.

<figure class="rp-fig">
  <p class="rp-fig-title">Moving from #5 to #1 buys +26% speed at 15× the per-task API cost</p>
  <p class="rp-fig-sub">Mean API cost per task (log scale) vs. EndlessPerf score across 18 publicly priced systems</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig4_cost_pareto.png" alt="Cost vs EndlessPerf Score Pareto Frontier">
  <figcaption>Filled points trace the 6-point frontier; full per-system turn counts and cost tables live in the paper appendix and live site.</figcaption>
</figure>

## 3. Serial Refinement Beats Parallel Restarts—and Seeing Hidden Tests Can Backfire {#sec3-en}

At equal compute, we compared **5 serial refinement rounds** against **5 independent parallel restarts**, both **blind** (visible benchmark only) and **+Hidden** (shown the hidden workloads).

<figure class="rp-fig">
  <p class="rp-fig-title">5 serial rounds beat 5 parallel restarts—and Blind Opus beats Opus (+Hidden) on both speed and safety</p>
  <p class="rp-fig-sub">Left: serial vs. parallel and hidden-workload ablation; Right: visible proxies outpace hidden speedups on 13 of 16 pairs</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig6_iterative_depth.png" alt="Serial Refinement vs Parallel Restarts and Goodhart Proxy Drift">
  <figcaption>Blind Opus 5R (1,517, 0 fuzz fails) outperformed +Hidden Opus (1,481 standard / 1,049 under Frozen Fuzz with 3 regressions).</figcaption>
</figure>

Three findings stand out:
1. **Serial refinement beats parallel restarts:** Both families gain more from compounding across 5 serial rounds (Claude Opus 5.5: **1,517 vs. 1,250**; GPT-6.1 Sol: **1,249 vs. 1,179**).
2. **Deep search overfits visible proxies:** On **13 of 16** model-task pairs, visible speedups outpaced hidden workloads (e.g., `PdfPig` >4× visible vs. 2× hidden; `regex` and `kotlinx` ~2× visible vs. ~1× hidden).
3. **Hidden-workload visibility helps surgeons, hurts aggressive rewriters:** GPT-6.1 Sol climbed cleanly (1,249 → 1,373, 0 fuzz fails), whereas Claude Opus 5.5 over-specialized into brittle case tweaks and incurred 3 fuzz failures (1,517 → 1,049).

## 4. EndlessPerf 1.1 Preview: Why 100 Turns Isn't Enough {#sec4-en}

**Budget anchoring** tells the model *"you have an N-step budget; wrap up before it runs out"* rather than leaving it open-ended. Under 1.0's 100-step anchor, deep-iterating models (MiniMax-M4, GLM-5.3, Grok 4.7) were cut off mid-refactor. Expanding to **500–2,000 turns** revealed two clean patterns:

- **Raising the anchor to 500 steps unlocks huge gains:** MiniMax-M4 used >100 turns on all 46 tasks (median **257**, 0% capped), jumping from **893.9** (100T) to **1,615.6** (+80.7%, 42/46 pass, $4.27/task).
- **Without a step anchor, top models fail to stop:** Once auto-compaction removes the context wall, speedups plateau around `t200–t300`, yet models keep churning—on `jq`, Claude Fable 5.2 spent turns 180–422 issuing **225 Bash calls** (including `objdump` on glibc) for just **1 repo Edit** until hitting a 5-hour timeout; unanchored GLM-5.4 churned to 662.6 before a 500-step anchor restored clean stops.

<figure class="rp-fig">
  <p class="rp-fig-title">Under a 500-step anchor, MiniMax-M4 jumps +80.7% from #17 into the frontier tier</p>
  <p class="rp-fig-sub">EndlessPerf 1.1 long-horizon preview (46 tasks): median 257 turns, 0% capped, $4.27/task</p>
  <img src="{{ base_path }}/images/blog/endlessperf/fig7_minimax_long_horizon_jump.png" alt="MiniMax-M4 Jumps From #17 (100T) Into the Frontier Tier (500T)">
  <figcaption>For 1.1 we recommend 500-step budget anchoring + 2,000-step fallback cap + mandatory turn & cost reporting. For why long-horizon agents lose their best code mid-run, see our <a href="{{ base_path }}/blog/why-long-horizon-agents-lose-their-best-code/">Wave 2 deep dive</a>.</figcaption>
</figure>

## 5. An Honest Limit and What Comes Next {#sec5-en}

Auditing the fastest patches surfaced a clear boundary: **bare-metal speed does not equal upstream mergeability**.

On `commons-lang`, Grok 4.7 wrote a 5.93× faster linear-time parser that passed every unit test, hidden workload, and fuzz check—but it used reflection on Java's internal `sun.misc.Unsafe` API to read private `java.base` fields. No Apache maintainer would merge that. Measuring maintainability alongside bare-metal speed is our focus for EndlessPerf 2.0.

<div class="rp-note">
  <strong>Disclosure & Resources:</strong> MiniMax runs used API credits provided by MiniMax. No vendor had input on task selection, harness design, or scoring; every model ran independently on the same bare-metal AMD harness and Frozen Fuzz gate. Browse all 46 side-by-side diffs and the full technical report at <a href="https://tychoresearch.github.io/endlessperf/">tychoresearch.github.io/endlessperf</a>.
</div>

</div>

<script type="application/json" id="ep-lb-data">
[
  {"name":"Claude Fable 5.2","score":1956.6,"std":1956.6,"fails":0,"cost":12.73},
  {"name":"GPT-6.3 Astra","score":1853.5,"std":1989.1,"fails":1,"cost":4.88},
  {"name":"Gemini 4 Neon*","score":1629.2,"std":1941.3,"fails":3,"cost":13.63},
  {"name":"Claude Opus 5.5","score":1622.8,"std":1622.8,"fails":0,"cost":2.45},
  {"name":"GPT-6.1 Sol","score":1550.3,"std":1550.3,"fails":0,"cost":0.84},
  {"name":"GPT-6 Astra","score":1409.0,"std":1409.0,"fails":0,"cost":4.31},
  {"name":"GPT-5.6 Sol","score":1386.4,"std":1386.4,"fails":0,"cost":3.12},
  {"name":"Kimi K3.1 Pro","score":1306.6,"std":1362.9,"fails":1,"cost":1.93},
  {"name":"GPT-6.1 Terra","score":1285.4,"std":1285.4,"fails":0,"cost":0.23},
  {"name":"Claude Haiku 5.5","score":1250.5,"std":1250.5,"fails":0,"cost":0.28},
  {"name":"Grok 4.7","score":1144.3,"std":1306.0,"fails":3,"cost":2.78},
  {"name":"Claude Sonnet 5.5","score":1135.1,"std":1135.1,"fails":0,"cost":0.30},
  {"name":"Grok 4.6","score":1112.1,"std":1544.0,"fails":6,"cost":3.30},
  {"name":"Hy4","score":1045.8,"std":1068.3,"fails":1,"cost":null},
  {"name":"DeepSeek V4.1 Flash","score":1033.1,"std":1105.5,"fails":3,"cost":0.12},
  {"name":"GLM-5.3","score":1019.9,"std":1102.4,"fails":4,"cost":3.43},
  {"name":"MiniMax-M4 (100T)","score":893.9,"std":947.3,"fails":2,"cost":1.22},
  {"name":"GPT-5.6 Luna","score":875.5,"std":926.2,"fails":2,"cost":0.28},
  {"name":"GLM-5.3-Flash","score":753.9,"std":1008.2,"fails":7,"cost":0.20}
]
</script>

<script>
(function () {
  var KEY = 'blog_lang';
  var data = JSON.parse(document.getElementById('ep-lb-data').textContent);
  var currentMode = 'fuzz';

  function renderLeaderboard(mode) {
    currentMode = mode;
    var rows = data.slice().sort(function (a, b) {
      return (mode === 'fuzz' ? b.score - a.score : b.std - a.std);
    });
    var W = 700, rowH = 19, topPad = 24, leftPad = 165, rightPad = 90, maxVal = 2700;
    var H = topPad + rows.length * rowH + 14;
    var chartW = W - leftPad - rightPad;
    function x(v) { return leftPad + (v / maxVal) * chartW; }

    var svg = [];
    svg.push('<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="EndlessPerf 1.0 Interactive Leaderboard">');
    var xHuman = x(1000), xBest = x(2604.2);
    svg.push('<line x1="' + xHuman.toFixed(1) + '" y1="16" x2="' + xHuman.toFixed(1) + '" y2="' + (H - 10) + '" stroke="#9a9d96" stroke-dasharray="3,3" stroke-width="1"/>');
    svg.push('<text x="' + xHuman.toFixed(1) + '" y="11" text-anchor="middle" font-size="10.5" fill="#666b65">Human PR (1,000)</text>');
    svg.push('<line x1="' + xBest.toFixed(1) + '" y1="16" x2="' + xBest.toFixed(1) + '" y2="' + (H - 10) + '" stroke="#29469e" stroke-dasharray="3,3" stroke-width="1"/>');
    svg.push('<text x="' + (xBest - 2).toFixed(1) + '" y="11" text-anchor="end" font-size="10.5" fill="#29469e" font-weight="600">Best-of-19 (2,604)</text>');

    rows.forEach(function (r, idx) {
      var y = topPad + idx * rowH;
      var val = mode === 'fuzz' ? r.score : r.std;
      var w = Math.max(2, (val / maxVal) * chartW);
      var hasBigDrop = r.fails >= 3;
      var barColor = idx === 0 ? '#29469e' : (hasBigDrop ? '#b43c2f' : '#8d96a8');
      if (mode === 'std' && hasBigDrop) barColor = '#d69e97';

      svg.push('<text x="' + (leftPad - 8) + '" y="' + (y + 12.5) + '" text-anchor="end" font-size="11" fill="' + (idx < 3 || hasBigDrop ? '#1f2320' : '#555b54') + '" font-weight="' + (idx === 0 || r.name === 'Grok 4.6' ? '650' : '400') + '">' + (idx + 1) + '. ' + r.name + '</text>');
      if (mode === 'fuzz' && r.std > r.score) {
        var wStd = (r.std / maxVal) * chartW;
        svg.push('<rect x="' + leftPad + '" y="' + (y + 3) + '" width="' + wStd.toFixed(1) + '" height="11" rx="2" fill="#f3dfdd"/>');
      }
      svg.push('<rect x="' + leftPad + '" y="' + (y + 3) + '" width="' + w.toFixed(1) + '" height="11" rx="2" fill="' + barColor + '"/>');
      var label = Math.round(val).toLocaleString();
      if (r.fails > 0 && mode === 'fuzz') label += ' (-' + r.fails + 'f)';
      svg.push('<text x="' + (leftPad + (mode === 'fuzz' && r.std > r.score ? (r.std / maxVal) * chartW : w) + 6).toFixed(1) + '" y="' + (y + 12.5) + '" font-size="10.5" font-family="JetBrains Mono, monospace" fill="' + (hasBigDrop ? '#9a2b22' : '#2f3430') + '">' + label + '</text>');
    });
    svg.push('</svg>');
    document.getElementById('ep-hero-svg').innerHTML = svg.join('');
  }

  document.querySelectorAll('.rp-tab[data-lb-mode]').forEach(function (btn) {
    btn.addEventListener('click', function () {
      document.querySelectorAll('.rp-tab[data-lb-mode]').forEach(function (b) {
        var on = b === btn;
        b.classList.toggle('is-active', on);
        b.setAttribute('aria-selected', on ? 'true' : 'false');
      });
      renderLeaderboard(btn.getAttribute('data-lb-mode'));
    });
  });

  renderLeaderboard('fuzz');
})();
</script>

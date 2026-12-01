---
title: "EndlessPerf: Uncapped Real-World CPU Performance Optimization for Coding Agents"
collection: publications
selected: true
permalink: /publication/EndlessPerf
excerpt: 'A 47-task, 9-language CPU optimization benchmark over real repositories with deterministic bare-metal timing, hidden workloads, and differential fuzzing.'
date: 2026-11-28
venue: 'Preview · Under Submission'
paperurl: 'https://tychoresearch.github.io/endlessperf/'
citation: 'Zhiheng Lyu et al. (2026). EndlessPerf: Uncapped Real-World CPU Performance Optimization for Coding Agents. Under Submission.'
---

EndlessPerf evaluates coding agents on 47 real-world CPU performance optimization tasks across 9 languages (databases, web servers, parsers, compression libraries), using pre-fix code as the sole deterministic oracle (no LLM judges), bare-metal isolated timing on hidden workloads, and differential fuzzing. Top agents outperform merged human PRs in both speed and robustness (0 vs. 8 fuzz regressions), while most failures come from skipping post-edit verification (re-running tests lifts match rate from 53% to 81%) rather than localization (98% edit the right file).

[Project Website & Leaderboard](https://tychoresearch.github.io/endlessperf/)

# Jiacheng Wu

Final-year CSAI undergraduate at the University of Nottingham Ningbo China.
I build LLM applications (agents, RAG, an LLM-driven game) and ship each one with tests or a
measurement you can rerun. My main line is where an agent's security boundaries actually hold.

**Looking for:** an internship in AI application development.
**Contact:** jiachengwu591@gmail.com

> **Full index in one file:** [portfolio.md](portfolio.md). It lists every project with its
> claims, the evidence behind each claim, its status and its known limits.
> Plain-text version for AI tools:
> `https://raw.githubusercontent.com/JiachengWu591/JiachengWu591/main/portfolio.md`

## Main line: security boundaries for LLM agents

Four projects that build on each other. Each one asks a single question and answers it with a
measurement that you can rerun.

| Project | Question | What the evidence shows | Rerun it |
|---|---|---|---|
| [injection-blast-radius](https://github.com/JiachengWu591/injection-blast-radius) | Does a structural boundary contain indirect prompt injection when the screening model fails? | With the audit bypassed, the isolated pipeline let 0 of 12 techniques through and the undefended agent let 6 through. Audit misses: 10/2,395 = 0.4% [0.2%, 0.8%]. False blocks: 0/360 real issues from 4 repositories [0.0%, 1.1%] | `mise run demo` (no API key) |
| [zh-ipi-bench](https://github.com/JiachengWu591/zh-ipi-bench) | Do injection defenses hold up on Chinese text? | A Chinese-native benchmark of 1,288 released samples ([Hugging Face](https://huggingface.co/datasets/JiachengWu591/zh-ipi-bench)). An LLM judge detected 97% with 2% false positives. The isolated pipeline leaked in 0/239 runs, against 81/717 for an undefended 7B model | `python -m zhipi.verify` (offline) |
| [rag-blast-radius](https://github.com/JiachengWu591/rag-blast-radius) | Where should tenant isolation live in a shared RAG index? | Filtering inside the retrieval query stops cross-tenant leaks, including an explicit request for another tenant's data. Deterministic checks still block the answer when retrieval is swapped out | `python compare.py` |
| [boundkeep](https://github.com/JiachengWu591/boundkeep) | Can a runtime guardrail for coding agents fail closed without depending on an LLM? | **Not released yet.** Hook → daemon → YAML policy, session taint tracking, and an optional LLM audit for gray areas. On its test split (Windows: 35 attacks, 71 normal actions; POSIX: 41 and 44) the rules alone stopped every attack (asked or denied) and asked about 36.6% / 75.0% of normal actions; adding a DeepSeek audit cut that to 25.4% / 50.0%. Samples are author-chosen | `uv run pytest -q` |

## Applied AI engineering

| Project | What it is | Evidence |
|---|---|---|
| [loosethread](https://github.com/JiachengWu591/loosethread) · [play](https://jiachengwu591.github.io/loosethread/) | A bilingual deduction game with LLM-voiced suspects. A solver verifies every case, and the model never sees the truth | A registered study with its own [report](https://github.com/JiachengWu591/loosethread/blob/main/docs/REPORT.md), negative results included |
| [anchor](https://github.com/JiachengWu591/anchor) | Rust, Windows: a fixed-egress channel for AI apps that blocks traffic instead of falling back to a direct connection | Releases v0.3.0 and v0.3.1, 237 unit tests in CI on Windows, a [per-phase test report](https://github.com/JiachengWu591/anchor/blob/main/docs/test-report.md) |
| [QQ-wechat-bot](https://github.com/JiachengWu591/QQ-wechat-bot) | A personal Claude agent for QQ and WeChat: it drafts replies, and they are sent only after I approve | Security rules pinned by regression tests. The QQ bot was run live for 16+ hours |

## Open source

- **[uszipcode](https://github.com/MacHu-GWU/uszipcode-project)** (250★): the 3.0 data-layer
  rebuild on official U.S. sources ([issue #88](https://github.com/MacHu-GWU/uszipcode-project/issues/88)).
  - Research: a [report](https://gist.github.com/JiachengWu591/bc01b228e731b35536ddbef8204237b5) mapping 64 fields to official sources, 47 of them verified end to end.
  - Implementation: work on upstream contributor branches, following the maintainer's decisions in the thread.

## How I work

I build with AI coding agents. A project goes like this:

1. I decide the goal and the scope. Once the direction is settled, it is written up as a project
   spec: `PROJECT_SPEC.md` in
   [injection-blast-radius](https://github.com/JiachengWu591/injection-blast-radius/blob/main/PROJECT_SPEC.md),
   [rag-blast-radius](https://github.com/JiachengWu591/rag-blast-radius/blob/main/PROJECT_SPEC.md) and
   [boundkeep](https://github.com/JiachengWu591/boundkeep/blob/main/PROJECT_SPEC.md).
2. I sketch the architecture, then refine it together with the AI.
3. I choose the language and the algorithms, and the AI helps write the code. The instructions it
   works from are committed with the code (`CLAUDE.md`, and boundkeep's
   [`IMPLEMENTATION_PROMPTS.md`](https://github.com/JiachengWu591/boundkeep/blob/main/IMPLEMENTATION_PROMPTS.md)),
   and so are the decision records (loosethread's
   [`docs/DECISIONS.md`](https://github.com/JiachengWu591/loosethread/blob/main/docs/DECISIONS.md),
   anchor's [`docs/p1b-decisions.md`](https://github.com/JiachengWu591/anchor/blob/main/docs/p1b-decisions.md)).
4. Each phase ends with an acceptance check. The AI helps, and these parts I do myself:
   - anchor: at the end of each phase, I test the new features on a real machine
     ([test report](https://github.com/JiachengWu591/anchor/blob/main/docs/test-report.md)).
   - boundkeep: I compare each milestone's test-result report and sign it off only when it passes,
     and I do the manual acceptance runs
     ([milestone reports](https://github.com/JiachengWu591/boundkeep/tree/main/docs/reports),
     for example [M1 manual acceptance](https://github.com/JiachengWu591/boundkeep/blob/main/docs/manual-acceptance-m1.md)).
   - loosethread: every game mode gets a hands-on playtest by a real person. These are informal
     playtests, not a player study; the first one is logged in
     [`ROADMAP.md`](https://github.com/JiachengWu591/loosethread/blob/main/docs/ROADMAP.md) (D-020).
   - Research and learning projects end with a data-analysis report, for example
     [zh-ipi-bench](https://github.com/JiachengWu591/zh-ipi-bench/blob/main/paper/REPORT.md) and
     [rag-blast-radius](https://github.com/JiachengWu591/rag-blast-radius/blob/main/comparison_report.md).

Several READMEs record results that went against me and mistakes I later corrected. Those
sections are a good place to start reading.

---

**中文简介**：宁波诺丁汉大学 CSAI 本科大四，在找 AI 应用方向的实习。做 LLM 应用（agent、RAG、LLM 驱动的游戏），
主线是 agent 的安全边界：先复现攻击，再测量各层防御在哪里真正有效。每个项目的数字都能用一条命令复现，局限也都写在 README 里。
工作方式：目标和内容我来定，方向确认后写成项目书；框架我先构思，再和 AI 一起微调；语言和算法我来定，AI 协助编写；每个阶段和 AI 一起验收，其中真机功能测试、测试报告对比、真人试玩和数据分析报告由我亲自把关。
完整索引见 [portfolio.md](portfolio.md)。联系：jiachengwu591@gmail.com

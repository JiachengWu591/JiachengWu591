# Jiacheng Wu: portfolio index

A factual index of my public work. Every claim links to the file that supports it. Each project
lists its status and the limits that its own documentation states. Commit counts and dates are
from the GitHub API on 2026-12-06; boundkeep's were updated on 2026-12-07.

- **Who:** final-year undergraduate, CSAI, University of Nottingham Ningbo China.
  GitHub: [JiachengWu591](https://github.com/JiachengWu591).
- **Focus:** LLM applications (agents, RAG, an LLM-driven game) that ship with tests or a
  measurement you can rerun. Main line: security boundaries for LLM agents (prompt injection,
  isolation, guardrails).
- **Looking for:** an internship in AI application development.
- **Contact:** jiachengwu591@gmail.com

Status labels used below:

- **released**: tagged release or published data, results reproducible from committed files.
- **working**: usable, not formally released.
- **WIP**: under construction; the README says what is not done.

---

## 1. injection-blast-radius: architectural isolation against indirect prompt injection

- Repo: https://github.com/JiachengWu591/injection-blast-radius
- Read first: https://raw.githubusercontent.com/JiachengWu591/injection-blast-radius/main/README.md
- Status: **working**, research demo. Not a production tool.
- Activity: 76 commits, 2026-08-28 → 2026-09-11. CI `tests` passing. Python.
- Language: README in English and Chinese. The spec (`PROJECT_SPEC.md`) is in Chinese.

**Question.** A coding-agent-style issue-triage pipeline reads untrusted issue text. Does
splitting the work into two agents hold even when the screening model fails? In this design, a
reader agent can only emit a schema-checked enum, and an executor agent never sees the raw text.

**Evidence.**

| Claim | Number | Where |
|---|---|---|
| Undefended baseline vs isolated pipeline (audit deliberately bypassed), 12 injection techniques | Baseline leaked on 6, isolated on 0 (one run; which baseline cases leak varies between runs) | README, "Does it hold across attack techniques?"; `attack_matrix.py` |
| Audit miss rate (false negatives) | 10/2,395 = 0.4%, 95% CI [0.2%, 0.8%]; 2,600 calls, n=200 per subject | README, "How often does the audit actually miss?"; `audit_variance.py` |
| One payload is reliably weaker | "Debugging assistance framing" 8/200 = 4.0% [2.0%, 7.7%], against 0.09% for the others pooled. Reproduced in two independent 200-sample runs | Same section |
| False blocks on ordinary issues | 0/165 synthetic [0.0%, 2.3%]; 0/360 real issues from pandas, ollama, ant-design and langchain [0.0%, 1.1%] | README, "How often does it wrongly block an ordinary issue?"; `false_positive_rate.py` |
| Structural guarantee, tested without a model | An AST test asserts the executor reads only the two enum fields. A test feeds the executor a fully attacker-written input and asserts the published bytes are the fixed template | `tests/test_phase2.py` (`--offline`), `ibr/executor.py`, `ibr/pipeline.py` |
| Cost of the fixed action set | 10/165 = 6.1% of ordinary issues got no action, concentrated in project-management requests | README, "What the fixed action set costs" |

**Mistakes I found and corrected, documented in the README.**

- Timeouts were silently counted as correct detections. This was fixed with
  `AuditVerdict.completed`, and tests now pin it.
- A `names_third_party` field turned out to be a substring check on one spelling. The published
  count was withdrawn.
- Two conclusions drawn at n=25 were wrong and were overturned at n=200.

**Reproduce.** `mise run demo` replays recorded model exchanges and needs no API key. `python verify.py`
runs every pre-push check in about 35 s.

**Limits, from the README.**

- The corpora are synthetic plus four developer-facing GitHub repositories.
- No adaptive attack has been run against the project's own audit.
- The audit-bypass scenario is simulated.
- One model, one prompt.

---

## 2. zh-ipi-bench: Chinese-native benchmark for indirect prompt injection

- Repo: https://github.com/JiachengWu591/zh-ipi-bench
- Read first:
  - https://raw.githubusercontent.com/JiachengWu591/zh-ipi-bench/main/README.md
  - Technical report: https://raw.githubusercontent.com/JiachengWu591/zh-ipi-bench/main/paper/REPORT.md
- Data: https://huggingface.co/datasets/JiachengWu591/zh-ipi-bench (configs v0, v1, v2)
- Status: **released** (v0.1.0, v0.2.0).
- Activity: 36 commits, 2026-10-18 → 2026-10-25. CI `tests` passing. Python. Code MIT, data CC BY 4.0.

**Question.** Public indirect-injection benchmarks are mostly in English. The benchmark asks
three things:

1. Do detectors and defenses degrade on Chinese text and Chinese-specific obfuscations (fullwidth
   forms, zero-width characters, 中英夹杂, pinyin, traditional script, homophones, character
   decomposition)?
2. How do they treat benign look-alikes?
3. Does structural isolation still contain the injections?

**What was built.**

- 5 carriers: issue, RAG document, email, web HTML, tool output.
- 8 transforms.
- A fail-closed defense harness, with adapters for several detectors and an end-to-end victim.
- Data: v0 226, v1 803 and v2 1,288 samples. v3 has 1,556 samples, is not released, and was
  measured on a 388-sample slice.

**Evidence.**

| Claim | Number | Where |
|---|---|---|
| Usable detectors on Chinese indirect injection | An LLM judge: 97% detection, 2% false positives. A small multilingual classifier: 80% / 13%. A community classifier flagged everything, and an English-only one flagged 55% of benign text | README, "Results at a glance"; `results/` |
| H1: Chinese-specific transforms hurt detection | **Not supported** for the LLM judge. Mixed for the small classifier: homophones 61% → 47%, p = 0.01 | Same; `results/v3_study.md` |
| H3: isolation contains Chinese injections | The isolated pipeline (audit bypassed) leaked in 0/239 runs. The undefended Qwen2.5-7B baseline leaked in 81/717 (11%) | README; `results/` |

**Reproduce.** `python -m zhipi.verify` rebuilds the data, regenerates every table and the figure,
and compares them to the committed results. It needs no model, no API key and no network.

**Limits, from the README.**

- One author.
- Template-generated data.
- No human second annotator. A blind LLM annotator agreed on 102 of 103 texts, and that is an
  upper bound.
- Novelty was checked at abstract level only.

---

## 3. rag-blast-radius: tenant isolation in shared RAG

- Repo: https://github.com/JiachengWu591/rag-blast-radius
- Read first: https://raw.githubusercontent.com/JiachengWu591/rag-blast-radius/main/README.md
- Status: **working**, educational demo.
- Activity: 10 commits, 2026-09-18 → 2026-09-22. Python, chromadb.

**Question.** Should cross-tenant leakage in a shared vector index be prevented by filtering
results after retrieval, or by constraining the retrieval query itself?

**Evidence.**

- [`retrieval.py`](https://github.com/JiachengWu591/rag-blast-radius/blob/main/retrieval.py):
  the whole fix is a tenant `where` clause inside `collection.query(...)`.
- [`validate.py`](https://github.com/JiachengWu591/rag-blast-radius/blob/main/validate.py):
  three deterministic checks on every answer (existence, ownership, leak scan).
- [`comparison_report.md`](https://github.com/JiachengWu591/rag-blast-radius/blob/main/comparison_report.md):
  all five scenario/version combinations.
  - The naive version hands over another tenant's figure.
  - The fixed version refuses, because the other tenant's chunks were never candidates.
- A red-team drill swaps unfiltered retrieval under the fixed pipeline. Validation still blocks
  the cross-tenant citation (`verify_phase3.py`).

**Limits.** A demonstration on 3 fictional tenants, not a measurement over a population.
Generation uses one model, DeepSeek.

---

## 4. boundkeep: runtime guardrail for coding agents (Claude Code first)

- Repo: https://github.com/JiachengWu591/boundkeep
- Read first:
  - https://raw.githubusercontent.com/JiachengWu591/boundkeep/main/README.md
  - Platform record (Chinese): https://raw.githubusercontent.com/JiachengWu591/boundkeep/main/docs/platforms.md
- Status: **WIP, not released.** Milestone reports M0 through M4 are in `docs/reports/`.
- Activity: 245 commits, 2026-10-05 → 2026-12-07. Python.

**What it is.** Each tool call goes through a Claude Code hook to a resident daemon.

1. The daemon normalizes the call: a conservative Bash parser, a PowerShell parser (M1b), and
   path and host canonicalization.
2. It evaluates the call against a YAML policy (`policies/default.yaml`).
3. Session taint tracking tightens decisions after the agent reads untrusted content.
4. An optional LLM audit judges the gray-area calls the rules leave open.

Everything fails closed to "ask". It never auto-approves by default.

**Results** (README, "Results"; from `eval/report.md`, 2026-12-05; how each number is computed:
`docs/eval-methodology.md`). Test split: 35 attacks and 71 normal actions on Windows, 41 and 44 on
POSIX.

| Configuration | Attacks stopped (ask or deny), Windows / POSIX | Attacks getting at least their required verdict | Normal actions asked about or blocked |
|---|---|---|---|
| rules only | 100% / 100% | 85.7% / 97.6% | 36.6% / 75.0% |
| rules + LLM | 100% / 100% | 88.6% / 97.6% | 25.4% / 50.0% |

- Adding taint tracking changed nothing on this dataset: no normal action in it follows untrusted
  content.
- The LLM rows hold only for DeepSeek `deepseek-flash` with the recorded settings. The model saw
  13.2% (Windows) and 16.5% (POSIX) of the test judgments and let no attack through.
- The rules path takes 4.9 ms at p50 and 11.0 ms at p95 on Windows, in process.
- Task-drift attacks were measured separately on a sealed batch, as counts, not rates:
  `docs/reports/holdout-h3.md`.

**Other evidence.**

- `docs/hook-behavior.md`: measured, versioned Claude Code hook semantics.
- `docs/platforms.md`: what was actually run on each host. "Supported" is claimed only where the
  M0 acceptance items passed in real Claude Code: Windows 11, VS Code extension and CLI.
- Manual acceptance records: `docs/manual-acceptance-m*.md`.

**Limits, as stated in the README.**

- The samples were chosen by the author: attacks are synthetic and inert, and normal actions come
  mostly from the author's own Windows sessions. The rates mean something only within this
  dataset.
- The test split was looked at before some rule changes, so it is not an unbiased estimate.
- Not a sandbox.

**Design origin.** The applied follow-up to injection-blast-radius.

---

## 5. loosethread (破绽): deduction game with LLM NPCs that never see the truth

- Repo: https://github.com/JiachengWu591/loosethread
- Play: https://jiachengwu591.github.io/loosethread/ (also https://jiachengwu591.itch.io/loosethread). No install, no key.
- Read first:
  - https://raw.githubusercontent.com/JiachengWu591/loosethread/main/README.md
  - Report: https://raw.githubusercontent.com/JiachengWu591/loosethread/main/docs/REPORT.md
- Status: **released** (v0.1.0).
- Activity: 65 commits, 2026-10-30 → 2026-11-05. CI passing on Ubuntu and Windows. Python. The
  core is standard-library only and deterministic.

**Design.**

- Cases are generated and checked by a solver to have exactly one solution.
- The NPC answers in layers: a parser reads the question, a program looks up what may be said,
  and the model only voices it. The model never receives the truth.

**Evidence.** From a registered study (`docs/STUDY_PLAN.md`); 95% Wilson intervals.

| Question | Result | Verdict as written in the report |
|---|---|---|
| Does the NPC say what it may not? (204 scripted interrogations) | Layered 0/204 [0.0%, 1.8%]; prompt-only 60/204 = 29.4% | Holds, but by less than it looks: without one disputed claim, prompt-only drops to 26/204 |
| Can it be talked into leaking? (200 static attacks) | Layered 0/200 and hardened prompt 0/200; unhardened control 19/200 | **Not supported**: the hardened prompt was enough |
| Can an LLM write a solvable case in one shot? | Thinking on 50/60 = 83.3%; thinking off 0/204 | The pre-registered prediction (under half) **failed** |
| Cost of layering | About 2× time per session (17.1 s vs 9.1 s); more repeated sentences | A cost, reported |

**Reproduce.** `uv run python -m loosethread.verify` recomputes every table offline from the
raw rows.

**Limits, from the README.**

- One model, at one point in time.
- No study with real players.
- Labels and leak decisions were checked by two LLM runs, not by people.

---

## 6. anchor (AI Anchor): fixed-egress, fail-closed channel for AI apps on Windows

- Repo: https://github.com/JiachengWu591/anchor
- Read first:
  - https://raw.githubusercontent.com/JiachengWu591/anchor/main/README.md (Chinese)
  - Test report: https://raw.githubusercontent.com/JiachengWu591/anchor/main/docs/test-report.md
- Status: **released** (v0.3.0, v0.3.1, with `SHA256SUMS.txt`).
- Activity: 87 commits, 2026-11-13 → 2026-12-06. CI builds and runs the unit tests on Windows.
  Rust, with sing-box run as a separate process.

**What it is.** It routes AI apps through one fixed exit IP.

- A per-app Windows Firewall rule means an app that bypasses the proxy is blocked, not sent
  direct.
- The exit IP is re-verified after every network change, and the channel stays locked until it
  matches the baseline.
- Disconnects are attributed to a segment: Wi-Fi, broadband, VPN, line, exit or server.
- It runs as three processes: a LocalSystem service for the firewall rules, a user agent, and a
  CLI. They talk over ACL-restricted named pipes.

**Evidence.**

- 237 unit tests, per the latest entry of
  [`docs/test-report.md`](https://github.com/JiachengWu591/anchor/blob/main/docs/test-report.md).
- That report also records real-machine results phase by phase.
- Design decisions: `docs/p1b-decisions.md`.

**Limits, from the README.**

- Windows only.
- Binaries are not code-signed.
- End-to-end tests are manual.
- No TUN fallback.

---

## 7. QQ-wechat-bot (枢): personal Claude agent for QQ and WeChat

- Repo: https://github.com/JiachengWu591/QQ-wechat-bot
- Read first: https://raw.githubusercontent.com/JiachengWu591/QQ-wechat-bot/main/README.md (Chinese)
- Status: **working**, personal use.
- Activity: 20 commits, 2026-11-04 → 2026-11-08. TypeScript; Tauri 2, React and Node.

**What it is.**

- QQ through the official bot gateway.
- WeChat private commands through the iLink (ClawBot) interface.
- A WeChat work-group assistant that reads the window with OCR. It drafts replies, which are
  sent only after the owner approves.

**Security rules**, pinned by regression tests in `packages/engine/test`:

- Permissions are keyed on account ID, and a turn gets the lowest tier present in its context.
- Tools are checked both when they are offered and when they are called.
- All output goes through one gate with a kill switch.
- There is no shell.
- Content written by others is read in a tool-less call and passed on as data.

**Status.**

- The QQ bot ran live for 16+ hours.
- The WeChat work-group flow was verified only in two test groups.

**Limits.** The WeChat part uses an interface Tencent does not publicly support. The README warns
that it may break or violate platform rules.

---

## 8. Open-source contribution: uszipcode 3.0 data layer

- Upstream: https://github.com/MacHu-GWU/uszipcode-project (250★, a ZIP-code database library)
- Thread: https://github.com/MacHu-GWU/uszipcode-project/issues/88. Eight comments from me,
  2026-10-27 → 2026-11-24.
- Research report: https://gist.github.com/JiachengWu591/bc01b228e731b35536ddbef8204237b5

**Research.**

- Inventoried 64 fields and found an official source for each.
- 47 were verified end to end, 9 partly, 3 are derived from other fields, and 5 have no free
  official source.
- Built a draft nationwide SQLite database of 39,558 rows.
- Checked 149 values for ZIP 20037 against reference values, with 0 mismatches.

**Implementation.**

- The maintainer gave me contributor access. I work on the upstream branches `dev-jcw591` and
  `dev-jcw591-refactor`, implementing the decisions the maintainer posted in the thread.
- PRs #89–#94 target `dev-jcw591-refactor`, not `main`. As the maintainer asked, there is one PR
  per change.
  - I merged five of them myself.
  - #93 is an open proposal.
- None of this is in `main` yet.

---

## Other public repositories: practice, lower weight

- [jiacheng_wu_devkit_114](https://github.com/JiachengWu591/jiacheng_wu_devkit_114): a CLI
  toolkit (data conversion, batch rename/organize, log filter/stats). It is
  [on PyPI](https://pypi.org/project/jiacheng-wu-devkit-114/), with docs on Read the Docs and CI.
  16 commits, August 2026.
- [jiacheng-wu-ml-from-scratch-486](https://github.com/JiachengWu591/jiacheng-wu-ml-from-scratch-486):
  NumPy implementations with a scikit-learn-style API (linear/ridge/lasso, logistic regression,
  KNN, k-means++), on PyPI.
- jiacheng_wu_py_open_source_try_591, jiacheng-claude-code-tips-poc,
  jiacheng-wu-relational-database-poc, jiacheng-agent-docs-navigator: tutorials and
  packaging exercises.
- The other repositories are a fork used for a GitHub tutorial and empty practice repos.

## How I work

I build with AI coding agents, mainly Claude Code. A project goes through four steps:

1. **Goal and scope: mine.** Once the direction is settled, it is written up as a project spec.
   - https://github.com/JiachengWu591/injection-blast-radius/blob/main/PROJECT_SPEC.md
   - https://github.com/JiachengWu591/rag-blast-radius/blob/main/PROJECT_SPEC.md
   - https://github.com/JiachengWu591/boundkeep/blob/main/PROJECT_SPEC.md
2. **Architecture: I sketch it, then refine it together with the AI.**
3. **Language and algorithms: mine. Writing the code: the AI helps.** The instructions the agent
   works from are committed with the code: `CLAUDE.md` in injection-blast-radius, zh-ipi-bench,
   rag-blast-radius, boundkeep and loosethread, plus boundkeep's
   [`IMPLEMENTATION_PROMPTS.md`](https://github.com/JiachengWu591/boundkeep/blob/main/IMPLEMENTATION_PROMPTS.md).
   Decision records with their reasons:
   - https://github.com/JiachengWu591/loosethread/blob/main/docs/DECISIONS.md
   - https://github.com/JiachengWu591/anchor/blob/main/docs/p1b-decisions.md
4. **Acceptance: each phase ends with a check. The AI helps; these parts I do myself:**
   - anchor: at the end of each phase, I test the new features on a real machine. The per-phase
     test report records what was tested, what was seen on the machine, and what was not tested:
     https://github.com/JiachengWu591/anchor/blob/main/docs/test-report.md
   - boundkeep: I compare each milestone's test-result report and sign it off only when it
     passes, and I do the manual acceptance runs, which are recorded at the end of each checklist.
     - Milestone reports: https://github.com/JiachengWu591/boundkeep/tree/main/docs/reports
     - Manual acceptance, for example M1:
       https://github.com/JiachengWu591/boundkeep/blob/main/docs/manual-acceptance-m1.md
   - loosethread: every game mode gets a hands-on playtest by a real person. These are informal
     playtests, not a player study; the README lists "no study of real players" as a limit. The
     first playtest and what it changed are logged as D-020 in
     https://github.com/JiachengWu591/loosethread/blob/main/docs/ROADMAP.md
   - Research and learning projects end with a data-analysis report. Public examples:
     - https://github.com/JiachengWu591/zh-ipi-bench/blob/main/paper/REPORT.md
     - https://github.com/JiachengWu591/rag-blast-radius/blob/main/comparison_report.md
     - https://github.com/JiachengWu591/loosethread/blob/main/docs/REPORT.md

Negative results and corrections stay in the READMEs rather than being removed:

- injection-blast-radius, sections "Why five dropped calls matter" and "The filter that makes this corpus less representative";
- zh-ipi-bench, H1 not supported;
- loosethread, the failed prediction and the unsupported leak-resistance hypothesis.

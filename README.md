# Hi, I'm 刘一苇 Yiwei Liu (lywlywlywlywlyw) 👋

🎓 **M.S. in Artificial Intelligence & Adaptive Systems, Sussex AI Institute** (University of Sussex) · Dean's Medal
🥈 **Kaggle Expert** — 1× Silver, 3× Bronze · rank 521 / 231,409
📍 Hangzhou, China · [Homepage](https://lywlywlywlywlyw.github.io/) · [CV](https://lywlywlywlywlyw.github.io/cv.html) · [Blog](https://lywlywlywlywlyw.github.io/blog.html)

## 🔬 Research interests

**Agent Harness** — building the machinery around the `prompt → model → tool calls → results` loop by hand: tool-calling runtimes, task boards, multi-agent collaboration, context compaction, error recovery — to understand how coding-agent runtimes are really made.

Related threads I keep active: **CV / detection**, **NLP & RAG engineering** (retrieval + grounding, deployable systems), and **reproducible ML engineering**.

Current focus: reliability and evaluation of agent harnesses — context management, error recovery, multi-agent protocols.

---

## 🛠 Flagship: sling

**[sling](https://github.com/lywlywlywlywlyw/sling)** — a small, complete coding agent you can read end to end: ~1,700 lines of Python, one agent loop, nine Pydantic-defined tools, one file per subsystem. Streaming output, exponential-backoff retries, token-level compaction, session memory, a single-file TUI — works with any OpenAI-compatible endpoint (DeepSeek, AMD Radeon Cloud, …).

sling doubles as a living experiment in running an OSS community under bot pressure: every issue carries a claim flow (star → comment → wait for assignment → PR), every contributor gets a short human-verification, and every PR passes CodeRabbit + GitGuardian before review. The pipeline caught farm accounts on day one and shipped real contributions from verified humans the same day.

Other builds: [TaskPal](https://github.com/lywlywlywlywlyw) (local AI work assistant, hand-written ReAct loop + SSE), [mini agent loop](https://github.com/lywlywlywlywlyw/mini-agent-loop) (understand the loop in 352 lines), YOLO equipment recognition + RAG Q&A (Hikvision Robotics), [ZhiShan AI](https://github.com/lywlywlywlywlyw/ai-recipe-generator) (Chinese recipe generator, RAG over 2,918 recipes), plus Kaggle work in waveform inversion / ECG / ARC Prize / BirdCLEF.

---

## ✅ Merged open-source contributions

| Project | PR | What |
|---|---|---|
| AndriiShramko/shramko-analog-fpv-link | [#389](https://github.com/AndriiShramko/shramko-analog-fpv-link/pull/389) | Picture gallery: mark recordings with no usable frame, refuse a file output name — with a regression test that fails on the old code (`1c52cd3`) |
| Tejo0507/anyface | [#243](https://github.com/Tejo0507/anyface/pull/243) | Document CLI exit codes, including a finding you will not find in the docs: `--completion tcsh` exits 1, not 2 (`29f7eb2`) |

## 🔄 Open, waiting for review

| Project | PR | What |
|---|---|---|
| datawhalechina/hello-agents | [#1131](https://github.com/datawhalechina/hello-agents/pull/1131) | Extra15: what a 3700-line coding agent taught me about agent pitfalls |
| datawhalechina/hello-agents | [#1133](https://github.com/datawhalechina/hello-agents/pull/1133) | Extra16: twelve agent interview questions (hallucination / context / permissions / memory) with 45 figures |
| S3DFX-CYBER/FindMyGSoC | [#2207](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2207) | Precache privacy.html in the service worker (CodeRabbit: minimal merge risk, SonarCloud quality gate passed) |
| anpawo/video-code | [#502](https://github.com/anpawo/video-code/pull/502) | Regression test: `ThereAndBackWithPause` holds its peak |
| sis-inf/ChuspaCalc | [#2678](https://github.com/sis-inf/ChuspaCalc/pull/2678) | Test coverage for weighted mean statistics |

---

## 📫 Contact

Happy to talk about agent harnesses, research, internships and project collaborations — the fastest way is email: [wliuyiwei@163.com](mailto:wliuyiwei@163.com)

---

![GitHub stats](https://github-readme-stats.vercel.app/api?username=lywlywlywlywlyw&show_icons=true&hide_rank=false)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=lywlywlywlywlyw&layout=compact&langs_count=6)

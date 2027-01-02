# Hi, I'm Evan 👋

🎓 **M.S. in Artificial Intelligence & Adaptive Systems, Sussex AI Institute**· Dean's Medal
🥈 **Kaggle Expert** — 1× Silver, 3× Bronze · rank 521 / 231,409
📍 Hangzhou, China · [Homepage](https://lywlywlywlywlyw.github.io/) · [CV](https://lywlywlywlywlyw.github.io/cv.html) · [Blog](https://lywlywlywlywlyw.github.io/blog.html)

## 🔬 Research interests

**Agent Harness** — building the machinery around the `prompt → model → tool calls → results` loop by hand: tool-calling runtimes, task boards, multi-agent collaboration, context compaction, error recovery — to understand how coding-agent runtimes are really made.

Related threads I keep active: **CV / detection**, **NLP & RAG engineering** (retrieval + grounding, deployable systems), and **reproducible ML engineering**.

Current focus: reliability and evaluation of agent harnesses — context management, error recovery, multi-agent protocols.

---

## 🛠 Flagship: sling

**[sling](https://github.com/lywlywlywlywlyw/sling)** — a small, complete coding agent you can read end to end: ~3,000 lines of Python, one agent loop, nine Pydantic-defined tools, one file per subsystem. Streaming output, exponential-backoff retries, token-level compaction, session memory, a single-file TUI — works with any OpenAI-compatible endpoint (DeepSeek, AMD Radeon Cloud, …).

sling doubles as a living experiment in running an OSS community under bot pressure: every issue carries a claim flow (star → comment → wait for assignment → PR), every contributor gets a short human-verification, and every PR passes CodeRabbit + GitGuardian before review. The pipeline caught farm accounts on day one and shipped real contributions from verified humans the same day.

[![sling issues](https://img.shields.io/github/issues/lywlywlywlywlyw/sling?label=sling%20open%20issues)](https://github.com/lywlywlywlywlyw/sling/issues)
[![sling stars](https://img.shields.io/github/stars/lywlywlywlywlyw/sling?style=social)](https://github.com/lywlywlywlywlyw/sling/stargazers)

---

## Open source

Here are my recent merged contributions to other projects.

- [FindMyGSoC](https://github.com/S3DFX-CYBER/FindMyGSoC) · [#2207](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2207) — Precached privacy.html in the service worker so offline navigation stops falling back to index.html; cache-name bump plus an install precache assertion
- [shramko-analog-fpv-link](https://github.com/AndriiShramko/shramko-analog-fpv-link) · [#389](https://github.com/AndriiShramko/shramko-analog-fpv-link/pull/389) — Picture gallery now says when a recording gave no picture, and refuses an output name that is already a file
- [anyface](https://github.com/Tejo0507/anyface) · [#243](https://github.com/Tejo0507/anyface/pull/243) — Documented the CLI exit codes, including a finding missing from the docs: `--completion tcsh` exits 1, not 2

# Abhishek Verma 👋

**AI Engineer in Gurugram, India · Harness engineering and LLM evaluation**

🌐 **Website:** [abhishekcpp007.github.io](https://abhishekcpp007.github.io)

**AI Engineer focused on harness engineering: I build the systems that run LLM coding agents and test whether they can do real software work.** I have built a coding agent that works with multiple model providers, runs commands in a sandbox and recovers from crashes. I also build evaluation pipelines that turn merged GitHub pull requests into tasks, run agents on them in Docker, and grade the results with hidden tests, AI judges and anti-cheating checks.

I'm looking for agent harness, LLM evaluation and Python backend roles, remote or with relocation. I can join immediately.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhisekverma007-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhisekverma007/)
[![LeetCode](https://img.shields.io/badge/LeetCode-akvikramaditya007cppcoder-FFA116?logo=leetcode&logoColor=black)](https://leetcode.com/u/akvikramaditya007cppcoder/)

---

## 🏗️ Hypersonic: an AI coding agent

[Hypersonic](https://github.com/abhishekcpp007/hypersonic) is a coding agent harness: the system around an AI model that lets it read code, run commands and finish a task safely.

- One FastAPI server streams every reply to a terminal UI and a web UI. It runs Claude or any OpenAI-style model, including local ones through Ollama.
- Each shell command is parsed and checked against permission rules, then run inside a macOS or Linux sandbox.
- I work on Windows, so I'm porting it there too. My build runs natively through Git Bash. Windows has no built-in sandbox for this, so it asks for approval before commands that change files.
- Built-in RAG search over docs, code and past chats, with an evaluator that scores how well it retrieves.
- Passed 11/11 stress checks across reconnect, abort and crash-recovery rounds, including 200 dropped event streams with no stuck readers or leaked file handles.

---

## 🤝 Open-source contributions

7 merged pull requests in 7 open source projects.

| Project | ⭐ | PR | Status | What I fixed |
|---|---|---|---|---|
| [**virtualenv**](https://github.com/pypa/virtualenv) <br><sub>pypa</sub> | 5k | [#3514](https://github.com/pypa/virtualenv/pull/3514) | ![status](https://img.shields.io/github/pulls/detail/state/pypa/virtualenv/3514?label=) | The csh activator never unset `PYTHONHOME`, so the activated interpreter died with `No module named 'encodings'` before running anything |
| [**more-itertools**](https://github.com/more-itertools/more-itertools) <br><sub>more-itertools</sub> | 4.1k | [#1346](https://github.com/more-itertools/more-itertools/pull/1346) | ![status](https://img.shields.io/github/pulls/detail/state/more-itertools/more-itertools/1346?label=) | Type stubs for `concurrent_tee` and `serialize` disagreed with the runtime code |
| [**tox**](https://github.com/tox-dev/tox) <br><sub>tox-dev</sub> | 4k | [#4371](https://github.com/tox-dev/tox/pull/4371) | ![status](https://img.shields.io/github/pulls/detail/state/tox-dev/tox/4371?label=) | A `re.VERBOSE` regex dropped a literal space, so commented-out PEP 723 lines were read as live metadata |
| [**sqlacodegen**](https://github.com/agronholm/sqlacodegen) <br><sub>agronholm</sub> | 2.4k | [#491](https://github.com/agronholm/sqlacodegen/pull/491) | ![status](https://img.shields.io/github/pulls/detail/state/agronholm/sqlacodegen/491?label=) | A column named `registry` wasn't renamed like `metadata`, so generated code warned on import |
| [**parse**](https://github.com/r1chardj0n3s/parse) <br><sub>r1chardj0n3s</sub> | 1.8k | [#286](https://github.com/r1chardj0n3s/parse/pull/286) | ![status](https://img.shields.io/github/pulls/detail/state/r1chardj0n3s/parse/286?label=) | The `e` and `g` types rejected `+nan` and `" inf"`, which `str.format()` itself writes |
| [**nox**](https://github.com/wntrblm/nox) <br><sub>wntrblm</sub> | 1.6k | [#1234](https://github.com/wntrblm/nox/pull/1234) | ![status](https://img.shields.io/github/pulls/detail/state/wntrblm/nox/1234?label=) | `nox --report` crashed on a `Path` parametrize value and left the report file cut off |
| [**flake8-bugbear**](https://github.com/PyCQA/flake8-bugbear) <br><sub>PyCQA</sub> | 1.1k | [#633](https://github.com/PyCQA/flake8-bugbear/pull/633) | ![status](https://img.shields.io/github/pulls/detail/state/PyCQA/flake8-bugbear/633?label=) | B021 never ran on `async def`, so f-string docstrings there were missed |

---

## 💼 Experience

**Quess Corp Limited** · Software Engineer, Agentic Harness Development & Evaluation · Gurugram, India

- Developed a long-horizon agentic evaluation pipeline that rebuilds years-old repository states in Docker and grades LLM coding agents on multi-PR release-range tasks with hidden fail-to-pass tests and regression checks.
- Built the long-horizon task collection pipeline that mined merged GitHub PRs, bundled them by release range, split fix and test patches, built hardened Docker images and pushed them to AWS ECR.
- Worked on an agent evaluation pipeline that runs agents in offline Docker against FastAPI mock APIs with hidden data drift, routes model calls via LiteLLM, grades with an LLM judge council and pytest, and ships Harbor bundles.
- Worked on a three-agent evaluation framework where one agent authors benchmark tasks, one audits them blind, and one coordinates via shared memory, isolating author from auditor against reward hacking, with difficulty proven by signed model runs.
- Worked on the release pipeline that ships tasks only after recomputing bundle and image digests, verifying digital signatures against an external trust root, screening for contamination, and requiring three-party sign-off.

**NavAdr Technologies Solutions** · Software Engineer, Data · India

- Developed REST APIs using Python and FastAPI, with role-based access control.
- Profiled slow analytical SQL in PostgreSQL and rewrote joins and filters to reduce query times.
- Built Python ETL scripts for data validation, transformation and scheduled ingestion on AWS S3.

---

## 🧰 Tech I use

**Languages:** Python · C++ · JavaScript · SQL

**Daily:** Python · Docker · pytest · Git · AWS (ECR, S3) · Linux · GitHub Actions

**LLM and RL:** Claude, GPT and GLM APIs · LLM-as-judge · Hugging Face · Terminal-Bench / Harbor · Multi-SWE-bench · LangChain

**Backend and data:** FastAPI · PostgreSQL · Redis · SQL · Snowflake · ETL pipelines

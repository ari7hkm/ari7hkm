# Arian Hakim

Hi! I'm Arian — an AI engineer at SkyFrame, with a background in Physics and currently pursuing an M.Sc. in Computer Engineering, specializing in Artificial Intelligence. That background is still how I work: break a complicated problem into smaller pieces, look for the pattern, question assumptions. It's also why I'm drawn to AI — not just what models can do, but what we can build around them.

Today I help build the engineering infrastructure behind an animation studio's move toward AI-driven production: agent orchestration systems, AI workflow platforms, and local-first tools, with a focus on making AI practical on accessible hardware.

## What I work on

- **AI systems** — LLM applications, RAG, agent orchestration, prompt engineering and evaluation.
- **Backend & infrastructure** — Python, Django, FastAPI, PostgreSQL, Docker, CI/CD.
- **Machine learning** — from data prep and feature engineering through to model development and honest evaluation.
- **Local AI** — getting models to run well on accessible hardware.

## A few things I've built

Most of my recent work happens at SkyFrame, where several of these are production systems. Some are proprietary, so they're described rather than linked:

- **Harmony** — a self-hosted task-management and agent-orchestration platform with human-in-the-loop review (agents claim work but never mark it done). In daily use by 7–8 studio members; a new task assignment reaches the desktop notifier in ~350 ms. Hardened through a six-phase security audit (all 10 findings fixed), guarded by 318 backend tests — and consistently delivered through CI/CD.
- **Prompt Studio** — a local-first prompt-validation and rewriting system for AI video generation; client prompts never leave the machine. Retrieval-grounded rewriting (BM25 + pgvector), 93% hits@3 on a held-out eval, shipped in four weeks on a 4 GB GPU.
- **Sky Lab** — a visual platform for composing AI workflows: LLM agents, image/video generation, and ComfyUI pipelines as node graphs on isolated per-user engines. I designed the provider proxy that makes vendor clouds architecturally unreachable (a CI guard fails the build if any code path can reach one). Co-developed with a senior engineer across 17 merged PRs; passed two security audits (27/27 findings fixed); 9 releases in ~5 weeks.

## Outside the studio

- **Applied ML** — CNN defect detection (96% test accuracy, Grad-CAM), RNA-Seq tumor-subtype classification (98.8% weighted F1 from ~20k gene features), and NASA C-MAPSS turbofan RUL prediction (R² 0.82).
- **Open source** — two merged pull requests to TwinDesk.
- **Teaching** — physics & math instructor for 30+ students; explaining an idea until it's simple is how I check I actually understand it.

## Currently

Building AI infrastructure at SkyFrame and exploring the intersection of machine learning and software engineering. Open to AI engineering and applied-ML roles, locally or remotely.

## Find me elsewhere

- [LinkedIn](https://linkedin.com/in/arian-hakim)
- [Email](mailto:arianhakim90@gmail.com)
- [GitHub](https://github.com/ari7hkm)

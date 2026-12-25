<!-- Profile README for github.com/slee7286 -->

<h1 align="center">Hi, I'm Siheon Lee 👋</h1>

<p align="center">
  <strong>AI/ML engineer building optimisation, data, and full-stack software systems</strong>
</p>

<p align="center">
  <a href="https://github.com/slee7286">GitHub</a> •
  <a href="https://www.linkedin.com/in/siheon-lee/">LinkedIn</a> •
  <a href="#work-experience">Work Experience</a> •
  <a href="#selected-work">Selected Work</a> •
  <a href="#coursework">Coursework</a>
</p>

---

## About

I'm in the second year of my BSc in Economics, Finance and Data Science at **Imperial College London** (2025–2028). I'm particularly interested in AI infrastructure, industrial machine learning and quantitative engineering.

- President of Imperial's [Economics, Finance & Data Science Society](https://imperial-efds.com/) and Vice President of the Data Science Society
- Completed Stanford's **AI Professional Program** on a full scholarship, studying machine learning, natural language processing and reinforcement learning
- Selected for **Y Combinator's Paris Startup School 2026** as one of 400 participants from over 4,000 applicants
- Outside engineering, I play piano, run, go caving and volunteer with Open Age

## What I'm Building Now

- Search tools that trace engineering decisions back to the original messages, issues and pull requests
- A local software factory that runs coding agents in parallel and checks their patches independently
- Experiments in lossless compression, from encoding transformer weights to shrinking the compressor itself
- A [machine learning research environment](https://github.com/slee7286/AI-research) for checking proofs in optimisation and statistical learning theory with Lean 4

## Work Experience

- **Google — Student Ambassador (May 2026–present)** · Selected from over 300,000 applicants worldwide. I introduce students to Google technologies through campus events and Imperial's Google Developer Group.
- **[Flux Search](https://fluxsearch.io/) — Co-Founder & Head of Technology (Jul 2026–present)** · I lead engineering at Flux, which joined the NVIDIA Inception Programme. Our [search service](https://github.com/slee7286/flux-knowledge-base) combines keyword and vector search across Slack, Linear, GitHub and Attio. The [agent](https://github.com/slee7286/flux-agent) cites the original sources behind each answer.
- **Deep.Meta — Reinforcement Learning Engineer Intern (Jul–Sep 2026)** · Optimised a CP-SAT planner for steel rolling, cutting yield loss by **32%** and saving an estimated **£383,000 per month** in material costs. My XGBoost detector reduced false positives by **97%** (78 to 2) in testing.
- **Really Good Culture — Full-Stack Engineer Intern (Jul–Oct 2026)** · Built an XGBoost pipeline for retail forecasting across 20 data feeds. It reduced mean absolute error by **41%** against a last-value baseline and tripled median lead time.
- **EduNova — Software Engineer Intern (Jun–Aug 2026)** · Built lesson history filters with TypeScript and Next.js. Automated contract generation from LaTeX compilation through email delivery.

## Selected Work

### Hackathon Builds and Rocketry

- **[Model to Market — The Quantitative Hack 2026](https://github.com/slee7286/model-to-market-the-quantitative-hack-2026)** · **Finalist.** Built a volatility-managed momentum strategy for FX and crypto with backtesting, exposure limits and live execution in MetaTrader 5.
- **[Speech-Therapy.ai — HackEurope 2026](https://github.com/slee7286/hackeurope2026)** · **Winner, Avelios Medical Best AI-Powered Healthcare Solution.** Our app turns a short conversation into personalised speech exercises in a familiar accent for people with post-stroke aphasia.
- **[Rocket State Estimation — Imperial College London Rocketry](https://github.com/icl-rocketry/State-Estimator-Simulink/tree/19_state_EKF)** · Developed a 19-state extended Kalman filter in MATLAB and Simulink. It combines seven sensor inputs to estimate flight state in real time. I validated the estimates against a physics model for EuRoC 2026.
- **[Flareify — ETH Oxford 2026](https://github.com/slee7286/eth-oxford-26-submission)** · Built a prototype for trading gas futures and hedging stablecoin depegs on Flare Coston2. It combines Solidity contracts, a Next.js frontend and price oracles written in Python and Node.js.

### Systems and Infrastructure

- **[Apache DataFusion Lab](https://github.com/slee7286/datafusion-lab)** · Traced a `FIRST_VALUE` overflow to dictionary keys assigned by row position and tested a local fix on **70,000 groups**. In a [Rust benchmark](https://github.com/slee7286/datafusion-lab/blob/main/16550/packing-probe/results.csv) with 8,192 rows and three distinct strings, packing cut output buffer capacity from 224 to 37 KiB but increased conversion time from 43 to 104 µs.
- **[Hutter Prize Lossless Compression Research](https://github.com/slee7286/hutter-prize)** · Cut the combined size of the compressor and self-extracting archive by [**104,104 bytes**](https://github.com/slee7286/hutter-prize/blob/main/research/experiments/README.md) compared with my first local build, including [52,022 bytes from encoding transformer weights](https://github.com/slee7286/hutter-prize/blob/main/research/experiments/transformer-weight-integration-result.md). Both builds reused the same compressed Wikipedia data. I haven't yet verified a full compression and decompression run.
- **[Software Factory](https://github.com/slee7286/software-factory)** · Built a Python harness that runs coding agents in isolated Docker containers. An [independent verifier](https://github.com/slee7286/software-factory/blob/main/src/software_factory/verification.py) applies each patch to a clean Git worktree and runs its own checks. The [SWE-bench Verified adapter](https://github.com/slee7286/software-factory/blob/main/src/software_factory/swebench.py) keeps reference solutions hidden from the agent.

### Machine Learning and Quantitative Research

- **[Mini-GPT with Rotary Embeddings](https://github.com/slee7286/XCS224N-Work/tree/main/XCS224N%20A5/src/submission)** · Pretrained a compact GPT on Wikipedia. Rotary embeddings improved benchmark performance by **2.3×** over the basic positional embeddings.
- **[EFDS AI Knowledge & Operations Platform](https://github.com/slee7286/efds-knowledge-base)** · Built the [Next.js website](https://github.com/slee7286/efds-site), committee task board and [FastAPI assistant](https://github.com/slee7286/efds-agent) as our society grew from 300 to 800 members. The assistant searches **2,200+ messages and documents**, streams answers with citations and uses PostgreSQL row-level security to control access.
- **[Cherokee–English Neural Translation](https://github.com/slee7286/XCS224N-Work/tree/main/XCS224N%20A4/src)** · Trained a sequence-to-sequence model with a bidirectional LSTM encoder, achieving **11.77 BLEU** on a parallel Bible corpus.
- **[MuJoCo Physics Simulations](https://github.com/slee7286/XCS234-Work/tree/main/XCS234-A3/src/submission)** · Applied REINFORCE with variance reduction to hopping, running and inverted-pendulum control.
- **[Warfarin Dosage Bandits](https://github.com/slee7286/XCS234-Work/tree/main/XCS234-A5/src)** · Compared fixed-dose, clinical and pharmacogenetic dosing strategies and implemented LinUCB, epsilon-greedy and Thompson sampling.

### Other Projects

- **[QRT Coding Challenge](https://github.com/slee7286/qrt-c3-26-submissions)** · Reconstructs fragmented pages and solves Masyu and word search puzzles.
- **[Optibook Replay](https://github.com/slee7286/optiver-coding-challenge-26)** · Compares momentum and microprice signals after spreads and trading costs.
- **[Poker Simulator](https://github.com/slee7286/efds-y1-challenge-poker-sim)** · Simulates Texas Hold'em hands to test whether pre-flop aggression predicts wins.
- **[Retail Intelligence Dashboard](https://github.com/slee7286/retail-dashboard-project)** · Compares 130 consumer transcripts with product claims and pricing.
- **[EFDS Recruiting](https://github.com/slee7286/efds-recruiting)** · Tracks public vacancies and keeps personal application data local.
- **[Module Knowledge](https://github.com/slee7286/module-knowledge)** · Compiles lectures and tutorials into LaTeX study notes with source citations.
- **[codex-autoapprover](https://github.com/slee7286/codex-autoapprover)** · Experimental Rust launcher for testing session-specific Codex CLI permission hooks.
- **[GeminiFit](https://github.com/slee7286/Reply_Imperial25)** · React workout planner with live voice coaching and personalised training plans.

## Coursework

| Programme | Selected work |
|---|---|
| [Imperial — EFDS Year 2](https://github.com/slee7286/Module_Work_Y2) | Machine Learning, Econometrics 1, Microeconomics 2, Corporate Finance and Capital Markets |
| [Imperial — EFDS Year 1](https://github.com/slee7286/Module_Work_Y1) | Mathematical Foundations, Probability and Statistics, Data Structures and Algorithms, Introduction to Data Science, Economics and Finance |
| [Stanford — Machine Learning](https://github.com/slee7286/XCS229-Work) | Statistical learning, classification, neural networks and independent component analysis |
| [Stanford — NLP with Deep Learning](https://github.com/slee7286/XCS224N-Work) | Word vectors, sequence models, translation, attention and language modelling |
| [Stanford — Reinforcement Learning](https://github.com/slee7286/XCS234-Work) | Markov decision processes, policy gradients, continuous control, exploration and contextual bandits |

These repositories contain implementations, experiments, reports and LaTeX notes from Imperial and the Stanford AI Professional Program.

## Tech

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/MATLAB-0076A8?logo=mathworks&logoColor=white" alt="MATLAB" />
  <img src="https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white" alt="Solidity" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=slee7286&color=blueviolet" alt="Profile views" />
</p>

<!---
<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api?username=slee7286&show_icons=true&theme=tokyonight"
    alt="GitHub stats"
  />
</p>

<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=slee7286&layout=compact&theme=tokyonight"
    alt="Top languages"
  />
</p>
-->

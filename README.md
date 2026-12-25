# Hi, I’m Siheon Lee 👋

I’m a second-year Economics, Finance and Data Science student at **Imperial College London**. I co-founded [Flux Search](https://fluxsearch.io/), where I lead engineering.

I want an engineer who asks *“Why did we change this API?”* to find the original discussion. At Flux, our [search engine](https://github.com/slee7286/flux-knowledge-base) combines keyword and vector search across Slack, Linear, GitHub and Attio. Our [agent](https://github.com/slee7286/flux-agent) links each answer back to the relevant messages and issues.

[LinkedIn](https://www.linkedin.com/in/siheon-lee/) · [Imperial EFDS Society](https://imperial-efds.com/) · [All repositories](https://github.com/slee7286?tab=repositories)

## Selected projects

### [Software Factory](https://github.com/slee7286/software-factory)

My Python harness runs coding agents in isolated Docker containers. A [separate verifier](https://github.com/slee7286/software-factory/blob/main/src/software_factory/verification.py) applies each patch to a clean Git worktree and runs its own checks. The [SWE-bench Verified adapter](https://github.com/slee7286/software-factory/blob/main/src/software_factory/swebench.py) keeps the reference solutions hidden from the agent.

### [DataFusion lab](https://github.com/slee7286/datafusion-lab)

How can three distinct strings overflow a 16-bit dictionary key? I [traced the overflow](https://github.com/slee7286/datafusion-lab/blob/main/16550/repro.sql) in Apache DataFusion’s `FIRST_VALUE` to keys assigned by row position and tested a local fix on **70,000 groups**.

In my [Rust benchmark](https://github.com/slee7286/datafusion-lab/blob/main/16550/packing-probe/results.csv) on 8,192 rows, packing those three strings cut output buffer capacity from 224 to 37 KiB but increased conversion time from 43 to 104 µs.

### [Hutter Prize compression experiments](https://github.com/slee7286/hutter-prize)

By [packing 1,554 probabilities into 11 bits each](https://github.com/slee7286/hutter-prize/blob/main/research/experiments/packed11.md), I cut the combined size of the compressor and self-extracting archive by **1,862 bytes** in a local build. The compressed Wikipedia text stayed byte-for-byte identical.

### [Imperial EFDS platform](https://github.com/slee7286/efds-knowledge-base)

As president of Imperial’s EFDS Society, I helped grow membership from 300 to 800. I built our [Next.js website](https://github.com/slee7286/efds-site) and a [FastAPI assistant](https://github.com/slee7286/efds-agent) that answers questions using **2,200+ messages and documents**. PostgreSQL row-level security determines which sources each member can see.

## 2026 internships

**Deep.Meta** · Reinforcement Learning Engineer Intern

I optimised a CP-SAT planner for steel rolling. The **32%** reduction in yield loss translated to an estimated **£383,000 per month** in material savings. My XGBoost fault detector cut false alarms from 78 to 2 in testing.

**Really Good Culture** · Full-Stack Engineer Intern

I built a retail forecasting pipeline with XGBoost. It reduced mean absolute error by **41%** against a last-value baseline and tripled median lead time.

## Hackathons and rocketry

| Project | What we built |
| --- | --- |
| [Speech-Therapy.ai](https://github.com/slee7286/hackeurope2026) | Personalised speech exercises in a familiar accent for people with post-stroke aphasia. **Avelios Medical track winner, HackEurope 2026.** |
| [Rocket state estimator](https://github.com/icl-rocketry/State-Estimator-Simulink/tree/19_state_EKF) | A 19-state extended Kalman filter in MATLAB and Simulink that estimates flight state from seven sensors. |
| [Model to Market](https://github.com/slee7286/model-to-market-the-quantitative-hack-2026) | An FX and crypto momentum strategy with backtesting, exposure limits and live execution in MetaTrader 5. **Finalist, The Quantitative Hack 2026.** |
| [Flareify](https://github.com/slee7286/eth-oxford-26-submission) | A prototype for trading gas futures and hedging stablecoin depegs on the Flare Coston2 testnet at ETH Oxford 2026. |

<details>
<summary><strong>Research and coursework</strong></summary>

I’m using Lean 4 to check proofs in [optimisation and statistical learning theory](https://github.com/slee7286/AI-research).

During Stanford’s AI Professional Program, I worked on [independent component analysis](https://github.com/slee7286/XCS229-Work/blob/main/XCS229-PS5/src-ica/submission.py), [rotary embeddings for a small GPT](https://github.com/slee7286/XCS224N-Work/blob/main/XCS224N%20A5/src/submission/attention.py), [Cherokee–English translation](https://github.com/slee7286/XCS224N-Work/blob/main/XCS224N%20A4/src/submission/nmt_model.py), [policy gradients in MuJoCo](https://github.com/slee7286/XCS234-Work/blob/main/XCS234-A3/src/submission/policy_gradient.py) and [contextual bandits](https://github.com/slee7286/XCS234-Work/blob/main/XCS234-A5/src/submission.py).

At Imperial, I built a [LaTeX pipeline](https://github.com/slee7286/module-knowledge) that turns lecture and tutorial materials into [source-linked study notes](https://github.com/slee7286/Module_Work_Y2).

</details>

---

I’m also vice president of Imperial’s Data Science Society and a 2026 Google Student Ambassador. In my spare time, I play piano, run and go caving.

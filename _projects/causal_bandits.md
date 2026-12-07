---
layout: page
title: Causal Bandits
published: true
description: Sequential intervention design for efficient and robust decision-making.
img: assets/thumbnails/causal_bandits_thumbnail.jpeg
importance: 3
category: work
permalink: /projects/causal_bandits/
related_publications: varici2023causal,yan2024robust
---

<style>
.bandit-project { --bandit-accent: #286f70; }
.bandit-project .bandit-eyebrow { color: var(--bandit-accent); font-size: .72rem; font-weight: 700; letter-spacing: .12em; }
.bandit-project h2 { font-size: 1.5rem; margin-top: 2.2rem; }
.bandit-project .bandit-intro h2 { font-size: clamp(1.65rem, 3vw, 2.15rem); line-height: 1.25; margin: .55rem 0 1rem; font-weight: 500; }
.bandit-project .bandit-lead { font-size: 1.1rem; line-height: 1.65; }
.bandit-project .bandit-visual { background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-radius: 14px; overflow: hidden; margin: 2rem 0; }
.bandit-project .bandit-visual-header { padding: 1.4rem 1.5rem 0; }
.bandit-project .bandit-visual-header h2 { margin: .4rem 0 1.3rem; font-size: 1.45rem; }
.bandit-project .bandit-stages { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); }
.bandit-project .bandit-stage { padding: 0 1.1rem 1.2rem; }
.bandit-project .bandit-stage + .bandit-stage { border-left: 1px solid var(--global-divider-color); }
.bandit-project .bandit-stage h3 { font-size: .94rem; font-weight: 600; margin: 0 0 .5rem; }
.bandit-project .bandit-stage p { font-size: .8rem; line-height: 1.5; min-height: 3.6rem; }
.bandit-project .bandit-stage svg { display: block; width: 100%; height: auto; background: white; border-radius: 10px; }
.bandit-project figcaption { border-top: 1px solid var(--global-divider-color); padding: 1rem 1.5rem; font-size: .83rem; line-height: 1.6; }
.bandit-project .bandit-paper { padding: 1.6rem 0; border-top: 1px solid var(--global-divider-color); }
.bandit-project .bandit-paper h3 { font-size: 1.25rem; line-height: 1.4; margin: .5rem 0 .7rem; }
.bandit-project li { margin-bottom: .5rem; }
.bandit-project .bandit-links { display: flex; flex-wrap: wrap; gap: .6rem; margin-top: 1rem; }
.bandit-project .bandit-links a { border: 1px solid var(--bandit-accent); border-radius: 5px; padding: .35rem .85rem; font-size: .83rem; font-weight: 700; color: var(--global-text-color); text-decoration: none; }
.bandit-project .bandit-links a:hover, .bandit-project .bandit-links a:focus-visible { background: var(--bandit-accent); color: white; }
.bandit-project .bandit-equation { overflow-x: auto; padding: .2rem 0; text-align: center; }
.bandit-project .bandit-note { font-size: .86rem; line-height: 1.6; color: var(--global-text-color-light); }
html[data-theme="dark"] .bandit-project { --bandit-accent: #80c6c2; }
html[data-theme="dark"] .bandit-project .bandit-links a:hover, html[data-theme="dark"] .bandit-project .bandit-links a:focus-visible { color: #132c2c; }
@media (max-width: 650px) {
  .bandit-project .bandit-stages { grid-template-columns: 1fr; }
  .bandit-project .bandit-stage { padding: 1.1rem 1.5rem; }
  .bandit-project .bandit-stage + .bandit-stage { border-left: 0; border-top: 1px solid var(--global-divider-color); }
  .bandit-project .bandit-stage p { min-height: 0; }
  .bandit-project .bandit-stage svg { max-width: 280px; margin: 0 auto; }
}
</style>

<div class="bandit-project" markdown="1">

<div class="bandit-intro" markdown="1">
<span class="bandit-eyebrow">PROJECT SUMMARY</span>

When we sequentially take actions (e.g., design experiments) on a complex system, it is crucial to identify which actions lead to better outcomes (e.g., a desired clinical outcome, maximizing revenue, localizing root causes of failures).

Causal bandits (CBs) provide a principled framework for sequential decision-making in structured systems, where actions correspond to interventions on a network, and outcomes depend on how these interventions propagate through interconnected components. By explicitly modeling cause–and–effect relationships, CBs move beyond classical bandit formulations that treat actions as independent alternatives, enabling structure-aware generalization across interventions and substantially improved learning efficiency.

The challenge is the number of choices: even two options per variable (intervene or not-intervene) creates exponentially many combinations. Yet these choices act on the same system. **Learning a mechanism under one intervention can help predict the outcomes of others**, allowing us to share information across actions instead of learning each separately.

Our work develops this approach without requiring prior knowledge of intervention outcome distributions. The **JMLR paper** establishes algorithms and regret guarantees for fixed mechanisms; the **JSAIT paper** makes intervention selection robust to temporal model fluctuations.

## The setting and core idea

We consider a known **directed acyclic graph (DAG)** with continuous variables and unknown **linear structural equations**. Each node has an observational mechanism and a **soft-intervention mechanism**, which changes how it responds to its parents without necessarily removing their influence.

At each round, the learner intervenes on a subset of nodes, observes all variables, and receives the value of a designated reward node. With $$N$$ nodes, there are $$2^N$$ actions, including no intervention. We estimate **two local mechanisms per node** and combine them through the graph to evaluate these actions.

<!-- All explanatory text lives here; the include contains only the graph drawings. -->
<figure class="bandit-visual" aria-labelledby="bandit-visual-caption">
  <div class="bandit-visual-header"><span class="bandit-eyebrow">THE CORE IDEA</span><h2>All intervention choices share causal mechanisms.</h2></div>
  <div class="bandit-stages">
    <div class="bandit-stage">
      <h3>01 / Observe</h3>
      <p>Each variable follows its observational mechanism.</p>
      {% include causal-bandits-visual.html action='observe' %}
    </div>
    <div class="bandit-stage">
      <h3>02 / Change one mechanism</h3>
      <p>Intervene on X₂ while retaining the other mechanisms.</p>
      {% include causal-bandits-visual.html action='single' %}
    </div>
    <div class="bandit-stage">
      <h3>03 / Combine interventions</h3>
      <p>Combine the interventional mechanisms of X₂ and X₃.</p>
      {% include causal-bandits-visual.html action='joint' %}
    </div>
  </div>
  <figcaption id="bandit-visual-caption">Soft interventions retain upstream influence, so their effects—and uncertainty in their estimates—propagate through the graph.</figcaption>
</figure>


We measure **cumulative regret**: reward lost while learning relative to a benchmark that knows the model. Below, $$T$$ is the number of rounds, $$d$$ the maximum in-degree, and $$L$$ the longest directed path length.

<section class="bandit-paper" markdown="1">
<span class="bandit-eyebrow">01 / LEARNING SHARED MECHANISMS · JMLR 2023</span>
### Causal Bandits for Linear Structural Equation Models

Burak Varıcı, Karthikeyan Shanmugam, Prasanna Sattigeri, and Ali Tajer

- **Share information across interventions.** Learn local observational and interventional parameters, then compose them to predict rewards. This requires on the order of $$N(d+1)$$ parameters, rather than a separate reward model for each action.
- **Balance exploration and reward.** **LinSEM-UCB** uses optimistic reward estimates; **LinSEM-TS** uses Thompson sampling over shared model parameters.
- **Establish regret guarantees.** Frequentist regret for LinSEM-UCB and Bayesian regret for LinSEM-TS scale as:

<div class="bandit-equation" markdown="1">
$$\widetilde{\mathcal O}\!\left(d^{L+\frac12}\sqrt{NT}\right).$$
</div>

The bound replaces direct dependence on the number of actions with dependence on graph structure. Effects multiply along causal paths, making rewards nonlinear in the parameters and longer paths harder to learn. Lower bounds establish the unavoidable $$\sqrt T$$ dependence, with a remaining gap in graph parameters.


<div class="bandit-links">
<a href="https://jmlr.org/papers/v24/22-0969.html">Paper ↗</a>
<a href="https://github.com/bvarici/causal-bandits-linear-sem">Code ↗</a>
<a href="{{ '/assets/posters/JMLR_causal%20bandits_poster.pdf' | relative_url }}">Poster ↗</a>
</div>
</section>

<section class="bandit-paper" markdown="1">
<span class="bandit-eyebrow">02 / ROBUSTNESS TO MODEL FLUCTUATIONS · JSAIT 2024</span>
### Robust Causal Bandits for Linear Models

Zirui Yan, Arpan Mukherjee, Burak Varıcı, and Ali Tajer

Mechanisms may fluctuate over time, making past experiments less reliable for future decisions. We retain a fixed, known graph and allow its coefficients to deviate from nominal models.

- **Quantify deviations.** A known budget $$C$$, or an upper bound, captures their frequency or aggregate magnitude.
- **Learn robustly.** **Robust-LCB** combines data-adaptive weighted least squares with confidence sets that account for deviations, then uses a UCB rule to choose interventions.
- **Characterize the robustness cost.** Expected cumulative regret is bounded by:

<div class="bandit-equation" markdown="1">
$$\widetilde{\mathcal O}\!\left(d^{L-\frac12}\left(\sqrt{NT}+NC\right)\right).$$
</div>

The two terms separate learning cost from deviation cost. For fixed graph parameters, $$C=o(\sqrt T)$$ preserves the nearly optimal $$\sqrt T$$ rate. Lower bounds show that linear dependence on $$C$$ is unavoidable in the worst case, up to graph-dependent factors.


<div class="bandit-links">
<a href="https://arxiv.org/abs/2310.19794">Paper ↗</a>
</div>
</section>

</div>

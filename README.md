<h1 align="center">Parallel Lab</h1>

<p align="center">
  <b>Test ideas in parallel. Compare them against one baseline.</b><br/>
  <sub>Devin playbooks for the London AI x Science Hackathon.</sub>
</p>

<p align="center">
  <img alt="Playbooks: Devin" src="https://img.shields.io/badge/playbooks-Devin-2563eb?style=flat-square"/>
  <img alt="GPU compute: Modal" src="https://img.shields.io/badge/GPU%20compute-Modal-0b6249?style=flat-square"/>
  <img alt="Landing page: HTML and JavaScript" src="https://img.shields.io/badge/landing%20page-HTML%20%2B%20JavaScript-303c52?style=flat-square"/>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" alt="One shared evaluation fans out to five Devin experiments, then their result PRs come together in a leaderboard" width="960"/><br/>
  <sub>Animated illustration of the playbook workflow, not a recording of an experiment.</sub>
</p>

<p align="center">
  <a href="#pipeline">Pipeline</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#playbook-reference">Playbooks</a> ·
  <a href="docs/track-ideas.md">Track ideas</a>
</p>

---

## The problem

Running experiments in parallel only helps if their results are comparable. Parallel Lab gives hackathon teams a set of Devin playbooks: the lead session defines a fixed evaluation split, metric, and baseline, then assigns distinct ideas to five or more child sessions. Each child opens a result PR, with GPU work run on Modal, and the lead compares the results in a leaderboard PR.

## Pipeline

```mermaid
flowchart LR
    A["Track problem + ideas"] --> B["Shared eval<br/>Fixed split + baseline"]
    B --> C["5+ Devin sessions<br/>One idea per session"]
    C -->|"GPU work, when needed"| D["Modal"]
    C --> E["One result PR per idea"]
    D --> E
    E --> F["Leaderboard PR<br/>Results vs. baseline"]
```

| Stage | What happens | Playbook |
| --- | --- | --- |
| **Prepare** | Set up sponsor skills in the team repo, then establish the shared evaluation and baseline. | [Setup](playbooks/01_hack_setup.md) · [Lab lead](playbooks/06_parallel_lab.md) |
| **Run** | Give each child one idea and one branch. Use Modal for GPU work. | [Child experiment](playbooks/07_lab_experiment.md) · [Modal GPU](playbooks/02_modal_gpu.md) |
| **Measure** | Score each idea on the frozen split and record its metric and uncertainty (or a single-run caveat) in a result PR. | [Child experiment](playbooks/07_lab_experiment.md) |
| **Compare** | Link the child PRs and compare results against the baseline in one leaderboard PR. | [Lab lead](playbooks/06_parallel_lab.md) |

## Demo

<p align="center">
  <img src="docs/assets/landing-page.webp" alt="Parallel Lab landing page with buttons to add all seven playbooks to Devin or browse them" width="960"/><br/>
  <sub>Screenshot of the landing page served locally from <code>index.html</code>. It shows the playbook entry point, not a running lab.</sub>
</p>

## Quick start

1. Open the [landing page](https://zakee47.github.io/devin-ai-science-lab/) and click **Add all 7 playbooks to Devin**. This opens a Devin session with a prompt to install the playbooks and macros from the [manifest](playbooks/manifest.json). For just one playbook, use its **Create in Devin** button instead.
2. In Devin **Settings → Secrets**, save the required `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` and any optional keys your ideas use: `HF_TOKEN`, `PAPERCLIP_API_KEY`, or `AMASS_API_KEY`. Child sessions cannot use tokens pasted into chat.
3. Run `!hack_setup` against your team's repo. Then run `!parallel_lab` with the repo, track problem, data location, primary metric, and at least five ideas. See the [lab lead playbook](playbooks/06_parallel_lab.md) for the full inputs and validation steps.

### Preview and check locally

The [landing page](index.html) is static: no dependency install or build is needed. This repo has no automated test suite. From the repo root, serve the page and open <http://127.0.0.1:8000/>:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

To smoke-test the page and manifest, run these in another terminal from the same directory:

```bash
curl --fail --silent --show-error --output /dev/null http://127.0.0.1:8000/
python3 -m json.tool playbooks/manifest.json > /dev/null
```

## Playbook reference

| Macro | Playbook |
| --- | --- |
| `!hack_setup` | [Set up the team repo and smoke-test sponsor tools](playbooks/01_hack_setup.md) |
| `!parallel_lab` | [Lead the parallel lab](playbooks/06_parallel_lab.md) |
| `!lab_experiment` | [Run one child experiment](playbooks/07_lab_experiment.md) |
| `!modal_gpu` | [Run GPU experiments on Modal](playbooks/02_modal_gpu.md) |
| `!hf_jobs` | [Run Hugging Face Jobs and build a ZeroGPU demo](playbooks/03_hf_jobs.md) |
| `!paperclip_lit` | [Map the literature with Paperclip](playbooks/04_paperclip.md) |
| `!amass_evidence` | [Gather cited evidence with Amass](playbooks/05_amass.md) |

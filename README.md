# Hand–Eye–Fast Brain

**A biologically inspired control architecture for local desktop agents**

Design-stage technical report · v0.1 · December 2026 · author: [dove-pen](https://github.com/dove-pen) · with DeepSeek (AI design/engineering assistant)

> **Status.** This is a design-stage report, not a peer-reviewed paper. The current prototype implements the deterministic core (P0) and control plane (P1-0) and has been internally tested. Waiting-state repair, the planner-provider interface, trace and crash recovery, the task-card fast path, local 4B perception, and efference-copy/takeover mechanisms are planned, not implemented. No controlled evaluation results are reported. The report makes no claim of state-of-the-art performance or first-of-kind novelty.
>
> **Public use.** All technical ideas and details in this report are publicly dedicated for unrestricted use. The author will not file any patent application and will not assert patent, trade-secret, or confidentiality claims over the technical content. See [PUBLIC-USE.md](PUBLIC-USE.md).

![Target architecture of Hand–Eye–Fast Brain](paper/figures/fig1-architecture.svg)

## Read the report

- [PDF — hand-eye-fast-brain-v0.1.pdf](paper/hand-eye-fast-brain-v0.1.pdf)
- [Markdown source — hand-eye-fast-brain-v0.1.md](paper/hand-eye-fast-brain-v0.1.md)
- [HTML reading version](paper/hand-eye-fast-brain-v0.1.html)
- [Figure 1: target architecture](paper/figures/fig1-architecture.svg)
- [Figure 2: control and recovery state machine](paper/figures/fig2-state-machine.svg)
- [Figure 3: preemption semantics](paper/figures/fig3-preemption.svg)
- [My Story](My-Story.md) — the author's personal companion essay on the project's origins, constraints, and why it is published early

## What the report argues

Biological control systems distribute computation but keep fast, dedicated circuits for gating, stopping, and action selection. The report translates six such principles into **Hand–Eye–Fast Brain (HEFB)**: three layers, four loops, four ledgers, and one deterministic action gate. Its central stance is:

> **The model proposes; the gate disposes.**

The language model proposes plans, repairs, and reports. A deterministic control plane retains authority over whether an action may run, which plan revision it belongs to, what evidence is required before a task counts as complete, and whether execution may resume after a user intervention or a crash. The paper develops seven protocol invariants, describes the implemented P0/P1-0 prototype and its internal tests, and proposes a model-independent conformance-testing approach in which a scripted planner provider injects faults into the control plane without invoking a language model.

The report is deliberately explicit about what is not yet known: it includes a falsifiable evaluation plan, design targets, competing hypotheses, and threats to validity. It is a design hypothesis and a way to test it, not an empirical claim of reliability.

The related-work section is equally deliberate about precedents. Brain-inspired GUI agents (such as BTL-UI), modular brain-inspired planners (MAP), plan-centric interfaces (Plover), transactional verification and bounded repair (CommitJIT), general execution control planes (Faramesh), risk-calibrated safeguards (CORA), and human-oversight timing studies all cover parts of the design. HEFB's claim is the particular integration—desktop-specific, user-preemptible, versioned waiting/repair, no-auto-resume recovery, and model-independent conformance testing—not the invention of those individual ideas.

## What is in this repository

| Path | Content |
|---|---|
| `paper/hand-eye-fast-brain-v0.1.pdf` | The report (21 pages, single-column, 3 figures, 4 tables, 49 references) |
| `paper/hand-eye-fast-brain-v0.1.md` | Markdown source |
| `paper/hand-eye-fast-brain-v0.1.html` | Self-contained HTML rendering |
| `paper/figures/` | Vector figures (SVG) |
| `My-Story.md` | Personal companion essay by the author (not part of the technical evaluation; CC BY-ND 4.0) |
| `PUBLIC-USE.md` | Public-use dedication and patent non-assertion commitment |
| `LICENSE` | CC BY 4.0 for the report text and figures |
| `LICENSE-MY-STORY` | CC BY-ND 4.0 for the personal essay `My-Story.md` |

The current implementation, test suite, and evaluation data are **not** included in this repository. The report describes the prototype's status but does not release the prototype itself. No private paths, credentials, user data, or screenshots are included.

## Citation

If you refer to this report, please cite it as:

```bibtex
@techreport{dovepen2026hefb,
  author      = {dove-pen},
  title       = {Hand--Eye--Fast Brain: A Biologically Inspired Control Architecture for Local Desktop Agents},
  institution = {Hand--Eye--Fast Brain Project},
  year        = {2026},
  month       = dec,
  version     = {0.1},
  type        = {Design-stage technical report},
  note        = {Developed jointly with DeepSeek (AI design/engineering assistant)},
  url         = {https://github.com/dove-pen/hand-eye-fast-brain}
}
```

A machine-readable citation is available in [CITATION.cff](CITATION.cff).

## License

The report's expressive text and figures are released under the [Creative Commons Attribution 4.0 International License](LICENSE). Please attribute the author (`dove-pen`) and link to this repository when reusing that expressive material.

**Technical ideas and methods are broader than CC BY 4.0.** Under [PUBLIC-USE.md](PUBLIC-USE.md), all technical ideas, protocols, architectures, designs, evaluation methods, and implementation details are dedicated to the public domain and covered by an irrevocable patent non-assertion commitment; no attribution, permission, or fee is required to use them, and no patent application will be filed by the author.

[My Story](My-Story.md) is a personal essay and is not part of the technical content dedicated in PUBLIC-USE.md. It is licensed under **CC BY-ND 4.0** ([LICENSE-MY-STORY](LICENSE-MY-STORY)): you may repost or share it unchanged with attribution to dove-pen, but you may not adapt, remix, transform, or build upon it. Please also do not use it for sensationalized “child prodigy” narratives.

## Discussion

Comments, corrections, and critiques are welcome via GitHub Issues. The report argues that control authority and recovery should be treated as first-class, testable parts of agent design; criticism of the protocol, the biological framing, or the evaluation plan is particularly useful.

## Acknowledgment

This report was jointly conceived and developed by the author and **DeepSeek**, an AI design/engineering assistant. DeepSeek contributed to literature search and verification, structural review, protocol articulation, drafting, and figure preparation. The author is responsible for the final content and any errors.

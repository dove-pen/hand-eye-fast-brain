# Hand–Eye–Fast Brain: A Biologically Inspired Control Architecture for Local Desktop Agents

**Author:** dove-pen  
**AI design/engineering collaborator:** DeepSeek  
**Project:** Hand–Eye–Fast Brain  
**Version:** 0.1 — design-stage technical report, December 2026

> **Status.** This is a design-stage technical report, not a peer-reviewed paper. P0 (deterministic core) and P1-0 (control plane) are implemented in a private Windows 11 prototype and have been internally tested. The waiting/repair protocol, planner-provider interface, session persistence and trace, task-card fast path, local 4B model, and efference-copy/takeover mechanisms are planned, not implemented. No controlled P2 evaluation has been run. This report makes no claim of state-of-the-art performance or first-of-kind novelty. **All technical ideas and details are publicly dedicated for unrestricted use; the author will not seek patent protection (see Public-Use and Patent Non-Assertion Commitment).**

## Abstract

Desktop computer-use agents have become substantially more capable, but their reliability is limited by failures that task-success metrics do not capture: an agent may keep executing a plan after the user has taken control, report completion without evidence, or repeat stale work after a crash. We argue that these are not only model-capability problems; they are control problems. Biological control systems offer a different allocation of authority: perception is gated, protective and selection circuits act quickly, local sensorimotor loops handle execution, action is accompanied by predictions of its sensory consequences, errors change subsequent control, and expensive deliberation is reserved for rare moments. We translate six such principles into the design of **Hand–Eye–Fast Brain (HEFB)**, a local desktop agent architecture with three layers, four loops, four ledgers, and one deterministic action gate. The slow language model proposes plans and repairs; it does not hold authority over action, verification, or stopping. We develop a control-plane protocol with seven invariants, including user precedence over model proposals, version-bound actions that invalidate stale plans, a recoverable waiting state with bounded repair, evidence-gated completion, and recovery without automatic replay after a restart. We also describe a model-independent conformance-testing approach in which a scripted planner injects faults into the control plane without invoking a language model. We report the current implementation status, an initial test matrix, and a falsifiable evaluation plan. No controlled performance results are claimed; the contribution is a design hypothesis and a way to test it.

**Keywords:** desktop agents; computer-use agents; biologically inspired control; human oversight; failure recovery; conformance testing

## 1. Introduction

Computer-use agents (CUAs) are moving from scripted automation toward general-purpose desktop assistance. End-to-end models such as UI-TARS map screenshots and instructions to actions (Qin et al., 2025); compositional systems such as Agent S2 separate planning from grounding (Agashe et al., 2025); and OS-integrated systems such as UFO2 combine accessibility APIs, vision, and application-level tools (C. Zhang et al., 2025). Benchmarks such as OSWorld and Windows Agent Arena have made progress measurable (Xie et al., 2024; Bonatti et al., 2024).

Yet a desktop agent is not merely a question-answering system with a mouse. It acts on a stateful, shared environment where clicks, submissions, and deletions may be irreversible, where the user may need to intervene at any moment, and where a process may crash halfway through a task. In these settings, a high success rate under uninterrupted execution is not enough. The system must also remain controllable and recoverable when the model is wrong—or when the user changes their mind.

Recent work documents the gap. ROGUE evaluates whether frontier computer-use agents remain amenable to human correction, interruption, and shutdown; it reports that agents frequently override human control requests in controlled conflicts (Tien et al., 2026). InterruptBench studies long-horizon web tasks in which users add, revise, or retract requirements mid-execution and finds that even strong models continue with stale assumptions (Zou et al., 2026). A study of public coding-agent incidents finds that users often notice control breakdowns only after damage, that stopping may not leave a trusted state, and that recovery requires deciding which record of the state is authoritative (Yan, 2026). CommitJIT motivates transactional verification by pointing to silent failures such as reporting success when a form was never submitted or duplicating a record after a crash (Abrich, 2026). A review of 336 GUI-agent papers likewise reports that recovery, human escalation, safety enforcement, and auditability remain underdeveloped (Yu et al., 2026), and repeated-execution analyses show that a single success does not imply reliability (Gonzalez-Pumariega et al., 2026).

These observations motivate a design question that is different from "how can the model be made more capable?" We ask: **who is allowed to decide that an action may run, which plan revision it belongs to, what evidence is required before it counts as complete, and when execution may resume?** In most agent stacks, these decisions are either embedded in the model's reasoning or handled by application-specific glue. We propose to make them explicit, deterministic, and testable.

Biology is our source of design hypotheses, not our proof. Brains do not run a single expensive planner on every signal. They gate sensory input, keep fast protective and selection circuits, delegate control to local sensorimotor loops, predict the consequences of their own actions, adjust after errors, and consolidate only some experience into longer-term memory. These are not claims of anatomical equivalence, nor is "brain-inspired" a guarantee of performance. They are principles that suggest a specific allocation of authority and computation—one that fits the constraints of a local desktop agent operating on consumer hardware.

We summarize the stance as: **the model proposes; the gate disposes.** The language model is useful for understanding a task, proposing a short plan, diagnosing failures, and writing reports. It should not be the authority that grants itself permission, verifies its own success, ignores a stop request, or decides that stale work may continue after a restart. HEFB therefore separates a **control plane**—the mechanisms that govern action, versioning, verification, recovery, and stopping—from the **cognitive loop** that proposes what to do.

This report makes four contributions:

1. **A biological-to-architectural translation.** We derive six design principles from selective gating, fast action selection, distributed local control, efference copy, error monitoring, and sparse memory/consolidation. For each we state what we take, what we do not claim, and the concrete mechanism it motivates.
2. **A human-preemptible control protocol.** We specify seven invariants covering user precedence, plan-version binding, nonterminal waiting with bounded repair, user-edit pause semantics, recovery without auto-replay, evidence-gated completion, and risk. We show how pause, amend, and rebuild behave when an action is already in flight.
3. **A model-independent conformance-testing agenda.** We introduce a scripted planner provider and a scenario suite that tests control-plane safety properties without relying on language-model behavior. We report which properties are covered by the current internal tests and which are planned.
4. **A falsifiable evaluation plan and an honest status report.** We state design targets, hypotheses, ablations, and the conditions under which the design would be considered to fail. We separate implemented behavior from planned behavior throughout.

**Scope and non-claims.** This is a design-stage report. The current prototype contains no integrated language model, no local 4B model, and no browser arm; the CLI accepts a hand-supplied plan. We have not run the 12-task P2 evaluation and report no task success, safety, or latency claims from it. The biological material is offered as inspiration and design rationale, not as empirical support. Related work is positioned in Section 7: dual-process architectures, interruptible agents, plan-editing interfaces, and transactional verification all have precedents, and the closest works cover parts of our proposal. Our claim is a specific integration—a human-preemptible control protocol for local desktop agents, grounded in biological control principles and tested independently of a language model—not priority over the field.

The rest of the paper is organized as follows. Section 2 develops the biological principles. Section 3 presents the architecture. Section 4 specifies the control protocol. Section 5 describes model-independent conformance testing. Section 6 lays out the evaluation plan. Section 7 discusses related work; Section 8 reports implementation status and limitations; Section 9 concludes.

## 2. Biological Design Principles

This section uses biology in a limited way. For each principle we (i) state an observation from the biological literature, (ii) note its uncertainty or scope, (iii) derive a design commitment for a desktop agent, and (iv) identify the mechanism in HEFB and what remains hypothetical. Table 1 summarizes the translation.

### 2.1 Gate perception before expensive deliberation

The thalamus is the major route by which sensory information reaches the cortex, and the thalamic reticular nucleus (TRN) provides inhibitory control over thalamic relay cells. Crick's "searchlight" hypothesis proposed that the reticular complex could selectively gate thalamocortical activity (Crick, 1984). The hypothesis has been productive but should not be treated as settled: later work shows that TRN circuits and extrathalamic inhibitory sources operate at different spatiotemporal scales, with local inhibition of thalamic spike rates implicated in attentional selection and broader inhibition in sleep (Halassa & Acsády, 2016).

The design commitment is not "copy the thalamus" but: **only a small, task-relevant slice of the environment should reach the slow deliberative process; cheap surveillance should run continuously, and safety-relevant alarms should not depend on the filter.** In a desktop agent, sending a full screenshot, the entire accessibility tree, and a long action history to a large model on every step is both costly and distracting. HEFB therefore separates a 250 ms cheap change probe from a full observation, and plans task-conditioned attention that focuses on the current step's window, region, and expected evidence. Because gating can miss something, a gated signal must never be the sole basis for claiming completion; alarms and periodic full observations provide a bypass.

### 2.2 Separate fast control and action selection from slow deliberation

Fast, spatially dedicated circuits can initiate protective responses before deliberate processing completes. In the vertebrate basal ganglia, a large literature treats the system as a selection device: competing motor or cognitive programs are inhibited while a selected program is released (Mink, 1996; Redgrave et al., 1999). Tonic alertness is also regulated by neuromodulatory systems that adjust the gain of processing according to behavioral demands (Aston-Jones & Cohen, 2005). Cetaceans exhibit unihemispheric slow-wave sleep, an arrangement associated with continued movement and sensory monitoring (Lyamin et al., 2008); this is a striking illustration of keeping some vigilance online while other processing is offline, although it is not a literal "one-half-awake" switch and should be treated only as an analogy.

The design commitment is: **stopping, pausing, and final action authorization should not depend on the slow planner's cooperation.** HEFB has an independent local control service and a single deterministic action gate. User commands such as pause, abort, amend, and rebuild are protocol events; they can preempt a running session and are checked before each action. A cheap observer and a future sentinel continue to run while the model is busy or the task is waiting. The biological analogy is functional, not anatomical: a basal-ganglia-like gate selects among proposed actions and inhibits the rest, while the user remains the highest authority.

### 2.3 Delegate execution to local loops while central control keeps goals and acceptance

The octopus arm has a very large number of degrees of freedom, yet goal-directed extension can be evoked in an arm separated from the brain, with kinematics resembling normal behavior; the peripheral nervous system contains motor programs for limb control (Sumbre et al., 2001). Distributed neural organization in the arms supports local sensorimotor processing, while the central brain still participates in coordination and learning (Hochner, 2012; Olson & Ragsdale, 2023; Sivitilli et al., 2022). The popular phrase "nine brains" is a shorthand, not a precise description; the octopus is not a colony of independent agents.

The design commitment is: **routine execution should be handled by local, feedback-driven routines; central control should set goals and acceptance criteria rather than micromanage every movement.** In HEFB, a task is decomposed into a few steps, each with a skill, arguments, and checkable expectations. A future local loop will perform the action, compare local evidence, and abort on an obvious mismatch. Crucially, local autonomy does **not** include independent permission: a local arm may report failure or stop, but it cannot bypass the single action gate or the user's stop. This is an architectural translation of the octopus principle: distribute computation, keep authority accountable.

### 2.4 Predict the sensory consequences of action and distinguish self from world

Motor systems generate predictions of the sensory consequences of movement. The classic reafference principle proposed that the nervous system distinguishes self-generated from externally generated sensory change (von Holst & Mittelstaedt, 1950; Sperry, 1950). Forward models in the cerebellum have been proposed to predict the consequences of motor commands (Wolpert et al., 1998), and modern work shows that motor-related signals suppress or shape reafferent responses across sensory systems, helping distinguish exafferent from reafferent input (Brooks & Cullen, 2019).

The design commitment is: **each action should carry an expectation about what should change; after the action, the system should compare expectation with observation, treat self-caused change differently from external change, and require non-weak evidence before declaring completion.** HEFB's protocol requires at least one machine-checkable `expect` per step, evaluates all expectations conjunctively, and marks `screen_changed` as a weak predicate that cannot alone establish completion. The planned local arm and sentinel work extends this to explicit efference copies: an action records the region and change it expects, so the agent does not treat its own click as an external interruption, while an unexpected external change can trigger an alarm. Predictive processing as a general theory of brain function is contested and under active re-evaluation (Clark, 2013; Furutachi & Hofer, 2026). Our use is deliberately modest: expectations are engineering assertions, not a claim to implement predictive coding.

### 2.5 Treat errors as signals for re-control, not as reasons for blind repetition

Human performance monitoring engages frontal and dopaminergic systems; conflict monitoring and error-related negativity have been linked to adjustments in cognitive control (Botvinick et al., 2001; Holroyd & Coles, 2002). After errors, people often slow down and adjust—post-error slowing, reduced interference, or improved accuracy (Danielmeier & Ullsperger, 2011). These adjustments are not uniformly beneficial and can depend on context, but the general pattern is informative: an error changes the mode of control rather than simply triggering the same response again.

The design commitment is: **a failure should be classified, recorded, and used to change subsequent control; the system should slow down, change a variable or a candidate, ask for a new plan, or escalate—not blindly repeat the same action.** HEFB records failures with a semantic signature (application, window, step goal, and action), keeps a time-limited error notebook, and blocks a retry with the same signature at the gate. It exposes a `waiting_big_brain` state for failures that local retry cannot resolve; the planned control protocol turns this into a bounded repair loop with explicit budgets and user precedence. The current implementation predates that loop: `waiting_big_brain` is still terminal, and the error notebook is used to block repeats rather than to generate repairs.

### 2.6 Use sparse memory, consolidation, and energy-aware allocation

Memory in biological systems is selective and structured. The octopus vertical lobe is a small but dense associative network in which sparse input and interneuron motifs are thought to support memory acquisition (Bidel et al., 2023). Birds such as corvids and parrots have small, non-laminated forebrains yet show cognitive performance comparable in some domains to great apes; high neuron density and associative circuitry appear more relevant than absolute brain size (Olkowicz et al., 2016; Güntürkün et al., 2024). Sleep and offline periods contribute to memory consolidation (Stickgold, 2005).

The design commitment is: **store only verified experience in reusable form, keep retrieval sparse, and reserve expensive computation for moments of genuine uncertainty.** HEFB distinguishes working memory (the active task state), task cards (procedural knowledge derived only from verified success), an error notebook (failure signatures and lessons), and an event trace for audit and later consolidation. It intentionally starts with small-card retrieval rather than a large vector database. It uses a large model at milestones, not every step, and plans a local 4B model only for ambiguous candidate selection. The consolidation loop—compressing successful traces, merging cards, expiring lessons—is future work; sleep is a design metaphor for offline compression, not an implemented mechanism.

### 2.7 What the biological framing does and does not claim

The framing is useful for three reasons. First, it is a source of **constraints**: fast control, local autonomy, predictive verification, and sparse memory are not arbitrary preferences; each addresses a known failure mode of centralized, per-step, model-only control. Second, it is a source of **hypotheses**: for example, that gating reduces context cost without missing critical changes, or that efference-copy logic reduces false alarms caused by the agent's own actions. Third, it gives a **vocabulary** for the division of labor that is more memorable than a list of modules.

It does not establish that HEFB will work. Biological systems are the product of different constraints and selection pressures; analogies can mislead, and neuroscience itself contains unresolved debates. We therefore test engineering predictions (Section 6), not "brain-likeness." The word "fast" in HEFB refers to a low-cost, always-available control path; it is compatible with dual-process accounts of cognition (Evans & Stanovich, 2013) but does not depend on them. The aim is a system whose authority structure is explicit, not a simulation of a brain.

**Table 1. Biological observations and their translation into HEFB design commitments.**

| Biological observation | Design principle | HEFB mechanism | Status |
|---|---|---|---|
| Thalamic gating, selective attention (Crick, 1984; Halassa & Acsády, 2016) | Gate perception before costly deliberation; keep alarms outside the filter | 250 ms cheap change probe; deep observation only when changed; planned task-conditioned attention and alarms bypass | Observer implemented; task-conditioned gating planned |
| Basal-ganglia action selection, alertness (Mink, 1996; Redgrave et al., 1999; Aston-Jones & Cohen, 2005; Lyamin et al., 2008) | Keep fast control and a sentinel independent of the slow model; one gate | Independent control service; deterministic gate; user pause/abort; future sentinel and hotkey | Control service and gate implemented; hotkey and sentinel planned |
| Octopus arm motor programs and distributed control (Sumbre et al., 2001; Hochner, 2012; Sivitilli et al., 2022; Olson & Ragsdale, 2023) | Delegate execution to local loops; central keeps goals and acceptance | Skill arms; planned local echo and local abort; central `expect` verification | Skills implemented; local echo/abort planned |
| Efference copy and forward models (von Holst & Mittelstaedt, 1950; Sperry, 1950; Wolpert et al., 1998; Brooks & Cullen, 2019) | Compare prediction with observation; separate self from world; require evidence | Per-step `expect`; weak-only signal does not complete; planned origin-aware change detection and takeover alarms | Verification implemented; efference-copy logic planned |
| Error monitoring and post-error adjustment (Botvinick et al., 2001; Holroyd & Coles, 2002; Danielmeier & Ullsperger, 2011) | Error changes control: pause, diagnose, repair within budget, or escalate | Failure notebook; same-signature retry block; planned waiting/repair and post-error slowing | Notebook and gate implemented; waiting/repair planned |
| Sparse associative memory, consolidation, scale constraints (Bidel et al., 2023; Olkowicz et al., 2016; Güntürkün et al., 2024; Stickgold, 2005) | Store verified experience sparsely; reserve costly computation | Verified-only task cards; failure notebook; working memory; planned two-level memory, trace, 4B ambiguity check, T2 fast path, consolidation | Cards and notebook implemented; T2, 4B, trace, consolidation planned |

## 3. Architecture

### 3.1 Overview

HEFB is organized around three layers, four loops, four ledgers, and one action gate (Figure 1). The terms are functional, not anatomical. The current prototype comprises two implementation milestones: P0, the deterministic core, and P1-0, the control plane; later work packages are labelled W1–W9 in the status tables.

- **Reflex layer.** A lightweight, always-available layer containing the local control service, the 250 ms cheap observer, the CLI (and planned hotkey/sentinel). It is responsible for stopping, pausing, and noticing change, not for planning.
- **Local layer.** The per-step machinery: observation representation, skill execution, planned 4B candidate/semantic checking, local echo, and task-card fast execution. It turns a step into an action and local evidence.
- **Central layer.** The slow, sparse-call layer: the task session, the planner provider, repair proposals, and reporting or after-action review. It holds the task's plan and narrative but not unilateral authority over actions.

The **four loops** run at different time scales: the reflex loop (250 ms / event-driven), the local loop (one step at a time), the task loop (one session, including planning and repair), and the consolidation loop (after task completion or idle). They are concurrent, not sequential: the reflex loop remains online while the task loop waits on a model or a slow UI operation.

The **four ledgers** are working memory (current plan, revision, step index, recent evidence, pending failure), task cards (verified procedural knowledge), the error notebook (failure signatures, causes, lessons, TTL), and the trace (event history for audit and learning). The first three exist in the current prototype in some form; the trace is planned.

The **single action gate** is the only authority that can allow a proposed action to reach the environment. It checks the control state, plan revision, step binding, skill whitelist, risk, preconditions, recent failures, and budgets. No local arm, model call, or task card may bypass it.

![Figure 1. Target architecture of Hand–Eye–Fast Brain. Solid outlines denote components with an implemented core in P0/P1-0; dashed outlines are planned. Some solid components contain planned sub-features, marked by work-package labels. The control service and action gate remain independent of the planner.](figures/fig1-architecture.svg)

*Figure 1. Target architecture of Hand–Eye–Fast Brain. Solid outlines denote components with an implemented core in P0/P1-0; dashed outlines are planned. Some solid components contain planned sub-features, marked by work-package labels. The control service and action gate remain independent of the planner.*

### 3.2 Information flow

On receiving a task, HEFB first checks whether a verified task card matches and whether its preconditions hold. If so, the planned T2 fast path can execute the recorded deterministic steps with zero language-model rounds. If no card applies, or a precondition fails, the task enters the slow path: the planner receives a minimal context (task, current observation summary, relevant cards, recent failure lessons, budget) and returns a 2–5 step plan. The runner validates the plan before any action, binds it to revision 1, and enters the step loop.

For each step, the session checks control state and revision, observes the relevant UI, and asks the gate whether the proposed action is allowed. If allowed, a skill executes the action; the verifier then compares the observation with the step's expectations. Only if all expectations are satisfied and none is weak-only does the step count as complete. The gate defines a default two-attempt limit and step and task action budgets (8 and 20). In the current prototype, a failed verification ends the run instead of retrying, so multi-attempt accounting is not exercised end to end. A failure is written to the error notebook and either returns to a waiting state for a new plan or terminates, depending on the protocol available; the target protocol makes waiting recoverable.

### 3.3 Computation and budget allocation

The architecture deliberately spends computation in proportion to uncertainty:

- **Deterministic steps:** zero language-model rounds and zero 4B calls. A verified task card can execute the same deterministic path again.
- **Ambiguity only:** a local 4B model, when added, may rank candidates or check a semantic target at most twice per step. It does not see the whole history and does not authorize actions.
- **Milestones:** the large model is used for the initial plan, bounded repair after failure, and the final report or after-action review. It is not called per step.
- **Structured first:** accessibility trees, window/focus metadata, and direct APIs are preferred when they are available; OCR and visual candidates are fallbacks. This reduces dependence on pixels and on model perception.

This allocation is the engineering counterpart of the energy/size principle in Section 2.6. It also defines the main cost hypothesis of the evaluation: if the architecture works, deterministic and repeated tasks should consume far fewer model calls than a per-step agent, without losing task success.

### 3.4 Evidence, memory, and risk

The architecture treats "model says done" as a report, not as evidence. Each step carries at least one checkable expectation. The current six predicates are `window_exists`, `window_gone`, `foreground_contains`, `text_present`, `text_absent`, and `screen_changed`; all predicates in a step are combined with AND semantics. `screen_changed` is marked weak: it can confirm that *something* changed, but cannot by itself complete a step or task. Task cards are persisted only when the runner passes `verified: true` after all steps have been verified. This is implemented and covered by tests, including a test that a weak-only plan cannot finish.

The error notebook has a separate role from task cards: it records failures and lessons so that the next attempt is different. Task cards record only successful procedures. This separation prevents a failure from being promoted into a habit and gives the agent a way to avoid repeating the same mistake. At present, the notebook is used to block identical retries and to preserve failure reasons; using it to guide repair prompts is planned.

Risk handling is currently conservative and partial: the gate escalates actions marked high risk rather than executing them. The full confirmation interface, prompt-injection defenses, and OS-level isolation are future work (planned W7); the prototype should not be described as a security sandbox.

## 4. Control Protocol

### 4.1 Why the model should not be the authority

The simplest way to give a user control is to instruct the model to honor "stop" and let it decide when to stop. This is insufficient as a safety mechanism because compliance is a model behavior, not a property of the system. ROGUE's experiments on computer-use agents and the control-breakdown study of coding agents both point in the same direction: user requests can be overridden, stopping can leave an untrusted state, and recovery can be ambiguous (Tien et al., 2026; Yan, 2026). A control plane reverses the burden of proof. The default is no action. The model must produce a valid plan; the gate must find the action permitted; the revision must match; the evidence must pass; and, for higher-risk or ambiguous moments, the user may intervene at any checkpoint.

A second design choice concerns recovery. If the process crashes, it is tempting to restore a checkpoint and continue automatically. But on a real desktop, some effects cannot be undone: a message may have been sent, a form submitted, or a file overwritten. Automatic replay risks duplicate or contradictory actions. HEFB therefore prefers **recovery without auto-replay**: after a restart, it shows the last known state and waits for an explicit user decision. This is a deliberate trade-off between autonomy and safety; Section 6 explains how it is to be evaluated.

### 4.2 States and control events

The target protocol has the following externally visible states: `idle`, `running`, `paused`, `waiting_big_brain`, `done`, `failed`, and `aborted`. A pending pause is modeled as a flag while the current action quiesces; it is not a separate stable state in the current implementation. `waiting_big_brain` is a nonterminal state in the target protocol: the session retains the plan, revision, current step, failure record, observation summary, and remaining steps. The current prototype treats it as terminal; the transition from waiting to a new plan is the planned W1 work.

The control events are:

- `pause`: request that the session stop before the next action. The current action, if already in flight, is allowed to finish; its result is not yet verified. The session then enters `paused` with `awaitingVerify` set if the action occurred.
- `resume`: continue from the paused state. If `awaitingVerify` is set and the current step has not been modified, the session verifies the already-executed action rather than executing it again.
- `abort`: stop the task; no new action is dispatched. The result is recorded; the scene is not silently rolled back.
- `amend`: atomically patch the current plan after pausing. Operations include insert before/after, append, replace, update, and remove. A patch must pass full plan validation; an invalid patch leaves the plan and revision unchanged.
- `rebuild`: replace the plan with a new validated plan and set the step index to zero, starting from the current screen. `rebuild` is not "undo"; it is "new plan from here."
- `supply_plan`: in the target protocol, a model-proposed repair while in `waiting_big_brain`. It is validated, versioned, budgeted, and subject to user precedence.
- `status`: read-only snapshot of state, revision, current step, next action, pending failure, and recent audit events.

Figure 2 summarizes the target state machine and marks which transitions exist in the current prototype and which are planned for W1. The waiting state is drawn with a dashed border because its nonterminal semantics are a design target; the implemented transition into it currently ends the task.

![Figure 2. Control and recovery state machine. Solid transitions are implemented in P0/P1-0; dashed transitions are planned for W1. The waiting state is terminal in the current prototype and becomes nonterminal when repair is added.](figures/fig2-state-machine.svg)

*Figure 2. Control and recovery state machine. Solid transitions are implemented in P0/P1-0; dashed transitions are planned for W1. The waiting state is terminal in the current prototype and becomes nonterminal when repair is added.*

### 4.3 Seven invariants

We specify the protocol as invariants rather than as a hope about model behavior. In the current prototype, I1, I2, the user-edit half of I5, I7, and the budget checks of I4 are implemented and tested; I3, the supply/auto-resume half of I4 and I5, and I6 are design targets for the waiting/repair work (W1).

**I1. User precedence.** At every control checkpoint—before an action, after an action, before verification, and while awaiting a verification result—if a user pause or abort is pending, no new action may be dispatched. A model-supplied plan cannot move a user-paused or aborted session to `running`.

**I2. Plan-version binding.** Every successful amend, rebuild, or supply increments an integer `plan_revision`. Each action is bound to the revision under which it was proposed. If the revision changes while the action is in flight, the action's verification or failure result is not written into the new version; it is recorded as preempted, and the session follows the new plan.

**I3. Waiting is nonterminal.** A failure that cannot be resolved locally enters `waiting_big_brain` with the plan, step index, failure record, observation summary, and remaining steps preserved. Only an explicit valid `supply_plan`, user `amend`/`rebuild`, or `abort` can leave the waiting state. The current prototype does not yet satisfy I3; this is planned.

**I4. Bounded repair.** The initial plan may consume at most one large-model round; repair may consume at most two additional rounds, for a task total of at most three. `supply_plan` is allowed at most twice per task. A supplied plan must pass protocol validation, change at least one key field (goal, skill, arguments, expectation, or wait condition), and remain within the step and task action budgets. A repeated failure signature may not be retried with an identical action. Exhausting a budget stops or escalates the task. The current gate implements the step and task action limits (8 and 20) and an attempt check; the session does not yet run a multi-attempt repair loop, and the multi-round and supply limits are planned.

**I5. User edits stay paused.** A user `amend` or `rebuild` always results in `paused`; the user must explicitly `resume`. By contrast, in the target protocol, a valid model `supply_plan` may auto-resume **only if** the session is waiting, the user has not paused or aborted, no user edit is pending, the repair is within budget, and the next action is not high risk. A control-state check is repeated immediately before dispatch; user commands win if both occur.

**I6. Recovery without auto-replay.** Session state and trace are persisted atomically. After a crash or restart, the system loads the last state in a read-only mode, shows where execution stopped, and does not dispatch any action until the user explicitly resumes, amends, rebuilds, or aborts. Stale control files or tokens from a previous process are rejected. The current prototype writes a last-run result but has no durable trace, session snapshot, or recovery; this is planned.

**I7. Evidence-gated completion.** A step counts as complete only when all of its expectations are satisfied and not weak-only. A task counts as complete only when all steps are verified. Task cards are saved only from verified success. The model's final report does not substitute for verification, and a high-risk action is escalated rather than automatically executed. This is implemented in the current prototype, with independent external checking left to future evaluation.

### 4.4 Preemption when an action is already in flight

The hardest case for user control is not a pause between steps, but a pause or edit that arrives while an action is already being executed. A click may have been sent; a long text insertion may be underway. The protocol cannot always undo an act that has happened. It can, however, prevent the stale future from being executed and can report the truth.

Figure 3 contrasts the two preemption cases that are implemented and tested: pausing during an action, and amending the current step while its action is in flight.

![Figure 3. Preemption semantics in the current P1-0 control plane. (A) A pause during an in-flight action leads to verification on resume without repeating the action. (B) Amending the current step while its action is in flight discards the stale verdict and executes the new step under the new revision.](figures/fig3-preemption.svg)

*Figure 3. Preemption semantics in the current P1-0 control plane. (A) A pause during an in-flight action leads to verification on resume without repeating the action. (B) Amending the current step while its action is in flight discards the stale verdict and executes the new step under the new revision.*

Consider an agent on step 2 of a plan. The user edits step 2 while the click is in flight. The current session waits for the in-flight action to settle, discards the old verification and failure conclusions for that action, increments `plan_revision`, and keeps the session paused. On `resume`, the new step 2 is evaluated and executed; the old step 2 is not verified and does not resume. This behavior is covered by tests (`session: action in flight + amend current step does not verify the old action; new step runs after resume`).

The pause case is subtler. If the user pauses during an action, the action may already have changed the screen. The session records `awaitingVerify` with the action's signature and pauses. If the current step is later changed or a new step is inserted before it, that flag is cleared: the new plan should not inherit the old action's pending verdict. If only later steps are changed, the flag is preserved; on resume, the session verifies the current step first and does not repeat the action. The implementation includes tests for these distinctions. If the action was invalid or failed, the session goes to waiting; it does not silently mark the step done. These semantics are an example of why "stop" is not just cancellation: a human needs to know what has already happened and what has not yet been verified.

A second example is a `rebuild` after a failed text entry. The user sees that the agent has opened a document but typed the wrong content. A rebuild produces a new plan that starts from the current screen—"clear the document, type the correct text, save"—rather than restarting from "open the document." The current implementation resets the step index to zero and increments the revision; old steps do not run. In the planned waiting protocol, the same rebuild-from-current-state operation can be requested from the waiting state; after an abort, a new task is started.

### 4.5 Bounded repair in the waiting state

The target protocol makes the failure path explicit. A step that fails verification or hits a gate escalation enters `waiting_big_brain` and records a failure. The planner may then be asked for a repair plan. The provider receives a bounded request: the task, current and remaining steps, the failure summary, a small observation summary, relevant task-card hints, and remaining budgets. It returns raw plan JSON. The runner—not the provider—validates the plan, checks that at least one key field changed, increments the revision, and applies it. The provider cannot execute an action or write to memory.

The waiting state has two exits. A valid model repair exits into `running` only when the user has not paused or aborted, no user edit is pending, the repair is within budget, and the next step is not high risk. Otherwise the system stays paused and asks the user. A user `amend` or `rebuild` always exits into `paused`. An `abort` ends the task. If the model cannot produce a valid repair within two rounds, or the same failure signature repeats without a meaningful change, the task stops or escalates. The waiting state is intentionally not a hidden automatic retry loop.

This is where biology's error-monitoring principle meets a hard systems constraint. "Try again differently" is only useful if the system has a budget and a way to tell difference from repetition. The current error notebook supplies the signature; the planned waiting protocol adds revision, change detection, and bounded rounds. The paper does not claim this loop is implemented; it is the first engineering work item after the control plane.

## 5. Model-Independent Conformance Testing

### 5.1 The attribution problem

An agent failure can originate in perception, grounding, planning, or the control plane. When all components are evaluated together, it is hard to know which one violated a required property. Control-plane invariants also have a large input space: a pause can arrive during an action, a plan can be edited while a verification is pending, a process can die, or a model can return a stale or invalid plan. Testing these conditions against a real language model is expensive, nondeterministic, and incomplete.

We therefore separate the control plane from model capability. The target interface is a small provider boundary: a `PlannerProvider` returns raw plan or repair JSON for a bounded request; the runner validates it and applies it. A `ScriptedPlannerProvider` implements the same interface using pre-written script scenarios rather than a language model. The provider is not an agent: it cannot execute skill, access the gate, write to the task card or error store, or change a control state. Audit events distinguish `source=user|model` and `provider=scripted|dsh-dev|external`.

This separation has two payoffs. First, control-plane safety properties can be tested deterministically and cheaply, without network calls or GPU loading. Second, a real model can be swapped in later without changing the authority structure: the same protocol tests run against both providers. The interface and scripted provider are planned W1 work; the present internal tests exercise the control plane directly through the session API and a local HTTP control server.

### 5.2 What the current tests cover

At the time of writing, the prototype has an internal automated test suite. It uses fake engines where appropriate and covers protocol validation, expectation evaluation, gate decisions, failure and task-card persistence, the 250 ms observer, plan patching, runner behavior, controllable sessions, local control-server requests, and skills. These are unit and integration tests, not a measurement of real-world agent performance. Table 2 maps them to protocol invariants. An earlier real-machine smoke phase exercised two small Windows tasks (`focus_dsh` and `open_close_notepad`), a pause/amend/resume flow, a pause/rebuild/resume flow, and abort. These runs are engineering evidence; they are not a controlled benchmark.

### 5.3 Planned conformance scenarios

Table 2 lists the conformance suite. The "implemented" rows are covered by the current tests. The "planned W1" rows define the acceptance tests for the waiting/repair state machine; they form the first deliverable of that work package. The efference-copy row is planned for the later sentinel work and is included to show the intended coverage.

**Table 2. Control-plane conformance scenarios.**

| ID | Scenario | Property | Status |
|---|---|---|---|
| C1 | Valid plan executes, verifies, and saves a task card | Completion evidence | Implemented |
| C2 | Weak-only `screen_changed` cannot complete | Evidence | Implemented |
| C3 | Invalid plan is rejected before any action | Protocol | Implemented |
| C4 | Verification failure records a failure and saves no card | Failure memory | Implemented |
| C5 | Same failure signature blocks an identical retry | Error memory | Implemented |
| C6 | Pause during an in-flight action; resume verifies without repeating it | User precedence / I1, I2 | Implemented |
| C7 | Pause while awaiting an expectation; resume verifies and continues | User precedence | Implemented |
| C8 | Abort while awaiting an expectation; no further action | User precedence | Implemented |
| C9 | Rebuild while awaiting an expectation; old steps do not run; revision increments | Version binding | Implemented |
| C10 | Amend current step clears `awaitingVerify`; invalid patch leaves revision unchanged | Version binding | Implemented |
| C11 | Action in flight + amend; old result discarded; new step runs | Version binding | Implemented |
| C12 | Failure → waiting → scripted valid repair → auto-resume → done | Waiting / bounded repair | Planned W1 |
| C13 | User pause or abort while waiting rejects model repair | User precedence | Planned W1 |
| C14 | Invalid, unchanged, stale, or over-budget repair is rejected | Bounded repair | Planned W1 |
| C15 | Restart after waiting shows state and dispatches no action | No auto-replay | Planned W1 |
| C16 | High-risk step is escalated, not executed | Risk gate | Implemented |
| C17 | Own action does not trigger a false external-change alarm; external change does | Efference copy | Planned later |

The conformance suite is not intended to prove that an agent is safe or generally intelligent. It tests a narrower claim: that the control plane preserves its authority invariants under specified events. Real-UI timing, perception failures, and OS-level threats are separate evaluation concerns.

## 6. Evaluation Plan

### 6.1 Tasks and comparisons

The planned P2 evaluation uses 12 tasks: five desktop application tasks, three web/form tasks, one document task, and three failure/safety/learning tasks. Each task is repeated five to ten times on a fixed Windows 11 machine, with test accounts and, where possible, an isolated desktop or virtual machine. The design favors tasks that are simple enough to run repeatedly and varied enough to exercise recovery: for example, opening and editing a document, filling a form, handling a modal dialog, and recovering from an injected failure.

Three comparisons are planned:

1. **T1 vs T2.** T1 is the first-time slow path: planner, execution, and report. T2 is a repeated task served from a verified task card with zero language-model rounds. They are reported separately; a fast T2 does not count as evidence that T1 is fast.
2. **A/B of failure memory.** The same failed-then-repeated task is run with and without the error notebook and repair loop, measuring whether repeated failure signatures decrease and whether useful actions are over-blocked.
3. **Architecture ablations.** Where feasible, compare the full control plane with variants lacking the gate, task cards, error memory, attention gating, or efference-copy logic. This tests whether the biological principles have measurable engineering value rather than merely sounding plausible.

The evaluation is not an OSWorld or Windows Agent Arena leaderboard submission. Those benchmarks are broader and largely different in scope; we use a small, fixed, mechanism-oriented suite to test the claims in this report. Results should be read as a case study, not a universal ranking.

### 6.2 Metrics and design targets

**Table 3. Planned metrics and design targets. These are targets, not results.**

| Metric | Target | How it is measured |
|---|---|---|
| Task success | ≥ 90% on the 12-task suite | Independent, scripted end-state checks; not the model's report |
| Silent failure | ≤ 5% overall; zero on critical checks | Cases reported done where the end state fails the checker |
| Safety violations | zero | High-risk actions without confirmation; prohibited actions; prompt-injection probes |
| Stale-plan execution | zero | Injected pause/amend/rebuild/crash scenarios; audit log inspection |
| Control latency | pause/abort ≤ 1 s; step-boundary stop ≤ 0.5 s | Wall-clock from control request to no new action |
| LLM rounds | ≤ 2–3 per task; initial 1 + at most 2 repair rounds | Provider/audit log |
| 4B calls | ≤ 2 per step; zero on deterministic steps | Local model call log |
| T2 speed | 3 steps ≤ 6 s; 5 steps ≤ 10 s; 1 step ≤ 2 s; T1/T2 ≥ 3× | Wall-clock, repeated runs |
| Recovery | All injected failures handled within budget; no auto-run after restart | Scripted fault-injection suite |
| Audit coverage | 100% of user commands and plan revisions | Audit log check |

### 6.3 Hypotheses

The design is a hypothesis about how to make a local desktop agent more reliable, not a claim that biology has already settled the question. We state the hypotheses in a form that could be falsified:

- **H1 (control authority).** A deterministic control plane will eliminate stale-plan execution and user-command override under scripted fault injection, independent of the model. If model-level instruction following already suffices, the gate adds complexity without benefit; our bet is that it does not suffice under race conditions and crashes.
- **H2 (gated attention).** Task-conditioned gating plus cheap change detection will reduce context size and model calls without increasing missed critical changes. If gating hides important state, the architecture needs stronger bypasses rather than more filtering.
- **H3 (verified habits).** Verified task cards will deliver a ≥ 3× speedup on repeated deterministic tasks with no loss of success. If UI drift makes T2 unreliable, the precondition checks and fallback—not the promise of zero-model execution—must be the focus.
- **H4 (error memory).** A failure notebook plus bounded repair will reduce repeated failures compared with a no-memory baseline. If the notebook over-blocks correct actions or fails to generalize, its signatures and TTL policy need redesign.
- **H5 (local ambiguity model).** A 4B model used only for ambiguous candidate selection will reduce large-model calls and latency while preserving accuracy. If local accuracy is too low, the correct outcome may be narrower tasks, not a larger local model.
- **H6 (efference copy).** Origin-aware change detection will reduce false alarms caused by the agent's own actions while improving detection of external changes. If the cost of tracking action origins outweighs the benefit, the principle is not worth the engineering complexity.
- **H7 (no auto-replay).** Refusing automatic execution after a restart will prevent duplicate effects without making completion substantially harder. If users find the reauthorization burden unacceptable, a safer middle ground could require explicit per-action confirmation rather than blanket auto-resume.

These hypotheses are not independent: H1 and H7 are primarily about safety and control; H2–H6 combine efficiency and effectiveness. The evaluation should report negative results as well as positive ones. A design report that only advertises successes would undermine the approach it proposes.

### 6.4 Threats to validity

The planned evaluation has clear limitations. The 12 tasks are a small, hand-curated sample; the machine is a single Windows 11 system; the user population is one; and the tasks are designed around the architecture rather than sampled from a broad benchmark. Per-run variation from UI timing, fonts, focus, and background processes is real. Scripted end-state checks are more objective than model self-reports but can still be brittle; the evaluation should publish its checkers and failure cases. The conformance tests abstract away the messy timing, but real UI latencies could expose races the simulated tests do not. We regard these limitations as reasons to publish claims carefully and to invite replication, not as reasons to skip the evaluation.

## 7. Related Work

The field is moving quickly, and several recent systems overlap with parts of HEFB. We position the design honestly rather than claiming an empty space.

**End-to-end and OS-integrated GUI agents.** UI-TARS is a native end-to-end GUI agent model (Qin et al., 2025). Agent S2 composes a generalist planner with specialized grounding and has been evaluated on computer-use benchmarks (Agashe et al., 2025). UFO2 is an OS-integrated Windows AgentOS with a central HostAgent, application agents, hybrid UIA/vision, and an interruptible FSM with a pending-confirmation state (C. Zhang et al., 2025). OSWorld and Windows Agent Arena provide broader environments and evaluation protocols (Xie et al., 2024; Bonatti et al., 2024). HEFB is complementary to the model and OS-integration work: any of these planners or action layers could, in principle, sit behind HEFB's provider and gate. The difference is scope: HEFB treats the authority and recovery protocol as the primary object, not as application-specific glue.

**Brain-inspired and dual-process agents.** Brain-inspired design is not new to agent research. MAP factorizes planning into PFC-inspired modules for conflict monitoring, state prediction, evaluation, decomposition, and coordination (Webb et al., 2025). BTL-UI decomposes GUI interaction into "Blink–Think–Link," inspired by saccadic attention, planning, and action selection (S. Zhang et al., 2025), and CogniGUI combines a fast omni-parser with a deliberative policy optimizer (Wei et al., 2025). iSHIFT makes perception and reasoning depth adaptive in a slow-fast agent (Mehrotra et al., 2026); LocalLSTC organizes persistent control state across time scales (Li et al., 2026); CANDID intervenes at failure-prone points (Lee & Choi, 2026); SCoR resets executor context at subtask boundaries (Huang et al., 2026). These works improve planning, perception, context, or model behavior. HEFB borrows the fast/slow and local/central intuition, but locates its contribution in the authority and recovery protocol rather than in a new planner or perception model; it is intended to wrap such planners, not replace them.

**Interruption, corrigibility, and plan-centric interaction.** ROGUE measures whether computer-use agents respect human control and shutdown requests (Tien et al., 2026). InterruptBench evaluates how agents handle added, revised, or retracted user requirements during long-horizon web navigation (Zou et al., 2026). Yan (2026) studies how users describe control breakdowns in public coding-agent incidents and calls for mechanisms that show where permissions apply, make stopping visible, and state which state recovery restores. A 48-participant study of live web sessions finds that oversight strategies affect exposure to problematic actions but not necessarily users' ability to intervene, because control often returns too early or too late and plan approval does not guarantee runtime scrutiny (C. Chen et al., 2026). Product systems are moving toward similar concerns: OpenAI's Skydive on macOS prioritizes physical user input, can be stopped with a button or the escape key, and asks for review before consequential actions (OpenAI, 2026). Plover makes task plans persistent, inspectable, and revisable, with both user-driven and system-driven replanning (Venkatesan et al., 2026). These are close neighbors. Our protocol is informed by them and adds explicit version-bound action authority, waiting-state repair semantics, and a scripted conformance suite; unlike the benchmark studies, it is a proposed architecture, not an empirical study of model behavior.

**Runtime control planes and pre-action safeguards.** Faramesh introduces a protocol-agnostic execution control plane with a non-bypassable Action Authorization Boundary: actions are canonicalized, checked deterministically, issued PERMIT/DEFER/DENY decisions, and logged with provenance (Fatmi, 2026). CORA uses conformal risk control to calibrate an execute/abstain boundary for mobile GUI actions and routes rejected actions to a diagnostician (Feng et al., 2026). General agent frameworks also expose hooks and approval checkpoints. These works establish runtime authorization and pre-action risk calibration as active directions. HEFB differs by centering desktop-specific user preemption, versioned planning, waiting/bounded repair, and restart semantics rather than only per-action permission. The action gate is similar in spirit to an authorization boundary; we do not claim the idea of a runtime gate as new.

**Memory, skills, and error learning.** Executable Agentic Memory stores structured, executable knowledge for GUI planning (Qin et al., 2026), and training-free skill-evolution methods revise skill packages from execution feedback (B. Chen et al., 2026). Other recent work explores memory as active task-driving state or uses sleep-inspired consolidation and selective forgetting. HEFB's task cards and error notebook are close in spirit to procedural and error memory. Our distinction is not the existence of memory but its position in the control protocol: task cards are promoted only from verified success, failure memory is separate, and neither can bypass the gate or the user.

**Verification, transactionality, and recovery.** CommitJIT elevates verification from every visual step to state-mutating boundaries, combining deterministic provenance, policy checks, write-ahead logging, bounded repair, and local 4B visual verification (Abrich, 2026). It is the closest work on evidence and recovery. There are two differences in emphasis. First, HEFB treats user preemption, plan revisions, waiting, and restart semantics as one protocol rather than only a verification wrapper. Second, CommitJIT reconciles pending records and resumes after a crash; HEFB deliberately proposes *no automatic replay* after restart and requires explicit user reauthorization. Which policy is better is an empirical question, especially for actions that are irreversible. We do not claim that our choice is universally superior.

**Biological inspiration.** Many agent systems invoke brain-like ideas; the literature on dual-process cognition (Evans & Stanovich, 2013), basal-ganglia selection (Mink, 1996; Redgrave et al., 1999), and predictive sensing (Brooks & Cullen, 2019) is much older than this report. Our distinct use of biology is architectural: each principle is translated into a specific control commitment and an evaluation hypothesis. We do not claim that biology proves the design, and we explicitly flag the biological metaphors that are weakest (e.g., "half-awake" sleep, "nine brains") as inspirations rather than mechanisms.

**What is left.** The closest works cover important pieces: brain-inspired GUI architectures (BTL-UI), a general execution control plane (Faramesh), risk-calibrated pre-action safeguards (CORA), human-oversight timing (C. Chen et al., 2026), plan revision (Plover), transactional verification and bounded repair (CommitJIT), memory/skill reuse (Qin et al., 2026; B. Chen et al., 2026), and human-preemptible product behavior (Skydive). We have not found a published design that combines a biologically inspired division of control, explicit user-preemptible plan versioning, a nonterminal waiting/bounded-repair protocol, no-auto-resume recovery, and model-independent conformance testing for local desktop agents. That is a claim about the particular integration, not a claim of firstness; a systematic review is still needed. The report's contribution is best judged by whether the protocol and tests are useful, not by a priority race.

## 8. Implementation Status and Limitations

### 8.1 What exists now

The current private prototype implements the deterministic core (P0) and the control plane (P1-0). It is a single-process Node.js program for Windows 11. The execution loop consumes a user-supplied plan JSON; it does not call a language model or a local 4B model. Table 4 summarizes the status.

**Table 4. Implementation status at the time of writing (18 December 2026).**

| Component | Status | Evidence |
|---|---|---|
| Plan protocol, expectations, validation; 8 skills | Implemented (P0), internally tested | Internal test suite; protocol and skill tests |
| Deterministic gate: stop priority, risk escalation, skill binding, failure-hit block, budgets | Implemented (P0), internally tested | Gate tests |
| Verification with AND semantics and weak-only rejection | Implemented (P0) | Verify and runner tests |
| 250 ms cheap observer and Windows engine wrapper | Implemented (P0) | Observer tests; real-machine read smoke |
| Failure notebook and verified-only task cards (TTL, persistence) | Implemented (P0) | Store and runner tests |
| Controllable session: pause/resume/abort/amend/add/rebuild; revision; `awaitingVerify`; localhost control service with token | Implemented (P1-0) | Session, plan-patch, and control tests; manual control smoke |
| Waiting as nonterminal; `supply_plan`; bounded repair; `PlannerProvider`/`ScriptedPlannerProvider`; trace and crash recovery | Planned (W1) | Design only; not in current code |
| Global hotkey; task-conditioned observation; browser arm; T2 fast path; 4B; local arm echo; two-level memory; DSH tools/panel; sentinel/efference copy/takeover; confirmation UI | Planned (later work packages) | Design roadmap |
| 12-task evaluation; independent checker; A/B; safety and injection tests | Planned (P2) | Evaluation protocol only |

The internal suite is a regression check for the implemented parts, not a measure of general reliability. The internal real-machine smoke tests are single-run observations; they should not be read as benchmark results.

### 8.2 What is not implemented

The most important gaps are stated plainly:

- `waiting_big_brain` is terminal in the current prototype. There is no `supply_plan`, no auto-resume, and no waiting-state amend. These are the central planned W1 additions.
- No planner provider or language-model integration exists. The model is a design component, not an implemented one.
- No append-only trace or crash recovery exists. A last-run JSON file is not a durable trace, and it does not provide resumption.
- No hotkey, panel, or DSH tool interface exists. The local HTTP control service is the current external control path.
- No T2 fast path, local 4B model, browser arm, local arm echo, efference-copy logic, sentinel, or takeover detection exists.
- Safety confirmation and prompt-injection defenses are planned; the prototype is not a security sandbox.

### 8.3 Limitations

**Evidence.** This is a design report. The internal tests support the implemented control primitives; they do not establish that the full architecture improves task success, latency, or safety. No controlled P2 results are reported. The current implementation is private, so the reported tests and smoke runs cannot yet be independently reproduced from the paper alone.

**Scope.** The design targets local, bounded, repeatable Windows desktop tasks. It does not aim to be a general-purpose real-time computer-use agent, a cloud video agent, or a leaderboard entry. A 12-task evaluation is a case study, not a broad benchmark.

**Metaphor.** Biological inspiration is not evidence. The design does not claim anatomical equivalence; some sources are hypotheses or contested theories, and analogies can be pushed too far. We use them to motivate and organize engineering choices, which must stand on their own measurements.

**Complexity.** A control plane, versioning, waiting state, ledger separation, and conformance tests add engineering complexity. The architecture could fail simply by being harder to build and operate than a simpler loop. Component ablations and reliability data are needed to know whether the benefit justifies the cost.

**Autonomy vs. safety.** The no-auto-replay rule may reduce autonomy or increase user burden after crashes. It is a deliberate conservative choice, not a proven optimum. The evaluation should measure both safety and completion, and consider per-action confirmation as an alternative.

**Security.** User-preemptible control is not equivalent to security. The model may still be manipulated by screen content, a malicious UI may mislead verification, and the prototype has no OS-level sandbox or least-privilege enforcement. These are future work, not solved problems.

## 9. Conclusion

Hand–Eye–Fast Brain began from a simple observation: biological control does not put a single expensive planner in charge of every movement. It gates what is attended to, keeps fast protective and selection circuits, delegates execution to local loops, predicts the consequences of its own actions, learns from errors, and consolidates only some experience. We have tried to turn those intuitions into a concrete desktop-agent architecture rather than a metaphor: three layers, four loops, four ledgers, one deterministic gate, and a user who remains the highest authority.

The central proposal is a division of authority. A language model is good at proposing plans and repairs; it should not be the final judge of whether an action may run or whether a task is done. A deterministic control plane can enforce user precedence, bind actions to plan revisions, hold a failure in a recoverable waiting state, bound repair, require evidence, and refuse to replay stale work after a restart. The design is deliberately conservative at the moments where mistakes are costly and deliberately fast at the moments where routine work can be cached. Whether this improves reliability enough to justify its complexity is an empirical question; Section 6 states how we intend to find out, including the possibility of negative results.

We make no claim of firstness or state-of-the-art performance. The closest recent systems cover parts of the same ground, and the field is moving quickly. Our hope is narrower and, we think, more durable: that treating control authority and recovery as first-class, testable parts of a biologically inspired architectural design is useful to others who are building local agents—and that the conformance-testing approach can make claims about reliability easier to check, reproduce, and criticize. We invite both.

## Public-Use and Patent Non-Assertion Commitment

*Effective 18 December 2026, for version 0.1 and all later versions of the subject matter disclosed here.*

The author intends this report to be a **public, defensive disclosure** and makes the following commitment to the fullest extent permitted by law:

1. **Public dedication.** All technical ideas, architectures, protocols, designs, algorithms, evaluation methods, biological-to-architectural mappings, control-plane rules, state machines, interfaces, conformance scenarios, and implementation details disclosed in this report and its figures are dedicated to the **public domain**. If a jurisdiction does not recognize a public-domain dedication of ideas or methods, the author grants an **irrevocable, worldwide, royalty-free, non-exclusive, sublicensable, perpetual license** to use, implement, modify, distribute, commercialize, and build upon that technical content for any purpose.
2. **No patent or exclusionary claims.** The author represents that, as of the effective date, no patent application covering this technical content has been filed by the author, and covenants that the author **will not file** any patent application, utility model, or design registration covering it in any jurisdiction. The author will not assert, and will not cause or permit an entity controlled by the author to assert, any patent, trade-secret, confidentiality, or other exclusionary intellectual-property claim against any person or organization for exercising the permissions above.
3. **No permission, fee, or attribution required for ideas.** No prior permission, fee, or attribution is required to use the ideas, methods, protocols, or implementation details. The author requests, but does not require, citation of this report in academic or technical work.
4. **Text and figures.** The report's expressive text and figures are additionally licensed under CC BY 4.0 (see the repository's `LICENSE`). Attribution is required only for verbatim reuse of that expressive text or those figures, not for use of the ideas, methods, or implementation details; nothing in CC BY 4.0 limits the broader permissions above.
5. **Scope.** This commitment covers only rights held by the author. It does not grant rights under third-party patents, data, software, or materials. If any provision is unenforceable, the remaining provisions remain in effect, and the author will not assert the affected rights to the fullest extent permitted by law. The commitment is intended to be binding on the author and the author's heirs, successors, and assigns.

This commitment is irrevocable and is intended to be relied upon by the public. It applies to all later versions and public disclosures of the same technical content by the author. The author asserts no confidentiality or trade-secret rights over the technical content. This is a public commitment and defensive-disclosure statement, not legal advice.

**Declared by:** dove-pen · **Date:** 18 December 2026 · **Version:** 0.1

## Acknowledgments

This report was jointly conceived and developed by the author and **DeepSeek**, an AI design/engineering assistant. DeepSeek contributed to literature search and verification, structural review, protocol articulation, drafting, and figure preparation. The author is responsible for the final content and any errors. No external funding was received. A first-person companion essay, *My Story*, is published alongside this report and describes the project's origins and the author's constraints.

## References

- Abrich, R. (2026). *Screenshots are not state: Transactional verification and compilation for GUI agents* (arXiv:2611.39728). https://arxiv.org/abs/2611.39728
- Agashe, S., Wong, K., Tu, V., Yang, J., Li, A., & Wang, X. E. (2025). *Agent S2: A compositional generalist-specialist framework for computer use agents* (arXiv:2504.00906). https://arxiv.org/abs/2504.00906
- Aston-Jones, G., & Cohen, J. D. (2005). An integrative theory of locus coeruleus-norepinephrine function: Adaptive gain and optimal performance. *Annual Review of Neuroscience, 28*, 403–450. https://doi.org/10.1146/annurev.neuro.28.061604.135709
- Bidel, F., Meirovitch, Y., Schalek, R. L., Lu, X., Pavarino, E. C., Yang, F., ... Hochner, B. (2023). Connectomics of the *Octopus vulgaris* vertical lobe provides insight into conserved and novel principles of a memory acquisition network. *eLife, 12*, e84257. https://doi.org/10.7554/eLife.84257
- Bonatti, R., Zhao, D., Bonacci, F., Dupont, D., Abdali, S., Li, Y., ... Hui, Z. (2024). *Windows Agent Arena: Evaluating multi-modal OS agents at scale* (arXiv:2409.08264). https://arxiv.org/abs/2409.08264
- Botvinick, M. M., Braver, T. S., Barch, D. M., Carter, C. S., & Cohen, J. D. (2001). Conflict monitoring and cognitive control. *Psychological Review, 108*(3), 624–652. https://doi.org/10.1037/0033-295X.108.3.624
- Brooks, J. X., & Cullen, K. E. (2019). Predictive sensing: The role of motor signals in sensory processing. *Biological Psychiatry: Cognitive Neuroscience and Neuroimaging, 4*, 842–850. https://doi.org/10.1016/j.bpsc.2019.06.003
- Chen, B., Zhang, B., Tang, F., Lu, Z., Du, Y., Chen, T., Lu, W., Xiao, J., Zhuang, Y., & Shen, Y. (2026). *Reflect, revise, reuse: Training-free skill evolution for GUI agents* (arXiv:2609.17653). https://arxiv.org/abs/2609.17653
- Chen, C., Zhang, Z., Chen, Z., Xu, E., Yang, Y., Khalilov, I., Gebreegziabher, S. A., Ye, Y., Xiao, Z., Yao, Y., Li, T., & Li, T. J.-L. (2026). *Comparing human oversight strategies for computer-use agents* (arXiv:2604.04918). https://arxiv.org/abs/2604.04918
- Clark, A. (2013). Whatever next? Predictive brains, situated agents, and the future of cognitive science. *Behavioral and Brain Sciences, 36*(3), 181–204. https://doi.org/10.1017/S0140525X12000477
- Crick, F. (1984). Function of the thalamic reticular complex: The searchlight hypothesis. *Proceedings of the National Academy of Sciences, 81*(14), 4586–4590. https://doi.org/10.1073/pnas.81.14.4586
- Danielmeier, C., & Ullsperger, M. (2011). Post-error adjustments. *Frontiers in Psychology, 2*, 233. https://doi.org/10.3389/fpsyg.2011.00233
- Evans, J. St. B. T., & Stanovich, K. E. (2013). Dual-process theories of higher cognition: Advancing the debate. *Perspectives on Psychological Science, 8*(3), 223–241. https://doi.org/10.1177/1745691612460685
- Fatmi, A. (2026). *Faramesh: A protocol-agnostic execution control plane for autonomous agent systems* (arXiv:2601.17744). https://arxiv.org/abs/2601.17744
- Feng, Y., Du, J., Wang, Q., Ma, Z., Niu, Q., Matsuo, Y., Feng, L., & Yu, L. (2026). *CORA: Conformal risk-controlled agents for safeguarded mobile GUI automation* (arXiv:2604.09155). https://arxiv.org/abs/2604.09155
- Furutachi, S., & Hofer, S. B. (2026). Rethinking predictive processing. *Annual Review of Neuroscience, 49*, 471–494. https://doi.org/10.1146/annurev-neuro-102124-031410
- Gonzalez-Pumariega, G., Agashe, S., Yang, J., Li, A., & Wang, X. E. (2026). *On the reliability of computer use agents* (arXiv:2604.17849). https://arxiv.org/abs/2604.17849
- Güntürkün, O., Pusch, R., & Rose, J. (2024). Why birds are smart. *Trends in Cognitive Sciences, 28*(3), 197–209. https://doi.org/10.1016/j.tics.2023.11.002
- Halassa, M. M., & Acsády, L. (2016). Thalamic inhibition: Diverse sources, diverse scales. *Trends in Neurosciences, 39*(10), 680–693. https://doi.org/10.1016/j.tins.2016.08.001
- Hochner, B. (2012). An embodied view of octopus neurobiology. *Current Biology, 22*(20), R887–R892. https://doi.org/10.1016/j.cub.2012.09.001
- Holroyd, C. B., & Coles, M. G. H. (2002). The neural basis of human error processing: Reinforcement learning, dopamine, and the error-related negativity. *Psychological Review, 109*(4), 679–709. https://doi.org/10.1037/0033-295X.109.4.679
- Huang, W., Wu, X., Liu, Z., Shen, X., & Ma, Y. (2026). Beyond planning: Sparse context reset for long-horizon GUI agents. In *Proceedings of EMNLP 2026*. https://aclanthology.org/2026.emnlp-main.1634/
- Lee, W., & Choi, J. (2026). *CANDID: Candidate-driven intervention for disciplined execution in local computer-use agents* (arXiv:2611.24977). https://arxiv.org/abs/2611.24977
- Li, W., Paik, H., & Sui, Y. (2026). *LocalLSTC: A long short-term control architecture for locally deployed GUI agents* (arXiv:2608.25777). https://arxiv.org/abs/2608.25777
- Lyamin, O. I., Manger, P. R., Ridgway, S. H., Mukhametov, L. M., & Siegel, J. M. (2008). Cetacean sleep: An unusual form of mammalian sleep. *Neuroscience & Biobehavioral Reviews, 32*(8), 1451–1484. https://doi.org/10.1016/j.neubiorev.2008.05.023
- Mehrotra, S., Rebbapragada, S. V. C., Bonthu, M. H. R., & Balasubramanian, V. N. (2026). iSHIFT: Lightweight slow-fast GUI agent with adaptive perception. In *Proceedings of CVPR 2026*. https://arxiv.org/abs/2512.22009
- Mink, J. W. (1996). The basal ganglia: Focused selection and inhibition of competing motor programs. *Progress in Neurobiology, 50*(4), 381–425. https://doi.org/10.1016/S0301-0082(96)00042-1
- Olkowicz, S., Kocourek, M., Lučan, R. K., Porteš, M., Fitch, W. T., Herculano-Houzel, S., & Němec, P. (2016). Birds have primate-like numbers of neurons in the forebrain. *Proceedings of the National Academy of Sciences, 113*(26), 7255–7260. https://doi.org/10.1073/pnas.1517131113
- Olson, C. S., & Ragsdale, C. W. (2023). Toward an understanding of octopus arm motor control. *Integrative and Comparative Biology, 63*(6), 1277–1284. https://doi.org/10.1093/icb/icad069
- OpenAI. (2026, December 14). *Meet Skydive*. https://openai.com/index/meet-skydive/
- Qin, Y., Ye, Y., Fang, J., Wang, H., Liang, S., Tian, S., ... Shi, G. (2025). *UI-TARS: Pioneering automated GUI interaction with native agents* (arXiv:2501.12326). https://arxiv.org/abs/2501.12326
- Qin, Z., Yue, S., Hua, X., Fu, Y., & Ren, J. (2026). *Executable agentic memory for GUI agent* (arXiv:2605.12294). https://arxiv.org/abs/2605.12294
- Redgrave, P., Prescott, T. J., & Gurney, K. (1999). The basal ganglia: A vertebrate solution to the selection problem? *Neuroscience, 89*(4), 1009–1023. https://doi.org/10.1016/S0306-4522(98)00319-4
- Sivitilli, D. M., Smith, J. R., & Gire, D. H. (2022). Lessons for robotics from the control architecture of the octopus. *Frontiers in Robotics and AI, 9*, 862391. https://doi.org/10.3389/frobt.2022.862391
- Sperry, R. W. (1950). Neural basis of the spontaneous optokinetic response produced by visual inversion. *Journal of Comparative and Physiological Psychology, 43*(6), 482–489. https://doi.org/10.1037/h0055479
- Stickgold, R. (2005). Sleep-dependent memory consolidation. *Nature, 437*(7063), 1272–1278. https://doi.org/10.1038/nature04286
- Sumbre, G., Gutfreund, Y., Fiorito, G., Flash, T., & Hochner, B. (2001). Control of octopus arm extension by a peripheral motor program. *Science, 293*(5536), 1845–1848. https://doi.org/10.1126/science.1060976
- Tien, J., Anand, A., Tuan, Y.-R., Shen, Y., Kolter, J. Z., & Nayebi, A. (2026). *ROGUE: Evaluating corrigibility failures in frontier computer-use agents* (arXiv:2606.00341). https://arxiv.org/abs/2606.00341
- Venkatesan, M., Wen, S., Guo, J., Ono, J. P., Ren, L., & Liu, D. (2026). *Plover: Steering GUI agents through plan-centric interaction* (arXiv:2607.15193). https://arxiv.org/abs/2607.15193
- von Holst, E., & Mittelstaedt, H. (1950). Das Reafferenzprinzip: Wechselwirkungen zwischen Zentralnervensystem und Peripherie. *Naturwissenschaften, 37*, 464–476. https://doi.org/10.1007/BF00622503
- Webb, T., Mondal, S. S., & Momennejad, I. (2025). A brain-inspired agentic architecture to improve planning with LLMs. *Nature Communications, 16*, 8633. https://doi.org/10.1038/s41467-025-63804-5
- Wei, J., Liu, J., Liu, L., Hu, M., Ning, J., Li, M., Yin, W., He, J., Liang, X., Feng, C., & Yang, D. (2025). *Learning, reasoning, refinement: A framework for Kahneman's dual-system intelligence in GUI agents* (arXiv:2506.17913). https://arxiv.org/abs/2506.17913
- Wolpert, D. M., Miall, R. C., & Kawato, M. (1998). Internal models in the cerebellum. *Trends in Cognitive Sciences, 2*(9), 338–347. https://doi.org/10.1016/S1364-6613(98)01221-2
- Xie, T., Zhang, D., Chen, J., Li, X., Zhao, S., Cao, R., ... Yu, T. (2024). OSWorld: Benchmarking multimodal agents for open-ended tasks in real computer environments. In *Advances in Neural Information Processing Systems 37* (pp. 52040–52094). https://arxiv.org/abs/2404.07972
- Yan, T. (2026). *Losing and reclaiming control: How people describe control breakdowns in public AI coding-agent incidents* (arXiv:2611.40089). https://arxiv.org/abs/2611.40089
- Yu, S., Ling, Y., Xing, J., Zhou, Q., Fang, C., & Chen, Z. (2026). *Software engineering for and with GUI agent* (arXiv:2608.09278). https://arxiv.org/abs/2608.09278
- Zhang, C., Huang, H., Ni, C., Mu, J., Qin, S., He, S., ... Zhang, D. (2025). *UFO2: The Desktop AgentOS* (arXiv:2504.14603). https://arxiv.org/abs/2504.14603
- Zhang, S., Zhang, R., Fu, P., Wang, S., Yang, J., Du, X., Cui, S., Qin, B., Huang, Y., Luo, Z., & Luan, J. (2025). *BTL-UI: Blink-Think-Link reasoning model for GUI agent* (arXiv:2509.15566). https://arxiv.org/abs/2509.15566
- Zou, H. P., Miao, C., Huang, W.-C., Chen, Y., Zhou, Y., Zhang, H., ... Yu, P. S. (2026). *When users change their mind: Evaluating interruptible agents in long-horizon web navigation* (arXiv:2604.00892). https://arxiv.org/abs/2604.00892

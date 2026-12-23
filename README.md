# Awesome On-Policy Distillation

Students receive teacher feedback on their own trajectories. This collection compares visited-state distributions, teacher information, gradient estimators, retained capabilities and training/deployment cost. Offline and adjacent methods retain their own comparison roles.

[Mechanism comparisons](docs/research-map.md) · [Development](docs/development.md) · [Datasets and metrics](docs/benchmarks.md) · [Paper analyses](docs/paper-notes.md) · [Dates and versions](docs/timeline.md) · [Author implementations](docs/implementation.md) · [Resources and access](docs/resources.md)

[Per-paper data protocols](docs/data-protocols.md) · [Fixed source records](docs/source-files.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)


[![Connect student-sampled supports to teacher probability mass](assets/figures/2026.emnlp-main.198-fig-02.png)](assets/figures/2026.emnlp-main.198-fig-02.png)

**Connect student-sampled supports to teacher probability mass.** Beyond Top-k samples distinct token supports from the student distribution with SSS, then weights conditional distillation by teacher mass on that support with TMR. The complete framework retains full-vocabulary teacher mass, support normalization and weighting interfaces. Track support size, tail coverage, full forward passes and training budgets together.

Figure 2 · Yu Wang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.198/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and resources](#code-and-resources) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-23**: Linked GKD to the [ICLR 2024 proceedings](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5be69a584901a26c521c2b51e40a4c20-Abstract-Conference.html) and retained the June 2023 first submission and v3 experiment notes.

- **2026-12-12**: Added fixed-revision links for [OSPD](https://github.com/airaer1998/OSPD/tree/f128cf5e05fad58abb9dc0841e5c6c7fd16b4e8f) batching/curriculum interfaces, [NAIL / Noisy Expert OPD](https://github.com/plau666/NAIL/tree/998afd0e7530efffeb769fa0af9718de901a3c31) mixed-KL trainer, [D-OPSD (image diffusion)](https://github.com/vvvvvjdy/D-OPSD/tree/dd806d22b545dbcafdc549329ad7da22f080b1d0) training code and [SSPO](https://github.com/hkust-nlp/SSPO/tree/64b37a31976ac63341532cae4d7468e0d9f76b2b) agent trainers. The source index separates loss computation, batch construction and agent-training configuration by file.

- **2026-12-12**: Expanded fixed-revision source indexes for [MENTOR](https://github.com/choics2623/MENTOR-RL/tree/a15859124280e981259f544b6e526708b85c9cce) · [CNY](https://github.com/superallen13/CNY/tree/5475b2d87db0e65715b4c9d40ca7886c8cabb146) · [MoralSteer](https://github.com/Sii-yuning/MoralSteer/tree/530e3b2bf600537b9f94e531cb860263dee33aeb) · [OPD-Evolver](https://github.com/bingreeky/opd-evolver/tree/8e563eda420581043132a69be50241bfe05e881a) · [ViCuR](https://github.com/tiankanghui/ViCuR/tree/6836aebe9a6a4d71c334fb81ccf9285b83a672b7) · [SecOPD](https://github.com/pppyb/SecOPD/tree/571502a2a315c4b8820dd878d4569e2a2222cb88) · [H-OPD](https://github.com/buptyqx/H-OPD/tree/dcff686b770fd24e58cabb94c58f051ab772ac83) · [Draft-OPD](https://github.com/Simplified-Reasoning/Draft-OPD/tree/d6f0ec859321959785c65b59eb311fd25f042158) · [VISD](https://github.com/Koreyoshi01/VISD/tree/326b195b0bdd16a935655944f30213bdb4bfefa3) · [TOP-D](https://github.com/xie-lab-ml/TOP-D/tree/7ef05c0ab84730443b8372657c89ca626100fe19). The76-file selection pairs training/implementation entries with licence,missing-file and submodule conditions.

- **2026-12-12**: Added immutable selected-source indexes for [LGR](https://github.com/zui-jiang/LGR/tree/6c75a64485b9cfc0b008de9fdc1e103550486ed4) and [RLRT](https://github.com/beanie00/self-distillation-analysis/tree/f067e2a80923c02f7385006c6020a5eef3eab9c5),covering6 and7files respectively. Reading scopes distinguish launchers/losses,shared analysis tools,file-header permissions and unselected licence/configuration/submodule files. No environment or execution result is implied.

- **2026-12-12**: Added [PMD](https://arxiv.org/abs/2607.01480) cross-batch memory,student-prefix self-distillation and persistence ablations,with subject/coding splits,avg@16 versus score@4,1.45 times training-step timing and memory-free evaluation conditions.

- **2026-12-12**: Added [PURL](https://proceedings.mlr.press/v306/kou26a.html) anchor-conditioned candidate matching,[EDGE](https://aclanthology.org/2026.emnlp-main.624/) gain-gated student-prefix distillation,and [SGCD](https://aclanthology.org/2026.findings-emnlp.1566/) GUI continuation imitation comparisons,with Raw/LC,scaffold-removal and failed-subset budget/metric conditions.

- **2026-12-12**: Added formal identities and actual arxiv revisions for [RLAD](https://proceedings.mlr.press/v306/zhang26bw.html)/[SCoRe](https://proceedings.mlr.press/v306/lyu26j.html) with paired protocols.Compare geometric teacher ratios,α endpoints,extra log-ratio clipping and verified-prefix key-action rewards;preserve selection/overlap conditions and table/prose numeric differences.

- **2026-12-12**: Added formal [RoCo-ACE](https://aclanthology.org/2026.emnlp-main.1840/),[RSTG](https://aclanthology.org/2026.emnlp-main.2089/) and [MENTOR](https://aclanthology.org/2026.emnlp-main.1286/) papers with bilingual protocols and comparisons covering omitted-fact correction,teacher feedback for all-failed groups and online tool-set rewards.Preserve source-specific bylines and cost definitions.

- **2026-12-12**: Added cross-modal audio OPD and explicit off-policy soft-distribution/offline-pivot comparisons.Compare answer privilege,practical coefficient gradients,pool refresh and experiment uncertainty. Methods: [X3-OPD](https://aclanthology.org/2026.emnlp-main.1917/) · [FDSD](https://aclanthology.org/2026.findings-emnlp.1972/) · [Pivot-SD](https://aclanthology.org/2026.emnlp-main.2146/).

- **2026-12-12**: Added rubric-aware expert merging,continuous-policy flow imitation and step-wise agent credit.Compare authentic register,network versus integration cost,and active shaping versus post-decay diagnostics. Methods: [RA-MOPD](https://aclanthology.org/2026.emnlp-main.1115/) · [pi-Flow](https://arxiv.org/abs/2510.14974) · [StepOPSD](https://aclanthology.org/2026.findings-emnlp.209/).

- **2026-12-12**: Added destination-conditioned graph-action credit,adaptive black-box adversarial distillation and localized rank self-distillation.Compare preview access,healthy versus degenerated step timing,and peak versus endpoint selection. Methods: [CNY](https://aclanthology.org/2026.emnlp-main.1931/) · [CE-GAD](https://aclanthology.org/2026.findings-emnlp.843/) · [CPSD](https://aclanthology.org/2026.findings-emnlp.2079/).

- **2026-12-12**: Added memory-lifecycle hindsight distillation,OPD-to-RL staging and complexity-guided mixed self-distillation.Protocol comparisons preserve streaming memory feedback,validation/test reuse,EOS masking,teacher fallback and separate fidelity/safety units. Methods: [OPD-Evolver](https://aclanthology.org/2026.findings-emnlp.832/) · [OPD-then-RL](https://aclanthology.org/2026.findings-emnlp.631/) · [MoralSteer](https://aclanthology.org/2026.emnlp-main.1554/).

- **2026-12-12**: Added label-validated video-grounding curricula,stochastic support/mass weighting and routed audio-velocity supervision.Protocols distinguish sample uses,full-vocabulary proposal work,expert preparation and clip-level paired human tests. Methods: [Video-OPD](https://proceedings.mlr.press/v306/li26im.html) · [Beyond Top-k](https://aclanthology.org/2026.emnlp-main.198/) · [MosaicAudio](https://aclanthology.org/2026.emnlp-main.1013/).

- **2026-12-12**: Added heterogeneous teacher mixtures,paired clean-context security feedback and recoverable visual privilege.Protocol comparisons now distinguish caption preparation,adaptive attack/judge denominators,answer-aware cue construction and rollout allocations. Methods: [H-OPD](https://aclanthology.org/2026.emnlp-main.208/) · [SecOPD](https://aclanthology.org/2026.emnlp-main.1102/) · [ViCuR](https://aclanthology.org/2026.emnlp-main.324/).

- **2026-12-12**: Added shared-response counterfactual constraint scoring and gradient-consensus rollout windows.Comparisons preserve teacher-pass counts,saturation checkpoints,probe staleness,sequence-KL estimator bias and evaluation denominators alongside per-task regressions and compute units. Methods: [CC-OPD](https://aclanthology.org/2026.emnlp-main.1037/) · [ADWIN](https://aclanthology.org/2026.emnlp-main.451/).

- **2026-12-12**: Added a controlled per-token gating comparison over teacher entropy,prompt uncertainty,disagreement and bias.The paired analysis preserves held-out configuration selection,mean-matched static controls and three-seed effect intervals,so correlated sweep counts and retraining variation remain separate. Methods: [Unified Gating](https://aclanthology.org/2026.findings-emnlp.1082/).

- **2026-12-11**: Extended student-state supervision to numerical solvers,image distribution matching,feedback-conditioned teachers,video reasoning and verification-exposed draft errors.Paired comparisons track gold access,rollout reuse,optimizer minibatches,teacher cost,held-out selection and token-level short/long mixtures;formal records preserve source-specific titles and ordered bylines. Methods: [SaT](https://arxiv.org/abs/2611.37497) · [GDMD](https://arxiv.org/abs/2604.19009) · [VPD](https://arxiv.org/abs/2605.15113) · [VISD](https://arxiv.org/abs/2605.06094) · [Draft-OPD](https://arxiv.org/abs/2605.29343).

- **2026-12-11**: Added prefix-fidelity search,visual counterfactual weighting,entropy/competence routing,step-level search-agent distillation and gated reversal of teacher credit. Comparisons retain metric aggregation,teacher-query overhead,source-specific bylines and fixed-commit versus author-entry resource availability. Methods: [LGR](https://arxiv.org/abs/2605.30833) · [VC-OPD](https://arxiv.org/abs/2610.14939) · [SEAD](https://arxiv.org/abs/2606.28562) · [SSPO](https://arxiv.org/abs/2608.12764) · [RLRT](https://arxiv.org/abs/2605.10781).

- **2026-12-11**: Extended comparisons of asynchronous trajectory freshness,teacher noise,token interventions,proposal correction,continuous-state diffusion and black-box distribution matching. Fixed-source records now list commit-bound file selections and their permission/submodule scope alongside paper-specific quality and compute conditions. Methods: [AsyncOPD](https://arxiv.org/abs/2606.24143) · [NAIL](https://arxiv.org/abs/2606.30923) · [Rock Tokens](https://arxiv.org/abs/2605.09253) · [MPOPD](https://arxiv.org/abs/2610.36477) · [D-OPSD](https://arxiv.org/abs/2605.05204) · [PRISM](https://arxiv.org/abs/2604.28123).

- **2026-12-11**: Added internal-layer [OISD](https://aclanthology.org/2026.findings-emnlp.1323/),ranking-space [OPD-GRPO](https://aclanthology.org/2026.findings-emnlp.477/) and diffusion [COPSD](https://aclanthology.org/2026.findings-acl.1344/) with task-specific protocols. Formal records now separate official NeurIPS acceptances from proceedings publication and retain byline/title variants alongside the read revisions.

- **2026-12-11**: Added [Guided-OPD](https://aclanthology.org/2026.emnlp-main.1424/) turn-level interventions, [OSPD](https://aclanthology.org/2026.emnlp-main.2105/) entropy-gated persona compression and [FA-OPD](https://proceedings.mlr.press/v306/wan26n.html) direct action targets. Per-paper protocols distinguish source items,turns,tokens,selection splits and resource terms; [PowerOPD](https://aclanthology.org/2026.emnlp-main.2129/) links its formal record separately from the read revision.

- **2026-12-11**: Extended the complete English analyses and mechanism comparisons. [TGPO](https://aclanthology.org/2026.findings-emnlp.1172/),[Sparse-to-Dense](https://aclanthology.org/2026.findings-emnlp.639/) and [KAT](https://aclanthology.org/2026.emnlp-main.1817/) retain formal EMNLP records separately from their read arXiv revisions. Comparisons now explicitly retain OPCD’s test-checkpoint selection, PreserveReward’s Qwen3.5-397B filter and CodeR1-12K’s dataset identity.


## Contents

- [Research Insights](#research-insights)
- [Objectives and training stability](#objectives-and-training-stability)
- [Context internalization and continual learning](#context-internalization-and-continual-learning)
- [Environment feedback and credit assignment](#environment-feedback-and-credit-assignment)
- [Privileged information and reasoning self-distillation](#privileged-information-and-reasoning-self-distillation)
- [Black-box teachers and adversarial distillation](#black-box-teachers-and-adversarial-distillation)
- [Reasoning efficiency and compression](#reasoning-efficiency-and-compression)
- [Surveys and research maps](#surveys-and-research-maps)
- [Teacher compatibility and learnability](#teacher-compatibility-and-learnability)
- [Interactive imitation learning](#interactive-imitation-learning)
- [Long-horizon agents and trajectory reuse](#long-horizon-agents-and-trajectory-reuse)
- [Multiple teachers and expert merging](#multiple-teachers-and-expert-merging)
- [Visual evidence and multimodal distillation](#visual-evidence-and-multimodal-distillation)
- [Trajectory sources and offline controls](#trajectory-sources-and-offline-controls)
- [Tokenizers and heterogeneous models](#tokenizers-and-heterogeneous-models)
- [Reward modeling and policy distillation](#reward-modeling-and-policy-distillation)
- [Training systems and trajectory reuse](#training-systems-and-trajectory-reuse)
- [Theory and objective design](#theory-and-objective-design)
- [Multimodal and adversarial distillation](#multimodal-and-adversarial-distillation)
- [Diffusion and multimodal policy distillation](#diffusion-and-multimodal-policy-distillation)
- [Rollout sources and offline controls](#rollout-sources-and-offline-controls)
- [Adaptive objectives and curricula](#adaptive-objectives-and-curricula)
- [Multimodal grounding and token credit](#multimodal-grounding-and-token-credit)
- [Teacher reliability and lookahead supervision](#teacher-reliability-and-lookahead-supervision)
- [Agentic search and credit assignment](#agentic-search-and-credit-assignment)
- [Continuous-state and solver teachers](#continuous-state-and-solver-teachers)
- [Mutual and co-evolving teachers](#mutual-and-co-evolving-teachers)
- [Diffusion distribution matching and reward guidance](#diffusion-distribution-matching-and-reward-guidance)
- [Feedback and credit assignment](#feedback-and-credit-assignment)
- [Rollout generation and routing](#rollout-generation-and-routing)
- [Trust regions and stabilized teacher targets](#trust-regions-and-stabilized-teacher-targets)
- [Multimodal feedback and token credit](#multimodal-feedback-and-token-credit)
- [Inference acceleration and systems](#inference-acceleration-and-systems)
- [Adaptive objectives and gating](#adaptive-objectives-and-gating)
- [Conditioned teachers and credit assignment](#conditioned-teachers-and-credit-assignment)
- [Inference efficiency and supervision truncation](#inference-efficiency-and-supervision-truncation)
- [Heterogeneous teachers and multimodal feedback](#heterogeneous-teachers-and-multimodal-feedback)
- [Support sets,gradients and local distributions](#support-setsgradients-and-local-distributions)
- [Scheduling distillation and reinforcement learning](#scheduling-distillation-and-reinforcement-learning)
- [Budgets and training stability](#budgets-and-training-stability)
- [Offline and off-policy comparisons](#offline-and-off-policy-comparisons)
- [Context and knowledge internalization](#context-and-knowledge-internalization)
- [Selective supervision and credit assignment](#selective-supervision-and-credit-assignment)
- [Agents and tool interaction](#agents-and-tool-interaction)
- [Objectives and optimization geometry](#objectives-and-optimization-geometry)
- [Black-box teachers and distribution matching](#black-box-teachers-and-distribution-matching)
- [Privileged contexts and self-distillation](#privileged-contexts-and-self-distillation)
- [Interactive imitation comparisons](#interactive-imitation-comparisons)

## Research Insights

### 1. Objectives and estimation: specify distributions, supports and gradient conventions

- **Truncated support, control variates and residual guidance.** [Revisiting OPD](https://arxiv.org/abs/2603.25562v2) normalizes teacher and student on a teacher-top-K support;[vOPD](https://arxiv.org/abs/2605.07865v2) introduces a control-variate baseline for sampled supervision. Compare support truncation, tail handling and gradient estimation independently, then match sampling and masking settings.

  [AR-OPD](https://arxiv.org/abs/2606.10385v1) interpolates partial/full-solution log probabilities after residual clipping. Lambda=1 recovers the unclipped full target only when clipping is inactive. Compare partial-solution leakage, two-view teacher cost and checkpoint-specific results together.

- **Reward scales, ranking probabilities and teacher anchors.** [PowerOPD](https://arxiv.org/abs/2606.17199v1) bounds a local power-probability reward while changing its scale and objective. Different alphas maximize Avg@8 and Pass@8. Keep one configuration per result row and distinguish sampled rewards from full-logit computation.

  [OPD-GRPO Reranker](https://aclanthology.org/2026.findings-emnlp.477/) matches first-choice Plackett–Luce marginals alongside ranking rewards. Its KL-removed ablation is competitive. Retain teacher relevance quality, candidate pools, query-micro/task-macro aggregation and checkpoint selection when testing the distribution-matching contribution.

  [RLAD](https://proceedings.mlr.press/v306/zhang26bw.html) inserts teacher probabilities into a geometric old-student/teacher denominator and weights the ratio by outcome advantage. Compare normalized versus unnormalized anchors and the extra log-ratio clamp while holding rollouts fixed. Formula/AppendixC give α1=GRPO; the main prose reverses the endpoints. PPO-style clipping supplies a surrogate saturation rule; measure actual drift and retain zero-advantage behavior alongside reward gains.


[![Separate teacher alignment from student-generated rankings](assets/figures/2026.findings-emnlp.477-fig-01.png)](assets/figures/2026.findings-emnlp.477-fig-01.png)

**Separate teacher alignment from student-generated rankings.** The complete reranker pipeline first aligns the teacher with LLM-judge feedback, then lets the student sample rankings from its own Plackett–Luce policy under soft teacher rewards. Preserve both stages when comparing ranking generators, reward sources, ranking-distribution KL and ID/OOD metrics.

Figure 1 · Vignesh Prabhakar et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.477/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Support coverage and distribution projection.** [Beyond Top-k](https://aclanthology.org/2026.emnlp-main.198/) samples distinct support tokens and weights conditional KL by original teacher mass. Compare SSS, TMR and deterministic supports at the same k; full-vocabulary forwards remain. Qwen mean26.5 exceeds24.7/25.1, but AIME25 Pass@16 is40.0 below43.3.Report step seconds, throughput and the relative-cost column separately; nonzero tail-selection probability is a long-run coverage mechanism.

  [FDSD](https://aclanthology.org/2026.findings-emnlp.1972/) replays old soft rollouts and detaches clipped importance/advantage coefficients before weighted cross-entropy. This is an off-policy comparison: recompute the dense target, support and coefficient-gradient convention before comparing it with fresh-prefix OPD.Separate3 independent runs from 32decoding trials and keep negative-advantage repulsion explicit.


[![Read student mass, teacher mass and support gaps together](assets/figures/2026.emnlp-main.198-fig-01.png)](assets/figures/2026.emnlp-main.198-fig-01.png)

**Read student mass, teacher mass and support gaps together.** Beyond Top-k Figure 1 retains all six panels. The top row compares student and teacher mass on deterministic student top-k supports; the bottom row shows positions with large mass gaps and sampled tokens outside the support. Retain support sizes, model pairs and position fractions to distinguish conditional matching from full probability coverage.

Figure 1 · Yu Wang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.198/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. States and sampling: place supervision on student-visited paths

- **History, policy age and rollout reuse.** [OEL](https://arxiv.org/abs/2603.16856v2) samples new responses under stored histories;[CARE-OPD](https://arxiv.org/abs/2611.34756v1) also retains a history/response distinction.[TRD](https://arxiv.org/abs/2606.08432v2) trains on saved teacher-revised trajectories. Compare state visitation, response freshness and replay reuse as separate axes.

  [AsyncOPD](https://arxiv.org/abs/2606.24143) changes rollout/learner synchronization; [MPOPD](https://arxiv.org/abs/2610.36477) changes the proposal distribution and uses clipped prefix importance ratios. Compare the source of each trajectory, policy versions, clipping and complete compute budgets. Learner token throughput, training wall time and response length have distinct denominators.

  [TOP-D](https://arxiv.org/abs/2607.04751) stabilizes distillation with a proximal teacher and rollout reuse. Its reward algebra avoids additional teacher evaluations, but the baseline uses one512-prompt minibatch while TOP-D uses sixteen32-prompt minibatches. Track generated tokens, teacher forwards, optimizer steps and wall time separately.[Draft-OPD](https://arxiv.org/abs/2605.29343) similarly separates decoding speedup from training and serving-throughput budgets.

- **Takeover, prefix fidelity and state coverage.** [Guided-OPD](https://aclanthology.org/2026.emnlp-main.1424/) assigns a source to each whole action turn. Compare teacher probability schedules and KL direction jointly, then evaluate pure-student deployment. Mixed earlier turns also change later histories, so a pure-policy occupancy decomposition requires additional assumptions.

  [LGR](https://arxiv.org/abs/2605.30833) searches nearby continuation states when the teacher loses fidelity on student prefixes; [RLRT](https://arxiv.org/abs/2605.10781) reverses teacher credit only after a correct student response. Compare teacher confidence, outcome gating, additional queries and low-confidence failure cases. LGR’s analytic candidate-prefill cost ratio and RLRT’s fixed-update results have different compute denominators.

  [SaT](https://arxiv.org/abs/2611.37497) branches a numerical solver from student PDE states;[GDMD](https://arxiv.org/abs/2604.19009) scores generated image states;[Draft-OPD](https://arxiv.org/abs/2605.29343) replays verification-exposed draft errors. Compare state generation, teacher targets and refresh rules before choosing KL, action regression or score matching. Keep scheduler/checkpoint selection on evaluation trajectories visible in the PDE comparison.


[![Trace curriculum and KL direction through whole-turn generators](assets/figures/2026.emnlp-main.1424-fig-02.png)](assets/figures/2026.emnlp-main.1424-fig-02.png)

**Trace curriculum and KL direction through whole-turn generators.** Guided-OPD selects the student or teacher for each whole turn while a β curriculum decays toward student-only trajectories. The complete grid retains history H, answer A, observation O and generator assignments. Student turns use reverse-KL targets; teacher turns use forward-KL targets. Compare visited histories, generation sources and final student-only deployment.

Figure 2 · Gengsheng Li et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1424/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Diffusion states and successful continuations.** [D-OPSD](https://arxiv.org/abs/2605.05204) matches teacher velocity on states generated by the current image student. [Self-future d-OPSD](https://arxiv.org/abs/2606.18195) uses later revealed text to teach masked-token predictions on student denoising trajectories. Compare state generation, teacher information, correctness filtering and task-specific quality before discussing speed.

  [SGCD](https://aclanthology.org/2026.findings-emnlp.1566/) hands a live student state to a skill-conditioned policy, then trains successful fixed continuations with masked NLL. Compare state provenance and optimization separately: its142-failure continuation score39.2 differs from full-task8B success55.1. This related imitation-learning control helps test whether recovery comes from better state coverage or online distribution feedback.

- **Memory lifecycles and current-policy prefixes.** [OPD-Evolver](https://aclanthology.org/2026.findings-emnlp.832/) trains selection, execution, writing and maintenance through a privileged teacher on student prefixes. Compare attribution against frequency scoring under the same retrieved candidates and stream reset. Outcome contrasts remain policy-dependent; appendix bias terms should accompany credit claims. The 4B attribution ablation falls38.67→32.13.InterCode labels and training-based tables remain separate; three shuffled task orders assess streaming robustness.

  [PMD](https://arxiv.org/abs/2607.01480) updates a memory-conditioned teacher from current student attempts, and distills it at the same student prefixes. Transient versus persistent memory gives science75.7→77.2 and coding48.1→51.7 for Qwen3-8B. Match teacher context, active tokens and GPU time when comparing: median step time37.0→53.6 seconds is1.45times, and the main memory-free policy differs from memory-augmented transfer controls.


[![Pair fast memory interaction with slow policy internalization](assets/figures/2026.findings-emnlp.832-fig-01.png)](assets/figures/2026.findings-emnlp.832-fig-01.png)

**Pair fast memory interaction with slow policy internalization.** OPD-Evolver pairs a fast loop for memory selection, execution, writing and maintenance with a slow loop that distills outcome-calibrated hindsight. Retain current student prefixes, teacher conditions, candidate memories and streaming task order when aligning capability ablations and inference costs.

Figure 1 · Guibin Zhang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. Teachers and information: align privilege, preparation and selection budgets

- **Reference solutions, feedback and hindsight diagnosis.** [OPSD](https://arxiv.org/abs/2601.18734v4) supplies reference solutions,[OPCD](https://arxiv.org/abs/2602.12275v2) supplies experience, and [SDPO](https://arxiv.org/abs/2601.20802v2) supplies feedback. Record how that context is acquired, how the teacher updates and which information remains available at deployment.

  [HINT](https://arxiv.org/abs/2606.11559v2) compresses completed trajectories into turnwise diagnoses before supervising original action tokens. Its single-author audit includes wrong and vague diagnoses. Pair parse/coverage statistics with future-information checks, turn success and reflection-plus-teacher cost.

  [VPD](https://arxiv.org/abs/2605.15113) conditions a variational teacher on feedback at the same student prefix;[SSD](https://arxiv.org/abs/2611.12016) switches who generates while retaining teacher supervision over all positions. Both retain answer information in particular training regimes. Compare gold access, failed-group filtering, E-step policy updates and resident GPU counts alongside accuracy and emitted-token savings.

- **Peers, expert mixtures and rubrics.** [OPCoD](https://arxiv.org/abs/2606.14368v1) conditions a self-teacher on peer comments and validation gaps.[DeepSeek-V4](https://arxiv.org/abs/2606.19348v1) consolidates domain experts into one student. Report peer/expert preparation, feedback/validation and isolated merging ablations before attributing final system scores to OPD.

  [H-OPD](https://aclanthology.org/2026.emnlp-main.208/) mixes top-k-union teacher distributions before reverse KL. Compare fixed versus entropy-based weights at the same k, caption filter and teacher sizes. Report offline descriptions, two-teacher work and step latency separately. Table1 gives53.5 while prose gives53.6; default temperature1.0 and best ablation0.5 identify different settings.

  [RA-MOPD](https://aclanthology.org/2026.emnlp-main.1115/) weights student-prefix KL with RM perturbation scores and mixes two expert probabilities. Compare each control under fixed validation splits and actual teacher cost. The 4B rubric mean4.21 exceeds Base4.09, while register3.74remains below gold4.28. Human ratings, RM scores and classroom learning outcomes answer different questions; validate them separately.


[![Compare task routing with token-level arbitration on shared trajectories](assets/figures/2026.emnlp-main.208-fig-02.png)](assets/figures/2026.emnlp-main.208-fig-02.png)

**Compare task routing with token-level arbitration on shared trajectories.** H-OPD Figure 2 retains task-level routing, dual-teacher token arbitration and training-performance panels. Compare VL/text teachers on the same input and shared student trajectory, then fix top-k, teacher preparation and forward-pass budgets to separate teacher complementarity from arbitration weights.

Figure 2 · Qixiang Yin et al. · [Paper](https://aclanthology.org/2026.emnlp-main.208/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Trusted contexts and visual/audio cues.** [SecOPD](https://aclanthology.org/2026.emnlp-main.1102/) scores attacked-context student tokens with a clean-context teacher. Compare adaptive pass@10 ASR jointly with benign utility and preserve the witness/all-six-YES judge rule. PISmith ASR9.0% versus 94.0% coexists with AgentDojo4.7% versus GRPO0.7%, whose utility is82.5% versus 90.7%. Match attack mixtures when isolating token-level feedback.

  [ViCuR](https://aclanthology.org/2026.emnlp-main.324/) learns a sink-token recovery module from cue-conditioned teacher feedback. Compare cue-only, recovery-only and combined variants under the same backbone and rollout budget. Cue construction sees solutions/available answers; the 1000-pair same-backbone audit leaves12.5% outside full input and scores the supplied cues, with coverage assessed separately. Separate recovery capacity, answer-guided evidence selection and visual grounding; retain MathVista regressions.

  [X3-OPD](https://aclanthology.org/2026.emnlp-main.1917/) aligns student audio rollouts with a text teacher that also sees gold answers. Compare answer privilege, caption quality and rollout source independently. BBA93.6versus87.9coexists with Music72.4below74.9.Tier2human review covers5%, and transcript ASR checks characterize transcription consistency; prosody and reasoning require their own tests. Report acoustic regressions alongside reasoning gains.


[![Score attacked student trajectories with a clean-context teacher](assets/figures/2026.emnlp-main.1102-fig-02.png)](assets/figures/2026.emnlp-main.1102-fig-02.png)

**Score attacked student trajectories with a clean-context teacher.** SecOPD samples the student on an attacked context containing trusted prompts and external inputs, then scores the same tokens with a frozen teacher on the corresponding clean input. The complete diagram retains token feedback and the updated answer. Compare trusted-information access, attack mixtures, token feedback, ASR and benign utility together.

Figure 2 · Yibo Peng et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1102/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Reliability filtering and stage transitions.** [Video-OPD](https://proceedings.mlr.press/v306/li26im.html) supplies same-prefix token feedback while TVDF uses gold temporal labels to select training instances. Compare random, gold-validated and disagreement-prioritized subsets under fixed data and rollout budgets. The main text uses KL disagreement; AppendixB defaults to teacher/student IoU gaps. The approximately20%training-time result compares1versus8rollouts and leaves expert preparation/selection scope open.

  [OPD-then-RL](https://aclanthology.org/2026.findings-emnlp.631/) switches from token teacher feedback to pure GRPO after 60 steps. Compare staging and joint losses at equal total updates while recording teacher calls and EOS masking. Logic pass@1mean80.6 versus 53.9for OPD contrasts with a modest math31.8versus31.0; three strongest math baselines are statistical ties. FullMATH500 is used for validation and included in the test aggregate, so a fresh comparison should reserve a separate selection set.

### 4. Credit and routing: connect supervision granularity to behavior

- **Entropy, disagreement and group-failure gates.** [SEAD](https://arxiv.org/abs/2606.28562) routes entropy zones and competence levels; [VC-OPD](https://arxiv.org/abs/2610.14939) weights visually dependent tokens; [SSPO](https://arxiv.org/abs/2608.12764) applies teacher-derived joint step likelihoods to incorrect tool trajectories while correct trajectories retain ordinary GRPO. Compare the sampled unit, retained examples, token versus step likelihood and tool-observation masking, then report teacher-forward and full training costs separately.

  [Unified Gating](https://aclanthology.org/2026.findings-emnlp.1082/) exposes teacher-token entropy, prompt uncertainty, disagreement and bias inside one sigmoid family. Compare dynamic gates with static gates at their observed mean and with magnitude-matched one-channel restrictions. Then retrain selected pairs: the hate G4 advantage shrinks from 3.84 points in the exploratory run to 1.43±3.09 points across three seeds. The correlated33/36 and 19/26 cell counts describe this sweep; independent tests use retraining seeds, while comparisons with published EOPD/ToDi systems require their corresponding system configurations.

  [RSTG](https://aclanthology.org/2026.emnlp-main.2089/) activates teacher-prefix feedback only when every student rollout fails, weights it by teacher mean@8, and selects tokens with entropy/discrepancy Soft-OR. Its51.37→52.69→53.24→55.39ablation separates weighting, token selection and added teacher SFT.Cross each switch at matched teacher-sampling cost; large disagreement and sampled teacher proficiency are separate reliability signals.


[![Separate online interaction from post-rollout credit shaping](assets/figures/2026.findings-emnlp.209-fig-01.png)](assets/figures/2026.findings-emnlp.209-fig-01.png)

**Separate online interaction from post-rollout credit shaping.** StepOPSD retains online GRPO environment interaction, then parses action boundaries and rescores local spans with hindsight teachers to modulate advantages. The complete pipeline covers rollout, structural parsing, local supervision and policy updates. Track teacher-visible information, clipping, variance and environment outcomes together.

Figure 1 · Yanfei Zhang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.209/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Shared prefixes, constraints and omitted anchors.** [CC-OPD](https://aclanthology.org/2026.emnlp-main.1037/) scores one student rollout under full and leave-one-out teacher prompts. Sum the tokenwise likelihood shifts to shape OPD, then compare leave-all, random-subset and singleton anchors under the same optimizer settings. Keep the |C|+1 teacher passes, validation-based tuning and judge failure denominator visible. LOO averages51.4versusLA50.5, butCFBench37.8 is belowLA38.0; the value of credit information varies across benchmarks, supporting task-specific reporting.

  [CNY](https://aclanthology.org/2026.emnlp-main.1931/) adds recap-conditioned log-ratio credit only to sampled walk-ID tokens. Compare β=0/.03 at matched rewards, rollouts and preview exposure. The 4B WikiCS sweep rises69.5→75.1; recaps see destination text plus neighbour previews. Report that privileged input and keep monitored/best-checkpoint analyses separate from final held-out evaluation.

  [RoCo-ACE](https://aclanthology.org/2026.emnlp-main.1840/) uses matched reference-conditioned/reference-free scores at the same student prefix to weight reached tokens; ACE adds reference-prefix supervision for omitted anchors. Compare uniform versus contrastive rollout weights while holding ACE fixed, then cross anchor correction with teacher refresh. EVOKE injection27.6 coexists with retention56.5 below base57.2; the reference-support proxy and retention trade-off remain separate.

- **Steps, tools and key actions.** [StepOPSD](https://aclanthology.org/2026.findings-emnlp.209/) clips sign-aware token multipliers and normalizes step-wise mean modifications. The stale teacher refreshes every10 steps, but λreaches0at50; later gap curves measure drift while the shaping weight retains that value. Compare schedules under matched teacher access, including correctness-only fallback. ALF83.6and Search45.7come from different settings; retain weaker subsets and missing follow-ups.

  [MENTOR](https://aclanthology.org/2026.emnlp-main.1286/) scores online student rollouts against a verified teacher tool set, allowing order/count variation while separately checking final answers and execution. Compare set, multiset, ordered and partial-overlap rewards on the same student policy, then report task success alongside tool-distribution alignment. The one-time teacher-reference corpus and online student sampling have distinct refresh rules; set agreement measures tool selection, while argument semantics require separate verification.

  [SCoRe](https://proceedings.mlr.press/v306/lyu26j.html) collects sparse teacher edits, then evaluates fresh student suffixes from fixed verified prefixes with teacher key-action rewards. Cross original-question/verified-prefix starts with final-only/key-step rewards: the 7Bmean52.3 falls to 48.4without shortened starts and 49.7without key rewards. Preserve mixed F1/accuracy units and audit WebWalker overlap before interpreting unseen-task transfer.

### 5. Supervision interfaces: compare sequence, action and multimodal signals

- **Black-box feedback and discriminators.** [GAD](https://arxiv.org/abs/2511.10643v3) learns sequence-level discriminator rewards from teacher text;[OmniOPD](https://arxiv.org/abs/2606.01476v2) constructs block-level proxies from continuations. Match teacher calls, discriminator training and proxy validity before comparing either with token-logit supervision.

  [PRISM](https://arxiv.org/abs/2604.28123) and [GRGC](https://arxiv.org/abs/2609.39757) use teacher/student response discrimination. The supervision unit is a sequence-level learned score. Compare critic training, group geometry, student sampling and teacher-response cost separately from token-logit matching and generic task rewards.

- **Internal teachers and parallel prediction.** [OISD](https://aclanthology.org/2026.findings-emnlp.1323/) teaches intermediate layers from a detached final layer while the final layer generates trajectories. Compare signed-advantage handling, layer choice and logit/attention ablations; include the additional training time before attributing efficiency to intermediate supervision.

  [COPSD-Diffusion](https://aclanthology.org/2026.findings-acl.1344/) reports correct Sudoku cells and final math answers under different tokens-per-step settings. Compare equal task metrics and measured time, with the normalization assumptions explicit, when relating improved early predictions to deployment speed.

- **Video grounding and audio-expert routing.** [VISD](https://arxiv.org/abs/2605.06094) uses verified video evidence and a structured teacher to allocate token credit. Compare privileged evidence access, teacher replay and judge cost with grounding metrics: Charades mIoU improves42.7→44.6 whileR@0.7 falls24.7→21.6.Optimization steps and training rewards describe learning behavior. Jointly report each grounding metric and the complete API budget to assess deployment tradeoffs.

  [MosaicAudio](https://aclanthology.org/2026.emnlp-main.1013/) centers student-visited velocity-KL scores within rollout groups and routes one specialist per batch. Compare cyclic versus random routing under a fixed anchor, then vary anchor frequency while holding routing fixed. PQ7.00 with anchoring removed exceeds6.75, but held-out reward-set FD degrades3.50versus1.85.MOS tests use80 paired clip means;960 A800 GPUh includes four teacher runs and consolidation, with cold-start annotation cost reported separately.


[![Route axis-specific velocity supervision on student denoising states](assets/figures/2026.emnlp-main.1013-fig-01.png)](assets/figures/2026.emnlp-main.1013-fig-01.png)

**Route axis-specific velocity supervision on student denoising states.** MosaicAudio decomposes semantic, temporal, aesthetic and spatial axes, specializes experts, consolidates teacher velocities on student-visited denoising states and deploys one student. Retain one-axis-per-batch routing, perceptual anchors and training-only teachers/reward models. Compare axis-specific quality, FD and complete budgets.

Figure 1 · Huadai Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1013/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Action distributions and candidate scoring.** [FA-OPD](https://proceedings.mlr.press/v306/wan26n.html) matches teacher actions at student-visited states while also learning discriminator rewards. Track direct action supervision separately from scalar reward shaping, and compare shared-reward controls before attributing gains to distillation. Its withdrawn earlier identifier and new framing count as one work.

  [PURL](https://proceedings.mlr.press/v306/kou26a.html) uses a teacher anchor to score fresh student candidates locally, and matches a normalized candidate distribution through forward KL. Compare it with token-level OPD by matching K, anchor calls, scorer updates and sequence-length handling. Table2 Geometry win rates .724/.709 versus SFT .613/.583 describe Raw/LC preference against GPT-4o; the theorem conditions on local scores.

### 6. Efficiency and preparation: place local acceleration within complete costs

- **Reasoning compression, subspaces and gradient windows.** [CRISP](https://arxiv.org/abs/2603.05433v7) compresses reasoning while some difficult-task results regress.[Prefix OPD](https://arxiv.org/abs/2602.15260v1) truncates training rollouts and restores long generation at evaluation. Report train sampling, teacher forwards, test length and pass@k alongside first-answer quality.

  [Dense Supervision,Sparse Updates](https://arxiv.org/abs/2606.13657v4) obtains masks after full training and rescales singular-subspace reconstructions.[Geometry of OPD](https://arxiv.org/abs/2606.07082v3) tests early-subspace projection. Separate BF16-visible zeros, low spectral concentration and usable computation savings.

  [ADWIN](https://aclanthology.org/2026.emnlp-main.451/) selects short synchronized windows using batch prefix/full-gradient consensus, with 64probe samples and bounded staleness. Compare this with fixed and linearly scheduled prefixes, and report probe cost separately from the online path. Itsγ0 token-local estimator truncates future costs; sequence-KL estimation requires a separate bias analysis. Strong-to-weak average37.2→40.3 at5.0→1.2EFLOPs coexists with individual-task regressions so report truncation effects for each task.


[![Locate operating points by support size and mass exponent](assets/figures/2026.emnlp-main.198-fig-04.png)](assets/figures/2026.emnlp-main.198-fig-04.png)

**Locate operating points by support size and mass exponent.** Beyond Top-k Figure 4 varies support size k and teacher-mass exponent β in two complete panels, with red markers for defaults. Evaluate average quality separately from measured savings: when smaller supports retain full teacher forwards, measure gradients, memory and complete training time explicitly.

Figure 4 · Yu Wang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.198/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Discriminator schedules and continuous-policy integration.** [CE-GAD](https://aclanthology.org/2026.findings-emnlp.843/) combines a1.5B critic, adaptive discriminator intervals, actor gates and advantage controls. Its7B step time212.9→26.1 seconds accompanies length1536→324 and update frequency1→.19.Compare healthy and degenerated baselines separately, then report full training/teacher-cache cost. Qwen7B improves, but Llama mean.4682 is slightly below GAD.4684.

  [pi-Flow](https://arxiv.org/abs/2510.14974/) queries a flow teacher at student-visited states while a network-free policy supplies intermediate velocities. Report network evaluations, policy integration time and teacher-state sampling separately. FLUX uses a teacher-to-student curriculum; its full run is mixed.1NFE FID2.85and2NFE1.97use different budgets; lower FID is better, and FACM reaches1.52.

- **Text-block coverage and experience-gate budgets.** [Cross-Tokenizer OPD](https://arxiv.org/abs/2606.09456v1) redistributes observed block likelihoods between tokenizations. Equal decoded text can carry different model probabilities; evaluate each model’s probability space explicitly. Track skipped long blocks, byte fallback, tail handling and initial SFT before interpreting estimated conversion savings.

  [EDGE](https://aclanthology.org/2026.emnlp-main.624/) estimates experience gain from 4conditioned and 4plain rollouts, then gates both the RL baseline and student-prefix distillation. Match active rollout counts when comparing gate ablations. The 7B ALFWorld scaffold-removal test retains86.8 from 90.4;417.72 versus 347.12 seconds per step measures compute overhead in that configuration.

### 7. Evaluation and capability retention: preserve aggregation units, variability and task differences

- **Context robustness and teacher noise.** [No-Context Anchoring](https://arxiv.org/abs/2606.11627v2) reduces Harm in 12of14 configurations, with regressions in the others. Harm conditions on answers already correct with only the question as input. Compare both contextual and context-free accuracy and account for the extra differentiable branch.

  [NAIL](https://arxiv.org/abs/2606.30923) separates its theoretical exponential-weighting algorithm from the greedy-prefix KL proxy used in experiments. [Rock Tokens](https://arxiv.org/abs/2605.09253) studies interventions on particular token classes. Preserve teacher-noise settings, screening multiplicity and matched training-time controls when comparing robustness.

- **Sampling coverage, effect intervals and endpoint selection.** [SEAD](https://arxiv.org/abs/2606.28562) calls its average success over32 responses Pass@32; [RLRT](https://arxiv.org/abs/2605.10781) reports both average accuracy and at-least-one success, with an Instruct4B example moving69.4→70.4 while pass rate moves93.3→90.0. Preserve the aggregation rule, response count, decoding settings, checkpoint and uncertainty alongside each number. A larger average can coexist with lower sampling coverage.

  [MoralSteer](https://aclanthology.org/2026.emnlp-main.1554/) uses one complexity signal for continuous KL weights, student/teacher trajectory mixing and curriculum. Compare these controls independently while reporting fallback fractions and warmup cost. The 4B warmup-only 4.591 versus full4.983 separates initialization from distillation. Observed safety-rate point differences within±1pp describe sample differences; interval estimates characterize the true-effect range; keep sample counts, uncertainty and fidelity-relative percentages separate.

  [CPSD](https://aclanthology.org/2026.findings-emnlp.2079/) selects in-group winners by embedding edit distance, then applies top100ListMLE in 8–64 token patches. Factorial controls separate picker, scope and loss form. Teacher ranking invariance leaves student-scale effects open; the.25cap acts on loss values, while gradient norms require separate measurement. Report both peak and endpoint: tool-use loses11.8pp from peak while the 8B six-task peak mean reaches72.72.


[![Separate three training controls driven by one complexity signal](assets/figures/2026.emnlp-main.1554-fig-01.png)](assets/figures/2026.emnlp-main.1554-fig-01.png)

**Separate three training controls driven by one complexity signal.** MoralSteer drives KL interpolation, teacher/student trajectory mixing and curriculum stages with one moral-complexity signal M(c). Ablate these controls separately while retaining warmup, fallback, fidelity, safety and sampling uncertainty to compare initialization and distillation effects.

Figure 1 · Shaojie Shi et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1554/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Mixture routing, capability retention and data refresh.** [LongBlocks teacher-anchored RL](https://arxiv.org/abs/2605.12227) mixes short/long data10/90 by tokens and uses a stronger teacher;[CaMOPD](https://arxiv.org/abs/2605.27115) alternates recovery/preservation updates and selects gap mass;[CoPD](https://arxiv.org/abs/2604.27083) co-evolves expert branches. Compare token shares, update shares, selection mass and per-domain results. Their retention mechanisms act at different aggregation levels, and individual language/video metrics can decrease.

  [Pivot-SD](https://aclanthology.org/2026.emnlp-main.2146/) caches frozen-base denoising states and applies local CE/unlikelihood. Cross frozen versus refreshed pools with pivot versus uniform supervision to isolate those effects. Three whole-pipeline reruns resample questions, trajectories and seeds;512-token results use one run. The 2.8hcost and 22.9h5000-step RL budget are separate comparisons, while1 SD intervals describe run variability, with significance assessed through a statistical test.

## Data and metrics

[Tasks and metrics](docs/benchmarks.md) · [Per-paper protocols](docs/data-protocols.md) · [Protocol JSON](data/protocols.json) · [Protocol CSV](data/protocols.csv) · [Paper JSON](data/papers.json) · [Paper CSV](data/papers.csv)

Read protocols and results by task, sampling unit, teacher information, metric aggregation and complete budget.


[![Define acceptance operating points with utility and attack success](assets/figures/2026.emnlp-main.1102-fig-03.png)](assets/figures/2026.emnlp-main.1102-fig-03.png)

**Define acceptance operating points with utility and attack success.** SecOPD Figure 3 pairs SEP Utility with SEP PISmith Adaptive ASR under adaptive PISmith attacks, with a black star as an ideal reference. Evaluate lower attack success and higher benign utility separately, preserving attack protocols, models and training conditions for joint comparisons.

Figure 3 · Yibo Peng et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1102/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and resources

[Author implementations](docs/implementation.md) · [Fixed source records](docs/source-files.md) · [Resources and access](docs/resources.md) · [Figure credits](docs/figure-credits.md)

## Papers

Entries descend by first known release within each topic; formal-record date precision is retained when first-submission dates are unknown.

### Objectives and training stability

- **[2026-11] [ELPSD] The Teacher Is Already Inside: Self-Distilling Looped Language Models Beyond Their Last Loop** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32452v1) · [PDF](https://arxiv.org/pdf/2611.32452v1) · [Details](docs/paper-notes.md#elpsd)

  ELPSD freezes a looped language model's initial weights and extrapolates a teacher from first- and last-loop log distributions as (1+w)log p_last−w log p_first. Full-vocabulary reverse KL on the student's own last-loop trajectories directly trains the deployed loop.

- **[2026-11] [cOPD Dual Branch] Contrastive On-Policy Distillation via Dual-Branch Supervision** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.28359v1) · [PDF](https://arxiv.org/pdf/2611.28359v1) · [Details](docs/paper-notes.md#copd-dual-branch)

  cOPD uses strong-teacher, reference-student and weak-teacher probability orderings on reference-student top16 candidates to form disjoint positive/negative branches, amplifying reliable candidates and suppressing erroneous ones.

- **[2026-09] [GRGC] Revisiting On-policy Adversarial Black-Box Distillation: Calibrating Groupwise Reward Geometry for Effective Advantage Construction** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2609.39757v1) · [PDF](https://arxiv.org/pdf/2609.39757v1) · [Formal](https://neurips.cc/virtual/2026/poster/155928) · [Code](https://github.com/2018cx/GRGC) · [Details](docs/paper-notes.md#grgc)

  Improve on-policy black-box adversarial distillation by conditioning the geometry of critic rewards within each student's response group.

- **[2026-07] [COPSD-Diffusion] On-Policy Self-Distillation for Efficient Diffusion Language Models with Early-Stage Calibration** · Findings of ACL 2026 · published

  [Paper](https://aclanthology.org/2026.findings-acl.1344/) · [PDF](https://aclanthology.org/2026.findings-acl.1344.pdf) · [Formal](https://aclanthology.org/2026.findings-acl.1344/) · [Details](docs/paper-notes.md#copsd-diffusion)

  Calibrate early masked-diffusion predictions using later-context self-supervision on model-generated responses.

- **[2026-06] [PowerOPD] PowerOPD: Stabilizing On-Policy Distillation with Bounded Power Transformation** · EMNLP 2026 Main · published

  [Paper](https://arxiv.org/abs/2606.17199v1) · [PDF](https://arxiv.org/pdf/2606.17199v1) · [Formal](https://aclanthology.org/2026.emnlp-main.2129/) · [Code](https://github.com/EIT-NLP/PowerOPD) · [Details](docs/paper-notes.md#poweropd)

  The detached sampled-token log-probability gap is replaced by pTeacher^alpha−pStudent^alpha. Positive alpha keeps this reward in[-1, 1]and preserves its sign before sampled policy-gradient updates.

- **[2026-06] [Dense Supervision, Sparse Updates] Dense Supervision, Sparse Updates: On the Sparsity and Geometry of On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.13657v4) · [PDF](https://arxiv.org/pdf/2606.13657v4) · [Details](docs/paper-notes.md#dense-supervision-sparse-updates)

  Checkpoint differences from13distillation/SFT/RLVR pairs characterize visible coordinate sparsity and spectral geometry. Post-hoc-mask retraining and norm-preserving singular-subspace reconstruction test retained function.

- **[2026-06] [Geometry of OPD] On the Geometry of On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.07082v3) · [PDF](https://arxiv.org/pdf/2606.07082v3) · [Details](docs/paper-notes.md#geometry-of-opd)

  BF16-visible coordinate updates, singular-subspace rotation, spectral drift and stable rank diagnose early subspace locking in OPD. Projecting subsequent gradients onto an early rank16 subspace tests functional sufficiency.

- **[2026-05] [OPD+] OPD+: Rethinking the Advantage Design for On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.01039v1) · [PDF](https://arxiv.org/pdf/2606.01039v1) · [Details](docs/paper-notes.md#opd)

  OPD+ re-derives f-divergence gradients when student probabilities also enter the reward, and replaces naively detached divergence advantages with−f(u)+u*f'(u).

- **[2026-05] [TS-OPSD / Policy Reheater] Internalize the Temperature: On-Policy Self-Distillation as Policy Reheater for Reinforcement Learning** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.1727/) · [PDF](https://arxiv.org/pdf/2606.00755v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.1727/) · [Details](docs/paper-notes.md#ts-opsd--policy-reheater)

  Policy reheating internalizes a current model's high-temperature distribution with short self-distillation after RL entropy collapse, then resumes RL from the reheated checkpoint.

- **[2026-05] [TRB] Trust-Region Behavior Blending for On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.31159v1) · [PDF](https://arxiv.org/pdf/2605.31159v1) · [Details](docs/paper-notes.md#trb)

  Trust-region behavior blending finds a teacher-compatible geometric behavior distribution within a student-centered KL budget, then anneals that budget to zero to resume pure student sampling.

- **[2026-05] [DASD (direction-adaptive)] Tailoring Teaching to Aptitude: Direction-Adaptive Self-Distillation for LLM Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.22263v1) · [PDF](https://arxiv.org/pdf/2605.22263v1) · [Details](docs/paper-notes.md#dasd-direction-adaptive)

  Direction-adaptive self-distillation uses student uncertainty to choose attraction toward or repulsion from a privileged self-teacher, adding gated token credit to verifier-based GRPO advantages.

- **[2026-05] [Decoupling KL and Trajectories] Decoupling KL and Trajectories: A Unified Perspective for SFT, DAgger, Offline RL, and OPD in LLM Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.16826v1) · [PDF](https://arxiv.org/pdf/2605.16826v1) · [Details](docs/paper-notes.md#decoupling-kl-and-trajectories)

  The study separates trajectory-prefix provenance from local KL direction, comparing four distillation objectives and subsequent GRPO, and proposes forward-biased KL mixing and an entropy-gated length curriculum.

- **[2026-05] [TGPO] Teacher-Guided Policy Optimization for On-Policy Reasoning Distillation under Large Policy Divergence** · EMNLP 2026 Findings · published

  [Paper](https://arxiv.org/abs/2605.13230v3) · [PDF](https://arxiv.org/pdf/2605.13230v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.1172/) · [Details](docs/paper-notes.md#tgpo)

  Teacher-guided policy optimization adds a fading teacher-top 1 cross-entropy auxiliary at current student prefixes while retaining GRPO's verifier-reward direction under large policy divergence.

- **[2026-05] [Rock Tokens] Cornerstones or Stumbling Blocks? Deciphering the Rock Tokens in On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.09253v1) · [PDF](https://arxiv.org/pdf/2605.09253v1) · [Formal](https://neurips.cc/virtual/2026/poster/152055) · [Code](https://github.com/YuxuanJiang1/Rock-Token) · [Details](docs/paper-notes.md#rock-tokens)

  Studies persistently high-loss Rock Tokens in on-policy distillation by separating frequency-weighted loss, contextual consistency, inference-time token knockout and training-time local loss masking. The intervention masks loss terms rather than deleting vocabulary items or freezing model parameters.

- **[2026-05] [vOPD] KL for a KL: On-Policy Distillation with Control Variate Baseline** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.07865v2) · [PDF](https://arxiv.org/pdf/2605.07865v2) · [Formal](https://neurips.cc/virtual/2026/poster/149290) · [Code](https://github.com/holi-lab/vOPD) · [Details](docs/paper-notes.md#vopd)

  vOPD subtracts a detached, state-only negative-reverse-KL control variate from sampled teacher-log-probability reward. A top-K approximation changes only the baseline, rather than replacing the sampled-token loss.

- **[2026-05] [AOPD] Asymmetric On-Policy Distillation: Bridging Exploitation and Imitation at the Token Level** · Findings of EMNLP 2026 · published

  [Paper](https://arxiv.org/abs/2605.06387v4) · [PDF](https://arxiv.org/pdf/2605.06387v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.238/) · [Code](https://github.com/stargazer319/AOPD) · [Details](docs/paper-notes.md#aopd)

  AOPD routes tokens by the teacher–student probability gap. It retains policy-gradient reinforcement in the positive region and uses top-K forward-KL guidance elsewhere, avoiding uniform negative reinforcement.

- **[2026-05] [UniSD] UniSD: Towards a Unified Self-Distillation Framework for Large Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.06597v3) · [PDF](https://arxiv.org/pdf/2605.06597v3) · [Code](https://github.com/Ahren09/UniSD) · [Project](https://unifiedsd.github.io/) · [Details](docs/paper-notes.md#unisd)

  UniSD combines reliability-weighted forward KL with EMA teachers, positive/negative-context token contrasts and hidden-state MSE, using multiple self-contexts as reliability probes rather than independent target teachers.

- **[2026-05] [PBSD] Preference-Based Self-Distillation: Beyond KL Matching via Reward Regularization** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.05040v2) · [PDF](https://arxiv.org/pdf/2605.05040v2) · [Code](https://github.com/LucasXinYu/PBSD) · [Details](docs/paper-notes.md#pbsd)

  PBSD replaces tokenwise KL matching with a sequence-log-ratio logistic margin between newly sampled student negatives and privileged-context teacher positives.

- **[2026-04] [CaOPD] The Illusion of Certainty: Decoupling Capability and Calibration in On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.16830v1) · [PDF](https://arxiv.org/pdf/2604.16830v1) · [Code](https://github.com/SalesforceAIResearch/CaOPD) · [Details](docs/paper-notes.md#caopd)

  CaOPD separates capability transfer from confidence supervision by replacing response confidence and privileged-teacher confidence context with current-student success frequency over K verifiable samples.

- **[2026-04] [TIP] TIP: Token Importance in On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.14084v4) · [PDF](https://arxiv.org/pdf/2604.14084v4) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation) · [Details](docs/paper-notes.md#tip)

  TIP classifies tokens by student entropy and teacher–student disagreement, retaining overconfident mistakes that entropy-only selection can miss.

- **[2026-04] [StableOPD] Demystifying OPD: Length Inflation and Stabilization Strategies for Large Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.08527v1) · [PDF](https://arxiv.org/pdf/2604.08527v1) · [Details](docs/paper-notes.md#stableopd)

  Stable-OPD diagnoses abrupt repetition and truncation collapse and stabilizes training by mixing offline gold-solution SFT with a KL constraint to the initial student reference.

- **[2026-03] [Revisiting OPD] Revisiting On-Policy Distillation: Empirical Failure Modes and Simple Fixes** · COLM 2026 · published

  [Paper](https://arxiv.org/abs/2603.25562v2) · [PDF](https://arxiv.org/pdf/2603.25562v2) · [Formal](https://openreview.net/forum?id=uZbZb058bA) · [Code](https://github.com/hhh675597/revisiting_opd) · [Details](docs/paper-notes.md#revisiting-opd)

  Teacher and student distributions are separately normalized on the teacher's top-K support. Truncated reverse KL replaces the single sampled-token signal, with top-p sampling and optional special-token masking for stability.

- **[2026-03] [REOPOLD] Scaling Reasoning Efficiently via Relaxed On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2603.11137v2) · [PDF](https://arxiv.org/pdf/2603.11137v2) · [Formal](https://neurips.cc/virtual/2026/poster/150064) · [Details](docs/paper-notes.md#reopold)

  REOPOLD selects tokens by student entropy and clips the negative tail of teacher log-ratio credit at c_λ=log(λ)/(1−λ). It first masks extreme negative credit to preserve exploration, then switches to high-entropy refinement, changing sampled-token credit assignment.

- **[2026-03] [EOPD] Entropy-Aware On-Policy Distillation of Language Models** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2603.07079v3) · [PDF](https://arxiv.org/pdf/2603.07079v3) · [Formal](https://proceedings.mlr.press/v306/jin26e.html) · [Code](https://github.com/WLS04/EOPD) · [Details](docs/paper-notes.md#eopd)

  EOPD retains the sampled-token PPO-style reverse-KL advantage and adds forward KL on renormalized teacher-top-K probabilities when teacher entropy exceeds a threshold. This transfers uncertainty over multiple plausible continuations at student prefixes.

- **[2026-02] [𝒳-KD] 𝒳-KD: General Experiential Knowledge Distillation for Large Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2602.12674v1) · [PDF](https://arxiv.org/pdf/2602.12674v1) · [Details](docs/paper-notes.md#𝒳-kd)

  X-KD approximates a reward posterior with AVRIL and adds reward-prior KL plus a temporal-difference residual likelihood. Its generalized branch applies GKD to mixed student/offline trajectories, whereas sequence and black-box branches learn teacher sequences.

- **[2026-02] [G-OPD / ExOPD] Learning beyond Teacher: Generalized On-Policy Distillation with Reward Extrapolation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2602.12125v2) · [PDF](https://arxiv.org/pdf/2602.12125v2) · [Code](https://github.com/RUCBM/G-OPD) · [Details](docs/paper-notes.md#g-opd--exopd)

  ExOPD uses the teacher-to-reference log-probability ratio as a dense reward, separating reward weight from the KL constraint. Weights above one extrapolate beyond ordinary OPD.

- **[2026-01] [Veto] Stable On-Policy Distillation through Adaptive Target Reformulation** · Findings of ACL 2026 · published

  [Paper](https://arxiv.org/abs/2601.07155v3) · [PDF](https://arxiv.org/pdf/2601.07155v3) · [Formal](https://aclanthology.org/2026.findings-acl.2094/) · [Code](https://github.com/jjun-0824/Veto) · [Details](docs/paper-notes.md#veto)

  Veto reconstructs a geometric target proportional to teacher probability times student probability raised to β, then applies forward or reverse KL on student trajectories. Decaying β over training regulates early supervision and distribution sharpening.

- **[2025-03] [DistiLLM-2] DistiLLM-2: A Contrastive Approach Boosts the Distillation of LLMs** · ICML 2025 · published

  [Paper](https://arxiv.org/abs/2503.07067v2) · [PDF](https://arxiv.org/pdf/2503.07067v2) · [Formal](https://proceedings.mlr.press/v267/ko25a.html) · [Code](https://github.com/jongwooko/distillm-2) · [Details](docs/paper-notes.md#distillm-2)

  DistiLLM-2 combines skew forward and reverse KL contrastively on teacher- and student-generated responses, with paired-data curation and curriculum-dependent weighting.

- **[2023-06] [GKD] On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes** · ICLR 2024 · published

  [Paper](https://arxiv.org/abs/2306.13649v3) · [PDF](https://arxiv.org/pdf/2306.13649v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5be69a584901a26c521c2b51e40a4c20-Abstract-Conference.html) · [Details](docs/paper-notes.md#gkd)

  GKD treats the proportion λ of student-generated trajectories and the token-distribution divergence as independent design choices. This unifies supervised, mixed and on-policy distillation and permits integration with reinforcement learning.

- **[2023-06] [MiniLLM] MiniLLM: On-Policy Distillation of Large Language Models** · ICLR 2024 · published

  [Paper](https://arxiv.org/abs/2306.08543v6) · [PDF](https://arxiv.org/pdf/2306.08543v6) · [Formal](https://openreview.net/notes/edits/attachment?id=3WaZmFp0Sq&name=pdf) · [Code](https://github.com/microsoft/LMOps/tree/main/minillm) · [Details](docs/paper-notes.md#minillm)

  MiniLLM formulates white-box distillation with sequence-level reverse KL, separating the immediate full-vocabulary term from future returns. Its recipe combines teacher-mixed sampling, approximate importance weights and length normalization.

### Context internalization and continual learning

- **[2026-10] [OSPD] OSPD: On-Policy Self-Distillation for Persona-Consistent Dialogue** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.2105/) · [PDF](https://aclanthology.org/2026.emnlp-main.2105.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2105/) · [Code](https://github.com/airaer1998/OSPD) · [Details](docs/paper-notes.md#ospd)

  A short persona prompt inherits information from a full-profile teacher for extended dialogue.

- **[2026-06] [NCA / When Context Returns] When Context Returns: Toward Robust Internalization in On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.11627v2) · [PDF](https://arxiv.org/pdf/2606.11627v2) · [Details](docs/paper-notes.md#nca--when-context-returns)

  In addition to context-free OPD, a context-conditioned student branch matches the stop-gradient context-free student distribution. Context-free behavior anchors the model when internalized context is restored.

- **[2026-05] [RAFT] RAFT: Data Refinement and Adaptive Distillation for Domain Fine-Tuning with Alleviated Forgetting** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.00147v1) · [PDF](https://arxiv.org/pdf/2606.00147v1) · [Details](docs/paper-notes.md#raft)

  RAFT combines offline domain-answer refinement with adaptive online distillation to improve domain fine-tuning while mitigating forgetting.

- **[2026-05] [CCOPD] Same Evidence, Different Answers: Canonical-Context On-Policy Distillation for Multi-Turn Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.30251v2) · [PDF](https://arxiv.org/pdf/2605.30251v2) · [Details](docs/paper-notes.md#ccopd)

  Canonical-context OPD reduces multi-turn drift by matching final-answer student prefixes under retained sharded histories to a frozen same-base teacher conditioned on the complete canonical prompt.

- **[2026-05] [CaMOPD] Counteraction-Aware Multi-Teacher On-Policy Distillation for General Capability Recovery with Domain Preservation** · EMNLP 2026 Main · published

  [Paper](https://arxiv.org/abs/2605.27115v2) · [PDF](https://arxiv.org/pdf/2605.27115v2) · [Formal](https://aclanthology.org/2026.emnlp-main.2044/) · [Details](docs/paper-notes.md#camopd)

  Counteraction-aware multi-teacher OPD alternates general recovery and domain preservation 3:1, selects samples carrying 80% of branch-specific gap mass, and scales the general branch more strongly.

- **[2026-05] [MAIGO] MAIGO: Mitigating Lost-in-Conversation with History-Cleaned On-Policy Self-Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.962/) · [PDF](https://arxiv.org/pdf/2605.27186v2) · [Formal](https://aclanthology.org/2026.emnlp-main.962/) · [Code](https://github.com/Chihaya-Anon-chan/MAIGO) · [Details](docs/paper-notes.md#maigo)

  MAIGO distills cleaner same-model references on online multi-turn histories while retaining single-prompt capability through a separate full-view branch.

- **[2026-05] [OPCT] On-Policy Consistency Training Improves LLM Safety with Minimal Capability Degradation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.21834v1) · [PDF](https://arxiv.org/pdf/2605.21834v1) · [Formal](https://neurips.cc/virtual/2026/poster/148938) · [Details](docs/paper-notes.md#opct)

  On-policy consistency training transfers a frozen same-base teacher's contrast-input behavior into student responses to perturbed inputs, covering anti-sycophancy, anti-jailbreak invariance and safety-fact internalization.

- **[2026-05] [SelfCI] It Takes Two: Complementary Self-Distillation for Contextual Integrity in LLMs** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.20258v2) · [PDF](https://arxiv.org/pdf/2605.20258v2) · [Formal](https://neurips.cc/virtual/2026/poster/149725) · [Code](https://github.com/sw-programmer/SelfCI) · [Details](docs/paper-notes.md#selfci)

  SelfCI combines two explanation-conditioned self-teachers to balance required disclosure against suppression of inappropriate attributes on the student's own responses.

- **[2026-05] [LongBlocks / Teacher-Anchored RL] A Recipe for Long-Context Reasoning in Large Language Models via On-Policy Optimization and Distillation** · EMNLP 2026 Findings · published

  [Paper](https://arxiv.org/abs/2605.12227) · [PDF](https://aclanthology.org/2026.findings-emnlp.2097.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2097/) · [Details](docs/paper-notes.md#longblocks--teacher-anchored-rl)

  After long-context SFT warm-up,jointly optimize GRPO outcome rewards and token-level reverse KL to a stronger teacher on student rollouts. LongBlocks supplies multilingual long-document QA with a short/long token mixture.

- **[2026-05] [COPSD] Crosslingual On-Policy Self-Distillation for Multilingual Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.09548v1) · [PDF](https://arxiv.org/pdf/2605.09548v1) · [Code](https://github.com/cisnlp/COPSD) · [Data](https://huggingface.co/datasets/yihongLiu/COPSD-AfriMGSM-TrainDataset) · [Details](docs/paper-notes.md#copsd)

  COPSD supplies English questions/reference solutions only to a same-model teacher and transfers English-accessible reasoning onto low-resource-language student trajectories, with target-language thinking prefixes in training and inference.

- **[2026-05] [OPHSD] Training with Harnesses: On-Policy Harness Self-Distillation for Complex Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.08741v1) · [PDF](https://arxiv.org/pdf/2605.08741v1) · [Formal](https://neurips.cc/virtual/2026/poster/149380) · [Code](https://github.com/zzy1127/OPHSD-On-Policy-Harness-Self-Distillation) · [Details](docs/paper-notes.md#ophsd)

  OPHSD runs current-student draft–verify or plan–solve harnesses to construct dynamic privileged context, then uses a frozen initial self-teacher to supervise independently sampled student responses and removes the harness at deployment.

- **[2026-05] [MSD] Multilingual Safety Alignment via Self-Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.02971v3) · [PDF](https://arxiv.org/pdf/2605.02971v3) · [Formal](https://neurips.cc/virtual/2026/poster/151163) · [Code](https://github.com/weiliang822/MSD) · [Details](docs/paper-notes.md#msd)

  Multilingual Self-Distillation transfers English-conditioned safety behavior from a frozen same-base teacher onto target-language student trajectories with RKL and teacher-confidence×student-disagreement weights.

- **[2026-02] [GATES] GATES: Self-Distillation under Privileged Context with Consensus Gating** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2602.20574v1) · [PDF](https://arxiv.org/pdf/2602.20574v1) · [Project](https://alexstein.app/publications/) · [Details](docs/paper-notes.md#gates)

  GATES uses agreement among multiple document-conditioned teacher responses to gate updates. Qualified teacher-trajectory NLL is the main term, supplemented by clipped log-ratio advantages on student trajectories, transferring document-assisted capabilities into a question-only model.

- **[2026-02] [OPCD] On-Policy Context Distillation for Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2602.12275v2) · [PDF](https://arxiv.org/pdf/2602.12275v2) · [Code](https://github.com/microsoft/LMOps/tree/main/opcd) · [Details](docs/paper-notes.md#opcd)

  OPCD internalizes experience or system prompts by distilling a context-conditioned frozen teacher on student rollouts generated without that context. The practical reverse-KL approximation uses the student's top-K tokens.

- **[2026-01] [SDFT] Self-Distillation Enables Continual Learning** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2601.19897v2) · [PDF](https://arxiv.org/pdf/2601.19897v2) · [Formal](https://proceedings.mlr.press/v306/shenfeld26a.html) · [Code](https://github.com/idanshen/Self-Distillation) · [Details](docs/paper-notes.md#sdft)

  A demonstration-conditioned teacher supervises student rollouts generated without demonstrations. The experimental recipe uses an EMA teacher and forward KL, which must be distinguished from the theoretical reverse-KL formulation.

### Environment feedback and credit assignment

- **[2026-11] [ViCARD] ViCARD: Visual Credit Assignment with Reward-Gated Distillation for Multimodal Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.33437v1) · [PDF](https://arxiv.org/pdf/2611.33437v1) · [Details](docs/paper-notes.md#vicard)

  ViCARD redistributes GRPO token credit using crop/full-image log-probability differences from one EMA teacher in mixed-reward groups. For all-failure groups, a separately sampled teacher answer gates JSD distillation on failed student prefixes only when that answer verifies as correct.

- **[2026-10] [OISD] OISD: On-Policy Internal Self-Distillation of Language Models** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.1323/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1323.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1323/) · [Details](docs/paper-notes.md#oisd)

  OISD adds internal self-distillation to reasoning RL: the final layer remains the sole acting policy and provides detached logit and attention targets for an intermediate layer on the same on-policy trajectories. It requires no external privileged solution context for these auxiliary targets.

- **[2026-06] [OPID] OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.26790v1) · [PDF](https://arxiv.org/pdf/2606.26790v1) · [Code](https://github.com/jinyangwu/OPID) · [Details](docs/paper-notes.md#opid)

  OPID extracts episode- and critical-step skills from completed trajectories, preferentially using step skills to rescore the same old responses. Skill-conditioned probability differences augment outcome-RL advantages; a separate auxiliary OPD loss is optional and disabled in the main path.

- **[2026-06] [HINT (compressed hindsight)] Multi-Turn Agent Self-Distillation with Compressed Hindsight** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.11559v2) · [PDF](https://arxiv.org/pdf/2606.11559v2) · [Details](docs/paper-notes.md#hint-compressed-hindsight)

  A reflector reads completed trajectories and outcomes, compressing them into turnwise diagnoses. The teacher sees that turn’s history, observation, outcome and short diagnosis without raw future actions, then JSD supervises the original student action tokens.

- **[2026-06] [RLCSD] RLCSD: Reinforcement Learning with Contrastive On-Policy Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.11709v2) · [PDF](https://arxiv.org/pdf/2606.11709v2) · [Code](https://github.com/THU-BPM/RLCSD) · [Details](docs/paper-notes.md#rlcsd)

  Correct-reference and multiple wrong-reference teachers share a template. Their token-probability contrast reduces shared style shifts; the residual modulates verifier-based GRPO advantages, then sign clipping precedes averaging modulated and unmodulated branches.

- **[2026-06] [SDPG] Self-Distilled Policy Gradient** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.04036v1) · [PDF](https://arxiv.org/pdf/2606.04036v1) · [Code](https://github.com/lauyikfung/SDPG) · [Details](docs/paper-notes.md#sdpg)

  Self-distilled policy gradient preserves verifier-GRPO correctness anchoring while adding privileged full-vocabulary reverse KL only on positive-advantage trajectories and scheduled local reference regularization.

- **[2026-05] [CAST] CAST: Non-Privileged Clipped Asymmetric Self-Teaching with Advantage Flipping for GRPO** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.00172v1) · [PDF](https://arxiv.org/pdf/2606.00172v1) · [Details](docs/paper-notes.md#cast)

  CAST retains verifier-GRPO while using a lagged, non-privileged self-teacher to shape token advantages with correctness-dependent asymmetric clipping and possible local sign flips.

- **[2026-05] [OPCD (critique)] Weak Critics Make Strong Learners: On-Policy Critique Distillation for Scalable Oversight** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.00424v2) · [PDF](https://arxiv.org/pdf/2606.00424v2) · [Code](https://github.com/jiakanglee/OPCD-Weak_critiques_strong) · [Details](docs/paper-notes.md#opcd-critique)

  Weak-critic oversight uses a weaker model to critique strong-student responses, then internalizes useful critique-conditioned behavior through on-policy self-distillation.

- **[2026-05] [GAPD] GAPD: Gold-Action Policy Distillation for Agentic Reinforcement Learning in Knowledge Base Question Answering** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.29584v2) · [PDF](https://arxiv.org/pdf/2605.29584v2) · [Details](docs/paper-notes.md#gapd)

  Gold-action policy distillation aligns student KB states to gold logical-form execution states and converts the next gold action into teacher-side token guidance for agentic GRPO.

- **[2026-05] [ROSD] Beyond Imitation: Reflective On-Policy Self-Distillation for LLM Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.28014v2) · [PDF](https://arxiv.org/pdf/2605.28014v2) · [Code](https://github.com/ZiqiZhao1/ROSD) · [Details](docs/paper-notes.md#rosd)

  Reflective OPSD extracts a corrective idea and quoted first-error sentence to target self-distillation from the first error onward, leaving the valid prefix without direct auxiliary loss.

- **[2026-05] [SGSD] Skill-Conditioned Gated Self-Distillation for LLM Reasoning** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.1268/) · [Code](https://github.com/walawalagoose/SGSD) · [Details](docs/paper-notes.md#sgsd)

  Skill-conditioned gated self-distillation builds multiple privileged teachers from skill–mistake pairs, and uses verifier outcomes to validate support direction and saturate extreme token gaps.

- **[2026-05] [SERL] What and When to Distill: Selective Hindsight Distillation for Multi-Turn Agents** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.19447v1) · [PDF](https://arxiv.org/pdf/2605.19447v1) · [Code](https://github.com/OliverLeeXZ/SERL) · [Details](docs/paper-notes.md#serl)

  Selective hindsight distillation separates feedback source from step/anchor placement and uses reward-signed teacher/student probability ratios to reweight executable agent actions.

- **[2026-05] [HINT-SD] HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.153/) · [PDF](https://arxiv.org/pdf/2605.17873v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.153/) · [Code](https://github.com/wgcyeo/HINT-SD) · [Details](docs/paper-notes.md#hint-sd)

  HINT-SD targets hindsight self-distillation to at most three failure-relevant action turns in long-horizon agents, rather than supervising every action or turn.

- **[2026-05] [SD-Search] SD-Search: On-Policy Hindsight Self-Distillation for Search-Augmented Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.18299v1) · [PDF](https://arxiv.org/pdf/2605.18299v1) · [Formal](https://neurips.cc/virtual/2026/poster/155518) · [Details](docs/paper-notes.md#sd-search)

  SD-Search adds query-token self-distillation to GRPO by conditioning a shared-weight teacher on the group's search-query skeletons and success/failure labels.

- **[2026-05] [SSOPD] Self-Supervised On-Policy Distillation for Reasoning Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.17497v1) · [PDF](https://arxiv.org/pdf/2605.17497v1) · [Details](docs/paper-notes.md#ssopd)

  SSOPD reuses GRPO's shortest correct answer as a teacher witness and concentrates forward-KL supervision on the longest incorrect answer near the model's current success boundary.

- **[2026-05] [SDAR] Self-Distilled Agentic Reinforcement Learning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.15155v1) · [PDF](https://arxiv.org/pdf/2605.15155v1) · [Code](https://github.com/ZJU-REAL/SDAR) · [Details](docs/paper-notes.md#sdar)

  Self-distilled agentic RL supplements GRPO with a bounded, skill-conditioned teacher gate that weights likelihood learning on current student tokens; the student does not need skills at inference.

- **[2026-05] [RWOPD / NL-to-SVA] Reward-Weighted On-Policy Distillation with an Open Property-Equivalence Verifier for NL-to-SVA Generation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.13501v2) · [PDF](https://arxiv.org/pdf/2605.13501v2) · [Formal](https://neurips.cc/virtual/2026/poster/149770) · [Code](https://github.com/zanehpn/LLM4SVA) · [Details](docs/paper-notes.md#rwopd--nl-to-sva)

  Reward-weighted OPD transfers natural-language-to-SVA generation through an open, bounded property-equivalence checker that can abstain and distinguishes equivalence from directional implication.

- **[2026-05] [CREDIT] From Generic Correlation to Input-Specific Credit in On-Policy Self Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.11613v1) · [PDF](https://arxiv.org/pdf/2605.11613v1) · [Details](docs/paper-notes.md#credit)

  CREDIT holds feedback and student prefixes fixed while replacing the input with an unrelated batch question, subtracting input-generic teacher log probabilities from dense self-distillation rewards.

- **[2026-05] [RESD] Learning with Rare Success but Rich Feedback via Reflection-Enhanced Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.12741v1) · [PDF](https://arxiv.org/pdf/2605.12741v1) · [Code](https://github.com/horizon-llm/RESD) · [Details](docs/paper-notes.md#resd)

  Reflection-enhanced self-distillation learns when successes are rare by combining one student attempt per problem with retrospective error reflection, a persistent cross-problem playbook and optional successful-solution memory.

- **[2026-05] [STEPS] STEPS: Selective On-Policy Self-Distillation for Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.10194v2) · [PDF](https://arxiv.org/pdf/2605.10194v2) · [Details](docs/paper-notes.md#steps)

  STEPS uses discrete semantic annotations to locate key spans in correct responses or error spans in incorrect responses, selectively applies FKL/RKL, and removes teacher guidance within40 steps as full GRPO is restored.

- **[2026-05] [RLRT] Rebellious Student: Reversing Teacher Signals for Reasoning Exploration with Self-Distilled RLVR** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.10781v1) · [PDF](https://arxiv.org/pdf/2605.10781v1) · [Formal](https://neurips.cc/virtual/2026/poster/150786) · [Code](https://github.com/beanie00/self-distillation-analysis) · [Details](docs/paper-notes.md#rlrt)

  Use teacher–student information asymmetry in reverse to reinforce successful student choices rather than imitate the privileged teacher.

- **[2026-04] [Skill-SD] Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1) · [Formal](https://neurips.cc/virtual/2026/poster/151567) · [Details](docs/paper-notes.md#skill-sd)

  Skill-SD extracts success, error and workflow skills from completed trajectories, supplies one task-selected skill only to a self-teacher, and combines student-rollout GRPO with distillation.

- **[2026-04] [SCOPE] SCOPE: Signal-Calibrated On-Policy Distillation Enhancement with Dual-Path Adaptive Weighting** · EMNLP 2026 · published

  [Paper](https://arxiv.org/abs/2604.10688v2) · [PDF](https://arxiv.org/pdf/2604.10688v2) · [Formal](https://aclanthology.org/2026.emnlp-main.1131/) · [Code](https://github.com/machine981/SCOPE) · [Data](https://huggingface.co/datasets/Machine981/SCOPE) · [Model](https://huggingface.co/Machine981/SCOPE-Qwen3-1.7B) · [Details](docs/paper-notes.md#scope)

  SCOPE routes on-policy student responses by correctness: high-student-perplexity successful trajectories receive weighted MLE, while low-teacher-perplexity failures receive weighted RKL.

- **[2026-04] [RLSD] Self-Distilled RLVR** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2604.03128v2) · [PDF](https://arxiv.org/pdf/2604.03128v2) · [Formal](https://neurips.cc/virtual/2026/poster/152431) · [Code](https://github.com/iie-ycx/RLSD) · [Details](docs/paper-notes.md#rlsd)

  RLSD lets environment reward determine the advantage sign, while positive, detached and clipped privileged-self-teacher probability-ratio weights redistribute credit. It avoids directly matching a privileged distribution that can leak answer information.

- **[2026-04] [SRPO] Unifying Group-Relative and Self-Distillation Policy Optimization via Sample Routing** · COLM 2026 (pre-proceedings) · accepted / pre-proceedings

  [Paper](https://arxiv.org/abs/2604.02288v1) · [PDF](https://arxiv.org/pdf/2604.02288v1) · [Formal](https://proceedings.colm.cc/paper_files/paper/2026/hash/9cdb4f8c4dfa13284d2d5a6e7853e5a2-Abstract-Conference.html) · [Details](docs/paper-notes.md#srpo)

  SRPO routes only failed responses with informative teacher context to SDPO and routes all remaining responses to GRPO, combining outcome-relative and self-distillation supervision.

- **[2026-03] [OpenClaw-RL] OpenClaw-RL: Train Any Agent Simply by Talking** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2603.10165v2) · [PDF](https://arxiv.org/pdf/2603.10165v2) · [Code](https://github.com/Gen-Verse/OpenClaw-RL) · [Details](docs/paper-notes.md#openclaw-rl)

  OpenClaw-RL extracts scalar PRM evaluations and retrospective corrective hints from next states and combines GRPO with hint-conditioned teacher distillation on student trajectories.

- **[2026-02] [π-Distill / PI-OPSD] Privileged Information Distillation for Language Models** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2602.04942v3) · [PDF](https://arxiv.org/pdf/2602.04942v3) · [Formal](https://proceedings.mlr.press/v306/penaloza26a.html) · [Details](docs/paper-notes.md#π-distill--pi-opsd)

  A shared-parameter privileged-information teacher and unprivileged student play two roles. π-Distill combines rewards and dual-role KL on teacher trajectories, whereas the PI-OPSD comparator combines environment rewards and reverse KL to the PI teacher on student trajectories; their sampling sources differ.

- **[2026-02] [RLTF-SD / FM] Expanding the Capabilities of Reinforcement Learning via Text Feedback** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2602.02482v2) · [PDF](https://arxiv.org/pdf/2602.02482v2) · [Formal](https://proceedings.mlr.press/v306/song26c.html) · [Code](https://github.com/lili-chen/rltf) · [Project](https://rl-textfeedback.github.io/) · [Details](docs/paper-notes.md#rltf-sd--fm)

  RLTF-SD trains the no-feedback first-turn policy using feedback-conditioned second-turn responses, a first-turn reward baseline and low-variance advantage-weighted regression; RLTF-FM separately predicts critique text.

- **[2026-01] [SDPO] Reinforcement Learning via Self-Distillation** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2601.20802v2) · [PDF](https://arxiv.org/pdf/2601.20802v2) · [Formal](https://proceedings.mlr.press/v306/hubotter26a.html) · [Code](https://github.com/lasgroup/SDPO) · [Details](docs/paper-notes.md#sdpo)

  SDPO constructs a stop-gradient self-teacher conditioned on hindsight feedback or another successful response in the same rollout group. It distills that feedback-informed distribution on the student's own trajectories.

### Privileged information and reasoning self-distillation

- **[2026-07] [Purified OPSD] Purified OPSD: On-Policy Self-Distillation Without Losing How to Think** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2607.02234v1) · [PDF](https://arxiv.org/pdf/2607.02234v1) · [Details](docs/paper-notes.md#purified-opsd)

  Purified OPSD subtracts a reference-only probe's log-probabilities from those of a question-and-reference-conditioned teacher. The residual is anchored to a clean base distribution, centered and tanh-clipped to form a PMI target for JSD distillation.

- **[2026-06] [OPCoD / Be My Tutor] Be My Tutor: On-Policy Co-Distillation for Mutual LLM Improvement via Peer Feedback** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.14368v1) · [PDF](https://arxiv.org/pdf/2606.14368v1) · [Details](docs/paper-notes.md#opcod--be-my-tutor)

  Two domain-SFT students alternate as frozen peer tutors. A self-teacher conditions on its own earliest successful response and peer comments for JSD. Relative domain epistemic gaps gate comments, and question-word anchors filter them.

- **[2026-06] [RGSD] Rubric-Guided Self-Distillation: Post-Training Without Rubric Verifiers** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.12507v1) · [PDF](https://arxiv.org/pdf/2606.12507v1) · [Details](docs/paper-notes.md#rgsd)

  A frozen base teacher reads original scoring rubrics and supplies clipped-JSD targets on rubric-free student responses. Training omits a per-rollout scoring judge; thinking models receive supervision only on final answers.

- **[2026-06] [AR-OPD] Beyond Absolute Imitation: Anchored Residual Guidance for Privileged On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.10385v1) · [PDF](https://arxiv.org/pdf/2606.10385v1) · [Code](https://github.com/vanhowe/AR-OPD) · [Project](https://vanhowe.github.io/AR-OPD/) · [Details](docs/paper-notes.md#ar-opd)

  A privileged half-solution anchors a local teacher. The full-minus-partial log-probability residual is bounded, scaled by lambda and normalized to form forward-KL targets on online student prefixes.

- **[2026-06] [SafeSteer (localized OPD)] SafeSteer: Localized On-Policy Distillation for Efficient Safety Alignment** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.555/) · [PDF](https://arxiv.org/pdf/2606.02530v2) · [Formal](https://aclanthology.org/2026.emnlp-main.555/) · [Code](https://github.com/Anjingkun/SafeSteer) · [Details](docs/paper-notes.md#safesteer-localized-opd)

  SafeSteer constructs a frozen activation-steered safety teacher and localizes on-policy matching to 50 safety-associated token types selected using benign prompts.

- **[2026-05] [AVSD] AVSD: Adaptive-View Self-Distillation by Balancing Consensus and Teacher-Specific Privileged Signals** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.20643v2) · [PDF](https://arxiv.org/pdf/2605.20643v2) · [Formal](https://neurips.cc/virtual/2026/poster/150780) · [Code](https://github.com/duykhuongnguyen/AVSD) · [Details](docs/paper-notes.md#avsd)

  Adaptive-view self-distillation balances geometric multi-view consensus against complementary arithmetic-marginal signals through a direction/agreement gate on student trajectories.

- **[2026-05] [AntiSD] Anti-Self-Distillation for Reasoning RL via Pointwise Mutual Information** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.11609v1) · [PDF](https://arxiv.org/pdf/2605.11609v1) · [Formal](https://neurips.cc/virtual/2026/poster/149938) · [Code](https://github.com/FloyedShen/AntiSD) · [Details](docs/paper-notes.md#antisd)

  AntiSD interprets the privileged-context probability ratio as conditional pointwise mutual information and reverses the self-distillation direction. A softplus-derived JSD advantage and an entropy-triggered gate supplement GRPO.

- **[2026-05] [OGLS-SD] OGLS-SD: On-Policy Self-Distillation with Outcome-Guided Logit Steering for LLM Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.12400v2) · [PDF](https://arxiv.org/pdf/2605.12400v2) · [Details](docs/paper-notes.md#ogls-sd)

  Outcome-guided logit steering combines teachers conditioned on successful and failed references to correct failed student trajectories, with a short correct-solution tail loss limiting length drift.

- **[2026-05] [Hindsight Compacts] Hindsight Compacts but Does Not Repair: Rethinking On-Policy Self-Distillation in Reasoning Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.06188v2) · [PDF](https://arxiv.org/pdf/2605.06188v2) · [Code](https://github.com/jaeh8nkim/hindsight) · [Details](docs/paper-notes.md#hindsight-compacts)

  The study freezes the initial self-teacher and compares distillation on correct, incorrect and all student trajectories using ground-truth-conditioned reflection, with same-prompt lockstep controls for difficulty.

- **[2026-04] [π-Play] π-Play: Multi-Agent Self-Play via Privileged Self-Distillation without External Data** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.14054v2) · [PDF](https://arxiv.org/pdf/2604.14054v2) · [Project](https://github.com/zhyaoch/pi-play) · [Details](docs/paper-notes.md#π-play)

  π-Play alternates an examiner, teacher and student: the examiner supplies generated QA and construction paths privileged to the teacher, while student search trajectories receive GRPO plus reverse-KL guidance.

- **[2026-04] [SD-Zero] Self-Distillation Zero: Self-Revision Turns Binary Rewards into Dense Supervision** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.12002v2) · [PDF](https://arxiv.org/pdf/2604.12002v2) · [Code](https://github.com/princeton-pli/Self-Distillation-Zero) · [Details](docs/paper-notes.md#sd-zero)

  SD-Zero first trains a reviser on correctness-conditioned revision/restatement trajectories, then freezes it to provide dense supervision on the student's own responses with binary feedback and full-response context.

- **[2026-01] [OPSD] Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2601.18734v4) · [PDF](https://arxiv.org/pdf/2601.18734v4) · [Formal](https://proceedings.mlr.press/v306/zhao26be.html) · [Code](https://github.com/siyan-zhao/OPSD) · [Details](docs/paper-notes.md#opsd)

  OPSD uses the same model as student and reference-answer-conditioned teacher, matching full-vocabulary distributions on student trajectories. The main recipe freezes the initial teacher, uses forward KL and clips divergence contributions pointwise.

### Black-box teachers and adversarial distillation

- **[2026-05] [OmniOPD] OmniOPD: Logit-Free On-Policy Distillation via Speculative Verification** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.01476v2) · [PDF](https://arxiv.org/pdf/2606.01476v2) · [Details](docs/paper-notes.md#omniopd)

  OmniOPD selects multi-token chunks at high-entropy positions and estimates a smoothed supervision proxy from teacher Monte Carlo text continuations and similarity. A base-model KL anchor constrains unaudited positions.

- **[2025-11] [GAD] Black-Box On-Policy Distillation of Large Language Models** · arXiv 2025 · preprint

  [Paper](https://arxiv.org/abs/2511.10643v3) · [PDF](https://arxiv.org/pdf/2511.10643v3) · [Code](https://github.com/microsoft/LMOps/tree/main/gad) · [Details](docs/paper-notes.md#gad)

  GAD distills a black-box teacher that supplies text only. It jointly trains a student generator and sequence-level discriminator through a Bradley–Terry discriminator loss and GRPO generator updates.

- **[2025-10] [FA-OPD] Adversarial Dual On-Policy Distillation from Expressive Teacher** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2605.27095v2) · [PDF](https://arxiv.org/pdf/2605.27095v2) · [Formal](https://proceedings.mlr.press/v306/wan26n.html) · [Code](https://github.com/vanzll/FA-OPD) · [Details](docs/paper-notes.md#fa-opd)

  Distill flow-matching actions and discriminator rewards at student-visited states.

### Reasoning efficiency and compression

- **[2026-11] [Rethinking Reasoning Effort] Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning?** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32131v1) · [PDF](https://arxiv.org/pdf/2611.32131v1) · [Details](docs/paper-notes.md#rethinking-reasoning-effort)

  The study separates reasoning compression, effort-tier controllability and agent-format generalization, using multi-teacher OPD to build a capability reference before learning controlled effort with high-tier KL anchoring and length rewards.

- **[2026-11] [Muted Distillation] Muted Distillation: Sealing Reasoning from Teacher Unlocks Token-Efficient Agents** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.28445v1) · [PDF](https://arxiv.org/pdf/2611.28445v1) · [Details](docs/paper-notes.md#muted-distillation)

  Muted Distillation hides all student thought blocks from teacher context and directly distills only visible-answer/tool-call tails while retaining full student thinking.

- **[2026-06] [KAT] Escaping the KL Agreement Trap in On-Policy Distillation** · EMNLP 2026 Main · published

  [Paper](https://arxiv.org/abs/2606.09471v1) · [PDF](https://arxiv.org/pdf/2606.09471v1) · [Formal](https://aclanthology.org/2026.emnlp-main.1817/) · [Details](docs/paper-notes.md#kat)

  Recent-rollout quantiles of minimum-window KL calibrate an adaptive threshold. Incremental teacher scoring detects persistent low-KL spans, stops generation and masks weak suffix supervision.

- **[2026-05] [POPD / TOPD] Are Full Rollouts Necessary for On-Policy Distillation?** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.31490v2) · [PDF](https://arxiv.org/pdf/2605.31490v2) · [Details](docs/paper-notes.md#popd--topd)

  Progressive or fixed-truncated OPD shortens training rollouts to avoid unreliable long prefixes and future-return noise, while preserving full-length inference.

- **[2026-05] [ESR] Less is More: Early Stopping Rollout for On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.27028v1) · [PDF](https://arxiv.org/pdf/2605.27028v1) · [Details](docs/paper-notes.md#esr)

  Early-stopping rollout truncates both online student generation and distillation to an initial token prefix, reducing reliance on teacher correction at long off-teacher prefixes.

- **[2026-05] [EffOPD] Learning to Foresee: Unveiling the Unlocking Efficiency of On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.11739v3) · [PDF](https://arxiv.org/pdf/2605.11739v3) · [Formal](https://neurips.cc/virtual/2026/poster/154435) · [Code](https://github.com/caiyuchen-ustc/EffOPD) · [Details](docs/paper-notes.md#effopd)

  Directional extrapolation estimates parameter-displacement directions at exponential training steps1, 2, 4 and accepts successive2k-scaled displacements on50 training-pool validation questions, reverting on failure.

- **[2026-03] [CRISP] CRISP: Compressed Reasoning via Iterative Self-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2603.05433v7) · [PDF](https://arxiv.org/pdf/2603.05433v7) · [Code](https://github.com/HJSang/CRISP_Reasoning_Compression) · [Details](docs/paper-notes.md#crisp)

  CRISP applies reverse-KL self-distillation from a conciseness-prompted teacher to student rollouts without answer labels. The teacher is copied from the student every 50 steps in the paper's main recipe.

- **[2026-02] [Prefix OPD] Fast and Effective On-policy Distillation from Reasoning Prefixes** · Findings of ACL 2026 · published

  [Paper](https://arxiv.org/abs/2602.15260v1) · [PDF](https://arxiv.org/pdf/2602.15260v1) · [Formal](https://aclanthology.org/2026.findings-acl.1276/) · [Details](docs/paper-notes.md#prefix-opd)

  Prefix distillation early-stops student training rollouts and learns only from their prefixes, with sampled-token log-ratio teacher signals. A schedule can start at one token and add 256 after each update, while deployment restores a 16,384-token limit.

- **[2026-02] [MTP Self-Distillation] Multi-Token Prediction via Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2602.06019v2) · [PDF](https://arxiv.org/pdf/2602.06019v2) · [Code](https://github.com/jwkirchenbauer/mtp-lm) · [Details](docs/paper-notes.md#mtp-self-distillation)

  The method inserts masks after fixed data prefixes, predicts k student tokens in one pass, and lets a frozen next-token teacher rescore the local student block. Hard teacher targets train multi-token prediction without additional prediction heads.

### Surveys and research maps

- **[2026-04] [OPD Survey] A Survey of On-Policy Distillation for Large Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.00626v5) · [PDF](https://arxiv.org/pdf/2604.00626v5) · [Project](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) · [Details](docs/paper-notes.md#opd-survey)

  The survey organizes OPD around student states, teacher information and policy updates, covering self-distillation, multiple teachers, RL integration, agents, efficiency and student learnability.

### Teacher compatibility and learnability

- **[2026-11] [Recurrent Computation KD] Bridging Teacher-Student Capability Gaps with Recurrent Computation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.28603v1) · [PDF](https://arxiv.org/pdf/2611.28603v1) · [Details](docs/paper-notes.md#recurrent-computation-kd)

  Recurrent computation feeds cross-token hidden states into the student and combines architecture conversion with offline teacher-forced KD and online student-trajectory RKL to study learning from stronger teachers.

- **[2026-11] [Learning Dynamics / KL Routing] When Students Fail to Learn from Teachers: Learning Dynamics of On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.27125v1) · [PDF](https://arxiv.org/pdf/2611.27125v1) · [Code](https://github.com/zhangxinnan123/learning-dynamic-opd) · [Details](docs/paper-notes.md#learning-dynamics--kl-routing)

  The study links single-state softmax dynamics and cross-position gradient coupling, then routes local top-K FKL using student coverage of teacher top-p mass and underestimated teacher probability mass.

- **[2026-07] [Rethinking OPSD] Rethinking On-Policy Self-Distillation for Thinking Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2607.05184v2) · [PDF](https://arxiv.org/pdf/2607.05184v2) · [Formal](https://neurips.cc/virtual/2026/poster/152392) · [Code](https://github.com/princeton-pli/rethinking-opsd-for-thinking-models) · [Details](docs/paper-notes.md#rethinking-opsd)

  Report a negative result: privileged-context self-distillation can degrade long-budget thinking-model reasoning even when ordinary OPD helps.

- **[2026-06] [FiRe-OPD] Filter, Then Reweight: Rethinking Optimization Granularity in On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.02684v2) · [PDF](https://arxiv.org/pdf/2606.02684v2) · [Code](https://github.com/YuYingLi0/FiRe-OPD) · [Details](docs/paper-notes.md#fire-opd)

  FiRe-OPD filters the least teacher-compatible 20% of trajectories, then softly reweights local teacher/student log gaps using teacher confidence and student uncertainty, with optional math/code teacher routing.

- **[2026-05] [TA-OPD] Not All Disagreement Is Learnable: Token Teachability in On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.26844v1) · [PDF](https://arxiv.org/pdf/2605.26844v1) · [Code](https://github.com/wyy-code/TA-OPD) · [Details](docs/paper-notes.md#ta-opd)

  Teachability-aware OPD combines disagreement with teacher coverage of the student's local support to select absorbable token supervision, and uses a fixed-prefix bank to separate learning from rollout drift.

- **[2026-05] [PW-OPSD] When Are Teacher Tokens Reliable? Position-Weighted On-Policy Self-Distillation for Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.21606v1) · [PDF](https://arxiv.org/pdf/2605.21606v1) · [Formal](https://neurips.cc/virtual/2026/poster/148618) · [Code](https://github.com/SaFo-Lab/PW-OPSD) · [Details](docs/paper-notes.md#pw-opsd)

  Position-weighted OPSD adds an increasing relative-position reliability prior to forward-KL token losses and separately evaluates its interaction with per-response reduction.

- **[2026-05] [Prefix Teach, Suffix Fade] Prefix Teach, Suffix Fade: Local Teachability Collapse in Strong-to-Weak On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.13643v2) · [PDF](https://arxiv.org/pdf/2605.13643v2) · [Details](docs/paper-notes.md#prefix-teach-suffix-fade)

  A trajectory-specific release rule stops teacher supervision after local teachability collapses, using teacher top 1–top 2 margins on the student's candidate support.

- **[2026-05] [Many Faces of OPD] The Many Faces of On-Policy Distillation: Pitfalls, Mechanisms, and Fixes** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.11182v2) · [PDF](https://arxiv.org/pdf/2605.11182v2) · [Formal](https://neurips.cc/virtual/2026/poster/153073) · [Details](docs/paper-notes.md#many-faces-of-opd)

  The study separately diagnoses teacher-state mismatch on student prefixes, gradient bias from unnormalized top-K objectives and marginalization of privileged information. It compares stop-gradient choices, renormalization and RLVR teachers.

- **[2026-05] [ErrOPD] ErrOPD: When Does On-Policy Distillation Transfer Teacher Errors?** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.08737v2) · [PDF](https://arxiv.org/pdf/2605.08737v2) · [Code](https://github.com/LiXin97/ErrOPD) · [Project](https://lixin.ai/ErrOPD/) · [Details](docs/paper-notes.md#erropd)

  ErrOPD uses controlled teacher early-stop, repeated-ID and SQL errors to isolate divergence direction, gradient magnitude and initial student error rates in teacher-error transmission.

- **[2026-05] [Prune-OPD] Prune-OPD: Efficient and Reliable On-Policy Distillation for Long-Horizon Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.07804v3) · [PDF](https://arxiv.org/pdf/2605.07804v3) · [Code](https://github.com/yangzhch6/Prune-OPD) · [Details](docs/paper-notes.md#prune-opd)

  Prune-OPD marks prefix mismatch by teacher–student top16 overlap, decays token rewards with cumulative bad events and adjusts the next student-rollout limit using reliable-length hit rates.

- **[2026-04] [Temporal SD / NPD] Learning from the Near Future: Temporal Self-Distillation for RLVR** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.20733v2) · [PDF](https://arxiv.org/pdf/2604.20733v2) · [Details](docs/paper-notes.md#temporal-sd--npd)

  Temporal self-distillation uses future checkpoints from the same training run to guide a rolled-back learner: NPO inserts verified future trajectories into GRPO groups, whereas NPD distills future-teacher token distributions on current-student responses.

- **[2026-04] [Rethinking OPD] Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.13016v2) · [PDF](https://arxiv.org/pdf/2604.13016v2) · [Code](https://github.com/Thinking-Space/Rethinking-OPD) · [Details](docs/paper-notes.md#rethinking-opd)

  The study uses top-K overlap, intersection-restricted advantages and entropy gaps to distinguish teacher compatibility from new-knowledge transfer. It examines offline cold-start distillation and alignment with teacher post-training prompts as practical remedies.

- **[2026-03] [Self-Distillation Degradation] Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?** · COLM 2026 · published

  [Paper](https://arxiv.org/abs/2603.24472v4) · [PDF](https://arxiv.org/pdf/2603.24472v4) · [Formal](https://openreview.net/forum?id=Az7guis46K) · [Code](https://github.com/beanie00/self-distillation-analysis) · [Details](docs/paper-notes.md#self-distillation-degradation)

  The study varies teacher-prompt information and task coverage to examine how privileged self-distillation suppresses epistemic verbalization, then penalizes epistemic markers during GRPO to test their contribution to reasoning degradation.

- **[2026-03] [PACED] PACED: Distillation and On-Policy Self-Distillation at the Frontier of Student Competence** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2603.11178v3) · [PDF](https://arxiv.org/pdf/2603.11178v3) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation) · [Details](docs/paper-notes.md#paced)

  PACED weights questions by p(1−p), where p is estimated student pass rate, then normalizes weights to mean one. It distinguishes expert-conditioned teacher-trajectory forward-KL distillation from student-trajectory reverse-KL self-distillation.

- **[2026-02] [TSD-KD] Explain in Your Own Words: Improving Reasoning via Token-Selective Dual Knowledge Distillation** · ICLR 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2603.13260v1) · [PDF](https://arxiv.org/pdf/2603.13260v1) · [Formal](https://iclr.cc/virtual/2026/poster/10006422) · [Project](https://github.com/kmswin1/TSD-KD) · [Details](docs/paper-notes.md#tsd-kd)

  TSD-KD applies a teacher reranking of the student's top-10 candidate tokens and a Plackett–Luce loss in the contiguous opening prefix that accumulates 10% of sequence entropy. Across the sequence, teacher–student entropy gaps gate JSD, with additional entropy minimization on the 10% highest-entropy positions.

### Interactive imitation learning

- **[2026-05] [Revisiting DAgger (mixed-policy control)] Revisiting DAgger in the Era of LLM-Agents** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.12913v1) · [PDF](https://arxiv.org/pdf/2605.12913v1) · [Details](docs/paper-notes.md#revisiting-dagger-mixed-policy-control)

  Turn-level DAgger-style expert/student execution and student-prefix/expert-takeover collection teach software agents how to recover in student-induced states.

- **[2010-11] [DAgger] A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning** · AISTATS 2011 · published

  [Paper](https://arxiv.org/abs/1011.0686v3) · [PDF](https://arxiv.org/pdf/1011.0686v3) · [Formal](https://proceedings.mlr.press/v15/ross11a.html) · [Details](docs/paper-notes.md#dagger)

  DAgger queries expert actions on learner-visited states, aggregates those data and retrains the learner. It provides a foundation for addressing distribution shift in interactive imitation learning rather than an LLM-specific token objective.

### Long-horizon agents and trajectory reuse

- **[2026-11] [CARE-OPD] Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.34756v1) · [PDF](https://arxiv.org/pdf/2611.34756v1) · [Details](docs/paper-notes.md#care-opd)

  CARE-OPD regenerates current-student responses from stored historical prefixes. Student roll-ins broaden state coverage, teacher-confidence filtering controls reliability, and post-execution evidence selects informative turns for reverse-KL replay.

- **[2026-11] [Long-Document Agent Post-Training] Post-Training Agents for Long-Document Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.30090v1) · [PDF](https://arxiv.org/pdf/2611.30090v1) · [Details](docs/paper-notes.md#long-document-agent-post-training)

  Long-document agent post-training first rescores original student tokens with a rubric-feedback-conditioned same-model teacher, then applies two rounds of rubric-reward RL, tracking accuracy, generation tokens and tool turns separately.

- **[2026-10] [Guided-OPD] On-Policy Distillation with Curriculum Turn-level Guidance for Multi-turn Agents** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1424/) · [PDF](https://aclanthology.org/2026.emnlp-main.1424.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1424/) · [Code](https://github.com/Zzzz-166/Guided-OPD) · [Details](docs/paper-notes.md#guided-opd)

  Turn-level teacher intervention changes early visited states before control passes to the student.

- **[2026-05] [f-OPD] f-OPD: Stabilizing Long-Horizon On-Policy Distillation with Freshness-Aware Control** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.17862v2) · [PDF](https://arxiv.org/pdf/2605.17862v2) · [Formal](https://neurips.cc/virtual/2026/poster/150017) · [Details](docs/paper-notes.md#f-opd)

  Freshness-aware OPD distinguishes stale student occupancy from stale teacher-context supervision in asynchronous training, and jointly reweights, anchors and refreshes replayed data.

- **[2026-03] [OEL] Online Experiential Learning for Language Models** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2603.16856v2) · [PDF](https://arxiv.org/pdf/2603.16856v2) · [Code](https://github.com/microsoft/LMOps/tree/main/oel) · [Details](docs/paper-notes.md#oel)

  OEL accumulates textual experience from deployment trajectories and distills an experience-conditioned frozen teacher into newly sampled student responses under fixed historical prefixes, before collecting new deployment trajectories for the next round.

### Multiple teachers and expert merging

- **[2026-11] [Uni-MOPD] Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.34397v1) · [PDF](https://arxiv.org/pdf/2611.34397v1) · [Code](https://github.com/AmberHeart/Uni-MOPD) · [Project](https://amberheart.github.io/Uni-MOPD/) · [Details](docs/paper-notes.md#uni-mopd)

  Uni-MOPD merges five same-base multimodal specialists with equal-coefficient DARE, then routes domain teachers to supervise a short full-vocabulary reverse-KL stage on student trajectories. Sampling balances question counts rather than token contributions.

- **[2026-11] [Branch and Consolidate] Branch and Consolidate: A Unified Recipe for Multi-Teacher On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32515v1) · [PDF](https://arxiv.org/pdf/2611.32515v1) · [Details](docs/paper-notes.md#branch-and-consolidate)

  For specialists departing from a common base, the recipe combines merged initialization, expert-success/student-failure filtering and fresh-rollout error replay. Reverse KL on expert top-32 support plus a tail bucket is balanced first by question then by route; a frozen merged self-teacher preserves capabilities, followed by remerging/refinement for lagging domains.

- **[2026-11] [Robo-MOPD] Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.30997v1) · [PDF](https://arxiv.org/pdf/2611.30997v1) · [Details](docs/paper-notes.md#robo-mopd)

  Multi-teacher OPD consolidates robot planners through closed-loop current-student sampling, environment-routed frozen expert token-log-ratio supervision and episode/domain-balanced aggregation, while low-level controllers remain frozen.

- **[2026-10] [RA-MOPD] Rubric-Aware Multi-Expert Online Policy Distillation for Chinese Elementary School Essay Writing** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1115/) · [PDF](https://aclanthology.org/2026.emnlp-main.1115.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1115/) · [Code](https://github.com/TW-NLP/MOPD) · [Details](docs/paper-notes.md#ra-mopd)

  Merge four genre-specific GRPO experts into one student through reverse KL at student-sampled prefixes,with rubric token weights and fixed cross-genre teacher mixing.

- **[2026-05] [Sparse-to-Dense] Beyond GRPO and On-Policy Distillation: An Empirical Sparse-to-Dense Reward Principle for Language-Model Post-Training** · EMNLP 2026 Findings · published

  [Paper](https://arxiv.org/abs/2605.12483v5) · [PDF](https://arxiv.org/pdf/2605.12483v5) · [Formal](https://aclanthology.org/2026.findings-emnlp.639/) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation) · [Details](docs/paper-notes.md#sparse-to-dense)

  A sparse-to-dense workflow first strengthens a large teacher with verifiable rewards, bridges to a small student through teacher-trajectory forward KL and student-trajectory OPD, then applies student GRPO to new problems.

- **[2026-05] [Uni-OPD] Uni-OPD: Unifying On-Policy Distillation with a Dual-Perspective Recipe** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.03677v2) · [PDF](https://arxiv.org/pdf/2605.03677v2) · [Code](https://github.com/WenjinHou/Uni-OPD) · [Details](docs/paper-notes.md#uni-opd)

  Uni-OPD upsamples medium-difficulty prompts offline, balances correct/incorrect responses online, and shifts distillation-advantage margins by trajectory reward across math, code and multimodal teachers.

- **[2026-05] [MAD-OPD] MAD-OPD: Breaking the Ceiling in On-Policy Distillation via Multi-Agent Debate** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.01347v1) · [PDF](https://arxiv.org/pdf/2605.01347v1) · [Code](https://github.com/chiefovoavicii/MAD-OPD) · [Details](docs/paper-notes.md#mad-opd)

  MAD-OPD lets two teachers debate for two rounds, separately rescores student actions under each privileged transcript and merges token supervision by softmax-weighted self-reported confidence.

- **[2026-04] [DeepSeek-V4 (OPD merging)] DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.19348v1) · [PDF](https://arxiv.org/pdf/2606.19348v1) · [Project](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) · [Model](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) · [Details](docs/paper-notes.md#deepseek-v4-opd-merging)

  More than10SFT+GRPO domain specialists teach full-vocabulary reverse-KL merging on a unified student’s own trajectories. Last-layer hidden states are cached, and prediction heads are loaded by teacher group.

- **[2026-03] [Nemotron-Cascade 2 MOPD] Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2603.19220v2) · [PDF](https://arxiv.org/pdf/2603.19220v2) · [Data](https://huggingface.co/datasets/nvidia/Nemotron-Cascade-2-RL-Data) · [Model](https://huggingface.co/nvidia/Nemotron-Cascade-2-30B-A3B) · [Details](docs/paper-notes.md#nemotron-cascade-2-mopd)

  Between Cascade RL stages, MOPD selects domain-specific teachers from the best math, RLHF and multidomain checkpoints sharing an SFT origin and distills them on student-sampled tokens.

- **[2026-01] [ORBIT] ORBIT: On-policy Exploration-Exploitation for Controllable Multi-Budget Reasoning** · EMNLP 2026 Findings · published

  [Paper](https://arxiv.org/abs/2601.08310v2) · [PDF](https://arxiv.org/pdf/2601.08310v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.36/) · [Details](docs/paper-notes.md#orbit)

  ORBIT first trains four budget-specific experts through long-budget expansion and successively halved truncation in RL. Averaged expert weights initialize a single prompt-controllable student, and uniformly routed multi-teacher reverse-KL distillation consolidates the modes.

### Visual evidence and multimodal distillation

- **[2026-11] [OmniMeld] OmniMeld: Enhancing Audio-Visual Understanding via Multi-Teacher On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.33861v1) · [PDF](https://arxiv.org/pdf/2611.33861v1) · [Details](docs/paper-notes.md#omnimeld)

  Four audio-visual domain teachers supervise the same student prefixes. Teacher-probability differences across full, audio-only, visual-only and no-media views define transport costs between candidate tokens; a debiased Sinkhorn objective replaces reverse KL on selected samples.

- **[2026-11] [GeOPD] Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.34700v2) · [PDF](https://arxiv.org/pdf/2611.34700v2) · [Project](https://github.com/YeeCharm/GeOPD) · [Details](docs/paper-notes.md#geopd)

  GeOPD combines geometric-box privileged teachers, target-masked counterfactual students and teacher visual gain to reweight student-top100-plus-tail JSD in remote-sensing reasoning.

- **[2026-11] [PreserveReward] PreserveReward: Reliable Consistency Reward Modeling for Image Editing via Dual-Teacher On-Policy Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.34446v1) · [PDF](https://arxiv.org/pdf/2611.34446v1) · [Details](docs/paper-notes.md#preservereward)

  PreserveReward distills local/global visual teachers for image-edit preservation scores, calibrates teacher candidates by error-constrained KL projection and selects at most one teacher by alignment with supervised-score gradients.

- **[2026-11] [STAR] STAR: Counterfactual Dual-World Rollouts and Spatial Target Adaptive Reconstruction for Visual On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32472v1) · [PDF](https://arxiv.org/pdf/2611.32472v1) · [Code](https://github.com/xiaolingdudu/STAR) · [Details](docs/paper-notes.md#star)

  STAR builds counterfactual image worlds with opposite answers and independently samples student rollouts in each. A cropped teacher versus uniform-color crop log difference reconstructs the target, with student-attention/teacher-center KL controlling extrapolation strength before JSD matching.

- **[2026-11] [CaptionOPD] Describe, Don't Ask: Caption-Driven On-Policy Distillation for Fine-Grained Visual Perception** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32463v1) · [PDF](https://arxiv.org/pdf/2611.32463v1) · [Details](docs/paper-notes.md#captionopd)

  CaptionOPD replaces image-specific question–answer pairs with 11 fixed general, part, color, counting, text and other caption prompts. General captions are sampled on boxed images and handed off to unboxed inputs with first-sentence loss masked; clear/degraded-crop VAD targets supervise visual details.

- **[2026-11] [Visual Cue OPD] VC-OPD: Learning to See What Matters via Visual Cue On-Policy Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32292v1) · [PDF](https://arxiv.org/pdf/2611.32292v1) · [Details](docs/paper-notes.md#visual-cue-opd)

  VC-OPD supplies verified question-relevant visual cues without final answers only to a frozen teacher and distills top100 JSD on original-image student trajectories.

- **[2026-11] [Future-OPSD] Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.26954v1) · [PDF](https://arxiv.org/pdf/2611.26954v1) · [Code](https://github.com/Jingchensun/future-opsd) · [Project](https://jingchensun.github.io/future-opsd/) · [Details](docs/paper-notes.md#future-opsd)

  Future-OPSD twice scores the same student response with frozen self-teachers observing real versus unrelated future frames, mixing future contrast with teacher–student log ratios to learn past-only video foresight.

- **[2026-06] [Imagine-OPD] Thinking Without Images: Internalizing Visual Manipulation with On-Policy Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.08719v1) · [PDF](https://arxiv.org/pdf/2606.08719v1) · [Code](https://github.com/walkeralan123/Imagine-OPD) · [Details](docs/paper-notes.md#imagine-opd)

  A frozen same-backbone teacher sees annotated-box crops and answers, supervising online imagined-observation text from a student that sees the original image. Deployment does not actually invoke a crop tool.

- **[2026-06] [MGSD] Learning Visual Spatial Planning from Symbolic State via Modality-Gap-Aware Self-Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.06076v3) · [PDF](https://arxiv.org/pdf/2606.06076v3) · [Code](https://github.com/Oranger-l/MGSD) · [Details](docs/paper-notes.md#mgsd)

  Modality-gap-aware self-distillation first learns visual-state recovery, then transfers symbolic planning guidance from a frozen original-base teacher to the visual student's own planning prefixes.

- **[2026-06] [COPSD (constitutional)] Constitutional On-Policy Safe Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.03089v3) · [PDF](https://arxiv.org/pdf/2606.03089v3) · [Code](https://github.com/SII-FLEEECERmw/SafeC-OPSD) · [Details](docs/paper-notes.md#copsd-constitutional)

  Constitutional safety distillation first recalibrates a teacher with Cross-SFT, then applies constitution-conditioned teacher guidance on student rollouts, with a separate outcome-reward hybrid variant.

- **[2026-05] [VGS / Decomposed OPD] Decomposed On-Policy Distillation for Vision-Language Reasoning: Steering Gradients for Visual Grounding** · ICML 2026 · published

  [Paper](https://proceedings.mlr.press/v306/yoon26f.html) · [PDF](https://arxiv.org/pdf/2606.00564v1) · [Formal](https://proceedings.mlr.press/v306/yoon26f.html) · [Project](https://github.com/hee-suk-yoon/Decomposed_OPD) · [Details](docs/paper-notes.md#vgs--decomposed-opd)

  Visual gradient steering decomposes teacher guidance into a language prior and visual increment, to strengthen visual grounding in on-policy vision-language reasoning distillation.

- **[2026-05] [VA-OPD] Visual-Advantage On-Policy Distillation for Vision-Language Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.21924v1) · [PDF](https://arxiv.org/pdf/2605.21924v1) · [Formal](https://neurips.cc/virtual/2026/poster/149701) · [Details](docs/paper-notes.md#va-opd)

  Visual-advantage OPD uses a teacher's original-image versus equally tokenized pixelated-image log-probability gap to weight both student rollouts and token groups.

- **[2026-05] [Vision-OPD] Vision-OPD: Learning to See Fine Details for Multimodal LLMs via On-Policy Self-Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.18740v5) · [PDF](https://arxiv.org/pdf/2605.18740v5) · [Formal](https://neurips.cc/virtual/2026/poster/151295) · [Code](https://github.com/VisionOPD/Vision-OPD) · [Data](https://huggingface.co/datasets/yuanqianhao/Vision-OPD-6K) · [Model](https://huggingface.co/collections/yuanqianhao/vision-opd) · [Details](docs/paper-notes.md#vision-opd)

  Vision-OPD internalizes regional zoom benefits by distilling the same model's evidence-crop distribution into student trajectories conditioned on the full image, without an external crop tool at deployment.

- **[2026-05] [DeltaPrompts] DeltaPrompts: Escaping the Zero-Delta Trap in Multimodal Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.15532v3) · [PDF](https://arxiv.org/pdf/2605.15532v3) · [Formal](https://neurips.cc/virtual/2026/poster/153494) · [Details](docs/paper-notes.md#deltaprompts)

  DeltaPrompts improves multimodal OPD through data selection and synthesis driven by teacher/student final-answer disagreement, rather than changing the distillation objective.

- **[2026-05] [GUI-SD] Learn where to Click from Yourself: On-Policy Self-Distillation for GUI Grounding** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.00642v3) · [PDF](https://arxiv.org/pdf/2605.00642v3) · [Formal](https://neurips.cc/virtual/2026/poster/155839) · [Code](https://github.com/zhangyan-ucas/GUI-SD-code) · [Project](https://zhangyan-ucas.github.io/GUI-SD/) · [Data](https://huggingface.co/datasets/yankie123/GUI-SD-data) · [Details](docs/paper-notes.md#gui-sd)

  GUI-SD trains on original-image student trajectories using an EMA self-teacher conditioned on red boxes, instructions and Gaussian soft masks, with coordinate-position and teacher-entropy-weighted RKL.

- **[2026-01] [CORD] CORD: Bridging the Audio-Text Reasoning Gap via Weighted On-policy Cross-modal Distillation** · ACL 2026 Findings · published

  [Paper](https://arxiv.org/abs/2601.16547v1) · [PDF](https://arxiv.org/pdf/2601.16547v1) · [Formal](https://aclanthology.org/2026.findings-acl.1581/) · [Details](docs/paper-notes.md#cord)

  CORD uses a text view of the same model to supervise student trajectories from an audio view. Reverse KL is weighted both by high-KL positions and early positions, while a judge of consistency with a text reference answer supplies a sequence-level GRPO signal.

### Trajectory sources and offline controls

- **[2026-06] [ZPPO] Zone of Proximal Policy Optimization: Teacher in Prompts, Not Gradients** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.18216v6) · [PDF](https://arxiv.org/pdf/2606.18216v6) · [Project](https://byungkwanlee.github.io/ZPPO-page/) · [Details](docs/paper-notes.md#zppo)

  Hard-question prompts anonymously mix a correct teacher candidate with incorrect student candidates, or summarize incorrect candidates, then resample student responses for RL. Questions replay until success reaches one-half. This is an adjacent control without teacher-logit distillation.

- **[2026-06] [TRD (trajectory-refined)] Trajectory-Refined Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.08432v2) · [PDF](https://arxiv.org/pdf/2606.08432v2) · [Code](https://github.com/louieworth/trd) · [Details](docs/paper-notes.md#trd-trajectory-refined)

  The student first produces an original trajectory; the teacher reads the complete trajectory and revises it. Forward KL trains on revised prefixes. Prefix-failure analysis accompanies this student-inspired, teacher-rewritten offline trajectory control.

- **[2026-06] [Continual Experience Internalization] Rethinking Continual Experience Internalization for Self-Evolving LLM Agents** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.04703v1) · [PDF](https://arxiv.org/pdf/2606.04703v1) · [Code](https://github.com/RUCBM/ExpInternalization) · [Details](docs/paper-notes.md#continual-experience-internalization)

  The study compares global/step-wise experience injection, principle/concrete experience and online/offline internalization, ultimately favoring offline forward KL on rejection-filtered teacher trajectories as an OPD boundary comparator.

- **[2026-05] [MixSD (mixed-reference control)] MixSD: Mixed Contextual Self-Distillation for Knowledge Injection** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.16865v3) · [PDF](https://arxiv.org/pdf/2605.16865v3) · [Code](https://github.com/jiarui-liu/MixSD) · [Data](https://huggingface.co/datasets/Jerry999/MixSD) · [Details](docs/paper-notes.md#mixsd-mixed-reference-control)

  MixSD injects knowledge while retaining prior capabilities by generating supervision from token-wise mixtures of knowledge-conditioned and unconditioned frozen-base distributions.

- **[2026-05] [BRTS] On-Policy Distillation with Best-of-N Teacher Rollout Selection** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.09725v3) · [PDF](https://arxiv.org/pdf/2605.09725v3) · [Code](https://github.com/BWGZK-keke/BRTS) · [Details](docs/paper-notes.md#brts)

  Best-of-N teacher rollout selection filters teacher candidates by correctness then student-topK coverage and adds selected-teacher-trajectory FKL alongside student-trajectory RKL, optionally resampling with ground-truth guidance.

- **[2026-05] [Near-Policy Distillation] Near-Policy: Accelerating On-Policy Distillation via Asynchronous Generation and Selective Packing** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2605.05940v1) · [PDF](https://arxiv.org/pdf/2605.05940v1) · [Details](docs/paper-notes.md#near-policy-distillation)

  Near-Policy sparsely refreshes student responses, caches teacher top-K scores and combines teacher–student IFD-gap filtering with long-sequence packing to reduce repeated generation/scoring.

- **[2026-04] [HPD (offline-prefix control)] Hybrid Policy Distillation for LLMs** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.20244v2) · [PDF](https://arxiv.org/pdf/2604.20244v2) · [Code](https://github.com/zwhong714/Hybrid-Policy-Distillation) · [Details](docs/paper-notes.md#hpd-offline-prefix-control)

  HPD samples an expert token and one student action under a fixed expert prefix and uses sign-gated teacher–student probability gaps to suppress overestimation and reinforce expert actions.

- **[2026-04] [Lightning OPD (offline control)] Lightning OPD: Efficient Post-Training for Large Reasoning Models with Offline On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2604.13010v3) · [PDF](https://arxiv.org/pdf/2604.13010v3) · [Code](https://github.com/jet-ai-projects/Lightning-OPD) · [Details](docs/paper-notes.md#lightning-opd-offline-control)

  Lightning OPD uses the same teacher for initial SFT and cached token probabilities on fixed SFT-student trajectories, then studies offline updates and teacher consistency against online OPD.

- **[2026-02] [DDT / IDFT (offline control)] Towards On-Policy SFT: Distribution Discriminant Theory and its Applications in LLM Training** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2602.12222v2) · [PDF](https://arxiv.org/pdf/2602.12222v2) · [Code](https://github.com/zhangmiaosen2000/Towards-On-Policy-SFT) · [Details](docs/paper-notes.md#ddt--idft-offline-control)

  IDFT reweights offline SFT tokens using a relative-distribution statistic φ. Entropy-conditioned hybrid decoding mixes answer-hinted and ordinary model views to generate corrected data before training.

- **[2026-02] [DAIL (offline control)] Making Expert Reasoning Learnable with Self-Distillation** · ICML 2026 · published

  [Paper](https://arxiv.org/abs/2602.02405v2) · [PDF](https://arxiv.org/pdf/2602.02405v2) · [Formal](https://proceedings.mlr.press/v306/mendes26b.html) · [Code](https://github.com/ethanm88/DAIL) · [Details](docs/paper-notes.md#dail-offline-control)

  DAIL generates detailed trajectories offline under reference-expert-solution conditioning. Its contrastive objective subtracts a negative-reference KL, conditioned only on solution landmarks, from the positive-teacher reverse KL to discourage rationalization shortcuts; mixed generation is not online parameter updating.

- **[2026-01] [DASD] Distribution-Aligned Sequence Distillation for Superior Long-CoT Reasoning** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2601.09088v1) · [PDF](https://arxiv.org/pdf/2601.09088v1) · [Project](https://github.com/D2I-ai/dasd-thinking) · [Details](docs/paper-notes.md#dasd)

  The pipeline progresses from low- to high-temperature sequence SFT, filters by teacher–student probability differences, then continues SFT on mixed-policy data formed by truncating an earlier student response and appending teacher rewrites. It is sequence distillation with mixed trajectory provenance, distinct from online prefix-conditioned KL.

### Tokenizers and heterogeneous models

- **[2026-11] [HuluOPD] HuluOPD: Unifying Heterogeneous Medical Specialists into One Lightweight Model with Unlabeled Prompts** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2611.32021v1) · [PDF](https://arxiv.org/pdf/2611.32021v1) · [Details](docs/paper-notes.md#huluopd)

  HuluOPD unifies five medical visual specialists by aligning autoregressive continuations at common byte boundaries, applying matched-continuation KL and sorted L1 on unmatched probability mass.

- **[2026-06] [Cross-Tokenizer OPD (DPCA)] Breaking the Tokenizer Barrier: On-Policy Distillation across Model Families** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.09456v1) · [PDF](https://arxiv.org/pdf/2606.09456v1) · [Code](https://github.com/ivanniu/On-Policy-Distill) · [Details](docs/paper-notes.md#cross-tokenizer-opd-dpca)

  Two pointers find minimal synchronized cross-tokenizer blocks in the same student text. Teacher block log likelihood is distributed among student tokens proportionally to their original log probabilities, before sampled-advantage PPO updates.

- **[2026-06] [OPDLM] Data-Efficient Autoregressive-to-Diffusion Language Models via On-Policy Distillation** · arXiv 2026 · preprint

  [Paper](https://arxiv.org/abs/2606.06712v1) · [PDF](https://arxiv.org/pdf/2606.06712v1) · [Code](https://github.com/divelab/OPDLM) · [Details](docs/paper-notes.md#opdlm)

  An autoregressive backbone becomes a block-bidirectional diffusion student. Intermediate states are selected from its actual denoising trajectories; the frozen AR teacher scores masked positions using causal prefixes of the final sequence from that same rollout. Rollout length increases progressively.

- **[2026-05] [SimCT] SimCT: Recovering Lost Supervision for Cross-Tokenizer On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.07711v5) · [PDF](https://arxiv.org/pdf/2605.07711v5) · [Formal](https://neurips.cc/virtual/2026/poster/153233) · [Code](https://github.com/sunjie279/SimCT) · [Details](docs/paper-notes.md#simct)

  SimCT constructs a shared candidate space from common tokens and minimally aligned strings, rescores continuations from the same prefix and gates cross-tokenizer supervision using teacher-score geometric means.

### Reward modeling and policy distillation

- **[2026-10] [OPD-GRPO Reranker] On-Policy Distillation Meets Off-Policy GRPO: Training Compact Instruction-Following Rerankers** · EMNLP 2026 Findings · Published in conference proceedings

  [Paper](https://aclanthology.org/2026.findings-emnlp.477/) · [PDF](https://aclanthology.org/2026.findings-emnlp.477.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.477/) · [Code](https://github.com/vigneshprabhakar1998/emnlp-2026-artifact-release) · [Data](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-train-val-set) · [Model](https://huggingface.co/anonymousauthor01/instruction_following_reranker) · [Details](docs/paper-notes.md#opd-grpo-reranker)

  A 4B teacher supplies candidate utilities to a 1B instruction-following reranker. Student-sampled Plackett–Luce rankings receive teacher-relevance rewards, while an explicit distribution-matching term transfers the teacher’s first-choice preferences.

### Training systems and trajectory reuse

- **[2026-06] [AsyncOPD] AsyncOPD: How Stale Can On-Policy Distillation Be?** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2606.24143v1) · [PDF](https://arxiv.org/pdf/2606.24143v1) · [Formal](https://neurips.cc/virtual/2026/poster/156136) · [Code](https://github.com/furiosa-ai/async-opd) · [Details](docs/paper-notes.md#asyncopd)

  AsyncOPD studies stale student rollouts under finite teacher-score caches and builds an asynchronous rollout/scoring/learner pipeline. It distinguishes action-support mismatch from policy-gradient surrogate choices rather than treating stale OPD as ordinary asynchronous RL.

### Theory and objective design

- **[2026-06] [NAIL / Noisy Expert OPD] Behavior Cloning is Not All You Need: The Optimality of On-Policy Distillation for Noisy Expert Feedback** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2606.30923v1) · [PDF](https://arxiv.org/pdf/2606.30923v1) · [Formal](https://neurips.cc/virtual/2026/poster/150673) · [Code](https://github.com/plau666/NAIL) · [Details](docs/paper-notes.md#nail--noisy-expert-opd)

  The paper separates offline behavior cloning from online imitation with a noisy expert: exponential horizon dependence can arise offline, whereas online teacher queries permit polynomial dependence, with stronger conditions needed for horizon-free guarantees. Empirical NAIL variants control the query distribution through greedy student prefixes.

### Multimodal and adversarial distillation

- **[2026-04] [PRISM / Beyond SFT-to-RL] Beyond SFT-to-RL: Pre-alignment via Black-Box On-Policy Distillation for Multimodal RL** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2604.28123v3) · [PDF](https://arxiv.org/pdf/2604.28123v3) · [Formal](https://neurips.cc/virtual/2026/poster/153111) · [Code](https://github.com/XIAO4579/PRISM) · [Details](docs/paper-notes.md#prism--beyond-sft-to-rl)

  PRISM inserts a black-box distribution-alignment stage between multimodal SFT and outcome-reward RL. Teacher-generated reference responses supervise an adversarial discriminator that gives directional feedback to current-policy responses, so the core alignment stage is distinct from ordinary offline SFT or reference-KL regularization.

### Diffusion and multimodal policy distillation

- **[2026-06] [d-OPSD (Self-future dLLM)] Learning from the Self-future: On-policy Self-distillation for dLLMs** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2606.18195v1) · [PDF](https://arxiv.org/pdf/2606.18195v1) · [Formal](https://neurips.cc/virtual/2026/poster/153722) · [Code](https://github.com/xingzhejun/d-opsd-code) · [Project](https://xingzhejun.github.io/publications) · [Details](docs/paper-notes.md#d-opsd-self-future-dllm)

  Applies on-policy self-distillation to diffusion language models: the student generates a full denoising trajectory and the teacher partially reveals its final answer at each step, using the student's own future output as privileged context. Supervision is concretely the mean full-vocabulary reverse KL over selected positions at each denoising step, not an unqualified KL over a complete joint transition distribution.

- **[2026-05] [D-OPSD (image diffusion)] D-OPSD: On-Policy Self-Distillation for Continuously Tuning Step-Distilled Diffusion Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.05204v1) · [PDF](https://arxiv.org/pdf/2605.05204v1) · [Formal](https://neurips.cc/virtual/2026/poster/153949) · [Code](https://github.com/vvvvvjdy/D-OPSD) · [Project](https://vvvvvjdy.github.io/d-opsd/) · [Details](docs/paper-notes.md#d-opsd-image-diffusion)

  Recasts concept/style adaptation of few-step image diffusion models as self-distillation on states visited by the current student, using paired target images only to strengthen teacher conditioning while preserving the student's original sampling path. Core scope follows the actual student trajectory and teacher velocity target rather than the on-policy title.

### Rollout sources and offline controls

- **[2026-10] [MPOPD] Proposing Better Rollouts for On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2610.36477v2) · [PDF](https://arxiv.org/pdf/2610.36477v2) · [Formal](https://neurips.cc/virtual/2026/poster/155190) · [Code](https://github.com/csr16/MPOPD) · [Details](docs/paper-notes.md#mpopd)

  Treat rollout-policy design as an optimization target to reduce compounding teacher–student support mismatch.

### Adaptive objectives and curricula

- **[2026-06] [SEAD] SEAD: Competence-Aware On-Policy Distillation via Entropy-Guided Supervision** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2606.28562v1) · [PDF](https://arxiv.org/pdf/2606.28562v1) · [Formal](https://neurips.cc/virtual/2026/poster/155569) · [Details](docs/paper-notes.md#sead)

  SEAD allocates teacher supervision on student-generated trajectories across tokens, training phases and prompt difficulty. Joint teacher/student entropy selects reverse-KL, forward-KL or skipped token positions, while annealing and an easy-to-hard curriculum alter the supervision schedule.

### Multimodal grounding and token credit

- **[2026-10] [VC-OPD] VC-OPD: Visual Counterfactual On-Policy Distillation for Grounded Vision-Language Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2610.14939v1) · [PDF](https://arxiv.org/pdf/2610.14939v1) · [Formal](https://neurips.cc/virtual/2026/poster/152275) · [Details](docs/paper-notes.md#vc-opd)

  VC-OPD weights teacher feedback by visual dependence on student-generated responses. A factual teacher determines the local distillation direction, while a counterfactual-image teacher evaluation modulates its magnitude rather than supplying a different target.

### Teacher reliability and lookahead supervision

- **[2026-05] [LGR / Supervision Fidelity Decay] Your Teacher Can’t Help You Here: Combating Supervision Fidelity Decay in On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.30833v1) · [PDF](https://arxiv.org/pdf/2605.30833v1) · [Formal](https://neurips.cc/virtual/2026/poster/154216) · [Code](https://github.com/zui-jiang/LGR) · [Details](docs/paper-notes.md#lgr--supervision-fidelity-decay)

  LGR studies the deterioration of teacher feedback along long student-generated prefixes and augments reverse-KL distillation with one-step lookahead confidence. It compares candidate actions by the teacher's peak probability at the next position, rather than treating current teacher confidence as invariant to student behavior.

### Agentic search and credit assignment

- **[2026-08] [SSPO] Beyond Outcome Rewards: Step-Level Self-Distilled Policy Optimization for Deep Search Agents** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2608.12764v1) · [PDF](https://arxiv.org/pdf/2608.12764v1) · [Formal](https://neurips.cc/virtual/2026/poster/154780) · [Code](https://github.com/hkust-nlp/SSPO) · [Details](docs/paper-notes.md#sspo)

  SSPO uses privileged self-teacher probabilities on student-generated search steps to modulate GRPO credit. It targets incorrect trajectories while leaving correct trajectories' GRPO advantages unreweighted, rather than directly imitating a privileged teacher's shortened search behavior.

### Continuous-state and solver teachers

- **[2026-11] [SaT] Solver-as-Teacher: Solver-Guided On-Policy Post-Training Framework for PDE Foundation Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2611.37497v1) · [PDF](https://arxiv.org/pdf/2611.37497v1) · [Formal](https://neurips.cc/virtual/2026/poster/151443) · [Code](https://github.com/tum-pbs/Solver-as-Teacher) · [Details](docs/paper-notes.md#sat)

  SaT uses a numerical solver to correct states visited by a PDE foundation model during its own autoregressive rollout. It distinguishes solver-derived on-policy dynamics targets from reference-trajectory fitting and approximate neural-teacher OPD.

- **[2025-10] [pi-Flow] pi-Flow: Policy-Based Few-Step Generation via Imitation Distillation** · ICLR 2026 Main · published

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.14974v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [Code](https://github.com/Lakonik/piFlow) · [Details](docs/paper-notes.md#pi-flow)

  Each student network call outputs a cheaply integrable dynamic-velocity policy. Match a frozen flow teacher with L2loss at continuous states actually visited by that policy.

### Mutual and co-evolving teachers

- **[2026-04] [CoPD] Co-Evolving Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1) · [Formal](https://neurips.cc/virtual/2026/poster/152206) · [Details](docs/paper-notes.md#copd)

  CoPD alternates capability-specific RLVR with mutual on-policy distillation while expert branches are still learning, rather than distilling only after expert training. Branches serve as evolving teachers and students, and parameter merging produces a unified model.

### Diffusion distribution matching and reward guidance

- **[2026-04] [GDMD] GDMD: Guiding Distribution Matching Distillation with Gradient-Based Reinforcement Learning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2604.19009v2) · [PDF](https://arxiv.org/pdf/2604.19009v2) · [Formal](https://neurips.cc/virtual/2026/poster/152678) · [Project](https://gdmd-guide.github.io/) · [Details](docs/paper-notes.md#gdmd)

  GDMD scores implicit targets induced by distribution-matching gradients, instead of relying only on rewards for noisy raw student images. Its core teacher signal remains the real-versus-fake diffusion score difference evaluated on noised student-generated states.

### Feedback and credit assignment

- **[2026-05] [VPD] Learning from Language Feedback via Variational Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.15113v1) · [PDF](https://arxiv.org/pdf/2605.15113v1) · [Formal](https://neurips.cc/virtual/2026/poster/152357) · [Details](docs/paper-notes.md#vpd)

  Co-evolves a feedback-conditioned self-teacher and an unconditioned reasoning student through alternating variational policy distillation, rather than leaving the self-teacher purely zero-shot. Teacher and student share network weights but differ in diagnostic context; actual student prefixes receive the teacher distributional target.

### Rollout generation and routing

- **[2026-11] [SSD] Speculative Self-Distillation enables Efficient Knowledge Internalization** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2611.12016v1) · [PDF](https://arxiv.org/pdf/2611.12016v1) · [Formal](https://neurips.cc/virtual/2026/poster/155356) · [Code](https://github.com/ShayanTalaei/SpeculativeSelfDistillation) · [Project](https://ssd-distill.github.io/) · [Details](docs/paper-notes.md#ssd)

  Routes token generation between a student and a privileged-context self-teacher while retaining dense distribution matching, seeking the accuracy of on-policy self-distillation with fewer total supervised response tokens. It is selective trajectory correction, not selective teacher evaluation or selective loss application.

### Trust regions and stabilized teacher targets

- **[2026-07] [TOP-D] Trust Region Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2607.04751v2) · [PDF](https://arxiv.org/pdf/2607.04751v2) · [Formal](https://neurips.cc/virtual/2026/poster/150346) · [Code](https://github.com/xie-lab-ml/TOP-D) · [Details](docs/paper-notes.md#top-d)

  TOP-D stabilizes teacher supervision on student-generated prefixes by mixing the target teacher with the current student and reusing each rollout batch under a clipped trust-region update.

### Multimodal feedback and token credit

- **[2026-05] [VISD] VISD: Enhancing Video Reasoning via Structured Self-Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2605.06094v5) · [PDF](https://arxiv.org/pdf/2605.06094v5) · [Formal](https://neurips.cc/virtual/2026/poster/154414) · [Code](https://github.com/Koreyoshi01/VISD) · [Project](https://lkyyy111.github.io/VISD) · [Details](docs/paper-notes.md#visd)

  VISD turns structured video-reasoning feedback into a teacher-derived credit signal on student-generated prefixes while preserving the sign of the verifier-based rollout advantage.

### Inference acceleration and systems

- **[2026-05] [Draft-OPD] Draft-OPD: On-Policy Distillation for Speculative Draft Models** · EMNLP 2026 Main · published

  [Paper](https://arxiv.org/abs/2605.29343) · [PDF](https://aclanthology.org/2026.emnlp-main.1139.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1139/) · [Code](https://github.com/Simplified-Reasoning/Draft-OPD) · [Project](https://www.haodilei.top/draft-opd/) · [Details](docs/paper-notes.md#draft-opd)

  Replay draft-error prefixes from verification-exposed block anchors in stable target-assisted rollouts. Target continuations stabilize generation while replay retains states actually induced by rejected draft proposals.

### Adaptive objectives and gating

- **[2026-10] [Unified Gating] A Unified Per-Token Gating Family for On-Policy Distillation: FKL/RKL Mixing with Multi-Channel and Bias Coefficients** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.1082/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1082.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1082/) · [Details](docs/paper-notes.md#unified-gating)

  A four-coefficient sigmoid family provides a shared coordinate system for per-token forward/reverse-KL mixing on student-generated responses. It exposes teacher token entropy, prompt uncertainty, student–teacher disagreement and bias as independently adjustable channels. The coefficients support task-specific comparison.

### Conditioned teachers and credit assignment

- **[2026-10] [CC-OPD] Counterfactual Constraint-Conditioned On-Policy Distillation for Multi-Constraint Instruction Following** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1037/) · [PDF](https://aclanthology.org/2026.emnlp-main.1037.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1037/) · [Details](docs/paper-notes.md#cc-opd)

  Delete one constraint at a time from the teacher prompt while scoring the same student rollout.Sum tokenwise full-versus-leave-one-out log-probability shifts and add them to ordinary OPD feedback to resolve multi-constraint supervision.

- **[2026-10] [SecOPD] SecOPD: Mitigating Adaptive Prompt Injections by On-Policy Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1102/) · [PDF](https://aclanthology.org/2026.emnlp-main.1102.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1102/) · [Code](https://github.com/pppyb/SecOPD) · [Details](docs/paper-notes.md#secopd)

  Generate student responses on injected external data,then score the same response prefixes with the frozen initialization teacher on paired clean inputs. Token feedback distinguishes trusted-task and injection-following spans within one response.

- **[2026-10] [OPD-Evolver] OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.832/) · [Code](https://github.com/bingreeky/opd-evolver) · [Details](docs/paper-notes.md#opd-evolver)

  Unify memory selection,execution,writing and maintenance as privileged-hindsight distillation on student trajectories. The fast loop updates an experience repository;the slow loop internalizes outcome-calibrated feedback in policy parameters.

- **[2026-10] [MoralSteer] MoralSteer: Safety-Preserving Fidelity Gains in Morally Complex Role-Playing via Theory-Guided On-Policy Self-Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1554/) · [PDF](https://aclanthology.org/2026.emnlp-main.1554.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1554/) · [Code](https://github.com/Sii-yuning/MoralSteer) · [Details](docs/paper-notes.md#moralsteer)

  Give a frozen teacher privileged MFT character-reasoning chains while the deployed student sees only character profiles/scenes. One complexity signal continuously controls KL direction,trajectory mixing and curriculum.

- **[2026-10] [CNY] Call Neighbours Yourself: Graph Walks with Destination-Conditioned On-Policy Self-Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1931/) · [PDF](https://aclanthology.org/2026.emnlp-main.1931.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1931/) · [Code](https://github.com/superallen13/CNY) · [Details](docs/paper-notes.md#cny)

  Learn graph-neighbour selection as walk actions,adding destination-hindsight distillation credit at actual student action prefixes.

- **[2026-10] [CPSD] CPSD: Counterfactual Patches Self-Distillation in RLVR** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.2079/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2079.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2079/) · [Details](docs/paper-notes.md#cpsd)

  Select in-group successful responses as privileged teacher context for actual student failure trajectories. Distil teacher candidate rankings in local decision-divergence windows while retaining global GRPO.

- **[2026-10] [StepOPSD] StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.209/) · [PDF](https://aclanthology.org/2026.findings-emnlp.209.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.209/) · [Details](docs/paper-notes.md#stepopsd)

  Rescore action-centered steps of current-student multi-turn trajectories with hindsight. Sign-preserving local multipliers and step budgets redistribute GRPO credit.


[![Read clipping, gap variance and behaviour length by task](assets/figures/2026.findings-emnlp.209-fig-04.png)](assets/figures/2026.findings-emnlp.209-fig-04.png)

**Read clipping, gap variance and behaviour length by task.** StepOPSD Figure 4 retains four ALFWorld/Search-QA panels showing preference-gap standard deviation and episode length or tool use, with phase markers at steps 50 and 100. Compare αclip under each task’s fixed λmix while preserving task-specific behaviour directions and complete success rates.

Figure 4 · Yanfei Zhang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.209/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Inference efficiency and supervision truncation

- **[2026-10] [ADWIN] ADWIN: Adaptive Windows for Horizon-Aware On-Policy Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.451/) · [PDF](https://aclanthology.org/2026.emnlp-main.451.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.451/) · [Details](docs/paper-notes.md#adwin)

  Treat the synchronous OPD prefix horizon as a training-time control.Use delayed full-rollout probes to audit prefix/full-gradient alignment and choose the shortest admissible window.

### Heterogeneous teachers and multimodal feedback

- **[2026-10] [H-OPD] H-OPD: Confidence Aware Heterogeneous Multi-Teacher Multimodal On-policy Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.208/) · [PDF](https://aclanthology.org/2026.emnlp-main.208.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.208/) · [Code](https://github.com/buptyqx/H-OPD) · [Details](docs/paper-notes.md#h-opd)

  Fuse a vision-language teacher and a text teacher token by token along one student trajectory. Offline image descriptions expose visual evidence to the text teacher; predictive confidence controls their mixture.


[![Inspect heterogeneous teachers through support overlap and entropy gaps](assets/figures/2026.emnlp-main.208-fig-03.png)](assets/figures/2026.emnlp-main.208-fig-03.png)

**Inspect heterogeneous teachers through support overlap and entropy gaps.** H-OPD Figure 3 retains top-k Jaccard-overlap and VL/text-teacher entropy-difference distributions. Measure support overlap, relative confidence and task quality separately. Fix k, input descriptions and teacher sizes when comparing mixtures and routing.

Figure 3 · Qixiang Yin et al. · [Paper](https://aclanthology.org/2026.emnlp-main.208/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10] [ViCuR] ViCuR: Visual Cues as Recoverable Privilege for Multimodal On-Policy Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.324/) · [PDF](https://aclanthology.org/2026.emnlp-main.324.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.324/) · [Code](https://github.com/tiankanghui/ViCuR) · [Details](docs/paper-notes.md#vicur)

  Use visual cues as teacher privilege and aggregate visual evidence into an initial sink token through dedicated cross-attention. A cue-free student learns from token feedback of the cue-conditioned teacher.

- **[2026-10] [MosaicAudio] MosaicAudio: Multi-Teacher On-Policy Distillation for Controllable Video-to-Audio Generation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1013/) · [PDF](https://aclanthology.org/2026.emnlp-main.1013.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1013/) · [Project](https://MosaicAudio-project.github.io) · [Details](docs/paper-notes.md#mosaicaudio)

  Train semantic,temporal,aesthetic and spatial specialists,then route one complete teacher velocity field per batch on student-visited denoising states. A frozen perceptual anchor controls distributional quality;deployment retains one generator.

- **[2026-10] [X3-OPD] X3-OPD: Distilling Reasoning into Large Audio-Language Models via On-Policy Alignment** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1917/) · [PDF](https://aclanthology.org/2026.emnlp-main.1917.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1917/) · [Details](docs/paper-notes.md#x3-opd)

  Align audio-student sampled reasoning trajectories with text-teacher scores at the same prefixes. Three symmetric data tiers cover textual logic,audio events and prosodic dialogue.

- **[2026] [Video-OPD] Video-OPD: Efficient Post-Training of Multimodal Large Language Models for Temporal Video Grounding via On-Policy Distillation** · ICML 2026 · published

  [Paper](https://proceedings.mlr.press/v306/li26im.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26im/li26im.pdf) · [Formal](https://proceedings.mlr.press/v306/li26im.html) · [Details](docs/paper-notes.md#video-opd)

  A fixed expert supplies tokenwise log-probability feedback on student-generated temporal-video-grounding trajectories. TVDF uses temporal labels to validate teacher reliability and prioritizes training instances with large teacher/student disagreement.

### Support sets,gradients and local distributions

- **[2026-10] [Beyond Top-k] Beyond Top-k: Mass-Aware Support Sampling for On-Policy Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.198/) · [PDF](https://aclanthology.org/2026.emnlp-main.198.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.198/) · [Details](docs/paper-notes.md#beyond-top-k)

  Sample support tokens without replacement from the student distribution so near-cutoff tail tokens can receive supervision over training. Weight conditional reverse KL by the original teacher probability mass retained on that support.

### Scheduling distillation and reinforcement learning

- **[2026-10] [OPD-then-RL] Sequential Beats Joint: On the Interplay between On-Policy Distillation and RLVR** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.631/) · [PDF](https://aclanthology.org/2026.findings-emnlp.631.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.631/) · [Code](https://github.com/StringNLPLAB/opd-rlvr) · [Details](docs/paper-notes.md#opd-then-rl)

  Apply OPD to student trajectories before switching to pure outcome-reward RL within a shared GRPO pipeline. Separate teacher-distribution supervision and verified reward into training stages.

### Budgets and training stability

- **[2026-10] [CE-GAD] CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.843/) · [Details](docs/paper-notes.md#ce-gad)

  Allocate compute dynamically in black-box on-policy adversarial distillation through a lightweight discriminator,state-dependent update skipping and student stability controls.


[![Pair preference win rates with per-step timing conditions](assets/figures/2026.findings-emnlp.843-fig-01.png)](assets/figures/2026.findings-emnlp.843-fig-01.png)

**Pair preference win rates with per-step timing conditions.** CE-GAD Figure 1 retains GPT-4o preference win rates and median per-step timing on 8×H200. The left axis starts at 0.40; the eightfold figure describes measured per-step speed. Separate sequence length, discriminator update frequency, warmup and teacher-cache budgets when comparing complete training efficiency.

Figure 1 · Wenhui Zhu et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Offline and off-policy comparisons

- **[2026-10] [FDSD] Full-Distribution Self-Distillation for Optimizing Soft Latent Reasoning** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.1972/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1972.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1972/) · [Details](docs/paper-notes.md#fdsd)

  Use stochastic soft rollout distributions from an old policy as dense targets for advantage-weighted KL training of continuous concept reasoning. Retain this as an off-policy distribution-projection comparison.

- **[2026-10] [Pivot-SD] Pivot-SD: Efficient Self-Distillation for Masked Diffusion Language Models** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.2146/) · [PDF](https://aclanthology.org/2026.emnlp-main.2146.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2146/) · [Details](docs/paper-notes.md#pivot-sd)

  Select high-information pivots from a frozen-base dLM’s one-time offline trajectories. Apply CE to successful commitments and local unlikelihood to failed ones,as an offline local-credit comparison.

### Context and knowledge internalization

- **[2026-10] [RoCo-ACE] RoCo-ACE: Rollout-Conditioned Online Distillation for Retention-Aware Knowledge Injection** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1840/) · [PDF](https://aclanthology.org/2026.emnlp-main.1840.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1840/) · [Details](docs/paper-notes.md#roco-ace)

  Reweight distillation using reference-conditioned versus reference-free teacher scores on the same student rollout;add sparse CE for omitted authoritative anchors.

### Selective supervision and credit assignment

- **[2026-10] [RSTG] Distill Where You Fail: Recovering Learning Signals of Negative RL-Groups from Adaptive Teacher Guidance** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.2089/) · [PDF](https://aclanthology.org/2026.emnlp-main.2089.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2089/) · [Details](docs/paper-notes.md#rstg)

  Recover dense signals in all-failed GRPO groups by combining teacher proficiency,token selection and SFT on correct teacher trajectories.

### Agents and tool interaction

- **[2026-10] [MENTOR] MENTOR: Reinforcement Learning via Flexible Teacher-Optimized Rewards for Tool-Use Distillation** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.1286/) · [PDF](https://aclanthology.org/2026.emnlp-main.1286.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1286/) · [Code](https://github.com/choics2623/MENTOR-RL) · [Details](docs/paper-notes.md#mentor)

  Turn verified teacher tool trajectories into flexible rewards on online student rollouts,allowing different call orders and multiplicities.

- **[2025-09] [SCoRe] Student-Centered Distillation Narrows the Agentic Gap Between Small and Large LLMs** · ICML 2026 Main · published

  [Paper](https://proceedings.mlr.press/v306/lyu26j.html) · [PDF](https://arxiv.org/pdf/2509.14257v3) · [Formal](https://proceedings.mlr.press/v306/lyu26j.html) · [Code](https://github.com/haruhi-sudo/SCoRe) · [Details](docs/paper-notes.md#score)

  Let students explore and teachers correct locally,then sample online from verified prefixes with teacher-corrected actions supplying key-step rewards.

### Objectives and optimization geometry

- **[2026-02] [RLAD] Reinforcement-aware Knowledge Distillation for LLM Reasoning** · ICML 2026 Main · published

  [Paper](https://proceedings.mlr.press/v306/zhang26bw.html) · [PDF](https://arxiv.org/pdf/2602.22495v3) · [Formal](https://proceedings.mlr.press/v306/zhang26bw.html) · [Details](docs/paper-notes.md#rlad)

  Embed teacher scores in an advantage-weighted ratio objective on online student rollouts,modulating imitation by the reward direction.

### Black-box teachers and distribution matching

- **[2026-01] [PURL] Positive–Unlabeled Reinforcement Learning Distillation for On-Premise Small Models** · ICML 2026 Main · published

  [Paper](https://proceedings.mlr.press/v306/kou26a.html) · [PDF](https://arxiv.org/pdf/2601.20687v1) · [Formal](https://proceedings.mlr.press/v306/kou26a.html) · [Details](docs/paper-notes.md#purl)

  PURL converts one black-box teacher anchor into a probability target over candidates freshly generated by the current student. Stage I teacher-response SFT establishes a reference policy;Stage II uses anchor-conditioned local self-evaluation to redistribute mass within each new student candidate group. The online candidate-distribution update establishes its core scope.

### Privileged contexts and self-distillation

- **[2026-10] [EDGE] EDGE: Experience-Distillation for Guided Exploration in Agentic Reinforcement Learning** · EMNLP 2026 Main · published

  [Paper](https://aclanthology.org/2026.emnlp-main.624/) · [PDF](https://aclanthology.org/2026.emnlp-main.624.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.624/) · [Code](https://github.com/xvolcano02/EDGE) · [Details](docs/paper-notes.md#edge)

  EDGE treats the same policy conditioned on retrieved experience as a privileged teacher and distills its distributions at current-student token prefixes. An empirical experience-gain gate controls both guided rollouts and teacher feedback. Retrieval,utility updates,pruning and reflective expansion maintain the training scaffold.

- **[2026-07] [PMD] Procedural Memory Distillation: Online Reflection for Self-Improving Language Models** · NeurIPS 2026 Main · officially accepted;proceedings publication unconfirmed

  [Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1) · [Formal](https://neurips.cc/virtual/2026/poster/148323) · [Details](docs/paper-notes.md#pmd)

  PMD organizes successes,failures and feedback accumulated across student training batches into experience,insight and behavior memories for a training-time conditioned self-teacher. Fresh current-student trajectories receive reverse-KL supervision at the same student prefixes. Main evaluation uses the resulting student without external memory. This online policy update establishes its core scope.

### Interactive imitation comparisons

- **[2026-10] [SGCD] Skill-Guided Continuation Distillation for GUI Agents** · EMNLP 2026 Findings · published

  [Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1566/) · [Details](docs/paper-notes.md#sgcd)

  SGCD generates skill-conditioned recoveries from GUI states actually reached by the student,and distills successful continuations into the plain policy. Live student-state collection followed by continuation SFT forms an iterative imitation-learning comparison,classified consistently with the catalogue DAgger-style related studies.


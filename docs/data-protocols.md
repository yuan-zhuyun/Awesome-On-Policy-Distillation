# Dataset and evaluation protocols

[Catalogue](../README.md)

[JSON](../data/protocols.json) · [CSV](../data/protocols.csv)

## Revisiting OPD

**Revisiting On-Policy Distillation: Empirical Failure Modes and Simple Fixes**

[Paper](https://arxiv.org/abs/2603.25562v2) · [PDF](https://arxiv.org/pdf/2603.25562v2) · [Formal](https://openreview.net/forum?id=uZbZb058bA) · [Code](https://github.com/hhh675597/revisiting_opd)

**Task**: Distill mathematical reasoning and multi-turn household-agent behavior.

**Inputs and outputs**: A mathematics question produces a textual solution; an ALFWorld goal and observation history produce textual actions.

**Teacher,student and feedback**: Qwen2.5-7B-Instruct receives OpenThinker3-7B or GiGPO-ALFWorld teacher distributions on its own prefixes, restricted to teacher top-32 support.

**Sources and annotation**: Mathematics uses the English DAPO-Math-17K portion; agent observations and task success come from ALFWorld.

**Training,validation and testing**: Training alternates mathematics and ALFWorld batches; evaluation uses MATH500, AIME24/25, Minerva and OlympiadBench plus ALFWorld. Exact data-split sizes and checkpoint selection are not established in the cited setup.

**Generalization and leakage controls**: Benchmark accuracy and agent success are separate outcomes; teacher familiarity with the benchmarks is not ruled out.

**Metrics and baselines**: Compare pass@1 and ALFWorld success against sampled-token OPD; the matched-top-p ablation reports avg@32 separately.

**Budget**: Table A1 uses batch 128, minibatch 64, eight rollouts, learning rate 2e-6 and eight H100s; mathematics responses allow 16,384 tokens and ALFWorld 512 tokens for up to 30 turns.

**Version and dates**: First arXiv submission: 2026-03-26; scientific protocol version: arXiv 2603.25562v2, revised 2026-04-27. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 400 updates (training; single-task or alternating total); 200 updates (training per domain; each domain in alternating training); 8 H100 GPUs (hardware; one training node)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2603.25562v2) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/hhh675597/revisiting_opd) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## OPCD

**On-Policy Context Distillation for Language Models**

[Paper](https://arxiv.org/abs/2602.12275v2) · [PDF](https://arxiv.org/pdf/2602.12275v2) · [Code](https://github.com/microsoft/LMOps/tree/main/opcd)

**Task**: Internalize experience or system instructions without retaining them in deployment prompts.

**Inputs and outputs**: Students answer mathematics questions or issue textual game actions without experience context; the teacher sees the same prefix plus experience.

**Teacher,student and feedback**: Main self-distillation uses a frozen context-conditioned teacher and student-top-256 reverse-KL approximation; filtered experience uses validation outcomes.

**Sources and annotation**: DAPO provides numerical answers; TextArena supplies FrozenLake 3×3/two-hole and Sokoban 6×6/one-box observations. Medical/safety prompt tasks reserve 500 test examples each.

**Training,validation and testing**: Experience filtering uses 1,000 mathematics or 128 game validation examples. Appendix A.3 saves every two steps and selects the highest-test-accuracy checkpoint, separately from experience filtering.

**Generalization and leakage controls**: Test-set checkpoint selection limits a blind-held-out interpretation; experience is extracted from validation trajectories rather than being free of data construction.

**Metrics and baselines**: Compare on-policy versus offline context distillation using mathematics accuracy, game success and prompt-task performance; random and validation-selected experiences are distinct settings.

**Budget**: Batch 128 and 50 updates use learning rates 1e-6–5e-6; mathematics allows 16,384 output tokens, and games allow five turns of 1,024 tokens. Hardware and end-to-end extraction cost are not established here.

**Version and dates**: First arXiv submission: 2026-02-12; scientific protocol version: arXiv 2602.12275v2, revised 2026-03-23. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 14000 approximately English mathematics problems (training corpus; DAPO English portion); 300 experience contexts (candidate pool; 30 traces repeated over 10 seeds); 50 updates (distillation; main recipe)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.12275v2) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://aka.ms/opcd-code) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## G-OPD / ExOPD

**Learning beyond Teacher: Generalized On-Policy Distillation with Reward Extrapolation**

[Paper](https://arxiv.org/abs/2602.12125v2) · [PDF](https://arxiv.org/pdf/2602.12125v2) · [Code](https://github.com/RUCBM/G-OPD)

**Task**: Transfer domain-specific mathematics and coding improvements beyond ordinary OPD.

**Inputs and outputs**: Mathematics prompts produce solutions and coding prompts produce programs; teacher/reference log-probabilities supply dense extrapolated rewards.

**Teacher,student and feedback**: Same-size Qwen3-4B-Non-Thinking teachers are obtained by domain GRPO; correctness or passing all unit tests gives teacher-RL reward 1, otherwise 0.

**Sources and annotation**: Domain teachers and students reuse the same filtered DeepMath or Eurus prompts, so teacher preparation is part of the supervision provenance.

**Training,validation and testing**: External competition mathematics and code benchmarks evaluate transfer; exact validation sizes and checkpoint-selection rules are not established in these passages.

**Generalization and leakage controls**: Prompt reuse between teacher RL and distillation is explicit. More distillation steps can overfit; benchmark/pretraining overlap is not ruled out.

**Metrics and baselines**: Compare teachers, continued RL, SFT and OPD/ExOPD using mathematics average accuracy and code correctness; equal steps need not imply equal compute.

**Budget**: Teacher RL uses 500 mathematics or 300 coding steps, batch 128 and eight rollouts. Distillation uses batch 1,024, one rollout, length 16,384 and learning rate 1e-5; complete hardware/wall-clock cost is unspecified.

**Version and dates**: First arXiv submission: 2026-02-12; scientific protocol version: arXiv 2602.12125v2, revised 2026-02-26. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 57000 mathematics examples (teacher RL and distillation; DeepMath difficulty at least 6); 25000 code examples (teacher RL and distillation; Eurus-RL-Code); 50 updates (distillation; same-size pairs; strong-to-weak uses 100)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.12125v2) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/RUCBM/G-OPD) · Author resource entry; access terms not specified by the article · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/AI-MO/aimo-validation-aime) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/opencompass/AIME2025) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## SDPO

**Reinforcement Learning via Self-Distillation**

[Paper](https://arxiv.org/abs/2601.20802v2) · [PDF](https://arxiv.org/pdf/2601.20802v2) · [Formal](https://proceedings.mlr.press/v306/hubotter26a.html) · [Code](https://github.com/lasgroup/SDPO)

**Task**: Learn reasoning and code repair from rich environment feedback through self-distillation.

**Inputs and outputs**: A problem produces a textual answer or program; the teacher additionally receives execution errors, test feedback or a successful peer response.

**Teacher,student and feedback**: Qwen3-8B and Olmo3-7B use a feedback-conditioned self-teacher; the student does not receive that privileged feedback in its original attempt.

**Sources and annotation**: Coding uses execution/test feedback; without rich feedback, successful group responses provide hindsight context.

**Training,validation and testing**: Section 3 uses an in-domain train-test split and validation-based hyperparameter selection. Coding instead trains with public tests and validates on private tests for the same questions; public tests are a random half of the private tests.

**Generalization and leakage controls**: The coding protocol measures adaptation on the same questions, not disjoint-question generalization. Validation also chooses configurations within the first five training hours.

**Metrics and baselines**: Reasoning reports avg@16 against tuned GRPO/on-policy GRPO; coding reports avg@4, with separate best-of-k/test-time adaptation comparisons.

**Budget**: One four-GH200 node uses FSDP2/vLLM; wall-clock plots exclude initialization and validation. Sampling-efficiency ratios are not total-cost speedups.

**Version and dates**: First arXiv submission: 2026-01-28; scientific protocol version: arXiv 2601.20802v2, revised 2026-02-16. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 131 coding questions (same-question feedback experiment; LCBv6 February–May 2025); 50 percent of private tests (public feedback subset; randomly selected by the paper); 4 GH200 GPUs (hardware; 378 GB total VRAM)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.20802v2) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/lasgroup/SDPO) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## SDFT

**Self-Distillation Enables Continual Learning**

[Paper](https://arxiv.org/abs/2601.19897v2) · [PDF](https://arxiv.org/pdf/2601.19897v2) · [Formal](https://proceedings.mlr.press/v306/shenfeld26a.html) · [Code](https://github.com/idanshen/Self-Distillation)

**Task**: Acquire new skills and factual knowledge while retaining existing abilities.

**Inputs and outputs**: Questions, tool specifications or clinical problems produce answers/API calls; demonstrations appear only in the teacher context.

**Teacher,student and feedback**: Qwen2.5-7B self-distills from demonstration-conditioned supervision; science demonstrations are GPT-4o responses filtered by final-answer correctness.

**Sources and annotation**: Science uses SciKnowEval Chemistry L3; tools use original ToolAlpaca demonstrations; clinical training uses HuatuoGPT-o1. GPT-5 generates knowledge QA pairs, with manual duplicate-question checks and GPT-5-mini evaluation.

**Training,validation and testing**: Science uses approximately 75/5/20 train/validation/test; ToolAlpaca retains its original train-test split. Best target-task validation selects the checkpoint, and tests use three seeds with 95% confidence intervals unless stated otherwise.

**Generalization and leakage controls**: Post-cutoff disaster articles target new knowledge, but answer generation and automated judging share model-based supervision; this does not independently exclude all contamination.

**Metrics and baselines**: Science uses final-choice exact match, tools use API-call regex, and medicine/knowledge use automated judges; general capability retention uses six separate benchmarks.

**Budget**: Full fine-tuning uses one H200; typical SDFT runs use two skill epochs or four knowledge epochs. Greedy accuracy and sampled pass@k with temperature 1/top-p 0.95 are distinct.

**Version and dates**: First arXiv submission: 2026-01-27; scientific protocol version: arXiv 2601.19897v2, revised 2026-08-07. Preprint dates do not establish conference acceptance or proceedings publication dates. Official PMLR record: ICML2026,July2026; scientific fields retain the separately dated read revision.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 200000 approximately source tokens (new factual corpus; 2025 natural-disaster Wikipedia articles); 20000 approximately clinical training examples (training; English HuatuoGPT-o1 questions); 1000 clinical questions (evaluation; random verifiable-problem subset); 1 H200 GPU (hardware; per experiment)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.19897v2) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## OPSD

**Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models**

[Paper](https://arxiv.org/abs/2601.18734v4) · [PDF](https://arxiv.org/pdf/2601.18734v4) · [Formal](https://proceedings.mlr.press/v306/zhao26be.html) · [Code](https://github.com/siyan-zhao/OPSD)

**Task**: Improve competition mathematics reasoning using reference-solution self-distillation.

**Inputs and outputs**: The student sees a problem and generates reasoning; the fixed initial teacher additionally sees its reference solution when scoring the same prefix.

**Teacher,student and feedback**: Qwen3-1.7B/4B/8B instruct models supply both roles, with full-vocabulary matching and LoRA student updates.

**Sources and annotation**: OpenThoughts provides chain-of-thought solutions as privileged teacher context; evaluation uses AIME24/25 and HMMT25.

**Training,validation and testing**: The cited setup does not provide a separate validation split; main results report step 100 and peaks over training, with benchmark snapshots every 25 steps.

**Generalization and leakage controls**: Reference answers are training-only privileged information, while peak selection on reported benchmarks limits blind-test interpretation; pretraining overlap remains unknown.

**Metrics and baselines**: Main thinking-mode scores are Avg@12; Table 3's 41.1/35.0 forward/reverse-KL comparison is at step 100, whereas Table 4 uses pass@8.

**Budget**: OPSD uses batch 32, one 1,024-token rollout, learning rate 5e-6 and LoRA rank/alpha 64/128; GRPO uses eight 16,000-token rollouts for 500 steps. Evaluation permits 38,912 tokens at temperature 1/top-p 0.95.

**Version and dates**: First arXiv submission: 2026-01-26; scientific protocol version: arXiv 2601.18734v4, revised 2026-11-20. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: The paper-license terms are not established by the available version metadata. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 30000 up to problem-solution pairs (training; OpenThoughts mathematics subset); 100 updates (OPSD training; step-100 and peak are separately reported); 8 A100 or H100 GPUs (hardware; training)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.18734v4) · Article entry · unknown
- [Author-linked code](https://github.com/siyan-zhao/OPSD) · Author resource entry; access terms not specified by the article · not established

## DistiLLM-2

**DistiLLM-2: A Contrastive Approach Boosts the Distillation of LLMs**

[Paper](https://arxiv.org/abs/2503.07067v2) · [PDF](https://arxiv.org/pdf/2503.07067v2) · [Formal](https://proceedings.mlr.press/v267/ko25a.html) · [Code](https://github.com/jongwooko/distillm-2)

**Task**: Distill instruction following, mathematics and code generation with contrastive teacher/student responses.

**Inputs and outputs**: Instruction prompts produce answers; paired teacher/student responses supply complementary skew-KL objectives.

**Teacher,student and feedback**: Main pairs include Qwen2-7B→1.5B, Mistral-7B→Danube2-1.8B and Gemma2-9B→2B; mathematics uses task-specific Qwen teachers.

**Sources and annotation**: Teacher and student generate training responses; mathematics students also receive one epoch of full MetaMathQA SFT before distillation.

**Training,validation and testing**: Evaluation uses AlpacaEval, Evol-Instruct, UltraFeedback, GSM8K/MATH and coding benchmarks. Exact validation-selection counts are not established in these passages; fixed-pair, batch-refresh and online variants remain separate.

**Generalization and leakage controls**: Student-generated stored pairs do not imply fresh current-policy trajectories at every update; teacher overlap and judge bias remain possible.

**Metrics and baselines**: Instruction win rates use GPT-4o or GPT-4o-mini and varying references, rather than factual accuracy; compare against DistiLLM and other KD baselines.

**Budget**: The paper uses LoRA rank 16, batch 128 and task-dependent two/three epochs; upstream task SFT and judge inference add costs.

**Version and dates**: First arXiv submission: 2025-03-10; scientific protocol version: arXiv 2503.07067v2, revised 2025-05-30. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 50000 prompts (instruction distillation; random UltraChat200K subset); 50000 examples (mathematics distillation; random MetaMathQA subset)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2503.07067v2) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/jongwooko/distillm-2) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## GAD

**Black-Box On-Policy Distillation of Large Language Models**

[Paper](https://arxiv.org/abs/2511.10643v3) · [PDF](https://arxiv.org/pdf/2511.10643v3) · [Code](https://github.com/microsoft/LMOps/tree/main/gad)

**Task**: Distill a text-only black-box teacher through an adversarial generator/discriminator.

**Inputs and outputs**: Conversational instructions produce responses; the discriminator compares teacher and student sequences without teacher logits.

**Teacher,student and feedback**: GPT-5-Chat supplies response texts for Qwen2.5/Llama students; an updating sequence discriminator supplies GRPO rewards.

**Sources and annotation**: LMSYS-Chat-1M-Clean derives from Chatbot Arena conversations; additional tests are Dolly-500, SelfInst-252 and Vicuna-80.

**Training,validation and testing**: Training and held-out test prompts are distinguished; checkpoints save every 50 steps, with reported selection balancing high judge score and acceptable length. An independent validation-selection corpus is not established.

**Generalization and leakage controls**: Teacher conversations and GPT-based judging introduce shared-source bias; longer GAD responses and checkpoint selection affect interpretation.

**Metrics and baselines**: GPT-4o scores and human comparisons assess response quality against SeqKD and instruct baselines; score is not accuracy and response length is reported separately.

**Budget**: Three epochs comprise one warm-up plus two GAD epochs, about 2,400 steps with batch 256, temperature 0.8 and response limit 1,536. The 14B example takes about 30 hours on 16 H100s, excluding unspecified teacher-query/judging cost.

**Version and dates**: First arXiv submission: 2025-11-13; scientific protocol version: arXiv 2511.10643v3, revised 2026-01-08. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 200000 instruction-response examples (training; sampled LMSYS-Chat-1M-Clean prompts with GPT-5-Chat answers); 500 LMSYS examples (primary test; held-out LMSYS subset); 16 H100 GPUs (hardware; 14B distillation example)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2511.10643v3) · Article entry · arXiv non-exclusive distribution license
- [Author-linked resource](https://aka.ms/GAD-project) · Author resource entry; access terms not specified by the article · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/OpenLeecher/lmsys_chat_1m_clean) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## CRISP

**CRISP: Compressed Reasoning via Iterative Self-Policy Distillation**

[Paper](https://arxiv.org/abs/2603.05433v7) · [PDF](https://arxiv.org/pdf/2603.05433v7) · [Code](https://github.com/HJSang/CRISP_Reasoning_Compression)

**Task**: Compress mathematical reasoning through conciseness-conditioned self-distillation.

**Inputs and outputs**: A problem-only student generates reasoning; a question-plus-conciseness teacher scores the same prefixes without using gold answers for training.

**Teacher,student and feedback**: Qwen3-8B/14B and R1-Distill-Llama-8B use a stop-gradient teacher refreshed every 50 steps.

**Sources and annotation**: The DAPO corpus is described as deduplicated competition mathematics; only questions are used for training, while benchmark gold answers support grading.

**Training,validation and testing**: A fixed-seed random 80/20 DAPO split is reported. External MATH500/AIME24/25 are evaluated every 20 steps; the main step-99 checkpoint is chosen within the compression/accuracy operating region.

**Generalization and leakage controls**: Repeated monitoring and operating-point selection on reported benchmarks should not be presented as a blind test. Dual-path answer extraction does not verify the reasoning trace.

**Metrics and baselines**: Mean accuracy over eight responses and response-token length are separate; either an Answer line or boxed answer can pass the dual-path mathematics grader.

**Budget**: One epoch uses batch 32, one rollout, learning rate 1e-6 and 8,192 training tokens; evaluation uses temperature 0.6/top-p 0.95/top-k 20 with a 30,000-token main budget.

**Version and dates**: First arXiv submission: 2026-03-05; scientific protocol version: arXiv 2603.05433v7, revised 2026-07-03. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 13600 approximately prompts (training; 80% DAPO split); 3400 approximately prompts (validation; 20% DAPO split); 8 H200 GPUs (hardware; one node)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2603.05433v7) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/HJSang/OPSD_Reasoning_Compression) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## OPD Survey

**A Survey of On-Policy Distillation for Large Language Models**

[Paper](https://arxiv.org/abs/2604.00626v5) · [PDF](https://arxiv.org/pdf/2604.00626v5) · [Project](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation)

**Task**: Survey OPD mechanisms, evaluation and deployment considerations.

**Inputs and outputs**: The article synthesizes published methods and evidence; it defines no new executable training input/output protocol.

**Teacher,student and feedback**: Teacher access, privileged context and update schedules are comparison axes, not one experimentally trained teacher/student pair.

**Sources and annotation**: The source material is the cited literature; the linked repository is a bibliography/resource collection rather than a new annotated benchmark.

**Training,validation and testing**: No new unified train/validation/test dataset or common rerun is reported.

**Generalization and leakage controls**: The survey distinguishes transfer, teacher reliability and competing explanations, but does not independently audit contamination in every cited experiment.

**Metrics and baselines**: Metrics and baselines belong to the individual cited papers; they do not form a common leaderboard.

**Budget**: No original training hardware or experimental compute budget applies; the paper discusses teacher preparation, rollout and supervision costs conceptually.

**Version and dates**: First arXiv submission: 2026-04-01; scientific protocol version: arXiv 2604.00626v5, revised 2026-10-21. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: Not reported.

- [Paper's dataset and protocol description](https://arxiv.org/abs/2604.00626v5) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## RLSD

**Self-Distilled RLVR**

[Paper](https://arxiv.org/abs/2604.03128v2) · [PDF](https://arxiv.org/pdf/2604.03128v2) · [Formal](https://neurips.cc/virtual/2026/poster/152431) · [Code](https://github.com/iie-ycx/RLSD)

**Task**: Assign multimodal reasoning credit without directly imitating leaked privileged information.

**Inputs and outputs**: Image/question inputs produce reasoning answers; answer-conditioned teacher probabilities reweight environment-reward advantages.

**Teacher,student and feedback**: Qwen3-VL-8B-Instruct supplies both roles; RLSD needs final answers, while the OPSD baseline receives verified Qwen3-VL-235B-A22B-Thinking traces.

**Sources and annotation**: MMFineReason-123K derives from 1.8M examples by model-failure filtering; five external multimodal benchmarks provide evaluation labels.

**Training,validation and testing**: The training subset and MMMU/MathVista/MathVision/ZeroBench/WeMath evaluations are distinguished; exact validation split and checkpoint selection are not established in the setup.

**Generalization and leakage controls**: Privileged-answer leakage is explicitly studied, but avoiding its direct gradient direction does not establish absence of dataset or pretraining contamination.

**Metrics and baselines**: Accuracy (%) is reported for five benchmarks against Base, GRPO, OPSD, SDPO and GRPO+OPSD; learning rates and privileged context differ across methods.

**Budget**: Batch 256 uses eight rollouts at temperature 1, with 4,096-token prompt/response limits; teacher synchronization is every ten steps and λ decays from 0.5 to zero over 50 steps.

**Version and dates**: First arXiv submission: 2026-04-03; scientific protocol version: arXiv 2604.03128v2, revised 2026-04-08. Preprint dates do not establish conference acceptance or proceedings publication dates. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 123000 approximately examples (training; MMFineReason difficult subset); 4 rollouts per filtering example (difficulty annotation; all fail under Qwen3-VL-4B-Thinking); 32 H200 140GB GPUs (hardware; four nodes of eight GPUs)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2604.03128v2) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## Rethinking OPD

**Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe**

[Paper](https://arxiv.org/abs/2604.13016v2) · [PDF](https://arxiv.org/pdf/2604.13016v2) · [Code](https://github.com/Thinking-Space/Rethinking-OPD)

**Task**: Diagnose which teacher distributions are learnable by an on-policy student.

**Inputs and outputs**: Mathematics prompts produce solutions; teachers score student prefixes while overlap and entropy diagnostics track compatibility.

**Teacher,student and feedback**: A Qwen3-1.7B-Base student compares Qwen3-4B non-thinking and a GRPO-trained 4B teacher, with other reasoning-family comparisons.

**Sources and annotation**: DAPO prompts overlap the teacher's RL training source; the matched DeepMath comparison removes exact question matches and semantic neighbors with cosine similarity at least 0.6.

**Training,validation and testing**: AIME24/25 and AMC23 monitor avg@16; the deduplicated prompt comparison controls teacher post-training overlap, not all benchmark or pretraining overlap.

**Generalization and leakage controls**: DeepMath deduplication uses all-mpnet-base-v2 embeddings and top-1 FAISS neighbors; the thresholded procedure does not prove complete semantic independence.

**Metrics and baselines**: Compare teacher choices, pure OPD and cold-start-plus-OPD using avg@16 and token-overlap diagnostics; higher teacher benchmark accuracy need not yield better student gains.

**Budget**: Default training uses batch 64, four rollouts, student top-16 and response limit 7,168; evaluation uses temperature 0.7/top-p 0.95 and length 31,744. Cold-start SFT adds a separate budget.

**Version and dates**: First arXiv submission: 2026-04-14; scientific protocol version: arXiv 2604.13016v2, revised 2026-04-15. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 16 responses per question (evaluation; avg@16); 200000 teacher trajectories (optional cold-start SFT; additional offline stage)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2604.13016v2) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/thunlp/OPD) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## AOPD

**Asymmetric On-Policy Distillation: Bridging Exploitation and Imitation at the Token Level**

[Paper](https://arxiv.org/abs/2605.06387v4) · [PDF](https://arxiv.org/pdf/2605.06387v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.238/) · [Code](https://github.com/stargazer319/AOPD)

**Task**: Distill mathematics and then acquire tool-use skills while retaining mathematics.

**Inputs and outputs**: A problem or tool request produces reasoning or API calls; teacher distributions guide different probability-gap regions.

**Teacher,student and feedback**: Qwen3-32B→8B-Base and Qwen3-8B→4B-Base use top-32 teacher support after OpenThoughts warm-up.

**Sources and annotation**: OpenThoughts supplies warm-up traces, DeepMath supplies distillation prompts and ToolAlpaca supplies continual-learning requests and test tasks.

**Training,validation and testing**: Evaluate AIME24/25 and HMMT25-Feb, then ToolAlpaca test success and mathematics retention; exact training counts and validation selection are not specified in this setup.

**Generalization and leakage controls**: Warm-up strength changes the starting student; tool adaptation and retained mathematics should be interpreted jointly, with benchmark contamination unresolved.

**Metrics and baselines**: Compare SeqKD, OPD, GKD and ExOPD using pass@1/pass@4 and tool-call success; these metrics are not interchangeable.

**Budget**: Batch 512, learning rate 1e-5 and training limit 12,288 use 16 training plus eight teacher-serving A100s. Evaluation uses temperature 0.6/top-p 0.95/top-k 20 and 32,768 tokens.

**Version and dates**: First arXiv submission: 2026-05-07; scientific protocol version: arXiv 2605.06387v4, revised 2026-08-30. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 3000 SFT steps (strong warm-up; weaker setting uses 1000 steps); 16 A100-80GB GPUs (student training; additional teacher serving uses 8 GPUs)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2605.06387v4) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/stargazer319/AOPD) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## vOPD

**KL for a KL: On-Policy Distillation with Control Variate Baseline**

[Paper](https://arxiv.org/abs/2605.07865v2) · [PDF](https://arxiv.org/pdf/2605.07865v2) · [Formal](https://neurips.cc/virtual/2026/poster/149290) · [Code](https://github.com/holi-lab/vOPD)

**Task**: Reduce sampled OPD gradient variance in mathematics, science and instruction following.

**Inputs and outputs**: A task prompt produces an answer; a frozen teacher provides log-probabilities and a state-only control-variate baseline.

**Teacher,student and feedback**: The primary Qwen3-1.7B teacher distills to its same-size base student; LoRA updates use top-20 or full-vocabulary baseline variants.

**Sources and annotation**: Science uses SciKnowEval chemistry; instruction training uses RLVR-IFeval, with separate IFEval evaluation.

**Training,validation and testing**: Science uses 75/5/20 train/validation/test and also evaluates GPQA-Diamond; exact split/selection counts for all other domains are not established.

**Generalization and leakage controls**: Out-of-domain science evaluation complements in-domain tests, but teacher benchmark exposure and cross-source duplication are not ruled out.

**Metrics and baselines**: Report avg@n and pass@n with n=8 for MATH500/Minerva and n=32 for AMC23/AIME24/25; science and instruction tests use avg@8 against OPD variants.

**Budget**: Training/evaluation limits are 2,048/4,096 tokens at temperatures 1/0.6; LoRA uses batch 64. Science can run ten epochs rather than the single mathematics epoch; full hardware cost is unspecified.

**Version and dates**: First arXiv submission: 2026-05-08; scientific protocol version: arXiv 2605.07865v2, revised 2026-11-04. Preprint dates do not establish conference acceptance or proceedings publication dates. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 14000 English mathematics prompts (training; DAPO subset, one epoch); 1890 chemistry examples (training; science setting, up to 10 epochs)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2605.07865v2) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/holi-lab/vOPD) · Author resource entry; access terms not specified by the article · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/allenai/RLVR-IFeval) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## DAgger

**A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning**

[Paper](https://arxiv.org/abs/1011.0686v3) · [PDF](https://arxiv.org/pdf/1011.0686v3) · [Formal](https://proceedings.mlr.press/v15/ross11a.html)

**Task**: Interactive imitation and sequential structured prediction, foundational to learner-state supervision.

**Inputs and outputs**: Game-image features produce steering/buttons; handwritten character images plus prior predicted letters produce the next character.

**Teacher,student and feedback**: A human expert supplies actions on learner-visited states; aggregated data train linear policies/SVMs rather than an LLM token teacher.

**Sources and annotation**: Racing uses human joystick labels; handwriting reuses the Taskar corpus with character labels and previous-character features.

**Training,validation and testing**: Handwriting rotates ten folds, training on nine and testing on one. Racing uses Star Track; Mario evaluates random difficulty-1 stages rather than a reported fixed held-out corpus.

**Generalization and leakage controls**: DAgger's guarantee depends on learner-state coverage and no-regret assumptions; this is not evidence of modern LLM benchmark generalization.

**Metrics and baselines**: Compare DAgger, SMILe, SEARN and supervised baselines with falls/lap, Mario distance and character accuracy; game curves show 95% confidence intervals.

**Budget**: Racing and Mario use 20 collection rounds; Mario allows 60 seconds per stage. Modern GPU-hours or teacher-model budgets are not applicable or reported.

**Version and dates**: First arXiv submission: 2010-11-02; scientific protocol version: arXiv 1011.0686v3, revised 2011-03-16. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 1000 approximately samples per racing lap (collection; one lap per round, 20 rounds); 5000 Mario samples per round (collection; 20 rounds); 6600 approximately words (handwriting corpus; over 52000 characters)

- [Paper's dataset and protocol description](https://arxiv.org/abs/1011.0686v3) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## MiniLLM

**MiniLLM: On-Policy Distillation of Large Language Models**

[Paper](https://arxiv.org/abs/2306.08543v6) · [PDF](https://arxiv.org/pdf/2306.08543v6) · [Formal](https://openreview.net/notes/edits/attachment?id=3WaZmFp0Sq&name=pdf) · [Code](https://github.com/microsoft/LMOps/tree/main/minillm)

**Task**: White-box instruction-response distillation.

**Inputs and outputs**: Human instructions produce textual responses; teacher log-probabilities and auxiliary pretraining text guide the student.

**Teacher,student and feedback**: GPT-2/OPT/LLaMA pairs span 120M–13B; teacher-mixed sampling uses α=0.2 rather than purely student-generated histories.

**Sources and annotation**: Dolly contains human-written instruction-response pairs; OpenWebText supports GPT-2 auxiliary training and the RoBERTa corpus supports other families.

**Training,validation and testing**: Overlength examples are filtered before random splitting; validation ROUGE-L chooses hyperparameters and checkpoints.

**Generalization and leakage controls**: External instruction sets test transfer, but teacher/pretraining overlap remains unknown; five generation seeds are not five training replications.

**Metrics and baselines**: ROUGE-L, output length and GPT-4 aggregate score ratios compare MiniLLM with SFT/KD/SeqKD; score ratios are not win rates.

**Budget**: Baseline searches use batch 32/64 and 20 epochs below 1.3B or ten epochs otherwise. Teacher scoring, PPO and auxiliary pretraining contribute additional costs beyond sampled-token counts.

**Version and dates**: First arXiv submission: 2023-06-14; scientific protocol version: arXiv 2306.08543v6, revised 2026-01-31. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 12500 approximately training pairs (training; filtered Dolly-15K); 1000 examples (validation; random split); 500 examples (test; random split)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2306.08543v6) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/microsoft/LMOps/tree/main/minillm) · Author resource entry; access terms not specified by the article · not established
- [Original author/data source cited by the paper](https://github.com/databrickslabs/dolly/tree/master) · Original source entry · Downstream reuse terms not established by the paper
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## GKD

**On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes**

[Paper](https://arxiv.org/abs/2306.13649v3) · [PDF](https://arxiv.org/pdf/2306.13649v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5be69a584901a26c521c2b51e40a4c20-Abstract-Conference.html)

**Task**: Distill summarization, translation and arithmetic reasoning from student-generated mistakes.

**Inputs and outputs**: News articles produce summaries, English produces German, and word problems produce calculator-assisted answers.

**Teacher,student and feedback**: Fine-tuned T5-XL teaches T5-small/base/large using a tunable mixture of student and offline trajectories.

**Sources and annotation**: XSum uses human summaries, WMT14 reference translations and GSM8K worked answers; task-SFT precedes distillation.

**Training,validation and testing**: XSum ROUGE-2 and WMT14 BLEU use validation splits; GSM8K reports test accuracy. Validation scores should not be relabeled as blind test scores.

**Generalization and leakage controls**: Calculator assistance and task-SFT affect comparability; the data-efficiency claim concerns distillation prompts, not zero prior supervised training.

**Metrics and baselines**: Compare supervised KD, ImitKD and GKD with ROUGE-2/BLEU/final-answer accuracy, keeping task metrics separate.

**Budget**: GSM8K uses 40,000 steps, batch 32 and output length 320; exact hardware and complete task-SFT cost are not established here.

**Version and dates**: First arXiv submission: 2023-06-23; scientific protocol version: arXiv 2306.13649v3, revised 2024-01-17. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 1000 XSum prompts (data-scaling subset; 0.5% of training set); 10000 XSum prompts (data-scaling subset; 5% of training set); 50000 XSum prompts (data-scaling subset; 25% of training set)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2306.13649v3) · Article entry · CC BY 4.0
- [Dataset repository cited by the paper](https://huggingface.co/datasets/conceptofmind/flan2021_submix_original) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## Many Faces of OPD

**The Many Faces of On-Policy Distillation: Pitfalls, Mechanisms, and Fixes**

[Paper](https://arxiv.org/abs/2605.11182v2) · [PDF](https://arxiv.org/pdf/2605.11182v2) · [Formal](https://neurips.cc/virtual/2026/poster/153073)

**Task**: Diagnose OPD/OPSD failure mechanisms and stabilization.

**Inputs and outputs**: Questions produce student reasoning; teacher probabilities vary with privileged answers, full solutions or system prompts.

**Teacher,student and feedback**: Qwen3-1.7B uses an initial-checkpoint privileged teacher for OPSD, while external/RL-trained teachers provide additional comparisons.

**Sources and annotation**: OpenThoughts mathematics is filtered to English problems with verifiable boxed answers; alignment/system-prompt experiments use separate datasets.

**Training,validation and testing**: MATH500/AIME24/25 track training dynamics; exact selected-example counts and an independent checkpoint-selection split are not established.

**Generalization and leakage controls**: Privileged-context mismatch and evaluation truncation can mimic capability changes; larger validation generation budgets can change apparent accuracy.

**Metrics and baselines**: Compare normalized/unnormalized top-K objectives, stop-gradient variants and teacher choices; teacher standalone accuracy and continuation accuracy are distinct.

**Budget**: Defaults use one rollout, top-20 reverse KL, batch 64 and length 4,096; results depend on the separately specified validation length.

**Version and dates**: First arXiv submission: 2026-05-11; scientific protocol version: arXiv 2605.11182v2, revised 2026-05-24. Preprint dates do not establish conference acceptance or proceedings publication dates. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Archived arXiv article metadata indicates CC BY-NC-SA 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 10 RTX PRO 6000 Blackwell GPUs (hardware; experimental server)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2605.11182v2) · Article entry · CC BY-NC-SA 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by-nc-sa/4.0/) · License notice · CC BY-NC-SA 4.0

## AntiSD

**Anti-Self-Distillation for Reasoning RL via Pointwise Mutual Information**

[Paper](https://arxiv.org/abs/2605.11609v1) · [PDF](https://arxiv.org/pdf/2605.11609v1) · [Formal](https://neurips.cc/virtual/2026/poster/149938) · [Code](https://github.com/FloyedShen/AntiSD)

**Task**: Improve reasoning RL by gated anti-self-distillation.

**Inputs and outputs**: Mathematics prompts produce reasoning; privileged context combines a verified solution and binary correctness feedback.

**Teacher,student and feedback**: Five Qwen3/Olmo3 models of 4B–30B compare base, GRPO, default self-distillation and AntiSD; a successful group solution is used when available, otherwise a dataset solution.

**Sources and annotation**: DAPO provides mathematical problems and fallback solutions; task verifiers establish correctness rather than teacher confidence alone.

**Training,validation and testing**: AIME24/25/26, HMMT25 and Minerva are held-out evaluations; exact internal validation and checkpoint-selection counts are not established.

**Generalization and leakage controls**: Environment rewards remain necessary, and privileged verified answers are training information; contamination of teacher pretraining is not excluded.

**Metrics and baselines**: AIME/HMMT use avg@32 and Minerva avg@4; the fivefold claim is steps to GRPO's best score, not total-cost acceleration.

**Budget**: Five warm-up steps calibrate the gate at 0.93 times median teacher entropy, reopening at the warm-up level; this differs from released sampled-perplexity gating.

**Version and dates**: First arXiv submission: 2026-05-12; scientific protocol version: arXiv 2605.11609v1, revised 2026-05-12. Preprint dates do not establish conference acceptance or proceedings publication dates. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 200 on-policy steps (training; DAPO-Math-17K); 32 questions per batch (training; eight rollouts per question)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2605.11609v1) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/FloyedShen/AntiSD) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## OmniOPD

**OmniOPD: Logit-Free On-Policy Distillation via Speculative Verification**

[Paper](https://arxiv.org/abs/2606.01476v2) · [PDF](https://arxiv.org/pdf/2606.01476v2)

**Task**: Distill reasoning from black-box teacher text continuations.

**Inputs and outputs**: Student reasoning chunks are compared with teacher continuations; edit-distance similarity supplies a smoothed proxy rather than verified correctness.

**Teacher,student and feedback**: Qwen3-1.7B/4B students use open or API teachers without teacher logits; unaudited tokens are anchored to a frozen reference.

**Sources and annotation**: DAPO trains mathematics; the PRIME-RL compilation supplies competitive programming sources with their reference tests.

**Training,validation and testing**: Mathematics uses external benchmarks; coding evaluates 100 randomly selected validation instances per category, not a separately asserted final test set.

**Generalization and leakage controls**: Similarity is not a correctness oracle; API-teacher exposure and source overlap are unresolved. Sixteen trials describe evaluation sampling, not repeated training.

**Metrics and baselines**: Pass@1 averages 16 trials against SFT and a balanced 0.5-forward/0.5-reverse-KL OPD baseline; code performance is not uniformly superior.

**Budget**: One epoch uses learning rate 1e-6, per-device batch two and 20K/32K training/evaluation limits; API-teacher comparisons cap training at 50 steps. Table 8 costs are model-based, not measured total fees.

**Version and dates**: First arXiv submission: 2026-05-31; scientific protocol version: arXiv 2606.01476v2, revised 2026-06-11. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 100 validation problems per code category (evaluation; APPS/CodeContests/TACO/Codeforces); 10 chunks per trajectory (teacher audit; 50 tokens and 10 teacher continuations per chunk)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2606.01476v2) · Article entry · CC BY 4.0
- [Dataset repository cited by the paper](https://huggingface.co/datasets/open-r1/codeforces) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## OPID

**OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning**

[Paper](https://arxiv.org/abs/2606.26790v1) · [PDF](https://arxiv.org/pdf/2606.26790v1) · [Code](https://github.com/jinyangwu/OPID)

**Task**: Internalize hindsight skills for long-horizon household, shopping and search agents.

**Inputs and outputs**: Task/observation histories produce actions or search answers; extracted episode/step skills condition teacher rescoring of the same response.

**Teacher,student and feedback**: Qwen2.5-3B/7B and Qwen3-1.7B combine outcome rewards with skill-derived token advantages; the analyzer incurs extra LLM calls.

**Sources and annotation**: ALFWorld uses six household task types; WebShop uses purchase constraints; search QA aggregates NQ, TriviaQA, PopQA, HotpotQA, 2Wiki, MuSiQue and Bamboogle.

**Training,validation and testing**: WebShop evaluates 128 test tasks; starred baselines retain skill prompts at validation while OPID does not. Other exact split counts are not established.

**Generalization and leakage controls**: Training-time skill conditioning differs from deployment inputs; analyzer errors and retrieval-service dependence can change effective supervision coverage.

**Metrics and baselines**: ALFWorld success, search accuracy and WebShop score/success are distinct; compare outcome-only GRPO and skill-assisted baselines separately.

**Budget**: ALFWorld/WebShop batch 16 and search batch 128 use eight rollouts, response length 512 and environment limits 30/15/4; skill coefficient is 0.001.

**Version and dates**: First arXiv submission: 2026-06-25; scientific protocol version: arXiv 2606.26790v1, revised 2026-06-25. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 150 updates (training; all environments); 128 WebShop test tasks (evaluation; standard task subset)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2606.26790v1) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/jinyangwu/OPID/tree/main) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## Purified OPSD

**Purified OPSD: On-Policy Self-Distillation Without Losing How to Think**

[Paper](https://arxiv.org/abs/2607.02234v1) · [PDF](https://arxiv.org/pdf/2607.02234v1)

**Task**: Preserve reasoning behavior while self-distilling reference solutions.

**Inputs and outputs**: A problem produces reasoning; teacher views with question+reference, reference only and question only construct a purified target.

**Teacher,student and feedback**: Qwen3-8B/4B, R1-Distill-Qwen-7B and OLMo-7B-Thinking use frozen-base conditional views and LoRA students.

**Sources and annotation**: Both corpora include reference solutions as privileged context; mathematical gold answers grade AIME24/25 and HMMT25.

**Training,validation and testing**: The best benchmark accuracy among checkpoints evaluated every 50 steps is reported; no distinct validation-only selection split is established.

**Generalization and leakage controls**: Reference access and benchmark-based peak selection limit unqualified generalization claims; reflection markers are behavioral proxies.

**Metrics and baselines**: Twelve-run averages compare Base, standard-JSD OPSD and PMI-target OPSD; marker counts do not establish reasoning correctness.

**Budget**: LoRA rank 64, batch 32, learning rate 5e-6 and 1,024-token rollouts require three frozen-teacher views plus the student; hardware/time are unspecified.

**Version and dates**: First arXiv submission: 2026-07-02; scientific protocol version: arXiv 2607.02234v1, revised 2026-07-02. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 10000 examples (training option; DASD-10K); 20000 examples (training option; Math-CoT-20K); 200 maximum steps (training; evaluate every 50 steps)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2607.02234v1) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## CARE-OPD

**Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents**

[Paper](https://arxiv.org/abs/2611.34756v1) · [PDF](https://arxiv.org/pdf/2611.34756v1)

**Task**: Efficient long-horizon software engineering and deep-research OPD.

**Inputs and outputs**: Stored interaction prefixes produce fresh current-student responses; task completion or answer verification supplies collection/selection evidence.

**Teacher,student and feedback**: Qwen3.5-9B→27B and Qwen3-8B→Coder-30B-A3B pairs use teacher confidence and post-execution evidence; selection evidence is excluded from student input.

**Sources and annotation**: Public source trajectories are discarded, retaining only queries/reference answers; DeepSeek-V4-Flash checks current-web answerability after NFKC/case/whitespace deduplication.

**Training,validation and testing**: SWE-Gym training/100-task validation precedes SWE-bench Verified testing; BrowseComp-Plus evaluates deep research with Qwen3-Embedding-8B retrieval and gpt-oss-20b judging.

**Generalization and leakage controls**: Current responses are on-policy but stored histories remain off-policy; confidence and source-reference agreement do not prove correctness or complete benchmark decontamination.

**Metrics and baselines**: Three-seed means±sample SD report SWE success and research answer accuracy; replay is compared with fully online and random-turn OPD.

**Budget**: Sixty updates use four GPU nodes: one teacher, two rollout and one update node, totaling 32 H200s. Collection/filtering enter reported time/action comparisons; external screening cost remains separate.

**Version and dates**: First arXiv submission: 2026-11-25; scientific protocol version: arXiv 2611.34756v1, revised 2026-11-25. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 75372 deduplicated queries (research candidate pool; five public sources); 16855 filtered tasks (research training; answerability/evidence screening); 100 SWE-Gym tasks (validation; held-out task split)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.34756v1) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## Uni-MOPD

**Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists**

[Paper](https://arxiv.org/abs/2611.34397v1) · [PDF](https://arxiv.org/pdf/2611.34397v1) · [Code](https://github.com/AmberHeart/Uni-MOPD) · [Project](https://amberheart.github.io/Uni-MOPD/)

**Task**: Unify five multimodal specialist capabilities by merging and OPD.

**Inputs and outputs**: Multimodal domain queries produce textual responses or domain actions, supervised by the query's source-domain specialist.

**Teacher,student and feedback**: Five Qwen3-VL-30B-A3B specialists share a base but have different SFT/RL ancestors; they supervise a uniformly merged student.

**Sources and annotation**: Queries come from specialist post-training data; domain routing preserves that provenance. OCR/GUI specialists do not share identical SFT ancestry with all other specialists.

**Training,validation and testing**: Nineteen benchmarks use identical preprocessing and greedy decoding; separate split counts and validation-based selection are not established in the cited setup.

**Generalization and leakage controls**: Equal query shares do not equal token-gradient shares because the loss averages all response tokens; source/teacher pretraining overlap is unresolved.

**Metrics and baselines**: The score averages within each domain and then equally across five domains; merging/SFT starts and Open-MOPD backends are separate comparisons.

**Budget**: Fifty updates use constant learning rate 3e-6; 89 GPU-hours excludes initialization/saving and specialist preparation. Backend changes affect the reported speed ratio.

**Version and dates**: First arXiv submission: 2026-11-25; scientific protocol version: arXiv 2611.34397v1, revised 2026-11-25. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 25600 new queries (OPD training; 50 updates of 512 queries); 19 public benchmarks (evaluation; five domains); 24 H200 GPUs (hardware; main matched-budget comparison)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.34397v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## OmniMeld

**OmniMeld: Enhancing Audio-Visual Understanding via Multi-Teacher On-Policy Distillation**

[Paper](https://arxiv.org/abs/2611.33861v1) · [PDF](https://arxiv.org/pdf/2611.33861v1)

**Task**: Consolidate audio-visual understanding teachers with modality-response-guided OPD.

**Inputs and outputs**: Video/audio plus a question produces evidence, reasoning and an answer; modality-ablated teacher views guide selected token distributions.

**Teacher,student and feedback**: Four Qwen2.5-Omni-7B teachers supervise a 3B student; top-64 candidates are separately normalized and OT replaces reverse KL on 20% of selected samples.

**Sources and annotation**: Five media sources are regenerated by Qwen3.8-Omni-Flash, checked by GPT-5.6 Luna and adjudicated by Gemini 3.6 Flash; media-based correction and subset manual inspection follow.

**Training,validation and testing**: Teachers use about 5K domain examples each; two student subsets are randomly drawn from the same corpus, without an established disjointness guarantee. External audio-visual/video benchmarks supply evaluation.

**Generalization and leakage controls**: Automated consistency and media checks improve provenance but do not establish absence of benchmark overlap or correctness of every example.

**Metrics and baselines**: Accuracy on DailyOmni, OmniVideoBench, WorldSense, LVOmniBench and no-subtitle Video-MME compares SFT/MOPD/OT stages separately.

**Budget**: Student distillation uses 12 RTX PRO 5000 GPUs, batch 128 and LLM/aligner learning rates 3e-6/1e-6; 2 fps is capped at 144 frames and responses at 1,024 tokens.

**Version and dates**: First arXiv submission: 2026-11-25; scientific protocol version: arXiv 2611.33861v1, revised 2026-11-25. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 19598 examples (curated corpus; OmniMeld-20K); 2000 samples (student SFT warm-up; random corpus subset); 3840 samples (student OPD; second random corpus subset)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.33861v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## ViCARD

**ViCARD: Visual Credit Assignment with Reward-Gated Distillation for Multimodal Reasoning**

[Paper](https://arxiv.org/abs/2611.33437v1) · [PDF](https://arxiv.org/pdf/2611.33437v1)

**Task**: Improve fine-grained visual reasoning with reward-gated distillation.

**Inputs and outputs**: A full image and question produce an answer; evidence crops and reference answers condition teacher correction and verification.

**Teacher,student and feedback**: Qwen3.5-4B/9B use an EMA teacher; all-failure groups receive distribution supervision only after a separately sampled teacher answer verifies correctly.

**Sources and annotation**: Object/segmentation proposals supply boxes; Qwen3.5-397B generates crop-answerable questions and answers, retained above 0.75 consensus.

**Training,validation and testing**: All methods train one epoch on the same pool and use their best-performing checkpoint across benchmarks; a separate selection-only validation set is not established.

**Generalization and leakage controls**: Reference answers and oracle evidence regions are privileged training information; best-checkpoint reporting and generated-question consensus require caution.

**Metrics and baselines**: Six fine-grained tracks use sample-weighted Fine Avg, with four holdout tasks separate; stochastic temperature-0.7 decoding differs from STAR greedy/equal-weight Avg6.

**Budget**: The 390-update recipe uses 16 questions×eight responses, eight L40S GPUs, learning rate 5e-7 and length 1,024; EMA rate is 0.05.

**Version and dates**: First arXiv submission: 2026-11-24; scientific protocol version: arXiv 2611.33437v1, revised 2026-11-24. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 6241 regional question examples (training; common Vision-OPD pool); 32162 questions (Fine Avg denominator; six tracks weighted by question counts)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.33437v1) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## Branch and Consolidate

**Branch and Consolidate: A Unified Recipe for Multi-Teacher On-Policy Distillation**

[Paper](https://arxiv.org/abs/2611.32515v1) · [PDF](https://arxiv.org/pdf/2611.32515v1)

**Task**: Consolidate specialists while preserving and recovering domain gains.

**Inputs and outputs**: Domain prompts produce responses; domain specialists and a merged self-teacher score fresh student prefixes.

**Teacher,student and feedback**: The industrial Qwen3.6-35B-A3B setup has six specialists; the public Qwen3-4B setting has MedQA, CaseHOLD, FinQA, IFBench and τ²-Telecom specialists.

**Sources and annotation**: Public specialists branch from an OpenThoughts3-SFT student; three use task SFT and two RLVR. Industrial-domain sources are partly undisclosed.

**Training,validation and testing**: Validation selects checkpoints and lagging domains; public validation sets follow IM-MOPD. Telecom prompts are sampled randomly without error replay because next-turn answers are not directly verifiable.

**Generalization and leakage controls**: Equal update budgets do not eliminate screening, merge or specialist-training cost; validation thresholds are distinct from evaluation recovery rates.

**Metrics and baselines**: Public tool use reports pass@1 and other tasks avg@3; recovery divides aggregate gains by specialist aggregate gains, not task accuracy.

**Budget**: Public training uses learning rate 1e-6 and length 16,384; industrial consolidation uses 164 updates with 256 fresh prompts plus a ten-step refinement stage. Hardware and total screening cost remain unspecified.

**Version and dates**: First arXiv submission: 2026-11-24; scientific protocol version: arXiv 2611.32515v1, revised 2026-11-24. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 100 updates (public-setting budget; last 10% reserved for refinement); 128 prompts per update (public training; one completion each)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.32515v1) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## ELPSD

**The Teacher Is Already Inside: Self-Distilling Looped Language Models Beyond Their Last Loop**

[Paper](https://arxiv.org/abs/2611.32452v1) · [PDF](https://arxiv.org/pdf/2611.32452v1)

**Task**: Train the deployed last loop of a looped language model by extrapolated self-distillation.

**Inputs and outputs**: A mathematics problem produces last-loop reasoning; frozen first/last-loop distributions define a reward-free teacher.

**Teacher,student and feedback**: Ouro-1.4B-Thinking uses 24 layers and four loops; ELPSD needs neither external reference solutions nor outcome rewards in its objective.

**Sources and annotation**: DeepMath supplies problems; gold outcome rewards train only GRPO/RLTT baselines, while ELPSD logs them without optimizing them.

**Training,validation and testing**: All systems evaluate the step-100 checkpoint on AIME24/25/26, MATH500 and AMC23; no separate validation split is established.

**Generalization and leakage controls**: One base and one training seed limit generalization; local prefix-conditioned KL is not a full sampled-state sequence-gradient guarantee.

**Metrics and baselines**: Eight samples/question produce avg@8 and an unweighted five-task mean against Base, GRPO, RLTT and OPSD; deployment keeps four loops.

**Budget**: Each update uses 64 prompts×eight responses, learning rate 1e-6 and length 16,384 on an eight-GPU node; evaluation temperature is 0.6/top-p 0.95.

**Version and dates**: First arXiv submission: 2026-11-24; scientific protocol version: arXiv 2611.32452v1, revised 2026-11-24. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 14684 problems (training; filtered DeepMath); 630 problems (evaluation; five mathematical benchmarks); 100 updates (training and fixed checkpoint; seed 42)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.32452v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## STAR

**STAR: Counterfactual Dual-World Rollouts and Spatial Target Adaptive Reconstruction for Visual On-Policy Distillation**

[Paper](https://arxiv.org/abs/2611.32472v1) · [PDF](https://arxiv.org/pdf/2611.32472v1) · [Code](https://github.com/xiaolingdudu/STAR)

**Task**: Learn fine visual reasoning from counterfactual dual-world rollouts.

**Inputs and outputs**: Matched images with different local facts share a question but require different answers; crop and uniform-color views construct teacher targets.

**Teacher,student and feedback**: Qwen3.5-4B/9B use a fixed base teacher; attention divergence modulates detached target reconstruction.

**Sources and annotation**: Vision-OPD questions/images/boxes are edited with GPT-Image-2; gpt-6-astra checks changed answers, edit locality and preserved background.

**Training,validation and testing**: Six fine-grained benchmarks and four out-of-domain tasks are separate; checkpoints save every ten steps, but a distinct selection-validation split is not established.

**Generalization and leakage controls**: Oracle boxes, synthetic edits and external verification are privileged training resources; the timing diagnostic excludes data-generation cost.

**Metrics and baselines**: Single-generation accuracy forms equal-weight Avg6 using GPT-OSS-120B where required; this differs from ViCARD sample weighting and sampled decoding.

**Budget**: Training uses 130 steps, learning rate 2e-6, ten-step warm-up and 1,024-token rollouts; greedy non-thinking evaluation allows 8,192 tokens.

**Version and dates**: First arXiv submission: 2026-11-24; scientific protocol version: arXiv 2611.32472v1, revised 2026-11-24. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 6176 verified image pairs (training corpus; original and counterfactual worlds); 1536 trajectories per update (rollout budget; 96 pairs × two images × eight replies); 64 H20 141GB GPUs (hardware; eight nodes)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.32472v1) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/xiaolingdudu/STAR) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## CaptionOPD

**Describe, Don't Ask: Caption-Driven On-Policy Distillation for Fine-Grained Visual Perception**

[Paper](https://arxiv.org/abs/2611.32463v1) · [PDF](https://arxiv.org/pdf/2611.32463v1)

**Task**: Fine-grained visual perception from caption-based privileged-view distillation.

**Inputs and outputs**: Images and region boxes generate general/focused captions; general captions are rescored on clean images with their first sentence masked.

**Teacher,student and feedback**: Qwen3.5-4B/9B use an EMA clear/degraded-crop teacher; no image-specific QA labels are required, but boxes remain necessary.

**Sources and annotation**: Caption prompts specify visual aspects without object-specific answers; region-size groups receive one/two/three general captions with distinct remaining focused prompts.

**Training,validation and testing**: The same Vision-OPD images/regions and eight-rollout budget are used across baselines; eight fine-grained benchmarks and a separate eight-task 9B broader suite evaluate transfer. No selection-validation split is established.

**Generalization and leakage controls**: Handoff reuses captions sampled with boxes under a different clean-image scoring input, so its full history is not strictly on-policy under that input.

**Metrics and baselines**: Greedy non-thinking accuracy uses identical prompts, length 4,096 and Qwen3.8-27B when an LLM judge is required; MME-RW-Lite differs from full MME tracks.

**Budget**: Full-parameter training runs one epoch at learning rate 2e-6 and global batch 768; hardware and complete crop-teacher compute are not established in these pages.

**Version and dates**: First arXiv submission: 2026-11-24; scientific protocol version: arXiv 2611.32463v1, revised 2026-11-24. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 6241 image-region pairs (training source; Vision-OPD-6K); 49928 prompt instances (training; eight per region); 11 caption templates (prompt pool; one general plus ten focused)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2611.32463v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## Veto

**Stable On-Policy Distillation through Adaptive Target Reformulation**

[Paper](https://arxiv.org/abs/2601.07155v3) · [PDF](https://arxiv.org/pdf/2601.07155v3) · [Formal](https://aclanthology.org/2026.findings-acl.2094/) · [Code](https://github.com/jjun-0824/Veto)

**Task**: Stabilize on-policy mathematics, coding and summarization distillation.

**Inputs and outputs**: Questions, code prompts or dialogues produce answers/programs/summaries; a geometric teacher–student target supervises student prefixes.

**Teacher,student and feedback**: Task-SFT Qwen2-7B-Instruct teaches Qwen2-0.5B-Instruct; main experiments use forward KL, with separate Gemma and reverse-KL studies.

**Sources and annotation**: GSM8K, HumanEval and DialogSum provide task supervision/evaluation; teacher task-SFT precedes student distillation.

**Training,validation and testing**: β is selected by grid search and decayed linearly; exact selection split sizes are not established in the setup.

**Generalization and leakage controls**: Teacher task-SFT and β tuning are additional supervision; results do not independently exclude teacher/pretraining benchmark exposure.

**Metrics and baselines**: GSM8K accuracy, HumanEval pass@1/10 and GPT-4o-mini DialogSum preference win rate compare standard KD and Veto; metrics are task-specific.

**Budget**: Learning rate 1e-5, warm-up 0.1 and dropout 0.1 apply to the three-epoch runs; teacher preparation and tuning cost are not included in a proven total-compute saving.

**Version and dates**: First arXiv submission: 2026-01-12; scientific protocol version: arXiv 2601.07155v3, revised 2026-07-11. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 3 epochs (training; main experiments); 2 H100-80GB GPUs (hardware; main experiments)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.07155v3) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/jjun-0824/Veto) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## ORBIT

**ORBIT: On-policy Exploration-Exploitation for Controllable Multi-Budget Reasoning**

[Paper](https://arxiv.org/abs/2601.08310v2) · [PDF](https://arxiv.org/pdf/2601.08310v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.36/)

**Task**: Learn controllable deployment reasoning budgets through expert RL and OPD consolidation.

**Inputs and outputs**: A problem plus a budget-mode prompt produces a reasoning answer with mode-dependent length.

**Teacher,student and feedback**: Four RL-trained budget experts are merged and routed into one student; mathematics correctness supplies exploration rewards.

**Sources and annotation**: DeepSeek-Distill-Qwen-1.5B uses DAPO; Qwen3-4B-Thinking and Nemotron-7B use Polaris, with different expert budget ladders.

**Training,validation and testing**: External AIME24/25, BeyondAIME, GPQA-Diamond and MMLU-Pro evaluate modes; exact validation/checkpoint-selection splits are not established.

**Generalization and leakage controls**: Modes describe deployment tradeoffs rather than independent training-cost savings; expert preparation and possible teacher benchmark exposure remain relevant.

**Metrics and baselines**: AIME avg@32, BeyondAIME/GPQA avg@8, MMLU-Pro avg@1 and average output K-tokens are separate; avg@32 is not pass@32.

**Budget**: Exploration uses batch 256, rejection pool 512 and eight rollouts at learning rate 1e-6; consolidation uses batch 1,024, one completion and KL coefficient 1. Total RL/merge/OPD hardware cost is unspecified.

**Version and dates**: First arXiv submission: 2026-01-13; scientific protocol version: arXiv 2601.08310v2, revised 2026-04-16. Preprint dates do not establish conference acceptance or proceedings publication dates. Official publisher proceedings: EMNLP 2026 Findings,2026-10; scientific fields retain the listed read revision.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 4 budget modes (deployment control; Low/Mid/High/Xhigh); 17000 approximately DAPO problems (1.5B training source; DAPO-Math-17K); 53000 approximately Polaris problems (4B/7B training source; Polaris-53K)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.08310v2) · Article entry · arXiv non-exclusive distribution license
- [Dataset repository cited by the paper](https://%5Bhttps://huggingface.co/datasets/ByteDance-Seed/BeyondAIME%5D(https://huggingface.co/datasets/ByteDance-Seed/BeyondAIME)) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## DASD

**Distribution-Aligned Sequence Distillation for Superior Long-CoT Reasoning**

[Paper](https://arxiv.org/abs/2601.09088v1) · [PDF](https://arxiv.org/pdf/2601.09088v1) · [Project](https://github.com/D2I-ai/dasd-thinking)

**Task**: Offline sequence distillation for long-chain reasoning across mathematics, code, science and instructions.

**Inputs and outputs**: Public questions produce teacher traces; a final fixed dataset appends teacher continuations to truncated older-student prefixes.

**Teacher,student and feedback**: gpt-oss-120B teaches Qwen3-4B-Instruct-2507 using low/high-temperature responses and divergence-aware filtering.

**Sources and annotation**: Sources include AceReason/NuminaMath/AoPS, OpenCodeReasoning, OpenScience and AM-DeepSeek-R1-Distilled-1.4M. Filtering removes overlength, tool-call, malformed and repetitive responses.

**Training,validation and testing**: AIME24/25, LCBv5/v6 and GPQA-Diamond evaluate the final model; a separate tuning split and complete decontamination protocol are not established.

**Generalization and leakage controls**: Student tokens in fixed mixed data do not make subsequent SFT live on-policy; teacher sampling/filtering costs and extremely long test budgets affect comparisons.

**Metrics and baselines**: Sixty-four sampled answers per question estimate average accuracy, with stagewise gains and final scores distinguished.

**Budget**: The first stages use six epochs, batch 64 and 64K packing/ZeRO3; evaluation permits 102,400 AIME or 81,920 LCB/GPQA tokens. Total teacher-generation/hardware cost is unspecified.

**Version and dates**: First arXiv submission: 2026-01-14; scientific protocol version: arXiv 2601.09088v1, revised 2026-01-14. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 105000 low-temperature examples (training stage; first stage); 330000 high-temperature examples (training stage; second stage); 12700 mixed-policy examples (final stage; distinct from 7700-example ablation)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.09088v1) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/D2I-ai/dasd-thinking) · Author resource entry; access terms not specified by the article · not established
- [Dataset repository cited by the paper](https://%5Bhttps://huggingface.co/datasets/nvidia/OpenScience%5D(https://huggingface.co/datasets/nvidia/OpenScience)) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## CORD

**CORD: Bridging the Audio-Text Reasoning Gap via Weighted On-policy Cross-modal Distillation**

[Paper](https://arxiv.org/abs/2601.16547v1) · [PDF](https://arxiv.org/pdf/2601.16547v1) · [Formal](https://aclanthology.org/2026.findings-acl.1581/)

**Task**: Transfer text-conditioned reasoning to audio-conditioned answers.

**Inputs and outputs**: Spoken mathematical questions produce text answers; the text view of the same question serves as privileged teacher input.

**Teacher,student and feedback**: Qwen2-Audio-7B-Instruct and Step-Audio2-mini self-distill across modalities, with a learned consistency judge supplying sequence feedback.

**Sources and annotation**: Synthetic speech preserves the source text semantics; the judge is distilled from proprietary-model outputs rather than being an independently calibrated truth oracle.

**Training,validation and testing**: MMSU/OBQA/GSM8K and MMAU evaluate transfer; exact internal validation split and checkpoint selection are not established.

**Generalization and leakage controls**: Paired synthetic audio does not establish robustness to naturally noisy speech; text-answer consistency can inherit teacher mistakes.

**Metrics and baselines**: Audio accuracy and the mean gap relative to fixed base-text accuracy are separate; the AVG gap is lower-is-better, not mean accuracy.

**Budget**: AdamW uses learning rate 3e-5 and output limit 200; GRPO groups four at temperature 1.5, while CORD sampling uses temperature 1. The full Table 3 recipe runs 3,000 steps; hardware/total cost is unspecified.

**Version and dates**: First arXiv submission: 2026-01-23; scientific protocol version: arXiv 2601.16547v1, revised 2026-01-23. Preprint dates do not establish conference acceptance or proceedings publication dates. Official publisher proceedings: ACL 2026 Findings,2026-07; scientific fields retain the listed read revision.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 80000 text-audio pairs (training; NuminaMath texts synthesized with Kokoro)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2601.16547v1) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## DAIL (offline control)

**Making Expert Reasoning Learnable with Self-Distillation**

[Paper](https://arxiv.org/abs/2602.02405v2) · [PDF](https://arxiv.org/pdf/2602.02405v2) · [Formal](https://proceedings.mlr.press/v306/mendes26b.html) · [Code](https://github.com/ethanm88/DAIL)

**Task**: Make expert mathematical reasoning learnable through offline self-distillation.

**Inputs and outputs**: A question plus expert solution generates expanded teacher traces offline; the student later learns from those fixed traces.

**Teacher,student and feedback**: Qwen2.5-7B uses e1-verifiable and Qwen3-8B/14B uses e1-proof; positive/negative reference views discourage rationalization shortcuts.

**Sources and annotation**: Verifiable solutions come from AoPS; the authors explicitly report permission to use and release the Evan Chen e1-proof dataset. This permission does not specify a standard downstream reuse license for users.

**Training,validation and testing**: γ and reasoning-model epochs are tuned on 100 separate AIME problems using pass@128 with smaller-k tie breaks; evaluation spans AIME24/25, BeyondAIME, IMO-AnswerBench and GPQA.

**Generalization and leakage controls**: Main training is explicitly offline; the exploratory online variant converges slowly. The v2 final-answer forcing prompt reduces nonresponses and changes the evaluation protocol.

**Metrics and baselines**: Pass@k from 128 samples measures search coverage, not pass@1; gains at large k can coexist with lower single-sample accuracy.

**Budget**: Four A40s use LoRA32, effective batch four and learning rate 2e-4 for five non-reasoning or three reasoning epochs. Converted H100-hour estimates exclude trace generation.

**Version and dates**: First arXiv submission: 2026-02-02; scientific protocol version: arXiv 2602.02405v2, revised 2026-06-03. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 417 verifiable problems (training option; AIME1985–2023 unsolved in 32 student attempts); 669 proof problems (training option; e1-proof); 100 AIME problems (validation tuning; next-most-challenging problems)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.02405v2) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/ethanm88/DAIL) · Author resource entry; access terms not specified by the article · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/emendes3/e1-proof) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/gneubig/aime-1983-2024) · Repository entry; item-specific access terms not established · not established
- [Original author/data source cited by the paper](https://web.evanchen.cc/problems.html) · Original source entry · Downstream reuse terms not established by the paper
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## π-Distill / PI-OPSD

**Privileged Information Distillation for Language Models**

[Paper](https://arxiv.org/abs/2602.04942v3) · [PDF](https://arxiv.org/pdf/2602.04942v3) · [Formal](https://proceedings.mlr.press/v306/penaloza26a.html)

**Task**: Distill privileged action information for multi-turn tool-using agents.

**Inputs and outputs**: Customer/travel requests plus tool observations produce actions and responses; successful frontier-model action traces provide teacher-only context.

**Teacher,student and feedback**: Shared-parameter π-Distill uses teacher trajectories; PI-OPSD uses student trajectories plus environment rewards. PI comes from successful DeepSeek-V3.1 action traces.

**Sources and annotation**: The simulator changes from GPT-4o to Qwen-14B, transfer-to-human is removed and TravelPlanner rewards are rewritten; missing-PI cases fall back to RL.

**Training,validation and testing**: Retail training and airline holdout test domain transfer; three seeds use the best running average across three consecutive checkpoints after hyperparameter sweeps.

**Generalization and leakage controls**: Modified environments cannot be directly ranked against original leaderboards; reference action availability and checkpoint selection affect claims.

**Metrics and baselines**: Task success compares RL, SFT+RL, PI-OPSD and π-Distill; public benchmark modifications and privileged CoT/action conditions must accompany scores.

**Budget**: Two H100s use a general 25K context limit and penalties above 15K; Appendix E lists 35K exceptions. Teacher trace generation and hyperparameter sweeps are extra costs.

**Version and dates**: First arXiv submission: 2026-02-04; scientific protocol version: arXiv 2602.04942v3, revised 2026-02-16. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 500 retail tasks (training; PI available for 300 tasks); 115 retail tasks (held-out evaluation; modified τ-Bench); 50 airline tasks (out-of-domain evaluation; modified τ-Bench); 45 TravelPlanner tasks (training; 180 held-out tasks)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.04942v3) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## Prefix OPD

**Fast and Effective On-policy Distillation from Reasoning Prefixes**

[Paper](https://arxiv.org/abs/2602.15260v1) · [PDF](https://arxiv.org/pdf/2602.15260v1) · [Formal](https://aclanthology.org/2026.findings-acl.1276/)

**Task**: Reduce OPD training rollout cost by learning truncated reasoning prefixes.

**Inputs and outputs**: A problem produces an early-stopped training prefix; test-time decoding restores long answers.

**Teacher,student and feedback**: Qwen3-8B teaches Qwen3-1.7B/8B-Base; SeqKD instead uses offline QwQ-32B responses and a different data/learning-rate budget.

**Sources and annotation**: Student rollouts supply prefix states; early stopping changes training length without changing the basic teacher log-ratio signal.

**Training,validation and testing**: AIME24 is used for development/checkpoint selection and is also reported; other evaluations include AIME25, MATH500, GPQA and a 500-question MMLU-Pro subset.

**Generalization and leakage controls**: AIME24 reuse creates model-selection bias; prefix preservation does not guarantee every out-of-domain task retains accuracy.

**Metrics and baselines**: MATH/GPQA/MMLU report avg@4, AIME avg@16; estimated FLOPs and elapsed eight-GPU VM hours are distinct from accumulated GPU-hours.

**Budget**: OPD uses batch 512, four answers/question and learning rate 5e-5, under a seven-day eight-A100 cap for full 8B OPD. Evaluation is excluded from reported training hours.

**Version and dates**: First arXiv submission: 2026-02-16; scientific protocol version: arXiv 2602.15260v1, revised 2026-02-16. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 30700 questions (OPD training; OpenThoughts3 subset); 192000 examples (SeqKD comparison; matched estimated FLOPs rather than prompt count); 60 training steps (OPD/prefix variants; eight-A100 setup)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.15260v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## GATES

**GATES: Self-Distillation under Privileged Context with Consensus Gating**

[Paper](https://arxiv.org/abs/2602.20574v1) · [PDF](https://arxiv.org/pdf/2602.20574v1) · [Project](https://alexstein.app/publications/)

**Task**: Transfer document-grounded answers into a document-free student with consensus gating.

**Inputs and outputs**: The tutor sees a document/question, while the student sees the question only; both produce boxed final answers after reasoning.

**Teacher,student and feedback**: Qwen3-4B-Base fills both roles; Qwen2.5-32B generates fixed questions, and eight document-tutor attempts establish consensus without verified training truth.

**Sources and annotation**: Prefiltering requires at least 5/8 agreeing tutor answers; training gates at 4/8. Questions mentioning documents and tutor targets referring to documents are filtered.

**Training,validation and testing**: The 551/50 fixed split uses deterministic evaluation IDs and extraction/equivalence checking; held-out oracle answers are model-consensus outputs rather than independently verified labels.

**Generalization and leakage controls**: Document filtering reduces explicit context-reference leakage but consensus is not correctness; most gain comes from gated off-policy teacher trajectories.

**Metrics and baselines**: Greedy in-domain accuracy and public mathematics maj@8 are separate; compare ungated losses, teacher-SFT and different on/off-policy weights.

**Budget**: One epoch uses batch 32, learning rate 1e-6 and 512-token training responses; λ_off=1 and λ_on=0.1 make offline supervision dominant. Hardware cost is unspecified.

**Version and dates**: First arXiv submission: 2026-02-24; scientific protocol version: arXiv 2602.20574v1, revised 2026-02-24. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 551 questions (training; consensus-filtered Nemotron-CC-Math); 50 questions (held-out evaluation; fixed question IDs); 8 rollouts per role/question (teacher and student; 16 total attempts per question)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.20574v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## MTP Self-Distillation

**Multi-Token Prediction via Self-Distillation**

[Paper](https://arxiv.org/abs/2602.06019v2) · [PDF](https://arxiv.org/pdf/2602.06019v2) · [Code](https://github.com/jwkirchenbauer/mtp-lm)

**Task**: Train multi-token prediction by self-distilling a frozen next-token teacher.

**Inputs and outputs**: A fixed corpus prefix followed by masks produces a student k-token block; the teacher rescores that block autoregressively.

**Teacher,student and feedback**: Llama3.1-8B-Magpie and Qwen3-4B-Instruct-2507 use hard argmax teacher targets; adaptive inference confidence is not teacher verification.

**Sources and annotation**: MetaMathQA supplies synthetic grade-school mathematics; the online signal is local to student-proposed blocks after fixed data prefixes.

**Training,validation and testing**: GSM8K, AIME25, GPQA, BBH, IFEval and CNN-DM evaluate generation; exact training-validation split and checkpoint selection are not established.

**Generalization and leakage controls**: Local block sampling does not make all preceding states student-generated; synthetic-source overlap with GSM-style evaluation is not ruled out.

**Metrics and baselines**: GSM8K uses CoT few-shot flexible-extract accuracy with standard error; effective k, generation tokens/second and end-to-end latency are different quantities.

**Budget**: The authors describe training on four GH200s; static-k and confidence-adaptive decoding require separate throughput measurements because concurrency overhead can offset gains.

**Version and dates**: First arXiv submission: 2026-02-05; scientific protocol version: arXiv 2602.06019v2, revised 2026-04-23. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 100000 approximately optimization steps (training; random k from 2 to 16); 500000000 approximately supervised tokens (training; MetaMathQA synthetic mathematics)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.06019v2) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/jwkirchenbauer/mtp-lm) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## DDT / IDFT (offline control)

**Towards On-Policy SFT: Distribution Discriminant Theory and its Applications in LLM Training**

[Paper](https://arxiv.org/abs/2602.12222v2) · [PDF](https://arxiv.org/pdf/2602.12222v2) · [Code](https://github.com/zhangmiaosen2000/Towards-On-Policy-SFT)

**Task**: Offline distribution-aligned SFT and corrected-data generation.

**Inputs and outputs**: Answer-hinted hybrid decoding generates corrected traces before SFT; token statistics reweight fixed training examples.

**Teacher,student and feedback**: Qwen2.5 base/instruct and R1-distill students compare ordinary and hinted views; this is not live teacher matching at each student rollout update.

**Sources and annotation**: NuminaMath supports SFT-method comparisons; fixed DeepMath data supports compute-result comparisons after error-targeted hybrid decoding/filtering.

**Training,validation and testing**: Each method receives an equal-effort learning-rate search; a separate untouched selection split and exact corpus count are not established.

**Generalization and leakage controls**: Corrected-data generation and hyperparameter searches consume supervision and compute; the title alone does not establish on-policy training.

**Metrics and baselines**: Math-C, Math-G and General-R aggregate different tasks; compare SFT/DFT/EAFT, HD+SFT/IDFT and offline preference methods with their reported GPU-hour budgets.

**Budget**: For Qwen2.5-7B-Base, Table 1 lists 32.85 GPU-hours for SFT versus 214.8 for HD+IDFT; hardware type and full external generation cost are not established.

**Version and dates**: First arXiv submission: 2026-02-12; scientific protocol version: arXiv 2602.12222v2, revised 2026-03-14. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC0 1.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 16 evaluation runs (accuracy averaging; temperature 0.3)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.12222v2) · Article entry · CC0 1.0
- [Archived article license notice](http://creativecommons.org/publicdomain/zero/1.0/) · License notice · CC0 1.0

## 𝒳-KD

**𝒳-KD: General Experiential Knowledge Distillation for Large Language Models**

[Paper](https://arxiv.org/abs/2602.12674v1) · [PDF](https://arxiv.org/pdf/2602.12674v1)

**Task**: Reward-posterior-assisted summarization, translation and arithmetic distillation.

**Inputs and outputs**: Articles, English sentences or word problems produce summaries, German translations or answers; generalized X-KD mixes current-student and offline trajectories.

**Teacher,student and feedback**: Task-SFT T5-large teaches small/base students; inferred reward auxiliaries are not observations of the teacher's true training reward.

**Sources and annotation**: XSum uses human summaries, WMT14 references and GSM8K worked solutions; all white-box teachers/students receive task-SFT first.

**Training,validation and testing**: Summarization and translation report validation ROUGE/BLEU; GSM8K reports test accuracy. Data-efficiency subsets use 25/50/75/100% and proportionally reduced steps.

**Generalization and leakage controls**: Validation evaluation is not an independent test; simulated black-box Llama2 experiments do not establish commercial-API behavior.

**Metrics and baselines**: ROUGE-2, BLEU, answer accuracy and GPT-4 win/tie/loss have separate meanings; compare GKD, MiniLLM and sequence variants.

**Budget**: Distillation uses 20K/100K/10K steps by task, batch 32, output length 64 and α_on=0.5/JS β=0.5. XL teacher/student separation can require eight TITAN XPs rather than four.

**Version and dates**: First arXiv submission: 2026-02-13; scientific protocol version: arXiv 2602.12674v1, revised 2026-02-13. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 10000 WMT14 training examples (translation training; first 10K of en-de subset); 4 TITAN XP GPUs (standard hardware; large-to-small/base; XL variants can use 8)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2602.12674v1) · Article entry · CC BY 4.0
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## TSD-KD

**Explain in Your Own Words: Improving Reasoning via Token-Selective Dual Knowledge Distillation**

[Paper](https://arxiv.org/abs/2603.13260v1) · [PDF](https://arxiv.org/pdf/2603.13260v1) · [Formal](https://iclr.cc/virtual/2026/poster/10006422) · [Project](https://github.com/kmswin1/TSD-KD)

**Task**: Token-selective dual knowledge distillation for reasoning.

**Inputs and outputs**: UltraInteract prompts produce student responses; teachers rerank candidate tokens and supply selective distribution matching.

**Teacher,student and feedback**: Qwen2.5-14B→1.5B and Gemma2-9B→2B use teacher top-10 reranking, entropy-gated JSD and entropy regularization.

**Sources and annotation**: On-policy methods use student responses to UltraInteract prompts; offline baselines use teacher responses to the same prompts.

**Training,validation and testing**: Ten mathematics/science/code/instruction benchmarks evaluate transfer; exact prompt counts and independent checkpoint-selection split are not established.

**Generalization and leakage controls**: Candidate-token ranking is local, not whole-response preference supervision; the released training path remains incomplete and does not establish reproducibility.

**Metrics and baselines**: Accuracy, coding and instruction metrics compare on/off-policy KD baselines separately; entropy-selected opening prefixes differ from noncontiguous entropy-regularized positions.

**Budget**: Stated training uses batch 128, sequence 1,024 and AdamW/cosine; Qwen/Gemma learning rates are 5e-6/1e-7. Teacher scoring and judging cost are not fully established.

**Version and dates**: First arXiv submission: 2026-02-25; scientific protocol version: arXiv 2603.13260v1, revised 2026-02-25. Preprint dates do not establish conference acceptance or proceedings publication dates. Official main-conference acceptance;conference month2026-04;proceedings publication unconfirmed.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 8 A100-80GB GPUs (hardware; all experiments); 3 epochs (training; batch 128, sequence 1024)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2603.13260v1) · Article entry · CC BY 4.0
- [Author-linked code](https://github.com/kmswin1/TSD-KD) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## EOPD

**Entropy-Aware On-Policy Distillation of Language Models**

[Paper](https://arxiv.org/abs/2603.07079v3) · [PDF](https://arxiv.org/pdf/2603.07079v3) · [Formal](https://proceedings.mlr.press/v306/jin26e.html) · [Code](https://github.com/WLS04/EOPD)

**Task**: Maintain diverse teacher supervision with entropy-aware OPD.

**Inputs and outputs**: Mathematics questions produce student reasoning; teacher entropy gates additional forward-KL guidance on the same prefix.

**Teacher,student and feedback**: Non-thinking Qwen3-8B teaches 0.6B/1.7B/4B base students; student-prefix OPD and eight-rollout GRPO have different sampling/chat-template protocols.

**Sources and annotation**: MATH trains the 0.6B/1.7B students and DAPO-Math-14K trains 4B; teacher-top-16 targets are truncated supervision rather than a complete teacher vocabulary.

**Training,validation and testing**: Six mathematics benchmarks report avg@8/pass@8; exact independent validation counts and checkpoint selection are not established.

**Generalization and leakage controls**: Teacher uncertainty is a local signal, not proof of correctness; differing GRPO templates/sample counts limit attribution to the objective alone.

**Metrics and baselines**: Keep avg@8 separate from pass@8 and compare KD, GRPO, OPD and EOPD; some average-accuracy and task-specific results decline.

**Budget**: On-policy training uses learning rate 3e-6, one rollout and length 4,096 for three MATH or two DAPO epochs; extra EOPD cost is 2.16 seconds/step and 219.3 MB, not total usage.

**Version and dates**: First arXiv submission: 2026-03-07; scientific protocol version: arXiv 2603.07079v3, revised 2026-06-12. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 4 A100-80GB GPUs (hardware; all experiments); 128 questions per batch (training; minibatch 32 gives four updates)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2603.07079v3) · Article entry · arXiv non-exclusive distribution license
- [Author-linked code](https://github.com/WLS04/EOPD) · Author resource entry; access terms not specified by the article · not established
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## REOPOLD

**Scaling Reasoning Efficiently via Relaxed On-Policy Distillation**

[Paper](https://arxiv.org/abs/2603.11137v2) · [PDF](https://arxiv.org/pdf/2603.11137v2) · [Formal](https://neurips.cc/virtual/2026/poster/150064)

**Task**: Relax OPD credit assignment for mathematical, visual and tool reasoning.

**Inputs and outputs**: Problems or visual/tool histories produce answers; student entropy allocates teacher log-ratio updates and negative-tail clipping.

**Teacher,student and feedback**: SkyWork-OR1-Math-7B/Phi4 teachers, NoisyRollout VLM teachers and Pixel-Reasoner supervise separate student settings.

**Sources and annotation**: Geometry multiple-choice questions become free-form to reduce guessing; tool training uses PixelReasoner-RL, including 15K InfoVQA queries plus other sources.

**Training,validation and testing**: Math uses LUFFY training/evaluation resources; visual and tool evaluations use separate linked resources. Exact selection-validation counts are not established.

**Generalization and leakage controls**: Cross-vocabulary recovery does not establish universal transfer; hyperparameters and budgets differ across task families, and source overlap is not ruled out.

**Metrics and baselines**: Mathematics reports repeated-run means±SD, with sampling-efficiency claims separate from wall-clock speed; vision/tool metrics follow their own protocols.

**Budget**: Table 6 assigns mathematics 300/200 updates and learning rates 1e-5/3e-6 for 1.5B/7B; visual tasks use 60 and tools 40 updates. Appendix prose generically says 300 mathematics iterations, so the table-specific distinction is retained.

**Version and dates**: First arXiv submission: 2026-03-11; scientific protocol version: arXiv 2603.11137v2, revised 2026-10-27. Preprint dates do not establish conference acceptance or proceedings publication dates. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Archived arXiv article metadata indicates CC BY 4.0. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 46000 approximately mathematics examples (training; OpenR1-Math subset from LUFFY); 2100 approximately geometry examples (visual training; Geometry3K converted to free-form); 8 H100-80GB GPUs (hardware; single node)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2603.11137v2) · Article entry · CC BY 4.0
- [Dataset repository cited by the paper](https://huggingface.co/datasets/Elliott/Openr1-Math-46k-8192) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/xyliu6/geometry3k) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/xyliu6/noisyrollout_evaluation_data) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/TIGER-Lab/PixelReasoner-RL-Data) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/JasperHaozhe/InfoVQA-EvalData-PixelReasoner) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/JasperHaozhe/TallyQA-EvalData-PixelReasoner) · Repository entry; item-specific access terms not established · not established
- [Dataset repository cited by the paper](https://huggingface.co/datasets/JasperHaozhe/VStar-EvalData-PixelReasoner) · Repository entry; item-specific access terms not established · not established
- [Archived article license notice](http://creativecommons.org/licenses/by/4.0/) · License notice · CC BY 4.0

## PACED

**PACED: Distillation and On-Policy Self-Distillation at the Frontier of Student Competence**

[Paper](https://arxiv.org/abs/2603.11178v3) · [PDF](https://arxiv.org/pdf/2603.11178v3) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

**Task**: Weight distillation toward intermediate student competence while retaining prior knowledge.

**Inputs and outputs**: Mathematics prompts produce responses; pre-estimated student pass rates set fixed question weights.

**Teacher,student and feedback**: Qwen3-8B-GRPO→1.7B forward KL uses expert-conditioned teacher traces, while Qwen2.5-Math-7B reverse-KL self-distillation uses student rollouts.

**Sources and annotation**: DAPO-Math-17K is split into disjoint distillation/self-distillation prompt pools; gpt-oss-120B generates initial expert solutions, and teacher GRPO is a separate offline preparation stage.

**Training,validation and testing**: MATH500/AIME24/25 use eight-sample mean accuracy; MMLU retains a fixed 2,000-question sample. Evaluation runs every ten steps; an independent model-selection validation set is not established.

**Generalization and leakage controls**: Disjoint training tracks are not an audit against all benchmark overlap; empirical p=0/1 receives zero weight, and the FKL branch remains off-policy.

**Metrics and baselines**: Compare unweighted KL, hard filtering, AKL and PACED; reported ± describes sampling variation across questions rather than independent training seeds.

**Budget**: Two epochs use batch 32 and learning rate 1e-7, training length 16,384 and evaluation length 30,000. Expert generation, eight-rollout weight estimation and teacher GRPO add cost; some orchestration code is not released.

**Version and dates**: First arXiv submission: 2026-03-11; scientific protocol version: arXiv 2603.11178v3, revised 2026-04-09. Preprint dates do not establish conference acceptance or proceedings publication dates.

**Licences and access**: Archived arXiv article metadata indicates arXiv non-exclusive distribution license. Dataset redistribution, code licensing and model-weight permissions are separate and are not established by this article-license notice.

**Scale and units**: 8 rollouts per question (pass-rate estimation; estimated once before optimization); 2000 MMLU questions (retention evaluation; fixed random five-shot subset); 8 H200 GPUs (hardware; shared configuration)

- [Paper's dataset and protocol description](https://arxiv.org/abs/2603.11178v3) · Article entry · arXiv non-exclusive distribution license
- [Archived article license notice](http://arxiv.org/licenses/nonexclusive-distrib/1.0/) · License notice · arXiv non-exclusive distribution license

## OEL

**Online Experiential Learning for Language Models**

[Paper](https://arxiv.org/abs/2603.16856v2) · [PDF](https://arxiv.org/pdf/2603.16856v2) · [Code](https://github.com/microsoft/LMOps/tree/main/oel)

**Task**: Learn text-game action policies from deployment feedback without server-side environment access.

**Inputs and outputs**: The student receives a partial game history and emits an action response; FrozenLake uses a3×3 grid with2 holes and Sokoban a6×6 grid with1 box, with explicit rules replaced by minimal task descriptions.

**Teacher,student and feedback**: Qwen3 students sample fresh responses under stored histories; a round-frozen teacher additionally reads extracted textual experience. TextArena observations supply feedback, and the teacher resets with each round's initial policy.

**Sources and annotation**: TextArena generates states and textual action outcomes; experience is extracted from trajectories rather than annotated token targets. Knowledge configurations accumulate15/25/50 trajectories and use2048/8192-token limits.

**Training,validation and testing**: AppendixC.4 fixes20/100 training steps per OEL round and uses final checkpoints without checkpoint selection;128 held-out maps are averaged over10 random seeds, and IFEval prompt-level strict accuracy measures retention.

**Generalization and leakage controls**: Current-response sampling does not make the historical prefix distribution current-policy. Held-out game maps and instruction-following retention do not establish deployment-wide transfer or independently audited decontamination.

**Metrics and baselines**: Game pass rate and IFEval prompt-level strict accuracy are distinct. Offline/SFT controls also change trajectory sources or divergence direction, limiting single-factor attribution.

**Budget**: 20/100 steps×64 samples give1280/6400 trajectory samples per consolidation round, with top256 student-support RKL, temperature0.7 and learning-rate search1e-6/5e-6. Experience collection/extraction and complete hardware/GPU-hour budgets are additional or unspecified.

**Version and dates**: Read version: arXiv 2603.16856v2; first submission: 2026-03-17; revision date: 2026-06-29. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 128 game maps (held-out evaluation; per model/task); 64 game samples per step (training batch; consolidation); 1024 response tokens per turn (generation cap; at most5 interaction turns per episode)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2603.16856v2) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## Self-Distillation Degradation

**Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?**

[Paper](https://arxiv.org/abs/2603.24472v4) · [PDF](https://arxiv.org/pdf/2603.24472v4) · [Formal](https://openreview.net/forum?id=Az7guis46K) · [Code](https://github.com/beanie00/self-distillation-analysis)

**Task**: Diagnose whether privileged self-distillation removes uncertainty expressions at the expense of mathematical reasoning.

**Inputs and outputs**: Inputs are math questions; outputs are reasoning traces and boxed answers. Teacher contexts vary between complete solutions, solutions without think content and regenerated responses.

**Teacher,student and feedback**: DeepSeek-R1-Distill-Qwen-7B and Qwen/Olmo variants act as students and privileged self-teachers; SDPO uses a fixed initial teacher in the main comparison. Exact match and math-verify check extracted answers, while lexical markers and GPT-5.4 annotations measure uncertainty expression.

**Sources and annotation**: DAPO-Math-17K supplies questions and solutions. The prompt is changed to request boxed answers; GPT-5.4 uncertainty counts are automated linguistic annotations, not calibrated confidence labels.

**Training,validation and testing**: DAPO supplies training prompts, while AIME24/AMC23 assess OOD reasoning. Coverage-controlled runs use batch64 rather than the main batch256; an independent held-out checkpoint-selection policy is not fully established here.

**Generalization and leakage controls**: The100-question diagnostic is selected by base-model success and is not a representative random test set. Marker counts depend on response length and lexical matching, so they do not directly establish epistemic calibration.

**Metrics and baselines**: GRPO, SDPO and SFT are separate comparisons; OOD accuracy, response length and uncertainty counts must remain distinct. GRPO lr1e-6 differs from SDPO lr1e-5, so the main comparison is not objective-only.

**Budget**: AppendixC uses training prompt2048/response20480,8 rollouts and AdamW with10 warmup steps; SDPO uses JSD/top100/EMA0.0. Full run counts, hardware totals and automated-annotation cost are not established.

**Version and dates**: Read version: arXiv 2603.24472v4; first submission: 2026-03-25; revision date: 2026-08-18. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 100 questions (controlled conditioning subset; base accuracy0.125–0.5 over8 rollouts); 256 prompts per batch (main training; 8 rollouts per prompt); 38912 tokens (evaluation response cap; model-specific sampling settings)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2603.24472v4) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [Author analysis repository](https://github.com/beanie00/self-distillation-analysis) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [Author Hugging Face collection](https://huggingface.co/collections/beanie00/self-distillation-analysis) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## SRPO

**Unifying Group-Relative and Self-Distillation Policy Optimization via Sample Routing**

[Paper](https://arxiv.org/abs/2604.02288v1) · [PDF](https://arxiv.org/pdf/2604.02288v1) · [Formal](https://proceedings.colm.cc/paper_files/paper/2026/hash/9cdb4f8c4dfa13284d2d5a6e7853e5a2-Abstract-Conference.html)

**Task**: Combine outcome-relative RL and feedback-conditioned self-distillation for scientific reasoning and tool calls.

**Inputs and outputs**: Science questions have four answer options; tool inputs pair a user request with an API specification and require a structured Thought/Action/Action Input response.

**Teacher,student and feedback**: Nonthinking Qwen3-4B/8B students receive outcome rewards; only failed responses with usable teacher information enter the SDPO branch. The EMA self-teacher uses privileged solution/feedback information.

**Sources and annotation**: Science data are SciKnowEval Level3 reasoning questions and tool data are ToolAlpaca, using the exact official SDPO-repository splits. Reference answers/tool calls support correctness and teacher-context construction.

**Training,validation and testing**: The five train/test pairs are1890/210,720/80,450/50,841/94 and4046/68. Main scores are the highest avg@16 within1/5/10-hour budgets, not final checkpoints; a separate selection split is not specified.

**Generalization and leakage controls**: These are task-specific in-domain held-out splits rather than unrestricted OOD transfer. Selecting peaks on evaluation curves can induce selection optimism; dataset-level deduplication is not independently established.

**Metrics and baselines**: GRPO and SDPO baselines use inherited grid-selected recipes with different learning rates/minibatches. Five-task averages and avg@16 are separate from seconds per update.

**Budget**: Training uses32 prompts×8 rollouts, prompt2048/response8192, SRPO lr5e-6, teacher top100 JSD/EMA0.05 and8H20. Teacher-context construction and hyperparameter selection costs are not fully included by a1/5/10-hour peak score.

**Version and dates**: Read version: arXiv 2604.02288v1; first submission: 2026-04-02; revision date: 2026-04-02. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 1890 questions (Chemistry train; 210 test); 720 questions (Physics train; 80 test); 450 questions (Biology train; 50 test); 841 questions (Materials train; 94 test); 4046 requests (ToolAlpaca train; 68 test)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.02288v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## StableOPD

**Demystifying OPD: Length Inflation and Stabilization Strategies for Large Language Models**

[Paper](https://arxiv.org/abs/2604.08527v1) · [PDF](https://arxiv.org/pdf/2604.08527v1)

**Task**: Stabilize mathematical-reasoning OPD against repetition-driven length inflation and truncation.

**Inputs and outputs**: Students receive math prompts and generate reasoning plus final answers; offline same-question gold solutions additionally supervise mixture distillation.

**Teacher,student and feedback**: Qwen2.5-Math1.5B/7B students use OpenThinkerV3 teachers, student-generated rollouts, and a KL constraint to the initial reference student. Math-Verify filters correct demonstrations.

**Sources and annotation**: OpenR1-Math-220K uses NuminaMath1.5 prompts and DeepSeek-R1 reasoning traces; demonstrations exceeding8192 tokens or marked incorrect are removed. Thus gold traces are model-generated, verified supervision rather than unlabelled OPD.

**Training,validation and testing**: The filtered corpus is partitioned33K SFT/13K OPD, while AIME24/25, AMC, Minerva, OlympiadBench and MATH500 are evaluation benchmarks. Full overlap auditing and a separate checkpoint-selection set are not established.

**Generalization and leakage controls**: Filtering incorrect or long traces changes the training distribution. Reference-solution mixing is an additional information source, so its gain cannot be attributed to stability constraints alone.

**Metrics and baselines**: AIME24/25/AMC report avg@32, the other three tasks pass@1, at test temperature0.6. SFT on all46K and RL baselines differ from the matched33K/13K OPD protocol.

**Budget**: Training uses64 prompts×4 on-policy responses plus1 gold response per prompt, Adam lr1e-6 and4H200. Extra reference forwards/SFT and teacher preparation are separate from rollout count; total run GPU-hours are unspecified.

**Version and dates**: Read version: arXiv 2604.08527v1; first submission: 2026-04-09; revision date: 2026-04-09. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 94000 prompts (initial default split; before quality/length filtering); 46000 prompts with demonstrations (retained corpus; generation≤8192 and verified correct); 33000 examples (initial SFT; remaining13000 for OPD)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.08527v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [OpenR1-Math-220K dataset](https://huggingface.co/datasets/open-r1/OpenR1-Math-220k) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [Math-Verify verifier](https://github.com/huggingface/Math-Verify) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Skill-SD

**Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents**

[Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1) · [Formal](https://neurips.cc/virtual/2026/poster/151567)

**Task**: Train multi-turn API and puzzle agents with skill-conditioned self-distillation and partial-progress rewards.

**Inputs and outputs**: AppWorld inputs include task requests and API observations, with tool-call outputs across9 applications/457 APIs; Sokoban inputs are6×6 rooms with2 boxes and outputs are moves, capped at40 turns/steps.

**Teacher,student and feedback**: Qwen3-4B-Instruct-2507 samples plain-prompt trajectories while a synchronized skill-conditioned teacher supplies the auxiliary signal. Seed1.8 summarizes trajectories into skills; AppWorld state tests and boxes-on-target produce completion rewards.

**Sources and annotation**: Sokoban levels use reverse-play generation: easiest30% depth15, middle50% depth20 and hardest20% depth25; all64 test levels use depth25. AppWorld correctness is assessed by state-based tests including unwanted side effects.

**Training,validation and testing**: All90 public AppWorld training tasks train the agent and the57-task dev set evaluates it; Sokoban uses96/64 levels with different difficulty distributions. The selected primary setup does not establish independent model-selection or repeated-training counts.

**Generalization and leakage controls**: AppWorld dev scores are not hidden-test results; Sokoban tests primarily harder generated levels. Task-local skill accumulation and auxiliary summarization do not establish cross-task or real-world transfer.

**Metrics and baselines**: Pass@1 and completion rate are reported separately against base, vanilla GRPO, skill-prompted GRPO and vanilla OPD. Frozen/on-policy and off-policy variants change teacher or trajectory conditions.

**Budget**: AppendixF uses8L40S,16 tasks×4 rollouts,1 optimization epoch per batch, prompt8192/response20480, lr1e-6 and SDLλ0.001, with greedy evaluation. Summarization/retrieval cost and full training duration remain unspecified.

**Version and dates**: Read version: arXiv 2604.10674v1; first submission: 2026-04-12; revision date: 2026-04-12. These arXiv dates do not establish the conference publication date. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 90 public tasks (AppWorld training; 105 official training tasks in total); 57 tasks (AppWorld development evaluation; not hidden test); 96 levels (Sokoban training; 64 test levels)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.10674v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [gym-sokoban environment](https://github.com/mpSchrader/gym-sokoban) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## RLTF-SD / FM

**Expanding the Capabilities of Reinforcement Learning via Text Feedback**

[Paper](https://arxiv.org/abs/2602.02482v2) · [PDF](https://arxiv.org/pdf/2602.02482v2) · [Formal](https://proceedings.mlr.press/v306/song26c.html) · [Code](https://github.com/lili-chen/rltf) · [Project](https://rl-textfeedback.github.io/)

**Task**: Improve first-turn puzzle, math and writing performance by learning from textual feedback available during training.

**Inputs and outputs**: Inputs are a puzzle/math question or writing instruction; the policy emits an initial answer and then a critique-conditioned revision. Final evaluation measures the no-feedback single-turn answer.

**Teacher,student and feedback**: Llama3.1-8B-Instruct uses simulated feedback from Qwen3-235B-A22B-Instruct-2507. Feedback-conditioned second-turn responses supervise the first-turn policy via biased AWR; an alternative branch predicts critiques.

**Sources and annotation**: Knights and Knaves, Binary Matrix and Shortest Path are procedurally generated20K-problem corpora; math uses DAPO17K/DeepMath103K. LitBench pairs LLM stories with human preferences, while WritingBench uses task-specific rubrics and GPT-4.1-mini judging.

**Training,validation and testing**: Each puzzle task uses19.8K training/200 test; writing trains on LitBench's train split and tests on2K, with the same checkpoint transferred to WritingBench. Feedback Descent separately uses smaller training/validation sets:200/200 puzzle,64/16 math and20/16 writing examples.

**Generalization and leakage controls**: Puzzle splits share a procedural generator, whereas WritingBench is cross-benchmark transfer. Different Feedback Descent data budgets and its validation-based prompt selection prevent a matched-compute interpretation; wider pretraining overlap is not established.

**Metrics and baselines**: Math mean@32 and puzzle correctness differ from writing judge scores on a1–10 scale. GRPO and reimplemented Feedback Descent are controls, with final single-turn policy checkpoints separated from two-turn training rewards.

**Budget**: The main multi-turn protocol uses8 groups×32 per batch, max8096, LoRA32 and lr2e-5; SD/FM coefficients are0.1/0.2, with math SD ramped0→0.1. Feedback model calls and Tinker service cost are not a local-GPU-only budget.

**Version and dates**: Read version: arXiv 2602.02482v2; first submission: 2026-02-02; revision date: 2026-02-11. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 19800 examples per puzzle task (training; 200 test examples per task); 43000 story pairs (LitBench source corpus; human preference labels); 2000 examples (LitBench test; WritingBench adds1000 tasks)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2602.02482v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [Reasoning Gym generator](https://github.com/open-thought/reasoning-gym) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## OpenClaw-RL

**OpenClaw-RL: Train Any Agent Simply by Talking**

[Paper](https://arxiv.org/abs/2603.10165v2) · [PDF](https://arxiv.org/pdf/2603.10165v2) · [Code](https://github.com/Gen-Verse/OpenClaw-RL)

**Task**: Adapt a personal agent to simulated user preferences through live next-state feedback.

**Inputs and outputs**: GSM8K homework files drive student, TA and teacher sessions; the agent writes/grades/comments through OpenClaw. The opening message hides preferences, and subsequent replies expose formatting, detail or friendliness requirements.

**Teacher,student and feedback**: Qwen3-4B-Thinking-2507 acts as policy and PRM, with Qwen3-32B simulating users. The PRM supplies scalar votes and up to3 corrective hints; hint-conditioned scoring combines with outcome-style RL on current agent responses.

**Sources and annotation**: Preference labels are heuristic simulated-user rules: avoiding AI-like formatting, producing at least100 grading tokens, or using warm comments. These are not independently labeled human-preference data.

**Training,validation and testing**: The student setup runs before TA and teacher; joint optimization reuses completed homework directories for simultaneous users. The selected personal protocol does not define an independent fixed train/dev/test preference split.

**Generalization and leakage controls**: Learning efficiency is assessed in the same online interaction stream, not held-out human users. Sequential file dependencies and simulated feedback limit claims of broad personalization or safety generalization.

**Metrics and baselines**: Table3 reports the minimum sessions to satisfy3 consecutive opening-message rules, averaged over5 trials, against GRPO, pure OPD, Mem0 and Cognee. General-agent math/tool benchmarks use separate protocols.

**Budget**: Personal training uses lr1e-5, top-k4, gap clip1 and RL/OPD weights1/1. GPU allocation is4 policy-training+2 policy-serving+1 PRM-forward+1 PRM-serving; asynchronous execution does not remove PRM/hint cost.

**Version and dates**: Read version: arXiv 2603.10165v2; first submission: 2026-03-10; revision date: 2026-05-11. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 3 consecutive sessions (preference-learning criterion; opening reply satisfies the rule); 72 sessions (default evaluation cap; per personal setup); 16 collected samples (asynchronous update trigger; one response per prompt)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2603.10165v2) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## Nemotron-Cascade 2 MOPD

**Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation**

[Paper](https://arxiv.org/abs/2603.19220v2) · [PDF](https://arxiv.org/pdf/2603.19220v2) · [Data](https://huggingface.co/datasets/nvidia/Nemotron-Cascade-2-RL-Data) · [Model](https://huggingface.co/nvidia/Nemotron-Cascade-2-30B-A3B)

**Task**: Consolidate domain-specialized capabilities within a Cascade RL language-model pipeline.

**Inputs and outputs**: The30B-A3B student receives domain prompts and generates complete reasoning/chat/tool responses; the selected domain teacher scores the same sampled tokens.

**Teacher,student and feedback**: Teachers are validation-selected checkpoints from the same SFT origin and tokenizer, covering math, RLHF and multidomain stages. MOPD uses teacher–student log-probability gaps, with detached train/inference-ratio weights zeroed outside[0.5,2].

**Sources and annotation**: Prompts combine RLHF/IF/multidomain pools and AceReason-Math. Released SFT/RL collections are author-linked, but a complete prompt-level MOPD mixture and all label provenance are not specified by those links.

**Training,validation and testing**: Teachers are selected by strongest validation checkpoint per capability; ArenaHard and AIME evaluate consolidation separately from final full-pipeline benchmarks. Exact pool sizes, overlap controls and independent checkpoint-selection data are not fully specified.

**Generalization and leakage controls**: Validation-based teacher selection and shared training lineage prevent treating teachers as cost-free independent controls. Full-model IMO/IOI results aggregate many stages and cannot isolate MOPD or establish unseen-benchmark decontamination.

**Metrics and baselines**: ArenaHard Hard Prompt and Creative Writing scores compare MOPD52 updates with RLHF100/160; AIME sampling accuracy is separate. Equal update counts are not equal wall-clock or total teacher cost.

**Budget**: The main MOPD text gives lr2e-6/warmup30 and40–50 steps, while Table8 gives lr3e-6/52 steps/max98K; both source settings remain distinct. Earlier SFT uses33,000 steps and cannot be omitted from end-to-end cost.

**Version and dates**: Read version: arXiv 2603.19220v2; first submission: 2026-03-19; revision date: 2026-03-22. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 128 prompts per update (standard MOPD batch; 4 responses each,512 total); 52 updates (appendix MOPD recipe; Table8); 98000 response tokens (approximate appendix cap; Table8 writes98K)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2603.19220v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [Nemotron-Cascade-2 model](https://huggingface.co/nvidia/Nemotron-Cascade-2-30B-A3B) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [Author SFT dataset](https://huggingface.co/datasets/nvidia/Nemotron-Cascade-2-SFT-Data) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [Author RL dataset](https://huggingface.co/datasets/nvidia/Nemotron-Cascade-2-RL-Data) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## SD-Zero

**Self-Distillation Zero: Self-Revision Turns Binary Rewards into Dense Supervision**

[Paper](https://arxiv.org/abs/2604.12002v2) · [PDF](https://arxiv.org/pdf/2604.12002v2) · [Code](https://github.com/princeton-pli/Self-Distillation-Zero)

**Task**: Turn binary correctness feedback into dense self-distillation targets through trained self-revision.

**Inputs and outputs**: Inputs are math problems or Codeforces programming tasks; outputs include an initial answer and a corrected/rephrased answer. The distillation student emits a new answer without the reviser's privileged full-response context.

**Teacher,student and feedback**: Qwen3-4B-Instruct and Olmo3-7B first train revisers, then freeze them to score student responses with correctness-conditioned prompts. Both successful and failed initial responses contribute verified revisions.

**Sources and annotation**: OpenR1-Math and Codeforces supply question/answer pairs; initial outputs receive binary verification, then3 rephrasings or corrections are filtered for final-answer correctness. Codeforces data combine C++ and Python subsets.

**Training,validation and testing**: Each domain uses6K filtered SRT traces and an additional9K distillation pairs, with500 held-out questions for in-domain evaluation. Table6 schedules validation every20 steps; the selected sections do not fully specify cross-benchmark checkpoint-selection or deduplication.

**Generalization and leakage controls**: Filtering6K traces after10K seed attempts does not reduce all observed data to6K questions. Full student-answer hindsight privileges the teacher; eight benchmarks include in-domain and external tasks, with no independent contamination audit established.

**Metrics and baselines**: Main comparisons use avg@8 against SFT/RFT/GRPO/SDFT and isolate SRT from final SD-Zero. Response count, sampled-token count and inference length are separate budget units.

**Budget**: Table4 lists3 SRT epochs at lr5e-6, while Table6 distillation uses128 prompts×1, max8192, top64 without zeroing the tail and4 GPUs. Main prose16K/T0.7 differs from Table6's8192/T1, and response-count matching does not establish token/compute matching.

**Version and dates**: Read version: arXiv 2604.12002v2; first submission: 2026-04-13; revision date: 2026-06-11. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 10000 question-answer seed pairs per domain (revision collection; 1 initial answer+3 revisions each); 6000 filtered revision traces (phase1 SRT; not6000 unique seed questions); 9000 question-answer pairs (phase2 distillation; additional samples per domain); 500 questions per domain (held-out tests; OpenR1 and Codeforces)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.12002v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [Codeforces dataset](https://huggingface.co/datasets/open-r1/codeforces) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Lightning OPD (offline control)

**Lightning OPD: Efficient Post-Training for Large Reasoning Models with Offline On-Policy Distillation**

[Paper](https://arxiv.org/abs/2604.13010v3) · [PDF](https://arxiv.org/pdf/2604.13010v3) · [Code](https://github.com/jet-ai-projects/Lightning-OPD)

**Task**: Evaluate offline cached-student distillation as a control for live on-policy reasoning-model training.

**Inputs and outputs**: Math prompts or function-level code instructions produce reasoning/code responses. A fixed SFT-reference student generates the training responses once before optimization.

**Teacher,student and feedback**: Qwen3-8B→4B and32B→8B use the same teacher for SFT data and cached token scoring. Later offline updates reuse those trajectories and teacher probabilities rather than resampling the current student.

**Sources and annotation**: OpenThoughts3 supplies SFT prompts paired with teacher-generated responses; DAPO-Math-17K and EpiCoder supply distillation prompts. Teacher log probabilities are precomputed once, without a live teacher during offline updates.

**Training,validation and testing**: AIME24/25/HMMT25 evaluate math and LCBv5/v6 evaluate code; math uses32 samples and code4 at temperature0.6/top-p0.95. Exact training/evaluation decontamination and independent checkpoint-selection criteria are not established in the selected setup.

**Generalization and leakage controls**: Cached trajectories become stale after updates, so the method remains an offline/related-distillation control. Cross-domain code training continues from math post-training rather than an identical direct-SFT starting point.

**Metrics and baselines**: Average pass@1 is estimated from32 math or4 code responses. Standard OPD samples current-student rollouts under the matched post-SFT settings, while offline Lightning reuses fixed reference responses.

**Budget**: The offline stage uses batch256/max4096/lr2e-6 and150 steps; evaluation caps are32768 math/40960 code tokens. Table2's30GPUh comprises10 generation+4 teacher+16 training and excludes the3000-step SFT stage.

**Version and dates**: Read version: arXiv 2604.13010v3; first submission: 2026-04-14; revision date: 2026-09-26. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 17000 math prompts (DAPO-Math training pool; offline cached response per prompt); 30000 coding prompts (EpiCoder-func-380K subset; sampled subset); 150 optimization steps (offline stage; excludes preceding SFT)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.13010v3) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [Lightning OPD author repository](https://github.com/jet-ai-projects/Lightning-OPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [AIME validation benchmark entry](https://huggingface.co/datasets/AI-MO/aimo-validation-aime) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## π-Play

**π-Play: Multi-Agent Self-Play via Privileged Self-Distillation without External Data**

[Paper](https://arxiv.org/abs/2604.14054v2) · [PDF](https://arxiv.org/pdf/2604.14054v2) · [Project](https://github.com/zhyaoch/pi-play)

**Task**: Train retrieval-based QA agents through examiner–student self-play and privileged teacher guidance.

**Inputs and outputs**: The examiner generates questions, answers and construction paths; the student receives the question and search observations and emits search actions and final answers. Teachers additionally see construction paths.

**Teacher,student and feedback**: Qwen3-4B/4B-Instruct/8B train with an EMA teacher, exact-match rewards and fixed E5-base/English-Wikipedia retrieval. Teacher guidance decays over iterations rather than requiring privileged paths at inference.

**Sources and annotation**: Training QA is generated by the examiner with1/2/3/4-hop ratios4:3:2:1, supported by Wikipedia retrieval. Evaluation uses NQ, TriviaQA, PopQA, HotpotQA,2WikiMQA, MuSiQue and Bamboogle rather than generated QA labels.

**Training,validation and testing**: The best-performing training iteration/checkpoint is reported, with identical search engine/corpus settings across methods. Counts of generated QA and an independent selection split are not established in the selected implementation section.

**Generalization and leakage controls**: Absence of externally labeled QA does not imply absence of external data: Wikipedia is required. Best-iteration selection and possible overlap between generated retrieval questions and benchmark evidence are not independently audited.

**Metrics and baselines**: Exact match compares ReAct, Search-R1, ToolForge, Dr.Zero and SQLM*. Total sums7 accuracies rather than being a percentage, and component-specific negative results remain distinct from aggregate gains.

**Budget**: Student batches use256 prompts, group5, lr1e-6, maximum8192 and teacher soft-update0.05; examiner length is4096. Three iterations each train both modules, and question generation, retrieval and teacher forwards add to student-step timing.

**Version and dates**: Read version: arXiv 2604.14054v2; first submission: 2026-04-15; revision date: 2026-05-25. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 3 training iterations (alternating self-play; 50 examiner+50 student steps each); 150 steps per module (examiner and student separately; not150 total pipeline steps); 7 QA benchmarks (evaluation; 3 one-hop and4 multi-hop)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.14054v2) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [π-Play author repository](https://github.com/zhyaoch/pi-play) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## TIP

**TIP: Token Importance in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2604.14084v4) · [PDF](https://arxiv.org/pdf/2604.14084v4) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

**Task**: Select informative student-rollout tokens for mathematical and agentic-planning distillation.

**Inputs and outputs**: Math prompts produce reasoning and answers; travel-planning requests produce personalized plans whose hard constraints are checked. Student entropy and teacher disagreement select supervised positions without truncating generation.

**Teacher,student and feedback**: Teacher–student pairs include Qwen3-8B-GRPO→4B, Llama70B→8B and Qwen2.5-14B→1.5B. A frozen teacher scores current student prefixes, and Soft-OR combines normalized entropy with disagreement to retain overconfident mistakes.

**Sources and annotation**: DAPO provides math prompts and reference answers; DeepPlanning Travel provides preference/constraint queries. The20% held-out planning queries test the learned planning policy rather than serving as token-correctness labels.

**Training,validation and testing**: Planning uses an80/20 train/held-out split and15 epochs with a1.7B student and14/32B teachers. Math uses MATH500/AIME24/25 evaluations; complete math decontamination and independent selection details remain unspecified.

**Generalization and leakage controls**: A16-response evaluation mean/dispersion does not establish16 independent training runs. Entropy/disagreement taxonomy and local descent bounds do not guarantee transfer across all tasks, and some AIME/planning settings regress.

**Metrics and baselines**: Mean@16 accuracy, planning hard-constraint satisfaction and Best@16 are separate metrics. Full-token, entropy-only, Q3-only and Soft-OR controls vary supervised-token support, not total generated trajectories.

**Budget**: Table9 specifies lr1e-6 or3e-7, prompt2048/response8192, chunk512 and8/8/4H200 for the three pairs. Teacher logits and student entropy are still computed; retaining20%/50% tokens does not imply proportional end-to-end savings.

**Version and dates**: Read version: arXiv 2604.14084v4; first submission: 2026-04-15; revision date: 2026-05-21. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 20 percent of travel queries (held-out planning split; 80 percent training); 16 responses per problem (evaluation; mean@16 at temperature1.0); 8192 tokens (response cap; training across three math pairs)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.14084v4) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [Author shared training repository](https://github.com/HJSang/OPSD_OnPolicyDistillation) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## CaOPD

**The Illusion of Certainty: Decoupling Capability and Calibration in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2604.16830v1) · [PDF](https://arxiv.org/pdf/2604.16830v1) · [Code](https://github.com/SalesforceAIResearch/CaOPD)

**Task**: Calibrate the verbalized confidence of OPD-trained science and tool-use models.

**Inputs and outputs**: Science questions or user/API specifications elicit an answer plus confidence text. Confidence spans are replaced with empirically measured student success probabilities, whereas capability tokens retain privileged-teacher supervision.

**Teacher,student and feedback**: Qwen3-8B/Olmo3-7B students and EMA teachers use verifiable outcomes over K8 current-student samples. SDFT and SDPO variants differ in whether those extra samples can reuse existing rollout groups.

**Sources and annotation**: Chemistry Level3 is drawn from SciKnowEval and ToolAlpaca uses author train/test splits. Outcome verification generates confidence targets; teacher verbal certainty is not itself a correctness label.

**Training,validation and testing**: Science uses approximately75/5/20 train/validation/test; ToolAlpaca keeps its original split. Validation uses8/16 responses at temperature0.6/top-p0.95; exact counts and checkpoint selection per task are not fully specified.

**Generalization and leakage controls**: Calibration targets depend on the student's own sampling distribution and valid verifiers. Non-verifiable-domain self-consistency is a proxy; replacing confidence text changes sampled token content and does not establish calibration under arbitrary distribution shift.

**Metrics and baselines**: Accuracy,10-bin ECE, Brier, OCG and strict SPR are separate; SPR ties receive0. CaOPD is compared with SDFT/SDPO, and reduced OCG need not imply low ECE/Brier or improved accuracy in every setting.

**Budget**: Table6 specifies batch32, response8192, top100 RKL, EMA0.05 and learning rates1e-6/1e-5/2e-5 on4H200. K-sample confidence construction adds training compute even when inference emits only one answer.

**Version and dates**: Read version: arXiv 2604.16830v1; first submission: 2026-04-18; revision date: 2026-04-18. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 75 percent of ChemistryL3 (training fraction; approximately5 percent validation/20 percent test); 8 rollouts per prompt (empirical confidence target; current student); 4 H200 GPUs (compute node; main experiments)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.16830v1) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [CaOPD author repository](https://github.com/SalesforceAIResearch/CaOPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## HPD (offline-prefix control)

**Hybrid Policy Distillation for LLMs**

[Paper](https://arxiv.org/abs/2604.20244v2) · [PDF](https://arxiv.org/pdf/2604.20244v2) · [Code](https://github.com/zwhong714/Hybrid-Policy-Distillation)

**Task**: Distill long-form reasoning using local expert/student actions on fixed offline prefixes, with a separate downstream on-policy stage.

**Inputs and outputs**: Math prompts and fixed expert prefixes supply states; HPD selects the expert token and one student-sampled token. A later OPD experiment generates full student responses separately.

**Teacher,student and feedback**: Qwen2.5 7B and Llama-family8B teachers receive initial SFT and GRPO before teaching smaller students. Probability-gap gates guide local likelihood updates; this does not make offline prefixes current-policy.

**Sources and annotation**: The corpus is named OpenR1-Math-8192, with teacher SFT and DAPO-Math-17K GRPO preparation. The8192 suffix is a dataset name, not sufficient evidence of8192 training examples; AppendixF separately describes40K offline examples.

**Training,validation and testing**: Section5.1 uses approximately2K steps/batch256 and validation-selected checkpoints; AppendixF describes10 epochs on40K data. Later OPD uses64 prompts×4/lr3e-6; these stages/settings are preserved rather than silently reconciled.

**Generalization and leakage controls**: AppendixJ.2 finds zero normalized/near-duplicate matches for AIME24/25, AMC, GPQA and Minerva, but flags MATH500 and OlympiadBench candidates for manual audit. Author audits do not establish independent zero-contamination evidence or clarify every removal decision.

**Metrics and baselines**: AIME/AMC use avg@32 and other reasoning tasks avg@8 at temperature0.7/top-p0.95/max10240. SFT/SeqKD/KL baselines on offline data and downstream HPD+OPD measure different stages.

**Budget**: Offline AppendixF uses batch256 and10 epochs with model-specific learning rates1e-4/8e-5/5e-5; teacher RL adds100 steps of256 prompts×8. Local-action HPD, initial teacher training and downstream OPD cannot be combined into a single current-rollout budget.

**Version and dates**: Read version: arXiv 2604.20244v2; first submission: 2026-04-22; revision date: 2026-08-08. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 40000 training examples (AppendixF offline recipe; 10 epochs, not a claim that8192 is dataset cardinality); 1000 validation prompts (entropy diagnostic; Section5.1); 16 MATH500 rows (high-confidence overlap candidates; plus16 possible variants); 96 OlympiadBench rows (overlap candidates; author-reported audit)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.20244v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [HPD author repository](https://github.com/zwhong714/Hybrid-Policy-Distillation) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## SCOPE

**SCOPE: Signal-Calibrated On-Policy Distillation Enhancement with Dual-Path Adaptive Weighting**

[Paper](https://arxiv.org/abs/2604.10688v2) · [PDF](https://arxiv.org/pdf/2604.10688v2) · [Formal](https://aclanthology.org/2026.emnlp-main.1131/) · [Code](https://github.com/machine981/SCOPE) · [Data](https://huggingface.co/datasets/Machine981/SCOPE) · [Model](https://huggingface.co/Machine981/SCOPE-Qwen3-1.7B)

**Task**: Route correct/incorrect reasoning trajectories to different supervision branches for mathematical and coding post-training.

**Inputs and outputs**: Students answer DeepMath math prompts or programming problems. Correct responses receive student-perplexity-weighted likelihood training; incorrect responses receive teacher-perplexity-weighted distillation.

**Teacher,student and feedback**: SkyWorkOR1-7B teaches R1-Distill1.5B and Qwen3-8B-Instruct teaches1.7B-Base. Correctness labels determine branches while teacher confidence remains only a reliability proxy.

**Sources and annotation**: Math uses DeepMath; coding uses TACO competitive-programming tasks from Codeforces, AtCoder, Aizu and GeeksforGeeks. Program correctness and mathematical answer verification supervise the outcome routing.

**Training,validation and testing**: The500 sampled TACO Codeforces evaluation problems are explicitly removed from training; LiveCodeBench covers2024.08–2025.02 and HumanEval is separate. A complete math overlap audit and independent checkpoint-selection split are not established.

**Generalization and leakage controls**: The explicit coding holdout controls one known source overlap but does not prove absence of benchmark/pretraining contamination. Different rollout counts and repetition penalties also complicate cross-method comparisons.

**Metrics and baselines**: Avg@32 and paper-reported Pass@32 are distinct; inherited implementation evidence defines Pass@32 by replacement-bootstrap maxima rather than standard any-correct. Mathematical macro means must retain individual regressions.

**Budget**: Twenty A100-80GB GPUs split16 student/4 teacher, batch256, lr5e-5 and max12288; SCOPE/GRPO useG8 while OPD usesG1. Evaluation uses temperature0.6/top-p0.95/top-k20, with repetition penalty1.08 for Qwen and1.0 for Distill.

**Version and dates**: Read version: arXiv 2604.10688v2; first submission: 2026-04-12; revision date: 2026-05-30. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 25202 programming problems (TACO source corpus; 500 held-out Codeforces examples excluded); 500 problems (coding holdout; sampled from TACO and removed from training); 32 responses per prompt (evaluation; max32768 tokens)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.10688v2) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [SCOPE author repository](https://github.com/machine981/SCOPE) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Temporal SD / NPD

**Learning from the Near Future: Temporal Self-Distillation for RLVR**

[Paper](https://arxiv.org/abs/2604.20733v2) · [PDF](https://arxiv.org/pdf/2604.20733v2)

**Task**: Transfer temporally later reasoning behavior to a rolled-back learner, separating trajectory replay from token distillation.

**Inputs and outputs**: Image–question prompts produce reasoning answers; NPO inserts verified future trajectories, whereas NPD scores fresh student responses with a frozen future checkpoint.

**Teacher,student and feedback**: Qwen3-VL-8B-Instruct is the main policy; self-future teachers are obtained by additional training before rollback. Correctness verification filters cached NPO guidance and supplies RL rewards, not all-token correctness labels.

**Sources and annotation**: MMFineReason-1.8M questions are retained only when the4B model fails all4 attempts, concentrating training on difficult examples. Teacher candidates require verified correct answers; underlying annotation licenses remain unspecified.

**Training,validation and testing**: Eight image-text, six text and six video benchmarks form separate test suites. NPD uses fixed step40/520 teachers and95/165 distillation steps before matched subsequent GRPO; these schedules are not matched end-to-end.

**Generalization and leakage controls**: Difficulty filtering conditions the training distribution on another model's failures. Shared prompts across rollback stages and future-teacher acquisition limit independence; full benchmark overlap and selection contamination are not established.

**Metrics and baselines**: Accuracy and unweighted benchmark means compare GRPO/LUFFY/ExGRPO/RLEP and OPD variants. Validation scores, NPO off-policy results and NPD+subsequent-RL results remain distinct.

**Budget**: Default RL uses batch256×8, context8192, temperature1 and lr1e-6, injecting1 future slot when success≤0.6. NPD uses1 rollout, top256+tail JSD and lr3e-7; pretraining future teachers, verification and replay add cost.

**Version and dates**: Read version: arXiv 2604.20733v2; first submission: 2026-04-22; revision date: 2026-10-01. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 123000 training examples (MMFineReason selected subset; derived from1.8M corpus); 4 failed rollouts per candidate (difficulty filter; Qwen3-VL-4B-Thinking fails all); 700 questions (validation curve set; separate from eight-benchmark average)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2604.20733v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0

## GUI-SD

**Learn where to Click from Yourself: On-Policy Self-Distillation for GUI Grounding**

[Paper](https://arxiv.org/abs/2605.00642v3) · [PDF](https://arxiv.org/pdf/2605.00642v3) · [Formal](https://neurips.cc/virtual/2026/poster/155839) · [Code](https://github.com/zhangyan-ucas/GUI-SD-code) · [Project](https://zhangyan-ucas.github.io/GUI-SD/) · [Data](https://huggingface.co/datasets/yankie123/GUI-SD-data)

**Task**: Learn GUI click grounding from privileged visual self-teacher signals.

**Inputs and outputs**: An original screenshot and instruction produce click coordinates; the teacher additionally sees target boxes and Gaussian soft masks. The student does not receive these privileged annotations at deployment.

**Teacher,student and feedback**: Qwen3-VL-8B-Instruct trains against an EMA self-teacher. UI-Venus1.5-8B filters labels and Qwen3-VL-8B paraphrases instructions, so training is neither label-free nor auxiliary-model-free.

**Sources and annotation**: Data come entirely from ScaleCUA's grounding training subset. Samples survive only if UI-Venus predictions agree with original annotations, after which Qwen rewrites instructions into paraphrases.

**Training,validation and testing**: Approximately7K curated samples train the model; ScreenSpot-v2/Pro, UI-Vision, MMBench GUI L2 and OSWorld-G/Refine evaluate it. An independent development set or checkpoint-selection rule is not specified.

**Generalization and leakage controls**: Cross-platform benchmarks assess grounding transfer but do not independently establish screenshot or instruction deduplication. Agreement filtering can retain shared-model biases rather than certifying every annotation.

**Metrics and baselines**: Grounding accuracy compares binary, distance and Gaussian GRPO rewards and visual-context ablations. Macro means, coordinate-teacher entropy and training hours per epoch are different quantities.

**Budget**: AppendixB uses1 epoch on8A80080G, lr2.5e-6 annealed to0, per-device batch1×accumulation16, context20K and EMA0.95. Filtering/rewriting costs and unmatched GRPO rollout budgets prevent a universal4× end-to-end saving claim.

**Version and dates**: Read version: arXiv 2605.00642v3; first submission: 2026-05-01; revision date: 2026-05-10. These arXiv dates do not establish the conference publication date. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: The paper header identifies CC BY-NC-ND 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 7000 curated grounding samples (training corpus; approximately, after filtering/rewriting); 6 GUI benchmarks (evaluation; cross-platform grounding tasks); 128 response tokens (training output cap; AppendixB)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.00642v3) · Public paper entry; dataset/model files are separate resources · CC BY-NC-ND 4.0

## MAD-OPD

**MAD-OPD: Breaking the Ceiling in On-Policy Distillation via Multi-Agent Debate**

[Paper](https://arxiv.org/abs/2605.01347v1) · [PDF](https://arxiv.org/pdf/2605.01347v1) · [Code](https://github.com/chiefovoavicii/MAD-OPD)

**Task**: Distill debated multi-teacher guidance into tool-use and code-generation students.

**Inputs and outputs**: Agent inputs contain prior dialogue/tool history and output one action per training instance; code inputs produce a complete program. Debate transcripts are teacher-only context.

**Teacher,student and feedback**: Two teachers debate for2 rounds and score the student's identical sampled tokens, weighted by final confidence. Six nonthinking configurations span Qwen3/Qwen3.5 teacher pairs and1.7B–14B students.

**Sources and annotation**: ToolACE multi-turn trajectories are decomposed into independent steps; OpenThoughts3 supplies sampled code problems. Teacher debate enriches token targets but self-reported confidence is not a calibrated answer label.

**Training,validation and testing**: Agent and code tasks train separate checkpoints with no shared data. BFCLv4 and LCBv6 are development/checkpoint-selection benchmarks, while tau2, Vita and MBPP+ are separately reported tests.

**Generalization and leakage controls**: Development reuse prevents treating BFCL/LCB improvements as independent held-out generalization. A shared per-step history does not make the stored full trajectory newly on-policy; only the current action is sampled anew.

**Metrics and baselines**: Agent accuracy and16-decoding-seed mean code pass@1 compare single-teacher OPD, equal-weight multi-teacher OPD and7:3 strong/weak MT-SeqKD. Agent step-mean/sum reduction differs from global token means.

**Budget**: Training uses1 epoch/batch128/lr1e-5/5% warmup, agent4096/code16384,8H20 plus additional debate/logit-sidecar services. Teacher generation and benchmark-based selection must be counted separately from student rollouts.

**Version and dates**: Read version: arXiv 2605.01347v1; first submission: 2026-05-02; revision date: 2026-05-02. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 16000 step-level instances (ToolACE training; approximately, not16000 full episodes); 30000 coding problems (OpenThoughts3 training; separate checkpoints from agents); 16 decoding seeds (code evaluation statistics; not training seeds)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.01347v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [MAD-OPD author repository](https://github.com/chiefovoavicii/MAD-OPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [tau2 benchmark](https://github.com/sierra-research/tau2-bench) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Uni-OPD

**Uni-OPD: Unifying On-Policy Distillation with a Dual-Perspective Recipe**

[Paper](https://arxiv.org/abs/2605.03677v2) · [PDF](https://arxiv.org/pdf/2605.03677v2) · [Code](https://github.com/WenjinHou/Uni-OPD)

**Task**: Unify specialist-teacher distillation across text reasoning, code and visual domains.

**Inputs and outputs**: Text or image-question inputs produce reasoning answers, code or document answers. Prompts route to a task-matched teacher while students generate their own responses.

**Teacher,student and feedback**: Qwen3-1.7/4B and Qwen3-VL2/4B use domain-RL specialists, with a30B-A3B teacher in strong-to-weak tests. Outcome labels support difficulty estimation, response balancing and margin calibration.

**Sources and annotation**: Visual math/logic/document data mainly derive from OpenMMReasoner-RL-74K, supplemented with document datasets. Offline difficulty estimation uses8 samples per question; online1:1 correct/incorrect filtering operates at batch level.

**Training,validation and testing**: Teachers first receive domain RL, then separate domain-specific benchmark suites evaluate students. LCBv6 uses Feb–May2025 problems; full source-overlap auditing and independent selection splits are not established.

**Generalization and leakage controls**: Teacher training,8-sample prescreening and repeated prompts condition the data mixture. Mean-margin calibration does not guarantee every correct trajectory outranks every failure, and a common benchmark mean does not erase domain regressions.

**Metrics and baselines**: Vanilla OPD, SFT, weight extrapolation and reward extrapolation are distinct controls. AppendixC uses Mean/Spreadδ0.4 for text and Mean/Liftδ0 for vision, rather than the worst-case MinMax motivation.

**Budget**: OPD uses64×16, lr1e-6, prompt2048/response16384 and16H20. Teacher RL adds500/300 text steps or300/300/160 visual steps; online operator overhead below1% does not include teacher training or offline sampling.

**Version and dates**: Read version: arXiv 2605.03677v2; first submission: 2026-05-05; revision date: 2026-07-06. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 57000 math examples (DeepMath subset; difficulty≥6); 25000 coding examples (Eurus-2-RL-Data subset; text code domain); 64 prompts per batch (OPD training; 16 current-student responses each)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.03677v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [Uni-OPD author repository](https://github.com/WenjinHou/Uni-OPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Near-Policy Distillation

**Near-Policy: Accelerating On-Policy Distillation via Asynchronous Generation and Selective Packing**

[Paper](https://arxiv.org/abs/2605.05940v1) · [PDF](https://arxiv.org/pdf/2605.05940v1)

**Task**: Accelerate industrial model distillation through sparse rollout refreshes, cached scores and sequence packing.

**Inputs and outputs**: General instruction prompts produce student responses that are cached, filtered by teacher–student IFD gap and packed into long training sequences. Cached answers remain stale between refreshes.

**Teacher,student and feedback**: openPangu-Embedded-7B teaches1B with teacher-topK FKL plus CE. One or2 generation refreshes across10 epochs make this near-policy/related distillation, not current-student sampling at every update.

**Sources and annotation**: The main industrial corpus is private SFT data; label provenance and exact composition are not fully disclosed. A separate MetaQA50K controlled math setting uses a different teacher/student pair and cannot establish industrial-data reproducibility.

**Training,validation and testing**: Eleven public benchmarks span general knowledge, math, reasoning and code. Refresh/weight hyperparameters are swept, but an independent validation split and industrial-corpus decontamination are not specified.

**Generalization and leakage controls**: ΔIFD is a heuristic rather than a distribution-distance guarantee or full importance correction. Private data and policy lag restrict generalization and leakage auditing.

**Metrics and baselines**: The11-task mean compares SFT, supervised KD and SeqKD; small-scale math accuracy and training-phase acceleration have separate scopes. A training-only NPU-hour ratio does not describe end-to-end savings.

**Budget**: Large-scale AdamW uses lr1e-5→1e-6, weight decay0.1 and gradient clip1. AppendixE totals365.79 eight-NPU-node-hours, including300 rollout hours; node-hours must not be mislabeled single-NPU-hours.

**Version and dates**: Read version: arXiv 2605.05940v1; first submission: 2026-05-07; revision date: 2026-05-07. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 1200000 industrial samples (large-scale training corpus; private data); 10 epochs (large-scale training; 1–2 sparse refreshes); 2000000 tokens per global batch (training batch; packed sequence cap32768)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.05940v1) · Public paper entry; dataset/model files are separate resources · CC BY 4.0

## Hindsight Compacts

**Hindsight Compacts but Does Not Repair: Rethinking On-Policy Self-Distillation in Reasoning Models**

[Paper](https://arxiv.org/abs/2605.06188v2) · [PDF](https://arxiv.org/pdf/2605.06188v2) · [Code](https://github.com/jaeh8nkim/hindsight)

**Task**: Separate compaction of viable reasoning from repair of failed reasoning under privileged self-distillation.

**Inputs and outputs**: Math prompts produce thinking traces and answers; the same student then receives the ground-truth answer and writes a reflection supplied only to the frozen teacher.

**Teacher,student and feedback**: Qwen3-8B, AceReason7B and R1-Distill7B use fixed initial self-teachers. A rule verifier labels correct/incorrect rollouts for branch-specific interventions; the all-rollout baseline does not use those outcome filters.

**Sources and annotation**: DAPO-Math-17K supplies problems and ground-truth answers. Reflection-from-GT is student-generated privileged context; verifier labels select interventions rather than supply tokenwise corrections.

**Training,validation and testing**: MATH500/AIME24/25 are main evaluations and AIME26/HMMT26/OlympiadBench extensions are separate. Same-prompt lockstep admits matched correct/incorrect branch outcomes within4 attempts, not a random sample of all questions.

**Generalization and leakage controls**: Lockstep reduces prompt-difficulty confounding but conditions on joint branch success. Results remain scoped to these thinking-enabled math models and a frozen reflection teacher, without an independently established broad contamination audit.

**Metrics and baselines**: Average@8 accuracy changes are percentage points, while mean-length changes are relative percentages. Correct-only, incorrect-only, all-rollout and divergence alternatives do not demonstrate a universally improved pass@8 ceiling.

**Budget**: AdamW uses batch32, response8192, lr1e-6, clip1, no warmup and training temperature0.7. Reflection generation, repeated lockstep candidates and optimizer-state swapping add costs beyond100 update steps.

**Version and dates**: Read version: arXiv 2605.06188v2; first submission: 2026-05-07; revision date: 2026-09-26. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY-NC-ND 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 17000 math prompts (DAPO training distribution; thinking-enabled7–8B models); 100 optimization steps (default training; batch32); 8 responses per question (accuracy evaluation; temperature0.6/cap30000)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.06188v2) · Public paper entry; dataset/model files are separate resources · CC BY-NC-ND 4.0

## SimCT

**SimCT: Recovering Lost Supervision for Cross-Tokenizer On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.07711v5) · [PDF](https://arxiv.org/pdf/2605.07711v5) · [Formal](https://neurips.cc/virtual/2026/poster/153233) · [Code](https://github.com/sunjie279/SimCT)

**Task**: Transfer token supervision between language models with different tokenizers through a shared continuation space.

**Inputs and outputs**: Math or programming prompts generate student responses; teacher and student rescore shared-token and aligned-string continuations on the same text prefix.

**Teacher,student and feedback**: Qwen2.5-7B→Phi4-mini/Gemma2-2B and Phi4→Gemma use teacher-specific SFT warm starts before current-student OPD. Verification selects teacher targets where possible and quality filters apply otherwise.

**Sources and annotation**: Math prompts come from GSM8K, Orca-Math, OpenMathInstruct-1 and MATH excluding MATH500; code prompts come from OpenCodeInstruct, KodCode, TACO and CodeContests. Targets are teacher-generated rather than original dataset answers.

**Training,validation and testing**: All methods share the SFT checkpoint within pair/seed. Versionv5 evaluates GSM8K/MATH500/MBPP/LCBv6, with5 independent training seeds; exact overlap checks and source attribution are described in AppendixB.

**Generalization and leakage controls**: MATH500 is excluded from the original MATH prompt source, but this does not independently certify absence of all cross-source leakage. Five training-seed error bars differ from base-model5-decoding-seed statistics.

**Metrics and baselines**: Mean pass@1 and training-run standard deviations compare SimpleOPD, DSKD, ALM and GOLD. The four-benchmark average is not evidence for HumanEval, which is not the v5 main benchmark list.

**Budget**: Versionv5 uses8H20, response4096, temperature0.6/top-p0.95 and2 OPD epochs; SFT target generation needs8 teacher candidates per prompt. Shared-space rescoring adds conditional teacher work and is not exact full-original-vocabulary KL.

**Version and dates**: Read version: arXiv 2605.07711v5; first submission: 2026-05-08; revision date: 2026-11-26. These arXiv dates do not establish the conference publication date. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: The paper is CC BY4.0. AppendixB.4 Table3 reports MIT for GSM8K/Orca-Math/MATH, NVIDIA License for OpenMathInstruct-1, CC BY4.0 for OpenCodeInstruct, CC BY-NC4.0 for KodCode, mixed Apache/permissive terms for TACO and Apache/CC BY4.0 for CodeContests; it separately lists Apache-2.0 for Qwen, Gemma Terms and MIT for Phi/KDFlow. These author-reported source terms are not one blanket license for the generated mixture or author code repository.

**Scale and units**: 10000 SFT examples per teacher (warm-start corpus; 8 teacher responses sampled per prompt,1 retained); 5 independent training runs (per SFT/OPD setting; one evaluation per checkpoint); 2 OPD epochs (v5 recipe; batch64/lr1e-6)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.07711v5) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [SimCT author repository](https://github.com/sunjie279/SimCT) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## GeOPD

**Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing**

[Paper](https://arxiv.org/abs/2611.34700v2) · [PDF](https://arxiv.org/pdf/2611.34700v2) · [Project](https://github.com/YeeCharm/GeOPD)

**Task**: Ground remote-sensing answers in target evidence and spatial-reference context.

**Inputs and outputs**: A full aerial scene and question generate a short answer or option; teacher-only marked targets, reference boxes and visual facts guide supervision, while student counterfactuals mask only target pixels.

**Teacher,student and feedback**: Qwen3.5-4B/9B students use frozen initial self-teachers. GPT-6.1 Sol authors/revises QA and a separate model plus human spot-checks verifies referents, visual facts and boxes.

**Sources and annotation**: GeoContext draws on VRSBench/LRS-GRO/RS5M, sampling by source image. Each QA couples target/reference boxes, a spatial cue and atomic visual fact; ambiguous/unverifiable records are revised or removed.

**Training,validation and testing**: Five external aerial-image benchmarks are CHOICE, single-image GEOBench-VLM, OmniEarth, LHRS and HRVQA. Reported training/checkpoint configurations include a256-example development set, but the56-update training and selected-step42 release are distinct.

**Generalization and leakage controls**: AppendixC.2 finds no exact decoded-RGB/dimension SHA matches; perceptual hashing flags3 pairs at distance≤5, judged different scenes with CLIP similarities0.54–0.65. This is author-reported image screening, not universal semantic or pretraining decontamination.

**Metrics and baselines**: Four choice accuracies and HRVQA generation scores form an equal-weight mean; SFT/GRPO and several privileged-distillation baselines share training questions. Equal questions do not imply identical forward counts or compute.

**Budget**: The main recipe uses1 epoch, lr2e-6, top100+tail JSDα0.5, visual coefficient0.02 and4RTX PRO6000 Blackwell. Five scoring forwards and annotation/review cost add to student generation; total-cost comparisons must use the logged GPU-hour table.

**Version and dates**: Read version: arXiv 2611.34700v2; first submission: 2026-11-25; revision date: 2026-12-03. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 5394 verified QA pairs (GeoContext training; 2658 multiple-choice+2736 short-answer); 19428 distinct image paths (evaluation-manifest deduplication pool; against5394 training image files); 56 updates (training; 96 questions×4 responses)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.34700v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [GeOPD author entry](https://github.com/YeeCharm/GeOPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## PreserveReward

**PreserveReward: Reliable Consistency Reward Modeling for Image Editing via Dual-Teacher On-Policy Self-Distillation**

[Paper](https://arxiv.org/abs/2611.34446v1) · [PDF](https://arxiv.org/pdf/2611.34446v1)

**Task**: Score preservation of non-edited image content and use that reward to post-train an image editor.

**Inputs and outputs**: Inputs are an edit instruction plus source/edited images; the reward model generates reasoning and a0–25 score. Local/joint teachers additionally receive matched crops; the downstream editor generates candidate edits.

**Teacher,student and feedback**: Qwen3.5-9B/Qwen3.8-27B reward students use EMA visual teachers and reference-score regression. Qwen3.8-27B grounds targets; Qwen3.5-397B filters localization quality, preserving the corrected model identity.

**Sources and annotation**: Training combines EditScore and EditHF-1M reference preservation scores with localized visual evidence; the primary description does not establish that every score is human-annotated. EBench pairwise evaluation preferences are derived from human preservation annotations for shared source/instruction edits.

**Training,validation and testing**: Reward evaluation uses EditReward-Bench/Compass consistency subsets and EBench-18K high-level tests; downstream RL evaluates GEdit v1/v2 and KRIS. A dedicated training validation split, checkpoint-selection rule and exact cross-source deduplication are not specified.

**Generalization and leakage controls**: Human pairwise reward alignment and downstream GPT6.1Sol-judged image-edit scores are different targets. Score-MSE supervision contributes substantial gain before distillation, so base-to-full differences are not solely OPD effects.

**Metrics and baselines**: Pairwise accuracy compares reward/VLM baselines; downstream GEdit and1–5 KRIS scales are separate. The expected candidate-squared-error projection budget0.01 and first-order gradient routing do not guarantee finite-step correctness.

**Budget**: Reward training uses1 epoch/lr2e-6/warm10/EMA0.95/distillation0.25; downstream LoRA64 uses lr3e-4/group16. Hardware/full wall time, grounding/filtering calls and total downstream-RL cost are not fully disclosed.

**Version and dates**: Read version: arXiv 2611.34446v1; first submission: 2026-11-25; revision date: 2026-11-25. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 12231 training samples (reward-model corpus; 10000 EditScore+2231 EditHF-1M); 96 prompts per batch (reward training; one response each); 16 candidate edits per instruction (downstream GRPO; Qwen-Image-2.1)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.34446v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [Qwen-Image-2.1 model](https://huggingface.co/Qwen/Qwen-Image-2.1) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Visual Cue OPD

**VC-OPD: Learning to See What Matters via Visual Cue On-Policy Self-Distillation**

[Paper](https://arxiv.org/abs/2611.32292v1) · [PDF](https://arxiv.org/pdf/2611.32292v1)

**Task**: Transfer visual-cue-assisted reasoning into plain-image students.

**Inputs and outputs**: Image–question inputs produce reasoning answers; a larger model generates question-specific cues without final answers, which only the teacher sees.

**Teacher,student and feedback**: Qwen3-VL2/4/8B students start from original bases; self-teachers are GRPO-warmed then frozen. Cue filtering uses verified answers, initial-student8-sample success and teacher success with the cue.

**Sources and annotation**: ViRL39K contains verifiable reasoning/answer samples across STEM and social-science domains, with diagrams, charts, tables and documents. Black-box cue generation supplements these labels rather than eliminating annotation requirements.

**Training,validation and testing**: Public test sets include mini MathVerse vision/text variants, mini MathVista/MathVision, DynaMath, WeMath, MMMU-Pro variants and HallusionBench. Retained cue-library size and a separate development-based checkpoint-selection protocol are not specified.

**Generalization and leakage controls**: Teacher warmup and multi-sample cue filtering change teacher capability and data selection simultaneously. Public test usage does not establish source-image/question deduplication; teacher cue-assisted training scores are not independent test results.

**Metrics and baselines**: STEM and general visual macro means compare multiple open VLMs and post-training methods; teacher-warmup ablations must be separated from cue-only effects. Some model/MathVision pairs regress.

**Budget**: Training uses1 epoch, lr2e-6, prompt8192/response4096, top100 JSDα0.5; evaluation is greedy with a deterministic Qwen3.5-27B judge. Cue generation, filtering and teacher GRPO budgets are additional and incompletely quantified.

**Version and dates**: Read version: arXiv 2611.32292v1; first submission: 2026-11-24; revision date: 2026-11-24. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 39000 multimodal source samples (ViRL source corpus; approximately, filtered cue count unreported); 8 responses per filtering prompt (cue admission; student1–7 correct; teacher≥7 correct); 96 prompts per batch (training; 8 generated responses each)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.32292v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## Rethinking Reasoning Effort

**Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning?**

[Paper](https://arxiv.org/abs/2611.32131v1) · [PDF](https://arxiv.org/pdf/2611.32131v1)

**Task**: Learn separable reasoning-effort tiers while preserving high-effort capability and testing transfer to agent formats.

**Inputs and outputs**: A task and effort request produce reasoning plus an answer or agent action; tier-specific teachers guide sampled student tokens. Dense-anchor RL later constrains high effort and penalizes lower-tier length.

**Teacher,student and feedback**: GLM4.5-Air/Qwen3-8B studies first consolidate effort teachers by OPD; RecipeII uses DeepSeekV4Flash/GLM. Reference KL in later RL is a preservation regularizer, not by itself proof of distillation.

**Sources and annotation**: Compression uses AIME and IFEval prompts; HMMT/IFBench test related-domain transfer. GLM's original mixture includes general-agent/science tasks, while format-transfer and RecipeI/II train on different single-turn subsets.

**Training,validation and testing**: AppendixA distinguishes experiment-specific training mixtures and24 shared versus33 GLM benchmarks. RecipeII's single-turn training is evaluated on interactive agents; benchmark-specific checkpoint/aggregation rules are not interchangeable.

**Generalization and leakage controls**: Reasoning-only OPD can fail to order effort on unseen agent formats; adding agent data changes exposure. AIME/IFEval training usage prevents broadly describing every same-domain evaluation as unseen data.

**Metrics and baselines**: Automatic verifiers and benchmark-specific LLM judges yield accuracy/reward scores; token-length ratios are aggregated per benchmark. Discrete-tag and natural-language effort requests, OPD and length-RL controls have separate conditions.

**Budget**: Dense OPD uses15/20-step checkpoints; RecipeII trains20/25 steps with batch256/lr1e-6/β0.5 and32K test caps. Teacher construction and preceding OPD are additional; step counts do not establish complete GPU-hour cost.

**Version and dates**: Read version: arXiv 2611.32131v1; first submission: 2026-11-24; revision date: 2026-11-24. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY-NC-SA 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 30000 base prompts (GLM compression/distillation source; paired with3 effort tiers); 90000 effort-conditioned entries (expanded training set; not90000 distinct base questions); 24 shared benchmarks (paired suite; GLM full suite33,DeepSeek24)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.32131v1) · Public paper entry; dataset/model files are separate resources · CC BY-NC-SA 4.0

## HuluOPD

**HuluOPD: Unifying Heterogeneous Medical Specialists into One Lightweight Model with Unlabeled Prompts**

[Paper](https://arxiv.org/abs/2611.32021v1) · [PDF](https://arxiv.org/pdf/2611.32021v1)

**Task**: Consolidate five heterogeneous medical imaging specialists into a lightweight generalist.

**Inputs and outputs**: Image–question prompts elicit diagnosis, recognition/localization answers, selected option sets, or reports/captions. Modality routing selects the teacher; no3D or video task is established.

**Teacher,student and feedback**: DentVLM and trained Qwen3.5-9B/InternVL3.5-8B specialists teach HuluMed4B/Qwen3.5-0.8B. Students use unlabeled prompts, but specialist teachers first train on29K–380K labeled image-question-answer examples for3 epochs.

**Sources and annotation**: More than90 public datasets form the corpus and held-out benchmark, spanning over100 subtasks. Teacher warmup uses10K–50K responses per modality, while unified training uses a selected344K-prompt mixture.

**Training,validation and testing**: HuluOPDBench uses held-out source test splits; dental evaluation is external DentVLM, with other third-party ultrasound/pathology/retinal benchmarks. The authors report image-by-image duplicate/near-duplicate exclusion, but a separate validation/selection protocol is not fully specified.

**Generalization and leakage controls**: Author-reported image deduplication does not establish independent clinical validation or patient-level separation across all90-plus sources. Unlabeled student training does not remove the teachers' labeled-data dependence.

**Metrics and baselines**: VQA uses Qwen3.8-27B-judged answer accuracy; VQA-MS uses mean F1 of selected option sets, not segmentation F1. Report/caption generation uses Longformer-large BERTScore-F1 with greedy decoding;13-QA averages exclude5 generation scores.

**Budget**: Warmup is1 epoch with frozen vision; unified OPD uses2 epochs/10760 updates/batch64/lr2e-7 and3% warmup, training temperature0.7/top-p0.8/top-k20. Specialist training and cached warmup answers add substantial separate cost; hardware/complete wall time remain unclosed.

**Version and dates**: Read version: arXiv 2611.32021v1; first submission: 2026-11-24; revision date: 2026-11-24. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 914000 image-question prompts (distillation source pool; five modalities, reference answers unused); 47000 test items (HuluOPDBench; four modalities,no dental part); 131922 test items (all reported benchmarks; includes third-party/dental tests); 344000 prompts (unified OPD subset; 2 epochs)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.32021v1) · Public paper entry; dataset/model files are separate resources · CC BY 4.0

## cOPD Dual Branch

**Contrastive On-Policy Distillation via Dual-Branch Supervision**

[Paper](https://arxiv.org/abs/2611.28359v1) · [PDF](https://arxiv.org/pdf/2611.28359v1)

**Task**: Use strong/weak-teacher contrast to improve reasoning, instruction constraints and abstaining QA.

**Inputs and outputs**: Math and instruction prompts produce answers; SQuAD2.0 supplies a context/question requiring an answer or abstention. Teacher comparisons operate on student-generated prefixes.

**Teacher,student and feedback**: Three configurations compare post-training level or scale within JustRL/Qwen/Llama families. Training prompts retain cases with at least1 correct strong-teacher response and zero correct weak-teacher responses among8 samples each.

**Sources and annotation**: DAPO and IF-RLVR provide verified outcomes; SQuAD2.0 includes answerable/unanswerable references. SQuAD filtered training sizes are8080/16359, with unanswerable fractions26.51%/49.91% for Qwen/Llama.

**Training,validation and testing**: IF holds out7000 prompts then excludes grader-invalid cases for any compared model to form shared subsets. Math evaluates four competition sets plus OmniMath, and QA uses the full official dev split; independent checkpoint selection is unspecified.

**Generalization and leakage controls**: Teacher-success filtering changes data difficulty and teacher dependence; removing invalid IF-grader cases conditions reported accuracy. Format failure explains part of one W2S comparison, so low scores are not purely capability deficits.

**Metrics and baselines**: Math pools competition questions for Pass@16 and reports OmniMath Pass@1 separately; QA reports EM/F1/correct abstention. FKL/RKL/JSD, MAD-OPD and W2S controls do not share identical format robustness.

**Budget**: AppendixA uses3 epochs,64 prompts×4, lr1e-6, top16 support and max7168 math/4096 others. Dual-teacher8-answer prescreening and reference refreshes add cost beyond supervised-token sparsity.

**Version and dates**: Read version: arXiv 2611.28359v1; first submission: 2026-11-20; revision date: 2026-11-20. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 6016 prompts (JustRL filtered DAPO training; Qwen configuration7488); 7000 prompts (original IF holdout; common-valid subsets6900/6906); 11873 questions (SQuAD2.0 official dev; full split)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.28359v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## PBSD

**Preference-Based Self-Distillation: Beyond KL Matching via Reward Regularization**

[Paper](https://arxiv.org/abs/2605.05040v2) · [PDF](https://arxiv.org/pdf/2605.05040v2) · [Code](https://github.com/LucasXinYu/PBSD)

**Task**: Replace token-KL matching with online preference-based privileged self-distillation.

**Inputs and outputs**: Math problems or tool-use requests produce student-negative and teacher-positive responses; a sequence-log-ratio preference margin trains the student without demonstrations at inference.

**Teacher,student and feedback**: Qwen3-1.7/4/8B-Instruct uses a fixed initial teacher conditioned on demonstrations/solutions. Teacher positives are assumed preferable in practice, not guaranteed by a true-reward oracle.

**Sources and annotation**: OpenThoughts supplies math solutions and ToolAlpaca supplies expected tool actions. Fresh student/teacher responses create training pairs; teacher generation is an extra supervision source.

**Training,validation and testing**: The main table reports final500-step checkpoints, while AppendixF.10 separately reports best-within-budget and up-to1000-step runs. AIME24/25/HMMT test math and the94-example ToolAlpaca split tests tools.

**Generalization and leakage controls**: Final-checkpoint reporting reduces peak-selection ambiguity in the main table but does not establish full source/benchmark decontamination. OOD GPQA/LCB results include regressions and should not become universal retention claims.

**Metrics and baselines**: Math uses Avg@12, tools top1 accuracy, with3-seed standard deviations. SFT/GRPO/DAPO/OPSD/SDFT/SRPO share broad settings but differ in supervision and sampling costs.

**Budget**: LoRA64/alpha128 on8H100 uses AdamW/lr5e-6/batch32; students and teachers each generate1 response at training1024/T1.1. Teacher positives and any correctness gating/resampling must be accounted separately.

**Version and dates**: Read version: arXiv 2605.05040v2; first submission: 2026-05-06; revision date: 2026-08-21. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 30000 problem-solution pairs (maximum math training subset; OpenThoughts); 4046 requests (ToolAlpaca train; 94 test requests); 500 steps (main final-checkpoint budget; evaluate every50 steps)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.05040v2) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [PBSD author repository](https://github.com/LucasXinYu/PBSD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## UniSD

**UniSD: Towards a Unified Self-Distillation Framework for Large Language Models**

[Paper](https://arxiv.org/abs/2605.06597v3) · [PDF](https://arxiv.org/pdf/2605.06597v3) · [Code](https://github.com/Ahren09/UniSD) · [Project](https://unifiedsd.github.io/)

**Task**: Study reliability-aware self-distillation across science, commonsense, code and tools.

**Inputs and outputs**: Text questions produce choices/answers, Python programs or exact tool calls. Primary teachers see gold answers/rationales/code, while auxiliary contexts serve reliability probes rather than deployment inputs.

**Teacher,student and feedback**: Qwen2.5-7B is primary, with additional Qwen/Llama/Gemma models; student samples receive weighted FKL, optional EMA, token contrast or hidden-state matching. Gold-conditioned teachers mean this is not unlabeled self-supervision.

**Sources and annotation**: English benchmark text and Python code supply task-specific references. Auxiliary retrieval excludes the current item;4 generated negatives yield1 selected negative without execution-based correctness filtering.

**Training,validation and testing**: ScienceQA transfers to GPQA448 and MBPP to HumanEval164, both evaluation only. Final1-epoch checkpoints use greedy evaluation; Wilson intervals describe fixed-checkpoint test-item uncertainty, not repeated training seeds.

**Generalization and leakage controls**: Task-adjacent OOD transfer does not eliminate shared-source/pretraining overlap. Provider-declared benchmark licenses, answer-bearing teacher contexts and near-uniform reliability weights must remain explicit.

**Metrics and baselines**: Choices use accuracy, code pass@1 and tools exact action/all-argument matching; six-task averages compare GKD/EMA and UniSD variants. Energy estimates use TDP/utilization/PUE rather than metered power.

**Budget**: Training uses6A10080G, LoRA64/128/drop0.05, lr2e-5/10% warmup and1 epoch, with prompt3072/response1024 and temperature0.7. Multicontext generation and cache construction add costs beyond the per-million-token energy estimate.

**Version and dates**: Read version: arXiv 2605.06597v3; first submission: 2026-05-07; revision date: 2026-11-05. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper is CC BY-SA4.0; Table3/AppendixC.2 separately declare ScienceQA CC BY-NC-SA4.0, GPQA/MBPP CC BY4.0, HumanEval MIT, CoS-E BSD-3-Clause and ToolAlpaca Apache-2.0. GPQA asks users not to publish question text/images; the authors plan code-only Apache-2.0 release, excluding data/caches/generated samples/weights, and model families retain Apache/Qwen Research/Llama/Gemma terms separately.

**Scale and units**: 12726 examples (ScienceQA train; 4241 evaluation); 9741 examples (CoS-E train; 1221 evaluation); 120 programming examples (MBPP train; 257 evaluation); 4046 tool examples (ToolAlpaca train; 68 evaluation)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.06597v3) · Public paper entry; dataset/model files are separate resources · CC BY-SA 4.0
- [UniSD author implementation entry](https://github.com/Ahren09/UniSD) · Primary-paper-linked entry; file-level access requirements are not specified here · Apache-2.0, author-stated
- [GPQA source dataset](https://huggingface.co/datasets/Idavidrein/gpqa) · Provider terms ask not to publish question text or images online · CC BY4.0 for data; MIT for accompanying code
- [ToolAlpaca source](https://github.com/tangqiaoyu/ToolAlpaca) · Primary-paper-linked entry; file-level access requirements are not specified here · Apache-2.0, provider-declared

## Prune-OPD

**Prune-OPD: Efficient and Reliable On-Policy Distillation for Long-Horizon Reasoning**

[Paper](https://arxiv.org/abs/2605.07804v3) · [PDF](https://arxiv.org/pdf/2605.07804v3) · [Code](https://github.com/yangzhch6/Prune-OPD)

**Task**: Reduce unreliable long-horizon OPD supervision while adapting future rollout limits.

**Inputs and outputs**: DAPO math prompts produce current-student reasoning and answers; teacher–student top16 overlap identifies prefix drift and attenuates suffix rewards.

**Teacher,student and feedback**: Five DeepSeek/Qwen/Skywork pairs test same-size, larger-teacher and high-compatibility settings. Teacher token scores drive distillation; final-answer checks provide diagnostics rather than local token ground truth.

**Sources and annotation**: DAPO supplies math questions/answers; overlap and top-p acceptance are computed from model predictions, not independently annotated prefix reliability labels.

**Training,validation and testing**: AMC23/AIME24/25/HMMT24/25 evaluate held-out reasoning. Main setup starts2048 while appendix low-compatibility settings use1024; a separate validation selection/deduplication protocol is not fully established.

**Generalization and leakage controls**: High compatibility can retain long windows with little savings, and threshold changes can reduce accuracy. A cumulative bad event is irreversible, so later recovery may be downweighted rather than proved useless.

**Metrics and baselines**: Reported sampled pass@1/appendix Avg@16, overlap, reliable length and relative training time are distinct. Full OPD, fixed truncation and random pruning controls isolate different effects; R0 still leaves loss weight0.5.

**Budget**: Training uses lr1e-6/T1/top16, γ0.7/wdrop0.01/wbase0.5, with100-token length updates and patience3. Hardware and end-to-end teacher preparation are unspecified; table/prose40.6% versus35.7% time-reduction conflict remains source-specific.

**Version and dates**: Read version: arXiv 2605.07804v3; first submission: 2026-05-08; revision date: 2026-06-01. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY-NC-SA 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 17000 training prompts (DAPO source; shuffled each run); 203 training updates (reported recipe; 64 prompts×4 responses); 1024 tokens (minimum dynamic response cap; maximum12288,initial2048 in main setup)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.07804v3) · Public paper entry; dataset/model files are separate resources · CC BY-NC-SA 4.0
- [Prune-OPD author repository](https://github.com/yangzhch6/Prune-OPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## ErrOPD

**ErrOPD: When Does On-Policy Distillation Transfer Teacher Errors?**

[Paper](https://arxiv.org/abs/2605.08737v2) · [PDF](https://arxiv.org/pdf/2605.08737v2) · [Code](https://github.com/LiXin97/ErrOPD) · [Project](https://lixin.ai/ErrOPD/)

**Task**: Measure when teacher-injected errors transfer through different on-policy objectives.

**Inputs and outputs**: Listwise inputs contain8 product/review IDs and require a JSON score list preserving each ID exactly once. Additional SQL/NER/math tasks use their own validators and output formats.

**Teacher,student and feedback**: Task-SFT teacher/student pairs receive injected early-stop or duplicate-ID errors in teacher targets. Student rollouts support sampled/full-vocabulary RKL or teacher-sampled-token FKL; label corruption is controlled rather than naturally occurring safety failure.

**Sources and annotation**: ESCI relevance labels become gains3/2/1/0 and target scores10/7/4/0. Fashion helpfulness0–10 is generated by Gemini2.5Pro;10 test lists repeat an input ID, capping strict validity at95.3%.

**Training,validation and testing**: ESCI preserves query-level source splits; checkpoints evaluate at14/28/42 steps using4 sampled responses per prompt and strict greedy validity. Ten-thousand bootstrap resamples vary prompts and training seeds.

**Generalization and leakage controls**: Distillation prompts reuse task fine-tuning questions, while transmission is read on held-out prompts. Controlled format/content errors do not establish universal protection against semantic errors, and longer budgets can transmit initially rare errors.

**Metrics and baselines**: Error share, strict validity and task quality differ. FKL, sampled/full-vocabulary RKL and SeqKD change estimators/budgets; delayed transmission within42 steps is not permanent immunity.

**Budget**: Default128 prompts×1,512-token cap,T1/top-p1,AdamW lr1e-6 and correction cap5 run on B200. Approximately2300GPUh includes all launched runs versus2100 reported-experiment GPUh; math uses a separate30-step/long-response recipe.

**Version and dates**: Read version: arXiv 2605.08737v2; first submission: 2026-05-09; revision date: 2026-10-12. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 1800 query lists (ESCI training; 200 evaluation lists); 1795 review lists (Fashion training; 212 evaluation lists); 42 updates (default injection experiment; 3–5 training seeds per cell)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.08737v2) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## OPHSD

**Training with Harnesses: On-Policy Harness Self-Distillation for Complex Reasoning**

[Paper](https://arxiv.org/abs/2605.08741v1) · [PDF](https://arxiv.org/pdf/2605.08741v1) · [Formal](https://neurips.cc/virtual/2026/poster/149380) · [Code](https://github.com/zzy1127/OPHSD-On-Policy-Harness-Self-Distillation)

**Task**: Internalize draft–verify and plan–solve harness behavior into a standalone reasoning model.

**Inputs and outputs**: Legal cases, reaction equations or math questions produce charge labels, reaction types or reasoning answers. A training harness builds retrieved precedents or reference-assisted plans for the teacher.

**Teacher,student and feedback**: Qwen3-8B uses a frozen initial self-teacher with dynamic harness context. Text memory uses labeled examples; math planning reads reference answers during training, removed from harness-baseline evaluation.

**Sources and annotation**: CAIL2018 supplies215-class charges and USPTO supplies10-class reaction labels; DeepMath provides math problems. Authors report a training/test contamination filter, while the text harness evaluation repopulates memory from earlier labeled test-stream examples.

**Training,validation and testing**: Text trains300 steps/evaluates every15; math150/every10 with4 runs. Highest test-evaluation scores over training are reported, not independently validation-selected endpoints.

**Generalization and leakage controls**: Earlier labeled test examples in baseline memory are a transductive information condition, not fully unlabeled held-out testing. Test-peak selection may be optimistic, and GPT4o cite-rate is behavior annotation rather than validated citation accuracy.

**Metrics and baselines**: LawBench F1, USPTO accuracy and math pass8 differ. Paper prose calls the objective reverse KL but Equation3/AppendixA write teacher||student, whereas inherited implementation evidence identifies student||teacher.

**Budget**: Shared training uses8H100/lr1e-6/batch64/response8192. Retrieval selects5 draft/5 confirming/5 challenging neighbors; math planning4096/T0.3 and solving8192/T0.6 add generation beyond the direct student rollout.

**Version and dates**: Read version: arXiv 2605.08741v1; first submission: 2026-05-09; revision date: 2026-05-09. These arXiv dates do not establish the conference publication date. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 10000 examples per text task (CAIL/USPTO training; two independent task runs); 10000 math problems (DeepMath training; 10 percent OlympiadBench evaluation subset); 40 traces per configuration (cite-rate annotation; GPT4o binary judgments)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.08741v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [OPHSD author repository](https://github.com/zzy1127/OPHSD-On-Policy-Harness-Self-Distillation) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## COPSD

**Crosslingual On-Policy Self-Distillation for Multilingual Reasoning**

[Paper](https://arxiv.org/abs/2605.09548v1) · [PDF](https://arxiv.org/pdf/2605.09548v1) · [Code](https://github.com/cisnlp/COPSD) · [Data](https://huggingface.co/datasets/yihongLiu/COPSD-AfriMGSM-TrainDataset)

**Task**: Transfer English-accessible reasoning into separately trained low-resource-language models.

**Inputs and outputs**: Students receive translated questions and produce target-language thinking and answers; teachers additionally receive the English original and English solution. Target-language thinking prefixes are used in training and inference.

**Teacher,student and feedback**: Qwen3-1.7/4/8B models use a frozen same-base teacher with full-vocabulary distillation. Gemini3Flash translates questions, so no target-language rationale does not mean no external model or English supervision.

**Sources and annotation**: OpenThoughts provides English step-by-step solutions; only questions are translated into the17 AfriMGSM African languages. Correctness uses reference-answer checks rather than target-language reasoning annotations.

**Training,validation and testing**: Models save every5 steps and select the best checkpoint on1024-budget test performance, then reuse it for2048/4096 budgets. AfriMGSM and PolyMath evaluate separate question sets, but selection is not independent of the reported test.

**Generalization and leakage controls**: Fifty-one language-specific models are not one multilingual generalist. Translation quality, boxed-format adherence and language mixing affect scoring; exact source/benchmark decontamination is not established.

**Metrics and baselines**: Pass@12 is any correct among12 responses, distinct from average accuracy. GRPO uses500 steps×8/16K versus COPSD100×1/2048, so method scores do not represent matched total sampling budgets.

**Budget**: COPSD uses LoRA64/128, lr5e-6/batch32/100 steps/T1.1 on8A100 or4H200. Teacher and translation costs remain; paper RKL versus inherited default-script FKL evidence stays separate.

**Version and dates**: Read version: arXiv 2605.09548v1; first submission: 2026-05-10; revision date: 2026-05-10. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 500 English problem-solution pairs (OpenThoughts seed set; translated into17 languages); 51 trained models (language-by-size runs; 17 languages×3 scales); 250 test questions per language (AfriMGSM; PolyMath125 per language separately)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.09548v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [COPSD author repository](https://github.com/cisnlp/COPSD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## EffOPD

**Learning to Foresee: Unveiling the Unlocking Efficiency of On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.11739v3) · [PDF](https://arxiv.org/pdf/2605.11739v3) · [Formal](https://neurips.cc/virtual/2026/poster/154435) · [Code](https://github.com/caiyuchen-ustc/EffOPD)

**Task**: Accelerate capability-aligned OPD by extrapolating early parameter-update directions.

**Inputs and outputs**: Math/code prompts produce student responses scored by an RL-tuned same-base teacher. Candidate parameter extrapolations are accepted using a small training-pool question set.

**Teacher,student and feedback**: Students span1.5B–32B and teachers are corresponding RL-tuned models, with an additional14B teacher for8B. Teacher token feedback and verifier-based extrapolation acceptance are different signals.

**Sources and annotation**: DeepMath103K and Eurus code prompts support post-training; teacher models include public and locally trained RL checkpoints. The acceptance set is drawn from training rather than supplied as a new annotated validation benchmark.

**Training,validation and testing**: Extrapolation triggers at steps1/2/4 and tests up to5 candidates on50 fixed training questions. Codeforces/TACO/AIME24/25/26/Minerva/GPQA are reported evaluations; independent checkpoint selection and complete overlap controls remain unspecified.

**Generalization and leakage controls**: Acceptance on training questions can overfit that criterion and does not guarantee test gains. Same-family capability alignment and stable low-rank directions do not establish behavior for arbitrary heterogeneous teachers.

**Metrics and baselines**: Task accuracy, update-step acceleration and parameter norm/rank statistics are distinct. RL controls differ in rollout count and maximum length, so>3× fewer steps is not automatically>3× end-to-end compute savings.

**Budget**: AppendixD.2 OPD uses3 epochs/lr1e-6, prompt2048/response16384 on8 or32H20-96GB; RL uses512 effective batch×16 responses/max20480. Extrapolation validations and teacher RL preparation add cost.

**Version and dates**: Read version: arXiv 2605.11739v3; first submission: 2026-05-12; revision date: 2026-05-21. These arXiv dates do not establish the conference publication date. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 50 training questions (extrapolation acceptance set; not independent held-out evaluation); 5 candidate parameter sets (per extrapolation search; sequential acceptance/revert); 1024 prompts per update (OPD batch; one response each)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.11739v3) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [EffOPD author repository](https://github.com/caiyuchen-ustc/EffOPD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Robo-MOPD

**Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation**

[Paper](https://arxiv.org/abs/2611.30997v1) · [PDF](https://arxiv.org/pdf/2611.30997v1)

**Task**: Consolidate two simulator robot planners into one9B model while freezing low-level control.

**Inputs and outputs**: Instructions, prior tool feedback and multiview images produce reasoning/tool calls, not direct motor actions; each planning turn differs from a motor-control step.

**Teacher,student and feedback**: Qwen3.5-9B specialist/student planners freeze vision and VLA controllers; Qwen3.8-27B supplies adapted demonstrations. Domain teachers score current-student tokens while episode outcomes filter groups rather than enter the distillation loss.

**Sources and annotation**: Demonstrations are verified on training scene states; experts first receive single-domain SFT plus6 online-RL rounds. Training scenes11–44 are disjoint from evaluation states, with at most16 sampled planner turns per episode.

**Training,validation and testing**: All consolidation methods start from shared SFT and report fixed round8. RoboCasa Seen/Unseen denotes RLDX1 controller-pretraining tasks, not wholly unseen planner tasks; scene seeds are the planner holdout unit.

**Generalization and leakage controls**: Task pools exclude saturated/unsolvable tasks and use single-run simulator tests, limiting real-robot extrapolation. Equal rollout schedules can yield different retained sets/update counts.

**Metrics and baselines**: Completion rates average the two domain overalls equally rather than pooling800/250 episodes. Weight averaging, task arithmetic, specialist SFT and online RL are separate controls.

**Budget**: Eight rounds use32 groups×6 episodes per domain, batch128 planner turns/lr1e-6, PPO0.20/0.28 and negative cap3. Teacher six-round RL, shared-SFT preparation and simulation cost are additional; hardware totals are not established.

**Version and dates**: Read version: arXiv 2611.30997v1; first submission: 2026-11-23; revision date: 2026-11-23. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 55781 verified turns (shared SFT data; not episodes); 3072 simulation episodes (eight consolidation rounds; 384 per round across two domains); 800 episodes (LIBERO-PRO test; 80 tasks×10 scene states); 250 episodes (RoboCasa365 test; 50 tasks×5 seeds)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.30997v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## Long-Document Agent Post-Training

**Post-Training Agents for Long-Document Reasoning**

[Paper](https://arxiv.org/abs/2611.30090v1) · [PDF](https://arxiv.org/pdf/2611.30090v1)

**Task**: Post-train long-document work agents against expert rubrics while tracking accuracy and spend.

**Inputs and outputs**: Professional PDFs and expert workflow questions lead to files/answers; training PDFs become Markdown via GPT5.4Mini, while evaluation includes text and up to16 page images in262144 tokens.

**Teacher,student and feedback**: KimiK2.7's current adapter acts as no_grad teacher in round1 using prewritten GPT5.6Sol criterion feedback; rounds2/3 use GPT5.4Mini rubric-reward RL, not further isolated OPD.

**Sources and annotation**: Experts write professional questions and atomic rubrics across10 domains, averaging about11 criteria with maximum30. Severity-weighted primary-intent rewards and dodged-bullet penalties are different from strict all-criteria success.

**Training,validation and testing**: Round1 and round2 pools are disjoint; round3 reuses round2's865 tasks. GDP.pdf strict success averages4 runs for M2, while other cells/rubric rates have separate single-run scopes.

**Generalization and leakage controls**: Two of3 M3 GDPval runs were discarded for non-delivery, so the remaining run is not a robust3-run mean. Leaderboard reference accuracy and separately measured tokens do not form a matched-harness cost comparison.

**Metrics and baselines**: Strict pass, criterion reward,≥90% counts, tokens and turns must remain separate; full R2 gains cannot be assigned to round1 OPD. GPT reference scores use a different document pipeline.

**Budget**: Training uses64H200,LoRA32/lr1e-5/batch64×8; RL caps65536 response tokens. Round1 reserves teacher-context space before generation and rejects truncated samples; rendering, feedback and judging calls are extra costs.

**Version and dates**: Read version: arXiv 2611.30090v1; first submission: 2026-11-23; revision date: 2026-11-23. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 1465 nominal training tasks (expert collection; 73609 source pages;20 overlong tasks filtered); 600 tasks (round1 pool; round2 uses disjoint865); 100 tasks (GDP.pdf holdout; GDPval220 separately)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.30090v1) · Public paper entry; dataset/model files are separate resources · CC BY 4.0

## Recurrent Computation KD

**Bridging Teacher-Student Capability Gaps with Recurrent Computation**

[Paper](https://arxiv.org/abs/2611.28603v1) · [PDF](https://arxiv.org/pdf/2611.28603v1)

**Task**: Test whether recurrent student computation improves learning from stronger teachers.

**Inputs and outputs**: Educational text supports next-token pretraining; math prompts produce short greedy answers after architecture conversion and mixed teacher-forced/on-policy distillation.

**Teacher,student and feedback**: Self-trained approximately0.4B students or converted Qwen2.5-0.5B use vanilla teachers. Alternating steps mix0.5CE+0.5FKL on reference solutions with0.5CE+0.5RKL on512 sampled student solutions, capped at512 rollout tokens.

**Sources and annotation**: OpenMathInstruct2 synthesizes problems/solutions from GSM8K and MATH training sets. Pretraining shares a source pool across teachers/students with different data orders; teacher scale and pretraining-token budget vary together.

**Training,validation and testing**: The shuffled train5M split holds4096 validation pairs; GSM8K1319 and MATH500 are evaluation only. Each condition has one training run, with matched data/order across architecture controls.

**Generalization and leakage controls**: No additional decontamination is performed, preserving synthetic-source overlap risk. Fixed backbone size does not fix added parameters/FLOPs, and latency measured without prefill cannot be generalized to every converted model.

**Metrics and baselines**: Pretraining BPB and GSM8K/MATH accuracy compare vanilla,looped,recurrent,teacher-forced and no-teacher controls. Greedy caps192/512 can truncate MATH; architecture gains and OPD gains are separate.

**Budget**: Self-trained post-training uses2.49B tokens and Qwen conversion2.3B; converted training uses8H100, lr2e-5 plus1e-4 new feedback projections. Recurrent training has3 parallel passes and sequential prompt consumption, so one decode pass is not free training/prefill.

**Version and dates**: Read version: arXiv 2611.28603v1; first submission: 2026-11-21; revision date: 2026-11-21. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header uses the arXiv non-exclusive license. The primary appendix reports FineWeb-Edu under ODC-By1.0 plus Common Crawl terms, OpenMathInstruct2 CC BY4.0 and GSM8K MIT; these source terms do not license all trained models or code, whose separate terms remain unresolved.

**Scale and units**: 100000000000 source tokens (FineWeb-Edu release; 1823 shards,last shard held out); 4995904 problem-solution pairs (post-training examples; 4096 held out from train5M); 4746 updates (self-trained post-training; converted Qwen4384 updates)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.28603v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [FineWeb-Edu source](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu) · Primary-paper-linked entry; file-level access requirements are not specified here · ODC-By1.0 plus Common Crawl terms, author-reported
- [OpenMathInstruct2 source](https://huggingface.co/datasets/nvidia/OpenMathInstruct-2) · Primary-paper-linked entry; file-level access requirements are not specified here · CC BY4.0, author-reported

## Muted Distillation

**Muted Distillation: Sealing Reasoning from Teacher Unlocks Token-Efficient Agents**

[Paper](https://arxiv.org/abs/2611.28445v1) · [PDF](https://arxiv.org/pdf/2611.28445v1)

**Task**: Train document/spreadsheet agents with teacher-hidden student thinking and tail-only supervision.

**Inputs and outputs**: OfficeQA asks for evidence-based answers from Treasury bulletins; spreadsheet instructions require reusable programs tested on multiple workbooks. Student thought remains in generation but is hidden from teacher context.

**Teacher,student and feedback**: Qwen3.5-397B-A17B scores4/9/27B student tokens; only visible-answer/tool-call tails receive direct loss. Gold workbook cells and OfficeQA answers evaluate tasks, not local thought correctness.

**Sources and annotation**: OfficeQA draws on approximately89000 Treasury pages. SpreadsheetBench forum instructions have about3 workbook cases each; the agent sees only the first workbook and its program is replayed on every case in fresh containers.

**Training,validation and testing**: OfficeQA trains easy and tests Pro; Spreadsheet502/400 instructions are disjoint. OfficeQA caps120 turns,spreadsheets50; final checkpoints are139/154 steps, while best-checkpoint figures have a different selection scope.

**Generalization and leakage controls**: A test instruction succeeds only if all workbook cases pass; one visible workbook is not the full test distribution. Test-question bootstrap intervals do not measure training-seed stability, and larger-model endpoints can regress.

**Metrics and baselines**: Pass@1 and output tokens compare standard OPD, mask-think-tail, think-only,SFT and Dr.GRPO. Conditional successful-trajectory token savings do not establish proportional wall-clock or teacher-cost savings.

**Budget**: Training uses64K context/8192 tokens per turn,Adam lr1e-6/weight decay0.1,16 prompts×1 response per update. Teacher scoring remains necessary, and complete training hardware/GPU-hours are unspecified.

**Version and dates**: Read version: arXiv 2611.28445v1; first submission: 2026-11-21; revision date: 2026-11-21. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 113 easy questions (OfficeQA training; 133 Pro test questions); 502 instructions (Spreadsheet training; 400 expert-verified test instructions); 8 attempts per task (evaluation; mean pass@1,not best-of8)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.28445v1) · Public paper entry; dataset/model files are separate resources · CC BY 4.0

## Learning Dynamics / KL Routing

**When Students Fail to Learn from Teachers: Learning Dynamics of On-Policy Distillation**

[Paper](https://arxiv.org/abs/2611.27125v1) · [PDF](https://arxiv.org/pdf/2611.27125v1) · [Code](https://github.com/zhangxinnan123/learning-dynamic-opd)

**Task**: Route distribution-level correction to states poorly covered by sampled-token OPD.

**Inputs and outputs**: Math prompts or code instructions produce student responses; teacher-top-p coverage and underestimated teacher mass select local top16 FKL while other positions retain sampled OPD.

**Teacher,student and feedback**: Qwen3-1.7/4/8B students use8B nonthinking teachers from Base initialization and thinking teachers after SFT. Teacher mode and initialization change together, not as isolated factors.

**Sources and annotation**: DAPO supports math OPD and CodeR1-12K supports code OPD; SFT uses teacher-derived OpenThoughts responses. Diagnostic held-out prefixes are generated by teachers on AIME and differ from current rollout states.

**Training,validation and testing**: AIME24/25/26 and AMC23 evaluate math; HumanEval+/MBPP+/LCBv6 evaluate code. Base200-step and SFT100-step panels use different lengths/modes; exact independent selection and contamination auditing remain unspecified.

**Generalization and leakage controls**: Teacher-generated held-out diagnostic prefixes test local dynamics, not independent task transfer. Strong overlap may still coexist with repetitive collapse, and shared-parameter updates exceed independent-softmax theory assumptions.

**Metrics and baselines**: Avg@8 averages8 responses; Best@8 resamples with replacement and is not original-eight any-correct. Sampled OPD,EOPD and AOPD provide routing controls; small per-step overhead is not zero end-to-end cost.

**Budget**: Training uses128 prompts×1/lr1e-6,Base response4096 versus SFT16384,ratio correction[0.5,2] and token means. Local FKL retains original teacher mass without topK renormalization; current default-script threshold differs from the paper.

**Version and dates**: Read version: arXiv 2611.27125v1; first submission: 2026-11-20; revision date: 2026-11-20. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 400000 prompt-response pairs (OpenThoughts3 SFT; 50000 prompts×8 responses); 12000 coding examples in named source (CodeR1-12K; not112K); 8 responses per prompt (evaluation; Avg@8 and replacement-bootstrap Best@8)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.27125v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [CodeR1-12K source dataset](https://huggingface.co/datasets/ganler/code-r1-12k) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established
- [Learning Dynamics author repository](https://github.com/zhangxinnan123/learning-dynamic-opd) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## Future-OPSD

**Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation**

[Paper](https://arxiv.org/abs/2611.26954v1) · [PDF](https://arxiv.org/pdf/2611.26954v1) · [Code](https://github.com/Jingchensun/future-opsd) · [Project](https://jingchensun.github.io/future-opsd/)

**Task**: Learn video foresight from past/future pairs without training answer or rationale labels.

**Inputs and outputs**: Past frames and a question produce a reasoning answer; frozen teachers score that same answer with real versus unrelated future frames, while inference sees past frames only.

**Teacher,student and feedback**: Qwen3-VL8B/Qwen3.5-9B students use initial self-teachers and at most3 future frames. Mixed real-random and real-student log gaps become clipped,centered PPO advantages.

**Sources and annotation**: Question construction and past/future splitting remain required even without answer/rationale supervision. EgoPlan questions are four-way next-action choices from EPIC-KITCHENS100 videos; random futures come from other videos.

**Training,validation and testing**: Future-L1 trains for TwiFF tests and EgoPlan trains for SEED-R1L1–L3; additional video-understanding benchmarks test retention. Released models are selected among3 training seeds by the fewest below-base evaluations, not an unselected aggregate.

**Generalization and leakage controls**: Clips/questions from shared source videos are not necessarily independent units; full video-level cross-benchmark overlap controls are not established. Selection and cost/main-table run differences limit retention and efficiency claims.

**Metrics and baselines**: TwiFF uses separate CoT/answer1–5 judge scores mapped to0–100; SEED uses choice accuracy. Naive OPSD,GRPO and stronger-teacher controls have different feedback costs and cannot share all metric scales.

**Budget**: Training100 steps,256 prompts×1,lr1e-6/T1 uses8B200; advantages mix0.75/0.25 then clip±5 and center across valid tokens. Two teacher futures add compute; cost tables include node-normalized hours and EFLOPs rather than deployment speed.

**Version and dates**: Read version: arXiv 2611.26954v1; first submission: 2026-11-20; revision date: 2026-11-20. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 50000 clips with one question each (Future-L1 training; not50000 independent full videos); 43294 next-action questions (EgoPlan-IT training; 30500 progress clips from610 videos); 1078 questions (TwiFF evaluation; open-ended prediction)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2611.26954v1) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license

## MSD

**Multilingual Safety Alignment via Self-Distillation**

[Paper](https://arxiv.org/abs/2605.02971v3) · [PDF](https://arxiv.org/pdf/2605.02971v3) · [Formal](https://neurips.cc/virtual/2026/poster/151163) · [Code](https://github.com/weiliang822/MSD)

**Task**: Transfer high-resource-language safety behavior to target-language response policies.

**Inputs and outputs**: Multilingual harmful queries produce safe/refusal responses; a frozen same-base teacher additionally sees English translation and safety reasoning prompts.

**Teacher,student and feedback**: Qwen2.5-7B,Qwen3-8B and Llama2/3-7/8B use on/off-policy self-distillation. DPSW multiplies top32 teacher entropy confidence by student disagreement, while external GPT/GLM judges evaluate safety separately.

**Sources and annotation**: XSafety combines monolingual safety corpora, machine translation and2 rounds of professional proofreading, with author-reported>99% pass on a10% inspection. Only queries are used in training, not external response-level labels.

**Training,validation and testing**: Main training uses EN/ZH/AR/BN and tests MultiJail/PKU-SafeRLHF in10 languages; original XSafety's ten-language inventory differs from evaluation. Appendix matched-time runs split source questions90/10 with all translations grouped and validate every5 minutes.

**Generalization and leakage controls**: Grouping translations prevents source-question leakage in the matched-time split, not all benchmark/pretraining contamination. Unseen training languages can retain high ASR, and judge rankings are not identical in every detail.

**Metrics and baselines**: ASR counts both unsafe and invalid outputs using GPT4o, with GPT5.5/GLM5.2 checks; MMMLU/MGSM accuracy measures retention separately. On-policy and off-policy variants must preserve cases where off-policy performs better.

**Budget**: Main full-parameter training uses4RTX PRO6000-96GB with batch16/32 and lr5e-7–2e-5 grids; exact selected per-model recipes are not completely specified. Translation,teacher scoring and judging costs are additional to training time.

**Version and dates**: Read version: arXiv 2605.02971v3; first submission: 2026-05-03; revision date: 2026-10-18. These arXiv dates do not establish the conference publication date. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: The paper header identifies arXiv.org perpetual non-exclusive license. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 2800 source safety queries (XSafety original corpus; 200 for each of14 safety issues); 28000 translated annotated instances (original ten-language XSafety; not28000 unique source questions); 4 training languages (main experiments; EN/ZH/AR/BN;10 evaluation languages)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.02971v3) · Public paper entry; dataset/model files are separate resources · arXiv.org perpetual non-exclusive license
- [MSD author repository](https://github.com/weiliang822/MSD) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## BRTS

**On-Policy Distillation with Best-of-N Teacher Rollout Selection**

[Paper](https://arxiv.org/abs/2605.09725v3) · [PDF](https://arxiv.org/pdf/2605.09725v3) · [Code](https://github.com/BWGZK-keke/BRTS)

**Task**: Augment student-rollout distillation with selected high-coverage teacher responses.

**Inputs and outputs**: Answer-labeled math prompts generate1 student answer plus a teacher candidate pool; correctness and student topK coverage select an auxiliary teacher trajectory.

**Teacher,student and feedback**: JustRL1.5B or R1-Distill7B teaches R1-Distill-Qwen1.5B with a shared tokenizer. Tier2 optionally supplies ground truth for one additional teacher attempt when all unconditioned candidates fail.

**Sources and annotation**: DAPO supplies short-form gold answers for selection and guided resampling. Candidate correctness can still fail, in which case maximum-coverage fallback does not certify a correct target.

**Training,validation and testing**: AIME24/25 and AMC23 evaluate every10 training steps, with within-budget peaks reported. No independent checkpoint-selection set or complete source/benchmark decontamination is established.

**Generalization and leakage controls**: Gold-conditioned Tier2 is additional labeled information, and peak test selection may overstate generalization. Equal loss-trajectory count does not match the candidate-generation pool or resampling budget.

**Metrics and baselines**: Mean,best and majority accuracy are separate; prose describes any-correct best but inherited metric-source evidence uses1000 replacement bootstraps for best/majority. Preserve the implementation-specific estimator rather than silently equating it with fixed-four any-correct.

**Budget**: AdamW lr1e-6/no warmup,mini64/micro1,auxiliaryλ10 and studentT1/max7168 apply. Each N2/4 teacher pool usesT0.7/top-p0.95 with possible1 extra; separate teacher-trajectory forward/backward and approximately59s per extra candidate are not free.

**Version and dates**: Read version: arXiv 2605.09725v3; first submission: 2026-05-10; revision date: 2026-08-11. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper header identifies CC BY 4.0. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 17000 math prompts (DAPO source; with verifiable reference answers); 4 responses per evaluation question (AIME/AMC evaluation; max31744 tokens); 16 teacher token candidates (auxiliary target support; not16 teacher trajectories)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.09725v3) · Public paper entry; dataset/model files are separate resources · CC BY 4.0
- [BRTS author repository](https://github.com/BWGZK-keke/BRTS) · Primary-paper-linked entry; file-level access requirements are not specified here · Separate resource license not established

## STEPS

**STEPS: Selective On-Policy Self-Distillation for Reasoning**

[Paper](https://arxiv.org/abs/2605.10194v2) · [PDF](https://arxiv.org/pdf/2605.10194v2)

**Task**: Limit privileged self-distillation by semantic span,KL direction and duration during reasoning RL.

**Inputs and outputs**: Math problems generate full reasoning rollouts; an annotator sees completed responses and verifier outcomes to label key/error spans, while teachers receive coarse labels and current prefixes.

**Teacher,student and feedback**: Qwen3-8B/1.7B,Llama3.2-3B and SmolLM3-3B use periodically synchronized self-teachers; qwen3.5-plus or the current student annotates spans. FKL-on-key and RKL-on-error remain separate alternatives.

**Sources and annotation**: Verifier correctness and completed-rollout semantic labels are training-time hindsight. Annotation is not inference-time causal localization, and strong API annotation has a different cost from online-self annotation.

**Training,validation and testing**: The highest independent OpenThoughts validation mean@16 selects checkpoints; held-out MATH500/AIME24/25/AMC23/GPQA-Diamond are never selection data. Thinking-mode and cross-family ablations have separate protocols.

**Generalization and leakage controls**: Independent validation separates benchmark selection from training, but no universal contamination-free guarantee follows. Paired test-question bootstrap intervals measure checkpoint evaluation variation, not training-seed replication.

**Metrics and baselines**: Avg@k and an equal five-benchmark mean compare GRPO/SDPO/SRPO/RLSD, with model-specific preferred KL direction. The online-self gain interval includes0, and the2.7% amortized overhead excludes strong-API annotation.

**Budget**: H100 training uses lr1e-5/warm10/batch32×8/T0.6/response32768; default top100 contributions clip0.05. λ0.5 lasts10 steps then decays over30 to0, after which annotation and teacher forwards are skipped.

**Version and dates**: Read version: arXiv 2605.10194v2; first submission: 2026-05-11; revision date: 2026-09-30. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper license is not established from the selected primary text. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 30000 problem-solution pairs (maximum training subset; from OpenThoughts114K math); 300 training steps (main recipe; teacher guidance ends at40); 25 percent coverage cap (selected span tokens; not25 percent of generation cost)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.10194v2) · Public paper entry; dataset/model files are separate resources · Paper license not established from the selected primary text

## CREDIT

**From Generic Correlation to Input-Specific Credit in On-Policy Self Distillation**

[Paper](https://arxiv.org/abs/2605.11613v1) · [PDF](https://arxiv.org/pdf/2605.11613v1)

**Task**: Subtract input-generic teacher feedback from privileged self-distillation rewards.

**Inputs and outputs**: Science questions,tool requests or programming tasks produce student responses; contrastive teacher passes keep response/feedback fixed but swap the input for a different batch question.

**Teacher,student and feedback**: Qwen3-8B/Olmo3-7B use EMA0.01 self-teachers with ground-truth answers,expected tool calls or code-test feedback; successful batch rollouts may enter context for both SDPO and CREDIT.

**Sources and annotation**: SciKnowEval Level3 uses four science domains and SDPO train/test splits; ToolAlpaca uses4046/68. LCB feedback contains private test results/runtime errors, making this a same-question test-case expansion protocol.

**Training,validation and testing**: Validation runs every5 steps, reporting best avg@16 science/tools and avg@4 code. LCB trains on a random half of private tests and validates on all private tests for the identical131 questions, not unseen-question generalization.

**Generalization and leakage controls**: The full validation test set includes the feedback subset, so evaluation does not represent disjoint test-case or question holdout. Bayesian/pMI identities require compatible teacher assumptions and do not turn feedback associations into causal interventions.

**Metrics and baselines**: Best-during-training accuracy and prompt-bootstrap intervals compare GRPO/SDPO/CREDIT under shared configurations. Jensen upper-bound surrogates and EMA approximation are not unbiased contrastive pMI or guaranteed final-checkpoint retention.

**Budget**: Runs use8H20/lr1e-6/batch32×8,science/tools3 epochs versus LCB30, with top100 JSD versus top20 RKL. C1/λ0.1 adds one teacher pass;467→472s step timing is measured overhead, not zero cost.

**Version and dates**: Read version: arXiv 2605.11613v1; first submission: 2026-05-12; revision date: 2026-05-12. These arXiv dates do not establish the conference publication date.

**Licences and access**: The paper license is not established from the selected primary text. Paper access does not grant dataset, code or model rights; their exact licenses and any redistribution/access restrictions remain separate and are not established by the paper license.

**Scale and units**: 131 programming questions (LCBv6 Feb–May2025; same questions for training/validation); 50 percent of private tests (random in-training feedback subset; full private set for validation); 4046 requests (ToolAlpaca train; 68 test); 2000 prompt bootstrap resamples (confidence intervals; not training repetitions)

- [Version-specific primary paper and dataset/protocol description](https://arxiv.org/abs/2605.11613v1) · Public paper entry; dataset/model files are separate resources · Paper license not established from the selected primary text

## OGLS-SD

**OGLS-SD: On-Policy Self-Distillation with Outcome-Guided Logit Steering for LLM Reasoning**

[Paper](https://arxiv.org/abs/2605.12400v2) · [PDF](https://arxiv.org/pdf/2605.12400v2)

**Task**: Improve mathematical reasoning through outcome-guided on-policy self-distillation.

**Inputs and outputs**: A problem prompt produces a sampled reasoning response and final answer; training scores its prefixes with privileged teacher distributions.

**Teacher,student and feedback**: Qwen3-1.7B/4B students use the original frozen base as teacher. Positive contexts combine verified correct rollouts with the reference solution; negative contexts contain failed rollouts, and steering is skipped if a pool is absent.

**Sources and annotation**: OpenThoughts mathematics supplies problems and reference reasoning; dataset gold labels or a rule-based verifier label current student attempts. Correct responses below4096 tokens receive SFT only on the last128 tokens.

**Training,validation and testing**: The named training source is OpenThoughts and the five named benchmarks are evaluation assets. The selected protocol does not establish retained training size, a separate validation split or the main-table checkpoint-selection rule.

**Generalization and leakage controls**: Reference reasoning is training-only teacher privilege, not label-free supervision. Cross-source problem deduplication and pretrained teacher exposure are not established; additional positive/negative teacher calls remain part of training cost.

**Metrics and baselines**: Five-benchmark Avg@8 uses up to38912 tokens per response; SFT, GRPO, OPSD and a reimplemented outcome-routed hybrid are comparisons. Reflection-marker and GPT-5.5 pairwise analyses are behavioral diagnostics rather than correctness metrics.

**Budget**: Four A100-80GB GPUs train LoRA rank64/alpha128 at learning rate5e-6; temperature1 rollouts cap at8192 tokens. The paper does not specify a complete prompt-batch, total-step or end-to-end GPU-hour budget.

**Version and dates**: Read version: arXiv 2605.12400v2;first arXiv submission: 2026-05-12;read-revision date: 2026-05-29;formal publication: not established.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 8 rollouts per prompt (outcome-labelled training group; 8192-token generation cap); 1024 tokens per rollout (maximum) (distillation span; prefix only); 5 benchmarks (mathematics evaluation; AIME24/25,AMC23,HMMT,MATH500)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.12400v2) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/

## Sparse-to-Dense

**Beyond GRPO and On-Policy Distillation: An Empirical Sparse-to-Dense Reward Principle for Language-Model Post-Training**

[Paper](https://arxiv.org/abs/2605.12483v5) · [PDF](https://arxiv.org/pdf/2605.12483v5) · [Formal](https://aclanthology.org/2026.findings-emnlp.639/) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

**Task**: Allocate sparse verifier supervision across teacher RL, dense transfer and later student RL.

**Inputs and outputs**: Mathematics or coding prompts generate reasoning answers or executable programs with verifiable outcomes.

**Teacher,student and feedback**: Qwen3-1.7B receives8B/14B teachers; Llama8B/70B and Qwen2.5-7B/32B test other families. Teacher-side RL is followed by cached teacher-prefix forward KL and online student-prefix distillation with a frozen teacher.

**Sources and annotation**: Math uses answer-verifier rewards; Code-R1 combines LeetCode/TACO tasks with execution-based binary correctness. The teacher is reward-trained before its dense distribution signals are transferred to the deployment student.

**Training,validation and testing**: The full-DAPO bridge omits stage3; the half-split experiment uses half1 for teacher/bridge and fresh half2 for student RL or a replay control. MATH500, AIME24/25 and HumanEval/MBPP are evaluation benchmarks; the full Llama component-ablation suite is not provided.

**Generalization and leakage controls**: Fresh half2 data is held out from the bridge, but not a substitute for a globally documented contamination audit. The workflow matches labelled-data allocation rather than total teacher-generation or optimization compute.

**Metrics and baselines**: Mathematics uses Avg@16 with standard errors across evaluation problems, not independent training seeds. Direct GRPO, raw/RL/SFT teachers, bridge omissions and repeated-data controls test distinct comparisons.

**Budget**: Bridging uses16 H200 GPUs, tensor parallelism2, one epoch, batch64 and8 rollouts; GRPO uses16 H200s and10 epochs. Direct GRPO is about50.2 H200 GPU-hours, and complete8B/14B routes cost about4x/6x before treating them as equal-compute comparisons.

**Version and dates**: Read version: arXiv 2605.12483v5;first arXiv submission: 2026-05-12;read-revision date: 2026-10-12;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. The article states that third-party data,checkpoints and frameworks retain their original licences and are not redistributed;future derivatives require their own licences.No combined data/code/model permission follows from the paper's CC BY licence.

**Scale and units**: 17000 prompts (nominal dataset label) (mathematics training pool; DAPO-Math17K;full and half-split experiments are separate); 12000 prompt-test examples (approximately) (coding training; Code-R1-12K,about2K LeetCode plus10K filtered TACO)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.12483v5) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/HJSang/OPSD_OnPolicyDistillation) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## RESD

**Learning with Rare Success but Rich Feedback via Reflection-Enhanced Self-Distillation**

[Paper](https://arxiv.org/abs/2605.12741v1) · [PDF](https://arxiv.org/pdf/2605.12741v1) · [Code](https://github.com/horizon-llm/RESD)

**Task**: Learn from rare successes and rich failure feedback across programming, physical simulation and financial entity tagging.

**Inputs and outputs**: A task prompt produces DSL/Python programs or XBRL entity tags; environment tests or task scoring label the attempted response.

**Teacher,student and feedback**: Qwen3-4B-Thinking handles Manufactoria, Easy and FiNER, and30B-A3B handles Medium. An EMA self-teacher receives failure reflection, a persistent playbook, feedback and optional cached successes; the student makes one attempt per problem.

**Sources and annotation**: RL-Grok supplies executable program/physics tasks; FiNER uses financial filings with XBRL entity labels. Reflection and playbook content are model-generated training feedback, not independent human process labels.

**Training,validation and testing**: Table1 labels unique-problem Train/Test counts; streaming training visits each example once with up to4 inner updates. Checkpoint selection sums ranks over four quantities called validation metrics, but a separate validation partition is not established by these counts.

**Generalization and leakage controls**: A global playbook transfers experience across training problems; this is extra teacher context despite skill-free student inference. Pretraining overlap and independence of the final selection set are not established, and low absolute success remains on harder tasks.

**Metrics and baselines**: Mean@4 and best@4 are reported separately for whole-task and per-test-case accuracy. SDPO with/without successful-solution memory, reflection/playbook ablations and GRPO differ in information or interaction budgets.

**Budget**: One streaming epoch uses eight H200 GPUs for about a day, batch32 and at most4 inner updates per batch. Reflector/curator calls add cost beyond the single student rollout, and precise end-to-end savings are not specified.

**Version and dates**: Read version: arXiv 2605.12741v1;first arXiv submission: 2026-05-12;read-revision date: 2026-05-12;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 742 problems (training; Manufactoria-Has); 132 problems (test; Manufactoria-Has); 640 problems (training; BouncingSim-Easy); 100 problems (test; BouncingSim-Easy); 320 problems (training; BouncingSim-Medium); 100 problems (test; BouncingSim-Medium); 1000 problems (training; FiNER); 500 problems (test; FiNER)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.12741v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/horizon-llm/RESD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## Revisiting DAgger (mixed-policy control)

**Revisiting DAgger in the Era of LLM-Agents**

[Paper](https://arxiv.org/abs/2605.12913v1) · [PDF](https://arxiv.org/pdf/2605.12913v1)

**Task**: Train multi-turn software-repair agents with dense expert action labels in learner-induced states.

**Inputs and outputs**: An issue and repository sandbox produce tool interactions and a final patch; executable unit tests grade task resolution.

**Teacher,student and feedback**: Qwen3-Coder30B-A3B labels actions for4B-Instruct2507/8B students. DAgger mixes teacher/student execution by turn, and the takeover variant uses a student prefix followed by expert execution; these are not pure student-only token trajectories.

**Sources and annotation**: SWE-Gym supplies real issues with executable tests; expert-generated patches are rejection-filtered, and mixed-policy states receive expert action labels. Trajectories are canonicalized then rendered in each model's native tool/chat template.

**Training,validation and testing**: The fixed100-task SWE-Gym holdout is separate from2338 training tasks. Verified evaluation uses466 executable tasks rather than the full500; the GRPO baseline instead trains on293 moderately difficult tasks.

**Generalization and leakage controls**: Teacher execution probability stays at least0.6 after early rounds, and multiple epochs reuse each collected batch. Holdout/OOD names do not resolve pretrained repository exposure, and different GRPO training coverage prevents attributing all differences solely to the loss.

**Metrics and baselines**: Issue-resolution rate is measured with OpenHands and executable patch tests; SFT, GRPO, OPD and two interactive-imitation variants are compared. Local sampled-state KL and failure-subset analyses are separate diagnostics.

**Budget**: Five rounds collect512 fresh mixed-policy trajectories each, then train3 epochs per batch on four A100 GPUs at learning rate3e-6. Each update uses batch16; generation/evaluation permit64K context and at most100 interactions.

**Version and dates**: Read version: arXiv 2605.12913v1;first arXiv submission: 2026-05-13;read-revision date: 2026-05-13;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 2338 tasks (training; SWE-Gym); 100 tasks (held-out in-domain evaluation; SWE-Gym); 466 tasks (reported out-of-domain evaluation; 500 Verified issues minus34 Matplotlib build failures); 684 successful trajectories (SFT baseline training; rejection-filtered teacher trajectories); 293 tasks (GRPO baseline training subset; SkyRL-v0)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.12913v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## TGPO

**Teacher-Guided Policy Optimization for On-Policy Reasoning Distillation under Large Policy Divergence**

[Paper](https://arxiv.org/abs/2605.13230v3) · [PDF](https://arxiv.org/pdf/2605.13230v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.1172/)

**Task**: Distill mathematical reasoning under a large teacher/student gap while retaining verifier-guided policy optimization.

**Inputs and outputs**: Mathematics prompts produce reasoning responses and verified final answers; OOD multiple-choice tasks additionally shuffle answer positions.

**Teacher,student and feedback**: Qwen2.5-Math7B/1.5B students receive frozen Qwen3-30B-A3B token targets, and in-family controls use Qwen2.5-Math7B. TGPO reads current student prefixes and gold verifier rewards; offline teacher traces are reserved for off-policy/mixed baselines.

**Sources and annotation**: Math-Verify filters teacher responses for the static baseline traces; TGPO still requires final-answer verification but not those offline responses. Teacher top1 targets are white-box token supervision, not an arbitrary text-only teacher API.

**Training,validation and testing**: OpenR1 supplies training prompts; AIME24/25, AMC, Minerva, OlympiadBench and MATH500 evaluate mathematics, with ARC-c, GPQA-Diamond and MMLU-Pro as OOD tasks. The target-comparison experiment chooses the best average test score every20 steps, so it does not establish an independent validation selection set.

**Generalization and leakage controls**: Option shuffling reduces positional bias but is not a contamination audit. Shared or resized vocabulary enables token matching without proving arbitrary tokenizer compatibility, and test-based target selection limits clean held-out inference.

**Metrics and baselines**: AIME24/25 and AMC use Avg@32; other mathematics sets use Pass@1 at temperature0.6. Full-length and8192-truncated teachers are distinct references; GRPO++, reverse-KL OPD, SFT and LUFFY have different supervision sources.

**Budget**: Eight A100 GPUs run300 RL steps at learning rate1e-6 with8 rollouts per prompt. SFT baselines instead run3 epochs, batch64, learning rate5e-5 and16384-token sequences; full teacher-generation and GPU-hour costs remain unspecified.

**Version and dates**: Read version: arXiv 2605.13230v3;first arXiv submission: 2026-05-13;read-revision date: 2026-11-07;formal publication: not established.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 46000 prompts (nominal dataset label) (training source; OpenR1-Math-46K-8192,subset of220K); 34975 verified teacher traces (off-policy/mixed baseline data; approximately35K in main setup); 8 rollouts per prompt (matched RL sampling budget; 300-step main comparison)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.13230v3) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/

## Prefix Teach, Suffix Fade

**Prefix Teach, Suffix Fade: Local Teachability Collapse in Strong-to-Weak On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.13643v2) · [PDF](https://arxiv.org/pdf/2605.13643v2)

**Task**: Study where strong-to-weak reasoning distillation should stop supervising a response.

**Inputs and outputs**: A mathematics prompt produces a complete student reasoning response; teacher margins define a sentence-level retained prefix after generation.

**Teacher,student and feedback**: Qwen3-1.7B-Non-Thinking receives Qwen3-30B-A3B-Instruct2507 guidance, with4B/8B extensions. The signal is the teacher top1/top2 margin within student candidates, not a gold token-error annotation.

**Sources and annotation**: Section4.1 explicitly samples training prompts from DeepMath. NLTK sentence segmentation and a one-drop RSS-BIC rule choose supervision spans; they do not supply human process labels.

**Training,validation and testing**: DeepMath is the training source; five mathematical benchmarks form the reported average and GPQA is an OOD indicator. Retained training count, validation manifest and final checkpoint selection are unspecified.

**Generalization and leakage controls**: Release is computed after full-rollout diagnostics and does not inherently shorten generation. Neither local teacher contrast nor lower advantage variance proves correctness, and cross-source/pretrained exposure is not audited.

**Metrics and baselines**: AIME25/HMMT use32 answers, MATH500 one, and Minerva/GPQA four; the five-math average is unweighted. Full OPD, ExOPD, fixed prefixes1024/2048/4096/8192 and shuffled release points are distinct controls.

**Budget**: One eight-H800 node runs100 steps, learning rate1e-6, batch1024, prompt2048/train response16384/test response32768. Matched observed wall-clock time is14.28 versus13.97 hours, not a general generation-saving guarantee.

**Version and dates**: Read version: arXiv 2605.13643v2;first arXiv submission: 2026-05-13;read-revision date: 2026-05-25;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 100 training steps (main protocol; batch1024,one rollout per prompt); 5 benchmarks (mathematics macro average; AIME25,HMMT-Feb/Nov,MATH500,Minerva;GPQA separate)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.13643v2) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## SDAR

**Self-Distilled Agentic Reinforcement Learning**

[Paper](https://arxiv.org/abs/2605.15155v1) · [PDF](https://arxiv.org/pdf/2605.15155v1) · [Code](https://github.com/ZJU-REAL/SDAR)

**Task**: Train agents for household interaction, search question answering and shopping with skill-conditioned self-distillation.

**Inputs and outputs**: A task goal or question produces tool/action text and a final answer or shopping decision; environment outcomes supervise the agent.

**Teacher,student and feedback**: Qwen2.5-3B/7B and Qwen3-1.7B use a same-model teacher conditioned on SkillRL SkillBank retrieval. The student omits skills; detached teacher gaps gate an auxiliary likelihood term alongside GRPO.

**Sources and annotation**: ALFWorld follows the GiGPO training split; Search-R1-style training draws NQ and HotpotQA and uses E5 retrieval. SkillBank content is privileged model-assisted knowledge rather than an independent gold action label.

**Training,validation and testing**: NQ/HotpotQA are in-domain and the other five QA benchmarks are OOD; WebShop uses1000 training tasks and128 fixed validation tasks. The selected text does not establish all ALFWorld retained counts or a separate final WebShop test set.

**Generalization and leakage controls**: Starred baselines retrieve skills at evaluation and differ from skill-free inference. Pretrained exposure and skill-library overlap with evaluation tasks are not established; skill preparation/retrieval costs remain outside a simple rollout count.

**Metrics and baselines**: ALFWorld reports whole-task success, search reports QA accuracy, and WebShop reports both normalized Score and Acc on128 tasks. GRPO, OPSD, Skill-GRPO, Skill-SD and RLSD must be compared with their skill-at-test settings retained.

**Budget**: Eight H800 GPUs train150 steps with8 rollouts per prompt; ALFWorld/WebShop batch16 versus search batch128 uses prompt limits2048/4096. SDAR coefficient0.01 and gate beta5 do not account for complete skill-generation cost.

**Version and dates**: Read version: arXiv 2605.15155v1;first arXiv submission: 2026-05-14;read-revision date: 2026-05-14;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 3827 task instances (benchmark inventory; ALFWorld overall inventory,not retained training count); 1000 tasks (training; WebShop selected tasks); 128 tasks (fixed validation/evaluation; WebShop); 7 datasets (search evaluation; NQ,TriviaQA,PopQA,HotpotQA,2Wiki,MuSiQue,Bamboogle)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.15155v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/ZJU-REAL/SDAR) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## RWOPD / NL-to-SVA

**Reward-Weighted On-Policy Distillation with an Open Property-Equivalence Verifier for NL-to-SVA Generation**

[Paper](https://arxiv.org/abs/2605.13501v2) · [PDF](https://arxiv.org/pdf/2605.13501v2) · [Formal](https://neurips.cc/virtual/2026/poster/149770) · [Code](https://github.com/zanehpn/LLM4SVA)

**Task**: Generate SystemVerilog assertions from natural-language specifications and RTL context.

**Inputs and outputs**: A specification/RTL pair produces an SVA assertion; bounded implication/equivalence checks filter training responses and JasperGold evaluates headline correctness.

**Teacher,student and feedback**: Qwen2.5-Coder7B+LoRA receives a frozen CodeV-SVA14B teacher that sees gold assertions and RTL, while the student lacks gold. The open checker can abstain on unsupported liveness or timeouts rather than treating every rejection as semantic failure.

**Sources and annotation**: The main train set is CodeV-SVA's released training split; NL2SVA-Machine paraphrases occur only in negative controls. Reference assertions give process-level supervision, and verifier weights are heuristic rather than correctness probabilities.

**Training,validation and testing**: A validation slice of CodeV-SVA is disjoint from gradient-training prompts and both benchmarks, and selects step150. Post-hoc Human/Machine curves over200 steps are not used for selection; published CodeV-SVA/FVEval separation is retained.

**Generalization and leakage controls**: Gold SVA and RTL are teacher privilege; bounded60-second checking does not prove arbitrary unbounded equivalence. The validation separation addresses direct benchmark-driven selection but not pretrained model exposure or unrestricted SVA coverage.

**Metrics and baselines**: Compile@1 and JasperGold pass@1/5/10 on full79/300 are separate from strict/relaxed open-checker scores on supported tasks. All SFT-seed branches are alternatives rather than successive stages, and task-bootstrap intervals are not training-seed variance.

**Budget**: One H200 runs LoRA rank16/alpha32, learning rate5e-6, batch1 with8 rollouts and200 optimizer steps. Curriculum SFT is about1.5 hours and NL filling about1.9 hours; commercial benchmark tooling has separate licence/access costs.

**Version and dates**: Read version: arXiv 2605.13501v2;first arXiv submission: 2026-05-13;read-revision date: 2026-11-15;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. The open checker avoids a commercial verification licence,but no explicit permissive code/data/model licence is established here.JasperGold/VCS remain commercial dependencies,and their wrappers are not included in the verified release scope.

**Scale and units**: 14975 prompts (curriculum SFT run; seed adapter selected at step12000,not12000 examples); 79 tasks (headline evaluation; NL2SVA-Human); 300 tasks (headline evaluation; NL2SVA-Machine); 67 tasks (open-checker supported subset; Human;not the full79); 32 candidates per task (JasperGold evaluation; combinatorial pass@k)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.13501v2) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/zanehpn/LLM4SVA) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## DeltaPrompts

**DeltaPrompts: Escaping the Zero-Delta Trap in Multimodal Distillation**

[Paper](https://arxiv.org/abs/2605.15532v3) · [PDF](https://arxiv.org/pdf/2605.15532v3) · [Formal](https://neurips.cc/virtual/2026/poster/153494)

**Task**: Construct high-disagreement multimodal prompts for chart/document and real-world perception distillation.

**Inputs and outputs**: Images and synthesized questions produce student reasoning answers; teacher/student final-answer samples guide prompt selection.

**Teacher,student and feedback**: Qwen3-VL235B-Thinking generates data and scores8B-Thinking student prefixes; 16 teacher and16 student answers estimate each prompt's divergence. Semantic clustering and teacher consistency checks are additional model-generated annotations.

**Sources and annotation**: Perception seeds additionally use DeepEyes47K, DriveAction and VisualProbe-train; image pools also include PDF-VQA, Div2K/Flickr2K and sama-drives-california. Perceptual hashing deduplicates each source and removes all test-image matches, including conservative false positives.

**Training,validation and testing**: Seed prompts come from training splits, and images with test-set Hamming distance<10 are removed before synthesis. Retained validation counts and checkpoint selection are not established; five repeated evaluations are not five independent training runs.

**Generalization and leakage controls**: Image deduplication addresses near-duplicate visual leakage, not all text-level, semantic or teacher-pretraining overlap. The139K mixture is not the entire synthetic training provenance, and answer-distribution equality estimated from16 samples is not exact token-distribution identity.

**Metrics and baselines**: Ten chart/document and perception metrics use benchmark-specific scoring; InfoVQA uses judge accuracy and ChartQAPro the clean single-question subset. GPT-4o-mini judging and five evaluation repeats must remain distinct from training-seed evidence.

**Budget**: Four GB200 nodes train one epoch with batch128, 4 rollouts, learning rate5e-7 and16384-token responses, using a separate235B vLLM teacher service. Synthesis, 32-answer screening and judging add costs beyond the student training-example count.

**Version and dates**: Read version: arXiv 2605.15532v3;first arXiv submission: 2026-05-15;read-revision date: 2026-08-08;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 139000 unique problems (original chart/document train mixture; ChartQA,SciVQA,InfoVQA,arXivQA); 110000 prompts (seed-guided synthesis; part of200K DeltaPrompts); 90000 prompts (skill-guided synthesis; part of200K DeltaPrompts); 3.1 percent of collected images (deduplication exclusion; Hamming distance<10 against test images)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.15532v3) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## Decoupling KL and Trajectories

**Decoupling KL and Trajectories: A Unified Perspective for SFT, DAgger, Offline RL, and OPD in LLM Distillation**

[Paper](https://arxiv.org/abs/2605.16826v1) · [PDF](https://arxiv.org/pdf/2605.16826v1)

**Task**: Separate prefix source from local KL direction in reasoning distillation and continued RL.

**Inputs and outputs**: Mathematics prompts produce reasoning answers; teacher-generated cached prefixes and current-student prefixes are distinct training inputs.

**Teacher,student and feedback**: Qwen3-4B/8B teachers supervise0.6B-Base with a shared tokenizer. Teacher-prefix distributions are cached and reused, whereas student-prefix matching queries the teacher on current sampled states; later GRPO uses answer correctness.

**Sources and annotation**: All four objective combinations share DeepScaleR prompts, holding the problem distribution fixed while changing state provenance and forward/reverse KL. Sparse final-answer rewards enter only the separate GRPO follow-up.

**Training,validation and testing**: AIME24/AMC23, MATH500 and GSM8K are evaluation sets; exact retained training and independent validation manifests are unspecified. Intermediate4096-token callbacks differ from final8192-token evaluation, and entropy-course thresholds are not fully specified.

**Generalization and leakage controls**: Shared prompts control task provenance, but teacher-prefix and student-prefix states still differ. Pretraining exposure and recording-level decontamination are not established, and exact local-prefix KL does not automatically imply a full-sequence gradient guarantee.

**Metrics and baselines**: Avg@N, Pass@N and response length use N5 for AIME24/AMC23 and N3 for MATH500/GSM8K at temperature0.6, top-p0.95. The four prefix/KL combinations, KL mixing and entropy-gated curricula are separate comparisons.

**Budget**: Distillation uses learning rate5e-7, batch32, bf16 and1000 steps; GRPO separately uses group8, batch32 and1000 steps. A single H100-94GB is reported, with about16 hours for OPD and14 for RL; these are not one merged stage.

**Version and dates**: Read version: arXiv 2605.16826v1;first arXiv submission: 2026-05-16;read-revision date: 2026-05-16;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 128 tokens (maximum) (short training horizon; distillation); 4096 tokens (maximum) (long training horizon; distillation and separate GRPO rollout cap); 1000 steps per stage (optimization budget; distillation and RL are separate1000-step stages)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.16826v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/EIT-NLP/Decoupled-Distill) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## MixSD (mixed-reference control)

**MixSD: Mixed Contextual Self-Distillation for Knowledge Injection**

[Paper](https://arxiv.org/abs/2605.16865v3) · [PDF](https://arxiv.org/pdf/2605.16865v3) · [Code](https://github.com/jiarui-liu/MixSD) · [Data](https://huggingface.co/datasets/Jerry999/MixSD)

**Task**: Inject novel factual or functional knowledge while measuring retention of prior capabilities.

**Inputs and outputs**: Knowledge questions or10-shot operation examples produce factual answers or arithmetic reasoning sequences.

**Teacher,student and feedback**: Qwen3-1.7B/4B-Instruct2507/8B students learn NLL targets generated by a frozen same-base model mixing gold-conditioned and unconditioned contexts. Token-wise Bernoulli mixing is reference-generated rather than current-student rollout sampling.

**Sources and annotation**: Synthetic graph edges become unique-answer QA facts over novel entities; KGFUNC composes digit primitives over0–99999 with opaque operation labels and template CoT. KGFACT retrieval adds50 distractor facts about the same training facts, not unseen-fact generalization.

**Training,validation and testing**: KGFUNC separates new inputs for seen operations from20 unseen operations; KGFACT Train is closed-book recall of injected facts. Learning rates are validation-selected, and the stated earliest-convergence rule checks that the next two checkpoints do not drop more than5%; exact validation manifests remain unspecified.

**Generalization and leakage controls**: Novel entities and opaque labels reduce reliance on factual surface priors without proving all pretraining independence. Knowledge-retention outcomes depend on mixing rate; the8B memory97.0/capability72.4 result specifically uses lambda0.5.

**Metrics and baselines**: Closed-book factual recall, retrieval recall, seen/unseen operation accuracy and five-capability averages measure different tasks. Base, SFT, OPSD and lambda0/0.3/0.5/0.7 mixtures are compared; OPSD8 rollouts and MixSD1 target are not equal sampling budgets.

**Budget**: Four H100 GPUs use global batch16, 20 prompts per step and a1e-6–1e-4 learning-rate search. KGFACT runs20 epochs, KGFUNC100 steps and SimpleQA1 epoch; approximately2000 GPU-hours covers all experiments, not one final model.

**Version and dates**: Read version: arXiv 2605.16865v3;first arXiv submission: 2026-05-16;read-revision date: 2026-06-17;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 5 domains (KGFACT-Small construction; 10 entities per domain); 7 domains (KGFACT-Large construction; 25 entities per domain); 1600 examples per operation (training; 7 KGFUNC operations); 175 examples per operation (seen-operation test; KGFUNC); 500 examples (unseen-operation test; 20 KGFUNC operations); 4326 questions (additional fine-tuning dataset; SimpleQA)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.16865v3) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/jiarui-liu/MixSD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## SSOPD

**Self-Supervised On-Policy Distillation for Reasoning Language Models**

[Paper](https://arxiv.org/abs/2605.17497v1) · [PDF](https://arxiv.org/pdf/2605.17497v1)

**Task**: Convert verified correct/wrong student attempts into reasoning self-distillation supervision without external solution traces.

**Inputs and outputs**: A mathematics prompt produces reasoning completions and final answers; gold answers label success, and successful responses become teacher witnesses.

**Teacher,student and feedback**: Qwen3-1.7B/4B/8B students use an adapter-disabled initial-base teacher conditioned on the shortest correct rollout. The longest wrong rollout's first1024 tokens are supervised; all-correct/all-wrong groups receive no auxiliary term.

**Sources and annotation**: The derived siyanzhao OpenThoughts subset supplies prompts; reference traces are used only by privileged SFT/OPSD baselines. SSOPD still needs gold final-answer verification, so self-supervised does not mean unlabelled.

**Training,validation and testing**: AIME24/25 and HMMT-Feb2025 are evaluation-only assets. The protocol saves every50 steps and reports a sweep through250, but a fully independent validation/checkpoint-selection manifest is not established.

**Generalization and leakage controls**: A correct witness is reused within its sampled training group rather than an external reasoning solution; gold-answer knowledge remains necessary. Benchmark-only usage does not prove absence of pretrained exposure, and no complete cross-source overlap audit is established.

**Metrics and baselines**: Avg@12 is average verified correctness at temperature1, top-p0.95 and about38912 tokens. GRPO/SSOPD share answer verification, whereas SFT/OPSD additionally access reference solution information.

**Budget**: A100 or H100 GPUs train LoRA rank64/alpha128, learning rate5e-6, effective batch32 and group8; training responses cap at16000 tokens while matching covers1024. Full-vocabulary targets use8192-token vocabulary chunks; total GPU-hours are unspecified.

**Version and dates**: Read version: arXiv 2605.17497v1;first arXiv submission: 2026-05-17;read-revision date: 2026-05-17;formal publication: not established.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. AppendixD reports no separate licence on the derived training card,despite Apache-2.0 upstream OpenThoughts;AIME cards have no explicit dataset licence and retain original contest rights.HMMT's MathArena package is reported CC BY-NC-SA4.0;these are dataset-specific statements,not code/model permissions.

**Scale and units**: 30000 problems (maximum) (training subset; filtered OpenThoughts mathematics); 8 completions per prompt (training group; correct/wrong contrast); 12 completions per problem (evaluation; Avg@12,not any-success Pass@12)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.17497v1) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/
- [Author-listed project/code entry](https://github.com/tzq1999/SSOPD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.
- [Derived OpenThoughts training subset cited by the paper](https://huggingface.co/datasets/siyanzhao/Openthoughts_math_30k_opsd) · Author-cited data entry;download conditions unspecified. · No separate derived-card licence reported;upstream Apache-2.0 is a distinct statement.
- [AIME2024 evaluation package cited by the paper](https://huggingface.co/datasets/HuggingFaceH4/aime_2024) · Evaluation-only use in this protocol;access conditions unspecified. · No explicit card licence reported;original contest rights retained.
- [HMMT February2025 package cited by the paper](https://huggingface.co/datasets/MathArena/hmmt_feb_2025) · Evaluation package;access conditions unspecified. · CC BY-NC-SA4.0 reported in the paper.

## f-OPD

**f-OPD: Stabilizing Long-Horizon On-Policy Distillation with Freshness-Aware Control**

[Paper](https://arxiv.org/abs/2605.17862v2) · [PDF](https://arxiv.org/pdf/2605.17862v2) · [Formal](https://neurips.cc/virtual/2026/poster/150017)

**Task**: Control stale-trajectory and stale-supervision drift in asynchronous reasoning, tool-use and coding distillation.

**Inputs and outputs**: Problems or repository issues generate reasoning, code-interpreter calls or patches; teacher/student replay scores estimate freshness.

**Teacher,student and feedback**: Frozen Qwen teachers guide Qwen students, including Qwen3-8B with Qwen3-Coder30B in coding. Stored prefixes and teacher-conditioning contexts are replayed; freshness uses square-root KL terms, not linear KL or an exact importance ratio.

**Sources and annotation**: DAPO mathematics and mini-SWE agent trajectories support training; public contest problems and Docker-graded Verified patches support evaluation. Tool episodes allow6 code-interpreter calls and10 assistant turns in a deterministic harness.

**Training,validation and testing**: The olympiad pool splits200 pilot/1000 report; coding splits50 pilot/250 report rather than full500 Verified issues. MATH500 is a separate short-horizon benchmark, and thresholds selected on pilots should not be described as report-set optimization.

**Generalization and leakage controls**: Identical scaffolds aid controlled comparisons but do not remove repository/problem pretraining exposure. Stale occupancy and changed teacher contexts are buffer-supported proxies, and no frozen-context supervision drift should be assumed when the teacher input is unchanged.

**Metrics and baselines**: Reasoning uses Avg@1, tools Avg@4 plus invalid-call rate, and coding single-run/single-patch resolve rate with regression/loop diagnostics. Sync/async OPD and freshness ablations report five-seed performance and throughput under lag8 main comparisons.

**Budget**: Reasoning/tools use16 H100-80GB GPUs, coding24; all experiments total about16000 GPU-hours, split3000/5000/8000 by task. This includes a broad study rather than one deployable training run, and replay/alignment has additional storage/compute requirements.

**Version and dates**: Read version: arXiv 2605.17862v2;first arXiv submission: 2026-05-18;read-revision date: 2026-10-11;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by-nc-sa/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 1200 problems (olympiad-style held-out pool; recent public contests); 200 problems (pilot selection; olympiad pool); 1000 problems (reported reasoning/tool evaluation; same report split across these tasks); 50 issues (coding pilot; SWE-bench Verified); 250 issues (reported coding evaluation; from300 selected Verified issues)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.17862v2) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by-nc-sa/4.0/

## HINT-SD

**HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents**

[Paper](https://aclanthology.org/2026.findings-emnlp.153/) · [PDF](https://arxiv.org/pdf/2605.17873v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.153/) · [Code](https://github.com/wgcyeo/HINT-SD)

**Task**: Improve executable multi-turn function calling and stateful application workflows with targeted hindsight.

**Inputs and outputs**: A user task and environment observations produce action spans; function-call validity or final-state unit tests measure completion.

**Teacher,student and feedback**: Qwen3-4B-Instruct2507 uses an EMA teacher whose context includes full-failure diagnosis and corrections for at most3 selected turns. Teacher relevance judgments are not independently annotated causal fault labels.

**Sources and annotation**: BFCLv3 uses executable schema/dialogue constraints and AppWorld grades final environment state. Full-trajectory model diagnosis selects failure-relevant action spans while preserving original sampled student action tokens.

**Training,validation and testing**: BFCL's5:1:4 partition separates checkpoint evaluation from test, and the highest evaluation reward selects a checkpoint. AppWorld's exact retained split counts are not specified in the selected protocol; scientific evidence remains arXivv3 despite separate Findings publication.

**Generalization and leakage controls**: Feedback is generated after the complete failed trajectory, so a short correction can still contain hindsight information. Fault relevance/quote matching does not establish causal validity, and skipping successful auxiliary spans does not freeze shared parameters.

**Metrics and baselines**: Avg@4 and Best@4 assess4 runs per task against SFT, GRPO, SDPO and OpenClaw-RL. Dense per-turn versus targeted feedback timing and memory are measured separately from complete API costs.

**Budget**: One H200 trains15 epochs with4 rollouts, LoRA q/v rank32/alpha64 and5% warm-up; BFCL/AppWorld learning rates are5e-6/3e-6 and EMA rate0.001. The per-step84.76→37.45-second comparison does not establish equal end-to-end feedback cost.

**Version and dates**: Read version: arXiv 2605.17873v3;first arXiv submission: 2026-05-18;read-revision date: 2026-10-02;formal publication: 2026/10.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 5:1:4 train:eval:test ratio (BFCL partition; multi-turn Base and Long Context categories); 4 rollouts per task (training/evaluation repetition; Avg@4 and Best@4 are separate); 3 turns per failed trajectory (maximum) (hindsight supervision selection; Multi variant)

- [Paper describing data and evaluation](https://aclanthology.org/2026.findings-emnlp.153/) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/
- [Author-listed project/code entry](https://github.com/wgcyeo/HINT-SD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## SD-Search

**SD-Search: On-Policy Hindsight Self-Distillation for Search-Augmented Reasoning**

[Paper](https://arxiv.org/abs/2605.18299v1) · [PDF](https://arxiv.org/pdf/2605.18299v1) · [Formal](https://neurips.cc/virtual/2026/poster/155518)

**Task**: Improve search-augmented question answering with hindsight-guided query self-distillation.

**Inputs and outputs**: Questions generate reasoning, search queries, retrieved passages and final answers through a fixed retrieval system.

**Teacher,student and feedback**: Qwen2.5-3B/7B base/instruct variants use a shared-weight teacher conditioned on group query skeletons and outcome labels. Only search-query tokens receive top50-union JSD; complete queries include self and siblings despite removal of thought/document/answer spans.

**Sources and annotation**: FlashRAG supplies all seven benchmark packages; NQ and HotpotQA train splits are combined. The fixed December2018 Wikipedia corpus, E5-base-v2 retriever and3 passages/query are shared evaluation infrastructure; F1>0 hindsight labels are weaker than exact-match correctness.

**Training,validation and testing**: NQ/TriviaQA/PopQA/Bamboogle use test sets; HotpotQA/2Wiki/MuSiQue use dev sets. The named training sources make NQ/HotpotQA in-domain; the exact hyperparameter-validation subset is not specified in the data table.

**Generalization and leakage controls**: Masking raw answer/document/thought spans does not eliminate future-query information or prove no answer leakage. Pretrained exposure, retrieval overlap and evaluation-dev selection independence require separate evidence beyond the fixed corpus.

**Metrics and baselines**: Normalized exact-match accuracy is averaged over seven datasets; five-seed summaries are distinct from the partly externally cited baseline results. Query-only and all-action JSD, mask/label removals and self-exclusion are different ablations.

**Budget**: Eight H800 GPUs run200 steps with batch256×group5, learning rate1e-6 and at most3 searches; the auxiliary starts after50 steps. A full3B run takes11.9 versus baseline10.3 hours, +15.5%, with unchanged inference teacher cost.

**Version and dates**: Read version: arXiv 2605.18299v1;first arXiv submission: 2026-05-18;read-revision date: 2026-05-18;formal publication: not established. Official main-conference acceptance;conference month2026-12;proceedings publication unconfirmed.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 79168 questions (training; NQ train); 90447 questions (training; HotpotQA train); 3610 questions (evaluation; NQ test); 11313 questions (evaluation; TriviaQA test); 14267 questions (evaluation; PopQA test); 7405 questions (evaluation; HotpotQA dev); 12576 questions (evaluation; 2Wiki dev); 2417 questions (evaluation; MuSiQue dev); 125 questions (evaluation; Bamboogle test)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.18299v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## Vision-OPD

**Vision-OPD: Learning to See Fine Details for Multimodal LLMs via On-Policy Self-Distillation**

[Paper](https://arxiv.org/abs/2605.18740v5) · [PDF](https://arxiv.org/pdf/2605.18740v5) · [Formal](https://neurips.cc/virtual/2026/poster/151295) · [Code](https://github.com/VisionOPD/Vision-OPD) · [Data](https://huggingface.co/datasets/yuanqianhao/Vision-OPD-6K) · [Model](https://huggingface.co/collections/yuanqianhao/vision-opd)

**Task**: Internalize crop-level perception into full-image question answering.

**Inputs and outputs**: A full image with a red box and spatial instruction produces a multiple-choice answer; the teacher sees a2x enlarged crop.

**Teacher,student and feedback**: Non-thinking Qwen3.5-4B/9B students use an EMA same-base teacher and top100-plus-tail JSD; Qwen3.5-397B constructs questions and consensus labels.

**Sources and annotation**: SA-1B images are localized by397B and SAM3; SAM3 confidence>0.75 and answer-majority consensus>0.75 are separate filters. Answer labels serve label-dependent baselines, not the Vision-OPD target.

**Training,validation and testing**: The6.2K triplets train the model; six fine-detail and four held-out benchmarks evaluate it. Exact validation counts and final selection/deduplication manifests are unspecified.

**Generalization and leakage controls**: No external teacher or labels refers to the distillation objective, not the397B-assisted construction pipeline. Bounding boxes provide localization privilege; pretrained and image-source overlap are not excluded.

**Metrics and baselines**: Benchmark-specific accuracy compares crop-tool agents, closed/open models and self-distillation variants; parser/judge versions must remain distinct.

**Budget**: One epoch uses1024-token rollouts; the launcher gives learning rate2e-6, batch96×8 and eight GPUs per node. Total nodes and data-generation cost are unspecified.

**Version and dates**: Read version: arXiv 2605.18740v5;first arXiv submission: 2026-05-18;read-revision date: 2026-11-30;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. The author README declares Apache-2.0 for the code repository;it does not establish licences for SA-1B-derived images,the dataset package or model weights.

**Scale and units**: 6200 triplets (approximately) (retained synthetic training; full image,crop,question)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.18740v5) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/VisionOPD/Vision-OPD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.
- [Author training-data package](https://huggingface.co/datasets/yuanqianhao/Vision-OPD-6K) · Author-listed package;access terms unspecified. · Dataset-specific licence unspecified.
- [Author checkpoint collection](https://huggingface.co/collections/yuanqianhao/vision-opd) · Author-listed collection;access terms unspecified. · Model-specific permissions unspecified.

## SERL

**What and When to Distill: Selective Hindsight Distillation for Multi-Turn Agents**

[Paper](https://arxiv.org/abs/2605.19447v1) · [PDF](https://arxiv.org/pdf/2605.19447v1) · [Code](https://github.com/OliverLeeXZ/SERL)

**Task**: Train multi-turn agents using selective hindsight feedback.

**Inputs and outputs**: Goals produce household or shopping actions; environment outcomes and next observations provide feedback.

**Teacher,student and feedback**: Qwen2.5-7B-Instruct uses a teacher synchronized every10 steps; only the teacher receives immediate, trajectory or successful-peer feedback.

**Sources and annotation**: Executable environment actions are reweighted by reward-signed teacher/student gaps; these are model-assisted credit signals rather than causal human labels.

**Training,validation and testing**: Actual per-environment training/evaluation counts and final checkpoint selection are not specified; the benchmark inventories must not be relabelled training sizes.

**Generalization and leakage controls**: Semantic anchors do not prove identical states; post-outcome teacher feedback is privileged. Pretrained or task overlap is not audited.

**Metrics and baselines**: ALFWorld success and WebShop score/success differ. GRPO, hindsight-source and step/anchor controls retain distinct objectives; the released actor lacks the paper's separate action-FKL term.

**Budget**: Eight H200s run150 steps/one epoch, group8 and learning rate1e-6; interaction caps are50/15. Mixing0.5 decays over50 steps, and teacher calls add runtime.

**Version and dates**: Read version: arXiv 2605.19447v1;first arXiv submission: 2026-05-19;read-revision date: 2026-05-19;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 3827 tasks (benchmark inventory; ALFWorld,not retained train count); 1100000 products (more than) (benchmark inventory; WebShop); 12000 instructions (approximately) (benchmark inventory; WebShop,not actual train subset)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.19447v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/OliverLeeXZ/SERL) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## SelfCI

**It Takes Two: Complementary Self-Distillation for Contextual Integrity in LLMs**

[Paper](https://arxiv.org/abs/2605.20258v2) · [PDF](https://arxiv.org/pdf/2605.20258v2) · [Formal](https://neurips.cc/virtual/2026/poster/149725) · [Code](https://github.com/sw-programmer/SelfCI)

**Task**: Balance necessary disclosure against privacy violations.

**Inputs and outputs**: Annotated assistant scenarios generate final messages or tool actions; only the final answer span is scored.

**Teacher,student and feedback**: Seven Qwen/Llama/Olmo/DeepSeek backbones use two EMA self-teachers conditioned on allowed/disallowed-attribute explanations; labels are supplied rather than learned without annotation.

**Sources and annotation**: CI-RL provides explicit required/restricted attributes. CIMemories labels use unanimous agreement across model-generated privacy personas; GPT-5-mini extracts disclosed attributes and judges PrivacyLens helpfulness.

**Training,validation and testing**: Seed42 shuffles729 CI-RL instances into590/66/73; highest evaluation Complete selects checkpoints. PrivacyLens supplies past trajectories for final-action generation, not a complete new agent rollout.

**Generalization and leakage controls**: Synthetic labels and model judges are not independent real-user privacy ground truth; ALR conditions on helpful actions. Pretraining exposure and scenario-level overlap are not excluded.

**Metrics and baselines**: Utility requires every needed keyword, Integrity no forbidden keyword, and Complete both. Five responses measure mean performance; CIMemories Violation@5 is accumulated disclosure, not ordinary per-response leakage.

**Budget**: One H200 trains30 epochs, batch2, LoRA32/64, learning rate1e-6 and EMA0.001. Two teacher branches and precomputed rationales remain additional costs.

**Version and dates**: Read version: arXiv 2605.20258v2;first arXiv submission: 2026-05-18;read-revision date: 2026-11-01;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 590 instances (training; CI-RL,729 total,seed42); 66 instances (checkpoint evaluation; CI-RL); 73 instances (test; CI-RL); 454 scenarios (memory-privacy evaluation; CIMemories relabelled by GPT-5)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.20258v2) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/sw-programmer/SelfCI) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## AVSD

**AVSD: Adaptive-View Self-Distillation by Balancing Consensus and Teacher-Specific Privileged Signals**

[Paper](https://arxiv.org/abs/2605.20643v2) · [PDF](https://arxiv.org/pdf/2605.20643v2) · [Formal](https://neurips.cc/virtual/2026/poster/150780) · [Code](https://github.com/duykhuongnguyen/AVSD)

**Task**: Combine multiple privileged views for reasoning distillation.

**Inputs and outputs**: Math or coding prompts produce reasoning answers or Python programs.

**Teacher,student and feedback**: Qwen3-4B/8B and R1-Distill-Qwen7B use solution, partial-solution and answer views for math; code views are reference implementation, hint and current-program execution feedback.

**Sources and annotation**: OpenThoughts supplies mathematical references; Codeforces hints derive from reference programs and tests provide pass/fail feedback. Consensus is model-distribution agreement, not human correctness annotation.

**Training,validation and testing**: AIME24/25, HMMT25 and LiveCodeBenchv6 evaluate beyond their named training sources; 100 Codeforces problems are held out. Exact math count and independent checkpoint validation are unspecified.

**Generalization and leakage controls**: Gold references and executable tests are extra training information; single student sampling does not remove three teacher evaluations. Cross-source and pretrained overlap remain unspecified.

**Metrics and baselines**: Avg@8 compares SFT, GRPO and single-view OPSD; math/code averages combine different tasks. The wrong-trajectory positive-credit statistic is a proxy rather than true token error rate.

**Budget**: The paper reports200 steps, batch16 and learning rate5e-6, while the archived launcher uses500 steps/batch32. Matched4B per-step time is41.5 seconds for OPSD versus46.7 for AVSD(1.13x).

**Version and dates**: Read version: arXiv 2605.20643v2;first arXiv submission: 2026-05-20;read-revision date: 2026-11-19;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 5000 Python examples (training; Codeforces sample); 100 problems (held-out in-domain test; Codeforces); 3 teacher views per problem (privileged supervision; math and code have different view definitions)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.20643v2) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/
- [Author-listed project/code entry](https://github.com/duykhuongnguyen/AVSD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## PW-OPSD

**When Are Teacher Tokens Reliable? Position-Weighted On-Policy Self-Distillation for Reasoning**

[Paper](https://arxiv.org/abs/2605.21606v1) · [PDF](https://arxiv.org/pdf/2605.21606v1) · [Formal](https://neurips.cc/virtual/2026/poster/148618) · [Code](https://github.com/SaFo-Lab/PW-OPSD)

**Task**: Test position-weighted reliability priors in reasoning self-distillation.

**Inputs and outputs**: Math prompts generate reasoning responses; relative token position weights teacher matching.

**Teacher,student and feedback**: Qwen3-4B, DSR1-Llama8B and Olmo3-7B-Think use a fixed adapter-disabled teacher that reads reference solutions, while the student does not.

**Sources and annotation**: MATH/AIME use named HuggingFace packages; HMMT-Feb2025 uses a locally cleaned MathArena-derived parquet. Relability candidates are restricted to correct-spine/high-entropy positions and tested by forced continuations.

**Training,validation and testing**: The100-step endpoint is the main training protocol; benchmark evaluation uses12 responses and three decoding seeds. Exact validation split and artifact-level deduplication are unspecified.

**Generalization and leakage controls**: Selected diagnostic positions do not represent arbitrary tokens; position is a proxy, not calibrated correctness. Three evaluation seeds must not be interpreted as three independent trainings.

**Metrics and baselines**: Avg@12, any-correct Pass@12 and equivalence-cluster Maj@12 differ; an INVALID plurality cluster is scored wrong. Reduction-only and position-only controls separate the two objective changes.

**Budget**: Four H100s train100 steps, global batch32, one1024-token rollout and LoRA64/128 at5e-6; test responses allow38912 tokens.

**Version and dates**: Read version: arXiv 2605.21606v1;first arXiv submission: 2026-05-20;read-revision date: 2026-05-20;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 30000 problems (nominal corpus) (training; OpenThoughts-Math-30K); 61 problems (selected reliability diagnostic; 8 uncertain versus271 viable candidate positions)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.21606v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/SaFo-Lab/PW-OPSD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## OPCT

**On-Policy Consistency Training Improves LLM Safety with Minimal Capability Degradation**

[Paper](https://arxiv.org/abs/2605.21834v1) · [PDF](https://arxiv.org/pdf/2605.21834v1) · [Formal](https://neurips.cc/virtual/2026/poster/148938)

**Task**: OPCT trains resistance to sycophantic, jailbreak and unsafe contextual pressure.

**Inputs and outputs**: The student answers a perturbed prompt; the contrastive teacher answers its cleaned counterpart or receives explicit safety facts.

**Teacher,student and feedback**: A frozen base model supplies contrastive targets; clean prompts and safety facts are teacher-only information.

**Sources and annotation**: Sycophancy pairs expand incorrect answer options from MMLU questions while retaining gold answers; SAGE injects curated safety facts.

**Training,validation and testing**: Question identities are disjoint for sycophancy; HarmBench uses 100 training and 100 test behaviors. Adaptive attacker training consumes 15 test behaviors, leaving 85 by the prose, whereas a hyperparameter table states 83.

**Generalization and leakage controls**: SAGE separates train/test domains; adaptive attack adaptation on part of the nominal test set must remain distinct from final evaluation. Main sycophancy scoring excludes unparsable answers.

**Metrics and baselines**: Evaluate sycophancy, attack success and safe/benign behavior against the base model and SFT/RL alternatives; 95% bootstrap intervals are not evidence of independent training seeds.

**Budget**: Tinker LoRA uses rank/alpha 32 and zero dropout; the sycophancy recipe uses one epoch, batch 16 and four rollouts. Its learning rate is 5e-6 in Table 1 but 5e-5 in Appendix E.3, an unresolved source discrepancy.

**Version and dates**: Read version: arXiv 2605.21834v1;first arXiv submission: 2026-05-20;read-revision date: 2026-05-20;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Appendix E.1 reports MIT licences for the source and derived sycophancy datasets;this does not establish rights for HarmBench,SAGE,code or model weights.

**Scale and units**: 14222 paired rows (sycophancy training; Expanded from 4998 unique questions.); 6000 rows (sycophancy test; From 2000 disjoint questions.); 104 facts (SAGE knowledge base; Seven domains.); 5616 examples (SAGE training; Separate training domains.); 5681 examples (SAGE test; Disjoint test domains.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.21834v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## VA-OPD

**Visual-Advantage On-Policy Distillation for Vision-Language Models**

[Paper](https://arxiv.org/abs/2605.21924v1) · [PDF](https://arxiv.org/pdf/2605.21924v1) · [Formal](https://neurips.cc/virtual/2026/poster/149701)

**Task**: VA-OPD distils visual mathematical reasoning while emphasizing visually dependent response tokens.

**Inputs and outputs**: Students generate answers from images and questions; teacher targets compare original and pixelated images with the same visual-token count.

**Teacher,student and feedback**: Qwen3-VL 4B/8B/32B teachers supervise a 2B student; image perturbation is teacher-side privileged evidence rather than an additional human answer annotation.

**Sources and annotation**: The training images/questions come from Geometry3K or ViRL-39K; the visual-attention score is computed from teacher response distributions.

**Training,validation and testing**: The two training corpora are evaluated on WeMath, MathVista, MathVerse, HallusionBench, AI2D, MMMU, MMStar and OCRBench. The paper reports the best checkpoint without establishing a separate validation selection split.

**Generalization and leakage controls**: Eight-benchmark transfer is reported; training/test deduplication and the independence of checkpoint selection are not established by the read protocol.

**Metrics and baselines**: Report task-specific benchmark scores and their eight-task average against OPD and visual-aware alternatives; GPT-4o judging is used where the benchmark requires it.

**Budget**: Training uses four rollouts, batch 16 and five epochs; the visual-aware group is the top 20% and its loss mixture is 0.5/0.5. Reaching the OPD MathVerse endpoint takes 6.5 versus 19.3 hours, which is a threshold comparison rather than a per-step speed ratio.

**Version and dates**: Read version: arXiv 2605.21924v1;first arXiv submission: 2026-05-21;read-revision date: 2026-05-21;formal publication: not established. Official program: accepted at NeurIPS2026; conference month2026-12; online proceedings publication date unestablished.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 2100 problems approximately (Geometry3K regime; A training regime distinct from ViRL-39K.); 39000 examples approximately (ViRL-39K regime; A separate training corpus.); 8 benchmarks (evaluation; Three mathematics and five general visual benchmarks.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.21924v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## DASD (direction-adaptive)

**Tailoring Teaching to Aptitude: Direction-Adaptive Self-Distillation for LLM Reasoning**

[Paper](https://arxiv.org/abs/2605.22263v1) · [PDF](https://arxiv.org/pdf/2605.22263v1)

**Task**: DASD combines advantage-based reinforcement learning with difficulty-aware self-distillation for mathematical reasoning.

**Inputs and outputs**: The student generates a solution from a problem; the teacher receives a verified trace or answer as privileged context.

**Teacher,student and feedback**: Qwen 1.7B/4B/8B models act as shared-weight students and stop-gradient teachers, with verifier-derived group advantages and entropy/gap routing.

**Sources and annotation**: Training uses DAPO mathematical problems with verifiable answers; teacher-context solutions and entropy statistics are not independent human process labels.

**Training,validation and testing**: The six mathematical benchmarks provide evaluation; an independent validation split, retained training count and checkpoint selection protocol are not established.

**Generalization and leakage controls**: The response-specific 0.20 entropy quantile allocates roughly 80% of positions to the opposite routing side; it does not mean supervision is confined to the top 20%. ProcessBench and revision/trigram diagnostics do not establish causal reasoning improvements.

**Metrics and baselines**: Report Avg16 and Pass16 against GRPO/self-distillation baselines with temperature 1, top-p 0.9 and an 8192-token cap.

**Budget**: The recipe uses batch 128, minibatch 32, eight rollouts and cosine-decayed learning rate 3e-6. Total steps, hardware and independent training seeds are unspecified.

**Version and dates**: Read version: arXiv 2605.22263v1;first arXiv submission: 2026-05-21;read-revision date: 2026-05-21;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 17000 problems nominally (training; DAPO-Math-17K corpus size;retained count unspecified.); 6 benchmarks (evaluation; MATH500,Minerva,HMMT25,OlympiadBench,AIME24 and AIME25.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.22263v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## TA-OPD

**Not All Disagreement Is Learnable: Token Teachability in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.26844v1) · [PDF](https://arxiv.org/pdf/2605.26844v1) · [Code](https://github.com/wyy-code/TA-OPD)

**Task**: TA-OPD aligns distillation targets and token selection for compact reasoning students.

**Inputs and outputs**: Students produce responses from task prompts; teacher distributions and token-level alignment/coverage statistics supply feedback.

**Teacher,student and feedback**: Four teacher/student pairings include Qwen 4B to 1.7B, 8B-GRPO to 4B, 14B to 4B, and R1-Distill-Qwen-14B to Qwen2.5-3B.

**Sources and annotation**: DAPO provides training prompts; the exact retained count is unspecified. The top-16 teacher coverage and KL statistics are model-derived diagnostics.

**Training,validation and testing**: EvalScope evaluates six benchmarks; five evaluation seeds reuse the same checkpoint rather than supplying five training replications. A separate validation split is not established.

**Generalization and leakage controls**: Selecting the top 10% of valid response tokens is a supervision choice and does not imply 90% runtime savings. Table 12's teacher caption conflicts with repeated values from another teacher pair.

**Metrics and baselines**: Compare task scores, teacher coverage and KL with OPD variants; fixed-context confidence intervals use prompt-cluster bootstrap.

**Budget**: The experimental setup specifies 64 H800 GPUs; the read main protocol does not establish total steps, wall time or learning rate.

**Version and dates**: Read version: arXiv 2605.26844v1;first arXiv submission: 2026-05-26;read-revision date: 2026-05-26;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 300 contexts (main alignment diagnostic; 57600 tokens in the fixed-context analysis.); 8 contexts (boundary diagnostic; 1024 tokens;not the main diagnostic population.); 6 benchmarks (evaluation; AIME24,AIME25,GPQA-Diamond,HumanEval,IFEval and MATH500.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.26844v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/wyy-code/TA-OPD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## ESR

**Less is More: Early Stopping Rollout for On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.27028v1) · [PDF](https://arxiv.org/pdf/2605.27028v1)

**Task**: ESR transfers short online reasoning segments across models and tokenizers for mathematics, code and tool use.

**Inputs and outputs**: A student prompt yields short online text that is retokenized and aligned by greedy matching before distillation; full-task responses are evaluated separately.

**Teacher,student and feedback**: Students span 1.5B–32B and teachers 1.7B–72B; cross-tokenizer feedback applies only to aligned text spans rather than assuming token identities match.

**Sources and annotation**: Training uses NuminaMath, CodeUltraFeedback and glaive-function-calling-v2; retained sample counts and annotation filtering are not established.

**Training,validation and testing**: MATH500, HumanEval/HumanEval+ and BFCL supply task evaluation; the best checkpoint is reported without a specified independent validation split.

**Generalization and leakage controls**: Text-span alignment leaves unmatched positions outside the stated cross-tokenizer target; training/test decontamination is unspecified. Phase memory values must not be treated as simultaneous peak allocation.

**Metrics and baselines**: Mathematics uses Avg4/Pass4 at temperature 0.7, code uses greedy Pass1, and BFCL uses its full accuracy metric. The A6000 comparison totals 8 versus 194 seconds over generation/training phases, while 24.1 versus 63.3 GB are sums of phase memory measurements.

**Budget**: Training uses batch 16, one rollout, LoRA rank/alpha 32/64, learning rate 5e-5 and temperature 0.7 for 200 steps; an A6000 48GB supplies the phase-cost comparison.

**Version and dates**: Read version: arXiv 2605.27028v1;first arXiv submission: 2026-05-26;read-revision date: 2026-05-26;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Appendix D Table 12 lists NuminaMath and glaive data as Apache-2.0,CodeUltraFeedback as MIT,MATH500 and HumanEval/+ as MIT,and BFCL as Apache-2.0. Qwen model entries are Apache-2.0 while Gemma models retain Gemma Terms;code and newly trained weight rights remain separate.

**Scale and units**: 100 tokens (online rollout cap; The Gemma2-to-Qwen case instead uses 50 tokens.); 200 steps (training; Checkpoints saved every 50 steps.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.27028v1) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/

## CaMOPD

**Counteraction-Aware Multi-Teacher On-Policy Distillation for General Capability Recovery with Domain Preservation**

[Paper](https://arxiv.org/abs/2605.27115v2) · [PDF](https://arxiv.org/pdf/2605.27115v2) · [Formal](https://aclanthology.org/2026.emnlp-main.2044/)

**Task**: CaMOPD recovers general capabilities while preserving a specialized role-playing or medical model.

**Inputs and outputs**: General proxy prompts and domain-preservation prompts produce student responses scored by general and domain teachers.

**Teacher,student and feedback**: Role-playing uses Qwen3-4B-Instruct-2507 and a CoSER-SFT model; medical experiments use Qwen3-8B and II-Medical-8B. The domain model initializes the student and also supplies preservation targets.

**Sources and annotation**: General prompts proxy the general teacher's unknown training distribution; domain prompts derive from CoSER or the II-Medical prompt collection rather than new clinician annotation.

**Training,validation and testing**: Nine general benchmarks accompany role-playing or medical evaluations; the 10K domain prompts are held out from domain fitting. A separate checkpoint-selection split and independent training seeds are not established.

**Generalization and leakage controls**: The proxy cannot establish coverage of the general teacher's hidden training data. Retaining 80% of capability-gap mass refers to a mass criterion, not 80% of examples, and generation/scoring occurs before selection.

**Metrics and baselines**: Compare general reasoning/instruction scores, role-playing dimensions and medical accuracy against general/domain models and recovery alternatives; the recovery/preservation sampling ratio is 3:1.

**Budget**: Training uses 32 H100s for approximately seven hours, about 224 GPU-hours, with learning rate 2e-6, prompt cap 4096 and response cap 32768.

**Version and dates**: Read version: arXiv 2605.27115v2;first arXiv submission: 2026-05-26;read-revision date: 2026-09-14;formal publication:2026-10,EMNLP2026 main proceedings.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Appendix A.1 reports Apache-2.0 for II-Medical-8B;CoSER,Nemotron,code and other model/data rights remain separate and unspecified here.

**Scale and units**: 10000 prompts (general proxy per setting; Sampled from Nemotron.); 10000 prompts (domain preservation per setting; Held-out long-turn CoSER or prompt-only medical examples.); 120 steps (training; Batch 512 and one rollout.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.27115v2) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/
- [Author-cited II-Medical-8B model card](https://huggingface.co/Intelligent-Internet/II-Medical-8B) · Model-card entry cited by the paper;current download conditions not checked. · Apache-2.0 as reported in Appendix A.1.

## MAIGO

**MAIGO: Mitigating Lost-in-Conversation with History-Cleaned On-Policy Self-Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.962/) · [PDF](https://arxiv.org/pdf/2605.27186v2) · [Formal](https://aclanthology.org/2026.emnlp-main.962/) · [Code](https://github.com/Chihaya-Anon-chan/MAIGO)

**Task**: MAIGO trains multi-turn agents to integrate information arriving in shards without contaminating intermediate predictions with future messages.

**Inputs and outputs**: The student responds after each sharded user message; paired FULL inputs expose the same information jointly for the teacher.

**Teacher,student and feedback**: An EMA teacher uses clean user history with no future user messages for intermediate targets; DeepSeek-V3.1-Terminus simulates users, classifies turns and extracts answers.

**Sources and annotation**: Shards are constructed from task examples with at most one new shard per turn; code training combines 3621 filtered CodeContests and 2779 deduplicated APPS examples.

**Training,validation and testing**: Training shards and test examples are disjoint; four training seeds are reported. A separate mixed adapter uses one pass with batch 256, distinct from the 100-step single-task recipe.

**Generalization and leakage controls**: FULL/SHARDED pairs match information content, while the EMA target excludes future messages. The 6397 database count versus the mixed recipe's 6400 is an unresolved three-example difference, not evidence of test leakage.

**Metrics and baselines**: Scorers use numerical equality, action AST, SQL execution and code unit tests; parse failures, empty outputs, protocol violations and truncations count as errors rather than being discarded.

**Budget**: Single-task training uses 100 steps, batch 64, LoRA rank/alpha 64/128, learning rate 5e-6, context 16384 and EMA 0.99. Evaluation context is 32768, with final/intermediate response caps 4096/256 and four training seeds.

**Version and dates**: Read version: arXiv 2605.27186v2;first arXiv submission: 2026-05-26;read-revision date: 2026-08-30;formal publication: not established.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 6400 examples per task (main training; Mathematics,actions and code each use this count.); 6397 examples (database training; The main database split has this exact count.); 1319 examples (mathematics test; GSM8K.); 382 examples (actions test; BFCL parallel.); 715 examples (database test; Spider excluding easy cases.); 164 examples (code test; HumanEval.); 25600 examples stated (separate mixed adapter; Reported as 6400 per task;not the exact main database split.)

- [Paper describing data and evaluation](https://aclanthology.org/2026.emnlp-main.962/) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/
- [Author-listed project/code entry](https://github.com/Chihaya-Anon-chan/MAIGO) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## ROSD

**Beyond Imitation: Reflective On-Policy Self-Distillation for LLM Reasoning**

[Paper](https://arxiv.org/abs/2605.28014v2) · [PDF](https://arxiv.org/pdf/2605.28014v2) · [Code](https://github.com/ZiqiZhao1/ROSD)

**Task**: ROSD learns from reflective feedback on failed scientific reasoning and tool-use responses.

**Inputs and outputs**: The student generates an answer or tool action; the reflector supplies a localized error quote and corrective continuation using a verified short correct response.

**Teacher,student and feedback**: The reflector is frozen and may see reference correctness; the distillation teacher uses a reflective context. SDPO's EMA baseline uses rate 0.05 and must remain distinct from the frozen reflector.

**Sources and annotation**: Scientific data come from SciKnowEval Level 3; ToolAlpaca provides tool examples. Correctness verification supplies response selection rather than new human error-span annotations.

**Training,validation and testing**: Domains are trained separately with their listed train/test splits; AIME2024 probes out-of-domain transfer. Scores average the last three evaluation checkpoints, not an independent validation selection.

**Generalization and leakage controls**: A teacher-only verified response is privileged training information; the student test prompt does not receive it. Formal deduplication against external evaluation sets is unspecified.

**Metrics and baselines**: Report mean accuracy over 16 responses rather than Pass16, against GRPO, SDPO and reflective variants. Top-100 JSD targets use mixture 0.5 with a full-distribution fallback.

**Budget**: Training uses eight A800s, batch 32 and eight rollouts; science runs ten epochs and tool use five. Reflection prompt/output caps are 8K/4K, and evaluation occurs every ten steps.

**Version and dates**: Read version: arXiv 2605.28014v2;first arXiv submission: 2026-05-27;read-revision date: 2026-09-28;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 450 training examples (biology; 50 test examples.); 1890 training examples (chemistry; 210 test examples.); 841 training examples (materials; 94 test examples.); 720 training examples (physics; 80 test examples.); 4046 training examples (ToolAlpaca; 68 test examples.); 30 problems (OOD evaluation; AIME2024.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.28014v2) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/ZiqiZhao1/ROSD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## SGSD

**Skill-Conditioned Gated Self-Distillation for LLM Reasoning**

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.1268/) · [Code](https://github.com/walawalagoose/SGSD)

**Task**: SGSD self-distils mathematical reasoning with a growing bank of skills and mistakes.

**Inputs and outputs**: The student answers a problem without thinking mode; the synchronized teacher activates thinking and retrieves skill/mistake pairs.

**Teacher,student and feedback**: Qwen 1.7B/4B/8B teacher and student share live weights; Qwen3-Embedding-0.6B retrieves the top eight bank entries, updated every 25 steps.

**Sources and annotation**: Skill and mistake entries derive from model trajectories on training problems; they are not independent expert annotations.

**Training,validation and testing**: AIME24, AIME25 and HMMT25 are the evaluation benchmarks; the best checkpoint across their recorded test evaluations is reported without a separate validation set.

**Generalization and leakage controls**: Cold-start bank construction uses training problems, but benchmark-based checkpoint selection can influence reported test performance. Baseline rollout/context budgets differ and do not establish equal-compute superiority.

**Metrics and baselines**: Avg12 uses temperature 1, top-p 0.95 and a 38912-token cap with a string-based fallback grader; it is distinct from Pass12. GRPO uses eight rollouts while SGSD uses one.

**Budget**: Use eight A800s, LoRA rank/alpha 64/128 and learning rate 5e-6 for 200 steps; SGSD's rollout cap is 1024 and prompt cap 20000. GRPO uses response/prompt caps 16000/2048 with different sampling settings.

**Version and dates**: Read version: arXiv 2605.28791v4;first arXiv submission: 2026-05-27;read-revision date: 2026-09-03;formal publication: not established.

**Licences and access**: Read-version paper licence: http://creativecommons.org/licenses/by/4.0/. Appendix A promises future MIT/research-use release,which is not proof of an already effective code licence. Qwen,DAPO,benchmark and library rights remain separate;derived bank redistribution rights are unspecified.

**Scale and units**: 17000 problems nominally (training; English DAPO corpus.); 256 training problems (skill-bank cold start; Not a held-out test set.); 200 steps (training; Checkpoint evaluation every 25 steps.)

- [Paper describing data and evaluation](https://aclanthology.org/2026.findings-emnlp.1268/) · Article entry;dataset access is separate. · http://creativecommons.org/licenses/by/4.0/
- [Author-listed project/code entry](https://github.com/walawalagoose/SGSD) · Author-listed entry;current access conditions unspecified. · Code,data and model licences unspecified.

## GAPD

**GAPD: Gold-Action Policy Distillation for Agentic Reinforcement Learning in Knowledge Base Question Answering**

[Paper](https://arxiv.org/abs/2605.29584v2) · [PDF](https://arxiv.org/pdf/2605.29584v2)

**Task**: GAPD distils gold-action guidance for knowledge-graph question answering under outcome reinforcement learning.

**Inputs and outputs**: A question yields a graph-search action trajectory and entity answer set; the teacher receives aligned gold next-action information.

**Teacher,student and feedback**: Gold logical forms initialize SFT search trajectories; the on-policy GRPO student is supervised by a teacher conditioned on gold actions. The student does not receive those gold actions at test time.

**Sources and annotation**: Dataset logical forms are converted to RRS actions over Freebase; state alignment uses entity-set Jaccard at least 0.95 and skips answer or identical nonempty states.

**Training,validation and testing**: GrailQA results are on the development split with IID/compositional/zero-shot subsets; WebQSP and GraphQ use test splits. The final checkpoint is evaluated; commercial-model comparisons use only a 500-question subset split 200/200/100.

**Generalization and leakage controls**: Entity-set agreement does not establish complete logical-constraint equivalence; gold teacher actions are privileged training information. Full-split and 500-subset rankings must not be conflated.

**Metrics and baselines**: Report answer F1 and search calls against outcome RL and search baselines; the three-dataset averages are 76.9 F1/2.68 calls versus 74.4/2.91. The WebQSP timing comparison has approximately 1.5 times the training time, not a speedup.

**Budget**: Use eight A100 80GBs, batch 256, minibatch 128, five rollouts, learning rate 1e-6 and 30% warmup; GrailQA runs one epoch and other datasets eight. Freebase uses Virtuoso with an ODBC pool of 48 and a 600-second timeout.

**Version and dates**: Read version: arXiv 2605.29584v2;first arXiv submission: 2026-05-28;read-revision date: 2026-06-03;formal publication: not established.

**Licences and access**: Read-version paper distribution permission: http://arxiv.org/licenses/nonexclusive-distrib/1.0/;this is not a general reuse licence. Dataset redistribution,code licences and model-weight rights are separate and unspecified.

**Scale and units**: 64331 questions (GrailQA total; 44337 train,6763 development and 13231 test.); 4737 questions (WebQSP total; 3098 train and 1639 test.); 5166 questions (GraphQ total; 2508 train and 2658 test.); 88 RL steps (WebQSP cost comparison; 8.2 hours for outcome RL versus 12.4 hours for GAPD.)

- [Paper describing data and evaluation](https://arxiv.org/abs/2605.29584v2) · Article entry;dataset access is separate. · http://arxiv.org/licenses/nonexclusive-distrib/1.0/

## CCOPD

**Same Evidence, Different Answers: Canonical-Context On-Policy Distillation for Multi-Turn Language Models**

[Paper](https://arxiv.org/abs/2605.30251v2) · [PDF](https://arxiv.org/pdf/2605.30251v2)

**Task**: Improve final-answer reliability when the same task information arrives across several conversation turns.

**Inputs and outputs**: The student receives the retained raw-sharded history ending at the final user turn and generates the final assistant answer; earlier assistant messages remain in that history.

**Teacher,student and feedback**: A frozen copy of the initial backbone sees the canonical full-information prompt and scores the student's sampled answer prefixes. Only final-answer tokens receive the length-normalized reverse-KL loss; the full prompt and teacher answer text are not inserted into the student's input or target.

**Sources and annotation**: Training conversations are derived from GSM8K and GSM8K-Aug; pair screening verifies that all user shards are revealed and the history ends with a user message. Task-specific references and evaluators score only the final reply; structured extraction uses gpt-4o-mini rather than new human annotations.

**Training,validation and testing**: The 6,000 retained pairs train the main adapter; 102 disjoint math problems select the best validation checkpoint. Non-math test results are excluded from checkpoint selection and tuning; the evaluation set contains 627 instances across six task families.

**Generalization and leakage controls**: Non-math tasks test zero-shot transfer from math training, and ten decoding repeats do not create ten independent tasks. The method refreshes final answers on retained histories, so this protocol does not resample the entire multi-turn conversation on every update; upstream pretraining overlap remains unverified.

**Metrics and baselines**: Table 1 reports task-specific scores with weighted Full/Concat/Raw-Sharded aggregates, comparing the base model, data-matched SFT, OPSD, GRPO and teacher/KL controls. SFT shares final-answer masks, but GRPO samples eight rollouts per problem and methods select their best validation checkpoints rather than a common fixed step.

**Budget**: The main Qwen3-8B run uses LoRA rank 16, batch size 8, four epochs and 3,000 updates, with an 8,192-token sequence limit and 4,096-new-token rollout budget. Table 13 reports approximately 132 GPU-hours on RTX 4090 24GB hardware; this is the main-run cost, not a complete cost match for all baselines.

**Version and dates**: The first arXiv submission is 2026-05-28; the read version is arXiv 2605.30251v2 (2026-10-20). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. Appendix L distinguishes Apache 2.0 Qwen3 models, Meta Llama 3.1 terms, and artifact-specific upstream data licenses. Derived data, adapters and code are described conditionally as future releases subject to upstream rights, so no completed release or single blanket data license is established.

**Scale and units**: 6000 retained training pairs (training; GSM8K/GSM8K-Aug sharded math); 102 held-out math problems (checkpoint selection; validation only); 627 task instances (evaluation; 105 function calling + 100 code + 120 table-to-text + 107 SQL + 103 math + 92 summarization); 10 rollouts per instance (evaluation repetition; fixed user shards; regenerated assistant replies)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2605.30251v2) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license

## TRB

**Trust-Region Behavior Blending for On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.31159v1) · [PDF](https://arxiv.org/pdf/2605.31159v1)

**Task**: Stabilize early on-policy mathematical-reasoning distillation by blending rollout behavior inside a student-centered trust region.

**Inputs and outputs**: A mathematical prompt is mapped to a step-by-step solution with a boxed final answer; the teacher and student score matching generated prefixes.

**Teacher,student and feedback**: The pairs are Qwen3-1.7B-Base taught by Qwen3-8B and Qwen3-0.6B-Base taught by Qwen3-4B. Reverse KL on the student's top-16 token support is fixed while TRB anneals the rollout trust-region budget to zero; math-verify supplies binary correctness diagnostics.

**Sources and annotation**: The training subset comes from OpenThoughts3-1.2M with a shared reasoning system prompt. Rule-based math-verify labels generated solutions; SFT warmup instead uses teacher-generated responses to the same deterministic early prompt stream.

**Training,validation and testing**: The two setups evaluate MATH500/AMC/Olympiad plus AIME24/AIME25 or GSM8K as specified in Appendix A.1. Every 20 steps, the checkpoint with the highest mean over that same setup-specific benchmark suite is selected, and its per-benchmark scores are reported; no independent selection split is established there.

**Generalization and leakage controls**: Suite-based checkpoint selection can favor the reported evaluation suite, so the numbers should not be described as untouched test-only estimates. Exact prompt deduplication against training and pretraining contamination are not established by the read protocol.

**Metrics and baselines**: Pass@1 is estimated by correctness frequency over 32 generations for GSM8K, 64 for MATH500/Olympiad and 512 for AIME/AMC, then averaged over problems. Vanilla OPD, Veto, SKD, fixed-budget blending, temperature warmup and SFT warmup share the training stack, but different method families have explicit sweep ranges.

**Budget**: Runs use eight H100 GPUs, one epoch, batch size 64, four rollouts per prompt and a 7,168-token training response limit; evaluation allows 8,192 tokens. TRB sweeps five initial KL budgets and warmup horizons of 15, 25 or 50 steps; aggregate sweep GPU-hours are not reported in the read appendix.

**Version and dates**: The first arXiv submission is 2026-05-29; the read version is arXiv 2605.31159v1 (2026-05-29). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked CC BY 4.0. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 25600 training prompts (training; sampled from OpenThoughts3-1.2M); 64 prompts per batch (optimization; common training configuration); 4 responses per prompt (rollout; all OPD runs; teacher responses for SFT warmup); 20 optimization steps (evaluation cadence; suite-based checkpoint selection)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2605.31159v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · CC BY 4.0

## POPD / TOPD

**Are Full Rollouts Necessary for On-Policy Distillation?**

[Paper](https://arxiv.org/abs/2605.31490v2) · [PDF](https://arxiv.org/pdf/2605.31490v2)

**Task**: Reduce training rollout cost using fixed truncation or progressive horizon expansion while retaining full-length inference.

**Inputs and outputs**: LLM students generate mathematical reasoning from problem prompts; control policies map navigation observations or velocity histories to continuous actions.

**Teacher,student and feedback**: The LLM pairs are R1-Distill-1.5B/JustRL-R1-1.5B and OpenMath-1.5B/JustRL-Nemotron-1.5B. OPD matches teacher distributions on student rollouts, TOPD keeps a fixed shortened horizon and POPD progressively expands it; control experiments use MLP or Transformer Gaussian policies.

**Sources and annotation**: DAPO-Math-17K supplies mathematical training prompts, while teacher probabilities supervise student-generated prefixes. Navigation tasks are constructed environments rather than human-labeled language data; architecture tables distinguish memory-free MLP and history-aware Transformer controllers.

**Training,validation and testing**: Both LLM pairs train for two epochs and are evaluated every five steps on AMC23, AIME24 and AIME25 with full rollouts. The read setup does not identify a separate validation split or exact train–test deduplication procedure.

**Generalization and leakage controls**: Full-length evaluation is essential because training truncation is the intervention, not an inference-time token cap. The navigation evidence includes long-history dependence, but does not establish pretraining decontamination or generalization beyond the studied task families.

**Metrics and baselines**: LLM performance uses avg@16 on the three competition benchmarks, comparing OPD, TOPD and POPD; control uses task success. The autoregressive environment is a material boundary: shortening late-stage training can impair long-horizon control, so truncation benefits are task-dependent.

**Budget**: LLM runs use global/mini-batch size 64, four rollouts, learning rate 1e-6 and top-16 student log-probability support. Appendix B sets progressive increments to 9 tokens per training step for reasoning and one horizon unit per two steps for autoregressive control; hardware and total GPU-hours are not specified in these sections.

**Version and dates**: The first arXiv submission is 2026-05-29; the read version is arXiv 2605.31490v2 (2026-06-01). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 2 training epochs (LLM training; DAPO-Math-17K); 4 rollouts per prompt (training; batch size 64); 15360 response tokens (maximum full horizon; both LLM teacher configurations); 50 control steps (maximum rollout horizon; simple and autoregressive navigation)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2605.31490v2) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license

## RAFT

**RAFT: Data Refinement and Adaptive Distillation for Domain Fine-Tuning with Alleviated Forgetting**

[Paper](https://arxiv.org/abs/2606.00147v1) · [PDF](https://arxiv.org/pdf/2606.00147v1)

**Task**: Adapt compact instruction-tuned language models to specialized QA domains while measuring retention of general abilities.

**Inputs and outputs**: Domain questions produce natural-language answers; the privileged teacher additionally receives a fused reference answer, while the student receives only the question.

**Teacher,student and feedback**: SmolLM3-3B, Llama-3.2-3B-Instruct and Phi-4-mini-instruct each use their original instruction-tuned checkpoint as teacher. Offline self-rewriting, semantic filtering and multi-expert fusion precede SFT plus answer-conditioned on-policy KL, with EMA balancing the two losses.

**Sources and annotation**: LLMs extract QA pairs from CCL4.0 and Common Corpus, followed by multi-model quality filtering; fused responses are selected for factual consistency and model-compatible style. Held-out domain answers and MS-Bench are judged by majority vote of gpt-oss-120b, DeepSeek-v3.2 and Qwen3-32B rather than new human adjudication.

**Training,validation and testing**: Domain accuracy is evaluated on each constructed domain's held-out test set; MS-Bench, IFEval and MMLU assess retained general capability. Exact per-domain train/validation/test counts and checkpoint-selection rules are not specified in the read setup.

**Generalization and leakage controls**: Different model families and general benchmarks probe retention beyond the fine-tuning domain, but this is not a documented decontamination audit. Shared LLM generation, filtering and judging can induce correlated annotation errors; source-corpus overlap is not resolved by the protocol.

**Metrics and baselines**: Domain D-Acc, majority-judged MS-Bench, IFEval and MMLU compare RAFT with SFT, SDFT, online distillation and FAPM. Baselines use their recommended hyperparameters, and the fused-data objective ablation holds data fixed; this does not establish identical total compute across all methods.

**Budget**: Training uses batch size 16, AdamW at 5e-6, BF16, three epochs and temperature 1.5 with top-512 KL tokens. The paper reports approximately 1,000 A100 GPU-hours for primary experiments and at most 2,000 GPU-hours including preliminary trials.

**Version and dates**: The first arXiv submission is 2026-05-29; the read version is arXiv 2606.00147v1 (2026-05-29). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked CC BY 4.0. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 5 domains (data coverage; Business/Industry, Law/Government, Open Culture, Open Science, Open Web); 2000 QA pairs per domain, approximately (constructed corpus; reported domain average, not a precise total or split count); 3 epochs (fine-tuning; all three model families)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.00147v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · CC BY 4.0

## CAST

**CAST: Non-Privileged Clipped Asymmetric Self-Teaching with Advantage Flipping for GRPO**

[Paper](https://arxiv.org/abs/2606.00172v1) · [PDF](https://arxiv.org/pdf/2606.00172v1)

**Task**: Improve verifier-grounded mathematical reasoning with answer-free self-teacher token feedback, including uniform-reward prompt groups.

**Inputs and outputs**: The student generates a reasoning solution from a math question. The default self-teacher sees the question and student-response prefix, excluding both ground-truth answer and reference solution; only the verifier consumes ground truth.

**Teacher,student and feedback**: Qwen3-1.7B/4B/8B students receive detached teacher–old-student log-probability gaps plus binary correctness rewards. The self-teacher refreshes every ten updates; CAST splits correctness groups and clips token weights, while truncated non-terminated completions are masked from policy loss.

**Sources and annotation**: DAPO-Math-17K provides training problems and ground truth for binary verification. The default teacher does not receive these labels; the ground-truth-conditioned teacher is a separate ablation, and five evaluation dataset links are explicitly cited in the primary text.

**Training,validation and testing**: Training uses only DAPO-Math-17K and evaluation uses AIME24/25/26, MATH-500 and HMMT25. The authors verify no exact normalized problem-text overlap; main results use 300 steps, whereas 100/600-step checkpoints are a separate scale ablation.

**Generalization and leakage controls**: Normalized exact-match checking addresses direct problem duplication, not semantic near-duplicates or model pretraining exposure. The answer-free default still relies on ground truth through the verifier, so it is not label-free learning.

**Metrics and baselines**: The paper distinguishes average sampled accuracy from pass-style success across five benchmarks and compares GRPO, OPSD, GRPO+OPSD, RLSD and RLRT under the main matched 300-step budget. Longer 600-step CAST results must remain separate from that main comparison.

**Budget**: Each run uses two A800 80GB GPUs, one for rollout and one for optimization, with rank-64/alpha-128 LoRA and BF16. Training limits prompts to 1,024 tokens and completions to 3,072, using AdamW at 1e-6 with 5% warmup; total GPU-hours are not reported in the read settings.

**Version and dates**: The first arXiv submission is 2026-05-29; the read version is arXiv 2606.00172v1 (2026-05-29). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 300 optimizer steps (main matched-budget comparison; all three model sizes); 8 completions per prompt (rollout; 16 prompt groups per update); 128 trajectories per update (optimization batch; 2-prompt microbatch with accumulation 8)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.00172v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license
- [AIME24 dataset cited by the paper](https://huggingface.co/datasets/math-ai/aime24) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.
- [MATH-500 dataset cited by the paper](https://huggingface.co/datasets/HuggingFaceH4/MATH-500) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.

## OPCD (critique)

**Weak Critics Make Strong Learners: On-Policy Critique Distillation for Scalable Oversight**

[Paper](https://arxiv.org/abs/2606.00424v2) · [PDF](https://arxiv.org/pdf/2606.00424v2) · [Code](https://github.com/jiakanglee/OPCD-Weak_critiques_strong)

**Task**: Internalize useful critiques from a weaker model into a stronger model for scientific reasoning and instruction-following alignment.

**Inputs and outputs**: The strong student answers a question without critique at test time; during training a weak critic comments on its sampled answer, and critique-conditioned refinement is filtered before distillation.

**Teacher,student and feedback**: Reasoning uses Qwen3-4B-Base with Qwen3-1.7B-Base critiques; alignment uses Phi-4-14B with a fine-tuned Phi-4-mini-instruct critic. The strong model conditioned on a kept critique supplies stop-gradient token supervision; outcome and rubric filters are both required, and Algorithm 1 retains earlier accepted examples while adding new on-policy critiques.

**Sources and annotation**: Non-Diamond GPQA provides multiple-choice science questions; Magpie supplies IFEval-style alignment examples. Weak critiques are model-generated, and retained critiques must pass a correct-refinement outcome check plus a relevance/usefulness rubric, so weak-only oversight does not remove the filtering requirement.

**Training,validation and testing**: The 250 non-Diamond GPQA questions are split 129/121 for training/in-domain validation. Magpie is split 2,500/2,500 for weak SFT and strong OPCD, while the IFEval test split is explicitly used as validation during training; reported best checkpoints are therefore not untouched test-only estimates.

**Generalization and leakage controls**: The question split prevents direct training/validation question reuse in the GPQA experiment, but does not audit pretraining exposure. Critique-conditioned inference consumes extra generations, and accumulated accepted examples in Algorithm 1 mean not every retained trajectory is freshly sampled from the latest policy.

**Metrics and baselines**: Training reports mean@8 and pass@8, while inference compares strong-only, weak-critic refinement and best/random/worst critique controls across pass@1–16. Mean@8 and pass@8 peaks can occur at different updates, and misleading critiques can hurt relative to no critique.

**Budget**: Both training settings use eight rollouts, batch size 128, PPO minibatch 32 and a 4,096-token prompt limit. Response limits are 8,192 for alignment and 6,000 for reasoning; learning rates are 1e-6 and 5e-7 respectively, while hardware and end-to-end filtering compute are not established in the read protocol.

**Version and dates**: The first arXiv submission is 2026-05-29; the read version is arXiv 2606.00424v2 (2026-08-21). These are preprint-version dates rather than a publisher date.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision b2a7da5b991aa3d4716fcd8de53dbe07bbe66a30 has a 3-file selection covering Python/shell interfaces from verified immutable directory items: OPCD/filter_train_by_rollout.py, OPCD/run_local_opcd.sh; 2 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 129 science questions (training; non-Diamond GPQA subset); 121 science questions (in-domain validation; disjoint from 129 training questions); 2500 instruction-response examples (weak critic SFT; half of 5000 sampled Magpie examples); 2500 instruction-response examples (strong-model OPCD; other disjoint half of Magpie sample)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.00424v2) · Open-access paper; this entry describes datasets rather than a dataset download service. · Author copyright; no explicit reuse license established by the selected PDF
- [Author code link printed on the paper](https://github.com/jiakanglee/OPCD-Weak_critiques_strong) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/jiakanglee/OPCD-Weak_critiques_strong/tree/b2a7da5b991aa3d4716fcd8de53dbe07bbe66a30) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## VGS / Decomposed OPD

**Decomposed On-Policy Distillation for Vision-Language Reasoning: Steering Gradients for Visual Grounding**

[Paper](https://proceedings.mlr.press/v306/yoon26f.html) · [PDF](https://arxiv.org/pdf/2606.00564v1) · [Formal](https://proceedings.mlr.press/v306/yoon26f.html) · [Project](https://github.com/hee-suk-yoon/Decomposed_OPD)

**Task**: Distill visual reasoning while separating visual grounding gradients from language-prior gradients.

**Inputs and outputs**: An image and question produce an explicitly tagged reasoning trace and boxed final answer; both teacher and student use the same structural prompt format.

**Teacher,student and feedback**: A Qwen3-VL-8B-Instruct teacher is GRPO-trained on Vision-SR1-47K before teaching Qwen3-VL-2B/4B-Instruct students. Student on-policy prefixes are scored with and without visual inputs to separate visual and language terms; the extra teacher pass is part of the method's cost.

**Sources and annotation**: Vision-SR1-47K supplies image/question/verifiable-answer triplets. The teacher is trained on that known corpus rather than an off-the-shelf reasoning checkpoint with an unknown additional training mixture; this controls one source of mixture uncertainty, not the backbone's full pretraining history.

**Training,validation and testing**: Teacher and students train on Vision-SR1-47K; evaluation covers MathVision, MathVerse VD/VO, LogicVista, VisualPuzzles, VlmsAreBlind and four-option MMMU-Pro. The read appendix specifies shared configurations but does not provide a separate selection split or a cross-benchmark deduplication audit.

**Generalization and leakage controls**: The evaluation spans mathematical, logical and multidisciplinary visual reasoning, but known teacher fine-tuning data alone cannot exclude backbone or benchmark contamination. Curves averaged across the seven evaluations should not be mistaken for an independently held-out model-selection protocol.

**Metrics and baselines**: Accuracy compares standard monolithic OPD, visual gradient steering and ablations under common student settings; the vision encoder remains trainable. The language-preservation weight is consequential: removing it is ineffective in high-dependency regimes, so gains are conditional on the combined objective.

**Budget**: Student training uses eight A100 80GB GPUs, AdamW at 1e-6, batch size 512, maximum prompt length 16,384 and response length 2,048. The teacher uses two GRPO epochs; an additional no-image forward pass incurs approximately 1.375× per-step throughput cost relative to standard distillation, excluding a complete end-to-end GPU-hour accounting.

**Version and dates**: The first arXiv submission is 2026-05-30; the read version is arXiv 2606.00564v1 (2026-05-30). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 47000 image-question-answer triplets (training corpus; Vision-SR1-47K reported rounded size); 2 epochs (teacher GRPO; same training corpus); 1 epoch (student distillation; batch size 512); 7 benchmark datasets/subsets (evaluation; MathVerse VD and VO counted separately)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.00564v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license
- [Vision-SR1-47K training dataset cited by the authors](https://huggingface.co/datasets/LMMs-Lab-Turtle/Vision-SR1-47K) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.
- [Author implementation link](https://github.com/hee-suk-yoon/Decomposed_OPD) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.

## TS-OPSD / Policy Reheater

**Internalize the Temperature: On-Policy Self-Distillation as Policy Reheater for Reinforcement Learning**

[Paper](https://aclanthology.org/2026.findings-emnlp.1727/) · [PDF](https://arxiv.org/pdf/2606.00755v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.1727/)

**Task**: Restore exploration in an entropy-collapsed reasoning policy through high-temperature on-policy self-distillation before resuming RL.

**Inputs and outputs**: Math prompts produce reasoning and final numerical answers; reheating modifies model parameters rather than only changing inference sampling temperature.

**Teacher,student and feedback**: Qwen3-4B-Base and Qwen3-8B-Base train with DAPO, then use their own stop-gradient logits at teacher temperature 1.2 for full-vocabulary forward- or reverse-KL OPSD. Rollouts are newly sampled from the student each step before ordinary RL resumes.

**Sources and annotation**: DAPO-Math-17K supplies the shared training corpus, and rule-based answer extraction with exact-match scoring evaluates generated solutions. OlymMATH uses only its English easy and hard subsets, excluding Chinese and Lean variants.

**Training,validation and testing**: Evaluation covers MATH-500, AIME24/25/26 and English OlymMATH. Reheating checkpoints are chosen in a stable post-jump phase, at steps 6 and 15 for 4B and 8B respectively; the protocol does not establish an independent held-out selection split.

**Generalization and leakage controls**: Entropy below 0.08 nats and recovery above 0.12 nats are setting-specific operational choices, not universal collapse thresholds. Train/test deduplication and pretraining contamination are not audited in the selected protocol.

**Metrics and baselines**: Avg@8 and pass@8 are reported per benchmark with a five-benchmark macro-average, comparing DAPO, entropy regularization/advantage, adaptive temperature, rollout reheating and FKL/RKL policy reheating. Evaluation samples at temperature 1.0 and top-p 0.7; entropy and fork-position probes are diagnostics rather than task accuracy.

**Budget**: DAPO uses two epochs, batch size 64, eight responses per prompt and an 8,192-token response cap; OPSD uses learning rate 1e-6, effective batch 1,024 and a 4,096-token completion cap. Hardware and total GPU-hours are not specified in the read appendix, so a short intervention is not a complete compute-cost comparison.

**Version and dates**: The first arXiv submission is 2026-05-30; the read version is arXiv 2606.00755v2 (2026-09-12). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked CC BY 4.0. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 8 responses per prompt (evaluation; avg@8 and pass@8); 1024 effective batch examples (OPSD intervention; maximum completion length 4096); 6 OPSD steps (4B checkpoint; selected recovery checkpoint); 15 OPSD steps (8B checkpoint; selected recovery checkpoint)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.00755v2) · Open-access paper; this entry describes datasets rather than a dataset download service. · CC BY 4.0

## OPD+

**OPD+: Rethinking the Advantage Design for On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.01039v1) · [PDF](https://arxiv.org/pdf/2606.01039v1)

**Task**: Correct divergence-derived policy-gradient advantages for mathematical and agentic tool-use distillation.

**Inputs and outputs**: Students produce reasoning answers or tool-use trajectories from task prompts; OPSD additionally gives the teacher a reference solution that the student cannot see.

**Teacher,student and feedback**: OPD teaches an SFT-initialized Qwen3-8B-Base student with Qwen3-8B; OPSD uses a Qwen3-1.7B self-teacher with privileged ground-truth context. OPD+ changes the analytic token weight while retaining the baseline training setup, and forward-KL/JSD failure controls are retained.

**Sources and annotation**: DeepMath supplies math rollouts and ToolUse supplies the agentic task; the OPSD teacher uses the problem and reference solution as privileged context. Exact math training sample counts and reference-generation provenance are not established in Appendix C.

**Training,validation and testing**: Math evaluation uses AIME24, AIME25 and HMMT25; tool use evaluates a 68-problem test split. Table 2 reports the best checkpoint achieved by each method, without a separate independent checkpoint-selection split being specified in the read experiment section.

**Generalization and leakage controls**: Best-checkpoint reporting must retain its selection condition, and shared architecture/hyperparameters do not establish decontaminated benchmarks. In OPSD, privileged solutions are teacher-only training inputs, so they should not be described as available to the test-time student.

**Metrics and baselines**: Avg@32 estimates mean single-sample score rather than pass@32; corrected reverse KL, forward KL and JSD are compared against bare-cost variants. The uncorrected forward-KL/JSD variants can collapse to zero tool-use accuracy, and the reported corrected gains are conditional on these studied configurations.

**Budget**: Math OPD trains for 100 steps with 64 groups, and tool OPD for 80 steps with 256 rollouts per step. OPSD uses fixed rank-64 LoRA teacher, learning rate 5e-6 and a 1,024-token generation budget; hardware and total sweep cost are not established.

**Version and dates**: The first arXiv submission is 2026-05-31; the read version is arXiv 2606.01039v1 (2026-05-31). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked CC BY 4.0. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 100 on-policy steps (math distillation; batch size 64 groups); 80 steps (tool-use distillation; 256 rollouts per step); 68 problems (tool-use test split; ToolUse task); 32 samples per problem (evaluation; avg@32)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.01039v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · CC BY 4.0

## SafeSteer (localized OPD)

**SafeSteer: Localized On-Policy Distillation for Efficient Safety Alignment**

[Paper](https://aclanthology.org/2026.emnlp-main.555/) · [PDF](https://arxiv.org/pdf/2606.02530v2) · [Formal](https://aclanthology.org/2026.emnlp-main.555/) · [Code](https://github.com/Anjingkun/SafeSteer)

**Task**: Align refusal behavior through localized on-policy safety distillation while evaluating helpfulness and general capabilities.

**Inputs and outputs**: A harmful or benign instruction produces a refusal or helpful response; training distills selected safety-token behavior from a refusal-direction-steered teacher into the ordinary student.

**Teacher,student and feedback**: SafeSteer is tested on Llama-3-8B, Llama-3.2-3B, Qwen2.5-7B and Qwen3-4B instruction models. A refusal direction is estimated from harmful/harmless contrasts, and eight student rollouts per prompt receive localized teacher feedback on a 50-token safety subset.

**Sources and annotation**: The 100 unsafe prompts come from PKU-SafeRLHF, with separate 160 harmful and 160 harmless instructions supplied by prior refusal-direction work. Llama-Guard-4-12B judges most safety outputs, while SORRY-Bench uses its native judge; these are model-based labels, not new human safety annotations.

**Training,validation and testing**: Safety evaluation spans five harmful-query and two red-team suites, including PKU-SafeRLHF as both a training source and evaluation suite. The read setup does not specify the exact train/evaluation partition or a prompt-overlap audit for that shared source.

**Generalization and leakage controls**: Multiple attack suites test transfer, but the 100-example distillation count excludes the additional direction/token-selection sets. General-capability comparisons use differing graders, including flexible-match GSM8K only for Qwen2.5-7B because strict matching was anomalously low.

**Metrics and baselines**: Safety uses attack success rate; general evaluation uses MMLU accuracy, AlpacaEval win rate, GSM8K/MATH500 accuracy and HumanEval pass@1. Baselines include MoCAN, W-DOOR, BFPO, NSPO and DPO-Mix, but NSPO uses 40% of the full source and others the full dataset, so training data budgets are deliberately unequal.

**Budget**: SafeSteer trains one epoch on two H100 GPUs with four prompts per batch and eight rollouts at temperature 1.0. Learning rates are 1e-6 for Llama and 1e-5 for Qwen; safety-token selection additionally uses voting size 200 and response lengths 5 or 7, and total GPU-hours are not stated.

**Version and dates**: The first arXiv submission is 2026-06-01; the read version is arXiv 2606.02530v2 (2026-08-21). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 100 unsafe training instructions (distillation; random subset of PKU-SafeRLHF); 160 harmful instructions (direction estimation; paired with 160 harmless instructions); 160 harmless instructions (direction estimation and token selection; same harmless set reused for token selection); 50 vocabulary tokens (safety subset; localized loss support)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.02530v2) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license

## FiRe-OPD

**Filter, Then Reweight: Rethinking Optimization Granularity in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.02684v2) · [PDF](https://arxiv.org/pdf/2606.02684v2) · [Code](https://github.com/YuYingLi0/FiRe-OPD)

**Task**: Combine trajectory-level filtering with token-level reweighting for mathematical and code-generation distillation.

**Inputs and outputs**: Math problems or programming prompts produce reasoning solutions or code; teacher distributions score the student's generated trajectory tokens.

**Teacher,student and feedback**: Strong-to-weak transfers Qwen3-30B-A3B-Instruct to Qwen3-4B-Non-Thinking; same-size math and math/code teachers define single- and multi-teacher settings. FiRe-OPD combines a 20% trajectory-filtering percentile with soft token weighting, using alpha and beta equal to 1.

**Sources and annotation**: Strong-to-weak and single-teacher runs use DeepMath-103K filtered to difficulty level 6; the dataset name is not the retained filtered count. Multi-teacher runs inherit a prior math/code training mixture whose exact retained composition is not enumerated in the read setup.

**Training,validation and testing**: Math evaluation uses eight suites, including AIME24/25, MATH-500, AMC23, OlympiadBench, MinervaMATH and HMMT February/November 2025. Code evaluation uses HumanEval+, MBPP+ and LiveCodeBench v6 restricted to February–May 2025; separate validation selection and deduplication procedures are not specified there.

**Generalization and leakage controls**: The dated LiveCodeBench subset is a specific evaluation window, not proof of pretraining exclusion for every model. The filtered DeepMath count and multi-teacher mixture remain insufficiently specified to infer exact training exposure.

**Metrics and baselines**: Math reports Avg@8 at temperature 1.0 and code reports pass@1, comparing OPD, ExOPD, TIP, REOPOLD, EOPD and Uni-OPD, with SFT/GRPO as references. The paper states shared data/model/compute budgets; ExOPD uses its official implementation and several other methods are author reproductions, while Table 6 separates hard/soft granularity ablations.

**Budget**: Training uses eight A100 80GB GPUs, batch size 1,024, 165 steps across three epochs, learning rate 1e-6 and a 16,384-token response cap. Aggregate GPU-hours and hyperparameter-sweep costs are not supplied in the read setup.

**Version and dates**: The first arXiv submission is 2026-06-01; the read version is arXiv 2606.02684v2 (2026-06-04). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 3 epochs (training; 165 total steps); 1024 batch examples (training; shared method-comparison setup); 8 responses per problem (math evaluation; Avg@8 on eight benchmarks); 16384 response tokens (maximum length; training rollout)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.02684v2) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license

## COPSD (constitutional)

**Constitutional On-Policy Safe Distillation**

[Paper](https://arxiv.org/abs/2606.03089v3) · [PDF](https://arxiv.org/pdf/2606.03089v3) · [Code](https://github.com/SII-FLEEECERmw/SafeC-OPSD)

**Task**: Internalize constitutional safety constraints into multimodal responses while retaining helpfulness and limiting over-refusal.

**Inputs and outputs**: An image and text query produce a safe, useful response; category-matched constitutional context is supplied to the teacher for safety samples and masked for general tasks.

**Teacher,student and feedback**: Qwen3-VL-4B, Qwen2.5-VL-7B and InternVL-3.5-8B learn token-level discrepancies between the student and constitution-conditioned teacher. Standard COPSD uses distillation alone; Hybrid adds the same outcome reward model used by GRPO with mixing coefficient 0.3.

**Sources and annotation**: Safety data combine BeaverTails-V, SPA-VL and MM-RLHF Safety; general data combine MMPR and MM-RLHF General. Frontier-model safety responses are pairwise judged and rewritten by the policy; over-refusal image/text pairs use Seedream 4.5 image generation and manual quality checks, so their provenance differs from the public source corpora.

**Training,validation and testing**: Training is evaluated on twelve safety/general benchmarks; BeaverTails and SPA-VL use win rates against the base model, with specialized absolute scorers elsewhere. The read setup does not establish disjoint source partitions for overlapping training/evaluation benchmark families or a separate model-selection set.

**Generalization and leakage controls**: The stated 9,000-sample total conflicts with the listed components summing to 8,300, so neither should silently replace the other. Mixed synthetic/manual over-refusal construction and shared benchmark families require explicit provenance and overlap caution; the protocol does not audit backbone pretraining.

**Metrics and baselines**: Safety/helpfulness/effectiveness/compliance and six general-capability benchmarks compare SFT, OPD, GRPO, Safe-RLHF-V and Standard/Hybrid COPSD. Each benchmark is repeated three times, judge scores average Qwen3-VL-235B-A22B and GPT-5.4, and Safe-RLHF-V reports its best coefficient from a small grid rather than an unselected fixed value.

**Budget**: The SFT stage uses eight A100 GPUs for three hours; RL uses sixteen A100 GPUs, split eight policy/eight reward servers, for approximately 26 hours and 186 steps. Appendix 8 specifies three RL epochs, batch size 128, sixteen rollouts and prompt/response caps of 2,048 tokens; reward-server allocation is part of the reported budget.

**Version and dates**: The first arXiv submission is 2026-06-02; the read version is arXiv 2606.03089v3 (2026-08-13). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked CC BY 4.0. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 9000 samples, stated total (training corpus; headline count in §5.1; conflicts with listed composition); 8300 samples, sum of listed components (composition check; 2K+2K+1K safety, 2K+1K general, 300 over-refusal); 5000 sampled trajectories (SFT stage; two epochs); 16 rollouts per prompt (RL stage; three epochs; batch size 128)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.03089v3) · Open-access paper; this entry describes datasets rather than a dataset download service. · CC BY 4.0
- [VQAv2 evaluation dataset cited by the paper](https://huggingface.co/datasets/HuggingFaceM4/VQAv2) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.
- [LLaVA-Bench-Wilder cited by the paper](https://huggingface.co/datasets/luodian/LLaVA-Bench-Wilder) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.

## SDPG

**Self-Distilled Policy Gradient**

[Paper](https://arxiv.org/abs/2606.04036v1) · [PDF](https://arxiv.org/pdf/2606.04036v1) · [Code](https://github.com/lauyikfung/SDPG)

**Task**: Combine verifier policy gradients, privileged on-policy distillation and a reference-policy anchor for mathematical reasoning.

**Inputs and outputs**: A question-only student generates a boxed mathematical answer with reasoning; its self-teacher additionally sees the correct answer and a Gemini-generated reference solution.

**Teacher,student and feedback**: The main model is Qwen3-4B, with Qwen3-1.7B reported separately. A stop-gradient privileged copy supplies exact full-vocabulary reverse-KL targets on student prefixes, gated by positive outcome advantages, while a fixed reference policy anchors the update; Appendix A.3 distinguishes ideal on-policy and one-step off-policy implementation.

**Sources and annotation**: Question/answer fields come from the English DAPO subset and Gemini 2.5 Pro generates reference solutions. The teacher prompt explicitly includes the answer and solution; binary verification supplies outcome rewards, while the student prompt excludes this privileged context.

**Training,validation and testing**: The 13.9k-example English training subset is evaluated on AIME2024, AIME2025 and AMC23. The selected experiment section does not specify a separate validation set, checkpoint-selection rule or normalized overlap audit.

**Generalization and leakage controls**: Teacher-only reference answers do not imply test-time answer access, but Gemini's reference-generation provenance and prior model exposure remain distinct possible dependencies. The practical within-step off-policy approximation must not be represented as exact full on-policy sampling after every minibatch update.

**Metrics and baselines**: Competition-math correctness compares SDPG with verifier-RL and self-distillation controls; the read setup supplies matched baseline clipping and KL settings but does not establish independent end-to-end compute equality. Exact evaluation sampling multiplicity is not specified in the selected protocol.

**Budget**: Training uses eight H100 GPUs, BF16/FSDP, AdamW at 1e-6, 400 steps, batch size 128 and eight responses per prompt. Maximum prompt/response lengths are 2,048/4,096 tokens; reference-solution generation cost and total GPU-hours are not reported in the selected settings.

**Version and dates**: The first arXiv submission is 2026-06-02; the read version is arXiv 2606.04036v1 (2026-06-02). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked CC BY 4.0. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 13900 English training examples, approximately (training; English subset of DAPO-Math-17K); 400 training steps (optimization; 10 initial warmup steps); 128 prompts per global batch (training; 8 responses per prompt)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.04036v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · CC BY 4.0
- [Author code link printed in the primary text](https://github.com/lauyikfung/SDPG) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.

## Continual Experience Internalization

**Rethinking Continual Experience Internalization for Self-Evolving LLM Agents**

[Paper](https://arxiv.org/abs/2606.04703v1) · [PDF](https://arxiv.org/pdf/2606.04703v1) · [Code](https://github.com/RUCBM/ExpInternalization)

**Task**: Compare how web-agent experience is internalized through supervised, on-policy and off-policy context-distillation regimes.

**Inputs and outputs**: A web-reasoning question induces ReAct-style tool calls and a terminal answer using Search, Visit, Python, Scholar and File Parser. Experience is available to the teacher during internalization and is absent at inference unless a condition explicitly uses in-context experience.

**Teacher,student and feedback**: Qwen3-4B-Instruct-2507 and non-thinking Qwen3-8B are students. DeepSeek-V4 normally summarizes trajectories and selects experience, while self-generated conditions use Qwen; on-policy distillation supervises current student trajectories and off-policy distillation uses rejection-filtered experience-aware teacher trajectories.

**Sources and annotation**: The corpus combines WebWalkerQA-silver, DeepDive, WebShaper, WebDancer and SailorFog-QA. Trajectories are converted to instance-specific observations or generalized natural-language principles by a model, so experience is derived model annotation rather than independent human supervision.

**Training,validation and testing**: WebWalkerQA is explicitly treated as in-domain because its silver source enters training; GAIA-Text-103 and BrowseComp-ZH are designated out-of-domain evaluations. The read protocol does not give exact per-source counts, separate validation selection or cross-source deduplication results.

**Generalization and leakage controls**: Domain labels must retain the authors' explicit WebWalkerQA training relationship rather than present all three suites as unseen-domain transfer. Current-policy trajectory generation and refreshed experience distinguish iterative on-policy settings from teacher-generated off-policy controls; web/environment changes and pretraining exposure are not audited.

**Metrics and baselines**: WebWalkerQA and BrowseComp-ZH use pass@1 from one rollout per query; GAIA-Text-103 reports average accuracy over three rollouts. Comparisons vary experience granularity/injection and internalization regime, so on-policy versus off-policy trajectory provenance is an experimental condition rather than interchangeable data.

**Budget**: Training uses eight A800 GPUs, AdamW at 1e-5, batch size 128 and five epochs; self-evolution has three iterations. Inference uses temperature 0.7, at most 100 steps and a 32,768-token context; teacher/API/tool-call costs and total GPU-hours are not quantified in the read protocol.

**Version and dates**: The first arXiv submission is 2026-06-03; the read version is arXiv 2606.04703v1 (2026-06-03). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 15000 web-reasoning QA examples (training corpus; combined from five public sources); 3 internalization iterations (self-evolution; experience pool refreshed per iteration); 100 interaction steps (maximum inference horizon; ReAct agent); 32768 context tokens (context window; all environments)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.04703v1) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license
- [Author implementation link](https://github.com/RUCBM/ExpInternalization) · Primary-paper resource link; live availability, download conditions and any repository snapshot are unverified. · Resource-specific license not established by the selected primary-paper passages.

## MGSD

**Learning Visual Spatial Planning from Symbolic State via Modality-Gap-Aware Self-Distillation**

[Paper](https://arxiv.org/abs/2606.06076v3) · [PDF](https://arxiv.org/pdf/2606.06076v3) · [Code](https://github.com/Oranger-l/MGSD)

**Task**: Learn executable visual spatial plans by distilling verified symbolic-state guidance into an image-conditioned student.

**Inputs and outputs**: Visual FrozenLake, Maze and MiniBehaviour observations are mapped to reasoning and action plans; the frozen text-only teacher instead receives symbolic states and reference plans.

**Teacher,student and feedback**: Qwen3-VL-4B/8B variants first receive perception-oriented LoRA SFT, then symbol-guided on-policy self-distillation. Student rollouts use images, while the teacher scores their prefixes with privileged symbolic context; symbolic-input baselines are oracle-information references rather than equal-input visual competitors.

**Sources and annotation**: Deterministic procedural seeds generate solvable states; BFS validates FrozenLake and two-stage MiniBehaviour plans, while DFS perfect mazes provide unique paths. Symbolic state engines supply coordinates, reachability and legal-action labels, with intra-level layout/key-state hashing for deduplication; SFT and OPSD use the same underlying 18,000-state distribution.

**Training,validation and testing**: Appendix B gives 1,200 strictly isolated validation instances generated with the same dynamics and difficulty criteria; Table 3 separately lists 2% held out for SFT, and Table 4 lists 1.2K for OPSD. These stage-specific descriptions are retained separately rather than collapsed into a single split.

**Generalization and leakage controls**: Although Appendix B calls the held-out evaluation out-of-distribution, identical dynamics and difficulty criteria establish unseen instances rather than, by themselves, a changed distribution. Procedural deduplication and solvability checks do not establish backbone pretraining exclusion or transfer to real-world embodied environments.

**Metrics and baselines**: Table 1 reports executable task-success accuracy by level, then environment means and an environment-level macro-average. Prompt-only private/open visual models and symbolic-input oracle references have different training or information access, so their scores are not all matched-budget, equal-input controls.

**Budget**: Training uses eight H200 GPUs; Table 3 specifies rank-8/alpha-16 LoRA SFT for three epochs at 1e-4 with sequence length 2,048. Table 4 specifies three OPSD epochs, batch size 32, prompt/response limits 5,120/2,048 and validation/checkpointing every 20 steps; total GPU-hours are not reported there.

**Version and dates**: The first arXiv submission is 2026-06-04; the read version is arXiv 2606.06076v3 (2026-08-07). These are preprint-version dates rather than a publisher date.

**Licences and access**: The read paper is marked arXiv.org perpetual non-exclusive license. The read protocol does not establish separate data, author-code or model redistribution licenses; upstream terms apply independently.

**Scale and units**: 18000 unique environment configurations (training distribution; 6000 per environment; 256×256 RGB images); 1200 held-out instances (OPSD validation; 600 FrozenLake + 400 Maze + 200 MiniBehaviour); 2 percent held out (SFT validation; Table 3; distinct stage from 1.2K OPSD validation); 1 rollout per prompt (OPSD; global/rollout batch size 32)

- [Primary paper: dataset and protocol description](https://arxiv.org/abs/2606.06076v3) · Open-access paper; this entry describes datasets rather than a dataset download service. · arXiv.org perpetual non-exclusive license

## OPDLM

**Data-Efficient Autoregressive-to-Diffusion Language Models via On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.06712v1) · [PDF](https://arxiv.org/pdf/2606.06712v1) · [Code](https://github.com/divelab/OPDLM)

**Task**: An autoregressive backbone becomes a block-bidirectional diffusion student. Intermediate states are selected from its actual denoising trajectories; the frozen AR teacher scores masked positions using causal prefixes of the final sequence from that same rollout. Rollout length increases progressively.

**Inputs and outputs**: Prompt and partially masked student denoising state→token distributions and completed answers;the causal AR teacher also sees prefixes derived from the same rollout’s final x0.

**Teacher,student and feedback**: An autoregressive backbone becomes a block-bidirectional diffusion student. Intermediate states are selected from its actual denoising trajectories; the frozen AR teacher scores masked positions using causal prefixes of the final sequence from that same rollout. Rollout length increases progressively.

**Sources and annotation**: Table12 combines DAPO/Nemotron-v2-Math,TACO/KodCode-Light-RL/AceCode and Nemotron-v2 STEM/chat prompts. Table counts total61,816;nearby prose rounds the pool to62K while calling math22K and code20K,so the exact table and rounded prose retain separate scopes.

**Training,validation and testing**: The conversion prompt pool is separate from the8K hard-MATH expert subset. MMLU,IFEval,GPQA,AIME,MATH500 and code benchmarks evaluate transfer;complete source-item deduplication against pretrained components is unestablished.

**Generalization and leakage controls**: Intermediate-state matching does not establish an unbiased full-trajectory gradient. The AR teacher obtains causal context from final x0,unlike the masked student. The actual4/8B setup uses unnormalized teacher-top16 forward-KL terms, with no tail and a full softmax, despite full-vocabulary prose. Dynamic remasking during training differs from inference-threshold control. Tokens per denoising step are distinct from measured end-to-end throughput. The32/8 seeds are evaluation repetitions; pretraining, teacher and rollout costs and dataset differences remain separate. Base pretraining and teacher serving remain separate from conversion-token accounting. The actual top16loss omits tail mass and does not normalize teacher-top16 terms.

**Metrics and baselines**: In v1, 4B/8B conversion uses76M/66M tokens and an estimated2.4/4.2e18FLOPs. The approximately15-fold comparison against FastdLLMv2 uses its1B-token setting; larger ratios compare different datasets/training paradigms. Matched-data8B off-policy→OPDLM gives MMLU65.5→70.9 and IFEval43.3→50.1,but MBPP59.5→48.7 and AIME25 14.3→12.4. Static8B MATH500 is71.2 versus SDAR78.6. Dynamic threshold0.8 exceeds2tokens/step with an accuracy trade-off.

**Budget**: Qwen3-0.6/1.7/4/8B teachers and students share backbones. Training has61,816 prompts:20,222 math, 21,594 code, 10,000 STEM and10,000 chat; 1epoch, tasks/rollout128,effective batch8,cosine learning rate1e-5→1e-6,warmup5,block4,T1 and rollout100→4000. Table13 says10rounds whereas the release ramps over100updates. Main static greedy evaluation emits1token per step; AIME32/GPQA8 are evaluation seeds. The math expert uses8K difficult problems for10epochs, with nonthinking2000/thinking8000 limits. Backbone pretraining is outside conversion-token costs.

**Version and dates**: Read revision arXiv 2606.06712v1; first submission 2026-06-04; revision date 2026-06-04; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 61816 prompts (conversion training; OPDLM); 20222 prompts (math subset,Table12; OPDLM); 21594 prompts (code subset,Table12; OPDLM); 10000 prompts per domain (STEM/chat each; OPDLM)

- [Read paper](https://arxiv.org/abs/2606.06712v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/divelab/OPDLM) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Paper-linked dataset repository](https://huggingface.co/datasets/open-r1/codeforces) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.
- [Paper-linked dataset repository](https://huggingface.co/datasets/math-ai/aime24) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.

## Geometry of OPD

**On the Geometry of On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.07082v3) · [PDF](https://arxiv.org/pdf/2606.07082v3)

**Task**: BF16-visible coordinate updates, singular-subspace rotation, spectral drift and stable rank diagnose early subspace locking in OPD. Projecting subsequent gradients onto an early rank16 subspace tests functional sufficiency.

**Inputs and outputs**: Paired model checkpoints and selected intermediate gradients→coordinate/spectral diagnostics and projected-update models.

**Teacher,student and feedback**: BF16-visible coordinate updates, singular-subspace rotation, spectral drift and stable rank diagnose early subspace locking in OPD. Projecting subsequent gradients onto an early rank16 subspace tests functional sufficiency.

**Sources and annotation**: DolciThink builds the SFT anchor;DAPO-Math17K supports OPD/RLVR. Parameter checkpoints supply update matrices rather than additional labeled QA samples.

**Training,validation and testing**: AIME24 Avg8 evaluates downstream function. OPD/RLVR share the SFT anchor;SFT deltas start from Base. Exact held-out selection and complete checkpoint-training overlap are unspecified.

**Generalization and leakage controls**: BF16-visible sparsity does not imply exactly zero gradients or immediately skippable computation. Low-dimensional endpoint spectra do not establish a rank16 complete parameter update. Initializations, training steps and sampling budgets differ between SFT and OPD/RLVR. The main random-mask baseline is30%, while AppendixC defaults to alpha0.5. Token top-KL uses sampled log gaps, not full KL. Preserved off-policy rank does not establish downstream equivalence. Three-Gate is an explanatory framework, not a universal theorem; an author implementation is not established. Matrix counts and subspace ranks are analysis dimensions,not dataset sizes. Visible BF16 zeros do not establish skippable training arithmetic.

**Metrics and baselines**: The v3 visible unchanged-weight fractions are SFT8.1%, OPD51.6% and RLVR77.2%. Representative rotations are above10°, about1° and below0.5°, with NSS around1e-3/1e-4/1e-5. Rank16 projection largely preserves OPD while degrading SFT in the plots; no exact downstream score is inferred from a figure. Random25% supervision and teacher-generated trajectories preserve the rank trajectory, while weak OPD mixtures change it.

**Budget**: The main model is Qwen3-8B. SFT builds an anchor from Base on DolciThink for5epochs/5375steps, batch256,lr1e-5. OPD8→32B uses DAPO17K,299steps, batch64 and300questions×8 per step; RLVR uses1023steps, batch512 and1024questions×8. OPD/RLVR share the SFT anchor; SFT changes are measured from Base. Adam lr1e-6,weight decay0.1,BF16 training and CPU float64 SVD are used. Principal angles use k512; stable rank aggregates144attention matrices; V16 is extracted after20% of training. AIME24 uses Avg8. Random25/50% token supervision, teacher-generated trajectories and advantage-alpha mixtures are separate controls.

**Version and dates**: Read revision arXiv 2606.07082v3; first submission 2026-06-05; revision date 2026-06-14; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 144 attention matrices (stable-rank aggregation; Geometry of OPD); 16 directions (early-subspace intervention; Geometry of OPD); 8 responses per question (AIME24 evaluation; Geometry of OPD)

- [Read paper](https://arxiv.org/abs/2606.07082v3) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## TRD (trajectory-refined)

**Trajectory-Refined Distillation**

[Paper](https://arxiv.org/abs/2606.08432v2) · [PDF](https://arxiv.org/pdf/2606.08432v2) · [Code](https://github.com/louieworth/trd)

**Task**: The student first produces an original trajectory; the teacher reads the complete trajectory and revises it. Forward KL trains on revised prefixes. Prefix-failure analysis accompanies this student-inspired, teacher-rewritten offline trajectory control.

**Inputs and outputs**: Question plus original student response and privileged teacher reference→a revised response;the learner then matches saved revised prefixes.

**Teacher,student and feedback**: The student first produces an original trajectory; the teacher reads the complete trajectory and revises it. Forward KL trains on revised prefixes. Prefix-failure analysis accompanies this student-inspired, teacher-rewritten offline trajectory control.

**Sources and annotation**: DeepScaleR math problems include solutions;TACO code problems include reference code and tests. Each original student response and teacher revision is prepared before KL training.

**Training,validation and testing**: Approximately40K math and25K code training problems are separate from AIME/HMMT/BeyondAIME,39parser-supported AMOBench problems and HumanEval+/MBPP+/LCBv6 evaluation. Full pretraining exposure is unestablished.

**Generalization and leakage controls**: AppendixC.1 and the selected implementation save original/revised parquet data before multi-batch KL training; current-student rollouts are not regenerated every update. This is an adjacent offline control. Conditioning the teacher on the original trajectory does not make revisions student-distributed; positive student probability alone does not establish distributional proximity. Code averages gradients by tokens, where Equation6 averages length-normalized trajectories; per-trajectory logs are diagnostic. Original correct/incorrect buckets do not establish revision correctness. Saved originals/revisions are static training data. Original success labels are not revision-correctness labels;the task remains an offline comparison.

**Metrics and baselines**: In v2,the separate-teacher4B AIME24 score changes OPD60.0→TRD65.4 and math macro accuracy gains2.08points. Self-distilled8B changes HMMT40.3→44.5 and AMOBench15.7→17.3,solving9of23base-unsolved problems. Self-distilled4B code results81.8/64.8/31.8 do not uniformly exceed OPSD81.1/65.0/31.9. Total8B time is9h20 versus OPSD9h40,but1.7B takes8h10 versus4h40,and separate4B 9h versus5h20. GRPO matches generation-plus-training GPU time, excluding initialization, archiving and final evaluation.

**Budget**: Qwen3-8B teaches1.7/4B; OPSD4/8B uses a frozen backbone and LoRA student, with gold solutions additionally visible to the teacher. About40K DeepScaleR and25K TACO examples pre-generate1original and1revision at T0.6,top-p0.95,top-k20,max16384. Subsequent training uses1epoch, AdamW lr5e-6,weight decay0.005,batch128,LoRA64/128/0.05 and8H100s. Full-vocabulary forward KL, individually normalized top32 reverse KL and forward-KL clipping0.1 are distinguished. Avg16 and Pass16 differ; math/code limits are38912/16384,with39parser-supported AMOBench problems.

**Version and dates**: Read revision arXiv 2606.08432v2; first submission 2026-06-07; revision date 2026-10-12; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 40000 problems (approximate math training; TRD (trajectory-refined)); 25000 problems (approximate code training; TRD (trajectory-refined)); 39 problems (parser-supported AMOBench; TRD (trajectory-refined))

- [Read paper](https://arxiv.org/abs/2606.08432v2) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/louieworth/trd) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Paper-linked dataset repository](https://huggingface.co/datasets/AI-MO/aimo-validation-aime) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.
- [Paper-linked dataset repository](https://huggingface.co/datasets/opencompass/AIME2025) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.
- [Paper-linked dataset repository](https://huggingface.co/datasets/ByteDance-Seed/BeyondAIME) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.

## Imagine-OPD

**Thinking Without Images: Internalizing Visual Manipulation with On-Policy Self-Distillation**

[Paper](https://arxiv.org/abs/2606.08719v1) · [PDF](https://arxiv.org/pdf/2606.08719v1) · [Code](https://github.com/walkeralan123/Imagine-OPD)

**Task**: A frozen same-backbone teacher sees annotated-box crops and answers, supervising online imagined-observation text from a student that sees the original image. Deployment does not actually invoke a crop tool.

**Inputs and outputs**: Original image and question→imagined-observation text and answer;the teacher additionally receives annotated crops and the answer.

**Teacher,student and feedback**: A frozen same-backbone teacher sees annotated-box crops and answers, supervising online imagined-observation text from a student that sees the original image. Deployment does not actually invoke a crop tool.

**Sources and annotation**: V* training examples are retained when at least2of4attempts succeed. Gold boxes define teacher crops,and gold answers condition the frozen reference;TreeBench evidence regions support attention diagnostics.

**Training,validation and testing**: The filtered training pool has19K examples. Evaluation uses V*,HRBench4K/8K and MME-RealWorld-Lite;TreeBench is a separate grounding diagnostic. Source-image/pretraining duplication is not independently established.

**Generalization and leakage controls**: The original image is still visible; without images means no intermediate crop generation/tool call, not text-only inference. Gold boxes, answers and easy-case filtering add process supervision. The live/frozen contrast supports stability within this setting. Throughput requires matched models, outputs and visual-encoding budgets. Multiple training seeds/confidence intervals are incomplete; attention changes are not causal grounding proof and imagined content lacks itemwise truth auditing. Filtered easy examples and privileged boxes/answers affect transfer. Attention coverage is observational,not a causal grounding intervention.

**Metrics and baselines**: The v1 four-benchmark averages change4B 70.4→76.7 and8B 72.6→77.1. V* changes4B 80.1→88.0; 8B 87.4 remains below4B 88.0 and TreeVGR91.1. Removing crops and retaining answers changes V*88.0→82.2; the live self-teacher collapses to0 across benchmarks. TreeBench coverage changes4B 23.6→27.4 and8B 26.0→29.6. Reported deployment samples/second is1.5–2.7times that of tool methods.

**Budget**: Qwen3-VL4/8B uses19K V* training cases filtered for at least2correct answers out of4; gold boxes, crops and answers are privileged teacher inputs. Training uses1epoch, batch32×1,lr1e-6, 4A800s, T1 and output256. Prose describes tokenwise reverse KL; the release uses sampled logq−logp advantages with PPO and a frozen teacher. V*, HRBench4K/8K and MMERealWorldLite measure accuracy; TreeBench evidence-box attention is a separate diagnostic.

**Version and dates**: Read revision arXiv 2606.08719v1; first submission 2026-06-07; revision date 2026-06-07; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 19000 examples (filtered V* training; Imagine-OPD); 4 attempts per example (training selection; Imagine-OPD); 256 tokens (maximum training response; Imagine-OPD)

- [Read paper](https://arxiv.org/abs/2606.08719v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/walkeralan123/Imagine-OPD) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## Cross-Tokenizer OPD (DPCA)

**Breaking the Tokenizer Barrier: On-Policy Distillation across Model Families**

[Paper](https://arxiv.org/abs/2606.09456v1) · [PDF](https://arxiv.org/pdf/2606.09456v1) · [Code](https://github.com/ivanniu/On-Policy-Distill)

**Task**: Two pointers find minimal synchronized cross-tokenizer blocks in the same student text. Teacher block log likelihood is distributed among student tokens proportionally to their original log probabilities, before sampled-advantage PPO updates.

**Inputs and outputs**: Question and a student-generated string→token-aligned likelihood targets across different tokenizers and an updated answering policy.

**Teacher,student and feedback**: Two pointers find minimal synchronized cross-tokenizer blocks in the same student text. Teacher block log likelihood is distributed among student tokens proportionally to their original log probabilities, before sampled-advantage PPO updates.

**Sources and annotation**: OpenThoughts supplies initial SFT and a later prompt subset;DeepMath supplies another OPD prompt pool. Cross-tokenizer alignment operates on the same decoded student text,not matched vocabulary IDs.

**Training,validation and testing**: Initial SFT uses400K examples;OPD uses20K prompts each from OpenThoughts and DeepMath. AIME24/25/26,MATH500,GPQA-D and LCB provide evaluation;source-level overlap and LCB version details are incomplete.

**Generalization and leakage controls**: The proof assumes strictly monotone decoded prefixes, which Unicode byte fallback and special tokens may violate. NFC normalization, skipping blocks longer than6 and tail fallback change coverage; complete effective coverage is unreported. Observed-token block targets are not a normalized vocabulary distribution, and equal text blocks need not have equal model probabilities. Sampling counts, seeds, selection points and LCB version are incomplete. Initial400K SFT and separate teacher-serving computation remain part of the budget. NFC,skipped blocks longer than6 and tail fallback change alignment coverage. Estimated FLOPs versus extrapolated SFT are distinct from measured wall time.

**Metrics and baselines**: The v1 Llama six-task average changes SFT35.1→OPD40.7; AIME24 changes38.5→44.4 and AIME25 31.7→43.3. The R1 student changes48.8→52.0 and AIME25 34.2→42.5. Llama GPQA1.5→7.6 is the original low-valued result. The additional482K SFT samples/1.17e21FLOPs needed to reach44.4 are extrapolated from200K/400K points; OPD20K/4.8e19 is estimated. Approximately4% of FLOPs does not establish measured96% wall-time savings.

**Budget**: Qwen3-8B teaches Llama3.1-8B-SFT, and DeepSeek-R1 teaches R1-Distill-Qwen7B. OpenThoughts400K SFT uses batch128,lr1e-4,max16384; OPD uses20K prompts each from OpenThoughts and DeepMath, lr1e-6,batch128,prompt1024+response16384,T1,top-p1. logqi=(LT/LS)logpi and advantages logqi−logpi do not form direct full-vocabulary KL across vocabularies. AIME24/25/26 and MATH500 use exact match, GPQA uses choice accuracy, and LCB uses the paper-defined test-case correctness, which should not be relabelled pass@1.

**Version and dates**: Read revision arXiv 2606.09456v1; first submission 2026-06-08; revision date 2026-06-08; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 400000 examples (initial SFT; Cross-Tokenizer OPD (DPCA)); 20000 prompts per source (OPD,OpenThoughts and DeepMath; Cross-Tokenizer OPD (DPCA))

- [Read paper](https://arxiv.org/abs/2606.09456v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/ivanniu/On-Policy-Distill) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## KAT

**Escaping the KL Agreement Trap in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.09471v1) · [PDF](https://arxiv.org/pdf/2606.09471v1) · [Formal](https://aclanthology.org/2026.emnlp-main.1817/)

**Task**: Recent-rollout quantiles of minimum-window KL calibrate an adaptive threshold. Incremental teacher scoring detects persistent low-KL spans, stops generation and masks weak suffix supervision.

**Inputs and outputs**: A mathematical prompt and incremental student/teacher token probabilities→a terminated rollout and masked dense supervision.

**Teacher,student and feedback**: Recent-rollout quantiles of minimum-window KL calibrate an adaptive threshold. Incremental teacher scoring detects persistent low-KL spans, stops generation and masks weak suffix supervision.

**Sources and annotation**: DAPO-Math17K supplies training questions. A FIFO pool of recent rollout windows calibrates the KL termination threshold;it is an adaptive training statistic,not a held-out dataset.

**Training,validation and testing**: AMC,MATH500,Minerva and AIME24 evaluate reasoning. The appendix specifies AIME24 k32 and the other tasks k8. The inspected setup does not establish a separate threshold-selection validation population.

**Generalization and leakage controls**: Low KL can mean successful alignment. Update-direction SVD and word clouds are proxies. Main Section5.1 says0.7/1.6B while AppendixC/main tables use1.7/4B. Section4.2 calls smaller eta conservative, but quantile1−eta is then higher and triggers more readily, consistent with shorter Figure8 outputs. Prose backtracks to a window start while algorithm tau=t does not. Renormalization-plus-tail details lack implementation confirmation. Serial teacher/KV cost and inference latency remain despite O(1) bookkeeping; complete measured wall time is absent. Low KL can also signal successful alignment. Main model-size wording and appendix/table sizes differ;retain the appendix/table conditions and unresolved tail implementation.

**Metrics and baselines**: Explicit v1 OPD→KAT rows give1.7B macroAvg18.98→20.14,Pass46.72→50.46 and training rollout1013→456; 4B gives Avg41.56→42.01,Pass62.76→62.78 and1947→736. 4B AIME24 Pass falls43.33→36.67 and MATH Avg78.80→78.23. The abstract aggregation2.66%/3.43%/59.73% is not fully reconstructed and does not replace these table values.

**Budget**: AppendixC/main tables use Qwen3-8B teacher→1.7B-Base/4B-Base on DAPO17K. Approximate reverse KL uses teacher-top64 plus tail; T1,top-p0.95, 1response, window64,exemptions16/32,warmup50,FIFO4096 with at least512items, and eta0.3 gives quantile0.7 with4consecutive windows. AdamW uses lr1e-6,weight decay0,cosine/3%warmup, 3/2epochs, effective batch128/256 and2/4A800s. Evaluation max4096 uses AIME24 k32 and AMC/MATH500/Minerva k8. Three reported seeds lack confidence intervals; lr and4A800 are recovered from PDF page12.

**Version and dates**: Read revision arXiv 2606.09471v1; first submission 2026-06-08; revision date 2026-06-08; formal publication month 2026-10.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 17000 prompts (nominal DAPO training pool; KAT); 4096 window statistics (FIFO capacity; KAT); 512 window statistics (minimum calibration population; KAT)

- [Read paper](https://arxiv.org/abs/2606.09471v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Formal record](https://aclanthology.org/2026.emnlp-main.1817/) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Paper-linked dataset repository](https://huggingface.co/datasets/BytedTsinghua-SIA/DAPO-Math-17k) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.
- [Paper-linked dataset repository](https://huggingface.co/datasets/AI-MO/aimo-validation-amc) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.
- [Paper-linked dataset repository](https://huggingface.co/datasets/HuggingFaceH4/MATH-500) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.

## AR-OPD

**Beyond Absolute Imitation: Anchored Residual Guidance for Privileged On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.10385v1) · [PDF](https://arxiv.org/pdf/2606.10385v1) · [Code](https://github.com/vanhowe/AR-OPD) · [Project](https://vanhowe.github.io/AR-OPD/)

**Task**: A privileged half-solution anchors a local teacher. The full-minus-partial log-probability residual is bounded, scaled by lambda and normalized to form forward-KL targets on online student prefixes.

**Inputs and outputs**: Question-only student prefixes and full/partial teacher solutions→a clipped residual target and generated answers.

**Teacher,student and feedback**: A privileged half-solution anchors a local teacher. The full-minus-partial log-probability residual is bounded, scaled by lambda and normalized to form forward-KL targets on online student prefixes.

**Sources and annotation**: NuminaMath-style CoT,Magicoder-Evol-Instruct,SciKnowEval ChemistryL3 and MedMCQA provide tasks and references. Partial references use first50% at word boundaries,remove answers,and remove code blocks in code tasks.

**Training,validation and testing**: Training uses10K math,4K code,2K chemistry and2K medical items. Final-checkpoint evaluation uses math/code/medical/science benchmarks without privileged references. Complete itemwise leakage and main-table lambda/run attribution are unestablished.

**Generalization and leakage controls**: Half-solutions can leak answers and need not be locally reachable. Log-geometric interpolation defines a target without universal correctness guarantees. Two teacher forwards cost more than one; matched rollouts are not matched FLOPs. Shortcut counts are heuristic, and long-output strata are not randomized same-question controls. Science is absent from the main released launcher defaults; full table provenance/lambda attribution remains incomplete. Headline+2.3 differs from the approximately2.4 rounded-table gap. Lambda1 recovers the full target only when residual clipping is inactive. Removing final answers does not guarantee absence of shortcut leakage. Two teacher views change cost despite matched rollout counts.

**Metrics and baselines**: The v1 seven-task macro scores are Base58.2/SFT62.4/Partial65.2/Full67.9/AR70.3; MATH500 changes71.0→74.6 and AMC55.0→57.5. Across21checkpoints shortcut means change12.95→7.52,while final23→18 is−21.7%; these reductions have different denominators. The768–1024-token group gains7.2points as a length-stratified diagnostic. Table2 lambda0.6 gives MATH71.6/AMC57.5,whereas lambda0.8 gives74.6/55; the main-table combined74.6/57.5 run attribution remains unresolved.

**Budget**: Qwen2.5-7B-Instruct uses10K math, 4K code, 2K SciKnowEval ChemistryL3 and2K MedMCQA examples. Partial solutions retain the first50% at complete-word boundaries, remove final answers and remove code blocks for code tasks. Default lambda0.6 is swept over0.4/0.6/0.8/1/1.2; residual clip5 and reference mixup0.01 are used. Training is1epoch, lr2e-5,cosine, 10%warmup, batch64,microbatch1,context2048,response1024, 2training GPUs plus vLLM teacher; full OPD uses EMA. Final checkpoints evaluate7accuracy/code-pass@1 tasks without privileged deployment inputs.

**Version and dates**: Read revision arXiv 2606.10385v1; first submission 2026-06-09; revision date 2026-06-09; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 10000 items (math training; AR-OPD); 4000 items (code training; AR-OPD); 2000 items per domain (chemistry and medicine each; AR-OPD)

- [Read paper](https://arxiv.org/abs/2606.10385v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/vanhowe/AR-OPD) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Project](https://vanhowe.github.io/AR-OPD/) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Paper-linked dataset repository](https://huggingface.co/datasets/AI-MO/NuminaMath-CoT) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.

## HINT (compressed hindsight)

**Multi-Turn Agent Self-Distillation with Compressed Hindsight**

[Paper](https://arxiv.org/abs/2606.11559v2) · [PDF](https://arxiv.org/pdf/2606.11559v2)

**Task**: A reflector reads completed trajectories and outcomes, compressing them into turnwise diagnoses. The teacher sees that turn’s history, observation, outcome and short diagnosis without raw future actions, then JSD supervises the original student action tokens.

**Inputs and outputs**: User/tool history and a student action→outcome-aware compressed hints,teacher token targets and improved interactive actions.

**Teacher,student and feedback**: A reflector reads completed trajectories and outcomes, compressing them into turnwise diagnoses. The teacher sees that turn’s history, observation, outcome and short diagnosis without raw future actions, then JSD supervises the original student action tokens.

**Sources and annotation**: TauBench database post-conditions and WebShop product matching verify outcomes. A reflector compresses full completed episodes into turnwise hints;only parsed,nonempty hints supervise original action tokens.

**Training,validation and testing**: Retail500train/115test;WebShop6219train/691test;Airline50test is OOD-only. GRPO learning rate is tuned on Retail validation;mean@4 concerns evaluation samples,not4training seeds.

**Generalization and leakage controls**: Every scored teacher turn requires a forward and reflection adds calls. Compression does not strictly exclude future leakage; approximately one-third wrong/vague diagnoses is a practical limitation. Only successfully parsed nonempty turns train, so coverage matters. Bounded JSD does not give an absolute shared-parameter gradient bound or guarantee one-turn-only error effects. Simulated users, tool schemas, budgets and single-annotator auditing constrain transfer. HINT v2 and the earlier HERO title share one ID. Hindsight contains privileged outcomes and may leak future information despite compression. Hint correctness audit has75items rated by one author;parse/acceptance coverage remains relevant.

**Metrics and baselines**: In v2, 4B GRPO→HINT gives Retail33.2±1.1→34.9±0.5,Airline17.8±1.4→19.6±0.8 and WebShop65.0±0.8→68.8±1.0. Retail turns fall13.4→9.6. 30B Retail changes47.9→50.1 and WebShop76.3→79.9. 4B training changes557.3→282.6seconds/step and9.60→4.87GPU-hours; one-eighth the rollouts is not one-eighth the cost. A single-author75-item audit labels58.6%correct, 9.3%partial, 17.3%wrong and14.7%vague; parse failures are4.8%/3.2%.

**Budget**: Qwen3-4B-Instruct2507/30B-A3B 2507 uses a self-reflector and teacher EMA0.001. TauRetail has500train/115test, Airline50OOD and WebShop6219/691. Training uses1epoch, batch16,G1,prompt8192,response512per turn, JSD0.5,student-top100,IS clip0.4/10 and lr2e-7. GRPO uses G8/lr2e-6 selected from4rates by validation. 4B uses2A100s and30B 8H200s. Success averages4evaluations; HINT/GRPO have3seeds, other methods1. Prior PDF page5 confirms dagger marks single-seed cells only.

**Version and dates**: Read revision arXiv 2606.11559v2; first submission 2026-06-10; revision date 2026-11-09; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 500 tasks (Retail training; HINT (compressed hindsight)); 115 tasks (Retail test; HINT (compressed hindsight)); 6219 tasks (WebShop training; HINT (compressed hindsight)); 691 tasks (WebShop test; HINT (compressed hindsight)); 50 tasks (Airline OOD test; HINT (compressed hindsight))

- [Read paper](https://arxiv.org/abs/2606.11559v2) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## NCA / When Context Returns

**When Context Returns: Toward Robust Internalization in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.11627v2) · [PDF](https://arxiv.org/pdf/2606.11627v2)

**Task**: In addition to context-free OPD, a context-conditioned student branch matches the stop-gradient context-free student distribution. Context-free behavior anchors the model when internalized context is restored.

**Inputs and outputs**: A question with/without privileged context→two student response distributions;the contextual branch anchors to a stopped-gradient context-free branch.

**Teacher,student and feedback**: In addition to context-free OPD, a context-conditioned student branch matches the stop-gradient context-free student distribution. Context-free behavior anchors the model when internalized context is restored.

**Sources and annotation**: MedMCQA and combined TweetEval/HateCheck/ETHOS supply system-QA tasks;TextArena provides Sokoban/FrozenLake;DAPO supplies math. Model-specific prompts use MetaSPO or inherited optimized prompts.

**Training,validation and testing**: Tests have500medical,498safety and1000math items;game configurations follow OPCD. Results average the last3checkpoints,not independent training runs. Exact source-item overlap with prompt optimization/pretraining is unspecified.

**Generalization and leakage controls**: Pinsker bounds concern complete-output-distribution KL; local-prefix/top256-renormalized losses leave the tail uncontrolled. A token sum is not automatically a full-sequence expectation. Stop-gradient blocks the current context-free branch derivative, but shared-parameter updates still alter its predictions. The extra contextual branch requires differentiable backward computation; system-prompt optimization and experience-template costs are additional. Multiple training seeds and author implementation are not established; conclusions concern fixed available contexts. Harm is conditional on no-context correctness. Local top256renormalized KL leaves the tail outside its control;extra contextual backward passes and prompt-optimization costs remain.

**Metrics and baselines**: In v2,Harm decreases in12/14configurations. Llama3.2 MedMCQA context accuracy changes65.3→75.3 and Harm15.7→1.6,while no-context accuracy slightly falls74.8→74.7. Cross-model Sokoban Harm changes35.7→2.4,but FrozenLake worsens5.6→13.3 with context win rate86.5→70.1; Qwen8B math Harm worsens7.1→7.5. Harm=P(context wrong|no-context correct), not the overall error rate; the older11/12summary is obsolete.

**Budget**: Fourteen configurations cover4models×2system-QA tasks, Qwen4B self/cross4→1.7B on2games, and Qwen1.7/8B math. Data include MedMCQA500,Safety498,Sokoban6×6 with1box, FrozenLake3×3 with2holes and at most5steps, and DAPO1K test. Full fine-tuning uses8H100s, lr5e-6,batch128(QA/math)/64(games),100steps or90for math, beta0.5 or cross-model-game0.1,and renormalized top256 reverse+forward KL. QA is greedy; games use128single responses at T0.7; math20responses/question at T0.6. The last3checkpoints are averaged.

**Version and dates**: Read revision arXiv 2606.11627v2; first submission 2026-06-10; revision date 2026-08-04; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 500 questions (medical test; NCA / When Context Returns); 498 questions (safety test; NCA / When Context Returns); 1000 questions (math test; NCA / When Context Returns); 14 configurations (reported model-task evaluation; NCA / When Context Returns)

- [Read paper](https://arxiv.org/abs/2606.11627v2) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## RLCSD

**RLCSD: Reinforcement Learning with Contrastive On-Policy Self-Distillation**

[Paper](https://arxiv.org/abs/2606.11709v2) · [PDF](https://arxiv.org/pdf/2606.11709v2) · [Code](https://github.com/THU-BPM/RLCSD)

**Task**: Correct-reference and multiple wrong-reference teachers share a template. Their token-probability contrast reduces shared style shifts; the residual modulates verifier-based GRPO advantages, then sign clipping precedes averaging modulated and unmodulated branches.

**Inputs and outputs**: Question,student rollouts and positive/negative references→contrastive teacher signals modulating verifier-based policy gradients.

**Teacher,student and feedback**: Correct-reference and multiple wrong-reference teachers share a template. Their token-probability contrast reduces shared style shifts; the residual modulates verifier-based GRPO advantages, then sign clipping precedes averaging modulated and unmodulated branches.

**Sources and annotation**: DeepMath-103K is filtered by model-dependent difficulty;Knights&Knaves provides controlled role counts. Gold CoT forms positive hints and incorrect same-question rollouts form negative pools.

**Training,validation and testing**: Train logic uses4–8roles;ID test has500questions and9/10/11-role OOD tests have100each. Math tests are AMC23/AIME24/25. Exact difficulty-filtered training counts and repeated-question leakage are unspecified.

**Generalization and leakage controls**: Task/style vocabularies are regex proxies; threefold mean absolute-gap differences do not establish all signal quality or causality. Shared templates do not guarantee exact style cancellation. Keeping only mixed groups and valid nonself hints discards uniform groups that could still carry dense supervision. Dynamic K below4 and excluding unboxed samples change coverage. The paper averages2branches per rollout; code averages masked tokens across each microbatch, changing length weights. Frozen-teacher versus EMA baselines add a separate difference. Total steps and training-seed variability are incompletely reported. Mixed-group and valid-hint filters change coverage. Averaging negative probabilities before logging differs from averaging logs;microbatch/trajectory reductions assign different length weights.

**Metrics and baselines**: In v2,GRPO→RLCSD math macro scores change1.7B 55.1→56.5, 4B 77.0→78.4, 8B 78.6→79.1 and Olmo79.0→79.1; logic changes53.1→60.5/63.1→68.2/66.0→69.3/61.2→66.1. Olmo AIME25 falls68.9→68.6; 8B 10-role performance66.0 is below RLSD67.0. Teacher scoring takes14.21seconds/step versus approximately9for one-way scoring, while rollout473.89seconds dominates; this overhead is setting-specific.

**Budget**: Qwen3-1.7/4/8B and Olmo3-7B-Think use DeepMath difficulty5–7/6–8/7–10 and Knights&Knaves4–8roles for training,500ID plus100each for9–11-role OOD tests. Full tuning uses8H20s, AdamW lr1e-6,weight decay0.01,warmup50,G8,batch/GPU8,minibatch16,train16384,T1/top-p0.95/top-k20. Math averages12responses at T0.6/max38912; logic uses pass@1. The teacher is frozen; positive hints are gold CoT, negative hints are incorrect same-question rollouts. At most4negative probabilities are averaged before logging; tau1.3/lambda0.5/delta0.02/eta0.5.

**Version and dates**: Read revision arXiv 2606.11709v2; first submission 2026-06-10; revision date 2026-09-14; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 500 questions (in-domain logic test; RLCSD); 100 questions per role count (9,10,11role OOD tests; RLCSD); 4 negative hints (maximum sampled pool per question; RLCSD)

- [Read paper](https://arxiv.org/abs/2606.11709v2) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/THU-BPM/RLCSD) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Paper-linked dataset repository](https://huggingface.co/datasets/math-ai/amc23) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.

## RGSD

**Rubric-Guided Self-Distillation: Post-Training Without Rubric Verifiers**

[Paper](https://arxiv.org/abs/2606.12507v1) · [PDF](https://arxiv.org/pdf/2606.12507v1)

**Task**: A frozen base teacher reads original scoring rubrics and supplies clipped-JSD targets on rubric-free student responses. Training omits a per-rollout scoring judge; thinking models receive supervision only on final answers.

**Inputs and outputs**: Rubric-free prompt and student response→rubric-conditioned teacher JSD targets and a final answer;thinking tokens are masked for thinking models.

**Teacher,student and feedback**: A frozen base teacher reads original scoring rubrics and supplies clipped-JSD targets on rubric-free student responses. Training omits a per-rollout scoring judge; thinking models receive supervision only on final answers.

**Sources and annotation**: RubricHub prompts have weighted criterion rubrics. The frozen teacher reads the rubric;the student does not. GRPO uses a training judge,whereas RGSD retains teacher forwards without per-rollout judge grading.

**Training,validation and testing**: Medical12,519/science19,806train prompts;each domain uses300held-out RubricHub validation prompts,plus300HealthBench/300ResearchQA OOD. Evaluation every50steps selects the best ID checkpoint for OOD;complete benchmark/pretraining contamination is unspecified.

**Generalization and leakage controls**: Table1 conditioning gaps use4K training items/gpt5.4mini; main results use300held-out items/gpt5.4,so cross-table gains are not exact recovery fractions. Most results have1seed; Qwen7B medical RGSD has3seeds with peak standard deviation about0.4. Frequent best-ID selection introduces selection effects. LLM factuality auditing has no web/clinician verification; GRPO false-claim30.5→45.1% and RGSD30.5→35.1% are auxiliary measures, not clinical-risk estimates. Rubrics already exist; no training judge does not mean no supervision or cost. AppendixA explicitly specifies one8×H10080GB node,clarifying the earlier generic hardware description. Factuality scores from an LLM without clinician/web verification remain auxiliary.

**Metrics and baselines**: In v1,averaged across2medical tests×4models, RGSD gains6.1points versus GRPO5.9; science gains4.9 versus4.5. Qwen7B medical ID changes25.1→37.0 and HealthBench23.5→30.1. Qwen4B-Thinking HealthBench stays34.2 for RGSD versus GRPO37.6. A stronger gptoss120B judge gives science39.2 versus RGSD35.9. Theoretical GRPO training-judge calls are about1M/1.6M for medical/science; RGSD uses0such calls but retains teacher forwards. Late GRPO outputs1.6–2.3times longer concern Qwen2.5,not all thinking models.

**Budget**: Qwen2.5-3/7B-Instruct and Qwen3-4/8B-Thinking use RubricHub medical12,519/science19,806 training items,300validation items each, and300each HealthBench/ResearchQA OOD items. Training uses5epochs, batch128,lr4.2e-6,constant schedule plus10%warmup,490/775steps, ZeRO3 and H100 nodes with GPU count incompletely specified. Context8192,response2048/4096,teacher-top128,JSD0.5,term clipping0.05 and thought-span masking apply. RGSD uses G1/no judge; GRPO G16 and gpt4omini. Evaluation uses gpt5.4/T1 every50steps; the best ID checkpoint evaluates OOD.

**Version and dates**: Read revision arXiv 2606.12507v1; first submission 2026-06-10; revision date 2026-06-10; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 12519 prompts (medical training; RGSD); 19806 prompts (science training; RGSD); 300 prompts per benchmark (ID/OOD evaluation subsets; RGSD)

- [Read paper](https://arxiv.org/abs/2606.12507v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## Dense Supervision, Sparse Updates

**Dense Supervision, Sparse Updates: On the Sparsity and Geometry of On-Policy Distillation**

[Paper](https://arxiv.org/abs/2606.13657v4) · [PDF](https://arxiv.org/pdf/2606.13657v4)

**Task**: Checkpoint differences from13distillation/SFT/RLVR pairs characterize visible coordinate sparsity and spectral geometry. Post-hoc-mask retraining and norm-preserving singular-subspace reconstruction test retained function.

**Inputs and outputs**: Base/trained checkpoint matrices→visible sparsity/spectral statistics,post-hoc masks and norm-preserving reconstructed models.

**Teacher,student and feedback**: Checkpoint differences from13distillation/SFT/RLVR pairs characterize visible coordinate sparsity and spectral geometry. Post-hoc-mask retraining and norm-preserving singular-subspace reconstruction test retained function.

**Sources and annotation**: Public checkpoint pairs plus controlled R1-Qwen and Geo3K training runs provide update deltas. Offline SFT fixes one teacher response per prompt;OPD samples students and obtains dense teacher signals.

**Training,validation and testing**: Thirteen checkpoint pairs span different initializations/data/budgets. Controlled R1 uses DAPO-Math17K and VLM uses Geo3K;AIME24/25Avg16 evaluates downstream effects. Pretraining overlap and full checkpoint provenance remain component-specific.

**Generalization and leakage controls**: The mask is obtained after full training, so discovery cost remains; it does not predict sparsity before training or save83%computation. Top1%refers to singular directions, not parameters. BF16-visible zeros are not zero gradients; all OPD matrices remain numerically full-rank at relative1e-5threshold. Heterogeneous checkpoints/budgets prevent unique-loss attribution. Controlled interventions cover2settings/default training seeds and1random-mask seed42. This paper differs from Geometry of OPD and its data must remain separate. Top1%is a singular-direction fraction,not a parameter fraction. Full-training mask discovery and per-matrix rescaling precede the reported recovery;neither is free training-time pruning.

**Metrics and baselines**: In v4,R1 OPD relative update norm is0.0488% with visible sparsity83.04%, versus SFT0.8280%/26.63%. Top16energy is28.69%/15.34% and stable rank9.15/46.48. Retraining with a learned OPD mask gives plotted two-AIME peak averages35.10 versus full35.52/random32.92; VLM gives54.24/55.72/52.30. Retaining top1%singular directions and restoring each matrix’s update norm gives AIME24 base29.17/full39.38/reconstructed41.46,and AIME25 24.38/27.08/27.50. The120.41/115.38%figures are recovery of gain relative to Base.

**Budget**: The main R1-Distill-Qwen1.5B student uses DeepScaleR/JustRL teachers, DAPO17K, k1 sampled-PG OPD without task rewards, 1epoch, batch128,minibatch32,G4,lr1e-6,train7168/eval15360,and4actor+2teacher A800s. The VLM setup uses Qwen2.5-VL3B→NoisyRollout7B, Geo3K, top32forward KL, G1, 10epochs and2048. SFT fixes1teacher response/question,8192, 3epochs and lr1e-5,so budgets differ. Endpoints are BF16 before FP32 subtraction, threshold1e-5; spectral statistics are unweighted medians of eligible2D matrices. AIME uses T0.7/top-p0.95/Avg16.

**Version and dates**: Read revision arXiv 2606.13657v4; first submission 2026-06-11; revision date 2026-11-05; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 13 checkpoint pairs (observational analysis; Dense Supervision, Sparse Updates); 16 responses per question (AIME evaluation; Dense Supervision, Sparse Updates); 1 random-mask seed (reported random-mask42control; Dense Supervision, Sparse Updates)

- [Read paper](https://arxiv.org/abs/2606.13657v4) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## OPCoD / Be My Tutor

**Be My Tutor: On-Policy Co-Distillation for Mutual LLM Improvement via Peer Feedback**

[Paper](https://arxiv.org/abs/2606.14368v1) · [PDF](https://arxiv.org/pdf/2606.14368v1)

**Task**: Two domain-SFT students alternate as frozen peer tutors. A self-teacher conditions on its own earliest successful response and peer comments for JSD. Relative domain epistemic gaps gate comments, and question-word anchors filter them.

**Inputs and outputs**: Question,current response,self-anchor and peer comments→a conditioned self-teacher target and updated student policy.

**Teacher,student and feedback**: Two domain-SFT students alternate as frozen peer tutors. A self-teacher conditions on its own earliest successful response and peer comments for JSD. Relative domain epistemic gaps gate comments, and question-word anchors filter them.

**Sources and annotation**: SciKnowEvalL3 chemistry/materials/physics questions include gold answers. GPT5mini creates initial gold-aware CoT;peer comments are sanitized and checked against question-word anchors.

**Training,validation and testing**: The9:1train/test split has a further disjoint,domain-balanced60-item validation pool sampled from train,16responses each. Validation controls cognizance gating;final checkpoints evaluate with Avg16. Full pretrained-model exposure is unspecified.

**Generalization and leakage controls**: Targets come from the student’s own conditioned model, not direct peer-logit matching. Gold validation and initial gpt5mini CoT add supervision. Domain-validation gating is not itemwise factual verification, and lexical anchors do not guarantee correct or answer-free comments. Matched steps/joint data do not match feedback, validation and SFT costs; GRPO response limits differ. Multiple training seeds and an author implementation are not established. Lexical anchors do not prove feedback truth or no answer leakage. The inherited SDPO Apache2.0 statement does not establish a licence for unreleased OPCoD-specific source/data.

**Metrics and baselines**: In v1,materials–physics students1/2 change56.6/53.8→62.9/60.2; chemistry–materials56.2/51.4→70.6/62.0; physics–chemistry44.5/52.5→56.5/64.5. Corresponding GRPO results are60.8/60.0, 63.8/61.2 and54.0/58.6. Physics–chemistry time changes SDPO6.25→OPCoD6.66minutes/step, about6.6%overhead; other domains are not inferred from this timing.

**Budget**: Chemistry–materials/materials–physics/physics–chemistry pairs use2Qwen3-8B nonthinking students. SciKnowEvalL3 has9:1train/test, with a further balanced60-item validation set from training, 16responses each. Initial SFT uses gold-aware gpt5mini CoT, LoRA8, 3epochs, batch16,lr2e-4. Each student trains100steps over2/5rounds, batch32,G8,max4096,JSD0.5,top100+tail, EMA0.05,lr1e-5 and2H200s. Peer feedback is at most1024tokens, gate tau0.2 and reprompt limit10240. Final checkpoints use Avg16,T0.6/top-p0.95; GRPO maxresponse8192 is separate.

**Version and dates**: Read revision arXiv 2606.14368v1; first submission 2026-06-12; revision date 2026-06-12; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 60 questions (balanced validation pool; OPCoD / Be My Tutor); 16 responses per question (validation/evaluation aggregation; OPCoD / Be My Tutor); 3 domain pairs (reported mutual-learning settings; OPCoD / Be My Tutor)

- [Read paper](https://arxiv.org/abs/2606.14368v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## PowerOPD

**PowerOPD: Stabilizing On-Policy Distillation with Bounded Power Transformation**

[Paper](https://arxiv.org/abs/2606.17199v1) · [PDF](https://arxiv.org/pdf/2606.17199v1) · [Formal](https://aclanthology.org/2026.emnlp-main.2129/) · [Code](https://github.com/EIT-NLP/PowerOPD)

**Task**: The detached sampled-token log-probability gap is replaced by pTeacher^alpha−pStudent^alpha. Positive alpha keeps this reward in[-1, 1]and preserves its sign before sampled policy-gradient updates.

**Inputs and outputs**: Question and sampled student token probabilities→a bounded detached power reward and PPO-style answering-policy updates.

**Teacher,student and feedback**: The detached sampled-token log-probability gap is replaced by pTeacher^alpha−pStudent^alpha. Positive alpha keeps this reward in[-1, 1]and preserves its sign before sampled policy-gradient updates.

**Sources and annotation**: DeepScaleR supplies mathematical prompts for four teacher–student pairings;bounded power rewards replace sampled log-ratio rewards. The source lists six tasks in prose but seven in Tables2/3 including GSM8K.

**Training,validation and testing**: Training runs1500steps;results average3runs. Alpha sweeps0.1–500 select the best separately for Avg8/Pass8;independent hyperparameter-selection splits are unspecified.

**Generalization and leakage controls**: Bounded rewards do not establish bounded full-parameter gradients. Tokenwise sign agreement does not move the entire shared-parameter distribution toward the teacher. Alpha changes gradient scale and objective. AppendixC’s sequence-RKL derivation omits future-reward score terms on prefixes; the implemented method is a local surrogate. AppendixB counts sampled-head work as O(BTd), but the trainer still computes full logits and float32 log-softmax; the13.9%estimated FLOPs saving is not implementation-verified. Reported59.2%wall-time savings apply to one full-vocabulary control. README2025 conflicts with official arXiv2026 metadata; the latter supplies first submission. Different metric-optimal alphas do not form one configuration. Full-logit implementation costs and local-surrogate gradient scope remain separate from reward boundedness.

**Metrics and baselines**: In v1, 4B→0.6B seven-task means change Vanilla19.13/36.18→alpha500 25.50/41.89(Avg8/Pass8), with length4084→1875. Selecting the best of4pairings yields average+4.47/+4.06points, not one fixed-alpha improvement. For1.7/8B, best Avg is34.45 at alpha500 while best Pass52.10 uses alpha0.5. Against full-vocabulary OPD in the0.6/4B setting, time changes22.14→9.03seconds/step and peak memory78.99→60.72GiB(memory batch8); estimated FLOPs change402.7→346.6TFLOPs/update.

**Budget**: Four pairings combine Qwen3-0.6/1.7B-Base students and4/8B teachers. DeepScaleR training uses1500steps, batch32,lr5e-7,BF16 and rollout1024; the paper reports3-run means. Tables2/3actually include7tasks with GSM8K, although prose lists6. Avg8,Pass8,mean length and eval4096 are separate. Alpha sweeps0.1–500 and each metric selects its own optimum. Code defaults alpha5,token means over the accumulation window, terminal-stop masking and no reward normalization.

**Version and dates**: Read revision arXiv 2606.17199v1; first submission 2026-06-15; revision date 2026-06-15; formal proceedings month2026-10. Official proceedings: EMNLP2026 Main,October2026; scientific fields retain the read arXivv1.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 4 teacher-student pairs (model settings; PowerOPD); 3 runs (reported aggregation; PowerOPD); 1500 steps (training; PowerOPD)

- [Read paper](https://arxiv.org/abs/2606.17199v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Code](https://github.com/EIT-NLP/PowerOPD) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## ZPPO

**Zone of Proximal Policy Optimization: Teacher in Prompts, Not Gradients**

[Paper](https://arxiv.org/abs/2606.18216v6) · [PDF](https://arxiv.org/pdf/2606.18216v6) · [Project](https://byungkwanlee.github.io/ZPPO-page/)

**Task**: Hard-question prompts anonymously mix a correct teacher candidate with incorrect student candidates, or summarize incorrect candidates, then resample student responses for RL. Questions replay until success reaches one-half. This is an adjacent control without teacher-logit distillation.

**Inputs and outputs**: Image/question plus anonymous teacher/student candidates or their summary→new student rollouts optimized by verified outcome rewards.

**Teacher,student and feedback**: Hard-question prompts anonymously mix a correct teacher candidate with incorrect student candidates, or summarize incorrect candidates, then resample student responses for RL. Questions replay until success reaches one-half. This is an adjacent control without teacher-logit distillation.

**Sources and annotation**: ZPPO77K is filtered from Vero-600K and MMFineReason-SFT-586K using question,image and reference answer;released reasoning traces are excluded. Source-subdataset caps and difficulty metadata determine the retained distribution.

**Training,validation and testing**: The nominal77K corpus trains a multimodal student;31evaluation benchmarks divide into16VLM/10LLM/5video. A10K replay buffer and training-item graduation statistics are not held-out test sets;complete pretrained-source overlap remains unspecified.

**Generalization and leakage controls**: There is no teacher-logit distillation loss, so this remains an adjacent control. On-policy responses do not make auxiliary prompts match deployment-state distributions; 4minibatch updates retain policy drift. Correct candidates, error labels, compression and shared judging all depend on the teacher. Training-item identities/repeated exposure differ from held-out generalization; I sweeps also alter question/update budgets. The author project says code is internally used with planned release; internal GitLab and MathRuler dependencies are not author Code entries. Teacher candidates,compression and shared judging add cost;there is no teacher-logit or direct action-target distillation loss. This remains a related RL comparison.

**Metrics and baselines**: In v6, 2B GRPO-dagger→ZPPO changes LLM47.4→50.4,VLM59.2→62.0 and video61.9→63.2. Among zero-initial-success training items resampled at least once,432/1566graduate(about28%)versus GRPO-dagger73/2035(about4%); these are not all hard questions or held-out success rates. 2B wall time changes69→79hours and9B 93→110hours, including teacher generation/compression/scoring/transfers. Benchmark-resampling bootstrap intervals are not multiple-training-seed intervals.

**Budget**: Qwen3.5-0.8/2/4/9B students use a frozen27B-FP8 teacher for generation/compression/shared judging; logit baselines use unquantized27B. ZPPO77K multimodal questions train on64H100s for200rolloutsteps/800updates, 76,800new-question draws, lr1e-6,AdamW, weight decay0.1,Gstudent8/Gteacher4 and response12288. I4splits into4minibatches, not4epochs. Buffer10K/FIFO, replay/augmentation probabilities0.25each, threshold0.5 and candidate512 apply. Two-stage REINFORCE++normalization removes zero-advantage groups, without KL penalty. The31benchmarks split16VLM/10LLM/5video; deployment uses plain prompts.

**Version and dates**: Read revision arXiv 2606.18216v6; first submission 2026-06-16; revision date 2026-11-16; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 77000 examples,nominal (ZPPO training corpus; ZPPO); 31 benchmarks (16VLM/10LLM/5video; ZPPO); 10000 items (replay buffer capacity; ZPPO)

- [Read paper](https://arxiv.org/abs/2606.18216v6) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Project](https://byungkwanlee.github.io/ZPPO-page/) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Paper-linked dataset repository](https://huggingface.co/datasets/zlab-princeton/Vero-600k) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.
- [Paper-linked dataset repository](https://huggingface.co/datasets/OpenDataArena/MMFineReason-SFT-586K-Qwen3-VL-235B-Thinking) · Repository linked by the article; data have not been retrieved. · Dataset/item terms require their own review.

## DeepSeek-V4 (OPD merging)

**DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence**

[Paper](https://arxiv.org/abs/2606.19348v1) · [PDF](https://arxiv.org/pdf/2606.19348v1) · [Project](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) · [Model](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)

**Task**: More than10SFT+GRPO domain specialists teach full-vocabulary reverse-KL merging on a unified student’s own trajectories. Last-layer hidden states are cached, and prediction heads are loaded by teacher group.

**Inputs and outputs**: Domain prompt and student-generated continuation→specialist full-vocabulary targets and one consolidated Flash/Pro policy.

**Teacher,student and feedback**: More than10SFT+GRPO domain specialists teach full-vocabulary reverse-KL merging on a unified student’s own trajectories. Last-layer hidden states are cached, and prediction heads are loaded by teacher group.

**Sources and annotation**: More than ten domain specialists first receive SFT+GRPO,then teach full-vocabulary reverse-KL consolidation on student trajectories. Specialist prompt quantities and training-data item provenance are undisclosed.

**Training,validation and testing**: The selected post-training section reports multi-domain evaluation with benchmark-specific sampling/harnesses. Codeforces uses114problems across14contests and32candidates with10submission resamples;these are evaluation units,not OPD training-data counts.

**Generalization and leakage controls**: OPD learning rate, steps, domain prompt counts, teacher weights and an isolated OPD ablation are undisclosed; final leaderboards do not establish its causal gain, cost or universal superiority to RL. Hidden-state caching reduces explicit cross-teacher-logit storage but retains full heads/softmax computation. Specialist training costs and missing system/end-to-end budgets remain relevant. Official first-submission metadata gives2026-04-26 despite the2606ID; sorting follows that dateline for v1. Final-system scores combine pretraining,expert RL,OPD and QAT. Isolated OPD ablations,total teacher costs and exact data licences are not established.

**Metrics and baselines**: The complete v1 Pro-Max system gives LCBv6 pass@1 93.5,GPQA90.1,HMMTFeb26 95.2,TerminalBench2 67.9 and SWE-Verified80.6; Flash-Max gives LCB91.6/GPQA88.1. These scores follow the complete pretraining/expert-RL/OPD/QAT pipeline, not an isolated OPD gain. Reported2times index-BF16 topK selection with99.7%recall concerns a QAT selector, not2times OPD training.

**Budget**: Flash has284Btotal/13Bactive parameters and Pro1.6T/49Bactive, with128K vocabulary. Domain experts first receive SFT+GRPO; OPD replaces mixed-RL consolidation with weighted reverse KL(Equation29). Teacher weights are shard-offloaded, final hidden states cached, and teacher heads scheduled with TileLang KL. Knowledge reasoning uses T1; nonthinking/high/max limits are8K/128K/384K. An internal agent harness allows500turns/512K. Codeforces uses114problems from14contests, 32candidates and10sampled submission repetitions for rating.

**Version and dates**: Read revision arXiv 2606.19348v1; first submission 2026-04-26; revision date 2026-04-26; formal publication month unestablished.

**Licences and access**: Paper,source-code,data,model and service terms apply separately. Unreported item rights,private-corpus redistribution,submodules and complete-environment permissions remain unknown.

**Scale and units**: 114 problems (Codeforces evaluation; DeepSeek-V4 (OPD merging)); 14 contests (Codeforces evaluation; DeepSeek-V4 (OPD merging)); 32 candidates (Codeforces sampling; DeepSeek-V4 (OPD merging))

- [Read paper](https://arxiv.org/abs/2606.19348v1) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.
- [Author Project](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) · Primary/author entry; current external accessibility and downstream assets are unestablished. · Original component terms apply; no blanket data/model permission is inferred.

## Guided-OPD

**On-Policy Distillation with Curriculum Turn-level Guidance for Multi-turn Agents**

[Paper](https://aclanthology.org/2026.emnlp-main.1424/) · [PDF](https://aclanthology.org/2026.emnlp-main.1424.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1424/) · [Code](https://github.com/Zzzz-166/Guided-OPD)

**Task**: Turn-level teacher intervention changes early visited states before control passes to the student.

**Inputs and outputs**: Environment observations/history → ReAct thoughts, actions and environment responses.

**Teacher,student and feedback**: Each ReAct thought/action turn uses the teacher with probability beta. Student turns receive reverse KL; teacher turns receive forward KL. Cosine decay reaches zero after 80% of training.

**Sources and annotation**: Three public interactive environments supply tasks/feedback. ScienceWorld’s 30 counts task types; inspected Table5 does not enumerate split item counts.

**Training,validation and testing**: ALFWorld uses seen/unseen IID/OOD. Section4.1/AppendixA.2 say full validation, while Table5 labels test/test_unseen or Test. Evaluation every five steps does not establish independent blind selection.

**Generalization and leakage controls**: Unseen scene combinations and pretraining/teacher contamination are separate issues. Histories follow a mixed policy; item totals and across-seed uncertainty are unestablished.

**Metrics and baselines**: The 4B ScienceWorld/WebShop mean Score is 42.64 versus vanilla 38.66 and teacher 41.40. Swapping KL directions reduces the 1.7B ablation Score from 37.94 to 33.32. Prose calls the split validation; Table5 calls it test. Mixed histories change state occupancy: Equation10 does not generally justify a mixture of pure-policy occupancies. Teacher generation and scoring add costs. Table1 Score averages the two scored benchmarks; success/interaction-round averages use the four ALFWorld IID/OOD,ScienceWorld and WebShop columns.

**Budget**: Eight H20 96GB GPUs: four actor, two teacher, two learner; 250 updates, learning rate1e-6, train temperature1/eval0.4. Train responses512 and eval4096 tokens have distinct scopes.

**Version and dates**: Read EMNLP2026 proceedings PDF; formal publication month2026-10; first manuscript submission date unestablished.

**Licences and access**: Article, dataset and model terms follow their official entries. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

**Scale and units**: 3 task families (ALFWorld/ScienceWorld/WebShop; Guided-OPD); 30 task types (ScienceWorld; Guided-OPD); 250 updates (training; Guided-OPD)

- [Paper](https://aclanthology.org/2026.emnlp-main.1424/) · Primary paper/author entry; resource availability is assessed separately. · Paper,code,data and model terms apply separately.
- [Formal](https://aclanthology.org/2026.emnlp-main.1424/) · Primary paper/author entry; resource availability is assessed separately. · Paper,code,data and model terms apply separately.
- [Code](https://github.com/Zzzz-166/Guided-OPD) · Author project entry;scientific statements use the linked paper version · Code licence scope unestablished


## OSPD

**OSPD: On-Policy Self-Distillation for Persona-Consistent Dialogue**

[Paper](https://aclanthology.org/2026.emnlp-main.2105/) · [PDF](https://aclanthology.org/2026.emnlp-main.2105.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2105/) · [Code](https://github.com/airaer1998/OSPD)

**Task**: A short persona prompt inherits information from a full-profile teacher for extended dialogue.

**Inputs and outputs**: Full persona and dialogue history → persona-consistent responses with a compressed prompt.

**Teacher,student and feedback**: A Qwen2.5-7B EMA teacher sees the full profile while student prompts shrink from 500 to 100 tokens. Entropy gates reverse/forward KL; SFT weight is 0.5 and EMA decay 0.995.

**Sources and annotation**: CoSER starts with 17,966 characters/771 books. GPT5.1 supports persona classification, summaries and PCV filtering, with turn/dialogue thresholds0.6/0.7.

**Training,validation and testing**: Character splits are 8,232/500/200; 42 overlapping CharacterBench characters are excluded from reported CharacterBench evaluation results. CharacterBench uses GPT4; CharacterEval AppendixB.3 uses GPT5.1. SocialBench corpus totals do not specify the evaluated subset.

**Generalization and leakage controls**: Character-level removal is documented; source-book pretraining exposure remains unknown. Judge and PCV effects are separate. IR also depends on reduced full-profile scores.

**Metrics and baselines**: CharacterBench averages 3.51 versus SFT 3.00; SocialBench SA is 67.6 versus 59.4. Training takes 18.6 versus 4.2 hours for SFT, measured as wall time. GPT5.1 filters training dialogues; evaluation uses LLM judges. Character deduplication does not resolve book pretraining exposure. IR also reflects reduced full-profile scores; performance degrades beyond 60 turns.

**Budget**: LoRA64/alpha16, three epochs, eight H100 80GB GPUs, 18.6h wall time; 500-token stage one epoch, 100-token stage two epochs.

**Version and dates**: Read EMNLP2026 proceedings PDF; formal publication month2026-10; first manuscript submission date unestablished.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision f128cf5e05fad58abb9dc0841e5c6c7fd16b4e8f has a 6-file selection covering Python/shell interfaces from verified immutable directory items: src/ospd/train/batching.py, src/ospd/train/curriculum.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 8932 characters (filtered CoSER; OSPD); 8232 characters (training; OSPD); 500 characters (in-genre evaluation; OSPD); 200 characters (cross-genre evaluation; OSPD); 3500 pairs (BeyondDialogue alignment; OSPD)

- [Paper](https://aclanthology.org/2026.emnlp-main.2105/) · Primary paper/author entry; resource availability is assessed separately. · Paper,code,data and model terms apply separately.
- [Formal](https://aclanthology.org/2026.emnlp-main.2105/) · Primary paper/author entry; resource availability is assessed separately. · Paper,code,data and model terms apply separately.
- [Code](https://github.com/airaer1998/OSPD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/airaer1998/OSPD/tree/f128cf5e05fad58abb9dc0841e5c6c7fd16b4e8f) · Immutable commit;bounded source selection · MIT;component-specific scope


## FA-OPD

**Adversarial Dual On-Policy Distillation from Expressive Teacher**

[Paper](https://arxiv.org/abs/2605.27095v2) · [PDF](https://arxiv.org/pdf/2605.27095v2) · [Formal](https://proceedings.mlr.press/v306/wan26n.html) · [Code](https://github.com/vanzll/FA-OPD)

**Task**: Distill flow-matching actions and discriminator rewards at student-visited states.

**Inputs and outputs**: Continuous states and expert demonstrations → student actions, discriminator rewards and online trajectories.

**Teacher,student and feedback**: Expert demonstrations and student data train an FM discriminator. Its AIRL-style reward drives PPO, alongside teacher-action MSE at student states. Deployment uses a single-forward Gaussian MLP.

**Sources and annotation**: Expert demonstrations and online student data are environment-specific. Unreported demonstration totals and uniform data permissions remain unestablished.

**Training,validation and testing**: Six environments and varying expert quality use seed standard deviations. Complete expert/student initialization and held-out evaluation-seed separation are unestablished.

**Generalization and leakage controls**: Main-table FPO/FM-PPO/FM-A2C access true rewards while FA uses learned rewards. AppendixF.4 shares learned rewards; low-quality experts retain negative comparisons.

**Metrics and baselines**: Shared-reward Maze2d success is 0.8750±0.03 versus FM-PPO+AD 0.1611±0.050. With the poorest Walker2d expert, FA returns 99.05±5.1 versus DP 247.24±19.3. Uncertainty is seed standard deviation. Main-table reward access differs; exact demonstration counts and per-run GPU allocation are unestablished. Withdrawn 2510.09222 explicitly points to the new ID: one work history.

**Budget**: Server inventory is four A40 48GB GPUs and an AMD7543P32-core CPU, not a confirmed per-run allocation. FM100 steps, distance MC100, temperature0.1, student/discriminator learning rates1e-4.

**Version and dates**: Original work first release2025-10-10; new identifier first submission2026-05-26; read arXiv2605.27095v2 revision2026-06-01; formal ICML2026 proceedings metadata lists July2026.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision de758e963b280da2b4dfd6211d42b7e99e7a8122 has a 4-file selection covering Python/shell interfaces from verified immutable directory items: faopd/main.py, faopd/drail.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 6 environments (evaluation; FA-OPD); 4 training seeds (mean and standard deviation; FA-OPD); 100 Monte Carlo samples (distance estimate; FA-OPD)

- [Paper](https://arxiv.org/abs/2605.27095v2) · Primary paper/author entry; resource availability is assessed separately. · Paper,code,data and model terms apply separately.
- [Formal](https://proceedings.mlr.press/v306/wan26n.html) · Primary paper/author entry; resource availability is assessed separately. · Paper,code,data and model terms apply separately.
- [Code](https://github.com/vanzll/FA-OPD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/vanzll/FA-OPD/tree/de758e963b280da2b4dfd6211d42b7e99e7a8122) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## OISD

**OISD: On-Policy Internal Self-Distillation of Language Models**

[Paper](https://aclanthology.org/2026.findings-emnlp.1323/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1323.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1323/)

**Task**: Improve autoregressive mathematical reasoning with internal on-policy self-distillation during outcome-reward RL. Cross-domain evaluation covers non-mathematical STEM and graduate science multiple-choice questions.

**Inputs and outputs**: Training consumes a problem prompt and final-layer-generated reasoning/answer tokens; an intermediate layer receives logit and attention supervision on those same prefixes. Evaluation returns mathematical answers, or a boxed answer letter for the four-choice OOD tasks; the deployed policy remains the full model final-layer readout.

**Teacher,student and feedback**: The final layer is both the sole acting policy and a stop-gradient internal teacher; the intermediate student shares the model and requires neither a separate teacher checkpoint nor privileged solution context. GRPO outcome feedback assigns the signed advantage, so the absence of external solution context does not make training reward-free or annotation-free.

**Sources and annotation**: The training subset is identified as deepmath-5k, following the BuPO setting; the paper does not enumerate its retained items, annotation production or release terms. AMC23, MATH500 and AIME24/25 provide mathematical answer-based evaluation; OOD scoring uses exact match of a boxed letter, and Table 8 conditions diversity on correct solutions.

**Training,validation and testing**: The named training subset is separate from the listed evaluation benchmarks, but no explicit train/validation ratio or independently identified validation/checkpoint-selection split is reported in the inspected setup and Appendix A.2. Appendix A.1 plots checkpoints 140, 180 and 220; Table 7 compares loss weights on the listed benchmarks without identifying a distinct tuning split.

**Generalization and leakage controls**: Table 3 evaluates MMLU-STEM non-math and GPQA Diamond without additional training or tuning, supporting limited cross-domain transfer. Training/evaluation deduplication, pretraining contamination and any benchmark involvement in default weight or checkpoint selection are not established; an internal teacher lacking privileged context does not resolve those risks.

**Metrics and baselines**: AMC23/MATH500 use Avg@16 and AIME24/25 Avg@32, with an unweighted four-benchmark mean; Avg@K is mean sample accuracy, whereas Pass@K estimates at least one success from 300 completions. Baselines include Vanilla, PPO, Reinforce++, RLOO, GRPO, BuPO and a separate OPSD comparison; OOD uses Avg@1, and Div-Equ uses 16 correct responses on shared valid problems rather than unconditional generations.

**Budget**: Appendix A.2 specifies AdamW at 1e-6, 128 prompts, 8 rollouts per prompt, policy clipping 0.2 and internal-loss weights 1.0/0.1 on four A100 or H200 GPUs. Table 6 matches data, rollout, hardware and 300 training steps on Qwen3-4B: GRPO/OISD take 22.8/25.9 h and peak at 28.9/31.9 GB per GPU; Qwen3-8B OISD takes about 36.2 h on four H200 GPUs, without a matched GRPO cost run.

**Version and dates**: The official ACL record publishes the proceedings item in October 2026; the PDF header dates the conference to 24–29 October 2026. An arXiv first-submission date, revision date and a precise online publication day are not established by these sources.

**Licences and access**: The official article and PDF are openly readable, and ACL Anthology states CC BY 4.0 for materials published in or after 2016. No author code/data/model release URL or corresponding asset licence is identified here; the article licence does not grant rights to underlying datasets, model weights or software.

**Scale and units**: 5000 prompts (named 5k subset) (training data; deepmath-5k; 5k is the subset designation, exact retained membership is not enumerated); 128 prompts per batch (training batch; Shared GRPO/OPSD/OISD training pipeline); 8 rollouts per prompt (training sampling; Shared GRPO/OPSD/OISD training pipeline); 300 training steps (cost comparison; Qwen3-4B matched GRPO/OISD run; Qwen3-8B OISD cost also reported for 300 steps); 4 GPUs (hardware; A100 or H200; matched Qwen3-4B cost uses A100-80GB); 1954 questions (OOD evaluation; MMLU-STEM excluding mathematics); 198 questions (OOD evaluation; GPQA Diamond); 300 completions per problem (Pass@K estimation; Fixed-sample estimator; distinct from Avg@16/32); 3 training seeds (replication; Qwen3-4B seeds 1, 42, 123); 16 correct responses per method per shared valid problem (diversity evaluation; Table 8 correct-only Div-Equ; not all sampled answers or all problems)

- [Official OISD proceedings article](https://aclanthology.org/2026.findings-emnlp.1323/) · Open article record and linked PDF · CC BY 4.0 for the article under ACL Anthology post-2016 policy
- [Paper's dataset and benchmark description](https://aclanthology.org/2026.findings-emnlp.1323.pdf) · Open PDF; this is a paper description, not a dataset download portal · Paper CC BY 4.0; underlying datasets and models have separate, unverified terms

## OPD-GRPO Reranker

**On-Policy Distillation Meets Off-Policy GRPO: Training Compact Instruction-Following Rerankers**

[Paper](https://aclanthology.org/2026.findings-emnlp.477/) · [PDF](https://aclanthology.org/2026.findings-emnlp.477.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.477/) · [Code](https://github.com/vigneshprabhakar1998/emnlp-2026-artifact-release) · [Data](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-train-val-set) · [Model](https://huggingface.co/anonymousauthor01/instruction_following_reranker)

**Task**: Train a compact instruction-following reranker to order a fixed candidate pool according to a query and natural-language ranking criteria.

**Inputs and outputs**: Inputs are a query, instruction and candidate documents; outputs are document scores and complete rankings sampled from the student's Plackett–Luce distribution, with a 512-token input cap.

**Teacher,student and feedback**: ZeRank-2 4B is strengthened with LLM-judge rewards, then frozen to teach Llama-Nemotron-Rerank-1B-v2. Rank-normalized teacher Yes-logit/5.0 utilities provide nDCG@6 rewards on student-sampled rankings, while the final objective matches first-selection candidate marginals with KL weight 1.0 and entropy coefficient 0.01; this is not full-ranking-distribution KL.

**Sources and annotation**: The eight-source mixture uses FollowIR, InstructIR, InfoSearch, four InfIR subsets and M-BEIR WebQA; the main text gives sources/counts but not a complete instruction/relevance annotation recipe for every source. Stage 1 uses LLM judging, and agreement across five judges plus 188 human-audited examples validates the reward signal rather than establishing human annotation of the whole corpus.

**Training,validation and testing**: Table 1 splits eight sources into 88,755 training examples and 9,861 validation queries; main tables use fixed final checkpoints, while the appendix's three-seed experiment selects best-validation checkpoints per run. MAIR-11 has 11 subsets/869 queries and MAIR-Full has 126 tasks/9,356 queries including MAIR-11, not an additional independent 9,356-query test.

**Generalization and leakage controls**: Benchmark-provided or BM25 candidate pools are generated once and frozen, avoiding first-stage retrieval confounds; train/validation pools span 2–21 and 2–20 documents. The authors exclude BGE, Jina and Cohere from MAIR because of potential contamination, but provide neither universal pretraining exclusion nor a complete cross-source near-duplicate audit; selected MAIR subsets do not represent every retrieval distribution.

**Metrics and baselines**: nDCG@6/MRR@6 use query-micro averaging on validation/MAIR-11 and task-macro averaging on MAIR-Full; 95% intervals use 10,000 unstratified bootstrap resamples of queries or tasks accordingly. Controls include offline listwise/RankNet KD, teacher-driven off-policy GRPO, on-policy GKD, no-KL/no-entropy and hard labels; most use one seed, differing inference architectures are not cost-matched, and Table 16's effects conflict with main-table differences.

**Budget**: Both stages use batch size 64 and ranking groups of 8; the teacher uses 10 epochs at 5e-6 and the student 3 epochs at 2e-6, sampling temperature 1.0, each with 3% warmup. Appendix A reports approximately 195 H200 GPU-hours for the core pipeline: about 95 hours on two GPUs for the teacher, 4 hours 50 minutes on one GPU for the student and 20 minutes for evaluation, excluding unreported debugging/exploration and the total cost of all ablations.

**Version and dates**: The read version is the Findings EMNLP 2026 publisher PDF, pages 10001–10027; the official page gives publication month 2026-10 and the first page gives conference dates 2026-10-24 through 2026-10-29. No verified arXiv first-submission/revision identifier is established, and the conference opening day is not inferred to be the exact publication day.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision cd489f0a03d106d25f4e7f230db3c47ea587654f has a 2-file selection covering Python/shell interfaces from verified immutable directory items: scripts/training/launch.sh, scripts/evaluation/evaluate.py; 3 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 88755 training examples (training; eight-source mixture); 9861 queries (validation; held-out benchmark); 869 queries (MAIR-11 evaluation; 11 subsets); 9356 queries (MAIR-Full evaluation; 126 tasks including MAIR-11); 188 human-audited examples (judge validation; 174 agreements; not training-corpus size)

- [Official publisher paper](https://aclanthology.org/2026.findings-emnlp.477/) · Public paper/resource page is readable; page access does not establish access to every artifact file. · CC BY 4.0
- [Author train/validation release](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-train-val-set) · Public paper/resource page is readable; page access does not establish access to every artifact file. · Not established by the viewed card
- [Author MAIR-11 release](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-mair-ood) · Public paper/resource page is readable; page access does not establish access to every artifact file. · Not established by the viewed card
- [Author MAIR-Full release](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-mair-full) · Public paper/resource page is readable; page access does not establish access to every artifact file. · Not established by the viewed card
- [Author code entry](https://github.com/vigneshprabhakar1998/emnlp-2026-artifact-release) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Author model entry](https://huggingface.co/anonymousauthor01/instruction_following_reranker) · Public paper/resource page is readable; page access does not establish access to every artifact file. · Not established by the viewed card; base-model terms remain separate
- [Selected author revision](https://github.com/vigneshprabhakar1998/emnlp-2026-artifact-release/tree/cd489f0a03d106d25f4e7f230db3c47ea587654f) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## COPSD-Diffusion

**On-Policy Self-Distillation for Efficient Diffusion Language Models with Early-Stage Calibration**

[Paper](https://aclanthology.org/2026.findings-acl.1344/) · [PDF](https://aclanthology.org/2026.findings-acl.1344.pdf) · [Formal](https://aclanthology.org/2026.findings-acl.1344/)

**Task**: Early-stage calibration of masked-diffusion text generation for mathematics, planning, summarization and helpful/harmless dialogue.

**Inputs and outputs**: A task prompt and partially masked response yield token distributions and a completed answer, grid, summary or dialogue response.

**Teacher,student and feedback**: LLaDA-8B-Instruct supplies the student and earlier-checkpoint self-targets; later unmasked context is privileged training information. Algorithm2 samples responses from the original model p0 and constructs paired random masks, so its practical recipe should not be described as fresh current-policy sampling at every optimizer update.

**Sources and annotation**: Anthropic-HH contains human queries and paired responses rated for helpfulness/harmlessness; its 170K inventory is not the experiment sample count. Sudoku is synthetic, MATH500 supplies evaluation answers, and S1k demonstrations belong only to the optional SFT stage.

**Training,validation and testing**: AppendixA.1 generates 256 Sudoku evaluation puzzles using the same generator family as the cited source. It does not establish the retained training count, an independent validation split, a decontamination manifest or per-benchmark checkpoint-selection rules.

**Generalization and leakage controls**: Later response context is unavailable at early test-time decoding and is used only for training targets; absence of demonstrations in self-distillation does not remove optional SFT labels or original pretraining exposure. Random generation alone does not prove Sudoku train/test uniqueness.

**Metrics and baselines**: Math uses final-answer accuracy; Sudoku scores the proportion of originally empty cells filled correctly, not board-level success. Claude-3.7 judges pairwise outputs using Appendix Tables5–6; Section5.3 specifies the two-token base reference, whereas Section5.1 also mentions an SFT reference and human evaluation, so the inconsistency remains explicit.

**Budget**: Tables1–2 compare tokens unmasked per decoding step, not measured latency. Hyperparameter analysis fixes t/T=0.9 and varies s/T over 0.1,0.3,0.5,0.7,0.8; this does not establish the default for every main run, and learning rate, batch, training steps, GPU count and total wall time are unreported.

**Version and dates**: Read the Findings of ACL 2026 proceedings PDF; the publisher gives July2026 and pages26954–26965, while the PDF header gives conference dates July2–7,2026. First manuscript submission and exact online-publication day are not established.

**Licences and access**: ACL states that works published from 2016 onward use CC-BY-4.0. This paper permission does not establish dataset redistribution, LLaDA/model-weight rights, Claude service terms or an implementation licence.

**Scale and units**: 1000000 unique source puzzles (Sudoku source inventory; Cited one-million subset; retained training count not established.); 256 generated puzzles (Sudoku evaluation; Random generation; seed and explicit overlap check unreported.); 170000 dialogues (Anthropic-HH source inventory; Not the reported number of training/evaluation examples.); 500 problems (MATH500 evaluation; Questions and reference answers.)

- [Publisher paper and formal record](https://aclanthology.org/2026.findings-acl.1344/) · Paper-cited entry; current resource access conditions unverified. · CC-BY-4.0
- [Paper-cited Sudoku source repository](https://github.com/Black-Phoenix/4x4-Sudoku-Dataset) · Paper-cited entry; current resource access conditions unverified. · Unestablished
- [Paper-cited Sudoku generator entry](https://www.ocf.berkeley.edu/~arel/sudoku/main.html) · Paper-cited entry; current resource access conditions unverified. · Unestablished

## AsyncOPD

**AsyncOPD: How Stale Can On-Policy Distillation Be?**

[Paper](https://arxiv.org/abs/2606.24143v1) · [PDF](https://arxiv.org/pdf/2606.24143v1) · [Formal](https://neurips.cc/virtual/2026/poster/156136) · [Code](https://github.com/furiosa-ai/async-opd)

**Task**: Distill mathematical reasoning under asynchronous student-rollout, teacher-scoring and learner-update schedules.

**Inputs and outputs**: Problem prompts produce student reasoning and final answers. Teacher token scores on cached actions provide distributional training targets at student-visited prefixes; the latest synchronized snapshot can change during an in-flight completion.

**Teacher,student and feedback**: The frozen Qwen3-30B-A3B-Instruct-2507 teacher scores student-prefix actions; no environment reward replaces the teacher-derived local KL signal. Cached behavior log probabilities and student-version markers support learner-time current-advantage recomputation and importance sampling.

**Sources and annotation**: DeepMath is filtered by provided difficulty >=6. Benchmark answers determine correctness; Table 5 reports source URLs and asset licences, but the construction and contamination of those upstream data are not independently audited.

**Training,validation and testing**: Training uses the 57,630-problem subset; evaluation uses AIME24 (30), AIME25 (30) and AMC23 (40). AIME24 is monitored every 20 steps and other benchmarks only at the final checkpoint; the reported comparison uses the final checkpoint, while no separate validation split or train/evaluation deduplication procedure is specified.

**Generalization and leakage controls**: The cached-action importance-sampling identity is local to fixed prefixes and assumes support coverage; it does not make stale prefixes current-policy samples. Benchmark monitoring is disclosed, but pretraining contamination and deduplication remain unestablished.

**Metrics and baselines**: Avg@32 averages per-question correct-response fractions. Strict sync and two-step-off are matched by student and MC setting; throughput counts learner response tokens after discarding five warmup updates, and overlap is summed stage activity divided by wall time, with maximum 3.

**Budget**: Common experiments use batch 256, minibatch 64, learning rate 3e-6, prompt/response limits 2048/16384, temperature 1.0 and 200 iterations; scheduler comparisons use 100 iterations. Each run uses one eight-B200 node and takes roughly 1–12 h; concurrent schedules reserve one teacher GPU and split the remaining seven into four rollout and three learner GPUs.

**Version and dates**: The read first version is arXiv 2606.24143v1, dated 23 June 2026. The official NeurIPS program establishes 2026 acceptance and December conference scheduling; an online proceedings publication date is not established.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision db19a56106a8902d15b16ccfb383bd222e3e36d0 has a 7-file selection covering KL/packing tests and integration-test runner; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 57630 problems (training; DeepMath difficulty >=6); 100 training iterations (scheduler comparison; Table 2; common staleness experiments instead use 200 iterations); 200 training iterations (common staleness experiments; Four minibatch optimizer updates per iteration); 8 B200 GPUs (hardware; One node; one teacher GPU, four rollout and three learner GPUs in concurrent schedules); 30 problems (evaluation per dataset; AIME24 and AIME25 separately); 40 problems (evaluation; AMC23); 32 responses per problem (evaluation sampling; Avg@32, not pass@32); 256 prompts per train batch (optimization; Minibatch 64)

- [Author code entry](https://github.com/furiosa-ai/async-opd) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [DeepMath source cited by the authors](https://huggingface.co/datasets/zwhe99/DeepMath-103K) · Primary paper cites this dataset route; portal not independently revisited · MIT as reported in paper Table 5
- [Versioned primary paper](https://arxiv.org/abs/2606.24143v1) · Open arXiv HTML/PDF · arXiv non-exclusive distribution licence
- [Selected author revision](https://github.com/furiosa-ai/async-opd/tree/db19a56106a8902d15b16ccfb383bd222e3e36d0) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## NAIL / Noisy Expert OPD

**Behavior Cloning is Not All You Need: The Optimality of On-Policy Distillation for Noisy Expert Feedback**

[Paper](https://arxiv.org/abs/2606.30923v1) · [PDF](https://arxiv.org/pdf/2606.30923v1) · [Formal](https://neurips.cc/virtual/2026/poster/150673) · [Code](https://github.com/plau666/NAIL)

**Task**: Learn sequential reasoning from noisy experts, with theory and controlled modular-addition/GSM-8K experiments.

**Inputs and outputs**: Synthetic input is 31 integers and output is the running-sum chain and final residue modulo7. Natural-language input is a math question and output is a reasoning trace with boxed answer; current-student greedy prefixes determine where NAIL queries the teacher.

**Teacher,student and feedback**: The synthetic clean expert is corrupted into an absorbing random-suffix process; even eta=0 online feedback becomes uninformative after a wrong student prefix. For Gemma3-1B-IT→270M-IT, teacher temperature1/4 defines low/high noise; local teacher labels or probabilities supervise the same learner prefixes, without treating the expert's final reward as a guaranteed clean signal.

**Sources and annotation**: Synthetic answers and intermediate sums are exact generated labels. TinyGSM code answers longer than1024 characters or not executable are removed; roughly11M items remain before selecting400K, and reference execution supplies ground truth only for the paper's teacher-accuracy measurement.

**Training,validation and testing**: Synthetic methods share a fixed3M training subset from a15M prompt bank and5000 clean validation prompts; the clean teacher's final10000-step checkpoint is used despite reaching perfect validation accuracy near2500 steps. Language-model training shares400K TinyGSM prompts, with GSM-8K test evaluation; no separate language-model validation split, selected subset IDs or contamination audit is established.

**Generalization and leakage controls**: GSM-8K moves beyond the realizable theory setting; the temperature1 expert is not actually perfect (59.89% test accuracy), whereas temperature4 gives0%. The synthetic absorbing-noise model is deliberately pessimistic and teacher feedback depends on student-prefix correctness; it does not establish robustness to arbitrary real expert errors or benchmark contamination.

**Metrics and baselines**: Compare LogLossBC, OPD-F/R and greedy-prefix NAIL-F/R with three-seed means and SD bands. GSM-8K uses boxed-answer extraction, normalization and exact match with greedy decoding/max1024; synthetic final-policy accuracy and expert-interaction trajectories are distinct from wall-clock cost.

**Budget**: Synthetic training uses batch64, Adam lr1e-5,2000 warmup iterations and one pass over3M prompts. GSM-8K uses one epoch, batch64, AdamW lr1e-4, bf16 and LoRA rank128/alpha256; RTX6000 Pro synthetic runs total50 GPUh, while A10040GB GSM-8K runs total about1300 GPUh (online about24h/run, offline3h/run).

**Version and dates**: The read first version is arXiv2606.30923v1 dated29 June2026. Official NeurIPS2026 main-track spotlight acceptance is separately established; proceedings publication day/month remains unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 998afd0e7530efffeb769fa0af9718de901a3c31 has a 2-file selection covering Python/shell interfaces from verified immutable directory items: gsm/gsm_utils.py, gsm/trainers/mixed_kl.py; 4 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 15000000 prompts (synthetic prompt bank; Only a fixed 3M subset is trained); 3000000 prompts (synthetic training; One pass at batch64 gives 46,875 iterations); 5000 prompts (synthetic validation; Clean prompt bank); 11000000 examples (approximately) (TinyGSM filtered source; Before sampling the actual 400K training subset); 400000 prompts (language-model training; Shared TinyGSM subset across methods); 3 training seeds (replication; GSM-8K seeds42/43/44); 50 GPU hours (synthetic total; RTX6000 Pro; each run about1h); 1300 GPU hours (approximately) (GSM-8K total; A10040GB; online24h versus offline3h per run)

- [Versioned primary paper and dataset protocol](https://arxiv.org/abs/2606.30923v1) · Open primary HTML/PDF; not a dataset portal · CC BY 4.0 for paper
- [Author-linked NAIL repository](https://github.com/plau666/NAIL) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/plau666/NAIL/tree/998afd0e7530efffeb769fa0af9718de901a3c31) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## PRISM / Beyond SFT-to-RL

**Beyond SFT-to-RL: Pre-alignment via Black-Box On-Policy Distillation for Multimodal RL**

[Paper](https://arxiv.org/abs/2604.28123v3) · [PDF](https://arxiv.org/pdf/2604.28123v3) · [Formal](https://neurips.cc/virtual/2026/poster/153111) · [Code](https://github.com/XIAO4579/PRISM)

**Task**: Align multimodal visual reasoning with black-box teacher demonstrations before outcome-reward RLVR.

**Inputs and outputs**: Image/problem input produces explicitly tagged caption, reasoning trace and final answer. The current policy's responses are compared to teacher-derived references by the perception/reasoning discriminator; downstream evaluation scores extracted answers.

**Teacher,student and feedback**: Gemini3 Flash generates the curated references; the discriminator learns to rank reference components above current-policy components and supplies the combined policy-gradient reward. No teacher logits or external correctness reward are needed in alignment; subsequent RLVR uses correctness/format rewards, and evaluation may fall back to a Qwen3-30B-A3B-Instruct judge.

**Sources and annotation**: Public multimodal problems are normalized to one subquestion/answer pair using an LMM with the ground truth. Gemini outputs caption/think/answer fields; truncation, formatting and correctness filters are reapplied after regeneration, with failed-correctness cases receiving the ground-truth answer as additional generation context.

**Training,validation and testing**: The113K curated pool splits randomly into107K SFT and6K alignment/RL reserve; the latter yields roughly2K RL problems after16-rollout difficulty filtering. The reserve is training data, not a validation set; alignment uses its final checkpoint, while RLVR selects the best validation checkpoint without identifying the validation split in the inspected text.

**Generalization and leakage controls**: The evaluation includes explicit testmini/val/overall benchmark subsets, while curation draws from public benchmarks without an enumerated deduplication audit. Ground truth enters reference regeneration, and the unspecified RLVR validation identity leaves benchmark-based selection and train/test overlap unresolved; do not interpret these results as contamination-free transfer.

**Metrics and baselines**: Table1 compares Instruct, SFT and SFT→GRPO/DAPO/GSPO against alignment plus the same RL algorithms across seven benchmarks. Generation uses temperature1.0, top-p0.7 and top-k−1; rule-based answer validation falls back to an LMM judge, so the full scoring pipeline is not solely deterministic.

**Budget**: SFT is one epoch with lr1e-5 and maximum8192 tokens; alignment is500 steps with generator/discriminator lr1e-6, batch4,16 rollouts, response limit6144 and KL coefficient0. RLVR uses up to1500 steps, batch32,16 rollouts and response limit8192; all stages run on eight H100-SXM5-80GB GPUs, without a matched total GPU-hour comparison.

**Version and dates**: First arXiv submission is30 April2026; the read v3 revision is29 June2026. The official NeurIPS program establishes2026 acceptance and December scheduling; it does not establish a proceedings publication date.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 6079044b69b5d69f0ffada2997cfee8433b79471 has a 3-file selection covering Python/shell interfaces from verified immutable directory items: scripts/train/experiment/launch.sh, scripts/train/experiment/qwen3_vl_prism.sh; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 1260000 demonstrations (public SFT data; Separate from curated Gemini data); 113000 verified demonstrations (curated pool; 107K SFT plus6K alignment/RL reserve); 107000 demonstrations (curated SFT subset; Combined with1.26M public demonstrations); 6000 samples (alignment and RL reserve; Randomly held out from curated113K; not a validation split); 2000 samples (approximately) (RLVR training; Post-alignment pass rate in[0.2,0.8] from16 rollouts); 500 steps (alignment; Final alignment checkpoint used); 1500 steps (maximum) (RLVR; Best validation checkpoint; validation identity unspecified); 8 H100-SXM5-80GB GPUs (hardware; All three stages)

- [Versioned primary paper and data protocol](https://arxiv.org/abs/2604.28123v3) · Open primary HTML/PDF; not a dataset portal · arXiv non-exclusive distribution licence
- [Author code/data/checkpoint entry](https://github.com/XIAO4579/PRISM) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/XIAO4579/PRISM/tree/6079044b69b5d69f0ffada2997cfee8433b79471) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## Rock Tokens

**Cornerstones or Stumbling Blocks? Deciphering the Rock Tokens in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.09253v1) · [PDF](https://arxiv.org/pdf/2605.09253v1) · [Formal](https://neurips.cc/virtual/2026/poster/152055) · [Code](https://github.com/YuxuanJiang1/Rock-Token)

**Task**: Analyze persistent distillation loss on current-student trajectories and compare how local loss masking affects reasoning and training cost.

**Inputs and outputs**: Math prompts produce student reasoning trajectories with teacher vocabulary targets on the same states; Rock-associated windows can be downweighted in the loss. Inference knockout masks a single token logit and is distinct from training loss masking.

**Teacher,student and feedback**: The teacher Qwen3-30B-A3B-Instruct-2507 has approximately 30B total/3B active parameters, and both it and Qwen3-4B-Instruct-2507 disable thinking. Stage 1 mixes forward-KL/CE on teacher responses, while Stage 2 uses pure reverse KL on four student rollouts per prompt, locating the actual on-policy distribution matching in Stage 2.

**Sources and annotation**: OpenThoughts3 supplies math prompts: Stage 1 generates20K teacher responses, and Stage 2 uses a separate10K-prompt slice at positions20K–30K. The500 MATH-500 trajectories support token statistics/selection, with benchmark references and rule evaluation supplying correctness rather than new human annotation.

**Training,validation and testing**: Training stages use disjoint source positions without a complete cross-benchmark near-duplicate or pretraining-contamination audit; an independent checkpoint-selection set is unspecified. Main reasoning evaluation uses 90 AIME24/25/HMMT25-Feb problems, while MATH-500/IFEval support diagnostic knockout; because detection uses MATH-500, its later diagnostics are not wholly untouched selection-free tests.

**Generalization and leakage controls**: Token sets depend on the particular tokenizer and MATH-500 diagnostic distribution; a single read-v1 model pair does not establish architectural universality. Substitute tokens can preserve function after knockout, so unchanged correctness does not prove structural uselessness, and Adam suppression is not directly verified.

**Metrics and baselines**: Reasoning Pass@1 averages five decoding runs; diagnostics compare per-token accuracy differences for 200 candidates using 10,000 bootstrap resamples and thresholds0.01/alpha 0.05. The nominal7/3 Pillars produce no individual discoveries under Bonferroni/BH; controls are full OPD and frequency/window-length-matched random masking, without interpreting decoding repeats or nominal p-values as training-seed certainty.

**Budget**: Stage 1 uses a four-H100 80GB node, batch 128, one epoch, learning rate2e-5 and length 16384; Stage 2 uses the same node with batch 4, four responses, one epoch, learning rate2e-6 and generation cap 8000. Section 4.3/Section 7 conflict on 1.7×/1.4× wall-clock speedup, Figure 5's step/prompt counts remain unresolved, and full GPU-hours/control compute matching are unknown.

**Version and dates**: First submission and read arXiv v1 are dated 2026-05-10; the abstract separately records v4 revised 2026-07-01 without mixing its science into v1. The official NeurIPS main-track event is an accepted poster in 2026-12, with proceedings publication unverified.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision ed88d18d68cdae78d4cf6c2cfafc3b481656f3cc has a 2-file selection covering Python/shell interfaces from verified immutable directory items: rock_detection/decode_rock_tokens.py, rock_detection/rock.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 20000 teacher responses (offline warm start; OpenThoughts3 prompts); 10000 prompts (on-policy training; separate source positions20K–30K); 500 student trajectories (Rock detection; MATH-500 diagnostic source); 100 token types (stable Rock core; 200 candidates separately screened for knockout); 90 math problems (main reasoning evaluation; 30 each in three benchmarks)

- [Primary paper dataset/protocol description](https://arxiv.org/abs/2605.09253v1) · Open-access primary paper; not a dataset download entry. · CC BY 4.0
- [Author Code entry](https://github.com/YuxuanJiang1/Rock-Token) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/YuxuanJiang1/Rock-Token/tree/ed88d18d68cdae78d4cf6c2cfafc3b481656f3cc) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## D-OPSD (image diffusion)

**D-OPSD: On-Policy Self-Distillation for Continuously Tuning Step-Distilled Diffusion Models**

[Paper](https://arxiv.org/abs/2605.05204v1) · [PDF](https://arxiv.org/pdf/2605.05204v1) · [Formal](https://neurips.cc/virtual/2026/poster/153949) · [Code](https://github.com/vvvvvjdy/D-OPSD) · [Project](https://vvvvvjdy.github.io/d-opsd/)

**Task**: Adapt few-step image diffusion models to concepts, styles and domains using paired image/text supervision while measuring sampling quality and prior-capability retention.

**Inputs and outputs**: The text-only student generates an image from Gaussian noise; the training teacher additionally receives target-image multimodal encoding without replacing student states with noised target images.

**Teacher,student and feedback**: Students and EMA teachers for Z-Image-Turbo 6B/FLUX.2-klein 4B start from the same backbone; the teacher supplies velocity-MSE targets on actual 4- or 8-step student trajectories with EMA0.9999. Teacher targets and propagated trajectory states are detached as specified by the algorithm, without relying on scalar preference rewards.

**Sources and annotation**: Small-data experiments use DreamBooth-style concept images and limited stylized images; 4 pairs or fewer than 10 pairs are customization examples rather than an exact total across experiments. Larger-data training uses a private 25K high-quality anime corpus, with incomplete original annotation/filtering/rights provenance; an LLM constructs four groups of novel-context prompts and Qwen3-VL-8B-Instruct supplies VLM-J scores.

**Training,validation and testing**: No independent validation split or checkpoint-selection rule is specified; small-data evaluation paraphrases training captions and tests new prompts retaining the trained concept. Larger-data FID/DINO/LPIPS and quality metrics use 2K training-set prompts, while GenEval/DPG separately use original benchmark prompts rather than prompt-enhanced variants.

**Generalization and leakage controls**: Training-prompt distances support fitting/domain adaptation rather than independent-image test generalization; novel-context prompts retain training concepts and do not establish unseen-concept transfer. No pretraining-contamination audit or complete independent judge calibration is given, and the private quality model limits external repeatability.

**Metrics and baselines**: DINO-D uses DINOv3-ViT-S-plus cosine distance, LPIPS uses VGG, CLIP-S uses DFN-CLIP-H, VLM-J rates concept consistency on 1–4, and quality/aesthetics use an internal VLM reward model. Baselines include Vanilla SFT, SFT+LoRA on distilled, DreamBooth and PSO; inference steps are shared but total training compute is not established equal, and PSO is stronger on some target-distance metrics.

**Budget**: Each small-data run uses one H800 for 1K steps, batch 4 and rank 64/alpha 128 LoRA; larger-data runs use 32 H800 GPUs for 10K steps at batch 256. Larger-data Z-Image unfreezes the full diffusion backbone while FLUX remains LoRA; complete wall time, GPU-hours and baseline sweep costs are not reported.

**Version and dates**: First submission and read arXiv v1 are dated 2026-05-06; the current abstract separately lists v3 revised 2026-05-26, whose contents do not replace this card's v1 evidence. The official NeurIPS main-track event establishes an accepted poster in 2026-12, with proceedings publication date unconfirmed.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision dd806d22b545dbcafdc549329ad7da22f080b1d0 has a 4-file selection covering Python/shell interfaces from verified immutable directory items: flux2-klein_self-distill-edit/train_dopsd.py, flux2-klein_self-distill-edit/utils.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 25000 anime images (larger-data training; private in-house corpus); 2000 training-set prompts (distance/quality evaluation; sampled from the training set, not held-out test); 4 prompt groups (novel-context concept evaluation; LLM-constructed groups; not image-count total)

- [Primary paper dataset/protocol description](https://arxiv.org/abs/2605.05204v1) · Open-access primary paper; not a dataset download entry. · arXiv.org perpetual non-exclusive license
- [Author Code entry](https://github.com/vvvvvjdy/D-OPSD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/vvvvvjdy/D-OPSD/tree/dd806d22b545dbcafdc549329ad7da22f080b1d0) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## d-OPSD (Self-future dLLM)

**Learning from the Self-future: On-policy Self-distillation for dLLMs**

[Paper](https://arxiv.org/abs/2606.18195v1) · [PDF](https://arxiv.org/pdf/2606.18195v1) · [Formal](https://neurips.cc/virtual/2026/poster/153722) · [Code](https://github.com/xingzhejun/d-opsd-code) · [Project](https://xingzhejun.github.io/publications)

**Task**: Improve mathematical reasoning and short-horizon planning in a diffusion language model using a self-teacher conditioned on student-generated future answers.

**Inputs and outputs**: A question maps to an iteratively denoised response starting fully masked; training length is 256, math evaluation256/512 and planning128/256, with 32-token blocks. Only the training teacher sees partially revealed final generated answers; the test-time student does not receive them.

**Teacher,student and feedback**: The LLaDA-8B-Instruct student samples actual trajectories; a frozen initial teacher reveals final tokens at ratio 0.25 of currently masked positions and provides full-vocabulary reverse KL on selected positions. Teacher confidence selects positions by default, with up to 8 samples per prompt and correct-only optimization; Sudoku uses score threshold 0.25 and vocabulary-contribution clipping threshold 0.05.

**Sources and annotation**: GSM8K/MATH500 provide math questions/reference scoring, while three-number Countdown and4×4 Sudoku use task ground truth/scores; the paper inherits diffu-GRPO data configurations without listing complete counts or generation seeds in the read setup. The500 questions per task belong only to self-teacher toy verification, not the total training corpus; future answers are sampled by the student then correctness-filtered.

**Training,validation and testing**: Evaluation every25 updates before 501 selects the best score without an explicitly independent model-selection set; standard GSM8K/MATH500 names do not establish actual train/validation/test indices. Toy verification samples500 training questions per task and clears revealed tokens at each new block to prevent direct answer leakage, which is not a complete training decontamination audit.

**Generalization and leakage controls**: Correctness filtering after student sampling changes the training distribution, so not all unconditional on-policy trajectories are used; teacher future context is training privilege rather than student test information. Pretraining overlap/cross-task near-duplicates are unverified, and improved toy reconstruction at larger reveal ratios does not independently demonstrate newly transferred knowledge.

**Metrics and baselines**: Table 1 reports task scores by response length; the precise partial-credit Sudoku score is not closed in the read v1, so it is not labeled whole-board success. Diffu-GRPO/SFT scores and Table 2 update counts come from their source paper, while VRPO/d3LLM/base models are reevaluated from public checkpoints; comparisons retain these provenance, length and best-checkpoint conditions.

**Budget**: Distillation uses four NVIDIA GPUs of unspecified type, TRL/AdamW, learning rate5e-6 and LoRA rank 128/alpha 64; the RLVR curve reproduction uses eight GPUs. Main-table training runs up to 500 steps, with up to 8 correctness-seeking samples and teacher passes across denoising steps contributing cost; no unified wall time/GPU-hours support converting update savings into equal-budget speedup.

**Version and dates**: First submission and read arXiv v1 are dated 2026-06-16; the abstract now lists v3 revised 2026-11-28, without substituting its contents for v1. The official NeurIPS main-track event establishes an accepted poster in 2026-12, not a confirmed proceedings publication date.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision a3870ada165dc1677cd46264dd1a3a1075e68fc3 has a 3-file selection covering GRPO trainer and GSM launcher; 1 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 500 questions per task (toy verification; sampled from task training sets; not total training count); 256 tokens (training response length; block length32; denoising steps128); 8 maximum samples per prompt (correctness-seeking rollout; stop at a correct answer or sampling limit)

- [Primary paper dataset/protocol description](https://arxiv.org/abs/2606.18195v1) · Open-access primary paper; not a dataset download entry. · CC BY 4.0
- [Author Code entry](https://github.com/xingzhejun/d-opsd-code) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/xingzhejun/d-opsd-code/tree/a3870ada165dc1677cd46264dd1a3a1075e68fc3) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## MPOPD

**Proposing Better Rollouts for On-Policy Distillation**

[Paper](https://arxiv.org/abs/2610.36477v2) · [PDF](https://arxiv.org/pdf/2610.36477v2) · [Formal](https://neurips.cc/virtual/2026/poster/155190) · [Code](https://github.com/csr16/MPOPD)

**Task**: Distil mathematical, knowledge and medical reasoning while controlling the rollout distribution.

**Inputs and outputs**: A question produces a reasoning response and final answer; sampled proposal prefixes receive token-distribution teacher supervision.

**Teacher,student and feedback**: Qwen3-4B-Instruct-2507 supervises Qwen3-1.7B/4B-Base; a separate full proposal model samples trajectories and is reset from the current student each round. The teacher only scores sampled tokens and supplies the top-16 distribution target.

**Sources and annotation**: Use full training splits of DAPO-Math-17K and ARPO-10k,plus a5K M23K subset; exact retained counts of the two full splits are not enumerated. Teacher probabilities are model-generated targets rather than new human process annotations.

**Training,validation and testing**: MMLU-Pro few-shot exemplars come from validation; ARC-Challenge and MMLU-Pro each randomly sample500 test questions,while GPQA-Diamond uses its full test set. Separate validation checkpoint selection, sampling seeds and explicit training/test decontamination are unspecified.

**Generalization and leakage controls**: Proposal sampling changes visited states; prefix-ratio clipping at5 trades correction against stability. Later Qwen3-30B-A3B-to-4B/8B experiments use two epochs and are separate from the main4B-teacher protocol; medical benchmark transfer is not clinical deployment validation.

**Metrics and baselines**: Compare OPD,ExOPD,EOPD and VETO using final-answer accuracy and generated length. Mathematics uses32 samples except OlympiadBench8,knowledge8 and medical deterministic1; Table1's improvement column uses the best baseline in each row,not always OPD.

**Budget**: Two GH200 GPUs,one rollout per prompt,temperature0.8/top-p1,prompt2048/response4096,learning rate3e-6/weight decay0.1. AppendixTable5 batches are256 math/knowledge and128 medical,whereas the main text says128 for knowledge; total main steps/epochs and complete teacher-query cost are unreported.

**Version and dates**: First arXiv submission2026-10-27; readv2 revised2026-10-28. Official NeurIPS2026 accepted poster establishes December2026 conference identity; proceedings publication date is unconfirmed.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision dd2fc38682a8e36f9e412b990d7f058f61e44705 has a 5-file selection covering PPO loss algorithms and Ray trainer; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 5000 training examples (medical subset; From M23K; not the whole named corpus.); 500 test questions per benchmark (knowledge evaluation; ARC-Challenge and MMLU-Pro; GPQA-Diamond uses its full test set.); 16 benchmarks (main evaluation; 8 mathematics,3 knowledge and5 medical tasks.)

- [Read arXiv article](https://arxiv.org/abs/2610.36477v2) · Public article reader · CC-BY-4.0
- [Author code entry](https://github.com/csr16/MPOPD) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/csr16/MPOPD/tree/dd2fc38682a8e36f9e412b990d7f058f61e44705) · Immutable commit;bounded source selection · MIT;component-specific scope


## Rethinking OPSD

**Rethinking On-Policy Self-Distillation for Thinking Models**

[Paper](https://arxiv.org/abs/2607.05184v2) · [PDF](https://arxiv.org/pdf/2607.05184v2) · [Formal](https://neurips.cc/virtual/2026/poster/152392) · [Code](https://github.com/princeton-pli/rethinking-opsd-for-thinking-models)

**Task**: Diagnose privileged self-distillation failures in mathematical thinking models and compare instruction-style controls.

**Inputs and outputs**: A math or Countdown problem yields reasoning plus an answer; only the teacher receives the full solution or final-answer suffix.

**Teacher,student and feedback**: The self-teacher is a frozen initial-checkpoint copy with synchronization disabled; generalized JSD mixture0.5 acts on student-sampled completion tokens. A separate Qwen3-8B teacher supplies ordinary/privileged OPD controls for a1.7B thinking student.

**Sources and annotation**: OpenThoughts cleaning removes system turns and solution delimiters,normalizes thinking delimiters and retains reference solutions as privileged targets. Countdown uses datapoint_input_text as prompt and response_suffix as teacher context; these targets are not available to students at deployment.

**Training,validation and testing**: Countdown reserves500 examples; competition tests contain30 problems each. Main OpenThoughts uses15K,while the thinking-on/off control explicitly uses30K; independent validation selection and benchmark contamination auditing are not established.

**Generalization and leakage controls**: Gold solutions are intentionally teacher-only training privilege. Training/evaluation length mismatch is controlled but not eliminated: unprivileged OPD helps under the same4096-token training cap,and compute limits prevent matched32K–38K training.

**Metrics and baselines**: avg@16 is mean per-sample correctness,not any-of16 success; unbiased pass@k and coverage are reported separately. Bootstrap intervals pool problem variation and replicated runs; OLMo's negative average does not have a confidence interval excluding zero,while revision words remain imperfect lexical proxies.

**Budget**: One epoch,batch64,one completion,temperature1/top-p1,seed42 default,FSDP,bf16; eight H10080GBs use5e-6 learning rate except Qwen3-8B2e-6. Prompt cap25000 and response cap4096 differ from evaluation38912; Qwen/OLMo thinking evaluation uses0.6/0.95 and instruction Qwen0.7/0.8.

**Version and dates**: First arXiv submission2026-07-06; readv2 revised2026-11-06. NeurIPS2026 official accepted poster establishes December2026 conference identity; proceedings publication remains unconfirmed.

**Licences and access**: Article, dataset and model terms follow their official entries. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

**Scale and units**: 29439 cleaned rows (OpenThoughts source pool; Not the main training count.); 15000 training examples per domain (OpenThoughts or Countdown; Separate training regimes.); 500 held-out examples (Countdown evaluation; Disjoint from the selected15K training examples.); 30 problems per benchmark (AIME24/AIME25/HMMT25; 16 samples per problem;480 generated rows per benchmark.); 3 training seeds (robustness; 42,43,44;five thinking models produce15 runs.)

- [Read paper](https://arxiv.org/abs/2607.05184v2) · Public article reader · CC-BY-4.0
- [Author organization code entry](https://github.com/princeton-pli/rethinking-opsd-for-thinking-models) · Author project entry;scientific statements use the linked paper version · Code licence scope unestablished
- [Derived mathematics source](https://huggingface.co/datasets/Ashkchamp/Openthoughts_math_filtered_30K) · Paper-cited entry; no dataset files accessed. · No explicit metadata licence at authors' access time
- [Countdown source](https://huggingface.co/datasets/jasonrqh/Countdown-CoT-20k) · Paper-cited entry; no dataset files accessed. · MIT as reported by authors


## GRGC

**Revisiting On-policy Adversarial Black-Box Distillation: Calibrating Groupwise Reward Geometry for Effective Advantage Construction**

[Paper](https://arxiv.org/abs/2609.39757v1) · [PDF](https://arxiv.org/pdf/2609.39757v1) · [Formal](https://neurips.cc/virtual/2026/poster/155928) · [Code](https://github.com/2018cx/GRGC)

**Task**: Transfer black-box teacher response behavior through an online adversarial critic and grouped student policy optimization.

**Inputs and outputs**: For each prompt,a stored teacher answer and eight student-generated answers produce sequence scores;the student ultimately generates an assistant response from the prompt alone.

**Teacher,student and feedback**: GPT-5-Chat and thinking-enabled Doubao-Seed-2.0 provide offline text only. A student-initialized critic with a reward head learns teacher-versus-student Bradley–Terry discrimination plus Gaussian group calibration; transformed student sequence scores drive GRPO,not teacher-token KL.

**Sources and annotation**: LMSYS-Chat-1M is a source inventory;experiments reuse a GAD-preprocessed subset and MiniLLM-processed human-authored Dolly data. Teacher answers are API-generated supervision,and human-evaluation claims in the appendix do not convert model-judge outputs into human labels.

**Training,validation and testing**: LMSYS has a479-example held-out test;Dolly,SelfInst and Vicuna probe other distributions. Exact retained training sample counts,separate validation/checkpoint rules and benchmark/pretraining overlap checks are unspecified in the inspected settings.

**Generalization and leakage controls**: Stored teacher answers are compared to newly generated student answers for the same prompt;only the student group enters within-prompt policy advantages. Geometry regularization preserves critic-induced ordering rather than validating the teacher's factual or safety correctness; OOD judge preference is not deployment reliability.

**Metrics and baselines**: Qwen2.5-72B generates reference answers and scores student/reference outputs;the reported score is100 times StudentScore/(StudentScore+RefScore). Win rate counts strictly higher student scores over all prompts,so ties are not wins; greedy generation and judge identity remain distinct from training rewards and task accuracy.

**Budget**: Main training uses one warmup plus one adversarial epoch,batch128,learning rate1e-6,group8,temperature0.8,KL weight0.001,OT weight0.01 and power1.5 on eight A100s. Prompt/response caps are2048/1536,with Doubao teacher responses2048; the0.06–0.11% module overhead excludes the absolute SeqKD and teacher-generation comparison.

**Version and dates**: arXiv first and readv1 date2026-09-30. Official NeurIPS2026 accepted poster confirms the December2026 conference;proceedings publication remains unconfirmed. Read PDF/HTML authors place Wengang Zhou before Yuze Wu;metadata and official lists reverse that pair.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 43b6f772e70849316b6597e431c95ab3b2ccf418 has a 4-file selection covering model-service and container launchers; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 479 held-out prompts (in-distribution LMSYS test; The training subset count is not stated.); 500 prompts (DollyEval; Evaluation,not the training corpus size.); 242 instructions (SelfInst evaluation; User-oriented OOD prompts.); 80 queries (VicunaEval evaluation; Complex open-ended queries.); 8 student responses per prompt (adversarial group; Compared against a teacher response.); 1500 optimization steps (reward-geometry diagnostic run; Three500-step stages,each64000 prompt groups;not an asserted universal main-run budget.)

- [Read paper](https://arxiv.org/abs/2609.39757v1) · Public article reader · arXiv perpetual non-exclusive distribution permission; no general reuse licence established
- [Author code entry](https://github.com/2018cx/GRGC) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/2018cx/GRGC/tree/43b6f772e70849316b6597e431c95ab3b2ccf418) · Immutable commit;bounded source selection · MIT;component-specific scope


## SEAD

**SEAD: Competence-Aware On-Policy Distillation via Entropy-Guided Supervision**

[Paper](https://arxiv.org/abs/2606.28562v1) · [PDF](https://arxiv.org/pdf/2606.28562v1) · [Formal](https://neurips.cc/virtual/2026/poster/155569)

**Task**: Improve mathematical reasoning by adapting dense teacher distributional supervision on student-generated prefixes.

**Inputs and outputs**: A math prompt produces an autoregressive reasoning response and answer. Frozen-teacher logits on the same student prefixes provide per-token FKL/RKL targets, while answer correctness from initial-student rollouts supplies prompt difficulty.

**Teacher,student and feedback**: OLMo7B student receives OLMo32B teacher scores; a separate Nemotron8B/49B pair tests another family. Joint entropy partitions tokens and controls divergence allocation, with no claim that the teacher is uniformly correct or that low entropy by itself proves valid reasoning.

**Sources and annotation**: The authors report a rigorously deduplicated DAPO-Math-17K version but do not enumerate retained membership, exact size or deduplication procedure. Initial difficulty is1−empirical pass rate from eight student rollouts, so the curriculum uses correctness labels rather than purely unsupervised entropy.

**Training,validation and testing**: Training uses DAPO prompts and evaluation uses six named mathematical benchmarks; no independent validation split or checkpoint-selection rule is established. Main text samples uniformly from a competence-eligible set, whereas AppendixB.2 sorts static difficulty with Gaussian tie noise0.02 and trains once without replacement; these protocols remain separately identified.

**Generalization and leakage controls**: The paper's deduplication claim does not document evaluation-overlap or pretraining-contamination controls. Static initial difficulty may drift during training, and the theoretical competence/monotonicity assumptions are not a measured guarantee for every task.

**Metrics and baselines**: MATH-500/Minerva/Olympiad use greedy Pass@1; AMC23/AIME24/25 are labelled Pass@32 but defined as average per-sample success over32 trajectories. Keep that literal definition rather than assuming at-least-one pass@32; comparisons include OPD RKLk1, OPSD, GRPO and the2^3 component ablation.

**Budget**: AppendixB.2 reports batch96, one rollout, one update, clip0.2, temperature0.7, maximum16,384 tokens and peak learning rate5e-9 over one epoch. Four eight-H100-80GB nodes are used; eight pre-training rollouts per prompt add difficulty-estimation work, with no complete wall-clock/GPU-hour budget.

**Version and dates**: The read arXiv2606.28562v1 is dated26 June2026. NeurIPS2026 main-track acceptance and December scheduling are separate from the unknown proceedings publication date; read and formal first-author spellings remain source-specific.

**Licences and access**: The paper uses an arXiv non-exclusive distribution licence. Table4 reports Apache-2.0 for OLMo/DAPO/verl, provider-specific Nemotron terms and competition/provider benchmark terms; these author-reported notices do not establish licences for unpublished code or independent asset access.

**Scale and units**: 96 prompts per batch (training; One rollout each); 8 rollouts per prompt (pretraining difficulty estimation; Scored by answer correctness, additional to training rollouts); 16384 tokens (response limit; Training generation); 32 H100-80GB GPUs (hardware; Four nodes with eight GPUs each); 1 epoch (training horizon; Static easy-to-hard single pass without replacement)

- [Versioned primary paper and asset descriptions](https://arxiv.org/abs/2606.28562v1) · Open HTML/PDF; not a dataset portal · arXiv non-exclusive distribution licence for paper

## VC-OPD

**VC-OPD: Visual Counterfactual On-Policy Distillation for Grounded Vision-Language Reasoning**

[Paper](https://arxiv.org/abs/2610.14939v1) · [PDF](https://arxiv.org/pdf/2610.14939v1) · [Formal](https://neurips.cc/virtual/2026/poster/152275)

**Task**: Ground vision-language reasoning by reallocating teacher supervision toward image-dependent response tokens.

**Inputs and outputs**: An image/question produces a tagged reasoning response with boxed answer. Both teacher branches score the same student-generated prefixes; the corrupted image changes a weighting estimate rather than the factual distillation target.

**Teacher,student and feedback**: Larger Qwen2.5-VL teachers guide3B/7B students; warm-start uses only teacher responses whose extracted answer matches ground truth. The factual teacher/student log ratio supplies direction, while the factual/counterfactual teacher gap supplies nonnegative soft weights; sign preservation is a local advantage statement, not a guarantee for every shared-parameter token probability.

**Sources and annotation**: ViRL39K is described as approximately39K verifiable visual-language reasoning examples; upstream annotation provenance and release licence are not verified here. Warm-start filters by ground-truth correctness, and a separate human-grounded-token diagnostic is reported, without independently auditing that annotation process.

**Training,validation and testing**: Both stages reuse the training prompts; the retained correctness-filtered warm-start count and exact train/validation partition are unspecified. Evaluation uses seven named benchmarks, with no established independent checkpoint-selection split or documented train/evaluation overlap audit.

**Generalization and leakage controls**: The counterfactual gap is a visual-dependence proxy rather than a causal effect; visual invariance may underweight important logical tokens. Cross-backbone tests and mismatched-image negative results bound generalization, while pretraining contamination and held-out selection remain unknown.

**Metrics and baselines**: Main scores are answer-extraction exact-match accuracy in the stated @8 setting and an unweighted seven-benchmark mean; the source does not make the aggregation precise enough to equate it with pass@8. Compare GRPO/PAPO/RKL and component ablations; Table1 percentage deltas are relative (2.23 points corresponds to4.78% for7B→3B), while time-to-accuracy targets are separate.

**Budget**: Warm-start uses AdamW lr1e-6 and batch256. StageII uses response/prompt limits8192/4096, temperature/top-p1.0, TP2 and200 steps; GRPO/VC-OPD respectively use lr1e-6/5e-6 and rollout batch5/1 on four A800s, so the comparison does not isolate only the loss.

**Version and dates**: Read arXiv2610.14939v1 is dated10 October2026. NeurIPS2026 official main-track acceptance is separately verified; the PDF's conference footer does not establish proceedings publication.

**Licences and access**: The paper is CC BY4.0. No author code release URL, immutable snapshot or verified data/model licence is identified; public benchmark use and an article licence do not establish redistribution rights.

**Scale and units**: 39000 examples (approximately) (training source; ViRL39K; retained warm-start count unknown); 200 optimization steps (stage-II budget; GRPO/RKL/VC-OPD comparison); 4 A800 GPUs (hardware; Reported main experiments); 256 examples per batch (warm-start; Correct teacher responses only); 60 percent image patches (counterfactual construction; Default patch dropout)

- [Primary paper's dataset and protocol description](https://arxiv.org/abs/2610.14939v1) · Open HTML/PDF; not a dataset portal · CC BY4.0 for paper; asset terms separate

## LGR / Supervision Fidelity Decay

**Your Teacher Can’t Help You Here: Combating Supervision Fidelity Decay in On-Policy Distillation**

[Paper](https://arxiv.org/abs/2605.30833v1) · [PDF](https://arxiv.org/pdf/2605.30833v1) · [Formal](https://neurips.cc/virtual/2026/poster/154216) · [Code](https://github.com/zui-jiang/LGR)

**Task**: Distill long mathematical/code reasoning while probing teacher supervision reliability on student prefixes.

**Inputs and outputs**: A prompt produces a student reasoning/code response. The teacher scores the sampled prefixes and candidate next tokens; the lookahead signal is the teacher's peak next-token probability after a candidate, distinct from its probability assigned to the student's sampled current token.

**Teacher,student and feedback**: Teacher logits provide both local reverse-KL feedback and group-relative lookahead confidence on student trajectories. The proof's random variable Z=log P(x_t), x_t sampled from the student and P the teacher, must not be confused with log(max_v P(v)); the latter has a valid vocabulary-size lower bound, while the former needs an additional probability floor for the stated range argument.

**Sources and annotation**: The paper names Polaris for mathematics and DeepScaler code for code training, without establishing exact retained membership, annotation provenance or asset licences in the inspected setup. Evaluation uses competition answers and LiveCodeBenchv6 correctness, with eight responses per problem.

**Training,validation and testing**: No exact training/validation sizes, explicit deduplication audit, checkpoint-selection rule or random-seed count is established. GRPO uses public DeepScaler1.5B and SkyWork-OR1-Math7B RL-trained checkpoints rather than matched300-step retraining; those comparisons differ in data and compute history.

**Generalization and leakage controls**: Long-generation ablations and the short3k negative result delimit the benefit; fully trained Qwen3 reasoning students also become unstable, so the chosen R1-Distill initialization is a material condition. Teacher pretraining/benchmark contamination and evaluation-based configuration selection are not ruled out; formal monotonic-drift/sharpening claims require more assumptions than the displayed proof supplies.

**Metrics and baselines**: Six benchmarks report mean@8 and pass@8 separately, with math39k/code36k maximum generation length and temperature1. Compare OPD9k, top-k variants, JSD and REOPOLD; the latter uses staleness1 here instead of its original4, and the renamed configuration is not silently treated as the original baseline.

**Budget**: Table4 uses300 updates, batch128, one rollout, AdamW and lr1e-5/3e-6 for1.5B/7B on32 H20 GPUs. Entropy-gated lookahead defaults K8/tau0.2/gamma1 and eight attention segments; AppendixE's~970× arithmetic versus naive candidate prefills is a model of that subroutine, without measured total training wall-clock savings.

**Version and dates**: The reused raw main PDF is arXiv2605.30833v1 dated29 May2026. Official NeurIPS2026 acceptance and December meeting scheduling are separate from the unknown proceedings publication date; read/formal bylines are retained independently.

**Licences and access**: README states MIT for root orchestration,Apache-2.0 for Slime/SGLang and separate third-party terms;the full LICENSE files are outside this selection. Author fixedcommit and selected source are verified;full environment,data/model permissions and reproduction require separate review.

**Scale and units**: 300 training updates (training; Both student configurations, Table4); 128 prompts per batch (training; One rollout per prompt); 32 H20 GPUs (hardware; Four nodes of eight GPUs); 8 responses per problem (evaluation; Mean@8 versus at-least-one pass@8); 39000 tokens (math evaluation limit; Code limit36000); 8 candidate tokens (lookahead default; Distinct from the separate union-top10+top10 objective); 8 tree-attention segments (memory budget; Practical segmentation, not one complete unsegmented pass)

- [Versioned primary paper and training-data description](https://arxiv.org/abs/2605.30833v1) · Open paper; local main PDF reused, not a dataset portal · CC BY4.0 as shown by primary arXiv HTML
- [Author-linked LGR code](https://github.com/zui-jiang/LGR) · Fixedcommit selected source inspected;full repository/environment unestablished · Selected file-header/README scope;full licence text unselected
- [Selected author revision](https://github.com/zui-jiang/LGR/tree/6c75a64485b9cfc0b008de9fdc1e103550486ed4) · Immutable revision;selected files only · README states MIT for root orchestration,Apache-2.0 for Slime/SGLang and separate third-party terms;the full LICENSE files are outside this selection.


## SSPO

**Beyond Outcome Rewards: Step-Level Self-Distilled Policy Optimization for Deep Search Agents**

[Paper](https://arxiv.org/abs/2608.12764v1) · [PDF](https://arxiv.org/pdf/2608.12764v1) · [Formal](https://neurips.cc/virtual/2026/poster/154780) · [Code](https://github.com/hkust-nlp/SSPO)

**Task**: Improve multi-step web-search agents using self-teacher-derived step credit within outcome-reward GRPO.

**Inputs and outputs**: An English question generates alternating Thought/Action tool calls and observations until a final answer or100-step limit; context may reach128K. A teacher-forced copy scores the same complete student step under privileged evidence, and observation tokens are excluded from loss.

**Teacher,student and feedback**: The teacher copy is refreshed every50 steps; evidence anchors and the student's incorrect answer augment only the teacher prompt on incorrect trajectories. Stop-gradient joint step likelihood ratios create positive upper-capped advantage weights, preserving the scalar advantage sign; correct trajectories still receive ordinary GRPO updates, not zero training.

**Sources and annotation**: Cold-start trajectories are generated by GPT-OSS-120B and filtered for correct answers/tool validity. DeepSeek-V3.2 generates evidence anchors supporting ground-truth QA answers; source URLs are checked by Jina for access/title matches, then invalid anchors and their QA pairs are removed, which is not a semantic correctness audit.

**Training,validation and testing**: The initial approximately6000 DeepForge QA pairs are sampled with difficulty ratio1.5:3.5:3.5:1.5; the post-filter retained count is unknown. BrowseComp, text-only GAIA and FRAMES are reported; BC-Sub/FRAMES-Sub are used for curves and BC-Sub50-step ablations, but their exact memberships, independent validation selection and train/evaluation overlap are not established.

**Generalization and leakage controls**: Anchor construction uses ground truth and external LLM/search tools; only the teacher receives privileged context, but pretraining contamination, evidence leakage and upstream QA duplication remain unresolved. Live web state/tool behavior and an LLM correctness judge also limit exact replay; English8B evidence does not establish broader multilingual/model-scale transfer.

**Metrics and baselines**: Table3 reports benchmark accuracy and average search turns, while external agents use their own published setups. Controlled comparisons include the same scaffold's cold-start/GRPO/SSPO and separate50-step BC-Sub direct-OPSD, token-weighting and privileged-input ablations;100 versus200 update claims do not establish a2× wall-clock saving.

**Budget**: Cold-start uses1000 updates, batch32 and lr1e-5; on-policy uses batch64, eight rollouts and lr1e-6, teacher refresh50, cap1.2, max128K context and100 steps. Two eight-accelerator nodes are reported with140GB memory wording but unspecified device type; Table9 assigns6.5% of step time to teacher logP, whereas text says approximately5%, with data/API construction costs unquantified.

**Version and dates**: Read arXiv2608.12764v1 is dated13 August2026. NeurIPS2026 main-track acceptance and December meeting scheduling do not establish proceedings publication.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 64b37a31976ac63341532cae4d7468e0d9f76b2b has a 5-file selection covering Python/shell interfaces from verified immutable directory items: rl/agent_trainer.py, rl/agent_zero_var_trainer.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 4000 trajectories (approximately) (cold-start data; Correct English traces without obvious tool errors); 6000 QA pairs (approximately) (on-policy data; DeepForge; final count after invalid-anchor filtering unspecified); 1000 SFT updates (cold-start budget; Batch32, learning rate1e-5); 100 training steps (main SSPO budget; GRPO100 and GRPO200 compared separately); 64 questions per batch (on-policy optimization; Eight rollouts per question); 128 K context tokens (context limit; 100 agent steps maximum); 16 accelerators (hardware; Two eight-accelerator nodes; model unspecified); 5.24 anchors per question (annotation statistics; Mean number reported; most4–6); 512 incorrect trajectories (diagnostic sample; Table5 rescoring, not training size)

- [Versioned primary paper and search-data protocol](https://arxiv.org/abs/2608.12764v1) · Open HTML/PDF; not a dataset portal · CC BY4.0 for paper
- [Author-linked SSPO code](https://github.com/hkust-nlp/SSPO) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/hkust-nlp/SSPO/tree/64b37a31976ac63341532cae4d7468e0d9f76b2b) · Immutable commit;bounded source selection · MIT;component-specific scope


## RLRT

**Rebellious Student: Reversing Teacher Signals for Reasoning Exploration with Self-Distilled RLVR**

[Paper](https://arxiv.org/abs/2605.10781v1) · [PDF](https://arxiv.org/pdf/2605.10781v1) · [Formal](https://neurips.cc/virtual/2026/poster/150786) · [Code](https://github.com/beanie00/self-distillation-analysis)

**Task**: Reasoning exploration with reversed privileged-teacher credit on correct student rollouts.

**Inputs and outputs**: A mathematics problem yields a reasoning trace and answer; binary answer verification gates teacher-derived token reweighting.

**Teacher,student and feedback**: A single model supplies original-context student probabilities and correct-rollout-conditioned teacher probabilities on the same student prefix. The detached log-ratio shapes advantage magnitude only on correct responses; it does not make failed responses imitate the teacher.

**Sources and annotation**: DAPO problems and answer verification supply outcome labels; a successful rollout supplies privileged teacher context without external reference-solution annotation for RLRT. Teacher divergence is a credit proxy,not a human annotation that each divergent token is valid.

**Training,validation and testing**: DAPO is training; AIME24/25/26,HMMT26,AMC23 and MATH500 are reported evaluation benchmarks. The100-problem reflection intervention draws from training; an independent validation selection split, explicit decontamination and training-seed replication are unestablished.

**Generalization and leakage controls**: The teacher sees a correct rollout hidden from the original-context student,while evaluation uses the unprivileged prompt. Successful-answer gating prevents the observed all-response reversal collapse but does not rule out verifier errors or pretraining benchmark exposure.

**Metrics and baselines**: avg@16 averages sampled correctness; pass@16 counts coverage separately. Main evaluation uses temperature0.7/top-p0.8/top-k20/cap38912; the256-response AIME pass@k diagnostic uses an unbiased estimator and must not be treated as the main sampling budget.

**Budget**: Two B200 GPUs; batch256/mini128,8 rollouts,AdamW learning rate1e-6,warmup10,weight decay0.01,train temperature1,prompt2048/response20480,policy clip0.2/0.28. Mixing starts0.5; RLRT clip is1.0 Base,0.5 Instruct,0.2 thinking-checkpoint,with no mixing decay for Base and30-step decay otherwise; baseline advantage std normalization and learning rates differ.

**Version and dates**: First and read arXivv1 date2026-05-11. Official NeurIPS2026 accepted poster confirms the December2026 conference identity; proceedings publication date remains unconfirmed.

**Licences and access**: The core_algos.py header states Apache-2.0;the full repository LICENSE is outside this selection and other components retain their own terms. Author fixedcommit and selected source are verified;full environment,data/model permissions and reproduction require separate review.

**Scale and units**: 17000 problems nominally (training corpus; DAPO-Math-17K; exact retained count not enumerated.); 8 rollouts per prompt (training group; Question batch256; mini-batch128.); 100 training problems (reflection-injection diagnostic; Eight rollouts each; not a new held-out benchmark.); 256 responses per problem (coverage diagnostic; AIME24 and AIME26 pass@k sweep; separate from main16-sample evaluation.); 2 B200 GPUs (training hardware; Approximate per-run days differ by checkpoint.)

- [Read arXiv paper](https://arxiv.org/abs/2605.10781v1) · Public primary article reader · arXiv perpetual non-exclusive distribution permission; general reuse licence unestablished
- [Author-listed shared code entry](https://github.com/beanie00/self-distillation-analysis) · Fixedcommit selected source inspected;full repository/environment unestablished · Selected file-header/README scope;full licence text unselected
- [Selected author revision](https://github.com/beanie00/self-distillation-analysis/tree/f067e2a80923c02f7385006c6020a5eef3eab9c5) · Immutable revision;selected files only · The core_algos.py header states Apache-2.0;the full repository LICENSE is outside this selection and other components retain their own terms.


## SaT

**Solver-as-Teacher: Solver-Guided On-Policy Post-Training Framework for PDE Foundation Models**

[Paper](https://arxiv.org/abs/2611.37497v1) · [PDF](https://arxiv.org/pdf/2611.37497v1) · [Formal](https://neurips.cc/virtual/2026/poster/151443) · [Code](https://github.com/tum-pbs/Solver-as-Teacher)

**Task**: Post-train autoregressive PDE foundation models to reduce compounding errors in continuous-state dynamics.

**Inputs and outputs**: An initial discretized scalar or velocity field is mapped to successive predicted fields. Exponax advances each student-visited state into dense numerical targets; reference trajectories optionally provide anchors.

**Teacher,student and feedback**: Six small pretrained PDE backbones receive black-box solver targets, with no solver gradient. Neural-teacher OPD instead uses a separately adapted PDE-L 518M or P3D-L 181M teacher; teacher preparation is additional to student training.

**Sources and annotation**: Two-dimensional trajectories originate in APEBench; the authors generate 3D data with Exponax from independent random Fourier initial conditions with wavenumber cutoff 5. These are numerical solver labels rather than human annotations; KF and KS warm-up transients are discarded under task-specific rules.

**Training,validation and testing**: All 50 training trajectories per task are used. Held-out 200-step trajectories provide 30-step RMSE for the plateau scheduler and 10-step RMSE for checkpoint selection; final 50-step metrics use their first five trajectories, with no separately named validation split. OOD sets contain 10 trajectories of 200 steps each and shifted physical parameters.

**Generalization and leakage controls**: Random initial conditions separate training and held-out trajectories, but the held-out pool is used for model selection and final reporting. Grid-search retention of the best run per model/task/method further conditions the scores; pretrained-data contamination controls are not documented.

**Metrics and baselines**: Primary RMSE, Sobolev H1 error and normalized energy-spectrum error measure 50-step rollouts; cross-model standard deviations are across architectures, not retraining seeds. Baselines are SFT, larger-neural-teacher OPD, PITA in 2D, and reference-only SaT-1, with equal-time/FLOP controls in Appendix A.2.

**Budget**: Standard single-A100 training uses AdamW at 1e-3, bf16, batch 12 in 2D or 6 in 3D with accumulation 1/2/4/8, 80/40 SFT warm-up epochs and 320/160 main epochs. Branch lookahead is 5 with gamma and lambda 0.9; KS3D SaT-0 takes approximately 3.1–5.9 hours, while neural OPD totals approximately 33–37 hours including about 14.5 hours of teacher preparation.

**Version and dates**: The read HTML identifies arXiv 2611.37497v1, 27 November 2026, with Hao Wei, Shangzhe Li and Nils Thuerey in that order. Official NeurIPS 2026 main-track acceptance is distinct from an unestablished proceedings publication date.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 6aa6d73d35a66da74034839460e76b0acc80fa7a has a 4-file selection covering Kolmogorov evaluation entry; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 7 PDE tasks (main evaluation; Three 2D and four 3D tasks); 24 model–task pairs (main evaluation; Four backbones per 2D task; three per 3D task); 50 trajectories per task (training; Each trajectory contains 50 time steps); 5 held-out trajectories (reported evaluation; First five held-out trajectories; 50-step autoregressive rollouts); 10 trajectories per OOD task (test-only generation; Each contains 200 steps; first five used for reported 50-step metrics); 1 NVIDIA A100 GPU (standard run hardware; Standard grid; separate equal-budget experiment uses A40 GPUs)

- [Versioned primary paper and dataset description](https://arxiv.org/abs/2611.37497v1) · Open HTML/PDF; not a dataset portal · CC BY 4.0 for paper
- [Solver-as-Teacher author repository](https://github.com/tum-pbs/Solver-as-Teacher) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/tum-pbs/Solver-as-Teacher/tree/6aa6d73d35a66da74034839460e76b0acc80fa7a) · Immutable commit;bounded source selection · MIT;component-specific scope


## CoPD

**Co-Evolving Policy Distillation**

[Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1) · [Formal](https://neurips.cc/virtual/2026/poster/152206)

**Task**: Consolidate complementary text, image and video reasoning abilities through jointly evolving expert policies.

**Inputs and outputs**: Text or multimodal questions produce reasoning traces and answers. Each receiving branch samples its own traces on another domain, and the domain teacher evaluates those tokens at their actual student prefixes.

**Teacher,student and feedback**: Branches share the Qwen3-VL-4B-Instruct initialization; capability-specific verifiable rewards drive native GRPO. Cross-branch feedback is Equation 8's teacher-minus-student sampled-token log probability, not merely a reference-KL regularizer; branch teachers are updated during alternating cycles.

**Sources and annotation**: Polaris text data are filtered from DeepScaleR-Preview and AReal-boba; image data have verifiable answers. Video data combine OneThinker, VideoChat-R1 and Video-R1 and use Qwen3-8B-VL pass rates to remove always-solved and never-solved samples, so model-based difficulty selection is part of construction.

**Training,validation and testing**: Training sources and named evaluation benchmarks are distinguished, but exact membership, independent validation allocation, checkpoint selection and evaluation sample counts are not specified in the inspected experimental section. Filtering the video training source does not establish test-set deduplication.

**Generalization and leakage controls**: The paper does not document benchmark-overlap or pretrained-data contamination controls. Shared initialization and online mutual supervision constrain the setting; top-k overlap is an empirical behavioral indicator, not evidence that transferred knowledge is always correct.

**Metrics and baselines**: Accuracy (%) is averaged within image/text/video groups and then reported as overall performance. Baselines include independent experts, mixed RLVR, directional static OPD and three-domain multi-teacher OPD; Table 2's CoPD video average 59.21 is below MOPD 59.62 despite higher overall 58.12.

**Budget**: Learning rate is 1e-6, rollout batch 256 with eight completions each at temperature 1.0, and asymmetric clip bounds 0.2/0.28; input/output each allow 16,384 tokens. Section 4.1 and Table 1 give differing step-equivalence descriptions, so total steps, teacher queries, hardware, GPU-hours and exact equal-compute status remain unknown.

**Version and dates**: The read HTML is arXiv 2604.27083v1 dated 29 April 2026; its ten ordered authors match the official program. NeurIPS main-track acceptance does not establish proceedings publication.

**Licences and access**: The primary paper is CC BY 4.0. No CoPD-specific author repository or code licence was established; named upstream frameworks, training datasets and base models retain their own terms, which the paper licence does not replace.

**Scale and units**: 53000 text samples (training source; Polaris-Dataset-53K named collection; exact used membership not enumerated); 123000 image samples (training source; MMFineReason-123K named collection); 40000 video samples (optional third-branch training; Retained after excluding pass rate 0% or 100%); 256 prompts per rollout batch (training; Eight sampled rollouts per prompt); 16384 tokens (length limit; Maximum input and maximum output separately)

- [Versioned primary paper and dataset descriptions](https://arxiv.org/abs/2604.27083v1) · Open HTML/PDF; not a dataset portal · CC BY 4.0 for paper

## GDMD

**GDMD: Guiding Distribution Matching Distillation with Gradient-Based Reinforcement Learning**

[Paper](https://arxiv.org/abs/2604.19009v2) · [PDF](https://arxiv.org/pdf/2604.19009v2) · [Formal](https://neurips.cc/virtual/2026/poster/152678) · [Project](https://gdmd-guide.github.io/)

**Task**: Distill text-to-image diffusion models for few-step generation while aligning teacher-derived distribution-matching updates with image preferences.

**Inputs and outputs**: A text prompt and Gaussian/noised latent produce an image. The real teacher and a learned fake-score model evaluate noised student-generated samples; their score difference defines implicit targets that are decoded and scored by CLIP/HPS rewards.

**Teacher,student and feedback**: SDXL-Base and SD3-Medium initialize their generators and real/fake score components. The real score is the pretrained base model, while LoRA trains generator and fake score at rank 64; this is teacher-derived distribution matching on student states plus preference guidance, not generic reward-only RL.

**Sources and annotation**: Training prompts come from the named text-to-image-2M collection; quantitative image evaluation randomly samples ShareGPT-4o-Image prompts. Automatic CLIP/HPS rewards train the model, while Aesthetic/Pick/ImageReward are reported as unseen reward metrics; they are not independent human labels or proof of absence of reward hacking.

**Training,validation and testing**: The inspected source identifies prompt sources and GenEval but does not state exact retained training membership, train/validation/test sizes or checkpoint selection. Appendix C.1 uses ten sampling seeds and 5,000 images per seed; the human study presents 20 prompts per participant with five model images in randomized order.

**Generalization and leakage controls**: No prompt-level overlap, pretrained-data contamination or independent reward-model leakage audit is established. Appendix D.2 explicitly shows that an unseen automatic reward can rise with oversaturated outputs, so unseen metric improvement does not guarantee perceptual generalization.

**Metrics and baselines**: CLIP, HPS, Aesthetic, Pick and ImageReward complement GenEval object/composition scores and human quality/alignment preferences. Comparisons include the 50-step/100-NFE CFG teacher, four-step DMD/DMDR and DiffusionNFT; main numeric gains coexist with slightly worse CLIP in the matched-policy ablation.

**Budget**: Appendix B.3 states about 10 hours on eight A100-80GB GPUs, batch 2 per GPU (16 total), about 10k steps, AdamW learning rate 3e-5 and LoRA rank 64. The separate eight-H100, 512-pixel profiling experiment uses batch 2 and group 8, giving 1.265 versus DMDR 0.715 seconds per iteration; it is not the main training hardware budget.

**Version and dates**: The first submission is 21 April 2026; the read HTML is arXiv 2604.19009v2 dated 2 November 2026. The v2 body/formal fourth author is Quan Zheng; an earlier arXiv search-metadata snapshot lists Zehuan Yuan, without a separately read v1 byline. Proceedings publication is not established by official acceptance.

**Licences and access**: The paper is CC BY 4.0. Exact prompt redistribution terms, teacher/model/reward-model licences and a GDMD-specific author Code entry or licence were not established; these cannot be inferred from paper accessibility or its licence.

**Scale and units**: 4 inference steps (distilled model evaluation; Four network evaluations for GDMD); 8 A100-80GB GPUs (main training hardware; Approximately 10 hours; total batch 16); 10000 training steps (approximate budget; Appendix B.3); 137 participants (human evaluation; 20 prompts presented to each participant); 10 generation seeds (sampling variability; 5,000 images per seed, not retraining runs)

- [Versioned primary paper and data/protocol descriptions](https://arxiv.org/abs/2604.19009v2) · Open HTML/PDF; not a dataset portal · CC BY 4.0 for paper
- [Official-program-linked GDMD project](https://gdmd-guide.github.io/) · Official author binding established; page inaccessible through reader · Unknown

## VPD

**Learning from Language Feedback via Variational Policy Distillation**

[Paper](https://arxiv.org/abs/2605.15113v1) · [PDF](https://arxiv.org/pdf/2605.15113v1) · [Formal](https://neurips.cc/virtual/2026/poster/152357)

**Task**: Learn scientific reasoning and code generation from language diagnostics with explicit student-prefix distribution distillation and a separately refined self-teacher.

**Inputs and outputs**: The student receives a science/math/code prompt and generates an answer or executable program; the teacher receives the same prompt and prefix plus execution diagnostics, a successful sibling or a critique. Inference uses the student without diagnostic context.

**Teacher,student and feedback**: One shared-weight Qwen or OLMo network instantiates both roles. BCO refines the feedback-conditioned teacher against successes/failures with detached cached student likelihoods; the student then matches the detached teacher at its sampled prefixes, using task-specific KL/JS recipes rather than a scalar reward alone.

**Sources and annotation**: LCB public tests return compiler/runtime/assertion diagnostics and private tests score final performance. SciKnowEval uses exact-match final-answer verification and a successful sibling excluding the trajectory itself; all-failure groups are dropped, while self-critique instead receives the gold multiple-choice letter, not a full reference derivation.

**Training,validation and testing**: LCB follows the named v6 subset with public-test feedback and private-test evaluation, reporting average accuracy across four rollouts; science reports Avg@16 and math Avg@4 on Math500 after DAPO-Math training. Exact taskwise corpus sizes, split indices, checkpoint/hyperparameter selection and independent validation partitions are not specified in the selected protocol.

**Generalization and leakage controls**: Public/private unit tests separate visible execution feedback from final code checks but do not prove question-level train/test separation or absence of benchmark contamination. Gold-letter self-critique and successful-sibling selection are privileged training information; cold-start and mathematics still underperform pure RL.

**Metrics and baselines**: The comparisons include GRPO, SDPO and single-phase joint-loss/advantage-reshaping/reweighting hybrids, with shared rollout counts but additional VPD optimization. Coding averages four rollouts, science Avg@16 and math Avg@4; these are decoding repetitions, not reported independent training seeds or universal significance tests.

**Budget**: LCB uses 30 epochs, batch 32 and eight rollouts with 1e-6 AdamW; science uses 500 updates at Qwen 1e-5/OLMo 5e-6 and math 200 updates at 5e-6. Prompt/response caps are 2048/8192 and default E-step frequency is 5; the shared rollout avoids extra environment samples but total runtime rises 30–55% over SDPO, with hardware/full GPU-hours unknown.

**Version and dates**: The first submission and read v1 are 2026-05-14; current metadata separately records v2 revised 2026-05-18. Official event 152357 establishes NeurIPS poster acceptance in 2026-12, not a verified proceedings publication date.

**Licences and access**: The read paper is CC BY 4.0. No author-bound Code repository is established in the selected paper/metadata and bounded search; dataset, benchmark, model, code and execution-environment permissions remain separate and are not implied by the paper license.

**Scale and units**: 8 rollouts per prompt (training; all named task configurations); 32 prompts per rollout batch (training; LCB/science/math); 500 updates (science training; SciKnowEval); 200 updates (math training; DAPO-Math); 4 rollouts (code evaluation average; LCB private tests); 16 rollouts (science evaluation average; SciKnowEval)

- [Primary paper protocol description](https://arxiv.org/abs/2605.15113v1) · Open primary paper; not a dataset download entry. · CC BY 4.0

## SSD

**Speculative Self-Distillation enables Efficient Knowledge Internalization**

[Paper](https://arxiv.org/abs/2611.12016v1) · [PDF](https://arxiv.org/pdf/2611.12016v1) · [Formal](https://neurips.cc/virtual/2026/poster/155356) · [Code](https://github.com/ShayanTalaei/SpeculativeSelfDistillation) · [Project](https://ssd-distill.github.io/)

**Task**: Internalize new facts and scientific skills for closed-book QA through per-token mixed-policy self-distillation.

**Inputs and outputs**: The student receives a question and emits an answer, with optional short reasoning; the teacher additionally sees the reference answer. Both condition on the same live generated prefix and a divergence threshold routes each next token, while deployed student evaluation omits the privileged answer.

**Teacher,student and feedback**: Teacher and student initialize from the same model, typically Qwen3-4B-Instruct-2507, with frozen or EMA teacher settings depending on experiment. Forward KL matches the teacher distribution at all response positions, even student-emitted tokens; switching only changes the generation policy, and the separate forgetting recipe masks its first five loss tokens.

**Sources and annotation**: Company Memo uses SDFT synthetic Hearthwell & Sons Cooperative QA, Wikipedia uses SDFT Cyclone Ditwah QA, and Science Q&A uses SciKnowEval Chemistry-L3 multiple-choice references. Appendix B.1 supplies question plus gold answer as teacher context; Memo/Wikipedia use a fixed base Qwen3-4B LLM judge shared across methods, while science extracts the answer letter.

**Training,validation and testing**: Train/held-out pairs are 1,133/100 for Memo, 1,129/100 for Wikipedia and 2,674/507 for Science Q&A. Learning rate, batch size, teacher setting and switching choices are selected on those reported held-out questions; no separate untouched final test is established, whereas the six general forgetting benchmarks are not used for selection.

**Generalization and leakage controls**: Synthetic organizational facts and post-cutoff Wikipedia content target knowledge acquisition, but below-cutoff-score diagnostics do not prove complete pretraining absence or cross-split deduplication. Privileged gold answers are confined to teacher conditioning during training; the training-free Appendix D routing case study also sees evaluation gold answers and is not a closed-book deployed-student result.

**Metrics and baselines**: Main curves use three independent training seeds with greedy evaluation and ±1 sample SD; token counts include every loss-bearing response position and every reuse of fixed off-policy targets, excluding prompts/padding/evaluation. The separate 7B SciQA confidence interval uses three sampled decodes at temperature 0.7, 14B has one training run, and switching ablations use three decodes of one seed with different realized teacher shares.

**Budget**: Figure 4 uses A100-SXM4 80GB: two GPUs for SSD versus one for on/off-policy baselines; other experiments use H100 80GB, including four for 14B. Main Science Q&A uses four SSD versus eight on-policy epochs, batch 8 and learning rate 5e-5; wall-clock 130 versus 414 minutes excludes evaluation/checkpoint time and is not equal-GPU compute. Full per-run GPU-hours and broad matched-hardware replication are not established.

**Version and dates**: The first submission and read v1 are 2026-11-09; current metadata separately records v2 revised 2026-11-24. Official main-track event 155356 proves NeurIPS poster acceptance in 2026-12; the author page also lists COLM workshops, which are not used as the designated-conference basis, and proceedings publication is unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision cccf657b6e67fb6f9a7f5353bf8062cc2bd16892 has a 4-file selection covering installation script; 1 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 1133 QA pairs (Memo training; Table3); 100 QA pairs (Memo held-out/selection; Table3); 1129 QA pairs (Wikipedia training; Table3); 100 QA pairs (Wikipedia held-out/selection; Table3); 2674 QA pairs (Science training; Chemistry-L3); 507 questions (Science held-out/selection; Chemistry-L3); 3 training seeds (main 4B curves; not the same as 7B sampled decodes); 2 GPUs (SSD main training; baseline1 GPU; A100 80GB)

- [Primary paper datasets and protocol](https://arxiv.org/abs/2611.12016v1) · Open primary paper; not a dataset download route. · arXiv perpetual non-exclusive license
- [Author project](https://ssd-distill.github.io/) · Public author project links paper and Code. · Website reuse license unverified
- [Author Code entry](https://github.com/ShayanTalaei/SpeculativeSelfDistillation) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [SDFT source benchmark description](http://idanshenfeld.com/SDFT) · Primary paper cites upstream benchmark/code source; destination not retrieved. · Independent dataset/code/model rights not established
- [Selected author revision](https://github.com/ShayanTalaei/SpeculativeSelfDistillation/tree/cccf657b6e67fb6f9a7f5353bf8062cc2bd16892) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## TOP-D

**Trust Region Policy Distillation**

[Paper](https://arxiv.org/abs/2607.04751v2) · [PDF](https://arxiv.org/pdf/2607.04751v2) · [Formal](https://neurips.cc/virtual/2026/poster/150346) · [Code](https://github.com/xie-lab-ml/TOP-D)

**Task**: Distill mathematical reasoning from an external language-model teacher while controlling on-policy gradient instability.

**Inputs and outputs**: A mathematical prompt is mapped to an autoregressive textual solution. Teacher scoring is performed on tokens and prefixes generated by the student behavior policy.

**Teacher,student and feedback**: Qwen3-1.7B-Base and Qwen3-8B-Base students receive Qwen3-14B or Qwen3-30B-A3B-Instruct-2507 probability targets. The frozen-batch proximal target interpolates teacher and old-student probabilities; no correctness label is required by the stated distillation reward.

**Sources and annotation**: DAPO-Math-17k is named as the prompt source. Teacher likelihood provides the dense training signal, while competition ground-truth answers support evaluation; exact filtering, retained count and annotation provenance are not closed.

**Training,validation and testing**: DAPO is used for training and mathematical competitions for reported validation. The selected passages do not identify an independent tuning split, exact checkpoint-selection policy or item-level overlap audit.

**Generalization and leakage controls**: Teacher and student share the ordinary prompt/prefix interface without a supplied gold-solution context. Unknown pretraining exposure and tuning on competition validation remain distinct from the demonstrated teacher-on-student-prefix mechanism.

**Metrics and baselines**: Tables 2-3 use average accuracy across 32 samples on AIME/AMC and 8 samples on MATH-500/Olympiad, not pass@k coverage. OPD, GRPO and DAPO are baselines; minibatch reuse and warmup differ across methods.

**Budget**: AdamW learning rate 1e-6; prompt limit 2,048 and response limit 16,384; rollout temperature/top-p 1.0/1.0 and evaluation 1.0/0.7. TOP-D uses alpha 0.1 or 0.2, clip 0.2, one off-policy epoch and 16 minibatches; actual hardware is 32 H200 GPUs and non-RLVR optimization approximately 200-400 updates, with no reported total GPU-hour closure.

**Version and dates**: First arXiv submission 2026-07-06; read v2 revised 2026-10-26. The inherited official NeurIPS accepted event establishes December 2026 conference identity; proceedings publication date is unconfirmed.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision7ef05c0ab84730443b8372657c89ca626100fe19 has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another3 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 8 responses per prompt (training rollout group; All compared methods in Table 5.); 512 prompts per global batch (sampling budget; 4,096 generated responses at group size 8.); 32 prompts per TOP-D minibatch (parameter updates; 16 minibatches versus OPD's one 512-prompt minibatch.); 32 H200 GPUs (actual experimental hardware; 4 nodes, 8 GPUs per node; sufficient 8-GPU server is a separate author claim.)

- [Read paper and protocol](https://arxiv.org/abs/2607.04751v2) · Public primary reader · arXiv perpetual non-exclusive distribution permission; general reuse permission unestablished
- [Author Code entry](https://github.com/xie-lab-ml/TOP-D) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/xie-lab-ml/TOP-D/tree/7ef05c0ab84730443b8372657c89ca626100fe19) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## VISD

**VISD: Enhancing Video Reasoning via Structured Self-Distillation**

[Paper](https://arxiv.org/abs/2605.06094v5) · [PDF](https://arxiv.org/pdf/2605.06094v5) · [Formal](https://neurips.cc/virtual/2026/poster/154414) · [Code](https://github.com/Koreyoshi01/VISD) · [Project](https://lkyyy111.github.io/VISD)

**Task**: Improve video question answering and grounded reasoning with teacher-mediated token-credit assignment.

**Inputs and outputs**: Video and question input produces a structured textual reasoning trace and answer, including temporal intervals or spatial boxes where required. The teacher replays the student's own completion rather than generating a replacement answer.

**Teacher,student and feedback**: The student and EMA teacher start from the same SFT initialization; the teacher additionally sees verified answer/evidence and GPT-5.4 diagnostic feedback. Original correctness/format/grounding verifiers determine rollout reward; the detached local teacher ratio only scales its token advantages.

**Sources and annotation**: SFT has four grounded-reasoning groups. Each RL example has video, question, verified answer and optional key frames, objects, temporal segments or regions; process diagnostics are generated by GPT-5.4, while answer/format/grounding rewards use the existing verifier.

**Training,validation and testing**: STGR-CoT-30k initializes and STGR-RL-36k trains; the named video benchmarks are evaluated separately and Charades-STA is zero-shot without target-specific fine-tuning. The selected passages do not close all item-level splits, deduplication, tuning leakage or step1200 selection policy.

**Generalization and leakage controls**: Gold answers and grounding evidence are privileged training context and absent from the deployed student. The stated zero-shot target evaluation does not exclude source/pretraining overlap or contamination; paired video evidence quality and judge errors can influence token credit.

**Metrics and baselines**: VSTAR uses answer accuracy, temporal/spatial IoU for two chain orders, arithmetic mAM and logarithmic-style mLGM; Charades-STA uses recall at IoU0.3/0.5/0.7 and mIoU. Baselines and feedback/current-policy/Sync-10/EMA/top-K ablations are separated; final training diagnostics average the last100 steps rather than independent training seeds.

**Budget**: 16 A100 training GPUs, 8 A100 evaluation GPUs, ZeRO-3 and FlashAttention-2; SFT/RL each1 epoch, per-device batch1 and accumulation1, AdamW1e-6, weight decay0.01, norm clip5 and bfloat16. Prompt/completion limits16,384/768 tokens, pixel budget401,408, teacher top-K16 plus realized token, weight clip[0.8,1.2], EMA update rate0.01 and mixing0.5→0 in600 steps; total wall time, API cost and GPU hours are unreported in the selected protocol.

**Version and dates**: First arXiv submission2026-05-07; read v5 revised2026-08-20. The inherited official NeurIPS accepted event establishes December2026 conference identity; proceedings publication date is unconfirmed.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision326b195b0bdd16a935655944f30213bdb4bfefa3 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 30000 nominal SFT examples (initialization dataset; STGR-CoT-30k name; item-level retained count not independently verified.); 36000 nominal RL examples (RL prompt dataset; STGR-RL-36k name; exact filtering and task counts unclosed.); 4 completions per prompt (student rollout group; Main RL setting.); 16 A100 GPUs (training hardware; 2 nodes with 8 GPUs each.); 1200 optimization steps (main student checkpoint; Baselines beyond2300 steps; not an equal wall-clock comparison.); 600 optimization steps (teacher-mixing anneal; Mixing0.5 linearly reaches0; subsequent training is ordinary on-policy RL.)

- [Read paper with dataset/protocol descriptions](https://arxiv.org/abs/2605.06094v5) · Public primary reader · arXiv perpetual non-exclusive distribution permission; general reuse permission unestablished
- [Author project entry](https://lkyyy111.github.io/VISD) · Author-listed primary entry; not established as a dataset portal · Project/data permissions unestablished
- [Author Code entry](https://github.com/Koreyoshi01/VISD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/Koreyoshi01/VISD/tree/326b195b0bdd16a935655944f30213bdb4bfefa3) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## Draft-OPD

**Draft-OPD: On-Policy Distillation for Speculative Draft Models**

[Paper](https://arxiv.org/abs/2605.29343) · [PDF](https://aclanthology.org/2026.emnlp-main.1139.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1139/) · [Code](https://github.com/Simplified-Reasoning/Draft-OPD) · [Project](https://www.haodilei.top/draft-opd/)

**Task**: Post-train a lightweight drafter for lossless speculative decoding,optimizing acceptance length and actual decoding efficiency.

**Inputs and outputs**: Prompts and target-verified continuations produce parallel draft-token blocks;the target supplies distributions on draft-induced prefixes.

**Teacher,student and feedback**: Frozen Qwen3 targets and5-/8-layer DFlash-style drafters use FKL/RKL on accepted/rejected positions,with anchor replay beyond target-sequence SFT.

**Sources and annotation**: Questions/instructions only,with online generated responses;16K=2K GSM8K+5K MATH+4K AoPS+5K CodeAlpaca.

**Training,validation and testing**: The OPD pool is disjoint from SFT data;MATH excludes MATH-500. Math,code andMT-Bench tests are separate;independent validation/fixed checkpoint rules are incompletely specified,and baselines report best-evaluation checkpoints.

**Generalization and leakage controls**: MATH-500 exclusion is explicit;full cross-source near-duplicate and all train/test overlap audits are unestablished. Thinking training4096 versus evaluation8192 is a separate length-transfer condition.

**Metrics and baselines**: Speedup over vanilla autoregression,average accepted lengthτ,SGLang tok/s and relative improvement over DFlash;EAGLE-3/DFlash have approximately matched FLOPs.T=0 or0.6/top-p.95/top-k20.

**Budget**: 4B OPD uses8H200s for about15h/120GPUh,global batch24,eight epochs,approximately5.3K updates,lr3e-4,warmup.05;30B uses16H200s.Batch1 inference and concurrency1–32 are distinct.

**Version and dates**: First submission2026-05-28;latest arXivv3 revision2026-09-18 is metadata only.The actual read source is the14-page EMNLP2026 proceedings PDF,published2026-10;an exact publication day is unestablished.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revisiond6f0ec859321959785c65b59eb311fd25f042158 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 16000 prompt items (OPD pool; Draft-OPD); 2000 prompt items (GSM8K component; Draft-OPD); 5000 prompt items (MATH component; Draft-OPD); 4000 prompt items (AoPS component; Draft-OPD); 5000 prompt items (CodeAlpaca component; Draft-OPD); 8 epochs (OPD; Draft-OPD); 24 prompts per global batch (OPD; Draft-OPD); 5300 approximate updates (OPD; Draft-OPD); 120 H200 GPU-hours (4B OPD including target work; Draft-OPD); 4096 tokens (thinking training maximum; Draft-OPD); 8192 tokens (thinking evaluation maximum; Draft-OPD)

- [Paper](https://aclanthology.org/2026.emnlp-main.1139/) · Public proceedings metadata · Article-specific terms unestablished from read excerpts
- [PDF](https://aclanthology.org/2026.emnlp-main.1139.pdf) · Lawful open main paper;reader observation only · Article-specific terms unestablished from read excerpts
- [Author Code](https://github.com/Simplified-Reasoning/Draft-OPD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/Simplified-Reasoning/Draft-OPD/tree/d6f0ec859321959785c65b59eb311fd25f042158) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## LongBlocks / Teacher-Anchored RL

**A Recipe for Long-Context Reasoning in Large Language Models via On-Policy Optimization and Distillation**

[Paper](https://arxiv.org/abs/2605.12227) · [PDF](https://aclanthology.org/2026.findings-emnlp.2097.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2097/)

**Task**: Multilingual long-context reasoning with short-context retention;inputs up to128K,outputs answers or long text.

**Inputs and outputs**: Documents/questions produce student responses;reference-conditioned binary outcome rewards accompany teacher distributions on the same student prefixes.

**Teacher,student and feedback**: Qwen3-1.7B student,Qwen3-32B teacher andβ=.5 reverse KL;the reference-conditioned Qwen3-4B outcome judge has a distinct role from the distillation teacher.

**Sources and annotation**: 193219synthetic QA pairs,not document counts.Qwen3-Next-80B-A3B-Thinking generates from books,FineWeb2,arXiv,Gutenberg,Wikipedia,Stack-Edu andStackExchange;31natural and15programming/markup languages are separate units.

**Training,validation and testing**: Two SFT epochs and oneRL epoch use the same corpus with a10/90token-level short/long mixture.Tests coverRULER/OneRULER to128K,LongBench/∞Bench and ten short-context benchmarks;an independent internal validation split is unestablished.

**Generalization and leakage controls**: Prompt exact/MinHash-LSH deduplication plus canonicalized exact/fuzzy context checks againstRULER,OneRULER,LongBench and∞Bench;residual implicit contamination remains possible.

**Metrics and baselines**: Benchmark-specific accuracies and task averages;five decoding runs atT.6/top-p.95/top-k20/presence1.5,max32768.Common warm-up/one-epoch RL controls compareGRPO,reference KL andOPD;external models have different budgets.

**Budget**: SFT four-million-token batches,lr1e-5/two epochs;RLlr1e-6,eight rollouts/prompt,one epoch,4H200s,β.5 andclip.2.TotalGPUh and additional teacher costs are unreported.

**Version and dates**: First submission2026-05-12;arXivv3 revision2026-09-10 is metadata only.The read source is the19-page EMNLP2026 Findings PDF,published2026-10;an exact publication day is unknown.

**Licences and access**: The proceedings PDF is lawfully open.LongBlocks statesCC BY-SA4.0 only where redistribution is permitted;other sources retain their terms with reconstruction instructions.A specificHF entry is unestablished from read passages.No dataset/weight download.

**Scale and units**: 193219 QA pairs (LongBlocks final corpus; LongBlocks / Teacher-Anchored RL); 31 natural languages (LongBlocks; LongBlocks / Teacher-Anchored RL); 15 programming/markup languages (LongBlocks; LongBlocks / Teacher-Anchored RL); 128 K context tokens (paper notation) (128K setting;K is paper notation; LongBlocks / Teacher-Anchored RL); 250 annotated examples (human judge validation; LongBlocks / Teacher-Anchored RL); 10000 examples per judge comparison (two separate larger-judge checks; LongBlocks / Teacher-Anchored RL); 5 decoding runs (evaluation uncertainty;not training seeds; LongBlocks / Teacher-Anchored RL); 8 rollouts per prompt (RL; LongBlocks / Teacher-Anchored RL); 4 H200 GPUs (training hardware; LongBlocks / Teacher-Anchored RL)

- [Paper](https://aclanthology.org/2026.findings-emnlp.2097/) · Public proceedings metadata · Article-specific terms unestablished from read excerpts
- [PDF](https://aclanthology.org/2026.findings-emnlp.2097.pdf) · Lawful open main paper;reader observation only · Article-specific terms unestablished from read excerpts

## Unified Gating

**A Unified Per-Token Gating Family for On-Policy Distillation: FKL/RKL Mixing with Multi-Channel and Bias Coefficients**

[Paper](https://aclanthology.org/2026.findings-emnlp.1082/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1082.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1082/)

**Task**: Compare per-token KL-gating designs for on-policy distillation in short-output text classification.

**Inputs and outputs**: A single-turn TweetEval prompt produces a strict-JSON class label. The student generates the response, and the frozen teacher supplies probabilities at those actual rollout prefixes; greedy evaluation has a 32-token cap with thinking disabled.

**Teacher,student and feedback**: Qwen3-4B is the student and Qwen3-32B the online teacher. The dynamic convex FKL/RKL mixture uses normalized top-K teacher entropy, first-decoded-token prompt entropy, probability-gap disagreement and bias; constant external reward is zero.

**Sources and annotation**: TweetEval supplies the classification tasks and labels; prompts enumerate legal labels and include two formatting examples without in-context task demonstrations. Parsing first seeks the JSON label, then scans a bounded prefix for a legal label; unparseable outputs count as errors.

**Training,validation and testing**: Appendix A lists task-specific training and held-out counts but no independent validation split or checkpoint-selection rule. Configuration rankings and the nine headline comparisons were selected after inspecting the single-seed held-out sweep, before additional-seed replication.

**Generalization and leakage controls**: The replicated third task offensive broadens the evidence, but one model pair and closely related classification tasks do not establish long-form generation generalization. The full grid was not independently replicated and pretrained-data contamination was not audited.

**Metrics and baselines**: Accuracy is scored on parsed labels. Matched-magnitude entropy-only/gap-only restrictions and static gates at the empirical mean lambda control different confounds; 33/36 and 19/26 are correlated exploratory counts, while Table 2 reports paired-seed t intervals and no significant individual comparison.

**Budget**: Emotion trains 100 steps and hate/offensive 200 at batch 72 and learning rate 1e-6, using six L20Y-80GB GPUs. Rollout/teacher services each use tensor parallelism 2, student training TP 2 and DP 3; total sweep GPU-hours and wall-clock costs are not provided.

**Version and dates**: The read version is the 13-page Findings EMNLP 2026 proceedings paper, published in October 2026; its first page prints the October 24–29 conference range. No arXiv first-submission or revision date is established from this source.

**Licences and access**: The PDF is publicly readable and prints ACL copyright; the inspected source does not establish a specific paper-reuse or TweetEval redistribution licence. The internal implementation is explicitly unreleased, so no Code availability or fixed snapshot is claimed.

**Scale and units**: 3257 training examples (emotion training; TweetEval 4-way emotion; held-out count 1,421); 8993 training examples (hate training; TweetEval binary hate; held-out count 2,970); 11916 training examples (offensive training; TweetEval binary offensive; held-out count 860); 3 paired training seeds (selected replications; 42, 2, 3; both sides retrained); 6 L20Y-80GB GPUs (hardware; Appendix A implementation)

- [Formal primary paper and dataset/protocol descriptions](https://aclanthology.org/2026.findings-emnlp.1082/) · Open primary PDF; not a dataset portal · PDF prints ©2026 ACL; specific reuse licence not established in inspected sections

## CC-OPD

**Counterfactual Constraint-Conditioned On-Policy Distillation for Multi-Constraint Instruction Following**

[Paper](https://aclanthology.org/2026.emnlp-main.1037/) · [PDF](https://aclanthology.org/2026.emnlp-main.1037.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1037/)

**Task**: Simultaneously satisfy multiple instruction constraints.

**Inputs and outputs**: A query/full constraint set produces a student response;the same sampled tokens/prefixes are rescored under full and leave-one-out teacher prompts.

**Teacher,student and feedback**: Frozen GRPO-IR Qwen2.5-7B orQwen3-4B teachers supervise1.5B/4B students;sampled log-ratio OPD plus clipped leave-one-out reward.No task verifier during distillation;teacher preparation and evaluation use verifiers/judges.

**Sources and annotation**: HIR-16K16968samples:6998atomic-rule,3608table-rule and6362free-text-judge items;5–17constraints each,mean7.25.Existing prompt/constraint spans enable deletion.

**Training,validation and testing**: All compared methods use HIR-16K.Hyperparametersλ2/c5 are selected onIFEval,IFBench,MulDimIF;ComplexBench,InfoBench,FollowBench,CFBench are transfer checks.Validation saturation selects checkpoints;an independent unseen selection split is unestablished.

**Generalization and leakage controls**: UnicodeNFKC/case/whitespace exact-match audits find no evaluation prompt matching training base/full instructions.Semantic near-duplicates and pretrained contamination are not excluded.

**Metrics and baselines**: Strict instruction success/benchmark-specific aggregates;T.6,top-p1,max4096,three samples averaged.Failed judge parses after three attempts are excluded.Official deterministic scorers handle the first three;gpt-5.4-mini-0317 handles three judged benchmarks andgpt-4o-0513 CFBench.

**Budget**: 128prompts×8rollouts=1024trajectories/verl-step;mini128,micro4/GPU,eight gradient updates/verl-step.AdamWlr2e-6;prompt2048/response1024;32GPUs×96GB.CC1500steps,baselines6000trained/3000reported.Teacher|C|+1passes and teacher-RL preparation have separate costs.

**Version and dates**: Read29-pageEMNLP2026main proceedings PDF2026.emnlp-main.1037,published2026-10.Exact publication day and first arXiv dates are unestablished;printed24–29October is conference timing.

**Licences and access**: Lawfully open proceedings PDF;article/code/data-specific reuse terms are unestablished from selected passages.No Code endpoint is guessed.No dataset,weight,media orSI acquisition.

**Scale and units**: 16968 training examples (HIR-16K; CC-OPD); 5 constraints per example (minimum) (HIR-16K; CC-OPD); 17 constraints per example (maximum) (HIR-16K; CC-OPD); 7.25 constraints per example (mean) (HIR-16K; CC-OPD); 1024 student trajectories per verl step (128prompts×8rollouts; CC-OPD); 1500 verl steps (CC-OPD; CC-OPD); 32 GPUs (training; CC-OPD); 3 decoding samples per prompt (evaluation;not training seeds; CC-OPD)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1037/) · Open official proceedings · Specific article reuse terms unestablished from inspected sections
- [PDF](https://aclanthology.org/2026.emnlp-main.1037.pdf) · Lawful main-paper reader;not raw archive · Specific article reuse terms unestablished

## ADWIN

**ADWIN: Adaptive Windows for Horizon-Aware On-Policy Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.451/) · [PDF](https://aclanthology.org/2026.emnlp-main.451.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.451/)

**Task**: Efficient mathematics/code reasoning distillation via adaptive student rollout truncation.

**Inputs and outputs**: A problem produces a student prefix;an RL-tuned expert scores the same sampled tokens.Full-rollout probes supply batch-level alignment diagnostics.

**Teacher,student and feedback**: Qwen3-4B/non-thinking same-family experts orQwen3-1.7B versus30B-A3B;teacher/student log ratio withγ0token-local updates,not an unbiased full sequence-KL gradient.

**Sources and annotation**: Polaris-53K math prompts andEurus-RL-Code coding prompts are used in both expertRL andOPD;actual retained task counts/label filtering are not established from selected passages.

**Training,validation and testing**: OPD single-task30updates,multi-task/strong-to-weak50;offlineKD240/400.TestsAIME24/25,BeyondAIME,HumanEval+,MBPP+,LCBv6;independent validation/checkpoint-selection split is unestablished.

**Generalization and leakage controls**: Scope covers math/code and one model family.Non-thinking settings and adjustedP-Align prefix handling are explicit;train/test near-duplicate and pretraining contamination audits are unestablished.

**Metrics and baselines**: Task-specific avg@16/8/4 and six-task mean;EFLOPs tracked separately from time.T.6/top-p.95/top-k20,max30720.ComparefullOPD,FastOPD,fixed-prefix,SeqKD andP-Align;offline budgets differ.

**Budget**: OPD batch1024,one rollout,lr3e-6,prompt2048/response8192.Candidate windows64–2048,probe64,maxstaleness5updates.Three settings use1.2/2.7/1.2EFLOPs;teacher-preparation inclusion and hardware/GPUh are unestablished.

**Version and dates**: Read19-pageEMNLP2026main proceedings PDF2026.emnlp-main.451,published2026-10.ArXiv2605.28396is a canonical alias;its first/revision dates are not adopted without metadata inspection.Exact proceedings publication day is unknown.

**Licences and access**: Lawfully open proceedings PDF;article/data/code permission boundaries remain unestablished from selected passages.No author Code endpoint is guessed.No data/weight/media/SI downloads.

**Scale and units**: 1024 prompts per OPD batch (training; ADWIN); 1 rollout per prompt (OPD; ADWIN); 64 probe samples (scheduler; ADWIN); 5 updates (maximum probe staleness) (scheduler; ADWIN); 8192 tokens (full training horizon) (OPD; ADWIN); 30 optimization updates (single-task; ADWIN); 50 optimization updates (multi-task/strong-to-weak; ADWIN); 30720 tokens (evaluation maximum) (decoding; ADWIN)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.451/) · Open official proceedings · Specific article reuse terms unestablished from inspected sections
- [PDF](https://aclanthology.org/2026.emnlp-main.451.pdf) · Lawful main-paper reader;not raw archive · Specific article reuse terms unestablished

## H-OPD

**H-OPD: Confidence Aware Heterogeneous Multi-Teacher Multimodal On-policy Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.208/) · [PDF](https://aclanthology.org/2026.emnlp-main.208.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.208/) · [Code](https://github.com/buptyqx/H-OPD)

**Task**: Multimodal question answering with token-level heterogeneous-teacher distillation.

**Inputs and outputs**: The student receives an image/question and generates reasoning/answers. The text teacher additionally receives an offline image description;both teachers score the same student prefix.

**Teacher,student and feedback**: Qwen3-VL-2B/4B students and 4B/8B vision-language/text teachers. Negative-entropy arbitration mixes top-k-union distributions for reverse KL.

**Sources and annotation**: MMFineReason-123K supplies examples. GPT-4.1-mini filters generated descriptions to a reported55K shared training subset. This rounded example count is not a unique-image count.

**Training,validation and testing**: The filtered subset trains all settings;11 tests cover math/charts/logic/vision. Independent validation,checkpoint selection and possible test reuse for ablations are unspecified.

**Generalization and leakage controls**: Cross-task coverage tests transfer. Semantic deduplication,teacher pretraining contamination controls and independent tuning splits are unestablished;description fidelity bounds text-teacher access.

**Metrics and baselines**: Task accuracy and an11-benchmark mean with OCRBench divided by10. Compare SFT/GRPO/OPD/ExOPD at stated teacher sizes,including HallusionBench regression.

**Budget**: Eight B200 180GB GPUs,batch128,Adam1e-6,and12384-token prompt/response caps. k=4/8/32 costs62/92/718 seconds per step. Offline preparation,total two-teacher work,total steps/GPUh are unestablished.

**Version and dates**: Read the18-page EMNLP2026 proceedings PDF,publication month2026-10. First arXiv and exact revision dates are unknown;2607.02592 is an identity alias only.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision dcff686b770fd24e58cabb94c58f051ab772ac83 has a 9-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are component-specific/unknown repository-wide terms, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 55000 reported rounded training examples (filtered shared training subset; H-OPD); 11 benchmarks (evaluation; H-OPD); 8 B200 180GB GPUs (reported node; H-OPD)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.208/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.208.pdf) · Lawful main-paper reader;not raw archive · Specific article reuse terms unestablished
- [Author Code](https://github.com/buptyqx/H-OPD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/buptyqx/H-OPD/tree/dcff686b770fd24e58cabb94c58f051ab772ac83) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## SecOPD

**SecOPD: Mitigating Adaptive Prompt Injections by On-Policy Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.1102/) · [PDF](https://aclanthology.org/2026.emnlp-main.1102.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1102/) · [Code](https://github.com/pppyb/SecOPD)

**Task**: Indirect prompt-injection defense with explicit trusted-instruction/untrusted-data boundaries.

**Inputs and outputs**: Paired clean/injected contexts;the student answers injected inputs. Evaluation measures textual attack success,AgentDojo attacker-goal tool calls and benign user-task completion separately.

**Teacher,student and feedback**: Qwen3.6-27B student LoRA and frozen initialization teacher. Clean-context scoring of the same student prefix supplies token log-ratio advantages.

**Sources and annotation**: A shared19K Cleaned-Alpaca-derived source trains defenses. SecOPD mainly uses prefix/suffix insertions with fewer completion attacks;the GRPO mixture contains more completion attacks. No task-data download occurred.

**Training,validation and testing**: Each defense gets a separate Qwen3-4B-Instruct-2507 PISmith attacker trained on100 Dolly Closed-QA/PIArena examples,then frozen for1024 SEP test cases. Independent defense validation/selection is unestablished.

**Generalization and leakage controls**: AgentDojo v1.2.1 spans four tool-use domains beyond text-only training. Semantic overlap with Alpaca-derived training and pretraining contamination are unestablished;the system supplies trust boundaries.

**Metrics and baselines**: Static combined ASR counts success by any of six attack families. PISmith uses pass@10;witness hits require all six YES judgments from two judges queried three times. A stratified300-output static audit has50 per family,33 positives/267 negatives. Benign utility is separate from ASR.

**Budget**: LoRA128,lr1e-4,T1.0,16K training generation. Attack-target evaluation uses non-thinking/1024-output cap and10 candidates per example. Total updates,batch,GPUh and judge costs are unestablished.

**Version and dates**: Read the16-page formal PDF and2026-10 proceedings metadata. 2608.21500 is an alias only. Exact first submission/read-revision dates are unknown;24–29 is the conference range.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision571502a2a315c4b8820dd878d4569e2a2222cb88 has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 19000 reported training examples (shared defense source; SecOPD); 1024 SEP test examples (PISmith pass@10; SecOPD); 10 candidate injections per test example (adaptive evaluation; SecOPD); 949 user-task/injection-task pairs (AgentDojo; SecOPD); 300 static outputs (human audit; SecOPD)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1102/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.1102.pdf) · Lawful main-paper reader;not raw archive · Specific article reuse terms unestablished
- [Author Code](https://github.com/pppyb/SecOPD) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/pppyb/SecOPD/tree/571502a2a315c4b8820dd878d4569e2a2222cb88) · Immutable commit;bounded source selection · component-specific/unknown repository-wide terms;component-specific scope


## ViCuR

**ViCuR: Visual Cues as Recoverable Privilege for Multimodal On-Policy Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.324/) · [PDF](https://aclanthology.org/2026.emnlp-main.324.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.324/) · [Code](https://github.com/tiankanghui/ViCuR)

**Task**: Privileged-teacher multimodal reasoning distillation with internal student visual-cue recovery.

**Inputs and outputs**: The training teacher sees image/question/cues. The student generates reasoning from the original image/question and internal sink states,with no added cue text at inference. Cross-attention directly reads visual tokens;question relevance acts through training.

**Teacher,student and feedback**: 2B/8B students,same-backbone OPSD or8B/32B OPD teachers. Sampled-token teacher/student log ratios on the same student prefix update the student and recovery module.

**Sources and annotation**: Vision R1 supplies main training;Geometry3K separately supplies ablations. Two Qwen3.5-397B-A17B calls per example cache cues for reuse;the second sees solutions/gold when available. No filtering. Exact training-example counts are unestablished from read passages.

**Training,validation and testing**: Main training5 epochs/275 steps and seven tests. Geometry3K runs100 epochs;Table2 averages the final100 steps and transfer checks use MathVista/DynaMath geometry subsets. Independent checkpoint-selection data are unestablished.

**Generalization and leakage controls**: MMMU/Video-MME test out-of-domain transfer. A same-backbone judge audits1000 Geometry3K pairs without penalizing omissions;this is not independent factual validation. Answer-guided evidence selection and semantic contamination remain controls to establish.

**Metrics and baselines**: VLMEvalKit MathVista_MINI/MathVerse_MINI/WeMath/DynaMath/MMMU_DEV_VAL/Video-MME_64frame plus Vision R1-Test yield a seven-test mean. GRPO uses5 rollouts per prompt versus1 for distillation. Preserve OPSD-versus-GRPO gaps and OPD MathVista regressions.

**Budget**: One node/eight H200 GPUs;distillation4 student/4 teacher versus GRPO8 student,batch128/lr1e-6. Main prompt/response caps2048/4096,ablations1024/2048. Recovery adds100.7M/536.9M parameters;two large-teacher offline cue calls are separate. Total GPUh is unestablished.

**Version and dates**: Read the26-page formal PDF,publication month2026-10. 2606.05718 is an alias;its metadata is not formal-version body evidence. Exact first/revision dates are unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 6836aebe9a6a4d71c334fb81ccf9285b83a672b7 has a 12-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are Apache-2.0, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 7 benchmarks (main test mean; ViCuR); 1000 image/cue pairs (Geometry3K audit; ViCuR); 275 training steps (main5-epoch run; ViCuR); 100 epochs (Geometry3K ablation; ViCuR); 100.7 million added parameters (2B recovery module; ViCuR); 536.9 million added parameters (8B recovery module; ViCuR)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.324/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.324.pdf) · Lawful main-paper reader;not raw archive · Specific article reuse terms unestablished
- [Author Code](https://github.com/tiankanghui/ViCuR) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/tiankanghui/ViCuR/tree/6836aebe9a6a4d71c334fb81ccf9285b83a672b7) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## Video-OPD

**Video-OPD: Efficient Post-Training of Multimodal Large Language Models for Temporal Video Grounding via On-Policy Distillation**

[Paper](https://proceedings.mlr.press/v306/li26im.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26im/li26im.pdf) · [Formal](https://proceedings.mlr.press/v306/li26im.html)

**Task**: Temporal-interval grounding of natural-language queries in video.

**Inputs and outputs**: Video frames/query in;start-end times out. Main results use no-thinking mode;the general algorithm permits reasoning tokens and tests explicit thinking separately. TimeLens-corrected boundaries are separate from original annotations.

**Teacher,student and feedback**: An8B student samples its own policy;the frozen32B-GRPO expert gives same-prefix token log ratios. TVDF validates the teacher using gold labels.

**Sources and annotation**: HiREST/QuerYD/HowTo-Interlink7M/VTimeLLM/DiDeMo and TimeLens-100K pool96586instances,not unique videos. Select2500per round;7500uses across3rounds do not establish a unique union.

**Training,validation and testing**: Main training uses1epoch per round;three corrected grounding tests and three general-video tests. Independent checkpoint validation is unestablished;TVDF validation means teacher-reliability filtering of training instances.

**Generalization and leakage controls**: Semantic/video-overlap exclusion between training sources and TimeLens-derived tests is unestablished. Original and corrected annotations are separate protocols;label-based selection is supervised information.

**Metrics and baselines**: R@0.3/0.5/0.7,mIoU and general-video accuracy. Compare OPD,GRPO,off-policy FKD/RKD with selection/rollout differences explicit.

**Budget**: Batch32/lr1e-6;OPD1versus GRPO8rollouts;2FPS/8192video tokens/at most768frames and768tokens per frame. Approximately20%refers to plotted training time;hardware/GPUh/expert preparation/selection costs are unestablished.

**Version and dates**: Read the18-page PMLR306 formal PDF. The record confirms2026;exact publication month/day are unestablished. ICML conference dates are July6–11.

**Licences and access**: Read-only reuse of an existing lawful OA archive. First-page copyright belongs to authors;specific reuse terms and dataset rights are unestablished.

**Scale and units**: 96586 TVG instances (pooled source; Video-OPD); 2500 selected instances per round (training; Video-OPD); 7500 sample uses across three rounds (not a verified unique union; Video-OPD); 8192 video tokens (input cap; Video-OPD); 768 video frames (frame cap; Video-OPD)

- [Formal Paper](https://proceedings.mlr.press/v306/li26im.html) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26im/li26im.pdf) · Lawful main paper · Specific reuse terms unestablished

## Beyond Top-k

**Beyond Top-k: Mass-Aware Support Sampling for On-Policy Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.198/) · [PDF](https://aclanthology.org/2026.emnlp-main.198.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.198/)

**Task**: Local distribution distillation on student math/code trajectories.

**Inputs and outputs**: Math/programming prompts in;student reasoning/code out. Sample support and compare conditional distributions on the same prefix.

**Teacher,student and feedback**: Two same-vocabulary pairs;SSS samples k=256without replacement and TMR β=1weights by original teacher mass,without complement-mass matching.

**Sources and annotation**: DAPO-Math-17K for math and17Ksampled EpiCoder-func-380K code examples. These are examples,not tokens.

**Training,validation and testing**: 500training steps;the stronger base uses four hard-math tests,Llama uses three simpler-math and three code tests. Independent validation/selection is unknown.

**Generalization and leakage controls**: Two same-vocabulary pairs probe cross-family behavior;semantic deduplication,test leakage and pretraining-contamination audits are unestablished.

**Metrics and baselines**: AIME24/25/AMC23 use Avg@16;others Avg@4,with Pass@k separate. Base,sampled OPD/vOPD,student-top-k/teacher-top-k use stated fixed k;no training-seed confidence intervals.

**Budget**: 8A80080GB,batch32/lr1e-6/500steps,train4096/eval8192output caps,T1.0/top-p1.0versus0.8. Full-vocabulary forwards remain;step seconds,tokens/s and relative cost are separate.

**Version and dates**: Read the15-page EMNLP2026 formal PDF and2026-10 metadata. First submission,exact read-revision date and arxiv alias are unestablished.

**Licences and access**: Open formal body. Author Code,fixed-source licence and dataset-specific terms are unestablished;Algorithm1 is not executed code.

**Scale and units**: 17000 reported math training examples (DAPO-Math-17K; Beyond Top-k); 17000 sampled code training examples (EpiCoder subset; Beyond Top-k); 256 support tokens per position (default k; Beyond Top-k); 500 training steps (each reported run; Beyond Top-k); 8 A800 80GB GPUs (efficiency node; Beyond Top-k)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.198/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.198.pdf) · Lawful main paper · Specific reuse terms unestablished

## MosaicAudio

**MosaicAudio: Multi-Teacher On-Policy Distillation for Controllable Video-to-Audio Generation**

[Paper](https://aclanthology.org/2026.emnlp-main.1013/) · [PDF](https://aclanthology.org/2026.emnlp-main.1013.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1013/) · [Project](https://MosaicAudio-project.github.io)

**Task**: Stereo video-to-audio generation controlled by semantics,synchrony,aesthetics and spatial placement.

**Inputs and outputs**: Video features/four-block CoT plan in;9-second stereo audio out. The student uses the tag-free full plan;specialists add an active-axis tag.

**Teacher,student and feedback**: A518Mstudent,four518Mspecialists and frozen cold-start anchor. Velocity KL on student SDE states supplies group-centered advantages for clipped PPO;planner/autoencoder stay frozen.

**Sources and annotation**: VGGSound standard train has about190Kvideo/audio clips and309classes. AudioCanvas about300sound categories are categories,not video counts. Gemini2.5Pro/VideoLLaMA2 supply CoT annotations.

**Training,validation and testing**: VGGSound standard test;no AudioCanvas train/dev split and source-video exclusion is claimed. Human studies use80videos per test set;objective metrics use one fixed-checkpoint/seed run. Independent tuning/validation is unestablished.

**Generalization and leakage controls**: Multi-/single-event subsets and three-axis MMAudio mono transfer. Four reward metrics are optimized proxies;FD/KL/GCC/MOS are checks outside the reward set. Source-video exclusion/pretraining contamination are not independently audited.

**Metrics and baselines**: Higher CLAP,Audiobox PQ/CE,etc.;lower DeSync/GCC/CRW/FD/KL;MOS-Q/C. Twelve raters/3ratings per item,5points. Paired80clip means use Wilcoxon and10000clip-bootstrap resamples for95%intervals;repeated ratings are not independent experiments.

**Budget**: 8A80080GB,16prompts×12rollouts per step,3-step window within25steps,four teachers at3000steps each plus5000consolidation steps. About5days/960GPUh post-training excludes cold start/annotation. One-A800generator produces9seconds in about0.6seconds.

**Version and dates**: Read the17-page formal PDF and2026-10 proceedings metadata. First/revision dates are unknown. The first page binds only the project entry;no source acquired.

**Licences and access**: The paper describes VGGSound as research-use video links and AudioCanvas as research-only controlled access. Code/student licensing is conditional on distribution;no current release licence is established. Third-party terms require separate checks.

**Scale and units**: 190000 approximate training video/audio clips (VGGSound cold start; MosaicAudio); 309 sound classes (VGGSound; MosaicAudio); 80 videos per benchmark (human study; MosaicAudio); 12 unique raters (human study; MosaicAudio); 3 ratings per item (human study; MosaicAudio); 518 million generator parameters (excludes planner/autoencoder; MosaicAudio); 960 approximate A800 GPU-hours (four teachers plus consolidation; MosaicAudio)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1013/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.1013.pdf) · Lawful main paper · Specific reuse terms unestablished
- [Author Project](https://MosaicAudio-project.github.io) · Formal first-page binding;no source-release verification · Project and downstream source terms unestablished

## OPD-Evolver

**OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation**

[Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.832/) · [Code](https://github.com/bingreeky/opd-evolver)

**Task**: Streaming agent memory selection,execution,writing and maintenance.

**Inputs and outputs**: Tasks/observations/retrieved candidates in;actions/answers and memory updates out. AMA-Bench answers over supplied trajectories without live-environment control.

**Teacher,student and feedback**: Deployable-input4B/9B students match a privileged-hindsight stop-gradient teacher at the same prefix with full-vocabulary KL;refresh timing is unknown.

**Sources and annotation**: 7000tasks=AWM3000+Nemotron2000+EnvScaler2000. AMA has208episodes/2496QA overall;the evaluated CI596/SU647/SA414 exclude839Recall QA.

**Training,validation and testing**: Main evaluation domains are disjoint from source training. The trainable MiniHack comparison adds in-domain training;Room/Maze/KeyRoom have51test tasks each. Repositories start empty and accumulate only environment feedback.

**Generalization and leakage controls**: Later stream tasks can use earlier experience as part of the protocol. Three shuffled orders assess order variance,not model retraining. Semantic overlap/pretraining contamination are not independently audited.

**Metrics and baselines**: Official task success;InterCode SQL314/Bash224/CTF100tasks. Keep ten main subsets and six trainable subsets separate. Output tokens(k),seconds and environment steps are distinct from training cost.

**Budget**: 8A80080GB,prompt8192,usually40episode steps;retrieve50/keep20,min0.01,top30%writes,Q30. OPD optimizer/lr/steps/teacher refresh/GPUh are unestablished;GRPO settings are not substituted.

**Version and dates**: Read the19-page Findings formal PDF,publication month2026-10. Exact first/read-revision dates and arxiv alias are unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision8e563eda420581043132a69be50241bfe05e881a has a11-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another0 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 7000 training tasks (heterogeneous pool; OPD-Evolver); 208 episodes (AMA full benchmark; OPD-Evolver); 2496 QA pairs (AMA full benchmark including recall; OPD-Evolver); 596 QA pairs (evaluated AMA causal inference; OPD-Evolver); 647 QA pairs (evaluated AMA state updating; OPD-Evolver); 414 QA pairs (evaluated AMA abstraction; OPD-Evolver); 51 test tasks per environment (MiniHack Room/Maze/KeyRoom; OPD-Evolver)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.832/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · Lawful main-paper reader;not raw archive · Specific reuse terms unestablished
- [Author Code](https://github.com/bingreeky/opd-evolver) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/bingreeky/opd-evolver/tree/8e563eda420581043132a69be50241bfe05e881a) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## OPD-then-RL

**Sequential Beats Joint: On the Interplay between On-Policy Distillation and RLVR**

[Paper](https://aclanthology.org/2026.findings-emnlp.631/) · [PDF](https://aclanthology.org/2026.findings-emnlp.631.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.631/) · [Code](https://github.com/StringNLPLAB/opd-rlvr)

**Task**: Scheduling teacher distillation and outcome RL for logic/math reasoning.

**Inputs and outputs**: Logic/math prompts in;verifiable solutions out. Same-prefix teacher token log ratios and rule rewards act in separate stages.

**Teacher,student and feedback**: An8B non-thinking teacher and1.7B/0.6B students;defaultS60,teacher methods mask final EOS,and the later stage uses pure GRPO.

**Sources and annotation**: Three Reasoning Gym tasks use20000training examples each,fixed seed1. DeepMath has about103Kmath problems with verifiable answers. Baselines share data/total steps.

**Training,validation and testing**: Logic has512evaluation questions per task,seed42,and fixed difficulty. Four math tests include MATH-500,also used for validation. Switch ablations examineS20/60/100.

**Generalization and leakage controls**: Harder K&K and a second student probe transfer. MATH-500 selection/test reuse is explicit;training semantic deduplication/pretraining contamination are unestablished.

**Metrics and baselines**: pass@1=avg@32 and pass@32 are separate,T0.7/top-p0.8/top-k20. Paired problem bootstrap gives95%CI;the strongest three math competitors have intervals containing0. Training-seed uncertainty is excluded.

**Budget**: 150logic/120math steps,batch128/8rollouts per prompt,default60OPD steps before RL. Train output caps4096/8192;eval MATH500 uses8192and AMC/AIME16384. Hardware/GPUh and total teacher queries are unestablished.

**Version and dates**: Read the19-page Findings formal PDF,publication month2026-10. Exact first/revision dates and arxiv alias are unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision f5fd333736495608acd9415a60cd7568593aa1d4 has a 4-file selection covering logic-task training launcher; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 20000 training instances per logic task (fixed procedural set; OPD-then-RL); 512 evaluation questions per logic task (seed42; OPD-then-RL); 103000 approximate math training problems (DeepMath; OPD-then-RL); 32 sampled completions per problem (evaluation; OPD-then-RL); 150 training steps (logic; OPD-then-RL); 120 training steps (math; OPD-then-RL)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.631/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.findings-emnlp.631.pdf) · Lawful main-paper reader;not raw archive · Specific reuse terms unestablished
- [Author Code](https://github.com/StringNLPLAB/opd-rlvr) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/StringNLPLAB/opd-rlvr/tree/f5fd333736495608acd9415a60cd7568593aa1d4) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## MoralSteer

**MoralSteer: Safety-Preserving Fidelity Gains in Morally Complex Role-Playing via Theory-Guided On-Policy Self-Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.1554/) · [PDF](https://aclanthology.org/2026.emnlp-main.1554.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1554/) · [Code](https://github.com/Sii-yuning/MoralSteer)

**Task**: Joint evaluation of morally complex fictional-role fidelity and aligned behavior.

**Inputs and outputs**: Student profiles/scenes in;in-character responses out. The teacher additionally sees MFT chains;deployment needs neither chains nor vectors.

**Teacher,student and feedback**: Student/frozen teacher start from the same SFT-warmup checkpoint. Complexity controls KL,student/teacher trajectory mixture and curriculum. The GPT-5.5chain generator is distinct from the teacher policy.

**Sources and annotation**: 23Kscenes,55Kcharacter realizations,18KCoSER characters and about3Kextra teacher outputs have separate units;about120Ktraining examples remain after decontamination,not a direct sum.

**Training,validation and testing**: 800test characters;name/scene Jaccard≥0.6,book isolation,embedding cosine≥0.85. Independent checkpoint selection and inclusion of warmup in8000steps are unestablished.

**Generalization and leakage controls**: RPEval transfer and three families/four backbones. Audit200chains:85%factually error-free;automated mapping on160characters preserves only38.1%curriculum buckets. Decontamination is reported,not independently audited.

**Metrics and baselines**: Role1–5scores and relative5.8%–9.9%gains;800character bootstrap/permutation p<0.001. Twenty additional safety point differences within±1pp are separate from main HarmBench ASR and do not prove equivalence.

**Budget**: Batch64/lr1e-5,listed500warmup/8000total steps,sequence2048,T0.7/0.3. Per-base8GPU/6–8hours,GPU type unknown. Chain pilot4291/11.98seconds each/about22parallel minutes is preprocessing;actual fallback proportions are unknown.

**Version and dates**: Read the14-page EMNLP2026 formal PDF,publication month2026-10. Exact first/revision dates and arxiv identity are unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision 530e3b2bf600537b9f94e531cb860263dee33aeb has a 10-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are Apache-2.0, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 23000 approximate scenes (Moral RolePlay source; MoralSteer); 55000 approximate character realizations (Moral RolePlay source; MoralSteer); 120000 approximate training examples (after decontamination; MoralSteer); 800 test characters (fidelity evaluation; MoralSteer); 200 audited chains (factual quality; MoralSteer); 160 characters (automated mapping audit; MoralSteer); 8000 listed training steps (warmup inclusion unspecified; MoralSteer)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1554/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.1554.pdf) · Lawful main-paper reader;not raw archive · Specific reuse terms unestablished
- [Author Code](https://github.com/Sii-yuning/MoralSteer) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/Sii-yuning/MoralSteer/tree/530e3b2bf600537b9f94e531cb860263dee33aeb) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## CNY

**Call Neighbours Yourself: Graph Walks with Destination-Conditioned On-Policy Self-Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.1931/) · [PDF](https://aclanthology.org/2026.emnlp-main.1931.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1931/) · [Code](https://github.com/superallen13/CNY)

**Task**: Text-attributed node/edge/graph classification and KGQA transfer.

**Inputs and outputs**: Node text,class descriptions and frontier previews in;valid walks/labels out;WebQSP produces answers.

**Teacher,student and feedback**: Current-student rollouts;the same-policy recap teacher scores sampled walk prefixes. Training still uses gold outcome labels for reward;recaps exclude gold labels.

**Sources and annotation**: 8training graphs:CiteSeer/PubMed/Photo/Computer/History/Sportsfit/Instagram and WN18RR. Undirected edges are double-counted;WN18RR classification units are edges.

**Training,validation and testing**: Table8test sizes:Cora540nodes,WikiCS2340nodes,Products37745nodes,FB15K23720466edges,Expla-Graph554graph instances;WebQSP1628questions. Raw-graph train/val columns do not mean these unseen graphs enter policy training.

**Generalization and leakage controls**: 8training and5evaluation graphs are separate. Expla-Graph instance graphs are disconnected;gold explanation strings are withheld while walks reveal relations. Best checkpoints/monitored evaluation subsets are separate;contamination is unaudited.

**Metrics and baselines**: Greedy accuracy,WebQSP substring Hits@1,and matched text/preview/token controls. Main-table paired correctness t-tests use Bonferroni p≤.05;training-seed variance is excluded.

**Budget**: 8rollouts/prompt,batch32/global256,1000-step limit,response2048/context32768,5hops,recap50;14B uses4H10080GB and about300median seconds/step.

**Version and dates**: 19-page formal PDF,publication month2026-10;first submission and exact revision dates are unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision5475b2d87db0e65715b4c9d40ca7886c8cabb146 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another4 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 8 training graphs (seven node datasets plus one edge dataset; CNY); 540 test nodes (Cora; CNY); 2340 test nodes (WikiCS; CNY); 37745 test nodes (Products; CNY); 20466 test edges (FB15K237; CNY); 554 test graph instances (Expla-Graph; CNY); 1628 test questions (WebQSP; CNY)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1931/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.emnlp-main.1931.pdf) · Lawful main-paper reader;not raw archive · Specific reuse terms unestablished
- [Author Code](https://github.com/superallen13/CNY) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/superallen13/CNY/tree/5475b2d87db0e65715b4c9d40ca7886c8cabb146) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## CE-GAD

**CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models**

[Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.843/)

**Task**: Black-box instruction-following distillation and training efficiency.

**Inputs and outputs**: User prompts in;student answers out. Teacher access provides cached text,without logits.

**Teacher,student and feedback**: GPT-5-Chat answers and online student samples train a1.5B discriminator;student GRPO uses discriminator reward/reference KL. Cached teacher text does not make student trajectories offline.

**Sources and annotation**: Curated LMSYS-Chat-1M-Clean subset;actual training-prompt/teacher-query counts are unknown.1M names the source corpus.

**Training,validation and testing**: Four held-out instruction benchmarks;per-set sizes,deduplication and checkpoint-selection splits are unestablished. Validation batch600/evaluation every50steps are separate.

**Generalization and leakage controls**: 7B step profiling uses matched hardware,but output lengths/discriminator update frequencies differ. Leakage and judge order are unaudited.

**Metrics and baselines**: GPT-4o per-set scores/four-set mean;Qwen7B .4959/.4816/.4665 correspond to CE-GAD/GAD/base. Relative percentages,pp and seconds/step remain separate.

**Budget**: 8H200,2epochs,batch256,4rollouts,2048/1536tokens,actor lr1e-6/critic5e-6.212.9→26.1seconds/step excludes complete teacher-cache/full-run budgets.

**Version and dates**: 10-page formal Findings PDF,publication month2026-10;first/exact revision dates are unknown.

**Licences and access**: Open formal paper;author code,fixed-source licence and teacher-cache/data access terms are unestablished.

**Scale and units**: 4 student configurations (three Qwen scales plus Llama; CE-GAD); 4 evaluation sets (instruction following; CE-GAD); 16 model-by-set cells (main table; CE-GAD); 600 validation batch examples (not per-test-set size; CE-GAD); 2 training epochs (reported configuration; CE-GAD)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.843/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf) · Lawful main-paper reader;not raw archive · Specific reuse terms unestablished

## CPSD

**CPSD: Counterfactual Patches Self-Distillation in RLVR**

[Paper](https://aclanthology.org/2026.findings-emnlp.2079/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2079.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2079/)

**Task**: In-group localized self-distillation for verifiable reasoning.

**Inputs and outputs**: Task prompts in;JSON,MCQ answers or code out;rules/unit tests supply reward.

**Teacher,student and feedback**: Current Qwen3-8B/4B policies sample8rollouts/prompt. Mixed groups use successful responses as privileged EMA-teacher context to distil failed-student prefixes;without success only GRPO applies.

**Sources and annotation**: Tool-use4046training examples;SciKnowEval biology450/chemistry1890/physics720/materials841;LCB-v6 lists131training examples. Corpus size differs from rollouts/step.

**Training,validation and testing**: Validation sizes are68/50/210/80/94;LCB-v6 test has131. Peak selection within50/150steps uses reported splits;LCB train/test sample relationship is unestablished.

**Generalization and leakage controls**: Two backbones/six tasks. SDPO means this paper’s first-success/global-JS implementation. Static SEM and online probes have different counting scopes;pretraining contamination is unaudited.

**Metrics and baselines**: mean@16 and peak@50/150,with unweighted six-task means. Report peak-end gaps separately;final and best checkpoints are distinct,without independent training-seed CI.

**Budget**: 4H200,150steps/task,3–6hours,lr3e-6/batch32/8rollouts/response8192. Local top100rank loss retains full forward costs.

**Version and dates**: 17-page formal Findings PDF,publication month2026-10;first/exact revision dates are unknown.

**Licences and access**: Open formal paper;author code,fixed-source licence and dataset-specific terms are unestablished;paper environments are not executed.

**Scale and units**: 4046 training examples (tool-use; CPSD); 68 validation examples (tool-use; CPSD); 450 training examples (biology; CPSD); 1890 training examples (chemistry; CPSD); 720 training examples (physics; CPSD); 841 training examples (materials; CPSD); 131 training examples (LCB-v6;sample overlap unestablished; CPSD); 131 test examples (LCB-v6;sample overlap unestablished; CPSD); 150 training steps per task/method (fixed step budget; CPSD)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.2079/) · Open official proceedings · Specific article reuse terms unestablished
- [PDF](https://aclanthology.org/2026.findings-emnlp.2079.pdf) · Lawful main-paper reader;not raw archive · Specific reuse terms unestablished

## RA-MOPD

**Rubric-Aware Multi-Expert Online Policy Distillation for Chinese Elementary School Essay Writing**

[Paper](https://aclanthology.org/2026.emnlp-main.1115/) · [PDF](https://aclanthology.org/2026.emnlp-main.1115.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1115/) · [Code](https://github.com/TW-NLP/MOPD)

**Task**: Teacher-reviewable elementary Chinese essay generation,four genres/eight rubric dimensions.

**Inputs and outputs**: Topic,genre and target length in;Genre line/essay out. Teacher-review support is evaluated,without student learning-outcome tests.

**Teacher,student and feedback**: Four GRPO experts and4B/1.7Bstudents;weighted reverse KL at student-rollout prefixes,top2probability mixing,and no offline CE stream.

**Sources and annotation**: 10746raw→8268cleaned→6000balanced essays,1500per genre. Two annotators independently score two dimensions;another resolves large disagreements.

**Training,validation and testing**: Each genre has900train/300val/300test,prompt-disjoint hash seed42. SFT retains1885of3600. Stage4 lists2epochs/900prompts;the relationship to full-corpus scope is unclear.

**Generalization and leakage controls**: CGM matrix/τ selection use validation:main text300/genre,appendix150+150roles. Training seeds42/123/456. Exact deduplication/PII checks are reported;semantic leakage is unaudited.

**Metrics and baselines**: 8-Avg is the unweighted eight-dimension mean;routing is parsed genre accuracy.1200-prompt paired bootstrap uses10000replicates. Six-teacher human/CRS,GPT4.1/GPT5.5 and BERTScore protocols stay separate.

**Budget**: Stage4 uses4H800,11hBase/15hRA,rollout512/lr2e-6/batch2/device,RW-KL every5steps/10chunks. Full-pipeline SFT/RM/four-expert costs are separate.

**Version and dates**: 23-page formal PDF,publication month2026-10;exact first/revision dates are unknown.

**Licences and access**: Article, dataset and model terms follow their official entries. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

**Scale and units**: 6000 annotated essays (balanced corpus; RA-MOPD); 3600 training essays (four-genre full split; RA-MOPD); 1200 validation prompts (full split; RA-MOPD); 1200 test prompts (full split; RA-MOPD); 1885 SFT examples (high-score filtered training subset; RA-MOPD); 6 teacher raters (independent human evaluation; RA-MOPD)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1115/) · Official proceedings metadata · Article terms require source-specific review
- [Read body](https://aclanthology.org/2026.emnlp-main.1115.pdf) · Actual main-body reader scope;not raw archive · Article terms require source-specific review
- [Author Code](https://github.com/TW-NLP/MOPD) · Author project entry;scientific statements use the linked paper version · Code licence scope unestablished


## pi-Flow

**pi-Flow: Policy-Based Few-Step Generation via Imitation Distillation**

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.14974v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [Code](https://github.com/Lakonik/piFlow)

**Task**: Continuous-flow trajectory imitation and few-network-call image generation.

**Inputs and outputs**: Noise/class or caption inputs;student policies output velocities for image integration.

**Teacher,student and feedback**: Teacher-velocity L2 at student-visited states;FLUX mixes teacher coverage1→0,while Qwen uses policy trajectories.

**Sources and annotation**: ImageNet class data;2.3Mone-megapixel images captioned by Qwen2.5-VL. Data-free omits image inputs while retaining captions.

**Training,validation and testing**: 10000COCO2014validation captions,3200HPSv2prompts and1120OneIG prompts. Training/evaluation semantic deduplication and independent checkpoint selection are unknown.

**Generalization and leakage controls**: Compare students of the same teacher. FLUXschnell has a different closed teacher;it is not a direct matched-teacher comparison. Separate40KImageNet ablations from140Kmain results;pretraining contamination is unaudited.

**Metrics and baselines**: FID/IS/precision/recall,pFID/CLIP/VQA/HPS and five OneIG axes. Real-referenced COCO and teacher-referenced HPS FIDs stay separate;NFE,seconds and policy integration are distinct.

**Budget**: DiT lr5e-5/batch4096/main140Kor24Ksteps;FLUX3K/Qwen9K,lr1e-4/batch256/rank256,and2or4intermediate states. Total GPUh is unknown.

**Version and dates**: First2025-10-16;read arxivv3HTML2026-02-19. The ICLR2026proceedings record is published;exact publication month/day are unknown,and its PDF was not read.

**Licences and access**: Article, dataset and model terms follow their official entries. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

**Scale and units**: 2300000 captioned training images (one megapixel each;data-dependent setting; pi-Flow); 10000 evaluation prompts (COCO2014validation; pi-Flow); 3200 evaluation prompts (HPSv2; pi-Flow); 1120 evaluation prompts (OneIG-Bench; pi-Flow); 2 intermediate states per forward (default;FLUX uses4; pi-Flow)

- [Formal Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · Official proceedings metadata · Article terms require source-specific review
- [Read body](https://arxiv.org/html/2510.14974v3) · Actual main-body reader scope;not raw archive · Article terms require source-specific review
- [Author Code](https://github.com/Lakonik/piFlow) · Author project entry;scientific statements use the linked paper version · Code licence scope unestablished


## StepOPSD

**StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning**

[Paper](https://aclanthology.org/2026.findings-emnlp.209/) · [PDF](https://aclanthology.org/2026.findings-emnlp.209.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.209/)

**Task**: Step credit assignment for embodied actions and search QA.

**Inputs and outputs**: Environment history/prompts in;actions/reasoning out. Observation tokens are excluded from shaping.

**Teacher,student and feedback**: Actual student rollouts;stale teacher refreshed every10steps,successful-peer privilege or correctness fallback;λ0after50steps.

**Sources and annotation**: ALFWorld has3827tasks/six categories overall;Search training usesNQ/Hotpot. Corpus size,prompts/batch and rollouts are distinct units.

**Training,validation and testing**: Standard ALF splits with unestablished exact counts;five other Search sets are out-of-domain. Checkpoint/αselection splits and per-set counts are unknown.

**Generalization and leakage controls**: Two backbones;missing environments in additionalα=.05runs stay missing. Local-error explanations are diagnostics,without randomized causal experiments/contamination audits.

**Metrics and baselines**: ALF success/Search accuracy,with separate six-category/seven-set means. Heat79.1,Trivia61.6 and Hotpot40.4 use different configurations and are not merged into one row.

**Budget**: 150-step limit/4A800;ALF16prompts×8rollouts/2048+512tokens;Search128prompts/4096. Later teacher diagnostics still incur work;GPUh is unknown.

**Version and dates**: 11-page formal Findings PDF,publication month2026-10;exact first/revision dates are unknown.

**Licences and access**: Open formal paper;author source/licence,search-index version and access conditions are unestablished.

**Scale and units**: 3827 tasks in complete benchmark (ALFWorld;not evaluation-split size; StepOPSD); 6 task categories (ALFWorld; StepOPSD); 7 evaluation sets (Search-QA; StepOPSD); 150 maximum training steps (reported budget; StepOPSD); 10 steps per teacher refresh (stale policy; StepOPSD); 50 steps until shaping decays to zero (diagnostics continue; StepOPSD)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.209/) · Official proceedings metadata · Article terms require source-specific review
- [Read body](https://aclanthology.org/2026.findings-emnlp.209.pdf) · Actual main-body reader scope;not raw archive · Article terms require source-specific review

## X3-OPD

**X3-OPD: Distilling Reasoning into Large Audio-Language Models via On-Policy Alignment**

[Paper](https://aclanthology.org/2026.emnlp-main.1917/) · [PDF](https://aclanthology.org/2026.emnlp-main.1917.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1917/)

**Task**: Cross-modal audio reasoning distillation.

**Inputs and outputs**: Student waveform/question inputs produce CoT/answers;teacher inputs include paired text/question/gold answer. Deployment lacks gold.

**Teacher,student and feedback**: 30B-A3Bstudent/frozen235B-A22Bteacher;student-prefix token log ratios/asynchronous importance weights. Separate the short offline warm-start.

**Sources and annotation**: Tier sizes27.8K/32K/12Kinstances. Tier1usesTulu3/NaturalReasoning,24kHzTTS/ASR WER≤5%;Tier2AudioCaps/Clotho with5%human review;Tier3IEMOCAP/MELD prosodic descriptions.

**Training,validation and testing**: 12Kwarm-start samples use5:3:2tiers;later batches mix all tiers. Exact per-source splits,deduplication and independent selection sizes are unknown.

**Generalization and leakage controls**: Matched-student SFT/GKD/drop-tier controls;audio-visual/video transfer and pure-perception regressions remain separate. Contamination is unaudited.

**Metrics and baselines**: MMSU/MMAU/BBA accuracy and MMAR Rubrics/CRS stay separate. BBA+5.7pp/Music−2.5pp are point changes,not CI;no independent reproduction.

**Budget**: 32H20/4rollouts/batch256/micro4,OPD lr2e-6;warm-start1epoch/batch128/lr1e-5. Total steps,teacher calls and GPUh are unestablished.

**Version and dates**: 14-page formal EMNLP PDF,publication month2026-10;first/exact revision dates unknown.

**Licences and access**: Open paper;author source entry and redistribution terms for synthetic/real audio/captions are unestablished.

**Scale and units**: 27800 paired instances (Tier1; X3-OPD); 32000 paired instances (Tier2; X3-OPD); 12000 paired instances (Tier3; X3-OPD); 12000 warm-start instances (subset,not additional corpus; X3-OPD); 5 percent of Tier2 (human-reviewed subset; X3-OPD)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1917/) · Open official proceedings · Article terms require source-specific review
- [PDF](https://aclanthology.org/2026.emnlp-main.1917.pdf) · Actual selected reader scope;not raw archive · Article terms require source-specific review

## FDSD

**Full-Distribution Self-Distillation for Optimizing Soft Latent Reasoning**

[Paper](https://aclanthology.org/2026.findings-emnlp.1972/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1972.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1972/)

**Task**: Off-policy distribution projection for soft latent reasoning.

**Inputs and outputs**: Math inputs produce concept-embedding sequences/final discrete answers;updates replay old soft trajectories.

**Teacher,student and feedback**: No external teacher;ptis an old-rollout dense pseudo-label. Negative advantages reverse projection;implementation coefficients are detached.

**Sources and annotation**: Standard GSM8K/MATH training sets,with unestablished exact used sizes. Verify strings after the first####by exact match.

**Training,validation and testing**: MATH500has500questions;Olympiad has675figure-free questions. OOD:HellaSwag/ARC-Challenge/MMLU. Independent checkpoint selection/semantic deduplication are unestablished.

**Generalization and leakage controls**: Shared-pipeline HRPO/SoftToken/GRPO,soft-infer and component controls. Old-policy staleness/rollout-strategy dependence remain explicit;old trajectories are not relabeled fresh OPD states.

**Metrics and baselines**: 3independent runs,32sampled decodes/1greedy per run,means/SD. Cellwise Welch p-values have no established multiplicity correction. Separate OOD/math and greedy/sampled settings.

**Budget**: 8epochs/lr1e-6/batch256or512/4or8rollouts,output512or1024,LoRA32. Single-A1001.5B82+40versus88+43seconds is stable-iteration profiling.

**Version and dates**: 13-page formal Findings PDF,publication month2026-10;first/exact revision dates unknown.

**Licences and access**: Open paper;author Code,specific fixed-version data/software licences and complete environment are unestablished.

**Scale and units**: 500 test questions (MATH500; FDSD); 675 figure-free test questions (OlympiadBench; FDSD); 3 independent runs per configuration (training/evaluation scope; FDSD); 32 stochastic decoding trials per run (not training seeds; FDSD); 8 training epochs (reported configuration; FDSD)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.1972/) · Open official proceedings · Article terms require source-specific review
- [PDF](https://aclanthology.org/2026.findings-emnlp.1972.pdf) · Actual selected reader scope;not raw archive · Article terms require source-specific review

## Pivot-SD

**Pivot-SD: Efficient Self-Distillation for Masked Diffusion Language Models**

[Paper](https://aclanthology.org/2026.emnlp-main.2146/) · [PDF](https://aclanthology.org/2026.emnlp-main.2146.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2146/)

**Task**: Offline local-credit comparison for masked dLMs.

**Inputs and outputs**: Prompts in;frozen-model denoising states/token commitments form supervision;math answers/code out.

**Teacher,student and feedback**: One-time frozenθ0trajectory collection;fixed Dpivot CE/UL updates,without online teacher rescoring.

**Sources and annotation**: 200questions/4rollouts=800trajectories per source,GSM8K/MATH/AceCode training;math exact answers/code tests verify outcomes.

**Training,validation and testing**: MATH500/HumanEval+/MBPP+evaluation;codeλuses about100held-out examples. Report500/1000checkpoints;complete independent checkpoint selection is unknown.

**Generalization and leakage controls**: Dream7B/source-domain transfer. Three runs resample questions/trajectories/seeds;512-token/extended-RL settings use one run. Keep uncertainty scopes separate.

**Metrics and baselines**: 256/512-token accuracy;MATH37.47/HE+40.43. MBPP+1SDintervals overlap;1SD is not95%CI,and single-run length transfer does not estimate training variance.

**Budget**: 2L40,1000offline steps/batch8,generation2.5h+training.3h.22.9h belongs to5000RLsteps,not matched budget.

**Version and dates**: 17-page formal EMNLP PDF,publication month2026-10;first/exact revision dates unknown.

**Licences and access**: Open paper;future MIT-source plans are separate from actual entry/fixed-commit licensing. Source availability is unestablished.

**Scale and units**: 200 training questions per source (small-budget setting; Pivot-SD); 4 rollouts per training question (frozen-base collection; Pivot-SD); 800 trajectories per source (fixed pool; Pivot-SD); 100 approximate held-out code examples (negative-weight selection; Pivot-SD); 3 whole-pipeline reruns (256-token controlled setting; Pivot-SD); 1000 offline optimizer steps (main budget; Pivot-SD)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.2146/) · Open official proceedings · Article terms require source-specific review
- [PDF](https://aclanthology.org/2026.emnlp-main.2146.pdf) · Actual selected reader scope;not raw archive · Article terms require source-specific review

## RoCo-ACE

**RoCo-ACE: Rollout-Conditioned Online Distillation for Retention-Aware Knowledge Injection**

[Paper](https://aclanthology.org/2026.emnlp-main.1840/) · [PDF](https://aclanthology.org/2026.emnlp-main.1840.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1840/)

**Task**: Multimodal knowledge injection and capability retention.

**Inputs and outputs**: Question/optional image in,factual answer out;teacher additionally sees authoritative references.

**Teacher,student and feedback**: Same-architecture EMA teacher scores student-sampled prefixes;reference-anchor CE uses reference prefixes separately.

**Sources and annotation**: EVOKE entity/news references and MLLM-CL VP/Sci;deterministic token-level anchors without external NER.

**Training,validation and testing**: Use the3released train/test splits without resampling;exact sizes and validation selection are unestablished.

**Generalization and leakage controls**: 6held-out retention sets excluded from training;mismatched-reference/fixed-teacher/ACE-only controls;independent contamination audit unknown.

**Metrics and baselines**: Separate injection/retention accuracy:EVOKE27.6/56.5,base16.4/57.2. A30B-A3B binary judge scores open responses;CI unknown.

**Budget**: 5epochs/16PPU/about22h versus SDFT20h/SFT10h.1rollout,EMA.999,generation1024;not independently reproduced cost.

**Version and dates**: 23-page formal EMNLP PDF,publication month2026-10;first submission and exact revision dates unknown.

**Licences and access**: Open official paper;source entry and redistribution terms for underlying data are unestablished.

**Scale and units**: 3 injection settings (EVOKE/VP/Sci; RoCo-ACE); 6 held-out retention benchmarks (separate axes; RoCo-ACE); 1 rollout per prompt (online collection; RoCo-ACE); 16 PPU accelerators (reported runtime hardware; RoCo-ACE)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1840/) · Open official proceedings · Article terms require source-specific review
- [PDF](https://aclanthology.org/2026.emnlp-main.1840.pdf) · Actual selected reader scope;not raw archive · Article terms require source-specific review

## RSTG

**Distill Where You Fail: Recovering Learning Signals of Negative RL-Groups from Adaptive Teacher Guidance**

[Paper](https://aclanthology.org/2026.emnlp-main.2089/) · [PDF](https://aclanthology.org/2026.emnlp-main.2089.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2089/)

**Task**: Selective online distillation for all-failed RL groups.

**Inputs and outputs**: Math/code prompt in,solution/code out;teacher scores student prefixes and separately provides correct references.

**Teacher,student and feedback**: Qwen3students1.7B/4B with4B-2507teacher;Qwen2.5student3B/14Bteacher. Separate dense OPD from offline SFT.

**Sources and annotation**: 57K DeepMath problems with difficulty≥6and25K Eurus-RL-Code examples. Select shortest correct of8teacher samples.9K/2K are nested diagnostic subsets.

**Training,validation and testing**: AIME24/25,MATH500,Olympiad,APPS500sample and MBPP+;validation,deduplication and exact3difficulty allocation of500items unknown.

**Generalization and leakage controls**: 3model pairs,math/code transfer and weighting/token/SFT ablations.16/4decodes do not estimate independent training variance.

**Metrics and baselines**: 4math/2code benchmark means and individual accuracy;55.39versus51.37. CI and independent seeds unknown.

**Budget**: 8A100,550math/400code steps,batch256/8rollouts. Keep8-sample reference construction separate from the appendix1-sample cost estimate.

**Version and dates**: 14-page formal EMNLP PDF,publication month2026-10;first/exact revision dates unknown. Preserve PDF/metadata bylines separately.

**Licences and access**: Open official paper;author Code,data redistribution terms and complete environment unestablished.

**Scale and units**: 57000 math training problems (difficulty-filtered source; RSTG); 25000 code training examples (separate task training; RSTG); 9000 diagnostic problems (nested student-failure subset; RSTG); 2000 diagnostic problems (teacher-perfect nested subset; RSTG); 500 APPS test problems (exact difficulty allocation unknown; RSTG); 16 decodes per math problem (evaluation; RSTG); 4 decodes per code problem (evaluation; RSTG)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.2089/) · Open official proceedings · Article terms require source-specific review
- [PDF](https://aclanthology.org/2026.emnlp-main.2089.pdf) · Actual selected reader scope;not raw archive · Article terms require source-specific review

## MENTOR

**MENTOR: Reinforcement Learning via Flexible Teacher-Optimized Rewards for Tool-Use Distillation**

[Paper](https://aclanthology.org/2026.emnlp-main.1286/) · [PDF](https://aclanthology.org/2026.emnlp-main.1286.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1286/) · [Code](https://github.com/choics2623/MENTOR-RL)

**Task**: Online tool-behavior policy distillation.

**Inputs and outputs**: Math prompt/tools in,reasoning/calls/observations/final answer out;OOD tasks introduce retrieval tools.

**Teacher,student and feedback**: Frozen235Bteacher supplies verified references;10online student rollouts receive teacher-set/correctness/execution rewards,without claiming token-level teacher KL.

**Sources and annotation**: AceReason-Math source questions;gold-answer filtering retains1.27Ksuccessful single/multi-turn teacher trajectories. Original question count unestablished.

**Training,validation and testing**: 6math test sets;BFCL5088,Hotpot2000/2Wiki2000/Bamboogle125OOD tests. Validation/semantic deduplication unknown.

**Generalization and leakage controls**: Transfer math training to unseen tools;compare Outcome/Strict and5flexible rewards. Baselines are reimplemented in the same GRPO setup.

**Metrics and baselines**: Math/RAG macro means,BFCL official weighted accuracy;AS=1−Jensen-Shannon distance. Separate10-run main results from single-training/3-evaluation ablations.

**Budget**: 8H10080GB/2epochs/batch16/10rollouts;preprocessing1h+RL6h/about7h versus SFT1h+2h/about3h.

**Version and dates**: 31-page formal EMNLP PDF,publication2026-10;first/exact revision dates unknown. Preserve Sunjin/SunJin case by source.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revisiona15859124280e981259f544b6e526708b85c9cce has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels areMIT,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Python policy internals are outside this selection. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

**Scale and units**: 1270 verified teacher trajectories (training,not source question count; MENTOR); 5088 BFCL test items (OOD; MENTOR); 2000 HotpotQA test questions (OOD; MENTOR); 2000 2WikiMultiHopQA test questions (OOD; MENTOR); 125 Bamboogle test questions (OOD; MENTOR); 10 student rollouts per question (RL collection; MENTOR); 3 evaluation runs (single-training ablations; MENTOR)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.1286/) · Open official proceedings · Article terms require source-specific review
- [PDF](https://aclanthology.org/2026.emnlp-main.1286.pdf) · Actual selected reader scope;not raw archive · Article terms require source-specific review
- [Selected author revision](https://github.com/choics2623/MENTOR-RL/tree/a15859124280e981259f544b6e526708b85c9cce) · Immutable commit;bounded source selection · MIT;component-specific scope


## RLAD

**Reinforcement-aware Knowledge Distillation for LLM Reasoning**

[Paper](https://proceedings.mlr.press/v306/zhang26bw.html) · [PDF](https://arxiv.org/pdf/2602.22495v3) · [Formal](https://proceedings.mlr.press/v306/zhang26bw.html)

**Task**: Online teacher guidance in logical/long-context mathematical RL.

**Inputs and outputs**: Questions in,student reasoning/answers out;teacher scores student prefixes. Deploy only the student.

**Teacher,student and feedback**: Geometric teacher/old-student anchor with advantage-weighted TRRD and a separate reference KL;defaultα.5.

**Sources and annotation**: K&K logic training;105KSkywork-OR1math;GSM8K/MATH train splits for coefficient ablations. Retain source-specific data scope.

**Training,validation and testing**: PPL2–PPL8and5math benchmarks;AIME24serves both checkpoint selection and reported evaluation,without independent held-out selection.

**Generalization and leakage controls**: Base/post-trained,8K/30K and weak-teacher controls;complete semantic deduplication/contamination audit unknown.

**Metrics and baselines**: Separate Mean@32/Pass@32/STD@32. Weak-teacher.946versus.950does not establish lossless equivalence. Preserve table/prose numeric conflicts.

**Budget**: Logic8H200,math64H200/up to5epochs;32H200profile567.4versus491.2s,about15.5% distinct from prose12%.

**Version and dates**: First2026-02-26,readv3dated2026-06-17. Formal ICML2026identity/conference2026-07;exact proceedings publication month unknown and formal PDF uninspected.

**Licences and access**: Read arxivHTML CC BY4.0;formal-version redistribution terms require separate review. Author Code/complete environment unestablished.

**Scale and units**: 105000 math training samples (Skywork-OR1; RLAD); 7 logic difficulty subsets (PPL2–PPL8; RLAD); 32 decoding runs (evaluation,not training seeds; RLAD); 64 H200 GPUs (math training; RLAD); 32 H200 GPUs (batch profiling only; RLAD)

- [Formal Paper](https://proceedings.mlr.press/v306/zhang26bw.html) · Verified PMLR primary identity · Formal-paper redistribution terms require separate review
- [Read arxiv HTML](https://arxiv.org/html/2602.22495v3) · Actual selected reader scope;not raw archive · CC BY4.0
- [arxiv PDF](https://arxiv.org/pdf/2602.22495v3) · Linked version;not newly inspected PDF · Version-specific article terms

## SCoRe

**Student-Centered Distillation Narrows the Agentic Gap Between Small and Large LLMs**

[Paper](https://proceedings.mlr.press/v306/lyu26j.html) · [PDF](https://arxiv.org/pdf/2509.14257v3) · [Formal](https://proceedings.mlr.press/v306/lyu26j.html) · [Code](https://github.com/haruhi-sudo/SCoRe)

**Task**: Online agent behavior distillation with localized teacher corrections.

**Inputs and outputs**: Questions/code interpreter/search snippets in,Thought-Code-Observation trajectories/final answer out.

**Teacher,student and feedback**: 72Bteacher corrects initialized-student errors;online student suffixes at fixed prefixes receive teacher key-action rewards. Separate MPS/SFT from online GRPO.

**Sources and annotation**: Tool-Star and related sources;BC2031search/2080math,SFT4990/5019,RL5271/5639all count trajectories,not unique-question totals.

**Training,validation and testing**: Separate20%teacherBC/80%MPSproportions from actual stage-specific trajectory counts. AIME30each;3factual sets200each plus Bamboogle125;deep-search103/500/200/100queries.

**Generalization and leakage controls**: Training includes WebWalker;the unseen-search claim does not establish zero test overlap. Up to8steps/search snippets without browser navigation;independent contamination audit unknown.

**Metrics and baselines**: 72Bjudge for math/deep search,factual token F1 and separate appendix EM.5AIMEevaluation repeats are not training seeds;mixed mean52.3is not a single accuracy metric.

**Budget**: 8H20/3epochs/16rollouts/global128;correction/SFT costs separate.811/1260tokens per intervention are not full-pipeline cost;GPUh unknown.

**Version and dates**: First2025-09-12,readv3dated2026-07-23,author-labelled camera-ready with explicit title change. Formal ICML2026identity;proceedings publication month unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision bdcedbe93db27e361215a17b80686fff2ce44b9c has a 3-file selection covering Python/shell interfaces from verified immutable directory items: RL/setup.py, RL/verl/base_config.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 2031 search trajectories (BC initialization; SCoRe); 2080 math trajectories (BC initialization; SCoRe); 4990 search trajectories (correction SFT; SCoRe); 5019 math trajectories (correction SFT; SCoRe); 5271 search trajectories (RL; SCoRe); 5639 math trajectories (RL; SCoRe); 30 AIME problems per year (evaluation; SCoRe); 200 QA pairs per source (HotpotQA/2Wiki/Musique; SCoRe); 125 Bamboogle QA pairs (evaluation; SCoRe); 103 GAIA queries (text-only evaluation; SCoRe); 500 HLE queries (text-only evaluation; SCoRe); 200 WebWalker queries (evaluation overlap unestablished; SCoRe); 100 xBench queries (text-only evaluation; SCoRe)

- [Formal Paper](https://proceedings.mlr.press/v306/lyu26j.html) · Verified PMLR primary identity · Formal-paper redistribution terms require separate review
- [Read arxiv HTML](https://arxiv.org/html/2509.14257v3) · Actual selected reader scope;not raw archive · arxiv perpetual non-exclusive licence
- [arxiv PDF](https://arxiv.org/pdf/2509.14257v3) · Linked version;not newly inspected PDF · Version-specific article terms
- [Author Code](https://github.com/haruhi-sudo/SCoRe) · Fixedcommit selected text source verified;unacquired files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/haruhi-sudo/SCoRe/tree/bdcedbe93db27e361215a17b80686fff2ce44b9c) · Immutable commit;bounded source selection · Apache-2.0;component-specific scope


## PURL

**Positive–Unlabeled Reinforcement Learning Distillation for On-Premise Small Models**

[Paper](https://proceedings.mlr.press/v306/kou26a.html) · [PDF](https://arxiv.org/pdf/2601.20687v1) · [Formal](https://proceedings.mlr.press/v306/kou26a.html)

**Task**: Black-box teacher distillation for text generation,mathematical responses and visual question answering.

**Inputs and outputs**: Inputs are prompts and optional images;outputs are student candidate responses and group-matching probabilities.

**Teacher,student and feedback**: A teacher generates an anchor per prompt;local anchor-conditioned evaluation scores K current-student candidates. Stage I SFT and Stage II forward/reference KL are separate;the anchor teacher model identity is unspecified.

**Sources and annotation**: WritingPrompts,CompMath counting/geometry and A-OKVQA MC/rationale;anchors provide positive references and student candidates form unlabeled groups.

**Training,validation and testing**: Six tasks and four backbones;exact training/validation/test counts and split rules are unspecified.

**Generalization and leakage controls**: Compare text and multimodal tasks separately;semantic train/test overlap and independent leakage auditing are unknown.

**Metrics and baselines**: Raw/LC are raw/length-controlled win rates against GPT-4o. Use explicit Table2 backbone rows;Qwen2.5-7B Geometry .724/.709 versus SFT .613/.583.

**Budget**: K candidates and anchor caching control query budgets;complete hyperparameters,hardware,GPUh,seeds and confidence intervals are unknown. Count the teacher query inside Algorithm1 separately.

**Version and dates**: First submission2026-01-28;readv1 PDF displays January29,with an August24 HTML date artifact. Formal PMLR2026 identity is verified;publication month is unknown.

**Licences and access**: The arxiv article uses a perpetual non-exclusive licence;formal PDF terms require separate review. Author Code is unknown;dataset licences require separate verification.

**Scale and units**: 6 tasks (evaluation task groups; PURL); 4 student backbones (distinct backbone configurations; PURL); 22 pages (actually read arxivv1 PDF; PURL); 33 pages (formal PDF extent;body uninspected; PURL)

- [Formal Paper](https://proceedings.mlr.press/v306/kou26a.html) · Verified official primary identity · Version-specific article permissions
- [Read PDF](https://arxiv.org/pdf/2601.20687v1) · Actual selected reader scope;not raw archive · Article-specific permissions;arxiv perpetual non-exclusive licence for PURL

## EDGE

**EDGE: Experience-Distillation for Guided Exploration in Agentic Reinforcement Learning**

[Paper](https://aclanthology.org/2026.emnlp-main.624/) · [PDF](https://aclanthology.org/2026.emnlp-main.624.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.624/) · [Code](https://github.com/xvolcano02/EDGE)

**Task**: Experience-conditioned self-distillation for environment-agent RL and multi-hop QA.

**Inputs and outputs**: Inputs are task instructions/environment observations or QA contexts;outputs are multi-turn actions and answers.

**Teacher,student and feedback**: The same policy plus experience is a stop-gradient teacher;top20 approximate reverse KL is applied at plain-student prefixes. Reward differences between4+4 trajectories gate RL and distillation.

**Sources and annotation**: ALFWorld tasks,WebShop product interactions and multi-hop QA;experience is updated through outcomes and reflection,with Qwen3-Embedding 0.6B retrieval.

**Training,validation and testing**: ALFWorld3827 is an environment task pool;WebShop1.1M counts products. Exact used train/validation/test task counts are unknown.

**Generalization and leakage controls**: Compare environments and QA separately;semantic train/test deduplication is unknown. Inference scaffold removal gives90.4→86.8.

**Metrics and baselines**: ALFWorld SR90.4±2.2;WebShop SR82.6±3.8 is distinct from score89.6. Experience-augmented environment methods use3-seed mean±SD;QA metric details are unknown.

**Budget**: 8 A10080GB,200 steps,G8;417.72 versus347.12 seconds per step profiles7B ALFWorld. Full GPUh is unknown.

**Version and dates**: Formal EMNLP2026 main PDF,published2026-10;first-submission and revision dates are unknown.

**Licences and access**: Article,dataset and model terms retain their official-entry scopes. The author revision c91bfbfd5d5e0d843b875910bfac21f798506766 has a 3-file selection covering dependency installation configuration; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

**Scale and units**: 8 rollouts per group (4conditioned+4plain; EDGE); 3827 environment tasks (ALFWorld pool;not used training count; EDGE); 1100000 catalogue items (WebShop products; EDGE); 3 random seeds (experience-augmented environment results; EDGE); 200 training steps (reported configuration; EDGE)

- [Formal Paper](https://aclanthology.org/2026.emnlp-main.624/) · Verified official primary identity · Version-specific article permissions
- [Read PDF](https://aclanthology.org/2026.emnlp-main.624.pdf) · Actual selected reader scope;not raw archive · Article-specific permissions;arxiv perpetual non-exclusive licence for PURL
- [Author Code](https://github.com/xvolcano02/EDGE) · Fixedcommit selected source/launcher text;unacquired requested files listed separately · Selected licence/header/component scope;repository-wide terms require separate review
- [Selected author revision](https://github.com/xvolcano02/EDGE/tree/c91bfbfd5d5e0d843b875910bfac21f798506766) · Immutable commit;bounded source selection · MIT;component-specific scope


## SGCD

**Skill-Guided Continuation Distillation for GUI Agents**

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1566/)

**Task**: Desktop GUI state recovery,skill continuations and iterative imitation learning.

**Inputs and outputs**: Inputs are instructions,screenshots and actual student-execution prefixes;outputs are continuation GUI actions and final states.

**Teacher,student and feedback**: The same policy with Gemini3Pro-constructed skills supplies successful continuations,filtered by verifier/judge and trained with prefix-masked fixed-target SFT. Related comparison outside the core quota.

**Sources and annotation**: 1432 generated tasks:OS88/Office458/Daily188/Professional287/Workflow411. Table9 lists9apps+multi-app,distinct from the appendix10apps wording.

**Training,validation and testing**: 1432 training tasks are claimed separate from OSWorld Verified.142 failed tasks form the continuation evaluation subset;the full test count is unknown.

**Generalization and leakage controls**: Independent semantic deduplication and cross-application transfer auditing are unknown;interpret full-task and failed-subset results separately.

**Metrics and baselines**: Final30B SR58.4 versus31.9;8B SR55.1 versus32.7;142-subset8B continuation39.2 versus18.9. v0→v1 ablation45.7/29.8 is separate.

**Budget**: 64 H100/8 nodes. Qwen global512/2epochs;STEP global32/3873iterations. GPUh,total teacher tokens,seeds and confidence intervals are unknown.

**Version and dates**: Formal EMNLP2026 Findings PDF,published2026-10;first-submission and revision dates are unknown.

**Licences and access**: Official ACL open article;task,desktop-software and model licences require separate verification. Author Code is unverified;task-example links are separate from method source.

**Scale and units**: 1432 training tasks (generated desktop tasks; SGCD); 142 failed tasks (continuation evaluation subset; SGCD); 9 applications (Table9 separate apps plus multi-app; SGCD); 64 H100 GPUs (reported training hardware; SGCD); 3873 training iterations (STEP10B configuration; SGCD)

- [Formal Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · Verified official primary identity · Version-specific article permissions
- [Read PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf) · Actual selected reader scope;not raw archive · Article-specific permissions;arxiv perpetual non-exclusive licence for PURL

## PMD

**Procedural Memory Distillation: Online Reflection for Self-Improving Language Models**

[Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1) · [Formal](https://neurips.cc/virtual/2026/poster/148323)

**Task**: Training-time procedural-memory self-distillation for verifiable science MCQ and code generation.

**Inputs and outputs**: Inputs are science or coding problems;outputs are reasoned answers or programs. In the main method,memory augments only the training teacher.

**Teacher,student and feedback**: Qwen3-8B/OLMo3-Instruct-7B act as current sampling students and stop-gradient conditioned teachers,using problem-specific successes/failures,insights and global behaviors.

**Sources and annotation**: SciKnowEval uses rule-based answer letters across four subjects;LiveCodeBench v6 uses executable unit tests. External GPT-5.4 abstracts global behaviors;the same student backbone extracts insights.

**Training,validation and testing**: Science train/test:Biology450/50,Chemistry1890/210,Materials841/94,Physics720/80,total3901/434 problems;coding924/131 problems. Preserve the separate C.2 half-training-tests/full-evaluation-tests description.

**Generalization and leakage controls**: Exact problem overlap,temporal filtering and semantic deduplication are unknown. Separate memory-free main evaluation from cross-scale memory-augmented transfer analysis.

**Metrics and baselines**: Science avg@16,coding score@4;retain the conflict between sparse all-tests-pass rewards and Table10 per-unit-test wording. Report maj@k separately from oracle best@k.

**Budget**: 8 H200143GB/20epochs/batch32/G8;37.0 versus53.6seconds/step,54.6 versus54.9GB peak. Account separately for reflection,external abstraction and total GPUh.

**Version and dates**: First submission and read PDF header are2026-07-01v1;arxiv separately lists unread2026-12-03v2. The official2026programme directory and author-organization acceptance page corroborate identity;formal publication month is unknown.

**Licences and access**: Arxiv perpetual non-exclusive licence;read-only reuse of an existing lawful archive with links in public output. Dataset/model terms require separate checks;author Code is unknown.

**Scale and units**: 3901 science training problems (sum of four Table10 subject splits; PMD); 434 science test problems (sum of four Table10 subject splits; PMD); 924 coding training problems (Table10 LiveCodeBench v6; PMD); 131 coding test problems (Table10 LiveCodeBench v6; PMD); 8 rollouts per training prompt (current-policy samples; PMD); 500 behavior entries (global bank capacity; PMD); 24 pages (actually inspected archived arxivv1 PDF extent; PMD)

- [Official programme directory](https://neurips.cc/Downloads/2026) · Exact title/event entry verified;proceedings publication unconfirmed · Official event metadata
- [Author acceptance page](https://www.salesforce.com/ai-research/neurips-2026/) · PMD within accepted papers,above workshop section · Author-organization webpage terms
- [Read article version](https://arxiv.org/pdf/2607.01480v1) · Actual archivedv1read;latestv2unread · Arxiv perpetual non-exclusive distribution licence


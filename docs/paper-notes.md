# Paper analyses

[Catalogue](../README.md)

## Revisiting OPD

**Revisiting On-Policy Distillation: Empirical Failure Modes and Simple Fixes** · COLM 2026 · published

[Paper](https://arxiv.org/abs/2603.25562v2) · [PDF](https://arxiv.org/pdf/2603.25562v2) · [Formal](https://openreview.net/forum?id=uZbZb058bA) · [Code](https://github.com/hhh675597/revisiting_opd)

**Contribution**: Teacher and student distributions are separately normalized on the teacher's top-K support. Truncated reverse KL replaces the single sampled-token signal, with top-p sampling and optional special-token masking for stability.

**Mechanism**: Teacher and student distributions are separately normalized on the teacher's top-K support. Truncated reverse KL replaces the single sampled-token signal, with top-p sampling and optional special-token masking for stability.

**Experimental protocol**: The student is Qwen2.5-7B-Instruct, with OpenThinker3-7B as the mathematics teacher and GiGPO-ALFWorld as the agent teacher. Training uses DAPO; evaluation reports pass@1 on five mathematics benchmarks and ALFWorld success rate.

**Results**: Table 1 raises single-task mathematics average from 36.4 to 41.7. In Table 2, mixed-task mathematics improves from 34.8 to 41.7, a 6.9-percentage-point or approximately 19.8% relative gain; masking reaches 97.7 on ALFWorld but reduces mathematics average to 38.6.

**Conditions and limitations**: This is a truncated teacher-top-K objective: tokens outside the support receive no direct gradient, so it is not full-vocabulary KL. Table 3's matched-top-p AIME24 avg@32 comparison is 21.6 versus 23.6, indicating that the objective change alone does not explain all gains; evaluation top-p must be taken from the relevant protocol, and masking affects only the first occurrence of each specified token. The read arXiv v2 first-page byline lists seven authors; its measurements remain attributed to v2, separately from formal metadata.

**Datasets**: DAPO-Math-17K; MATH500; AIME24/25; Minerva; OlympiadBench; ALFWorld

**Implementation conditions**: The implementation applies separate log-softmax operations on the teacher's top-32 support; its full_reverse label denotes this truncated objective. Optional special-token masking removes only the first occurrence of each specified token and is disabled by default; mathematics-only and mixed-task runs use separate launch configurations.

Read version: arXiv 2603.25562v2. Sections 2–4, Tables 1–4, Appendix A.

[Data protocol](data-protocols.md#revisiting-opd)

## OPCD

**On-Policy Context Distillation for Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2602.12275v2) · [PDF](https://arxiv.org/pdf/2602.12275v2) · [Code](https://github.com/microsoft/LMOps/tree/main/opcd)

**Contribution**: OPCD internalizes experience or system prompts by distilling a context-conditioned frozen teacher on student rollouts generated without that context. The practical reverse-KL approximation uses the student's top-K tokens.

**Mechanism**: OPCD internalizes experience or system prompts by distilling a context-conditioned frozen teacher on student rollouts generated without that context. The practical reverse-KL approximation uses the student's top-K tokens.

**Experimental protocol**: Experiments cover Qwen3, Qwen2.5 and Llama models, with 50 training steps, batch size 128 and a 16,384-token mathematics response limit. Games allow five turns of at most 1,024 tokens each, and random experience selection is compared with validation-filtered selection.

**Results**: For random experience, Table 1 reports 79.7±0.5 on mathematics for Qwen3-8B versus 78.5±0.5 for offline distillation; Table 2's selected-experience comparison is 80.9 versus 79.5. In Table 5, Sokoban scores are 53.9 with the frozen teacher and 18.8 with an updating self-teacher.

**Conditions and limitations**: The ideal objective differs from the mathematics default, which uses top-256 probabilities without renormalization. Experience selection evaluates 1,000 mathematics or 128 game validation examples and therefore incurs additional supervision and selection cost; extraction cost and incomplete evaluation coverage also matter. Appendix A.3 separately selects the highest-test-accuracy checkpoint from saves every two steps, introducing test-set model selection; frozen and updating self-teachers must not be conflated.

**Datasets**: DAPO-Math-17K; Frozen Lake; Sokoban; IFEval; MedMCQA

**Implementation conditions**: The on_policy_merge actor supports different KL directions and optional top-K renormalization. The mathematics default sets kl_renorm_topk=False, which is not overridden by a README description; the relevant configuration uses batch 128, one rollout and a 16,384-token limit, with a teacher fallback.

Read version: arXiv 2602.12275v2. Sections 3–4, Tables 1–5, Appendix A.3.

[Data protocol](data-protocols.md#opcd)

## G-OPD / ExOPD

**Learning beyond Teacher: Generalized On-Policy Distillation with Reward Extrapolation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2602.12125v2) · [PDF](https://arxiv.org/pdf/2602.12125v2) · [Code](https://github.com/RUCBM/G-OPD)

**Contribution**: ExOPD uses the teacher-to-reference log-probability ratio as a dense reward, separating reward weight from the KL constraint. Weights above one extrapolate beyond ordinary OPD.

**Mechanism**: ExOPD uses the teacher-to-reference log-probability ratio as a dense reward, separating reward weight from the KL constraint. Weights above one extrapolate beyond ordinary OPD.

**Experimental protocol**: Same-size experiments use Qwen3-4B NonThinking domain teachers, approximately 57K difficult DeepMath problems or 25K Eurus code examples, and 50 steps with batch 1,024 and one rollout. Mathematics evaluation samples 32 responses and coding evaluation four, with a 16,384-token response limit.

**Results**: Table 1's four-benchmark mathematics average is 46.0 for the teacher, 46.9 after 100 steps of continued RL and 48.0 after 50 ExOPD steps. A weight of 1.25 improves results, whereas 1.5 becomes unstable.

**Conditions and limitations**: Responses become longer, and 50 versus 100 training steps is not a matched-compute comparison. Reward correction requires the pre-RL teacher checkpoint and an additional forward pass; surpassing the teacher is conditional on these experiments, rather than a general guarantee. The released launcher named for 4B instead uses a 1.7B student and 4B RL teacher for three epochs, unlike the paper's 50-step setting.

**Datasets**: DeepMath; Eurus-RL-Code; AIME24/25; HMMT25; HumanEval+; MBPP+; LiveCodeBench v6

**Implementation conditions**: The sampled advantage is λ(log p_teacher−log p_base)−(log p_old_student−log p_base). λ=1 recovers ordinary OPD without reward mixing; the example uses batch 1,024, one rollout, length 16,384, learning rate 1e-5, eight GPUs and 32 mathematics validation samples. The full reference-log-probability worker, datasets and grading pipeline were not completely verified.

Read version: arXiv 2602.12125v2. Section 3.2, Section 4, Table 1, Appendices A–C.

[Data protocol](data-protocols.md#g-opd--exopd)

## SDPO

**Reinforcement Learning via Self-Distillation** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2601.20802v2) · [PDF](https://arxiv.org/pdf/2601.20802v2) · [Formal](https://proceedings.mlr.press/v306/hubotter26a.html) · [Code](https://github.com/lasgroup/SDPO)

**Contribution**: SDPO constructs a stop-gradient self-teacher conditioned on hindsight feedback or another successful response in the same rollout group. It distills that feedback-informed distribution on the student's own trajectories.

**Mechanism**: SDPO constructs a stop-gradient self-teacher conditioned on hindsight feedback or another successful response in the same rollout group. It distills that feedback-informed distribution on the student's own trajectories.

**Experimental protocol**: Experiments use Qwen3-8B and Olmo3-7B, eight rollouts per question, responses up to 8,192 tokens and four GH200 GPUs. Settings without rich feedback use JSD with top-100 support; coding with rich feedback uses reverse KL and top-20 support, with an EMA teacher. The LCBv6 questions were released between February and May 2025.

**Results**: On the 131-question LiveCodeBench v6 subset, public-test feedback is used during training and private tests for validation on the same questions. SDPO obtains avg@4 of 48.8 versus GRPO's 41.2, and reaches GRPO's final performance with approximately four times fewer generated attempts; this is not a fourfold wall-clock speedup.

**Conditions and limitations**: Reported wall-clock measurements exclude initialization and validation, and smaller models do not always improve. The public/private-test protocol is not a disjoint-question generalization test: the paper selects public tests as a random 50% subset of private tests, while the released helper uses a February 2025 date filter that differs from this experimental setup. Wrapper and harness coverage remains incomplete; the official ICML byline's Lejs Deen Behric differs literally from Lejs Behric in the read body.

**Datasets**: SciKnowEval; ToolAlpaca; LiveCodeBench v6

**Implementation conditions**: The trainer collects successful answers by rollout-group identifier, optionally excluding the current response, and combines them with environment feedback; absent feedback and answers produce a zero mask. The actor supports full/top-K matching with tail or renormalization, α=0 forward KL and α=1 reverse KL, and EMA; the example uses eight rollouts, batch 32, learning rate 1e-6, top-20 reverse KL, EMA rate 0.01 and four validation samples.

Read version: arXiv 2601.20802v2. Sections 2–5, especially Section 4; Table 1; Appendices A, D and E.

[Data protocol](data-protocols.md#sdpo)

## SDFT

**Self-Distillation Enables Continual Learning** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2601.19897v2) · [PDF](https://arxiv.org/pdf/2601.19897v2) · [Formal](https://proceedings.mlr.press/v306/shenfeld26a.html) · [Code](https://github.com/idanshen/Self-Distillation)

**Contribution**: A demonstration-conditioned teacher supervises student rollouts generated without demonstrations. The experimental recipe uses an EMA teacher and forward KL, which must be distinguished from the theoretical reverse-KL formulation.

**Mechanism**: A demonstration-conditioned teacher supervises student rollouts generated without demonstrations. The experimental recipe uses an EMA teacher and forward KL, which must be distinguished from the theoretical reverse-KL formulation.

**Experimental protocol**: The default model is Qwen2.5-7B. Experiments cover science, tool use and medicine, plus approximately 200K tokens of newly constructed 2025-disaster knowledge, evaluating new-task acquisition, six existing skills and indirect knowledge transfer.

**Results**: Table 1 reports strict, lenient and out-of-distribution knowledge accuracies of 89, 100 and 98 for self-distillation, versus 80, 95 and 80 for SFT and 91, 100 and 100 for oracle RAG. Retention claims additionally require the three-skill learning curves.

**Conditions and limitations**: The inverse-RL argument assumes that demonstration conditioning induces a better policy, and the constructed knowledge task does not establish universal continual-learning performance. The README names eval_tooluse_simple.py although the available file is eval_tooluse.py; action counters and merged dictionaries do not verify execution order or environment completion. The full medical-Wikipedia pipeline is not released.

**Datasets**: SciKnowEval; ToolAlpaca; HuatuoGPT-o1; HellaSwag; TruthfulQA; MMLU; IFEval; WinoGrande; HumanEval

**Implementation conditions**: The online forward-KL implementation uses α=0 for teacher-to-student KL, a no-gradient teacher updated by EMA at 0.01, and skips the first three loss tokens; the example uses one rollout, length 1,024 and gradient accumulation of 32. Science evaluation uses greedy decoding up to 2,048 tokens and exact XML extraction; tool evaluation uses greedy decoding up to 1,024 tokens and action-counter/merged-dictionary comparison rather than tool execution.

Read version: arXiv 2601.19897v2. Sections 3–5, Table 1, Appendices A and B.

[Data protocol](data-protocols.md#sdft)

## OPSD

**Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2601.18734v4) · [PDF](https://arxiv.org/pdf/2601.18734v4) · [Formal](https://proceedings.mlr.press/v306/zhao26be.html) · [Code](https://github.com/siyan-zhao/OPSD)

**Contribution**: OPSD uses the same model as student and reference-answer-conditioned teacher, matching full-vocabulary distributions on student trajectories. The main recipe freezes the initial teacher, uses forward KL and clips divergence contributions pointwise.

**Mechanism**: OPSD uses the same model as student and reference-answer-conditioned teacher, matching full-vocabulary distributions on student trajectories. The main recipe freezes the initial teacher, uses forward KL and clips divergence contributions pointwise.

**Experimental protocol**: Experiments use Qwen3-1.7B, 4B and 8B with up to 30K OpenThoughts mathematics examples. OPSD uses one rollout and a 1,024-token training limit for 100 steps, whereas GRPO uses eight rollouts and a 16K limit for up to 500 steps; main thinking-mode evaluation reports Avg@12 with a response limit near 38K.

**Results**: In Table 2, Qwen3-1.7B averages 37.1 across three benchmarks initially, 37.7 at GRPO's peak, 42.5 at OPSD step 100 and 43.4 at OPSD's peak. Table 3 reports AIME25 Avg@12 at step 100: 41.1 with forward KL versus 35.0 with reverse KL.

**Conditions and limitations**: Different rollout budgets and peak-checkpoint selection prevent interpreting these figures as a universal compute multiplier. Full-vocabulary matching consumes memory, and Table 4's pass@8 differs from the main Avg@12 metric; versions must remain separate. The 4B launcher uses 30 epochs rather than the paper's 100 steps, and clipping at 0.05 applies to individual vocabulary contributions before summation, not the whole token KL.

**Datasets**: OpenThoughts; AIME24/25; HMMT25

**Implementation conditions**: The frozen-teacher path disables LoRA; β=0 gives teacher-to-student forward KL and λ=1 student rollouts. The example uses LoRA rank/alpha 64/128, batch 4×8, length 1,024, temperature 1.1 and learning rate 5e-6; evaluation allows 38,912 tokens and distinguishes PassN, AvgN and majority vote. An EMA teacher is an alternative, not an additional simultaneous teacher.

Read version: arXiv 2601.18734v4. Sections 3–4, Tables 2–4 and 6, Appendices A, B and D.

[Data protocol](data-protocols.md#opsd)

## DistiLLM-2

**DistiLLM-2: A Contrastive Approach Boosts the Distillation of LLMs** · ICML 2025 · published

[Paper](https://arxiv.org/abs/2503.07067v2) · [PDF](https://arxiv.org/pdf/2503.07067v2) · [Formal](https://proceedings.mlr.press/v267/ko25a.html) · [Code](https://github.com/jongwooko/distillm-2)

**Contribution**: DistiLLM-2 combines skew forward and reverse KL contrastively on teacher- and student-generated responses, with paired-data curation and curriculum-dependent weighting.

**Mechanism**: DistiLLM-2 combines skew forward and reverse KL contrastively on teacher- and student-generated responses, with paired-data curation and curriculum-dependent weighting.

**Experimental protocol**: General instruction experiments use 50K UltraChat prompts and three teacher–student pairs, including Qwen2-7B to Qwen2-1.5B. Mathematics uses MetaMathQA and coding uses WizardCoder; training uses LoRA rank 16, batch 128 and two or three epochs depending on the task.

**Results**: Table 2 reports a mean judge win rate of 58.69 for Qwen2-1.5B versus 56.35 for DistiLLM, a 2.34-percentage-point increase across AlpacaEval, Evol-Instruct and UltraFeedback. GPT-4o/GPT-4o-mini judges and comparison references vary across evaluations.

**Conditions and limitations**: Win rate is not answer accuracy. Appendix D.1/Table 12 separates online, batch-refreshed and offline variants; fixed paired data must not be described as live on-policy sampling at every update. The released Qwen2.5-7B-to-1.5B example uses one epoch, learning rate 5e-5 and 1,024/512 limits, unlike all paper settings; judge failures or unmatched questions are skipped, so parseable coverage and both response orders must accompany reported rates.

**Datasets**: UltraChat200K; AlpacaEval; Evol-Instruct; UltraFeedback; MetaMathQA; GSM8K; MATH; HumanEval; MBPP

**Implementation conditions**: The distillm_v2 loss contrasts chosen/rejected local divergences, gradually changes β from 1 to 1.5 and derives α from sequence-average log-probability differences. Its trainer consumes prebuilt pairs; judging pairs questions by exact text and computes (wins+0.5×ties)/parseable comparisons in both response orders.

Read version: arXiv 2503.07067v2. Sections 3–5, Table 2, Appendices C and D.1/Table 12.

[Data protocol](data-protocols.md#distillm-2)

## GAD

**Black-Box On-Policy Distillation of Large Language Models** · arXiv 2025 · preprint

[Paper](https://arxiv.org/abs/2511.10643v3) · [PDF](https://arxiv.org/pdf/2511.10643v3) · [Code](https://github.com/microsoft/LMOps/tree/main/gad)

**Contribution**: GAD distills a black-box teacher that supplies text only. It jointly trains a student generator and sequence-level discriminator through a Bradley–Terry discriminator loss and GRPO generator updates.

**Mechanism**: GAD distills a black-box teacher that supplies text only. It jointly trains a student generator and sequence-level discriminator through a Bradley–Terry discriminator loss and GRPO generator updates.

**Experimental protocol**: GPT-5-Chat teaches Qwen2.5/Llama students using 200K LMSYS training prompts and 500 held-out LMSYS prompts, with Dolly-500, SelfInst-252 and Vicuna-80 as additional tests. Generator and discriminator share a one-epoch warm-up within three total epochs; batch size is 256 and the response limit is 1,536 tokens.

**Results**: In v3 Table 2, Qwen2.5-14B receives an LMSYS GPT-4o score of 52.1 with GAD, 50.6 with SeqKD and 51.7 for the teacher. Corresponding Table 6 response lengths are 438.9, 319.3 and 329.1 tokens.

**Conditions and limitations**: These are judge scores, not 52.1% accuracy or evidence of universally exceeding the teacher; GAD responses are also longer. Checkpoints are selected for the highest score subject to acceptable length, so selection policy and judge bias affect comparisons; sequence-summed discriminator scores are not length-normalized, but this alone does not establish that length explains every gain. The GPT-judge, human-evaluation and historical checkpoint-selection artifacts are not fully reconciled; the 2026 revision does not change the 2025 first-submission year.

**Datasets**: LMSYS-Chat-1M-Clean; Dolly; SelfInst; Vicuna

**Implementation conditions**: The critic is not a value regressor: teacher and student responses are scored separately, masked scores are summed over each sequence, and the loss is −log sigmoid(R_teacher−R_student); the actor uses GRPO. README warmup, gad and eval branches are distinct, and the gad training branch does not substitute for eval generation scripts. ROUGE logs are diagnostics rather than GPT-4o quality scores.

Read version: arXiv 2511.10643v3. Sections 2–3.4, Table 2, Appendices A/B and Table 6.

[Data protocol](data-protocols.md#gad)

## CRISP

**CRISP: Compressed Reasoning via Iterative Self-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2603.05433v7) · [PDF](https://arxiv.org/pdf/2603.05433v7) · [Code](https://github.com/HJSang/CRISP_Reasoning_Compression)

**Contribution**: CRISP applies reverse-KL self-distillation from a conciseness-prompted teacher to student rollouts without answer labels. The teacher is copied from the student every 50 steps in the paper's main recipe.

**Mechanism**: CRISP applies reverse-KL self-distillation from a conciseness-prompted teacher to student rollouts without answer labels. The teacher is copied from the student every 50 steps in the paper's main recipe.

**Experimental protocol**: Experiments use Qwen3-8B/14B and R1-Distill-Llama-8B on approximately 13.6K DAPO problems, with one rollout, batch 32 and one training epoch. Main evaluation uses mean@8, a 30K-token response limit and dual-path Answer-line or boxed-answer grading.

**Results**: In v7 Table 2, Qwen3-8B with the uniform concise prompt retains 95.7% of MATH500 accuracy while reducing response length by 56.9%, but AIME25 accuracy drops from 70.4 to 58.8. The difficulty-aware prompt reduces MATH500 length by 31.6% and scores 65.8 on AIME25, still 4.6 percentage points below the base model.

**Conditions and limitations**: The DAPO split is 80/20 and training uses eight H200 GPUs, temperature 1, top-p 1, length 8,192 and teacher-copy interval 50. Evaluation uses temperature 0.6, top-p 0.95, top-k 20 and length 30,000, whereas released defaults may keep the teacher frozen and use temperature 0.7 or validation length 8,192; newer Miles and older workspace VERL paths must be separated. All responses train the objective and reward is logged only; accepting either answer format does not verify the reasoning, and complete artifacts/harness coverage remains unresolved.

**Datasets**: DAPO-Math-17K; MATH500; AIME24/25; GPQA-Diamond; MMLU

**Implementation conditions**: The worker computes chunked full-vocabulary reverse KL; β affects JSD only. Hard teacher copying is optional with a default interval of zero, so reproducing the paper requires explicitly setting 50.

Read version: arXiv 2603.05433v7. Sections 3–6, Table 2, Appendices C–G.

[Data protocol](data-protocols.md#crisp)

## OPD Survey

**A Survey of On-Policy Distillation for Large Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.00626v5) · [PDF](https://arxiv.org/pdf/2604.00626v5) · [Project](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation)

**Contribution**: The survey organizes OPD around student states, teacher information and policy updates, covering self-distillation, multiple teachers, RL integration, agents, efficiency and student learnability.

**Mechanism**: The survey organizes OPD around student states, teacher information and policy updates, covering self-distillation, multiple teachers, RL integration, agents, efficiency and student learnability.

**Experimental protocol**: The v5 synthesis spans Sections 2–9 and 11, with particular attention to Sections 2.5, 2.6, 8.6 and 9. It does not supply a unified rerun of the surveyed methods.

**Results**: It provides a framework for comparing KL support, estimators, temporal credit assignment and full-pipeline compute. These are synthesized distinctions, not a common experimental leaderboard.

**Conditions and limitations**: The associated repository is a literature and formula resource rather than an implementation of one training method. The survey must not be counted as an original empirical OPD study or treated as independently validating every cited result.

**Datasets**: 

**Implementation conditions**: 

Read version: arXiv 2604.00626v5. Sections 2–9 and 11; especially Sections 2.5, 2.6, 8.6 and 9.

[Data protocol](data-protocols.md#opd-survey)

## RLSD

**Self-Distilled RLVR** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2604.03128v2) · [PDF](https://arxiv.org/pdf/2604.03128v2) · [Formal](https://neurips.cc/virtual/2026/poster/152431) · [Code](https://github.com/iie-ycx/RLSD)

Read-version authors: Chenxu Yang; Chuanyu Qin; Qingyi Si; Minghui Chen; Naibin Gu; Dingyu Yao; Zheng Lin; Weiping Wang; Jiaqi Wang; Nan Duan

Formal-record authors: Chenxu Yang; Chuanyu Qin; Qingyi Si; Minghui Chen; Naibin Gu; Dingyu Yao; Zheng Lin; Weiping Wang; Nan Duan; Jiaqi Wang

**Contribution**: RLSD lets environment reward determine the advantage sign, while positive, detached and clipped privileged-self-teacher probability-ratio weights redistribute credit. It avoids directly matching a privileged distribution that can leak answer information.

**Mechanism**: RLSD lets environment reward determine the advantage sign, while positive, detached and clipped privileged-self-teacher probability-ratio weights redistribute credit. It avoids directly matching a privileged distribution that can leak answer information.

**Experimental protocol**: Qwen3-VL-8B-Instruct trains on the difficult MMFineReason-123K subset with batch 256, eight rollouts and 4,096-token training/evaluation limits on 32 H200 GPUs. RLSD requires the answer only, whereas some baselines receive full chain-of-thought traces.

**Results**: Table 2's five-benchmark mean is 51.49 for the base model, 53.86 for GRPO and 56.18 for RLSD, a 2.32-percentage-point gain over GRPO. On ZeroBench, RLSD's 24.85 is below SDPO's 25.15.

**Conditions and limitations**: Learning rates and privileged information differ across comparisons. Positive local weights do not guarantee that every desired token probability increases under shared parameters; the theoretical claims retain their assumptions. Effective launcher overrides differ from YAML defaults, zero rewards can arise from errors, and open-ended routing plus full evaluation coverage remain unresolved.

**Datasets**: MMFineReason-123K; MMMU; MathVista; MathVision; ZeroBench; WeMath

**Implementation conditions**: The weight is exp(sign(A)×(log p_teacher−log p_student)), clipped to [0.8, 1.2]; mixing with λ=0.5 gives [0.9, 1.1], detached before multiplication by A. The launcher overrides YAML's four rollouts with eight, and uses synchronization/decay intervals 20/60 rather than the paper's 10/50.

Read version: arXiv 2604.03128v2. Sections 3–5 and 8, Table 2, Appendix A.

[Data protocol](data-protocols.md#rlsd)

## Rethinking OPD

**Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.13016v2) · [PDF](https://arxiv.org/pdf/2604.13016v2) · [Code](https://github.com/Thinking-Space/Rethinking-OPD)

**Contribution**: The study uses top-K overlap, intersection-restricted advantages and entropy gaps to distinguish teacher compatibility from new-knowledge transfer. It examines offline cold-start distillation and alignment with teacher post-training prompts as practical remedies.

**Mechanism**: The study uses top-K overlap, intersection-restricted advantages and entropy gaps to distinguish teacher compatibility from new-knowledge transfer. It examines offline cold-start distillation and alignment with teacher post-training prompts as practical remedies.

**Experimental protocol**: Experiments include Qwen3-1.7B-Base and thinking/RL teachers. Student-top-16 training uses batch 64, four rollouts and length 7,168; AIME24/25 and AMC evaluation uses 16 samples and a 31,744-token limit.

**Results**: Figures 2, 4 and 8 show that a teacher's high standalone score need not yield large OPD gains. An RL teacher and a 200K-trajectory SFT cold start help in the tested conditions; the paper does not establish a single universal numerical ranking.

**Conditions and limitations**: Overlap is a diagnostic, not proof of knowledge transfer or a sufficient success condition. The 200K-example SFT stage adds cost, and VERL 0.7's built-in validation underestimates scores relative to a separate grader. CompassVerifier prompts describe A/B/C and CORRECT/INCORRECT inconsistently while parsing accepts A only; JSONL question fallback, unlike Parquet, can become empty, so grader/tokenizer protocols must be aligned before comparing results.

**Datasets**: DAPO-Math-17K; DeepMath; OpenThoughts3; AIME24/25; AMC23

**Implementation conditions**: The CLI defaults to rule-based grading; --enable_model_verifier loads a 3B fallback after rule failure, accepting an exact A result. It averages samples per question before the overall mean and separately reports any-correct; distinct 4-grams use whitespace tokenization, whereas length uses the Qwen tokenizer.

Read version: arXiv 2604.13016v2. Sections 3–6, Figures 2/4/8, Appendices A–D.

[Data protocol](data-protocols.md#rethinking-opd)

## AOPD

**Asymmetric On-Policy Distillation: Bridging Exploitation and Imitation at the Token Level** · Findings of EMNLP 2026 · published

[Paper](https://arxiv.org/abs/2605.06387v4) · [PDF](https://arxiv.org/pdf/2605.06387v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.238/) · [Code](https://github.com/stargazer319/AOPD)

**Contribution**: AOPD routes tokens by the teacher–student probability gap. It retains policy-gradient reinforcement in the positive region and uses top-K forward-KL guidance elsewhere, avoiding uniform negative reinforcement.

**Mechanism**: AOPD routes tokens by the teacher–student probability gap. It retains policy-gradient reinforcement in the positive region and uses top-K forward-KL guidance elsewhere, avoiding uniform negative reinforcement.

**Experimental protocol**: Experiments distill Qwen3-32B to Qwen3-8B-Base and Qwen3-8B to Qwen3-4B-Base after 1,000- or 3,000-step SFT warm-ups. DeepMath distillation and ToolAlpaca continual learning use top-32 support, batch 512, training length 12,288 and evaluation length 32,768.

**Results**: Table 1's stronger 8B setting improves average pass@1 from OPD's 49.31 to 53.40, a 4.09-percentage-point gain; the weaker setting improves from 34.79 to 43.13. Table 2 reports 75% tool success while mathematics pass@4 changes from 67.43 to 68.04.

**Conditions and limitations**: The 8B pass@1 and 4B pass@4 figures are different metrics; 4B pass@4 is slightly below OPD. Teacher-top-K probabilities are not renormalized, and thresholds/coefficient conventions matter. Evaluation includes a first-response accuracy path and an unfinished majority-vote path; returned domain dictionaries can be overwritten despite console macro/micro reporting, and the 16-sample example is not the paper's pass@1/pass@4 protocol.

**Datasets**: OpenThoughts; DeepMath; ToolAlpaca; AIME24/25; HMMT25

**Implementation conditions**: The pass@k estimator is 1−C(n−c, k)/C(n, k), with k=1 equal to candidate-average accuracy. AIME, HMMT and Minerva use the final complete boxed answer plus math_verify, while MATH500 uses another grader; β endpoints are 1 for forward KL and 0 for reverse KL, and top-32 teacher probabilities remain unnormalized.

Read version: arXiv 2605.06387v4. Sections 3–5, Tables 1–2, Appendix C and Appendix D.

[Data protocol](data-protocols.md#aopd)

## vOPD

**KL for a KL: On-Policy Distillation with Control Variate Baseline** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.07865v2) · [PDF](https://arxiv.org/pdf/2605.07865v2) · [Formal](https://neurips.cc/virtual/2026/poster/149290) · [Code](https://github.com/holi-lab/vOPD)

**Contribution**: vOPD subtracts a detached, state-only negative-reverse-KL control variate from sampled teacher-log-probability reward. A top-K approximation changes only the baseline, rather than replacing the sampled-token loss.

**Mechanism**: vOPD subtracts a detached, state-only negative-reverse-KL control variate from sampled teacher-log-probability reward. A top-K approximation changes only the baseline, rather than replacing the sampled-token loss.

**Experimental protocol**: The primary experiment uses a Qwen3-1.7B teacher and same-size base student with LoRA rank 64, batch 64 and one epoch on 14K English DAPO examples. Training/evaluation limits are 2,048/4,096 tokens; mathematics reports average accuracy and pass@8 or pass@32, with additional science and instruction-following tests.

**Results**: Table 2's mathematics average rises from 29.8 with OPD to 33.0 with vOPD, matching the full-vocabulary variant's 33.0. MATH500 avg@8 improves from 58.7 to 64.9; in Table 3, IFEval rises from 30.6 to 34.8 but remains below full-vocabulary OPD's 37.7.

**Conditions and limitations**: Unbiasedness concerns the local detached state-only estimator, not a complete sequence-level reverse-KL gradient, zero variance or arbitrary PPO reuse across updates. Top-K baseline support, loss support and sampling policy differ. Evaluation defaults use eight samples, temperature 0.6, top-p 0.9 and length 4,096, with mathematics top-k=−1 and multiple-choice top-k=20; 32-sample results need explicit overrides, and the final adapter does not supply every curve checkpoint. An author-side NeurIPS claim alone does not establish official acceptance.

**Datasets**: DAPO-Math-17K; MATH500; Minerva; AMC23; AIME24/25; SciKnowEval; GPQA-Diamond; RLVR-IFeval; IFEval

**Implementation conditions**: The top-20 baseline renormalizes both distributions and detaches the KL baseline before applying the completion mask. Mathematics and multiple-choice evaluation dispatch to separate graders and report AvgN, PassN and string-majority accuracy; multiple-choice indices are zero-based.

Read version: arXiv 2605.07865v2. Sections 3–4, Tables 1–3, Appendices A–C.

[Data protocol](data-protocols.md#vopd)

## DAgger

**A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning** · AISTATS 2011 · published

[Paper](https://arxiv.org/abs/1011.0686v3) · [PDF](https://arxiv.org/pdf/1011.0686v3) · [Formal](https://proceedings.mlr.press/v15/ross11a.html)

**Contribution**: DAgger queries expert actions on learner-visited states, aggregates those data and retrains the learner. It provides a foundation for addressing distribution shift in interactive imitation learning rather than an LLM-specific token objective.

**Mechanism**: DAgger queries expert actions on learner-visited states, aggregates those data and retrains the learner. It provides a foundation for addressing distribution shift in interactive imitation learning rather than an LLM-specific token objective.

**Experimental protocol**: Super Tux Kart uses linear steering, roughly 1,000 samples per lap and 20 rounds. Super Mario uses four binary actions, while handwriting recognition includes approximately 6,600 words and 52,000 characters with ten-fold evaluation and nine folds for training.

**Results**: Section 5.1 reports zero falls after 15 DAgger rounds, compared with approximately two falls per lap for SMILe after 20 rounds. Handwriting is evaluated by character accuracy.

**Conditions and limitations**: The no-regret bounds depend on their stated assumptions and do not guarantee universal performance for neural OPD. The first preprint appeared in 2010, whereas the formal AISTATS publication is from 2011; neither is a designated 2026 conference contribution.

**Datasets**: Super Tux Kart; Super Mario Bros.; Taskar handwriting dataset

**Implementation conditions**: 

Read version: arXiv 1011.0686v3. Sections 3–5, especially Sections 5.1–5.3.

[Data protocol](data-protocols.md#dagger)

## MiniLLM

**MiniLLM: On-Policy Distillation of Large Language Models** · ICLR 2024 · published

[Paper](https://arxiv.org/abs/2306.08543v6) · [PDF](https://arxiv.org/pdf/2306.08543v6) · [Formal](https://openreview.net/notes/edits/attachment?id=3WaZmFp0Sq&name=pdf) · [Code](https://github.com/microsoft/LMOps/tree/main/minillm)

**Contribution**: MiniLLM formulates white-box distillation with sequence-level reverse KL, separating the immediate full-vocabulary term from future returns. Its recipe combines teacher-mixed sampling, approximate importance weights and length normalization.

**Mechanism**: MiniLLM formulates white-box distillation with sequence-level reverse KL, separating the immediate full-vocabulary term from future returns. Its recipe combines teacher-mixed sampling, approximate importance weights and length normalization.

**Experimental protocol**: GPT-2, OPT and LLaMA teacher–student pairs span 120M–13B parameters. Dolly supplies approximately 12.5K training, 1K validation and 500 test examples, with additional pretraining text; teacher mixing uses α=0.2, and each prompt is generated under five evaluation seeds across five test datasets.

**Results**: In v6 Table 1, GPT2-120M reaches Dolly ROUGE-L 24.6 versus SeqKD's 22.7 and SelfInst 13.2 versus 10.1. The GPT-4 column is the ratio of aggregate model-answer scores to reference-answer scores, not accuracy or pairwise win rate.

**Conditions and limitations**: The practical recipe approximates trajectory importance weights with single-step weights, so the implementation is not an unbiased exact sequence-gradient estimator. Modified Transformers handles teacher-mixed generation, and higher ROUGE than the teacher does not establish broadly superior capabilities. Future returns, the local white-box term, mixing, PPO clipping and auxiliary pretraining loss jointly define the recipe; eval_main covers ROUGE and length but not the complete GPT-4 score-ratio pipeline, and five generation seeds are not five independent training runs.

**Datasets**: Dolly-15K; SelfInst; VicunaEval; Super-NaturalInstructions; UnnaturalInstructions; OpenWebText

**Implementation conditions**: The loss accumulates future rewards, divides by remaining valid length, whitens and detaches them; policy gradients use a single-step importance weight and PPO clipping, alongside full-vocabulary cross-entropy minus entropy and a pretraining-text loss. Evaluation samples independently and records ROUGE and average output length; an example uses seed 10, temperature 1, top-p 1, total length 512 and prompt length 256.

Read version: arXiv 2306.08543v6. Sections 2.1–2.3, Section 3.1/Table 1, Appendices A and B.

[Data protocol](data-protocols.md#minillm)

## GKD

**On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes** · ICLR 2024 · published

[Paper](https://arxiv.org/abs/2306.13649v3) · [PDF](https://arxiv.org/pdf/2306.13649v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5be69a584901a26c521c2b51e40a4c20-Abstract-Conference.html)

**Contribution**: GKD treats the proportion λ of student-generated trajectories and the token-distribution divergence as independent design choices. This unifies supervised, mixed and on-policy distillation and permits integration with reinforcement learning.

**Mechanism**: GKD treats the proportion λ of student-generated trajectories and the token-distribution divergence as independent design choices. This unifies supervised, mixed and on-policy distillation and permits integration with reinforcement learning.

**Experimental protocol**: A roughly 3B-parameter T5-XL teacher supervises 77M/250M/800M students. XSum uses ROUGE-2, WMT14 uses BLEU, and GSM8K uses final-answer accuracy assisted by an external calculator; GSM8K training uses 40K steps, batch 32 and output length 320.

**Results**: Section 4.3 reports GSM8K teacher accuracy of 27.9% and an initial T5-base score of 10.16%; Figures 7–9 examine on-policy proportion and divergence. On XSum, an on-policy method using 5% of the training set can exceed supervised KD/ImitKD trained on all data.

**Conditions and limitations**: The sampling distribution is stop-gradient, unlike the full gradient of a sequence-level expectation. Preferred divergences depend on the task and decoding temperature, and calculator-assisted results do not directly rank capabilities against calculator-free PaLM references. Citing T5x does not establish that the original experimental training code was released.

**Datasets**: XSum; WMT14 en-de; GSM8K; FLAN2021; MMLU; BBH

**Implementation conditions**: 

Read version: arXiv 2306.13649v3. Section 3/Algorithm 1, Sections 4.1–4.4, Appendices A.3–A.6.

[Data protocol](data-protocols.md#gkd)

## Many Faces of OPD

**The Many Faces of On-Policy Distillation: Pitfalls, Mechanisms, and Fixes** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.11182v2) · [PDF](https://arxiv.org/pdf/2605.11182v2) · [Formal](https://neurips.cc/virtual/2026/poster/153073)

**Contribution**: The study separately diagnoses teacher-state mismatch on student prefixes, gradient bias from unnormalized top-K objectives and marginalization of privileged information. It compares stop-gradient choices, renormalization and RLVR teachers.

**Mechanism**: The study separately diagnoses teacher-state mismatch on student prefixes, gradient bias from unnormalized top-K objectives and marginalization of privileged information. It compares stop-gradient choices, renormalization and RLVR teachers.

**Experimental protocol**: Mathematics experiments use a Qwen3-1.7B student, an 8B teacher and OpenThoughts. OPD and OPSD use batch 64, one rollout, a 4,096-token limit and top-20 support; alignment and system-prompt experiments additionally use CharacterBench, EmotionBench and WildGuardMix.

**Results**: Section 5.1 reports GPQA-Diamond accuracy of 62.1% for a 14B teacher answering independently but 46.0% when continuing student prefixes. In Section 4.1, unnormalized top-20 training starts increasing length/repetition around step 700 and degrades around step 1,000.

**Conditions and limitations**: The conclusions concern the tested models, objectives and privileged-information structures; they do not show that every mathematics self-distillation method must fail. Top-K renormalization matches relative probabilities only within its support, and distinct sampling/gradient objectives must remain separate.

**Datasets**: OpenThoughts; MATH500; AIME24/25; GPQA-Diamond; CharacterBench; EmotionBench; WildGuardMix

**Implementation conditions**: 

Read version: arXiv 2605.11182v2. Sections 4–6, Equations 6–17, Appendices A.1, A.6 and A.22.

[Data protocol](data-protocols.md#many-faces-of-opd)

## AntiSD

**Anti-Self-Distillation for Reasoning RL via Pointwise Mutual Information** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.11609v1) · [PDF](https://arxiv.org/pdf/2605.11609v1) · [Formal](https://neurips.cc/virtual/2026/poster/149938) · [Code](https://github.com/FloyedShen/AntiSD)

Read-version authors: Guobin Shen; Xiang Cheng; Chenxiao Zhao; Lei Huang; Jindong Li; Dongcheng Zhao; Xing Yu

Formal-record authors: Guobin Shen; Xiang Cheng; Chenxiao Zhao; Lei Huang; Jindong Li; Dongcheng Zhao; XingYu Li

**Contribution**: AntiSD interprets the privileged-context probability ratio as conditional pointwise mutual information and reverses the self-distillation direction. A softplus-derived JSD advantage and an entropy-triggered gate supplement GRPO.

**Mechanism**: AntiSD interprets the privileged-context probability ratio as conditional pointwise mutual information and reverses the self-distillation direction. A softplus-derived JSD advantage and an entropy-triggered gate supplement GRPO.

**Experimental protocol**: Five 4B–30B models train on DAPO for 200 steps with 32 questions and eight rollouts per batch. AIME/HMMT report avg@32 and Minerva avg@4; after five warm-up steps, the gate's closing threshold is set to 0.93 times teacher entropy.

**Results**: In v1 Table 1, Qwen3-8B averages 65.7% with AntiSD, 57.4% with GRPO and 30.6% with default self-distillation. The claimed fivefold acceleration is the ratio of steps needed to reach GRPO's best mean score, not wall-clock or total-cost acceleration.

**Conditions and limitations**: The method uses environment rewards through GRPO. Its JSD-derived advantage is bounded on only one side and approximately linear on the other, with additional numerical clipping; paper Table 5 and released short recipes also differ in training length. Section 3.2 gates on the batch median of full-distribution teacher entropy, closing at 0.93H_warm and reopening at H_warm, whereas released defaults use sampled perplexity and a 1.07 reopening multiplier; paper 32K, short 16K and inference 32K/64K limits must remain distinct.

**Datasets**: DAPO-Math-17K; AIME24/25/26; HMMT25; MinervaMath; HumanEval+; MBPP+

**Implementation conditions**: In the jsd_unbiased branch, u=log p_teacher−log p_student and renyi_sign=−1 produces 0.5(log 2−softplus(u)); changing raw/reverse alone does not reverse the sign. The main teacher_perp launcher exponentiates negative mean teacher log-probability on student samples, applies 0.93/1.07 thresholds after warm-up and per-sequence λ, with clipping and adaptive scaling. Ray validation and mathematics rewards were checked, but multiple configuration versions remain distinct.

Read version: arXiv 2605.11609v1. Sections 3–4, Equations 4–6, Table 1, Appendix B/Table 5.

[Data protocol](data-protocols.md#antisd)

## OmniOPD

**OmniOPD: Logit-Free On-Policy Distillation via Speculative Verification** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.01476v2) · [PDF](https://arxiv.org/pdf/2606.01476v2)

**Contribution**: OmniOPD selects multi-token chunks at high-entropy positions and estimates a smoothed supervision proxy from teacher Monte Carlo text continuations and similarity. A base-model KL anchor constrains unaudited positions.

**Mechanism**: OmniOPD selects multi-token chunks at high-entropy positions and estimates a smoothed supervision proxy from teacher Monte Carlo text continuations and similarity. A base-model KL anchor constrains unaudited positions.

**Experimental protocol**: Qwen3-1.7B/4B students use open or API teachers. Defaults select M=10 chunks with N=10 continuations and C=50 tokens per chunk, using edit-distance similarity; training/evaluation limits are 20K/32K tokens, pass@1 averages 16 samples, and coding evaluation samples 100 validation problems per dataset.

**Results**: In v2 Table 1, Qwen3-4B with the 30B-A3B teacher scores 72.32% versus OPD's 56.22%, a 16.10-percentage-point or 28.64% relative gain. Table 2's 4B coding average is 63.78, below OPD's 65.26.

**Conditions and limitations**: The OPD baseline mixes 0.5 forward KL and 0.5 reverse KL, so it is not pure reverse KL. Table 8 estimates default teacher work at 1.75 times SFT; 0.88 times applies only to the sparse M=5 configuration under the specified prefill/decode cost model. Lexical similarity is not a correctness verifier.

**Datasets**: DAPO-Math-17K; AIME24/25; AMC23; MATH500; OlympiadBench; APPS; CodeContests; TACO; Codeforces

**Implementation conditions**: 

Read version: arXiv 2606.01476v2. Sections 3.2 and 5.1, Tables 1–2, Appendix B/Table 8.

[Data protocol](data-protocols.md#omniopd)

## OPID

**OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.26790v1) · [PDF](https://arxiv.org/pdf/2606.26790v1) · [Code](https://github.com/jinyangwu/OPID)

**Contribution**: OPID extracts episode- and critical-step skills from completed trajectories, preferentially using step skills to rescore the same old responses. Skill-conditioned probability differences augment outcome-RL advantages; a separate auxiliary OPD loss is optional and disabled in the main path.

**Mechanism**: OPID extracts episode- and critical-step skills from completed trajectories, preferentially using step skills to rescore the same old responses. Skill-conditioned probability differences augment outcome-RL advantages; a separate auxiliary OPD loss is optional and disabled in the main path.

**Experimental protocol**: Qwen2.5-3B/7B and Qwen3-1.7B train for 150 steps with groups of eight. ALFWorld/WebShop use batch 16 and search uses 128; response length is 512, environment limits are 30/15/4 steps and the skill coefficient is 0.001.

**Results**: In v1 Table 1, Qwen2.5-3B reaches ALFWorld success of 84.3% versus GRPO's 75.0%, QA accuracy of 45.0 versus 36.4 and WebShop success of 74.2 versus 63.3. Qwen3-1.7B QA accuracy is 40.4, slightly below GRPO's 40.8.

**Conditions and limitations**: Skill analysis requires additional LLM calls during training; omitting skills at inference does not remove teacher training cost. WebShop score and success rate, plus starred skill-assisted validation baselines, require separate comparisons, and the method is not best on every task. The main path injects advantages rather than necessarily adding another 0.001 auxiliary loss; analysis failures or empty skills fall back to ordinary outcome RL, while effective coverage, analysis fees, environment metrics and retrieval/tool-service artifacts remain incompletely established.

**Datasets**: ALFWorld; WebShop; Natural Questions; TriviaQA; PopQA; HotpotQA; 2WikiMultiHopQA; MuSiQue; Bamboogle

**Implementation conditions**: The step_priority route uses step skills first and episode skills as fallback, rescoring the same old response for teacher log-probabilities. The main ALFWorld launcher sets adv_estimator=opid, both skill weights to 0.001, stepadv=0 and opd_loss_coef=0; the GiGPO path combines outcome advantages with detached log p_teacher−log p_old. An additional actor OPD loss is optional and disabled there, and asynchronous analysis failure produces zero teacher signal.

Read version: arXiv 2606.26790v1. Sections 3–4, Table 1, Appendix B/Tables 4 and 6.

[Data protocol](data-protocols.md#opid)

## Purified OPSD

**Purified OPSD: On-Policy Self-Distillation Without Losing How to Think** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2607.02234v1) · [PDF](https://arxiv.org/pdf/2607.02234v1)

**Contribution**: Purified OPSD subtracts a reference-only probe's log-probabilities from those of a question-and-reference-conditioned teacher. The residual is anchored to a clean base distribution, centered and tanh-clipped to form a PMI target for JSD distillation.

**Mechanism**: Purified OPSD subtracts a reference-only probe's log-probabilities from those of a question-and-reference-conditioned teacher. The residual is anchored to a clean base distribution, centered and tanh-clipped to form a PMI target for JSD distillation.

**Experimental protocol**: Four long-chain-of-thought models train on DASD-10K and Math-CoT-20K with LoRA rank 64, batch 32, learning rate 5e-6 and response length 1,024. Training lasts up to 200 steps, evaluating every 50 steps and selecting the best checkpoint; three mathematics benchmarks average 12 responses per question.

**Results**: In v1 Table 1, Qwen3-8B on DASD scores 61.8% initially, 60.9% with standard OPSD and 66.0% with the PMI target. The corresponding Math-CoT scores are 61.8, 62.3 and 65.1; reflection-marker counts and distributions are reported separately as behavioral diagnostics.

**Conditions and limitations**: Each step needs three frozen-base conditional forward passes plus a student pass, two more than standard OPSD. Retained reflection markers alone do not prove correct search or a causal mechanism. The standard-OPSD comparison is the stated JSD recipe, not every later stabilized version.

**Datasets**: DASD-10K; Math-CoT-20K; AIME24/25; HMMT25

**Implementation conditions**: 

Read version: arXiv 2607.02234v1. Sections 2–4, Equations 5 and 13–18, Table 1.

[Data protocol](data-protocols.md#purified-opsd)

## CARE-OPD

**Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.34756v1) · [PDF](https://arxiv.org/pdf/2611.34756v1)

**Contribution**: CARE-OPD regenerates current-student responses from stored historical prefixes. Student roll-ins broaden state coverage, teacher-confidence filtering controls reliability, and post-execution evidence selects informative turns for reverse-KL replay.

**Mechanism**: CARE-OPD regenerates current-student responses from stored historical prefixes. Student roll-ins broaden state coverage, teacher-confidence filtering controls reliability, and post-execution evidence selects informative turns for reverse-KL replay.

**Experimental protocol**: Qwen3.5-9B uses a 27B teacher and Qwen3-8B a Coder-30B-A3B teacher. SWE-Gym reserves 100 validation tasks and evaluates on SWE-bench Verified; deep research evaluates on BrowseComp-Plus. Runs use 32 H200 GPUs, 60 steps, batch 64, learning rate 1e-6, 128K context and 150 turns, with three-seed means±sample standard deviations; defaults are 0.1 student-seed proportion, 0.1 filtering and 0.4 selection.

**Results**: In v1 Table 1, Qwen3.5 SWE success is 59.5±0.3% versus synchronous random-one-turn OPD's 57.7±0.3%, and research accuracy is 49.6±0.5% versus 47.1±0.2%. Table 2 compares asynchronous one-turn OPD at 5.5±0.1 hours, 308.1K environment actions and 57.1% success with CARE at 3.0±0.1 hours, 171.2K actions and 59.5%; the approximately 45% time and 44% action savings include collection and filtering.

**Conditions and limitations**: Responses follow the current policy, but stored histories remain off-policy and replay responses are not executed. Collection retains verifier-confirmed successful completions and the selector reads future evidence, which is removed from student inputs; confidence remains a reliability proxy rather than correctness. Qwen3 first receives tool-format cold-start training, and its research setting is omitted because the available teacher–student gap is small.

**Datasets**: SWE-Gym; SWE-bench Verified; BrowseComp-Plus

**Implementation conditions**: 

Read version: arXiv 2611.34756v1. Sections 3–4, Equations 1–7, Tables 1–4, Appendices A–F.

[Data protocol](data-protocols.md#care-opd)

## Uni-MOPD

**Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.34397v1) · [PDF](https://arxiv.org/pdf/2611.34397v1) · [Code](https://github.com/AmberHeart/Uni-MOPD) · [Project](https://amberheart.github.io/Uni-MOPD/)

**Contribution**: Uni-MOPD merges five same-base multimodal specialists with equal-coefficient DARE, then routes domain teachers to supervise a short full-vocabulary reverse-KL stage on student trajectories. Sampling balances question counts rather than token contributions.

**Mechanism**: Uni-MOPD merges five same-base multimodal specialists with equal-coefficient DARE, then routes domain teachers to supervise a short full-vocabulary reverse-KL stage on student trajectories. Sampling balances question counts rather than token contributions.

**Experimental protocol**: Five Qwen3-VL-30B-A3B-Instruct specialists cover STEM, VQA, OCR, GUI and embodied tasks. Nineteen public benchmarks use greedy decoding and an average computed within each domain, then equally across five domains. Fifty updates consume 512 new questions each, totaling 25,600, on 24 H200 GPUs with constant AdamW learning rate 3e-6 and a mean over all valid response tokens; main configurations use one seed, with a two-seed balanced-sampling check.

**Results**: In v1 Table 1, the uniform merge improves from 67.6 to 69.8; the base improves from 58.1 to 66.5 after 50 steps or 67.7 after 200, against a best-specialist reference of 70.9. With 25,600 questions, 50 updates and 24 GPUs, Table 5 reports released Open-MOPD at 68.5, 888 seconds/update and 296 GPU-hours, versus Uni-MOPD at 69.8, 266 seconds and 89 GPU-hours. The speed ratio is 1.3 against a 348-second Megatron port and 3.3 against released FSDP2.

**Conditions and limitations**: Direct merging and distribution matching require compatible architecture and vocabulary. Equal question counts with a global token mean still give long-response domains greater gradient contribution, and performance does not improve monotonically as KL decreases. The 3.3-fold comparison includes backend and pipeline differences; 89 GPU-hours excludes initialization/saving and does not include specialist training or merging.

**Datasets**: We-Math; MMMU-Pro; MathVision; DynaMath; MuirBench; BabyVision; MMBench EN dev v1.1; MMStar; DocVQA val; AI2D; CharXiv reasoning val; OCRBench v2; ScreenSpot-v2/Pro; OSWorld-G; MMSI-Bench; RefSpatial/EmbSpatial; TreeBench

**Implementation conditions**: The described implementation uses a custom first-order backward expression p×(log p−log q−KL). Higher-order differentiation is unsupported.

Read version: arXiv 2611.34397v1. Sections 3–4.6, Equations 1–4, Tables 1–5, Appendices A–D.

[Data protocol](data-protocols.md#uni-mopd)

## OmniMeld

**OmniMeld: Enhancing Audio-Visual Understanding via Multi-Teacher On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.33861v1) · [PDF](https://arxiv.org/pdf/2611.33861v1)

**Contribution**: Four audio-visual domain teachers supervise the same student prefixes. Teacher-probability differences across full, audio-only, visual-only and no-media views define transport costs between candidate tokens; a debiased Sinkhorn objective replaces reverse KL on selected samples.

**Mechanism**: Four audio-visual domain teachers supervise the same student prefixes. Teacher-probability differences across full, audio-only, visual-only and no-media views define transport costs between candidate tokens; a debiased Sinkhorn objective replaces reverse KL on selected samples.

**Experimental protocol**: Four Qwen2.5-Omni-7B teachers each receive approximately 5K SFT examples; the 3B student receives 2K warm-up examples before 3,840 distillation samples. OmniMeld-20K actually contains 19,598 examples from five sources; teacher-top-64 distributions are separately normalized at temperature 0.9, with 20% of samples preselected for OT and ε=0.1. Distillation uses 12 RTX PRO 5000 GPUs, batch 128, LLM/aligner learning rates 3e-6/1e-6, 0.05 warm-up followed by cosine decay, 2 fps up to 144 frames and responses up to 1,024 tokens.

**Results**: In v1 Table 1, student scores rise from 60.1 to 66.2 on DailyOmni, 31.8 to 34.7 on OmniVideoBench, 41.3 to 43.7 on WorldSense and 32.3 to 33.1 on LVOmniBench. Table 4's four-task means are 41.4 for base, 43.4 for SFT, 44.0 for MOPD and 44.4 with OT, so OT contributes 0.4 points rather than the entire 3.0-point pipeline gain. Audio-visual Video-MME without subtitles improves from 62.2 to 63.9.

**Conditions and limitations**: Renormalized teacher-top-64 matching is a compressed objective, not full-vocabulary KL. Three additional teacher views are scored only for selected OT samples but still add forward passes and 64² transport computation; data construction additionally requires generation, independent checking and media validation. Disjointness between warm-up and distillation subsets, repeated seeds/error bars and end-to-end cost are not established by the corresponding setup.

**Datasets**: OmniMeld-20K; OmniVideo-100K; MiraData; LongVALE; VideoVista; LLaVA-Video; DailyOmni; OmniVideoBench; WorldSense; LVOmniBench; Video-MME

**Implementation conditions**: 

Read version: arXiv 2611.33861v1. Sections 3–4, Equations 1–7, Tables 1–4, supplementary Sections 6–7.

[Data protocol](data-protocols.md#omnimeld)

## ViCARD

**ViCARD: Visual Credit Assignment with Reward-Gated Distillation for Multimodal Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.33437v1) · [PDF](https://arxiv.org/pdf/2611.33437v1)

**Contribution**: ViCARD redistributes GRPO token credit using crop/full-image log-probability differences from one EMA teacher in mixed-reward groups. For all-failure groups, a separately sampled teacher answer gates JSD distillation on failed student prefixes only when that answer verifies as correct.

**Mechanism**: ViCARD redistributes GRPO token credit using crop/full-image log-probability differences from one EMA teacher in mixed-reward groups. For all-failure groups, a separately sampled teacher answer gates JSD distillation on failed student prefixes only when that answer verifies as correct.

**Experimental protocol**: Qwen3.5-4B/9B train on 6,241 Vision-OPD region questions for one epoch or 390 updates, with 16 questions×eight responses, learning rate 5e-7 and eight L40S GPUs. EMA is 0.05, credit/policy clipping is 0.2, fallback λ=0.1, reference β=0.02 and responses are limited to 1,024 tokens. Non-thinking evaluation uses temperature 0.7, top-p 0.8 and top-k 20; Fine Avg weights six tracks by their 32,162 questions, with four holdout tasks reported separately.

**Results**: In v1 Table 1, Fine Avg is 75.17% for 4B ViCARD versus Vision-OPD's 74.18 and GRPO's 66.99; 9B scores are 75.44 versus 73.40/72.45. Removing fallback gives 73.95/72.81. On 4B V* Bench, 87.96 is below Vision-OPD's 89.01; a motivating audit finds 353 all-failure GRPO groups among 1,595 questions, of which Vision-OPD answers 289 correctly at least once.

**Conditions and limitations**: The extra teacher sample is only a correctness gate: training still matches distributions on failed student prefixes rather than applying SFT to that answer. All-success groups and groups whose teacher answer fails verification have no task loss, although optional reference KL remains; boxes, questions and gold answers are required. Fine Avg uses sample weights and stochastic decoding, unlike STAR's equally weighted Avg6/greedy protocol, and results use the best checkpoint.

**Datasets**: Vision-OPD-6K; V* Bench; ZoomBench; HR-Bench 4K/8K; MME-RealWorld EN/CN; MMVP; CV-Bench; MMStar; POPE

**Implementation conditions**: 

Read version: arXiv 2611.33437v1. Sections 3–4, Equations 1–4, Table 1, Appendices A/B Tables 2–4 and audit Appendix C.

[Data protocol](data-protocols.md#vicard)

## Branch and Consolidate

**Branch and Consolidate: A Unified Recipe for Multi-Teacher On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32515v1) · [PDF](https://arxiv.org/pdf/2611.32515v1)

**Contribution**: For specialists departing from a common base, the recipe combines merged initialization, expert-success/student-failure filtering and fresh-rollout error replay. Reverse KL on expert top-32 support plus a tail bucket is balanced first by question then by route; a frozen merged self-teacher preserves capabilities, followed by remerging/refinement for lagging domains.

**Mechanism**: For specialists departing from a common base, the recipe combines merged initialization, expert-success/student-failure filtering and fresh-rollout error replay. Reverse KL on expert top-32 support plus a tail bucket is balanced first by question then by route; a frozen merged self-teacher preserves capabilities, followed by remerging/refinement for lagging domains.

**Experimental protocol**: The industrial setting uses an internally continued-pretrained Qwen3.6-35B-A3B student and six specialists for 164 steps with 256 fresh questions and learning rate 1e-6. After the first quarter of training, each route replays at most the same number of error questions; refinement lasts ten steps with recovery/overlap thresholds 0.5/0.8. A public Qwen3-4B setting covers MedQA, CaseHOLD, FinQA, IFBench and τ²-Telecom; validation selects checkpoints, and results report average gain recovery plus normalized domain scores.

**Results**: In v1 Table 2, the industrial student's average is 70.10 and the specialist reference 73.67; the full recipe reaches 73.57 or 97.0% recovery, versus IM-MOPD's 72.95/79.8%, merging alone's 24.1% recovery and consolidation's 91.3%. In public Table 6, the student averages 44.1 and the full recipe 70.4/97.5% recovery, versus consolidation's 95.7% and IM-MOPD's 94.1%; 97.5% is not task accuracy.

**Conditions and limitations**: Recovery is (integrated mean−student mean)/(specialist-combination mean−student mean), not the mean of per-domain ratios. Four industrial-domain benchmark/data sources are undisclosed, and equal candidate pools/update budgets do not eliminate screening-judge, replay-query, merge or refinement costs. Specialists must share architecture and tokenizer; industrial and public settings require separate interpretation.

**Datasets**: IFEval; MM-IFEval; MIA-Bench; IMO-AnswerBench; MathVision; LogicVista; MMMU-Pro; MedQA; CaseHOLD; FinQA; IFBench; τ²-Telecom; Undisclosed benchmarks for four industrial domains

**Implementation conditions**: 

Read version: arXiv 2611.32515v1. Sections 3–4, Equations 1–8, Tables 1–4, Appendices B/C Tables 5–6 and D.2.

[Data protocol](data-protocols.md#branch-and-consolidate)

## ELPSD

**The Teacher Is Already Inside: Self-Distilling Looped Language Models Beyond Their Last Loop** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32452v1) · [PDF](https://arxiv.org/pdf/2611.32452v1)

**Contribution**: ELPSD freezes a looped language model's initial weights and extrapolates a teacher from first- and last-loop log distributions as (1+w)log p_last−w log p_first. Full-vocabulary reverse KL on the student's own last-loop trajectories directly trains the deployed loop.

**Mechanism**: ELPSD freezes a looped language model's initial weights and extrapolates a teacher from first- and last-loop log distributions as (1+w)log p_last−w log p_first. Full-vocabulary reverse KL on the student's own last-loop trajectories directly trains the deployed loop.

**Experimental protocol**: Ouro-1.4B-Thinking has 24 layers and four loops. Training uses 14,684 DeepMath questions, 64 questions×eight responses, 100 single-update steps, learning rate 1e-6, one eight-GPU node and seed 42; w=0.5, r=1 and early exit is disabled. A float32 teacher copy extracts loops 1/4 in one forward pass; step-100 evaluation uses 630 questions across five mathematics tasks, eight samples/question, temperature 0.6, top-p 0.95 and length 16,384, then equally averages the five avg@8 task scores.

**Results**: In v1 Table 2, the five-task averages are 61.15 for base, 62.32 for GRPO, 50.16 for RLTT, 61.77 for OPSD and 63.69 for ELPSD. ELPSD scores 47.50/41.25/46.67 on AIME24/25/26, 93.05 on MATH500 and 90.00 on AMC23, averaging 2.54 percentage points above base.

**Conditions and limitations**: No external teacher, privileged answer or reward in the objective does not remove the frozen-teacher memory or extra training forward pass; deployment still uses four loops. Exact full-vocabulary KL/gradients at sampled prefixes do not establish an unbiased full-sequence gradient including derivatives through sampled states. Evidence uses one base and training seed; the divergence proposition for refreshing extrapolated teachers assumes a fixed reference and exact fitting in idealized rounds.

**Datasets**: DeepMath; AIME24/25/26; MATH-500; AMC23

**Implementation conditions**: 

Read version: arXiv 2611.32452v1. Sections 3–4, Equations 1–5, Tables 1–3, Appendices A and B.

[Data protocol](data-protocols.md#elpsd)

## STAR

**STAR: Counterfactual Dual-World Rollouts and Spatial Target Adaptive Reconstruction for Visual On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32472v1) · [PDF](https://arxiv.org/pdf/2611.32472v1) · [Code](https://github.com/xiaolingdudu/STAR)

**Contribution**: STAR builds counterfactual image worlds with opposite answers and independently samples student rollouts in each. A cropped teacher versus uniform-color crop log difference reconstructs the target, with student-attention/teacher-center KL controlling extrapolation strength before JSD matching.

**Mechanism**: STAR builds counterfactual image worlds with opposite answers and independently samples student rollouts in each. A cropped teacher versus uniform-color crop log difference reconstructs the target, with student-attention/teacher-center KL controlling extrapolation strength before JSD matching.

**Experimental protocol**: The corpus contains 6,176 verified image pairs with the same question but different local facts. Qwen3.5-4B/9B and other models train for 130 steps on 96 pairs×eight responses/image=1,536 trajectories, using 64 H20 GPUs, learning rate 2e-6 and ten warm-up steps. Six fine-grained tracks form an equal-weight Avg6; greedy, non-thinking evaluation permits 8,192 tokens with rule-based/GPT-OSS-120B grading, and four out-of-domain tasks are separate. The base teacher is fixed, attention layer is 20, ρ=0.1 and β=1; there is no auxiliary attention loss.

**Results**: In v1 Table 1, Avg6 rises from 71.27 to 79.31 for 4B (+8.04 percentage points) and 74.01 to 78.91 for 9B (+4.90). Section 4.4 uses a separate diagnostic learning rate: STAR reaches OPSD's 74.77% endpoint in 1.48 versus 6.98 hours, or 4.7 times faster, with diagnostic STAR ending at 78.76 rather than the main 79.31. Table 3 reports 78.46 for dual worlds/fixed strength, 78.76 for one world/adaptive strength and 79.31 for the full method.

**Conditions and limitations**: Training requires boxes, local image editing and external verification. The 4.7-fold diagnostic measures training plus saving to a threshold, excludes paired-image generation and is not a universal total-training speedup. Attention divergence controls a detached target without proving causal attention; ViCARD uses different Fine Avg weights, decoding and judges, and STAR is not best on every individual task.

**Datasets**: STAR-6K; Vision-OPD-6K; V* Bench; ZoomBench; HR-Bench 4K/8K; MME-RealWorld EN/CN; DynaMath; MMVP; LogicVista; CV-Bench

**Implementation conditions**: The teacher_regularization=ema configuration has update_rate=0 and therefore freezes the teacher. The union of student-top-100 and positive-teacher-top-20 support plus a tail bucket is not full-vocabulary matching; the historical loss averages valid tokens per microbatch before sequence/rank scaling. The public 27B constant-learning-rate recipe differs from the released step-80 decay schedule, for which documentation supplies overrides.

Read version: arXiv 2611.32472v1. Sections 3–4.4, Equations 1–8, Tables 1–5.

[Data protocol](data-protocols.md#star)

## CaptionOPD

**Describe, Don't Ask: Caption-Driven On-Policy Distillation for Fine-Grained Visual Perception** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32463v1) · [PDF](https://arxiv.org/pdf/2611.32463v1)

**Contribution**: CaptionOPD replaces image-specific question–answer pairs with 11 fixed general, part, color, counting, text and other caption prompts. General captions are sampled on boxed images and handed off to unboxed inputs with first-sentence loss masked; clear/degraded-crop VAD targets supervise visual details.

**Mechanism**: CaptionOPD replaces image-specific question–answer pairs with 11 fixed general, part, color, counting, text and other caption prompts. General captions are sampled on boxed images and handed off to unboxed inputs with first-sentence loss masked; clear/degraded-crop VAD targets supervise visual details.

**Experimental protocol**: Qwen3.5-4B/9B use 6,241 image–box pairs×eight prompts=49,928 instances. Region-size groups receive one, two or three general captions and otherwise distinct focused prompts; full-parameter training lasts one epoch at learning rate 2e-6 and global batch 768 with an EMA teacher. Eight fine-grained benchmarks and eight additional 9B general benchmarks use matched prompts, greedy non-thinking decoding and length 4,096, with Qwen3.8-27B when an LLM judge is needed; all supervised tokens in a batch receive equal weight.

**Results**: In v1 Table 2, the eight-task average rises from 59.69 to 67.30 for 4B (+7.61 percentage points) and 61.09 to 71.58 for 9B (+10.49); 9B VAD scores 69.50. Table 4 progresses from 69.51 without handoff to 70.93 with handoff and 71.58 with size-based allocation, while Table 3's broader eight-task mean rises from 70.69 to 72.07. For 4B, V* improves from 84.29 to 87.96 but trails VA-OPD's 94.24, and HR8K declines from 79.12 to 78.62.

**Conditions and limitations**: Removing QA labels still requires images and region boxes, and the first sentence is a student-generated textual anchor rather than ground truth. Handoff reuses boxed-input captions for scoring on unboxed inputs without regeneration, so not every update uses trajectories sampled under exactly the scoring input. Focused captions retain boxes while general captions mask the first sentence; clear/degraded teacher views and EMA add training cost, and the 24K-pair scaling experiment is separate from the main tables.

**Datasets**: Vision-OPD-6K; ZoomGainBench; ZoomBench; V* Bench; HR-Bench 4K/8K; MME-RW-Lite; TreeBench; VisualProbe; PerceptionBench; MMVP; BLINK; CV-Bench; CharXiv-DQ/RQ; SEED-Bench-2-Plus; MMStar

**Implementation conditions**: 

Read version: arXiv 2611.32463v1. Sections 2.3–4.5, Equations 4–10, Algorithm 1, Tables 1–5, Appendices A/B/D/F/G.

[Data protocol](data-protocols.md#captionopd)

## Veto

**Stable On-Policy Distillation through Adaptive Target Reformulation** · Findings of ACL 2026 · published

[Paper](https://arxiv.org/abs/2601.07155v3) · [PDF](https://arxiv.org/pdf/2601.07155v3) · [Formal](https://aclanthology.org/2026.findings-acl.2094/) · [Code](https://github.com/jjun-0824/Veto)

**Contribution**: Veto reconstructs a geometric target proportional to teacher probability times student probability raised to β, then applies forward or reverse KL on student trajectories. Decaying β over training regulates early supervision and distribution sharpening.

**Mechanism**: Veto reconstructs a geometric target proportional to teacher probability times student probability raised to β, then applies forward or reverse KL on student trajectories. Decaying β over training regulates early supervision and distribution sharpening.

**Experimental protocol**: A Qwen2-0.5B-Instruct student uses a task-SFT 7B teacher on GSM8K, HumanEval and DialogSum, with additional Gemma2-2B/9B experiments. Training uses two H100-80GB GPUs, three epochs and learning rate 1e-5; β is grid-selected and linearly decayed, with main-table initial values 0.8/1.0/0.3 for mathematics/code/summarization. Metrics are accuracy, pass@1/10 and GPT-4o-mini pairwise preference win rate, respectively.

**Results**: In v3 Table 2, GSM8K improves from standard on-policy KD's 35.1% to 39.9%, HumanEval pass@1/10 from 22.9/35.3 to 29.0/37.7, and DialogSum win rate from 54.3 to 56.5. Table 3's Gemma mathematics score improves from 49.8 to 51.2, versus the teacher's 77.2; main experiments use forward KL, while reverse-KL explanations/ablations do not redefine every main-table recipe.

**Conditions and limitations**: The geometric product changes the target rather than only sampling or ordinary probability interpolation. The fixed-point sharpening expression applies only for 0≤β<1, not β=1 or the released 1.2 configuration; probability-coordinate asymptotics do not establish that forward-KL gradients universally explode in logit or model-parameter coordinates. Task-specific β tuning and teacher SFT add cost.

**Datasets**: GSM8K; HumanEval; DialogSum

**Implementation conditions**: The GSM configuration uses reverse_kl with β decreasing from 1.2 to zero, unlike the main-table forward-KL/β=0.8 description. The implemented schedule also differs from repeatedly multiplying β as suggested by the algorithm pseudocode.

Read version: arXiv 2601.07155v3. Sections 3–5, Algorithm 1, Tables 2–3, Appendix A.

[Data protocol](data-protocols.md#veto)

## ORBIT

**ORBIT: On-policy Exploration-Exploitation for Controllable Multi-Budget Reasoning** · EMNLP 2026 Findings · published

[Paper](https://arxiv.org/abs/2601.08310v2) · [PDF](https://arxiv.org/pdf/2601.08310v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.36/)

**Contribution**: ORBIT first trains four budget-specific experts through long-budget expansion and successively halved truncation in RL. Averaged expert weights initialize a single prompt-controllable student, and uniformly routed multi-teacher reverse-KL distillation consolidates the modes.

**Mechanism**: ORBIT first trains four budget-specific experts through long-budget expansion and successively halved truncation in RL. Averaged expert weights initialize a single prompt-controllable student, and uniformly routed multi-teacher reverse-KL distillation consolidates the modes.

**Experimental protocol**: DeepSeek-Distill-Qwen-1.5B uses 2K/4K/8K/16K budgets; Qwen3-4B-2507-Thinking and Openmath-Nemotron-7B use 4K/8K/16K/32K. Training uses DAPO-17K or Polaris-53K: RL has batch 256, rejection pool 512, eight responses and learning rate 1e-6; OPD has batch 1,024, one response and KL coefficient 1. Evaluation uses AIME24/25 avg@32, BeyondAIME/GPQA avg@8 and MMLU-Pro avg@1, alongside average output length in K tokens.

**Results**: In v2 Table 1, the 1.5B initial model averages 25.0 with 15.2K output tokens, versus Low's 26.5/2.0K and Xhigh's 34.5/7.0K. Qwen3-4B starts at 70.3/15.8K, with Low at 54.0/2.7K and Xhigh at 71.7/13.5K; substantial accuracy losses can accompany lower budgets. Performance is not strictly monotonic task by task: 1.5B GPQA Low scores 34.8 versus Mid's 34.3.

**Conditions and limitations**: Avg@32 is average accuracy over 32 generations, not pass@32. Mode comparisons describe deployment cost/quality choices, while total expert-RL, merging and final-distillation compute/wall-clock are not reconciled for these settings; shorter outputs cannot be interpreted as training savings. The reverse-KL equation uses sampled sequence log ratios, and a full-vocabulary implementation was not established.

**Datasets**: DAPO-Math-17K; Polaris-53K; AIME24/25; BeyondAIME; GPQA-Diamond; MMLU-Pro

**Implementation conditions**: 

Read version: arXiv 2601.08310v2. Sections 3–5, Equations 5–12, Tables 1–2, Appendices B/C/E.

[Data protocol](data-protocols.md#orbit)

## DASD

**Distribution-Aligned Sequence Distillation for Superior Long-CoT Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2601.09088v1) · [PDF](https://arxiv.org/pdf/2601.09088v1) · [Project](https://github.com/D2I-ai/dasd-thinking)

**Contribution**: The pipeline progresses from low- to high-temperature sequence SFT, filters by teacher–student probability differences, then continues SFT on mixed-policy data formed by truncating an earlier student response and appending teacher rewrites. It is sequence distillation with mixed trajectory provenance, distinct from online prefix-conditioned KL.

**Mechanism**: The pipeline progresses from low- to high-temperature sequence SFT, filters by teacher–student probability differences, then continues SFT on mixed-policy data formed by truncating an earlier student response and appending teacher rewrites. It is sequence distillation with mixed trajectory provenance, distinct from online prefix-conditioned KL.

**Experimental protocol**: Qwen3-4B-Instruct-2507 learns from gpt-oss-120B using 105K low-temperature, 330K high-temperature and 12.7K mixed examples, approximately 448K total. The first stages use learning rates 5e-5 then 1e-5, 64K packing/ZeRO-3, batch 64 and six epochs; mixed construction finds 15K truncated responses among 50K student answers and randomly cuts after the midpoint for teacher continuation. Evaluation averages 64 samples/question at temperature/top-p 1, with output limits 102,400 for AIME and 81,920 for LCB/GPQA.

**Results**: In v1 Table 6, final AIME24/25 scores are 88.5/83.3, LCBv5/v6 69.3/67.5 and GPQA-Diamond 68.4. Table 7's high-temperature endpoint is 87.7/83.0/68.4/67.2/67.6, so mixed data adds 0.8/0.3/0.9/0.3/0.8 points. Table 5's smaller 7.7K mixed-data ablation differs from the final 12.7K set.

**Conditions and limitations**: Most training is offline SFT, and mixed examples come from a prior student rather than being refreshed at every KL update. The 448K count excludes teacher generation/filtering budgets and evaluation allows extremely long responses. Table 5's degradation from masking student prefixes is specific to that mixed-data recipe and does not establish that retaining student errors benefits all OPD methods.

**Datasets**: NVIDIA AceReason/NuminaMath; OpenCodeReasoning; OpenScience; AM-DeepSeek-R1-Distilled-1.4M; AIME24/25; LiveCodeBench v5/v6; GPQA-Diamond

**Implementation conditions**: 

Read version: arXiv 2601.09088v1. Sections 3–7, Tables 1–7, especially Sections 5, 6.4 and 7.3.

[Data protocol](data-protocols.md#dasd)

## CORD

**CORD: Bridging the Audio-Text Reasoning Gap via Weighted On-policy Cross-modal Distillation** · ACL 2026 Findings · published

[Paper](https://arxiv.org/abs/2601.16547v1) · [PDF](https://arxiv.org/pdf/2601.16547v1) · [Formal](https://aclanthology.org/2026.findings-acl.1581/)

Formal title: CORD: Bridging the Audio–Text Reasoning Gap via Weighted On-policy Cross-modal Distillation

Read-version authors: Jing Hu; Danxiang Zhu; Xianlong Luo; Dan Zhang; Shuwei He; Yishu Lei; Haitao Zheng; Shikun Feng; Jingzhou He; Yu Sun; Hua Wu; Haifeng Wang

Formal-record authors: Jing Hu; Danxiang Zhu; Xianlong Luo; Dan Zhang; Shuwei He; Yishu Lei; Shikun Feng; Hai-Tao Zheng; Jingzhou He; Yu Sun; Hua Wu; Haifeng Wang

**Contribution**: CORD uses a text view of the same model to supervise student trajectories from an audio view. Reverse KL is weighted both by high-KL positions and early positions, while a judge of consistency with a text reference answer supplies a sequence-level GRPO signal.

**Mechanism**: CORD uses a text view of the same model to supervise student trajectories from an audio view. Reverse KL is weighted both by high-KL positions and early positions, while a judge of consistency with a text reference answer supplies a sequence-level GRPO signal.

**Experimental protocol**: Qwen2-Audio-7B-Instruct and Step-Audio2-mini use 80K NuminaMath texts paired with Kokoro-synthesized speech. The 20 highest-KL sequence positions receive α=2 and positional weights decay from 2 to 1; these are not top-20 vocabulary tokens. AdamW uses learning rate 3e-5, responses up to 200 tokens, CORD sampling temperature 1 and GRPO temperature 1.5 with groups of four; Table 3's full recipe runs 3,000 steps, evaluating MMSU, OBQA, GSM8K and MMAU.

**Results**: In v1 Table 1, Qwen2-Audio audio accuracies change from 36.04/51.20/20.73 to 38.06/52.77/36.20. The AVG column's 15.25→8.90 is the mean modality gap relative to fixed base-text scores, where lower is better, not average accuracy. Table 2's MMAU mean declines from 60.81 to 60.01; Table 3 shows GRPO collapse at 1,000 steps and recovery with the full 3,000-step recipe.

**Conditions and limitations**: The judge was distilled from millions of proprietary-model outputs, and its claimed 99% agreement is an author-side test rather than external calibration; consistency with a text answer does not guarantee truth. How Section 3's grouped GRPO objective combines with Section 4.1's single-rollout CORD, text-branch detachment/updates and total cost remain unresolved without a complete implementation. Supervised paired views and synthesized speech do not establish comprehensive generalization to naturally noisy audio.

**Datasets**: NuminaMath 80K paired with Kokoro-synthesized speech; VoiceBench MMSU/OBQA; GSM8K; MMAU Music/Sound/Speech

**Implementation conditions**: 

Read version: arXiv 2601.16547v1. Sections 3–4, Equations 2–13, Tables 1–3.

[Data protocol](data-protocols.md#cord)

## DAIL (offline control)

**Making Expert Reasoning Learnable with Self-Distillation** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2602.02405v2) · [PDF](https://arxiv.org/pdf/2602.02405v2) · [Formal](https://proceedings.mlr.press/v306/mendes26b.html) · [Code](https://github.com/ethanm88/DAIL)

**Contribution**: DAIL generates detailed trajectories offline under reference-expert-solution conditioning. Its contrastive objective subtracts a negative-reference KL, conditioned only on solution landmarks, from the positive-teacher reverse KL to discourage rationalization shortcuts; mixed generation is not online parameter updating.

**Mechanism**: DAIL generates detailed trajectories offline under reference-expert-solution conditioning. Its contrastive objective subtracts a negative-reference KL, conditioned only on solution landmarks, from the positive-teacher reverse KL to discourage rationalization shortcuts; mixed generation is not online parameter updating.

**Experimental protocol**: Qwen2.5-7B uses 417 e1-verifiable examples, while Qwen3-8B/14B use 669 e1-proof examples. Training uses LoRA rank/alpha 32/32, learning rate 2e-4, effective batch four, γ=0.1 chosen on 100 validation questions, five non-reasoning or three reasoning-model epochs and four A40 GPUs. Four reasoning benchmarks use 128 samples/question for pass@k at default temperature 0.6; v2 budget evaluation forces a final-answer prompt, with nonresponses at most 0.2%.

**Results**: In v2 Appendix Table 8, Qwen2.5 AIME24/25 pass@128 rises from 51.7 to 63.3, while pass@1 declines from 9.8 to 8.8. BeyondAIME and IMO-AnswerBench pass@128 improve from 41.0 to 46.0 and 33.5 to 37.8, respectively; Appendix Table 11's Llama3.1-8B BeyondAIME pass@128 remains 24.0, showing no universal gain.

**Conditions and limitations**: The main method is explicitly off-policy/offline; Appendix C.7's online variant is exploratory and converges slowly. The reported 0.1 H100-hours/epoch is converted from A40 measurements and excludes synthetic-data generation, so it is not end-to-end cost. Broader large-k search coverage can coincide with lower pass@1, and not every base/task benefits.

**Datasets**: e1-verifiable417; e1-proof669; AIME24/25; BeyondAIME; IMO-AnswerBench; GPQA-Diamond; Reasoning Gym

**Implementation conditions**: The student_propose generation script swaps proposer/validator views to implement the paper's direction, unlike the default reverse mode. Thresholds zero and one trigger special branches rather than merely continuous numeric settings; the pipeline depends on SLURM and was not independently run.

Read version: arXiv 2602.02405v2. Sections 2–3.4, the contrastive objective, Appendices C.1/C.4/C.6/C.7 and Tables 8/10/11.

[Data protocol](data-protocols.md#dail-offline-control)

## π-Distill / PI-OPSD

**Privileged Information Distillation for Language Models** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2602.04942v3) · [PDF](https://arxiv.org/pdf/2602.04942v3) · [Formal](https://proceedings.mlr.press/v306/penaloza26a.html)

**Contribution**: A shared-parameter privileged-information teacher and unprivileged student play two roles. π-Distill combines rewards and dual-role KL on teacher trajectories, whereas the PI-OPSD comparator combines environment rewards and reverse KL to the PI teacher on student trajectories; their sampling sources differ.

**Mechanism**: A shared-parameter privileged-information teacher and unprivileged student play two roles. π-Distill combines rewards and dual-role KL on teacher trajectories, whereas the PI-OPSD comparator combines environment rewards and reverse KL to the PI teacher on student trajectories; their sampling sources differ.

**Experimental protocol**: Experiments use Qwen3-4B/8B and an SFT-warmed R1-Distill-Llama-8B. Modified τ-Bench replaces the user simulator with Qwen-14B and removes transfer-to-human tools, using 500 retail training, 115 retail holdout and 50 airline tasks; modified TravelPlanner uses 45 training and 180 holdout tasks with rewritten constraint rewards. Successful DeepSeek-V3.1 action trajectories form PI, available for only 300/500 retail tasks; two H100 GPUs and three seeds support 600 τ-Bench or 400 TravelPlanner gradient steps, selecting the best consecutive-three-checkpoint average.

**Results**: In v3 Table 1, Qwen3-8B TravelPlanner/Retail/Airline RL scores are 27.5/23.9/6.67%; PI-OPSD obtains 37.5±1.53/27.3±0.33/14.0±5.66%, and π-Distill at α=0.5 obtains 41.1±7.24/30.6±0.67/7.33±1.15%. R1 PI-OPSD scores only 2.0 on airline versus SFT+RL's 7.33, so the methods do not dominate every setting.

**Conditions and limitations**: π-Distill's student update is off-policy on teacher trajectories, while its teacher is constrained by RL and student KL; PI-OPSD also uses environment reward and is not reward-free OPSD. Modified simulators, tools and rewards prevent direct comparison with original benchmark leaderboards, and PI selection, RL fallback for missing PI and checkpoint selection affect conclusions. The body gives a 25K length limit, while Table 2 lists 35K exceptions for RL/OPSD.

**Datasets**: Modified τ-Bench Retail/Airline; Modified TravelPlanner; GEM QA: seven environments; DeepSeek-chat-v3.1 action trajectories

**Implementation conditions**: 

Read version: arXiv 2602.04942v3. Sections 3–8, Equations 2–5, Table 1, Appendices B/C/E.3 Table 2 and F/G.

[Data protocol](data-protocols.md#π-distill--pi-opsd)

## Prefix OPD

**Fast and Effective On-policy Distillation from Reasoning Prefixes** · Findings of ACL 2026 · published

[Paper](https://arxiv.org/abs/2602.15260v1) · [PDF](https://arxiv.org/pdf/2602.15260v1) · [Formal](https://aclanthology.org/2026.findings-acl.1276/)

**Contribution**: Prefix distillation early-stops student training rollouts and learns only from their prefixes, with sampled-token log-ratio teacher signals. A schedule can start at one token and add 256 after each update, while deployment restores a 16,384-token limit.

**Mechanism**: Prefix distillation early-stops student training rollouts and learns only from their prefixes, with sampled-token log-ratio teacher signals. A schedule can start at one token and add 256 after each update, while deployment restores a 16,384-token limit.

**Experimental protocol**: Qwen3-1.7B/8B-Base students use a Qwen3-8B teacher and 30.7K sampled OpenThoughts3 prompts. OPD trains for 60 steps with batch 512, four answers/question, learning rate 5e-5 and eight A100 GPUs; SeqKD instead uses QwQ-32B offline answers, 192K examples and a different learning rate. MATH500/GPQA/MMLU-Pro-500 report avg@4 and AIME24/25 avg@16; AIME24 also serves as the development set for best-checkpoint selection.

**Results**: In v1 Table 2, full OPD versus prefix scheduling for 8B gives MATH500 87.4/86.9, AIME24 44.2/44.0, AIME25 33.5/33.5, GPQA 48.8/48.3 and MMLU 66.5/66.1. Estimated FLOPs decrease from 1.8e20 to 7.5e19 and eight-GPU VM time from 148.3 to 53.0 hours. Table 1's fixed 1,024-token 1.7B prefix scores only 1.1 on GPQA and 1.9 on MMLU, so not all short prefixes preserve out-of-domain performance.

**Conditions and limitations**: Hours denote elapsed time on an eight-GPU VM and exclude evaluation, not accumulated single-GPU hours; FLOP-model and wall-clock ratios are distinct. Reusing AIME24 for development and reporting creates selection bias. The formal Findings abstract reports 2–40-fold efficiency versus 2–47-fold in the read arXiv v1; concentrated prefix signals do not establish that all tasks can discard long-range supervision.

**Datasets**: OpenThoughts3; MATH500; AIME24/25; GPQA; MMLU-Pro500

**Implementation conditions**: 

Read version: arXiv 2602.15260v1. Sections 2–5, Equation 1, Tables 1–3, Appendices B and E.

[Data protocol](data-protocols.md#prefix-opd)

## GATES

**GATES: Self-Distillation under Privileged Context with Consensus Gating** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2602.20574v1) · [PDF](https://arxiv.org/pdf/2602.20574v1) · [Project](https://alexstein.app/publications/)

**Contribution**: GATES uses agreement among multiple document-conditioned teacher responses to gate updates. Qualified teacher-trajectory NLL is the main term, supplemented by clipped log-ratio advantages on student trajectories, transferring document-assisted capabilities into a question-only model.

**Mechanism**: GATES uses agreement among multiple document-conditioned teacher responses to gate updates. Qualified teacher-trajectory NLL is the main term, supplemented by clipped log-ratio advantages on student trajectories, transferring document-assisted capabilities into a question-only model.

**Experimental protocol**: Qwen3-4B-Base uses fixed Qwen2.5-32B-generated questions from Nemotron-CC-Math documents. Prefiltering at consensus≥5/8 yields 551 training and 50 holdout questions; training gates at ≥4/8. Batch 32, eight teacher and eight student rollouts, one epoch, learning rate 1e-6 and length 512 accompany λ_off=1, λ_on=0.1 and reference KL 0.02. Holdout evaluation is greedy against consensus-generated pseudo-oracle answers; four public mathematics tasks report maj@8 with length 1,024.

**Results**: In v1 Figure 4, document-free student holdout accuracy rises from 46.0 to 62.0%, and mathematics maj@8 mean from 20.2 to 35.4. The same ungated objective gives mathematics/holdout scores 31.1/54.0, versus teacher-trajectory SFT's 32.3/54.0. Figure 5's on-policy-dominant variant reaches only 30.6/48.0, so gated offline-trajectory distillation accounts for the main gains.

**Conditions and limitations**: No verified training truth is required, but documents, a question generator and 16 rollouts remain necessary; consensus does not prove correctness. The holdout has only 50 questions with model-generated oracle answers, and experiments use one base/domain; maj@8 is neither pass@8 nor greedy accuracy. The weighting and ablations do not justify attributing every gain to student-trajectory OPD or describing unlabeled training as free of external data construction.

**Datasets**: Fixed Nemotron-CC-Math questions: 551 training/50 holdout; MATH; AMC; Minerva; OlympiadBench

**Implementation conditions**: 

Read version: arXiv 2602.20574v1. Sections 3–5, Equations 1–4, Figures 4–5, Appendices A.3/A.4/A.5 Tables 6–7.

[Data protocol](data-protocols.md#gates)

## MTP Self-Distillation

**Multi-Token Prediction via Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2602.06019v2) · [PDF](https://arxiv.org/pdf/2602.06019v2) · [Code](https://github.com/jwkirchenbauer/mtp-lm)

**Contribution**: The method inserts masks after fixed data prefixes, predicts k student tokens in one pass, and lets a frozen next-token teacher rescore the local student block. Hard teacher targets train multi-token prediction without additional prediction heads.

**Mechanism**: The method inserts masks after fixed data prefixes, predicts k student tokens in one pass, and lets a frozen next-token teacher rescore the local student block. Hard teacher targets train multi-token prediction without additional prediction heads.

**Experimental protocol**: Llama3.1-8B-Magpie and Qwen3-4B-Instruct-2507 train on MetaMathQA with random block offsets and k∈[2, 16], approximately 100K steps/500M supervised tokens; the authors state that four GH200 GPUs suffice. GSM8K chain-of-thought few-shot evaluation uses flexible-extract and standard errors, with AIME25, GPQA, BBH, IFEval and CNN-DM also evaluated. Static k and confidence-adaptive ConfAdapt are separate, with SGLang throughput/latency measured independently.

**Results**: In v2 Appendix Table 1, Llama GSM8K accuracy is 69.5±1.3% for original NTP, 66.0±1.3 after training at static k=1 and 60.7±1.3 at k=2. ConfAdapt at a 90% confidence threshold can exceed effective k=3, while Qwen incurs a larger accuracy cost for similar acceleration. Effective k is average tokens emitted per forward pass, not a directly measured wall-clock multiplier.

**Conditions and limitations**: The local k-token block is student-proposed, but preceding states remain fixed corpus prefixes rather than fully student-generated histories. New masks, positions and attention handling require custom generation logic; no auxiliary verifier does not mean no customized inference. In SGLang, real concurrency overhead can offset ConfAdapt's gains; effective k, generation tokens/second excluding prefill, and end-to-end latency are distinct metrics.

**Datasets**: MetaMathQA; GSM8K; AIME25; GPQA; BBH; IFEval; CNN DailyMail

**Implementation conditions**: The ConfAdapt stops before the first below-threshold position and emits at least one token; it neither collects arbitrary noncontiguous confident positions nor uses teacher verification. gsm8k_mtp8_ca90 sets do_sample=False, k=8, threshold 0.9 and batch one; logs separately record effective k, generation tokens/second, prefill and compilation time.

Read version: arXiv 2602.06019v2. Sections 3–5, Equations 2–3, Appendices B/C Table 1.

[Data protocol](data-protocols.md#mtp-self-distillation)

## DDT / IDFT (offline control)

**Towards On-Policy SFT: Distribution Discriminant Theory and its Applications in LLM Training** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2602.12222v2) · [PDF](https://arxiv.org/pdf/2602.12222v2) · [Code](https://github.com/zhangmiaosen2000/Towards-On-Policy-SFT)

**Contribution**: IDFT reweights offline SFT tokens using a relative-distribution statistic φ. Entropy-conditioned hybrid decoding mixes answer-hinted and ordinary model views to generate corrected data before training.

**Mechanism**: IDFT reweights offline SFT tokens using a relative-distribution statistic φ. Entropy-conditioned hybrid decoding mixes answer-hinted and ordinary model views to generate corrected data before training.

**Experimental protocol**: NuminaMath comparisons include SFT, DFT and EAFT; DeepMath experiments compare HD+SFT/IDFT with rejection sampling, DPO and SimPO for Qwen2.5-7B base/instruct and R1-distill-7B. Each method receives an independent equal-effort learning-rate search. Only incorrect questions receive HD, and decoding returns to the ordinary view after the answer separator to filter chain-of-thought/answer inconsistency. Evaluation uses temperature 0.3 and 16 runs; Math-C, Math-G and General-R aggregate different benchmark groups.

**Results**: In v2 Table 1, Qwen2.5-7B-Base SFT scores Math-C/Math-G 23.93/44.24 at 32.85 GPU-hours, versus HD+IDFT's 27.37/47.07 at 214.8 GPU-hours. For the instruct model, HD+SFT reaches Math-C 36.63 versus HD+IDFT's 36.21, so IDFT is not best in every column. Table 2's fixed λ=0.5 gives 33.15 versus entropy adaptation's 36.63.

**Conditions and limitations**: Data processing precedes SFT; the on-policy title does not make this a live student-trajectory KL method, so it is an offline alignment comparator. Probability-coordinate 1/p gradients do not unconditionally imply softmax-logit explosions, and HD generation, filtering and tuning costs must be counted. The exact identity E_q[log p+H(p)]=−KL(q||p)+H(p)−H(q) gives negative drift only when KL exceeds the entropy difference; the appendix states this condition, so the body's unconditional equality to −KL is not generally valid, without independently invalidating or reproducing the empirical numbers.

**Datasets**: NuminaMath; DeepMath; AIME24; AMC23; OlympiadBench; College-Math; Math-OAI; Minerva; MMLU-STEM; ARC-Challenge

**Implementation conditions**: The HD sets λ from answer-conditioned full-vocabulary entropy/log|V| and mixes (1−λ)log p_target+λ log p_drafter; both streams share new tokens, and only the drafter remains after the separator. The example is not online optimization. IDFT detaches its weights and uses γ clipping/scheduling, distinct from fully differentiating the scalar expression; the theoretical claim remains bounded by the appendix's condition.

Read version: arXiv 2602.12222v2. Sections 2–4, Equations 2–5, Tables 1–3, Appendix B; Proposition 2.7 read against Appendix A.2.2 Equation 24's condition.

[Data protocol](data-protocols.md#ddt--idft-offline-control)

## 𝒳-KD

**𝒳-KD: General Experiential Knowledge Distillation for Large Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2602.12674v1) · [PDF](https://arxiv.org/pdf/2602.12674v1)

**Contribution**: X-KD approximates a reward posterior with AVRIL and adds reward-prior KL plus a temporal-difference residual likelihood. Its generalized branch applies GKD to mixed student/offline trajectories, whereas sequence and black-box branches learn teacher sequences.

**Mechanism**: X-KD approximates a reward posterior with AVRIL and adds reward-prior KL plus a temporal-difference residual likelihood. Its generalized branch applies GKD to mixed student/offline trajectories, whereas sequence and black-box branches learn teacher sequences.

**Experimental protocol**: T5-large teaches small/base models after task-specific SFT. XSum reports validation ROUGE-2, WMT14 en-de uses the first 10K training examples and validation BLEU, and GSM8K reports test accuracy. Appendix C lists 20K/100K/10K distillation steps, batch 32, learning rates 0.002/0.002/0.001, output length 64, on-policy α=0.5, JS β=0.5, γ=1 and λ=0.001; the standard setup uses four TITAN XP GPUs.

**Results**: In v1 Table 1, large-to-small G-XKD scores ROUGE-2 13.81, BLEU 26.73 and GSM8K 12.35, versus GKD's 13.62/26.61/12.35; mathematics ties, while MiniLLM's 12.50 is slightly higher. Large-to-base G-XKD scores 16.24/27.61/13.63. Table 2 separately reports GPT-4 wins/ties/losses: GSM8K 48.9/2.8/48.3 is not a single accuracy value.

**Conditions and limitations**: The original reward is inferred under a prior and approximation, not recovered from the teacher's actual training environment. Equation 28 is explicitly not strict Boltzmann inversion, and the generalized replacement retains assumptions; a simulated Llama2-7B-to-T5-large black-box experiment is not comprehensive validation of commercial APIs. Gains are small and do not dominate every setting.

**Datasets**: XSum; WMT14 en-de10K; GSM8K

**Implementation conditions**: 

Read version: arXiv 2602.12674v1. Sections 3–4, Equations 12–28, Algorithms 1–2, Tables 1–3, Appendix C/Table 7.

[Data protocol](data-protocols.md#𝒳-kd)

## TSD-KD

**Explain in Your Own Words: Improving Reasoning via Token-Selective Dual Knowledge Distillation** · ICLR 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2603.13260v1) · [PDF](https://arxiv.org/pdf/2603.13260v1) · [Formal](https://iclr.cc/virtual/2026/poster/10006422) · [Project](https://github.com/kmswin1/TSD-KD)

**Contribution**: TSD-KD applies a teacher reranking of the student's top-10 candidate tokens and a Plackett–Luce loss in the contiguous opening prefix that accumulates 10% of sequence entropy. Across the sequence, teacher–student entropy gaps gate JSD, with additional entropy minimization on the 10% highest-entropy positions.

**Mechanism**: TSD-KD applies a teacher reranking of the student's top-10 candidate tokens and a Plackett–Luce loss in the contiguous opening prefix that accumulates 10% of sequence entropy. Across the sequence, teacher–student entropy gaps gate JSD, with additional entropy minimization on the 10% highest-entropy positions.

**Experimental protocol**: Qwen2.5-Instruct-14B teaches 1.5B and Gemma2-9B teaches 2B, using only UltraInteract prompts to generate student responses. JSD β=0.9 and indirect-loss weight 0.1 accompany batch 128, three epochs, length 1,024 and AdamW/cosine scheduling; learning rates are 5e-6 for Qwen and 1e-7 for Gemma, with warm-up fraction 0.1. Ten mathematics, science, coding and instruction benchmarks are reported separately.

**Results**: In v1 Tables 1–2, Qwen1.5B MATH improves from 16.9 to 26.1 versus the teacher's 21.7, GSM8K from 57.1 to 60.1 and SciQ from 85.5 to 93.0 versus the teacher's 86.4. MBPP's 42.1 is below MiniLLM's 42.2, so the method is not uniformly best; the MATH gain is 54.4% relative but 9.2 percentage points absolute.

**Conditions and limitations**: Indirect ranking concerns next-token candidates at one prefix, not whole responses. The opener is a contiguous cumulative-entropy prefix, whereas entropy regularization selects noncontiguous high-entropy positions; the entropy-minimizing objective does not preserve all exploration. The released training path remains incomplete: train.sh passes a fifth indirect_kd_alpha argument that train.py does not read, the current 0.1 matches a class default without establishing CLI configurability, stored responses enter messages without an online-loss override, and the random 1% split has no fixed seed. Checkpoints or batch configurations alone do not establish reproducibility.

**Datasets**: UltraInteract; GSM8K/Plus; MATH; MBPP; IFEval; MMLU-STEM/Pro-Math; SciQ; BBH; MuSR

**Implementation conditions**: The a76fdb9e63 project version contains entropy and ranking helpers, but DistillTrainer merely inherits SFTTrainer without wiring online generation, teacher calls or the corresponding training losses into its training path.

Read version: arXiv 2603.13260v1. Sections 3–4, Equations 4–13, Algorithm 1, Tables 1–3, Appendix A.9/Table 10.

[Data protocol](data-protocols.md#tsd-kd)

Formal record: [ICLR 2026](https://iclr.cc/virtual/2026/poster/10006422) · accepted; proceedings publication unconfirmed

Read-version authors: Minsang Kim; Seung Jun Baek

Official-program authors: Minsang Kim; Seung Baek

## EOPD

**Entropy-Aware On-Policy Distillation of Language Models** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2603.07079v3) · [PDF](https://arxiv.org/pdf/2603.07079v3) · [Formal](https://proceedings.mlr.press/v306/jin26e.html) · [Code](https://github.com/WLS04/EOPD)

**Contribution**: EOPD retains the sampled-token PPO-style reverse-KL advantage and adds forward KL on renormalized teacher-top-K probabilities when teacher entropy exceeds a threshold. This transfers uncertainty over multiple plausible continuations at student prefixes.

**Mechanism**: EOPD retains the sampled-token PPO-style reverse-KL advantage and adds forward KL on renormalized teacher-top-K probabilities when teacher entropy exceeds a threshold. This transfers uncertainty over multiple plausible continuations at student prefixes.

**Experimental protocol**: A non-thinking Qwen3-8B teacher supervises 0.6B/1.7B/4B base students on MATH or 14K DAPO examples. Training uses batch 128/minibatch 32, one response, learning rate 3e-6, four A100 GPUs, three/two epochs and length 4,096, with entropy threshold 0.8, forward-KL weight 1 and top-16 support. Six mathematics tasks use temperature 1, top-p 0.8 and length 8,192, reporting avg@8 and pass@8 separately.

**Results**: In v3 Table 2, 4B AIME24 avg@8 decreases from OPD's 18.33 to 17.92 while pass@8 rises from 26.67 to 36.67. MATH500 avg@8 improves from 78.81 to 80.20 and pass@8 from 90.80 to 93.00; 1.7B Olympiad pass@8 declines from 51.56 to 51.11. Appendix A reports approximately 2.16 extra seconds/step or 4.5%, plus 219.3 MB additional memory, not total memory.

**Conditions and limitations**: Top-16 renormalization applies to the teacher; student probabilities may retain full-vocabulary normalization, so both sides are not necessarily locally normalized. Main OPD/GRPO comparisons differ in one/eight samples and chat templates; teacher-high-entropy selection differs from TSD entropy minimization and SRPO downweighting, and toy top-10 updates do not characterize all reverse-KL training. README top-32 versus paper top-16 and the missing on_policy_it.sh remain unresolved; EOS integer substitution is Qwen-specific rather than general tokenizer alignment, and generic evaluation requires an explicit reward path instead of treating its mean as pass@8 reproduction.

**Datasets**: MATH; DAPO-Math-14K; MATH500; AIME24/25; AMC23; Minerva; OlympiadBench; GPQA-Diamond; MMLU-Pro; AlpacaEval2

**Implementation conditions**: The teacher registers as RefPolicy; a batch copy replaces the first response token 151643 with 151645 for Qwen EOS handling, and workers return ref_entropy plus optional ref_topk. The actor requires entropy and teacher top-K, with distinct student full/local normalization switches. main_eval averages existing responses and then averages by data_source; it neither generates responses nor estimates pass@8.

Read version: arXiv 2603.07079v3. Sections 4–5, Equations 9–10, Tables 2–3, Appendix A/Tables 8–9.

[Data protocol](data-protocols.md#eopd)

## REOPOLD

**Scaling Reasoning Efficiently via Relaxed On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2603.11137v2) · [PDF](https://arxiv.org/pdf/2603.11137v2) · [Formal](https://neurips.cc/virtual/2026/poster/150064)

Read-version authors: Jongwoo Ko; Sara Abdali; Young Jin Kim; Tianyi Chen; Pashmina Cameron

Formal-record authors: Jongwoo Ko; SARA Abdali; Young Jin Kim; Tianyi Chen; Pashmina Cameron

**Contribution**: REOPOLD selects tokens by student entropy and clips the negative tail of teacher log-ratio credit at c_λ=log(λ)/(1−λ). It first masks extreme negative credit to preserve exploration, then switches to high-entropy refinement, changing sampled-token credit assignment.

**Mechanism**: REOPOLD selects tokens by student entropy and clips the negative tail of teacher log-ratio credit at c_λ=log(λ)/(1−λ). It first masks extreme negative credit to preserve exploration, then switches to high-entropy refinement, changing sampled-token credit assignment.

**Experimental protocol**: The v2 mathematics setting distills SkyWork-OR1-Math-7B to R1-Distill-1.5B and also tests cross-vocabulary Phi-4 teachers. OpenR1-Math-46K training uses eight responses, length 8,192, batch 128/minibatch 32, 300 iterations for 1.5B or 200 for 7B, λ=0.3, top-20% entropy allocation and a switch after 100/50 steps, on eight H100 GPUs. Evaluation uses temperature 0.6, top-p 0.95 and length 32,768, reporting means±standard deviations across five runs; visual/tool settings have separate protocols.

**Results**: In v2 Table 3, the six-task mathematics mean with the SkyWork teacher improves from standard OPD's 54.4±0.2 to 57.1±0.3. With cross-vocabulary Phi-4, it rises from 35.1±1.1 to 47.0±0.4, recovering above the original student's 44.4 after standard OPD falls below it. The maximum 12-fold claim concerns sampling efficiency, not directly measured wall-clock speedup.

**Conditions and limitations**: The negative-tail bound is log(λ) divided by 1−λ, not log(λ/(1−λ)); it is neither two-sided clipping nor full skew KL. Mathematics, vision and tool experiments use different settings/budgets, and optimization energy is a logit-space proxy rather than a universal model-parameter guarantee. An author-side NeurIPS 2026 claim does not alone establish official conference acceptance.

**Datasets**: OpenR1-Math-46K; AIME24/25; AMC23; MATH500; Minerva; OlympiadBench; Geometry3K; PixelReasoner-RL; InfoVQA; TallyQA; VStar

**Implementation conditions**: 

Read version: arXiv 2603.11137v2. Sections 2–4, Equations 7–14, Table 3, Appendices B/D Table 6.

[Data protocol](data-protocols.md#reopold)

## PACED

**PACED: Distillation and On-Policy Self-Distillation at the Frontier of Student Competence** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2603.11178v3) · [PDF](https://arxiv.org/pdf/2603.11178v3) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

**Contribution**: PACED weights questions by p(1−p), where p is estimated student pass rate, then normalizes weights to mean one. It distinguishes expert-conditioned teacher-trajectory forward-KL distillation from student-trajectory reverse-KL self-distillation.

**Mechanism**: PACED weights questions by p(1−p), where p is estimated student pass rate, then normalizes weights to mean one. It distinguishes expert-conditioned teacher-trajectory forward-KL distillation from student-trajectory reverse-KL self-distillation.

**Experimental protocol**: DAPO-17K is divided into two disjoint splits. gpt-oss-120B provides expert solutions; Qwen3-8B-GRPO teaches 1.7B with forward KL, while a fixed Qwen2.5-Math-7B self-teacher supports reverse KL. Default pass rates are estimated once from eight responses/question and then fixed; training uses batch 32, learning rate 1e-7, two epochs, eight H200 GPUs and length 16,384. Three mathematics tasks report avg@8 at length 30,000, while a fixed 2,000-question five-shot MMLU subset tests retention.

**Results**: In v3 Table 2, PACED-FKL scores MATH500/AIME24/AIME25 79.4/25.1/20.6 versus unweighted 76.8/21.2/17.0. Table 3's reverse-KL self-distillation scores are 93.7/31.6/25.1 versus 88.9/25.3/16.9. The ± terms are sample standard deviations computed over questions, not errors across independent training seeds.

**Conditions and limitations**: Strong-teacher-trajectory forward KL is off-policy; primary weights are fixed beforehand, and only the reverse-KL branch generates online responses. Eight-sample estimation assigns zero weight to empirical p=0/1 questions, while theoretical approximations, frontier power laws and bounded-mismatch assumptions do not establish universal optimality or perpetual retention. Expert generation, teacher GRPO and pass-rate estimation add costs.

**Datasets**: DAPO-Math-17K: two disjoint splits; MATH500; AIME24/25; MMLU: fixed 2,000-question subset

**Implementation conditions**: The worker supports sample weights, but the associated trainer generates softmax(reward/β) weights rather than the paper's pre-estimated p(1−p). The Appendix B.2 boundary concerning partially unavailable material remains; this is not a complete reproduction of the method.

Read version: arXiv 2603.11178v3. Sections 3–4, Algorithm 1, Tables 2–3, Appendices A/B.1/B.2 Table 6.

[Data protocol](data-protocols.md#paced)

## OEL

**Online Experiential Learning for Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2603.16856v2) · [PDF](https://arxiv.org/pdf/2603.16856v2) · [Code](https://github.com/microsoft/LMOps/tree/main/oel)

**Contribution**: OEL accumulates textual experience from deployment trajectories and distills an experience-conditioned frozen teacher into newly sampled student responses under fixed historical prefixes, before collecting new deployment trajectories for the next round.

**Mechanism**: Experience is extracted from completed interactions and supplied only to the teacher. The current student resamples its response under a fixed history and matches the teacher; deployment, extraction and consolidation are iterated.

**Experimental protocol**: TextArena FrozenLake and Sokoban use Qwen3-1.7B/4B/8B and 4B-Instruct, with 20/100 steps × 64 prompts per round, up to 5 interaction turns per episode, with a maximum response length of 1024 tokens per turn. Experience accumulates from 15/25/50 trajectories, with 10 seeds and lengths 2048/8192; the final checkpoint of each round is evaluated on 128 held-out maps and averaged over 10 random seeds, alongside IFEval prompt-level strict retention. Appendix C.4 approximates RKL on the student's top256 support; the released single game-evaluation invocation with held_out_rollout1 and seed=CKPT does not itself implement the 10-seed aggregate.

**Results**: In v2 §4.3, Qwen3-1.7B FrozenLake output per episode in round 3 is approximately 70% of its initial length; §4.2/4.4 curves show improved game success with retained IFEval performance. Exact pointwise success rates are not tabulated. A 20-step round entails 1280 prompt-trajectory samples, versus 6400 for 100 steps.

**Conditions and limitations**: The server needs no environment, but deployment still requires real interactions; current-response on-policy sampling does not make historical states on-policy. The frozen teacher resets to each round's initial policy, and experience extraction and collection add cost; the offline control also changes trajectory source and FKL direction, preventing a single-factor explanation. One script invocation does not reproduce 10-seed aggregation, checkpoint iteration is not training-seed replication, and game pass rate differs from IFEval prompt-level strict accuracy; the complete environment and scoring implementation has not been audited file by file.

**Datasets**: TextArena FrozenLake; TextArena Sokoban; IFEval

**Implementation conditions**: Previously inspected fixed-version source evidence specifies eval_wo_experience=True, held_out_size128/held_out_rollout1, val_only, T.7/p.8/k20 and seed=CKPT. Appendix C.4 instead defines top256 student support and the final-checkpoint mean over 10 seeds; these are distinct evaluation scopes.

Read version: arXiv 2603.16856v2. Sections 3–4; Equation 2; Algorithm 1; Figures 4–6; Appendices A/C, Table 4.

[Data protocol](data-protocols.md#oel)

## Self-Distillation Degradation

**Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?** · COLM 2026 · published

[Paper](https://arxiv.org/abs/2603.24472v4) · [PDF](https://arxiv.org/pdf/2603.24472v4) · [Formal](https://openreview.net/forum?id=Az7guis46K) · [Code](https://github.com/beanie00/self-distillation-analysis)

**Contribution**: The study varies teacher-prompt information and task coverage to examine how privileged self-distillation suppresses epistemic verbalization, then penalizes epistemic markers during GRPO to test their contribution to reasoning degradation.

**Mechanism**: Full-solution, answer-only and regenerated teacher contexts separate information richness from training objectives. A targeted GRPO intervention sets advantages at designated markers to min(A, −0.5), rather than merely comparing response lengths.

**Experimental protocol**: Version v4 covers Qwen3-1.7B/8B thinking/nonthinking, R1-Distill7B and Olmo3-7B, comparing SFT, SDPO and GRPO, with AIME24/AMC23 OOD tests and task-coverage/fixed-versus-moving-teacher ablations. DAPO-Math-17K training uses batch256×8, max20480; GRPO uses lr1e-6, whereas SDPO uses lr1e-5/JSD/top100/EMA0; evaluation draws 16 responses with max38912. Thus the comparison changes learning rate as well as objective.

**Results**: Table 1 reports, on the same questions, unguided score/length/marker count of 0.30/13054/182.5, full-solution conditioning of 0.98/1873/8.8, and removed-think conditioning of 0.78/12036/159.8. In §5.1, GRPO improves AIME54.7→56.0 and AMC89.3→91.1; full-solution SDPO reduces AIME performance by approximately 40% relatively, not 40 percentage points.

**Conditions and limitations**: Marker penalties support a causal contribution in the tested settings, not the necessity of all reflective wording or of longer reasoning; some findings are curves. Teacher movement and context information interact, so degradation is not inevitable for every newer OPSD variant; COLM2026 acceptance concerns identity while the experiments remain tied to arXiv v4. The available implementation includes SDPO and analysis but does not establish the complete min(A, −.5) intervention; RLRT sign-reversal code cannot substitute for it, and lexical substring counts depend on length and matching rules rather than directly measuring calibrated uncertainty or causal necessity.

**Datasets**: DAPO-Math-17K; AIME24; AMC23; Task-coverage control sets

**Implementation conditions**: Selected-source inspection of 7 author-source files at f067e2a809 covered README, actor/core, small-question launch/evaluation, epistemic counting and hint experiments. The unified release includes SDPO/SRPO/RLSD/RLRT, which are distinct experiments; the small-question example uses seen64/B64/G8/JSD.5/top100/lr1e-5 without environment feedback and is not the full DAPO configuration. Epistemic counts are lowercase substring counts, not word-boundary or tokenizer counts.

Read version: arXiv 2603.24472v4. Sections 3–6; Table 1; Figures 3–6; Appendix C Tables 5–8 and Appendices D/E.

[Data protocol](data-protocols.md#self-distillation-degradation)

## SRPO

**Unifying Group-Relative and Self-Distillation Policy Optimization via Sample Routing** · COLM 2026 (pre-proceedings) · accepted / pre-proceedings

[Paper](https://arxiv.org/abs/2604.02288v1) · [PDF](https://arxiv.org/pdf/2604.02288v1) · [Formal](https://proceedings.colm.cc/paper_files/paper/2026/hash/9cdb4f8c4dfa13284d2d5a6e7853e5a2-Abstract-Conference.html)

**Contribution**: SRPO routes only failed responses with informative teacher context to SDPO and routes all remaining responses to GRPO, combining outcome-relative and self-distillation supervision.

**Mechanism**: Teacher-entropy weights exp(−βH) are mean-normalized over valid SDPO tokens before aggregation across all tokens. Failed samples without teacher information remain on the GRPO path.

**Experimental protocol**: Qwen3-4B/8B nonthinking models are evaluated on four SciKnowEval science domains and ToolAlpaca, with batch32×8 rollouts, response8192 and 8×H20. SRPO uses lr5e-6, top100 JSD/EMA0.05 and entropy β1; GRPO/SDPO use different learning-rate/minibatch settings. Results select the highest avg@16 within 1/5/10-hour budgets, at evaluation temperature0.6/top-p0.95.

**Results**: Version v1 Table 1 gives the 8B five-task 10-hour average as 77.4 versus GRPO74.0 and SDPO71.1, gains of 3.4/6.3 percentage points; 4B gives 74.2 versus 69.7/66.7. In §4.4, early 1-hour step cost is higher, 83.4s versus GRPO71.0s; only at 10 hours is 75.8 versus 91.5s approximately 17.2% lower.

**Conditions and limitations**: Not every failure is distilled. Budget-constrained peak checkpoints and differing learning-rate/minibatch choices complicate attribution, and a late-stage 17.2% step-time reduction is not a measured 17.2% reduction in total training cost. Entropy is a relative confidence proxy, not a correctness guarantee.

**Datasets**: SciKnowEval Chemistry/Physics/Biology/Materials; ToolAlpaca

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2604.02288v1. Sections 3–4; Algorithm 1; Tables 1–3; Appendix B.5.

[Data protocol](data-protocols.md#srpo)

## StableOPD

**Demystifying OPD: Length Inflation and Stabilization Strategies for Large Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.08527v1) · [PDF](https://arxiv.org/pdf/2604.08527v1)

**Contribution**: Stable-OPD diagnoses abrupt repetition and truncation collapse and stabilizes training by mixing offline gold-solution SFT with a KL constraint to the initial student reference.

**Mechanism**: Same-question gold demonstrations anchor the state distribution while a student-to-initial-reference KL term constrains drift. This adds off-policy supervision to the on-policy distillation objective.

**Experimental protocol**: OpenR1 filtering yields 46K examples, split into 33K for initial SFT and 13K for OPD; Qwen2.5-Math1.5B/7B students use an OpenThinkerV3 teacher. Training uses batch64×4 generations, 1 additional gold solution per question, Adam lr1e-6 and 4×H200. AIME24/25/AMC use avg@32 and three other math benchmarks use pass@1, at temperature0.6; zlib tail compression and maximum-length truncation are monitored.

**Results**: Version v1 Table 1 increases the 7B six-task average from OPD43.8 to Stable47.6, +3.8 percentage points or approximately 8.7% relatively. Table 2 increases the 1.5B average from OPD28.0 to +KL29.7 and +mixture35.7, +7.7 percentage points overall. The abstract's average 7.2% does not replace these table-specific baselines or distinguish relative percentages from percentage points.

**Conditions and limitations**: Gold solutions are extra off-policy supervision, not merely hyperparameter tuning for unlabeled OPD; reference forwards and added SFT also cost compute. The stated tail length L=10000 with a |tail|>L condition has a boundary ambiguity that cannot be resolved without author implementation. Avoiding truncation does not demonstrate universal restoration of reasoning mechanisms.

**Datasets**: OpenR1-Math-220K filtered to 46K; NuminaMath1.5; MATH500; Minerva; OlympiadBench; AMC; AIME24/25

**Implementation conditions**: No author-code evidence resolves the tail-condition ambiguity.

Read version: arXiv 2604.08527v1. Sections 3–5; Equations 5/6; Tables 1/2; Appendix C.

[Data protocol](data-protocols.md#stableopd)

## Skill-SD

**Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1) · [Formal](https://neurips.cc/virtual/2026/poster/151567)

Read-version authors: Hao Wang; Guozhi Wang; Han Xiao; Yufeng Zhou; Yue Pan; Jichao Wang; Ke Xu; Yafei Wen; Xiaohu Ruan; Xiaoxin Chen; Honggang Qi

Formal-record authors: Hao Wang; Guozhi Wang; Han Xiao; YufengZhou; Yue Pan; Jichao Wang; Ke Xu; yafei wen; XIAOHU RUAN; xiaoxin chen; Honggang Qi

**Contribution**: Skill-SD extracts success, error and workflow skills from completed trajectories, supplies one task-selected skill only to a self-teacher, and combines student-rollout GRPO with distillation.

**Mechanism**: Task-level UCB retrieves 1 skill; the student samples without it, while an importance-weighted k3-style RKL auxiliary term matches the skill-conditioned teacher. Teacher parameters synchronize dynamically across iterations and token means determine aggregation.

**Experimental protocol**: Qwen3-4B-Instruct-2507 trains on 90 public AppWorld tasks and evaluates on 57 dev tasks across 9 applications/457 APIs; Sokoban uses 6×6 rooms with 2 boxes, 96 training/64 test tasks and at most 40 turns. Training rewards partial completion; pass@1 and completion are separate, with frozen-teacher and teacher-owned-rollout ablations. Table 5 specifies 8×L40S, batch16×4, 1 optimization epoch per batch, lr1e-6, SDL λ0.001, prompt8192/response20480, training T1 and greedy evaluation; total iterations and auxiliary-LLM cost are not fully specified.

**Results**: Version v1 Table 1 raises AppWorld accuracy from GRPO50.9 to64.9 (+14.0pp), with completion76.3→84.9, and Sokoban accuracy51.6→62.5 (+10.9pp), with completion68.8→71.1. Table 2 gives frozen-teacher AppWorld49.1; off-policy variants collapse mid-training and report pre-collapse checkpoints, not completed final runs.

**Conditions and limitations**: Skill analysis and retrieval have training cost even though inference omits skills; inference without a skill prompt does not eliminate external-model dependence. The ρ correction concerns sampled-token gradients under a given prefix and does not guarantee unbiased whole-trajectory state distributions. AppWorld uses dev rather than the hidden test set, and completion differs from success.

**Datasets**: AppWorld 90 training/57 dev tasks; gym-sokoban 96 training/64 test tasks

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2604.10674v1. Sections 3–4; Equations 1–13; Tables 1/2; Appendices D/E.

[Data protocol](data-protocols.md#skill-sd)

## RLTF-SD / FM

**Expanding the Capabilities of Reinforcement Learning via Text Feedback** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2602.02482v2) · [PDF](https://arxiv.org/pdf/2602.02482v2) · [Formal](https://proceedings.mlr.press/v306/song26c.html) · [Code](https://github.com/lili-chen/rltf) · [Project](https://rl-textfeedback.github.io/)

**Contribution**: RLTF-SD trains the no-feedback first-turn policy using feedback-conditioned second-turn responses, a first-turn reward baseline and low-variance advantage-weighted regression; RLTF-FM separately predicts critique text.

**Mechanism**: The policy samples a first answer, receives text feedback and generates a revision; the revised answer supervises the original prompt policy. The practical AWR estimator drops the full second-turn-to-first-turn importance weight, while a separate auxiliary objective models feedback.

**Experimental protocol**: Llama3.1-8B-Instruct receives simulated feedback from Qwen3-235B-A22B-Instruct-2507. ReasoningGym uses 19.8K training/200 test examples per task; math uses DAPO17K/DeepMath103K; writing uses LitBench training/2K test and WritingBench1K. Final single-turn checkpoints follow two-turn training, with groups8×32, LoRA32, lr2e-5, max8096 and SD/FM coefficients0.1/0.2; math reports mean@32, while writing uses GPT4.1-mini judging on a 1–10 scale rather than 0–1 accuracy.

**Results**: Version v2 Table 1 reports Knights single-turn GRPO0.373 versus SD0.802/FM0.880, DAPO→MATH500: 0.526→0.548/0.567, and AIME24 0.058→0.088/0.083. WritingBench scores6.71/6.39 exceed multi-turn GRPO6.29, with gains depending on domain and feedback quality.

**Conditions and limitations**: The practical AWR estimator is biased, despite the earlier unbiased-IS derivation; a two-turn mean baseline can produce zero gradient when both responses are correct. Feedback-model calls and Tinker service cost are additional, and Feedback Descent uses smaller training/validation subsets with unmatched budgets.

**Datasets**: ReasoningGym: three tasks; DAPO17K; DeepMath103K; MATH500; AIME24; LitBench; WritingBench

**Implementation conditions**: Prior implementation evidence concerns the first-turn baseline and rl_reweight_mask path. The arXiv byline uses J. Andrew Bagnell while formal metadata uses Drew Bagnell; both source-specific forms are retained.

Read version: arXiv 2602.02482v2. Sections 2–5; Equations 3–10; Table 1; Appendices D.3/D.4/D.7.

[Data protocol](data-protocols.md#rltf-sd--fm)

## OpenClaw-RL

**OpenClaw-RL: Train Any Agent Simply by Talking** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2603.10165v2) · [PDF](https://arxiv.org/pdf/2603.10165v2) · [Code](https://github.com/Gen-Verse/OpenClaw-RL)

**Contribution**: OpenClaw-RL extracts scalar PRM evaluations and retrospective corrective hints from next states and combines GRPO with hint-conditioned teacher distillation on student trajectories.

**Mechanism**: Hints are selected by teacher–student top-k overlap, with clipped log-probability gaps. Evaluative feedback remains available without a valid hint, and asynchronous interaction supplies training data.

**Experimental protocol**: Personalization uses Qwen3-4B-Thinking-2507 as policy/PRM, Qwen3-32B simulated users and GSM8K file tasks; the first message hides preferences, and success requires rule satisfaction in 3 consecutive sessions over 5 independent trials. Updates occur every16 samples, with lr1e-5, k4, 3 hints, C1 and GPU allocation4 training+2 policy serving+1 PRM forward+1 PRM serving. Retool4B/R1Distill1.5B, DAPO and AIME24 avg20 are separate extensions.

**Results**: Version v2 Table 3 gives joint minimum-session means Hybrid10.3, GRPO14.1, OPD29.7, Mem014.5 and Cognee14.9; separate optimization gives15.0/21.1/29.4/15.1/15.1. In the separate student scenario Hybrid19.2 is worse than Mem013.4, so it does not save sessions in every setting.

**Conditions and limitations**: Rule-based preferences and simulated users do not establish long-term human preference alignment or safety. The hybrid release locally normalizes weights on student top4 support but uses global teacher-old log probabilities and current/old ratios; pure OPD's teacher-topK-plus-tail RKL is a separate path. Asynchrony does not remove PRM/teacher cost, current fixed-release source does not establish historical Table 3 runs, and the oel personalization evaluator averages valid GPT4.1 votes out of5 rather than the paper's 3-consecutive-session rule, returning−1 if all fail and ignoring failed votes otherwise.

**Datasets**: GSM8K personal file tasks; DAPO; AIME24; Retool; Terminal/GUI/SWE/tool-call tasks

**Implementation conditions**: The hybrid launch uses student support K4, up to3 hints, sequence_optimal, gap clip1 and RL/OPD weights1/1; hint choice uses sequence intersection counts at the same PRM step. Weights softmax(old-logp) are detached, the globally normalized teacher−old gap is clipped before weighting, and globally normalized current/old ratios receive PPO clipping and support summation; this is not KL between two locally normalized distributions.

Read version: arXiv 2603.10165v2. Sections 3.1–3.2/4.1/4.3–4.11; Equation 1; Table 3; Appendices A.1/A.3/A.4.

[Data protocol](data-protocols.md#openclaw-rl)

## Nemotron-Cascade 2 MOPD

**Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2603.19220v2) · [PDF](https://arxiv.org/pdf/2603.19220v2) · [Data](https://huggingface.co/datasets/nvidia/Nemotron-Cascade-2-RL-Data) · [Model](https://huggingface.co/nvidia/Nemotron-Cascade-2-30B-A3B)

**Contribution**: Between Cascade RL stages, MOPD selects domain-specific teachers from the best math, RLHF and multidomain checkpoints sharing an SFT origin and distills them on student-sampled tokens.

**Mechanism**: Domain-selected teachers supply reverse-KL advantages to recover capability balance. Per-sample token means are used, and detached training/inference mismatch ratios are zeroed outside[0.5, 2].

**Experimental protocol**: Nemotron30B-A3B shares the Nano base vocabulary; MOPD draws from RLHF/IF/multidomain pools and AceReason-Math, using128 prompts×4 responses or512×1. The main text specifies lr2e-6/warmup30 and40–50 steps, whereas Appendix Table8 specifies lr3e-6, 52 steps and max98K; both are retained. AIME25 avg64 and ArenaHard v2 measure different capabilities.

**Results**: Version v2 Table 3 shows MOPD52 steps increasing ArenaHard Hard71.5→85.5 and Creative40.6→71.0; RLHF160 steps reaches80.7/71.2, so MOPD does not exceed that writing control. Figure3 shows math MOPD approximately92.0 at30 steps versus GRPO91.0 at25 steps. Final-pipeline AIME25 92.4 is not an isolated MOPD gain.

**Conditions and limitations**: Validation-based teacher-checkpoint selection and preceding SFT/RL incur cost, and step counts are not wall-clock budgets. Main-text and appendix learning rates disagree; IMO35/42 includes one reference-assisted LLM-graded problem, and full-model medal claims are not MOPD ablations. Open model/data and the NeMo framework do not establish release of the complete training recipe.

**Datasets**: AceReason-Math; IF/RLHF multidomain training pools; AIME25; ArenaHard v2; Broad full-model benchmarks

**Implementation conditions**: No complete end-to-end training-recipe release is established.

Read version: arXiv 2603.19220v2. Sections 3–4.4; Equations 2–4; Table3; Figure3; Appendices A/B, Table8.

[Data protocol](data-protocols.md#nemotron-cascade-2-mopd)

## SD-Zero

**Self-Distillation Zero: Self-Revision Turns Binary Rewards into Dense Supervision** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.12002v2) · [PDF](https://arxiv.org/pdf/2604.12002v2) · [Code](https://github.com/princeton-pli/Self-Distillation-Zero)

**Contribution**: SD-Zero first trains a reviser on correctness-conditioned revision/restatement trajectories, then freezes it to provide dense supervision on the student's own responses with binary feedback and full-response context.

**Mechanism**: Self-Revision Training (SRT) precedes on-policy distillation. The teacher reads the complete student answer and binary correctness feedback; only the aligned repeated answer span supplies the distillation loss.

**Experimental protocol**: Qwen3-4B-Instruct/Olmo3-7B train separately on OpenR1 math and Codeforces:6K filtered SRT examples plus9K distillation examples, with500 held-out questions per domain and eight-benchmark avg8 evaluation. SRT starts from10K seeds, each with1 initial answer and3 revisions; Table3 counts49K generations versus60K for baselines, but approximately224.5M versus222M sampled tokens. The main text uses16K/T.7 whereas Appendix Table6 gives distillation8192/T1, top64/non-zero-out, batch128/lr5e-6/4 GPUs; Table3's single-epoch budget and Table4's three-epoch SRT setting are distinct.

**Results**: Version v2 Table1 raises Qwen's eight-task average49.8→SRT57.6→SD-Zero60.3, a total10.5pp, and Olmo41.1→50.3→51.5, a total10.4pp. Olmo LiveCodeBench falls59.6→57.8 after SRT. Inference length is approximately half SRT's, not evidence of halved total training-token cost; another synchronized-teacher round is reported separately.

**Conditions and limitations**: Most improvement precedes distillation in SRT, and binary rewards still require answer/execution verification. A filtered6K set does not mean only6K seed questions were observed, nor do49K responses establish end-to-end compute equality. Epoch/length/temperature discrepancies remain, and the teacher's full-response context is privileged hindsight.

**Datasets**: OpenR1-Math; Codeforces C++/Python; AIME24/25; HMMT25; AMOBench; MATH; LiveCodeBench

**Implementation conditions**: Selected-source inspection verifies teacher construction chat(x)+y+Pr+y, loss only on the second y and logit alignment. Defaults NUM_REVISIONS=1/REVISE_CORRECT=0 differ from the paper's3 revisions and restatement of correct solutions; two sequential SFT stages also differ from the joint two-term description.

Read version: arXiv 2604.12002v2. Sections 2–4; Equations1–4; Tables1/3–6; Appendices C.1–C.3.

[Data protocol](data-protocols.md#sd-zero)

## Lightning OPD (offline control)

**Lightning OPD: Efficient Post-Training for Large Reasoning Models with Offline On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.13010v3) · [PDF](https://arxiv.org/pdf/2604.13010v3) · [Code](https://github.com/jet-ai-projects/Lightning-OPD)

**Contribution**: Lightning OPD uses the same teacher for initial SFT and cached token probabilities on fixed SFT-student trajectories, then studies offline updates and teacher consistency against online OPD.

**Mechanism**: The SFT-initialized reference student generates1 trajectory per prompt once; teacher log probabilities are precomputed and reused during offline optimization. These fixed trajectories are no longer current-policy rollouts after parameters change.

**Experimental protocol**: Qwen3-8B→4B and32B→8B use teacher-generated OpenThoughts3 SFT, DAPO17K and EpiCoder30K; offline training uses150 steps/batch256/max4096/lr2e-6. Math evaluation draws32 samples and code4, reporting average pass1 at T.6/p.95 and32K/40K limits; code training continues from math OPD rather than directly from SFT. MoE30B-A3B additionally uses one8H100 node.

**Results**: Version v3 Table1 shows8B AIME24 standard68.5→Lightning69.9 and LCBv5 47.3→49.5, but4B LCBv5 falls44.2→42.8. Table2 reduces8B GPUh120→30, comprising10 sampling+4 teacher+16 training GPUh; it excludes preceding3000-step SFT and is not an end-to-end30-hour base-model budget.

**Conditions and limitations**: Shared zero-gradient fixed points require representability and coverage assumptions and do not guarantee the same global optimum for capacity-limited students; teacher consistency alone does not prevent drift. A changed teacher requires regenerated SFT data and associated cost. The paper's150 steps versus release3000 rollouts and stated advantage clip±10 versus no explicit clip in the selected loss remain unresolved; complete scheduling/stopping/clipping and historical outputs are not established, and cached responses remain offline after updates.

**Datasets**: OpenThoughts3; DAPO-Math17K; EpiCoder30K; AIME24/25; HMMT25; LCBv5/v6

**Implementation conditions**: The8B release requires SFT_CHECKPOINT and cached parquet, with rollout-num-gpus0, globalbatch256/max4096/lr2e-6 and num-rollout3000. eval_config resolves dataset overrides→defaults→CLI before injecting rm_type/metadata but does not itself generate or score answers; the main8B launch lacks evaluation arguments, so utility availability does not establish all six benchmark protocols.

Read version: arXiv 2604.13010v3. Sections3.2–4.5; Theorems3.5–3.9; Tables1–6; Appendices B/E.

[Data protocol](data-protocols.md#lightning-opd-offline-control)

## π-Play

**π-Play: Multi-Agent Self-Play via Privileged Self-Distillation without External Data** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.14054v2) · [PDF](https://arxiv.org/pdf/2604.14054v2) · [Project](https://github.com/zhyaoch/pi-play)

**Contribution**: π-Play alternates an examiner, teacher and student: the examiner supplies generated QA and construction paths privileged to the teacher, while student search trajectories receive GRPO plus reverse-KL guidance.

**Mechanism**: Question construction, student optimization and teacher guidance alternate. The conceptual teacher-RL objective is implemented approximately through student-EMA teacher updates rather than direct teacher-objective optimization.

**Experimental protocol**: Qwen3-4B/4B-Instruct/8B use fixed E5-base/English-Wikipedia retrieval and exact match on seven QA benchmarks. Three rounds each contain50 examiner+50 student steps,150 for each component rather than150 total, with batch256, student group5/lr1e-6/max8192 and teacher EMA0.05; teacher weight decays by round. Best-iteration checkpoints are selected and timing uses8H20.

**Results**: Version v2 Table1 raises4B-Instruct SearchR1 Total266.0→277.2; Total sums seven accuracies, corresponding to a mean approximately38.0→39.6, not277.2% accuracy. MuSiQue falls14.4→13.4 and Bamboogle50.0→44.0. Appendix Table11 raises average step time from DrZero695.9s to725.9s, approximately4.3% extra.

**Conditions and limitations**: No externally labeled QA still requires Wikipedia and search, so it does not imply no external knowledge/data. Pseudo-answer correctness, question generation, retrieval and extra teacher forwards add costs; step efficiency is not a wall-clock multiplier. The ideal teacher objective and practical EMA approximation are distinct.

**Datasets**: Self-generated QA with Wikipedia retrieval; NQ; TriviaQA; PopQA; HotpotQA; 2Wiki; MuSiQue; Bamboogle

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2604.14054v2. Sections2–4/6; Equations1–11; Table1; Appendix B Tables6–8 and C.2 Table11.

[Data protocol](data-protocols.md#π-play)

## TIP

**TIP: Token Importance in On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.14084v4) · [PDF](https://arxiv.org/pdf/2604.14084v4) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

**Contribution**: TIP classifies tokens by student entropy and teacher–student disagreement, retaining overconfident mistakes that entropy-only selection can miss.

**Mechanism**: A normalized Soft-OR importance score selects the topρ token positions for reverse-KL supervision. The taxonomy distinguishes four entropy/disagreement quadrants and motivates inclusion of low-entropy/high-disagreement positions.

**Experimental protocol**: Pairs include Qwen3-8B-GRPO→4B, Llama3.3-70B→3.1-8B and Qwen2.5-14B→1.5B on DAPO, with lr1e-6 or3e-7, response8192, chunk512 and4/8H200. Evaluation reports16-sample means±std at T1. DeepPlanning Travel uses an80/20 split, 1.7B students, 14/32B teachers and15 epochs, measuring personalized hard-constraint satisfaction.

**Results**: Version v4 Table5 raises Qwen3 MATH76.7±0.7→SoftOR50%79.1±0.8 and AIME24 21.9±1.2→25.7±1.4. Qwen2.5 AIME25 baseline2.1 exceeds SoftOR50%1.5 and20%1.8. Planning Q3-only20% scores12.6/13.6 with14/32B teachers versus all-token11.7/12.8, whereas SoftOR20% with32B scores12.6 below12.8.

**Conditions and limitations**: Token retention does not proportionally reduce forwards or generation: teacher logits and student entropy still need computation. Local descent bounds depend on smoothness and gradient alignment and do not establish a universal scoring rule; the reported lack of teacher-entropy benefit is setting-specific. Standard deviations over16 evaluations are not automatically16 independent training seeds.

**Datasets**: DAPO; MATH500; AIME24/25; DeepPlanning Travel80/20

**Implementation conditions**: The author-linked shared repository contains a losses.py helper for entropy^α×JSD^γ sampling without replacement. The corresponding opd_worker uses full-token divergence/sample weighting without calling that helper; SoftOR/Topρ/2% entropy-clipping entry points are not established. Chunked RKL and tool masks do not prove release of the complete TIP table recipe.

Read version: arXiv 2604.14084v4. Sections3–7; Equations7–9; Tables5–7; Appendix B.4 Table9.

[Data protocol](data-protocols.md#tip)

## CaOPD

**The Illusion of Certainty: Decoupling Capability and Calibration in On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.16830v1) · [PDF](https://arxiv.org/pdf/2604.16830v1) · [Code](https://github.com/SalesforceAIResearch/CaOPD)

**Contribution**: CaOPD separates capability transfer from confidence supervision by replacing response confidence and privileged-teacher confidence context with current-student success frequency over K verifiable samples.

**Mechanism**: Confidence targets are anchored to the student's deployment information rather than the privileged teacher's certainty. Replaced confidence spans are retokenized, so the resulting completion is not entirely sampled from the unchanged policy.

**Experimental protocol**: Qwen3-8B/Olmo3-7B use SciKnowEval ChemistryL3 at approximately75/5/20 and the original ToolAlpaca split. Table6 specifies nonthinking, batch32, K8, response8192, teacher top100/RKL/EMA0.05 and4H200, with8/16 evaluation samples at T.6/p.95. Accuracy, 10-equal-width-bin ECE, Brier, OCG and strict SPR are distinct; SPR ties score zero.

**Results**: Version v1 Table2 gives Qwen Tool SDFT accuracy67.6→70.6, ECE.321→.228 and SPR.085→.555; Science accuracy49.1→50.0 and ECE.486→.266. Olmo Science slightly declines45.2→44.8 while ECE improves.429→.176. Near-zero OCG does not imply near-zero ECE or Brier.

**Conditions and limitations**: SDPO can reuse existing multi-rollouts, whereas the SDFT path requires K extra generations; amortized training cost is not zero cost or static offline training. Single-answer inference does not mean one token forward. Confidence spans are actively replaced, and teacher self-consistency in unverifiable domains is only a proxy target.

**Datasets**: SciKnowEval Chemistry L3; ToolAlpaca; Qwen-scale calibration evaluations

**Implementation conditions**: Selected-source inspection covers completion/demo/note replacement, retokenization, no_grad teacher and calibration metrics. The main entry leaves alpha unchanged, so DistilConfig alpha0 means FKL and EMA0.01, unlike the paper's RKL/0.05. Calibration clears old/sampling logps while the main path enables IS and later subtracts them, exposing a default-path conflict rather than an established out-of-box reproduction.

Read version: arXiv 2604.16830v1. Sections4–5/8; Equations6/7; Tables2/3; Appendices B.4/C.1/C.4/D.2.

[Data protocol](data-protocols.md#caopd)

## HPD (offline-prefix control)

**Hybrid Policy Distillation for LLMs** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.20244v2) · [PDF](https://arxiv.org/pdf/2604.20244v2) · [Code](https://github.com/zwhong714/Hybrid-Policy-Distillation)

**Contribution**: HPD samples an expert token and one student action under a fixed expert prefix and uses sign-gated teacher–student probability gaps to suppress overestimation and reinforce expert actions.

**Mechanism**: The main method performs local hybrid-action distillation on offline prefixes. A subsequent standard OPD stage separately evaluates whether HPD provides useful initialization.

**Experimental protocol**: Qwen2.5 7B→1.5/3B and Llama3 8B→1/3B use OpenR1-Math8192 and teachers trained by SFT+GRPO. Main HPD uses approximately2K steps/batch256 and validation-selected checkpoints; subsequent OPD uses64 prompts×4/lr3e-6. AIME/AMC use avg32 and other tasks avg8 at T.7/p.95/max10240, with coding/personality extensions separate; released standalone evaluation generates1 answer per input row, defaults to T1/p.7/20480 and requires external repeated sampling for avg32/8.

**Results**: Version v2 Table5 gives Qwen1.5B six-task averages SFT22.80, SFT+OPD29.56, HPD30.24 and HPD+OPD33.41, but GPQA declines28.09→27.21 in the final transition. Table6 coding training takes SFT3h20 versus HPD7h30; HPD is faster than AKL27h/ABKD14h, not faster than SFT.

**Conditions and limitations**: Student actions on offline expert prefixes are not complete student rollouts; Table5's subsequent OPD gains cannot make all HPD training online. Detached sparse single-token weights are not an unbiased full-KL estimator for arbitrary distributions; 278GiB is a particular long-sequence buffer estimate rather than universal peak memory. Repeated input rows/runs are needed for avg32/avg8, permissive format matching is not reasoning verification, and shared-vocabulary truncation does not establish arbitrary cross-tokenizer support.

**Datasets**: OpenR1-Math8192; AIME24/25; AMC; MATH500; OlympiadBench; GPQA; HumanEval; MBPP

**Implementation conditions**: Main HPD uses multinomial sampling on fixed prefixes with detached adv1/adv2. eval.py requests1 answer per row and reads choices0; boxed, Answer and math_verify checks are combined with OR, and Olympiad additionally uses OBJudge with numeric checks after removing think content. Printed acc/mean@32 is a row-score mean without an internal n32 loop; defaults T1/p.7/20480 differ from T.7/p.95/10240.

Read version: arXiv 2604.20244v2. Sections4–7; Equations11–15; Tables5/6; Appendices F.3/I.

[Data protocol](data-protocols.md#hpd-offline-prefix-control)

## SCOPE

**SCOPE: Signal-Calibrated On-Policy Distillation Enhancement with Dual-Path Adaptive Weighting** · EMNLP 2026 · published

[Paper](https://arxiv.org/abs/2604.10688v2) · [PDF](https://arxiv.org/pdf/2604.10688v2) · [Formal](https://aclanthology.org/2026.emnlp-main.1131/) · [Code](https://github.com/machine981/SCOPE) · [Data](https://huggingface.co/datasets/Machine981/SCOPE) · [Model](https://huggingface.co/Machine981/SCOPE-Qwen3-1.7B)

**Contribution**: SCOPE routes on-policy student responses by correctness: high-student-perplexity successful trajectories receive weighted MLE, while low-teacher-perplexity failures receive weighted RKL.

**Mechanism**: Weights normalize separately within correct and incorrect branches. This preserves boundary successful paths while filtering untrusted teacher correction on failures, with branch-specific token denominators.

**Experimental protocol**: SkyWorkOR1-7B→R1Distill1.5B and Qwen3-8B-Instruct→1.7B-Base train on DeepMath using20A100=16 student+4 teacher, batch256, lr5e-5, response12288, G8 versus OPD baselineG1 and τ1. Six math benchmarks use avg32/pass32 at eval32768/T.6/p.95/k20; Qwen repetition penalty is1.08 versus Distill1.0, with coding extensions separate. Released avg@32 averages candidates, whereas pass@32 averages bootstrap maxima sampled with replacement, rather than standard any-correct scoring.

**Results**: Version v2 Table1 raises Distill1.5B macro OPD avg52.3→55.2 (+2.9pp, 5.54% relative) and pass73.1→75.0; Qwen1.7B avg30.6→32.5, but Olympiad25.3→24.6. Table8 step times are OPD227.5s, GRPO459.0s and SCOPE641.9s with different rollout counts, offering no evidence of overall time savings.

**Conditions and limitations**: Low teacher PPL on erroneous prefixes is a credibility proxy, not guaranteed correctness. Separate normalization and correct/incorrect token denominators prevent reduction to a single token mean; the abstract's11.42% uses a different comparison from Table1's5.54%. Future asynchronous acceleration is unmeasured; the release multiplies branch weights by branch size and reverses the correct-branch preference relative to Equations4/5, while its pass@32 is neither standard any-correct nor a without-replacement estimator. Static recipe/model-dependency discrepancies do not by themselves invalidate every reported experimental result.

**Datasets**: DeepMath; MATH500; AIME24/25; AMC23; Minerva; OlympiadBench; HumanEval; Codeforces; LiveCodeBench

**Implementation conditions**: The paper favors high PPL in the correct branch, whereas the inspected release launch favors high mean-logp; branch weights sum to branch sample count rather than1. The paper objective and that release's default training recipe therefore require separate interpretation.

Read version: arXiv 2604.10688v2. Sections3–4; Equations1–6; Tables1/3/4/8; Appendices B.1/C.3.

[Data protocol](data-protocols.md#scope)

## Temporal SD / NPD

**Learning from the Near Future: Temporal Self-Distillation for RLVR** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2604.20733v2) · [PDF](https://arxiv.org/pdf/2604.20733v2)

**Contribution**: Temporal self-distillation uses future checkpoints from the same training run to guide a rolled-back learner: NPO inserts verified future trajectories into GRPO groups, whereas NPD distills future-teacher token distributions on current-student responses.

**Mechanism**: The future policy is trained first, frozen, and transferred to an earlier learner. NPO performs trajectory-level off-policy transfer; NPD separately applies distributional distillation on current student samples.

**Experimental protocol**: Qwen3-VL-8B-Instruct uses the difficulty-filtered MMFineReason123K set. NPO uses batch256×8/T1/lr1e-6 and replaces1 slot when success≤.6; AutoNPO chooses rollback distance from the error pool, stagnation and capability/mismatch costs. NPD freezes step40/520 teachers, uses teacher top256+tail JSD, 1 rollout/lr3e-7, selects95/165 OPD steps respectively, then continues with matched GRPO for≤500 steps; eight visual benchmarks are equally weighted and700-question validation curves are separate.

**Results**: Version v2 Table5 gives NPD+subsequent RL63.23 for the near teacher versus61.92 for the far teacher; starting validation scores39.14 versus45.14 are not the eight-benchmark averages. Main NPO62.84/AutoNPO63.15 versus GRPO60.25 belongs to the off-policy trajectory branch, not NPD alone. The32B pure-OPD score59.33 has no subsequent RL and a different protocol.

**Conditions and limitations**: Future guidance requires prior training, caching/verification and rollback/replay; the learner's final step index is not total cost. NPD variants differ in distillation duration and teacher acquisition, so only subsequent RL settings are matched. A step40 teacher outperforming step520 is setting-specific learnability evidence, not a universal preference for nearer teachers.

**Datasets**: MMFineReason123K; MMMU-Pro; MathVista; MathVision; ZeroBench; WeMath; MMBench; MM-Star; MathVerse; Text/video extensions

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2604.20733v2. Sections3–4; Equations1–8; Tables5/6; Appendices A.4/A.5/C.

[Data protocol](data-protocols.md#temporal-sd--npd)

## GUI-SD

**Learn where to Click from Yourself: On-Policy Self-Distillation for GUI Grounding** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.00642v3) · [PDF](https://arxiv.org/pdf/2605.00642v3) · [Formal](https://neurips.cc/virtual/2026/poster/155839) · [Code](https://github.com/zhangyan-ucas/GUI-SD-code) · [Project](https://zhangyan-ucas.github.io/GUI-SD/) · [Data](https://huggingface.co/datasets/yankie123/GUI-SD-data)

Formal title: Learn Where to Click from Yourself: On-Policy Self-Distillation for GUI Grounding

**Contribution**: GUI-SD trains on original-image student trajectories using an EMA self-teacher conditioned on red boxes, instructions and Gaussian soft masks, with coordinate-position and teacher-entropy-weighted RKL.

**Mechanism**: Visual privilege replaces direct textual coordinates, while token weighting emphasizes useful coordinate digits. The teacher is an EMA model and the student does not receive privileged visual cues.

**Experimental protocol**: Qwen3-VL-8B-Instruct trains on approximately7K ScaleCUA samples; UI-Venus1.5-8B filtering and Qwen3-VL-8B rewriting add preprocessing cost. AppendixB specifies1 epoch, 8A80080G, lr2.5e-6 annealed to0, per-device batch1×accumulation16, context20K/response128 and EMA.95. Six GUI benchmarks report macro and individual grounding accuracies; independent development-set checkpoint selection is unspecified.

**Results**: Version v3 Table2 increases the six-task mean63.5→68.4 (+4.9pp), compared with GRPO-Gaussian65.9; ScreenSpot-Pro53.6→60.7 and UI-Vision25.2→33.3. The4.2h/epoch versus GRPO16.8h comparison changes rollout budgets. Table3 gives textual-coordinate teacher accuracy93%/entropy.17 versus visual+Gaussian99.6%/entropy.5, showing certainty is not the sole transfer factor.

**Conditions and limitations**: Training requires target boxes and auxiliary models, so it is not unlabeled. Equation5's α·k position weight conflicts with the prose's exponential description, and the paper's exp(−H/τ) entropy formula differs from the release. A fourfold timing difference between single- and multi-rollout settings is not universal end-to-end fourfold compute savings.

**Datasets**: ScaleCUA approximately7K; ScreenSpot series; ScreenSpot-Pro; UI-Vision; Six GUI-grounding benchmarks

**Implementation conditions**: The inspected implementation uses1−H/logV rather than exp(−H/τ); default uniform-entropy disables position weighting and runs2 epochs rather than1. EMA.95 and teacher no_grad are present.

Read version: arXiv 2605.00642v3. Sections3–5; Equations5–7; Tables2/3; Appendices A/B/C.1–C.3.

[Data protocol](data-protocols.md#gui-sd)

## MAD-OPD

**MAD-OPD: Breaking the Ceiling in On-Policy Distillation via Multi-Agent Debate** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.01347v1) · [PDF](https://arxiv.org/pdf/2605.01347v1) · [Code](https://github.com/chiefovoavicii/MAD-OPD)

**Contribution**: MAD-OPD lets two teachers debate for two rounds, separately rescores student actions under each privileged transcript and merges token supervision by softmax-weighted self-reported confidence.

**Mechanism**: The first teacher round is independent; later rounds read debate history. The same student tokens are force-decoded under both teachers, with task-adaptive divergences and step-level agent interaction.

**Experimental protocol**: Nonthinking pairs include Qwen3 14B+8B→1.7/4B and32B+30B-A3B→4/8/14B, plus Qwen3.5 27B+9B→4B. ToolACE approximately16K is split by step and OpenThoughts3 supplies30K code examples; training uses1 epoch/batch128/lr1e-5/5% warmup, agent4096/code16384 and8H20, with extra H20 debate/logit-sidecar services. BFCLv4/LCBv6 select checkpoints every10/5 steps; tau2/Vita/MBPP are separate evaluations. Code pass1 averages16 decoding seeds, not16 training seeds.

**Results**: Table1 gives Qwen14B+8B→4B overall OPD31.72→MAD34.66, agent23.26→25.69 and code44.41→48.12. For32B+30B→14B, Vita24.84 is below MT-OPD25.44. LCB29.83 exceeds the14B teacher25.57 but LCB also serves development selection, so it is not independent generalization evidence.

**Conditions and limitations**: Self-reported0–100 confidence is divided by100 before softmax; at τ1 its maximum weight ratio is only e and it is not calibrated probability. Agent losses average tokens within each action then sum actions, differing from a global token mean; debate, validation and sidecar costs remain. Wrapper n16 is a candidate count, not16 training seeds, and one external-runner call does not establish correspondence with paper decoding-seed statistics; sparse prompt_logprobs fallback is not the same full-vocabulary objective as sidecar logits.

**Datasets**: ToolACE; OpenThoughts3 code; BFCLv4 development; LiveCodeBenchv6 development; tau2-bench; VitaBench; MBPP

**Implementation conditions**: Two valid final confidence values receive softmax weighting; otherwise both weights are.5. Privileged debate contexts independently force-decode identical student tokens. The LCB wrapper calls external lcb_runner with v6, n16/T.7/p.8/16384/timeout10; the wrapper does not establish a complete audit of the external scorer or logit sidecar.

Read version: arXiv 2605.01347v1. Sections3–4; Tables1–4; Appendix training/evaluation settings; current selective reading additionally includes Section5 experiment setup.

[Data protocol](data-protocols.md#mad-opd)

## Uni-OPD

**Uni-OPD: Unifying On-Policy Distillation with a Dual-Perspective Recipe** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.03677v2) · [PDF](https://arxiv.org/pdf/2605.03677v2) · [Code](https://github.com/WenjinHou/Uni-OPD)

**Contribution**: Uni-OPD upsamples medium-difficulty prompts offline, balances correct/incorrect responses online, and shifts distillation-advantage margins by trajectory reward across math, code and multimodal teachers.

**Mechanism**: Exploration balancing and outcome-aware supervision calibration operate jointly. Offline difficulty estimation uses8 samples per question while retaining easy/hard prompts; online1:1 balancing is batch-level and does not guarantee both outcomes for every prompt.

**Experimental protocol**: Qwen3-4B/1.7B use domain-RL teachers and a stronger30B teacher; Qwen3-VL2/4B cover math, logic and documents. DeepMath57K, Eurus25K and OpenMM74K+ChartQA/InfoVQA support prior teacher training and OPD with batch64×16, lr1e-6, prompt2048/response16384 and16H20.

**Results**: Version v2 Table1 raises single-teacher4B math44.6→48.7 and code59.0→63.2, versus multi-teacher47.0→48.5 and60.2→63.6. Table2 gives multimodal math57.9→61.0, logic50.0→52.5 and documents83.4→83.9, but single-teacher InfoVQA falls81.4→81.2. Added per-iteration wall time below1% excludes offline difficulty sampling and teacher RL.

**Conditions and limitations**: The main text motivates worst-case MinMax+Lift, whereas AppendixC.2 actually uses Mean: text Spreadδ.4 and multimodal Liftδ0. A mean margin does not rank every correct trajectory above every incorrect one. Appendix greedy masking deletes individual trajectories with a minimum retained count, not whole groups; multi-rollouts, presampling, teacher training and online-operator costs need separate accounting.

**Datasets**: DeepMath57K; Eurus-RL-Code25K; OpenMM74K; ChartQA; InfoVQA; Math/code/visual evaluations

**Implementation conditions**: Selected-source evidence includes sampled teacher−student log probabilities, failure masking and the margin-helper call. The specific margin_shift.py helper implementation remains unverified, so the complete implementation is not established.

Read version: arXiv 2605.03677v2. Sections3–4; advantage/margin-calibration equations; Tables1/2; Appendices B.4/C.2/D.

[Data protocol](data-protocols.md#uni-opd)

## Near-Policy Distillation

**Near-Policy: Accelerating On-Policy Distillation via Asynchronous Generation and Selective Packing** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.05940v1) · [PDF](https://arxiv.org/pdf/2605.05940v1)

**Contribution**: Near-Policy sparsely refreshes student responses, caches teacher top-K scores and combines teacher–student IFD-gap filtering with long-sequence packing to reduce repeated generation/scoring.

**Mechanism**: Asynchronous generation decouples response collection from updates. Teacher-topK forward KL plus CE trains on cached trajectories filtered by teacher IFD≤1 and0≤ΔIFD≤τ; these are heuristic criteria rather than exact policy correction.

**Experimental protocol**: The controlled MetaQA50K setting distills Qwen2.5-Math7B→1.5B for1 epoch. A larger openPangu7B→1B experiment uses private1.2M SFT data, 10 epochs, 2M-token batches and lr1e-5→1e-6, packing to32K and refreshing only1–2 times across10 epochs. Eleven-task aggregate evaluation is separate from the small math protocol.

**Results**: Small-scale GSM8K82.87/MATH76.60 compare with DistiLLM2 81.27/74.20; training-stage1.48 versus12 NPUh/epoch is approximately8.1× faster. The large11-task mean rises SFT56.28→64.37 (+8.09pp), versus SeqKD59.55. AppendixE totals365.79 eight-NPU-node-hours: rollout300, teacher18, IFD5, filtering.04, packing.75 and training42; rollouts account for approximately82%.

**Conditions and limitations**: Cached responses accumulate policy lag and are near-policy, not current-policy at every update. ΔIFD supplies neither a distribution-distance bound nor full IS correction. The8.1× claim concerns training only; rollout cost cannot be omitted or eight-NPU-node-hours mislabeled NPU-hours. Private large-scale data and unavailable code limit verification.

**Datasets**: MetaQA50K; Private1.2M SFT corpus; GSM8K; MATH; Eleven aggregate benchmarks

**Implementation conditions**: No released-code implementation audit is established.

Read version: arXiv 2605.05940v1. Sections3–4; filtering algorithm/main tables; AppendixE cost breakdown.

[Data protocol](data-protocols.md#near-policy-distillation)

## Hindsight Compacts

**Hindsight Compacts but Does Not Repair: Rethinking On-Policy Self-Distillation in Reasoning Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.06188v2) · [PDF](https://arxiv.org/pdf/2605.06188v2) · [Code](https://github.com/jaeh8nkim/hindsight)

**Contribution**: The study freezes the initial self-teacher and compares distillation on correct, incorrect and all student trajectories using ground-truth-conditioned reflection, with same-prompt lockstep controls for difficulty.

**Mechanism**: Identical privileged-context reverse-KL supervision is restricted by rollout outcome. Lockstep admits a prompt only when the correct branch finds a correct response and the incorrect branch an incorrect response within4 attempts, controlling part of prompt-selection confounding.

**Experimental protocol**: Thinking Qwen3-8B, AceReason7B and R1-Distill7B train on DAPO17K with batch32,100 steps, lr1e-6 and training8192/T.7; evaluation uses8 samples/T.6/cap30K. Accuracy changes and relative length changes are reported separately; reflection generation consumes additional context/teacher cost.

**Results**: Version v2 Table2 gives Qwen correct-only mean−1.03pp with length−29.22%, versus incorrect-only−6.62pp/−20.41%; Ace correct-only gains3.46pp while incorrect-only loses10pp. Same-prompt Qwen controls give+.4pp/−23.3% versus−3.4pp/−17.9%, retaining a reduced gap. Compression does not increase pass@8.

**Conditions and limitations**: Findings concern these7–8B math models, frozen teachers and reflection contexts, not all OPSD. Correctness correlates with difficulty, so lockstep evidence is preferable, but conditioning on both branches yielding suitable responses still is not a random sample of all prompts; lexical markers are correlational. Reflection/retries/state switching cost compute, small untested differences should not be overstated, and one seed42 launch does not establish multiple training seeds or capability gains from shorter answers.

**Datasets**: DAPO17K; Mathematical-reasoning benchmarks; Same-prompt lockstep controls

**Implementation conditions**: Lockstep branches start from the same initial snapshot, sample candidate batch32 with4 rollouts each, and select the first correct response versus preferentially a terminated incorrect response; updates require16 matched prompts and log candidate counts/joint yield. Optimizer-state switching adds cost. Evaluation defaults to8 samples with per-answer correctness/length/truncation; the default Qwen launch includes three benchmarks and needs explicit BENCHMARKS expansion for six.

Read version: arXiv 2605.06188v2. Sections3–5; Table2 and lockstep experiments; appendix training/evaluation/counterfactual settings.

[Data protocol](data-protocols.md#hindsight-compacts)

## SimCT

**SimCT: Recovering Lost Supervision for Cross-Tokenizer On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.07711v5) · [PDF](https://arxiv.org/pdf/2605.07711v5) · [Formal](https://neurips.cc/virtual/2026/poster/153233) · [Code](https://github.com/sunjie279/SimCT)

**Contribution**: SimCT constructs a shared candidate space from common tokens and minimally aligned strings, rescores continuations from the same prefix and gates cross-tokenizer supervision using teacher-score geometric means.

**Mechanism**: Multi-token candidates use mean autoregressive log probabilities in Equation7. Normalized candidate distributions support distillation, with geometric gate G=1/Zteacher and threshold2.

**Experimental protocol**: Qwen2.5-7B→Gemma2-2B/Phi4-mini and Phi4→Gemma use10K math/code seeds with8 teacher candidates per prompt and1 retained answer, followed by2 SFT epochs. Version v5 OPD uses2 epochs, batch64, lr1e-6, 8H20 and T.6/p.95/max4096. Five independent training seeds each receive one evaluation; base models instead use5 decoding seeds.

**Results**: Version v5 Table1 raises Qwen→Phi means SFT51.30→55.06, Qwen→Gemma30.94→32.80 and Phi→Gemma31.11→32.58; 6.0% averages relative gains across pairs. Training time rises SimpleOPD2.53h→SimCT2.69h, approximately6.3% extra; SimCT is faster than other alignment alternatives, not SimpleOPD.

**Conditions and limitations**: KL contraction under probability-summing coarsening does not automatically prove preservation of original-vocabulary KL for newly rescored string candidates. Multi-token candidates require conditional continuation probabilities and white-box teachers. Release hyperparameters and scoring differ from v5, so the main table is not established as reproduced.

**Datasets**: 10K teacher-generated math/code examples; GSM8K; MATH500; LiveCodeBench-v6; MBPP; Three cross-tokenizer model pairs

**Implementation conditions**: _build_virtual_vocab_logits averages selected raw logits rather than the paper's conditional log-softmax values, with shared items drawn from the first position. The launcher uses1 epoch/lr5e-7 instead of v5's2 epochs/1e-6; the gate helper reads a fallback threshold0 and the script does not explicitly set2, but the dataclass default is unresolved, so the gate cannot be declared definitely disabled.

Read version: arXiv 2605.07711v5. Sections3–4; Equation7/geometric gate; Table1/cost table; theoretical/experimental appendices.

[Data protocol](data-protocols.md#simct)

## GeOPD

**Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.34700v2) · [PDF](https://arxiv.org/pdf/2611.34700v2) · [Project](https://github.com/YeeCharm/GeOPD)

**Contribution**: GeOPD combines geometric-box privileged teachers, target-masked counterfactual students and teacher visual gain to reweight student-top100-plus-tail JSD in remote-sensing reasoning.

**Mechanism**: The original-image student generates responses; target evidence is masked with scene-mean RGB while reference regions remain visible. Detached directional and visual-gain weights modulate distillation, requiring5 scoring forwards.

**Experimental protocol**: Initial Qwen3.5-4/9B teachers stay frozen; GeoContext5394 draws from VRSBench/LRS-GRO/RS5M with target/reference boxes and facts. Training uses56 steps, 96 prompts×4, 1 epoch, lr2e-6 and4RTX PRO6000 Blackwell; five benchmarks are equally weighted, with greedy128-token evaluation and image edge1024. The paper averages tokens within each response first.

**Results**: Version v2 five-task means increase4B 57.99→63.80 (+5.81pp) and9B 62.01→64.98 (+2.97pp), but9B LHRS declines79.28→78.41. TableB2 reports4B 579.53s/step and36.06GPUh, versus OPSD610.09s/37.96GPUh and GRPO430.07s/26.76GPUh; matched question counts do not imply matched compute.

**Conditions and limitations**: Directional cosine changes magnitude and one-sided visual gain is clipped; neither guarantees correct answers. Released configuration development256/evaluation every7 steps/selected_step42 must remain distinct from56-step training. Core training code is not established as released.

**Datasets**: GeoContext5394; VRSBench; LRS-GRO; RS5M; LHRS and five remote-sensing evaluations

**Implementation conditions**: No complete core-training implementation release is established.

Read version: arXiv 2611.34700v2. Sections3–4 and current-read Section5 setup/results; main tables/ablations; AppendixB.2 efficiency and deduplication.

[Data protocol](data-protocols.md#geopd)

## PreserveReward

**PreserveReward: Reliable Consistency Reward Modeling for Image Editing via Dual-Teacher On-Policy Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.34446v1) · [PDF](https://arxiv.org/pdf/2611.34446v1)

**Contribution**: PreserveReward distills local/global visual teachers for image-edit preservation scores, calibrates teacher candidates by error-constrained KL projection and selects at most one teacher by alignment with supervised-score gradients.

**Mechanism**: The reward model samples its own reasoning trajectory before scoring. A projection q*∝q·exp(−λd) satisfies an expected candidate-squared-error budget.01 through one-dimensional search; routing turns distillation off if both teacher-gradient dot products are negative while preserving score supervision.

**Experimental protocol**: Qwen3.5-9B/Qwen3.8-27B reward models read an edit instruction and source/edited images with0–25 reference scores. Training uses12,231 examples=EditScore10K+EditHF2231, 1 epoch/batch96×1/lr2e-6/warm10/EMA.95/distillation.25; Qwen3.8-27B localization and Qwen3.5-397B grounding-quality filtering add cost. Student-topK+tail JSD uses full score-suffix probabilities; hardware/full wall time are unspecified. Downstream QwenImage2.1 GRPO uses LoRA64/lr3e-4/group16.

**Results**: Table1 human pairwise preservation accuracies are9B 80.60/78.93/76.61 versus base39.8/39.22/56.7, and27B 84.70/84.60/80.73. MSE-only67.3 versus complete80.6 prevents attributing the entire base-to-full gain to OPD. Downstream GPT6.1Sol-judged KRIS rises3.67→4.07 on a1–5 scale, not human pairwise accuracy.

**Conditions and limitations**: The projection constrains expected squared candidate error, not squared error of the expected score. Positive gradient alignment is a local first-order condition, not guaranteed finite-step improvement. Labels, crops, filtering, dual-teacher scoring and downstream RL all incur cost.

**Datasets**: EditScore10K; EditHF2231; Human pairwise preservation preferences; KRIS; Downstream image-edit evaluations

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.34446v1. Sections3–4; projection/routing equations; Table1 and ablation/downstream-edit experiments.

[Data protocol](data-protocols.md#preservereward)

## Visual Cue OPD

**VC-OPD: Learning to See What Matters via Visual Cue On-Policy Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32292v1) · [PDF](https://arxiv.org/pdf/2611.32292v1)

**Contribution**: VC-OPD supplies verified question-relevant visual cues without final answers only to a frozen teacher and distills top100 JSD on original-image student trajectories.

**Mechanism**: A larger black-box model proposes cues, while a white-box token teacher provides logits after GRPO warmup. Cue filtering requires the initial student to answer1–7 of8 samples correctly, the larger model to answer correctly and the cue-conditioned teacher to answer at least7/8 correctly.

**Experimental protocol**: Qwen3-VL2/4/8B use ViRL39K; teachers receive prior GRPO warmup and freeze, while students start from original bases. The retained cue-library size is unspecified. Training uses1 epoch/batch96×8/lr2e-6/prompt8192/response4096 and JSD α.5; greedy evaluation uses VLMEvalKit and deterministic Qwen3.5-27B judging.

**Results**: Table1 raises4B six-STEM averages51.46→61.64 (+10.18pp) and three-general-task averages45.65→56.13 (+10.48pp). MathVision decreases2B 29.28→26.32 and8B 46.38→45.07. The2B teacher-warmup ablation raises STEM41.66→48.14, so cues alone do not explain the full gain; teacher training-question cue scores are not independent test performance.

**Conditions and limitations**: The cue generator is black-box but the distillation teacher still requires readable logits. Gating needs labels and repeated sampling, with incomplete accounting for cue generation, filtering and teacher GRPO. Teacher parameters change during warmup, confounding a cue-only interpretation; VC means Visual Cue, not Visual Counterfactual or an untested proposal.

**Datasets**: ViRL39K; MathVista; MathVerse; MathVision; Six STEM and three general visual benchmarks

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.32292v1. Sections3–4; Tables1–4; Appendices A.1/B/D.

[Data protocol](data-protocols.md#visual-cue-opd)

## Rethinking Reasoning Effort

**Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning?** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32131v1) · [PDF](https://arxiv.org/pdf/2611.32131v1)

**Contribution**: The study separates reasoning compression, effort-tier controllability and agent-format generalization, using multi-teacher OPD to build a capability reference before learning controlled effort with high-tier KL anchoring and length rewards.

**Mechanism**: Multi-teacher on-policy distillation consolidates effort-specific teachers on sampled student trajectories. RecipeI anchors high effort to the initialization policy while low/medium tiers receive length-based RL; RecipeII combines natural-language tiers with GSPO, so reference KL alone is not the evidence of OPD.

**Experimental protocol**: GLM4.5-Air/Qwen3-8B use30K base prompts expanded into90K tier entries and15/20 dense-OPD steps, with a common32K test cap. RecipeI uses β.5 token-KL for high and length RL for low/medium; RecipeII trains DeepSeekV4Flash20 steps/GLM25 steps, batch256/lr1e-6/β.5 on single-turn data. Twenty-four shared benchmarks comprise4 general/6 reasoning/5 code/9 agent tasks; 20 have length records under the original aggregation rules.

**Results**: GLM tiers span approximately3.8–9K tokens and averages66.4–71.0; high71.0 exceeds reference67.9 and GPQA81.8→87.9. Reasoning-only OPD yields an unseen-agent medium score1.08 below low/high1.24, with ordering restored by agent data. RecipeII preserves tier ordering in19/20 length-recorded benchmark pairs across two models; RecipeI discrete-tag step123 lengths are97.7%/70.7%/49.6% of reference.

**Conditions and limitations**: Sparse compression can transfer shorter responses without separable tiers, and single-turn gains need not generalize to new agent formats. Initialization already uses multi-teacher OPD, so the complete pipeline is not teacher-free. Mean benchmark length ratios differ from a ratio of total lengths; AppendixA.5 reconstructs some curves from figures rather than raw logs, and20/25-step convergence is not an end-to-end GPU budget.

**Datasets**: 30K base/90K effort-tier entries; 24 shared benchmarks; GPQA; HMMT; Agent evaluations

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.32131v1. Sections3–5; main experiments/two recipes; AppendixA.5 and training settings.

[Data protocol](data-protocols.md#rethinking-reasoning-effort)

## HuluOPD

**HuluOPD: Unifying Heterogeneous Medical Specialists into One Lightweight Model with Unlabeled Prompts** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.32021v1) · [PDF](https://arxiv.org/pdf/2611.32021v1)

**Contribution**: HuluOPD unifies five medical visual specialists by aligning autoregressive continuations at common byte boundaries, applying matched-continuation KL and sorted L1 on unmatched probability mass.

**Mechanism**: Cached-teacher off-policy warmup precedes modality-routed on-policy distillation. Matched terms retain unnormalized forward KL; unmatched sorted-L1 terms are weighted by global vocabulary overlap, rather than exact KL over the original vocabularies.

**Experimental protocol**: Teachers are DentVLM for dentistry, Qwen3.5-9B for ultrasound/pathology and InternVL3.5-8B for OCT/fundus, trained for3 epochs on29K–380K labeled examples; students are HuluMed4B/Qwen3.5-0.8B. The914K student prompts are unlabeled; unified warmup uses80K/1 epoch/batch32/frozen vision, then OPD344K/2 epochs/10760 steps/batch64/lr2e-7/3% warmup/full parameters. Training T.7/p.8/k20 and greedy evaluation average within response groups then batches; 47K four-modality main tests plus external dentistry total131922 questions, with Qwen3.8-27B QA judging.

**Results**: Across13 QA tasks, teacher average77.72 compares with Hulu58.25→72.87 (+14.62pp) and smaller-student53.58→68.94 (+15.36pp). Reported94%/89% are student/teacher raw-score ratios, not recovered-gain fractions; five generation scores are excluded from the13-QA mean. On a50K subset, continuation alignment71.13 versus fixed-token70.99 is a limited difference.

**Conditions and limitations**: Continuation alignment compares identical strings at common byte boundaries and is not exact full-vocabulary KL. Report-generation BERTScore-F1, multiple-select QA option-set mean F1 and QA scores are different metrics. Single training runs lack error bars; author-reported public-source image deduplication is not independent clinical validation, and3D/video are outside scope.

**Datasets**: 914K medical distillation prompts; 344K unified OPD prompts; HuluOPD47K; Dentistry/ultrasound/pathology/OCT/fundus; 13 QA and5 generation benchmarks

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.32021v1. Sections3–4; common-byte continuation algorithm; main/ablation tables; data/training appendices.

[Data protocol](data-protocols.md#huluopd)

## cOPD Dual Branch

**Contrastive On-Policy Distillation via Dual-Branch Supervision** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.28359v1) · [PDF](https://arxiv.org/pdf/2611.28359v1)

**Contribution**: cOPD uses strong-teacher, reference-student and weak-teacher probability orderings on reference-student top16 candidates to form disjoint positive/negative branches, amplifying reliable candidates and suppressing erroneous ones.

**Mechanism**: The tanh of teacher log-probability ratios modulates branch strength. Current students generate rollouts, while a reference student refreshes each epoch and stays fixed within that epoch; this is not a general KL objective.

**Experimental protocol**: Configurations span JustRL/DeepSeek1.5B/QwenMath1.5B, Qwen4/.6/1.7B and Llama8/1/3B. Strong/weak teachers each draw8 samples; selection requires at least1 strong success and no weak success, yielding DAPO6016/7488, IF6892/6903 and SQuAD8080/16359 examples. Training uses3 epochs/batch64×4/lr1e-6, math7168/other4096, threshold.05/top16; AIME24/25/26/AMC use pass16, OmniMath pass1, IF shared-valid6900/6906 and SQuAD official dev11873.

**Results**: Math pooled competition-question pass16 is77.46/65.32 for JustRL/Qwen configurations, not equal benchmark weighting; OmniMath pass1 is23.82/16.41. Qwen IF rises20.36→24.26, QA EM60.14→72.09 and correct refusal55.68→71.59. Llama QA teacher67.07 is below student68.97; W2S Llama EM3.4 includes major format failures and becomes34.69 when format is ignored, so it is not purely a capability gap.

**Conditions and limitations**: Idealized good/bad/neutral mixtures and teacher-order assumptions do not guarantee realistic teacher relationships. Three-model scoring and16-sample prescreening costs remain incomplete, and reduced loss support does not imply proportional total-compute savings. UMAP and lexical similarity alone do not establish causal preservation of exploration.

**Datasets**: Filtered DAPO; IF training/shared-valid evaluation; SQuAD dev11873; AIME24/25/26; AMC; OmniMath

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.28359v1. Sections3–4; dual-branch equations/theory; main tables and appendix evaluation/format analysis.

[Data protocol](data-protocols.md#copd-dual-branch)

## PBSD

**Preference-Based Self-Distillation: Beyond KL Matching via Reward Regularization** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.05040v2) · [PDF](https://arxiv.org/pdf/2605.05040v2) · [Code](https://github.com/LucasXinYu/PBSD)

**Contribution**: PBSD replaces tokenwise KL matching with a sequence-log-ratio logistic margin between newly sampled student negatives and privileged-context teacher positives.

**Mechanism**: A context-conditioned self-teacher acts as a preference reference. The empirical pairwise objective holds sampled pairs fixed for gradient computation and uses generated teacher responses as preference labels.

**Experimental protocol**: Qwen3-1.7/4/8B-Instruct uses up to30K OpenThoughts math examples and ToolAlpaca4046 training/94 test prompts, with a frozen initial teacher and no demonstrations for the student. Training uses8H100, LoRA64/alpha128, AdamW lr5e-6, batch32,500 steps and evaluation every50 steps; the main table uses the final500-step checkpoint. Student and teacher each generate1 response at training1024/T1.1; math uses Avg@12 at T1/38912/p.95, tools use top1, and parentheses show3-random-seed std.

**Results**: Version v2 Table2 raises8B math61.5→65.2 versus OPSD64.2, and tools61.3→72.0±1.3; 4B math60.9→64.0/tools45.7→60.6 and1.7B math37.3→44.3. However8B HMMT46.1 is below GRPO 46.3; 4B HMMT45.6 below OPSD46.0, and OOD4B GPQA47.73→47.22/LCB53.88→53.12 show declines.

**Conditions and limitations**: The theoretical optimum q∝teacher·exp(reward/β) concerns the population objective with known true rewards, not proof that every generated teacher-positive pair follows latent reward. Pair-fixed gradients are not full gradients through the sampling distribution; local MLE results require identifiability and positive-definite information. Teacher-positive generation adds cost beyond the single student rollout.

**Datasets**: OpenThoughts math30K; ToolAlpaca4046/94; AIME24/25; HMMT25; OOD GPQA/code/IFEval

**Implementation conditions**: Prior inspection identifies the sequence logistic margin, teacher LoRA disabling and no_grad. Release default correctness_gate=True learns only teacher-correct/student-wrong pairs and also supports offline best-of-N positives, unlike the unqualified paper algorithm. Default beta, table recipes and the full tool-evaluation chain remain unresolved; complete reproduction is not established.

Read version: arXiv 2605.05040v2. Sections3–5; Equations3–12; Table2; Appendices F.3/F.4/F.10/F.11.

[Data protocol](data-protocols.md#pbsd)

## UniSD

**UniSD: Towards a Unified Self-Distillation Framework for Large Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.06597v3) · [PDF](https://arxiv.org/pdf/2605.06597v3) · [Code](https://github.com/Ahren09/UniSD) · [Project](https://unifiedsd.github.io/)

**Contribution**: UniSD combines reliability-weighted forward KL with EMA teachers, positive/negative-context token contrasts and hidden-state MSE, using multiple self-contexts as reliability probes rather than independent target teachers.

**Mechanism**: Student-sampled trajectories receive supervision from gold-conditioned self-teacher views. UniSD* combines K3 retrieved contexts, γ.001, contrast margin.1/coefficient.01 and representation coefficient.01, reducing weighted tokens within each response before averaging the batch.

**Experimental protocol**: Qwen2.5-7B-Instruct is primary, with six models/three families. Splits are ScienceQA12726/4241, CoS-E9741/1221, MBPP120/257 and ToolAlpaca4046/68; GPQA448/HumanEval164 are evaluation only. Final checkpoints after1 epoch use6A10080G, LoRA64/128/drop.05, AdamW lr2e-5/10% warmup, accumulation4, prompt3072/response1024, rolloutT.7 and greedy evaluation.

**Results**: Version v3 six-task means rise Raw67.9→73.3 (+5.4pp), versus GKD70.5/EMA72.5. GPQA36.4% (163/448) and HumanEval83.5% (137/164) have Wilson intervals32.1–40.9/77.1–88.4 for fixed-checkpoint test-item uncertainty, not training-seed error. 15 of18 cross-family pairs improve, and estimated UniSD* energy.26 versus EMA.10 kWh/million training tokens is higher.

**Conditions and limitations**: The primary teacher sees current-example gold answers/rationales/code/tool calls, so the method is not unlabeled self-supervision. Auxiliary retrieval excludes the current question; 4 generated negative candidates yield1 selection without execution filtering, so incorrectness is assumed from prompting. γ.001 with cap10 leaves weights at least approximately.9901 rather than hard filtering; energy uses TDP300W/utilization.7/PUE1.2 estimates rather than a meter, with multicontext/precaching costs separate.

**Datasets**: ScienceQA; CoS-E; MBPP; ToolAlpaca; GPQA448; HumanEval164

**Implementation conditions**: Selected-source evidence covers q95 normalization/capping, forward KL, response-first reduction and auxiliary branches. The recommended orchestrator uses γ.001/aux.01/EMA.98 while direct CLI defaults use γ1/aux.1; star mode does not automatically set clipping, so all five mechanisms cannot be assumed enabled.

Read version: arXiv 2605.06597v3. Sections2–3; Tables1–3; Appendices A.1/B.3/B.5/C.1/C.2.

[Data protocol](data-protocols.md#unisd)

## Prune-OPD

**Prune-OPD: Efficient and Reliable On-Policy Distillation for Long-Horizon Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.07804v3) · [PDF](https://arxiv.org/pdf/2605.07804v3) · [Code](https://github.com/yangzhch6/Prune-OPD)

**Contribution**: Prune-OPD marks prefix mismatch by teacher–student top16 overlap, decays token rewards with cumulative bad events and adjusts the next student-rollout limit using reliable-length hit rates.

**Mechanism**: With defaults γ.7/wdrop.01/wbase.5, R=clip(1−.01×cumulative bad events, 0, 1) and actual loss weight L=R+.5. Dynamic generation spans1024–12288 tokens, changes by100 and uses hit.1/patience3; savings arise from subsequent shortened generation rather than masking alone.

**Experimental protocol**: Five DeepSeek/Qwen/Skywork pairs use DAPO17K,203 steps, batch64×4, lr1e-6, trainingT1, student-top16 probability weights and token-mean reduction. Main text/launcher start at2048, while appendix low-compatibility configurations start1024 and high-compatibility6144. Five math benchmarks use appendix Avg@16 with validation31744; main-text pass1 is a sampled-accuracy estimate, not pass16.

**Results**: Version v3 Table1 gives Distill1.5B←JustRL training6.9→4.1h (40.6%), AIME24 43.5→45.2 and HMMT24 23.5→22.7; Distill7B teaching gives12.5→4.0h (68.0%) and AIME24 33.5→33.3. Qwen4B time falls28.5→13.5h (52.6%); a highly compatible7B pair retains long windows with nearly zero savings. Threshold.9 saves65.2% but reduces some accuracies.

**Conditions and limitations**: Bad events are irreversible and may discard useful later-compatible suffixes; even R0 leaves L.5, so those positions are not entirely untrained. Main-text JustRL35.7% conflicts with Tables1/3's40.6%, and hardware/end-to-end teacher-acquisition budgets are unspecified. The dynamic vLLM path is established but historical timing/five-task outputs are not independently verified; 2048/1024 start lengths, Avg@16 versus best_of16, and rule/model grading fallbacks remain distinct.

**Datasets**: DAPO-Math17K; AMC23; AIME24/25; HMMT24/25

**Implementation conditions**: The launcher sets rollout.name=vllm; the actor applies topK-gap weights before apply_prune_opd_to_scores, and the trainer writes next length to meta_info.max_response_length. vLLM clips this to the static maximum for train max_tokens/padding, whereas validation uses val_kwargs. The grader defaults to rules with explicit CompassVerifier opt-in, and mean_score/best_score are separate.

Read version: arXiv 2605.07804v3. Sections3–4; Equations5–13; Tables1–4; Appendices A.7/A.9/A.13.

[Data protocol](data-protocols.md#prune-opd)

## ErrOPD

**ErrOPD: When Does On-Policy Distillation Transfer Teacher Errors?** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.08737v2) · [PDF](https://arxiv.org/pdf/2605.08737v2) · [Code](https://github.com/LiXin97/ErrOPD) · [Project](https://lixin.ai/ErrOPD/)

**Contribution**: ErrOPD uses controlled teacher early-stop, repeated-ID and SQL errors to isolate divergence direction, gradient magnitude and initial student error rates in teacher-error transmission.

**Mechanism**: After task SFT, student-rollout RKL is compared with teacher-token-sampled FKL on the same student prefixes and with full-vocabulary RKL. Controlled interventions separate initial rarity from objective and update scale.

**Experimental protocol**: Qwen/Llama/Qwen3.5/Olmo pairs use query-split ESCI1800/200 and Fashion1795/212, 42 steps,128 prompts×1, lr1e-6, B200 and T1/p1/512 tokens over3–5 training seeds. Training/rollout correction caps at5 and microbatches use token means; evaluation draws4 responses per question with10,000 joint question/seed bootstrap resamples. Extensions use210 steps, 10× learning rate or30-step math training under separate protocols.

**Results**: Version v2 Table1 gives Qwen ESCI teacher error19.4% versus student initial0; after42 steps sampled RKL adds<.05pp, FKL+13.4pp and SeqKD+19.8pp. Llama Fashion teacher21.8% yields RKL0 versus FKL+19.6pp. At210 steps Qwen sampled RKL escapes in3/8 seeds and full-vocabulary RKL in5/5, indicating delay rather than prevention; with initial SQL error2.6%, RKL reaches8.8%, and λ1.4 amplifies already-transmitted errors.

**Conditions and limitations**: Controlled format errors do not cover natural semantic/safety errors; rarity bottlenecks vary by family, task and budget, and local rate laws are imperfect speed predictors. Ten Fashion evaluation inputs repeat IDs, imposing a95.3% strict-validity ceiling. Truncated math trajectories remain in the loss and extrapolation may cross the output cap; approximately2300B 200 GPUh includes unreported runs, versus approximately2100 for reported experiments.

**Datasets**: ESCI; Amazon Fashion; Spider; CoNLL2003; DeepMath; AIME24/25; MATH500

**Implementation conditions**: Selected-source inspection identifies separate full-vocabulary RKL and teacher-sampled FKL branches, loss masks and protocol selection in an unapplied/unexecuted patch relative to G-OPD d6cb4f7. The authors state that some job-infrastructure helpers are unavailable.

Read version: arXiv 2605.08737v2. Sections2–6; Tables1–4; Appendices A/B/F/H/I/M.

[Data protocol](data-protocols.md#erropd)

## OPHSD

**Training with Harnesses: On-Policy Harness Self-Distillation for Complex Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.08741v1) · [PDF](https://arxiv.org/pdf/2605.08741v1) · [Formal](https://neurips.cc/virtual/2026/poster/149380) · [Code](https://github.com/zzy1127/OPHSD-On-Policy-Harness-Self-Distillation)

Formal title: Training with Harness: On-Policy Harness Self-Distillation for Complex Reasoning

**Contribution**: OPHSD runs current-student draft–verify or plan–solve harnesses to construct dynamic privileged context, then uses a frozen initial self-teacher to supervise independently sampled student responses and removes the harness at deployment.

**Mechanism**: Harness-generated context supplies token-level distillation targets on the student's own trajectory. Mathematical formulas and implementation disagree on KL direction and therefore require separate descriptions.

**Experimental protocol**: Version v1 uses Qwen3-8B throughout: CAIL/USPTO each supply10K training examples, with LawBench215-class F1/USPTO10-class accuracy; DeepMath10K supplies math, evaluated on four competition benchmarks including10% OlympiadBench with pass8 and4 runs. Training uses8H100/lr1e-6/batch64/generation8192; text runs300 steps/evaluates every15, math150/every10, reporting the highest evaluation point. Text harness memory receives earlier labeled examples, while the math planner reads reference solutions at plan4096/T.3 and solve8192/T.6.

**Results**: Table2 raises LawBench55.29→69.51 F1 and USPTO30.07→90.81% versus GRPO90.01; reattaching the harness lowers scores to68.41/83.62. Table5 math averages rise OPSD66.68→69.50 and HMMT42.50→53.33, but AIME24 falls80→79.17 and AIME25 63.33→61.67. GPT4o judges cite-rate on40 traces per configuration, which is not verified citation correctness.

**Conditions and limitations**: The prose says reverse KL, but Equation3/appendix write KL(teacher||student), a forward direction; release reverse_kl implements KL(student||teacher). Selecting the highest test-evaluation checkpoint without independent selection data may be optimistic, and labeled earlier test-stream examples populate text harness memory. Harness calls, retrieval and math reference solutions add training cost despite harness-free deployment.

**Datasets**: CAIL2018→LawBench; USPTO50K; DeepMath10K; AIME24/25; OlympiadBench subset; HMMT25

**Implementation conditions**: Chunked reverse_kl is student||teacher, with teacher no_grad, context alignment and default chunk512. Formula direction and implementation differ; supervised-token aggregation does not unconditionally give equal weight to each response.

Read version: arXiv 2605.08741v1. Sections3–4; Equation3; Tables2/5; Appendices A.1–A.4/C.

[Data protocol](data-protocols.md#ophsd)

## COPSD

**Crosslingual On-Policy Self-Distillation for Multilingual Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.09548v1) · [PDF](https://arxiv.org/pdf/2605.09548v1) · [Code](https://github.com/cisnlp/COPSD) · [Data](https://huggingface.co/datasets/yihongLiu/COPSD-AfriMGSM-TrainDataset)

**Contribution**: COPSD supplies English questions/reference solutions only to a same-model teacher and transfers English-accessible reasoning onto low-resource-language student trajectories, with target-language thinking prefixes in training and inference.

**Mechanism**: Each language receives its own trained student; English counterpart problems and solutions are privileged teacher context. A frozen initial teacher guides the student's generated target-language reasoning.

**Experimental protocol**: Qwen3-1.7/4/8B yields51 separately trained models from500 OpenThoughts questions translated into17 languages by Gemini3Flash. LoRA64/128 training uses8A100 or4H200, lr5e-6/batch32/100 steps/1 rollout/2048/T1.1; GRPO instead uses500 steps×8/16K. AfriMGSM has250 questions per language with any-correct pass12 at T1/p.95 and1024–4096 budgets; PolyMath adds125 per language. Checkpoints save every5 steps and the best1024-budget test checkpoint is reused for other lengths.

**Results**: Table1's17-language4096-budget means rise1.7B 9.11→15.53 (+6.42pp), 4B 19.20→20.61 and8B 19.41→23.55, while8B Swahili falls69.2→66.8. The1.7B 1024/2048/4096 results are13.18/14.47/15.53. Correlation between format rate and pass12 is not causal proof of reasoning improvement, nor is pass12 Avg12.

**Conditions and limitations**: No target-language rationale still requires English solutions and a translation model; 51 monolingual models are not one unified17-language model. Test-based1024-budget checkpoint selection limits independence of evaluation, and early peaks followed by decline, language mixing and boxed-format correlations remain relevant. Longer GRPO training/more rollouts do not establish matched end-to-end compute.

**Datasets**: OpenThoughts500×17 translations; AfriMGSM17×250; PolyMath125 per language

**Implementation conditions**: The evaluation distinguishes any(correct) from mean correctness. Although the paper calls the objective RKL, the default launch uses beta0 without use_tinker_loss and clip.05, producing full-vocabulary KL(teacher||student) via generalized_jsd; the teacher disables LoRA on the frozen base. Default scripts do not establish reproduction of the paper's RKL table.

Read version: arXiv 2605.09548v1. Sections4–6; Tables1–3; Appendices A/C/D Tables5–6.

[Data protocol](data-protocols.md#copsd)

## EffOPD

**Learning to Foresee: Unveiling the Unlocking Efficiency of On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.11739v3) · [PDF](https://arxiv.org/pdf/2605.11739v3) · [Formal](https://neurips.cc/virtual/2026/poster/154435) · [Code](https://github.com/caiyuchen-ustc/EffOPD)

**Contribution**: Directional extrapolation estimates parameter-displacement directions at exponential training steps1, 2, 4 and accepts successive2k-scaled displacements on50 training-pool validation questions, reverting on failure.

**Mechanism**: The method skips a phase in which displacement direction has stabilized but magnitude continues to grow. Only attention/MLP parameters are extrapolated; coefficients2→2/3→2/5 act on the updated displacement and yield effective original-direction2k, not2^k.

**Experimental protocol**: Analysis covers1.5–32B same-origin RL teachers/students; acceleration tests use1.5/4/14/32B on DeepMath103K/Eurus code. OPD uses batch1024×1/lr1e-6/3 epochs/prompt2048/response16384 on8 or32H2096G, versus differently configured RL batch512×16/max20480. Seven benchmarks cover Codeforces/TACO/AIME24/25/26/Minerva/GPQA; 50 training questions accept at most5 candidates and are not an independent test set.

**Results**: Version v3 §4 reports math stabilizing at approximately10 steps versus30–40 for standard OPD, described as>3× step acceleration. Figure7c also improves on a validation-inclusive wall-clock axis but gives no general GPU-hour multiplier. Table1's8B spectral/norm ratios36.8% versus RL32.7%, effective ranks2341 versus2754 and top1%-subspace norm ratios94.7% versus88.5% measure parameter geometry, not task accuracy.

**Conditions and limitations**: Low rank and stable directions are empirical findings for the tested capability-aligned teachers, not guarantees for all heterogeneous pairs. Acceptance on50 training questions does not guarantee test improvement; subspace norm and squared-energy ratios differ. Different RL/OPD training lengths, rollouts and teacher-acquisition costs prevent equating3× fewer steps with3× end-to-end speed, and geometry–KL–accuracy correlations alone are not causal evidence.

**Datasets**: DeepMath103K; Eurus-RL-Code; Codeforces; TACO; AIME24/25/26; Minerva; GPQA

**Implementation conditions**: Selected-source evidence verifies exponential triggers, a fixed50-question accept/reject set, successive>= acceptance with restore-on-failure and base updates. Extrapolation is limited to attention/MLP parameters and uses effective2k, not2^k, displacement scaling.

Read version: arXiv 2605.11739v3. Sections2–4; Equations1–4; Table1; Figures6–7; Appendices D.2/F.1/F.4.

[Data protocol](data-protocols.md#effopd)

## Robo-MOPD

**Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.30997v1) · [PDF](https://arxiv.org/pdf/2611.30997v1)

**Contribution**: Multi-teacher OPD consolidates robot planners through closed-loop current-student sampling, environment-routed frozen expert token-log-ratio supervision and episode/domain-balanced aggregation, while low-level controllers remain frozen.

**Mechanism**: A shared SFT planner precedes eight rounds of simulator interaction. Terminal outcomes only filter rollout groups; they are not loss rewards, and all-success groups are excluded while all-failure groups remain.

**Experimental protocol**: Qwen3.5-9B experts/students freeze vision but train the LLM/merger. Qwen3.8-27B supplies55781 adaptation turns for1 shared-SFT epoch/872 steps; subsequent8 rounds collect3072 simulator episodes, 32 groups×6 per domain/round and at most16 sampled turns per episode. Detached advantages clip[−3, 5], PPO[.2,.28]/dualclip3 and lr1e-6/batch128 turns train the planner. Training uses≥11 scene states; LIBERO-PRO800 and RoboCasa250 test episodes use T1/p.95/k20/100-turn limits and fixed round8.

**Results**: Table1's equal-domain student average58.9% compares with experts56.9/onlineRL56.1. LIBERO72.9 exceeds experts71.0/RL65.8; RoboCasa44.8 exceeds experts42.8 but trails RL46.4, and LIBERO10 41.5 versus RL28.5 is+13pp. MOPD makes268 updates versus RL224, not equal updates; among LIBERO failures budget exhaustion falls31.6→20.3 while unsuccessful voluntary finish rises2.6→6.8.

**Conditions and limitations**: Equal-domain means do not pool the800/250 test episodes. Seen/Unseen refers to low-level RLDX1 pretraining tasks rather than entirely unseen planner tasks; planner splits use scene seeds, and the active task pool excludes saturated/unsolvable tasks. One deployed9B planner reduces planner copies, not all simulator/expert-six-round-RL/SFT/teacher-scoring cost; independent real-robot validation is absent.

**Datasets**: LIBERO-PRO800 test episodes; RoboCasa365250 test episodes; 55781 shared-SFT turns; 3072 consolidated training episodes

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.30997v1. Sections3–4; Equations2–5; Table1; AppendixA TablesS1/S2 and Appendices D/E.

[Data protocol](data-protocols.md#robo-mopd)

## Long-Document Agent Post-Training

**Post-Training Agents for Long-Document Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.30090v1) · [PDF](https://arxiv.org/pdf/2611.30090v1)

**Contribution**: Long-document agent post-training first rescores original student tokens with a rubric-feedback-conditioned same-model teacher, then applies two rounds of rubric-reward RL, tracking accuracy, generation tokens and tool turns separately.

**Mechanism**: Round1 uses a no_grad teacher with the current network adapter rather than a frozen initial teacher. Rounds2/3 are separate RL stages and cannot be attributed to OPD alone.

**Experimental protocol**: KimiK2.7 uses1465 expert tasks in ten domains, excluding20 overlong training tasks; R1 uses600 questions with prewritten GPT5.6Sol feedback and R2/R3 another865. LoRA32/32 training uses64H200, lr1e-5/batch64×8/T.7/p.95 and RL output65536; R1 deducts extra teacher-context length from its response budget. GPT5.4Mini converts training PDFs to Markdown, while tests use text plus up to16 page images/262144 context; GDP.pdf100 strict all-criteria success differs from GDPval220 rubric reward.

**Results**: Table3's OPD-only M1 increases GDP.pdf strict success11→13% with tokens9803→10775; afterR2 it reaches24.5% across four runs23/24/24/27, with tokens9733. GDPval OPD reward rises.571→.742, turns35.25→27.06 and questions≥90% increase43→55; R2 reward.703 but72 questions≥90% illustrates metric-dependent ordering. The24.5% result is not wholly an OPD gain.

**Conditions and limitations**: Two of three M3 GDPval runs were discarded because approximately40% reasoned without delivering, so the reported third-run.746/10 zero-score tasks is not a robust three-run mean. GPT reference accuracy comes from another leaderboard while tokens were measured separately, making passes/token an unpaired harness comparison. Criterion reward and strict all-criteria success differ; document conversion, feedback APIs and judging cost remain, and data/training-code release is not clearly established.

**Datasets**: 1465 enterprise-PDF tasks; GDP.pdf100 holdout; GDPval220; Separate100-task trajectory review with94 gradable pairs

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.30090v1. Sections3–6; Tables3–6; AppendixA Table7.

[Data protocol](data-protocols.md#long-document-agent-post-training)

## Recurrent Computation KD

**Bridging Teacher-Student Capability Gaps with Recurrent Computation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.28603v1) · [PDF](https://arxiv.org/pdf/2611.28603v1)

**Contribution**: Recurrent computation feeds cross-token hidden states into the student and combines architecture conversion with offline teacher-forced KD and online student-trajectory RKL to study learning from stronger teachers.

**Mechanism**: Training alternates equal numbers of teacher-forced steps (.5CE+.5FKL) and online steps (.5 reference-solution CE+.5RKL on current512-token rollouts), rather than pure OPD. Student computation graphs change alongside distillation.

**Experimental protocol**: Self-trained students are approximately.4B with0.8–3.9B teachers; converted Qwen2.5-.5B uses1.5/3/7B teachers. FineWeb-Edu CE pretraining precedes OpenMathInstruct2 train5M with4096 validation examples; self-trained post-training uses4746 steps/2.49B tokens and Qwen conversion4384/2.3B. Qwen learning rates are2e-5 and1e-4 for added feedback, on8H100; greedy final-checkpoint evaluation uses GSM8K1319/cap192 and MATH500/cap512.

**Results**: Table3 with a Qwen7B teacher gives vanilla GSM/MATH53.7/37.6 versus recurrent57.5/41.6; no-teacher counterparts49.3/36.2 and53.7/39.6 show architectural gains too. With a3B teacher, vanilla gains+2.9/+2.4pp versus recurrent+2.8/+1.6pp, so OPD gains are not always larger. Self-trained recurrence adds3.2% parameters/1.1× decoding latency versus Loop3 approximately2.9×; converted-Qwen training steps cost approximately2.3×.

**Conditions and limitations**: Fixed backbone parameters do not imply fixed total parameters or FLOPs, and teacher size changes together with pretraining tokens. Self-trained latency measures H100 batch1,1024-token prefill then128 decoding tokens and excludes prefill; it does not establish converted-Qwen latency. Single runs lack error bars, 35–40% of MATH generations hit512 tokens, and no extra decontamination removes public-corpus overlap risk.

**Datasets**: FineWeb-Edu; OpenMathInstruct2 train5M; GSM8K1319; MATH500

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.28603v1. Sections3–4; Tables1–3; Appendices B/C/C.1.

[Data protocol](data-protocols.md#recurrent-computation-kd)

## Muted Distillation

**Muted Distillation: Sealing Reasoning from Teacher Unlocks Token-Efficient Agents** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.28445v1) · [PDF](https://arxiv.org/pdf/2611.28445v1)

**Contribution**: Muted Distillation hides all student thought blocks from teacher context and directly distills only visible-answer/tool-call tails while retaining full student thinking.

**Mechanism**: The teacher cannot extend the student's thought because current and historical thoughts are blanked; the student still generates them. Sampled-token teacher−student log ratios directly supervise tails only, reduced over all supervised tokens in the batch.

**Experimental protocol**: Qwen3.5-397B-A17B teaches4/9/27B students under mini-swe-agent. OfficeQA uses113 easy training/133 Pro test questions, and SpreadsheetBench502 training/400 expert-validated test instructions; 8 evaluation attempts at T1 estimate average pass1. Final steps139/154 use16 prompts/step, 1 rollout, Adam/lr1e-6, 64K context and8192 tokens/turn.

**Results**: Table1's4B OfficeQA OPD35.0→37.7% accompanies tokens36.0K→15.6K; Spreadsheet55.5→60.3% accompanies19.5K→9.1K. Conditional successful-trajectory token savings are52.3% (95% question-bootstrap45.6–58.3)/51.1% (47.5–54.4), not merely earlier failures. However9B OfficeQA endpoint accuracy falls38.9→35.3, and27B falls46.6→42.7 with both token means25.3K; abstract best-checkpoint claims do not establish universal endpoint superiority.

**Conditions and limitations**: Hiding thoughts does not change student generation directly, and white-box teacher scoring remains necessary. No direct thought-token loss does not imply no shared-parameter or tail-prefix backpropagation effects. A630-turn gradient diagnostic from32 related prompts does not reconstruct Adam history, confidence intervals vary test questions rather than training seeds, and an8×-rollout RL variant does not always improve OfficeQA; token savings do not prove proportional wall-clock savings.

**Datasets**: OfficeQA easy113→Pro133; SpreadsheetBench502→400; OfficeQAPro v2; SpreadsheetBench2; JobBench

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2611.28445v1. Sections2–4; Equations1–4; Table1; Appendices A/B/D/E/G.

[Data protocol](data-protocols.md#muted-distillation)

## Learning Dynamics / KL Routing

**When Students Fail to Learn from Teachers: Learning Dynamics of On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.27125v1) · [PDF](https://arxiv.org/pdf/2611.27125v1) · [Code](https://github.com/zhangxinnan123/learning-dynamic-opd)

**Contribution**: The study links single-state softmax dynamics and cross-position gradient coupling, then routes local top-K FKL using student coverage of teacher top-p mass and underestimated teacher probability mass.

**Mechanism**: Local teacher-top16 forward-KL terms retain original probabilities without topK renormalization and correct tokens poorly reached by sampled RKL. Routing uses top-p.9, ratio threshold6, vote.3 and coverage.2.

**Experimental protocol**: Qwen3-1.7/4/8B-Base uses an8B nonthinking teacher; a separate400K SFT panel (50K prompts×8) uses an8B thinking teacher, confounding initialization and teacher mode. DAPO or CodeR1-12K supplies training with batch128×1/lr1e-6, Base200 steps/4096 versus SFT100/16384, correction[.5, 2] and token means. Evaluation draws8 responses, BaseT1/p.8 versus SFTT.6/p.95/k20.

**Results**: Table1 Base four-math Avg8 rises1.7B 15.76→18.12; 4B 25.00→27.50 and8B 28.36→30.08. SFT4B Avg8 rises50.81→52.19 but its original Best8 71.46 exceeds routed69.49; exploration loss is not eliminated. Code4B averages52.55→55.74 with LCB10→20.93; added top16 FKL costs2.5–6.8% per step with reported unchanged peak memory, not zero full-pipeline cost.

**Conditions and limitations**: Avg8 averages8 answers; Best8 bootstraps8 draws with replacement from those8, with conditional expectation1−(1−c/8)^8, not original-set any-correct accuracy. Small-step independent-softmax bounds do not directly cover shared LLM parameters, Adam or full reward-to-go. High overlap can still accompany repetition collapse, so coverage/termination need joint inspection; teacher mode also changes across panels.

**Datasets**: DAPO17K; OpenThoughts3 400K; CodeR1-12K; AIME24/25/26; AMC23; HumanEval+; MBPP+; LCBv6

**Implementation conditions**: R1 low-coverage/R2 teacher-mass voting approximates the nucleus from visible topK candidates. Default eps_low2 means teacher/student ratio>3 versus paper threshold6, without a launcher override, leaving the main-table recipe unresolved.

Read version: arXiv 2611.27125v1. Sections3–6; Equations6–18; Tables1/2; Appendices E/F/G.

[Data protocol](data-protocols.md#learning-dynamics--kl-routing)

## Future-OPSD

**Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2611.26954v1) · [PDF](https://arxiv.org/pdf/2611.26954v1) · [Code](https://github.com/Jingchensun/future-opsd) · [Project](https://jingchensun.github.io/future-opsd/)

**Contribution**: Future-OPSD twice scores the same student response with frozen self-teachers observing real versus unrelated future frames, mixing future contrast with teacher–student log ratios to learn past-only video foresight.

**Mechanism**: At most3 future frames privilege the teacher. Advantages=.75(real−random)+.25(real−student), clipped±5 then centered over all valid batch tokens, feed PPO with no separately added KL.

**Experimental protocol**: Full-parameter Qwen3-VL8B/Qwen3.5-9B students freeze initial teachers and train on FutureL1 50K or EgoPlanIT43294 questions for100 steps/batch256×1/lr1e-6/T1 on8B 200. TwiFF1078 uses Qwen3.6-27B to score CoT/answers separately1–5 before conversion to0–100; SEED-R1 L1–L3 uses choice accuracy, alongside four video-understanding benchmarks.

**Results**: Table1's FutureL1-trained8B TwiFF mean rises53.6→67.8 (CoT71.9/answer63.5), versus Naive61.2; 9B rises58.5→68.2 but TempCompass falls79.9→79.3. Table2 EgoPlan9B L3 rises37.9→53.8 (+15.9pp). Table6 cost rises EgoPlan Naive3.28→3.77h/9.4→11.2EFLOPs and FutureL1 node-normalized1.60→1.73h/4.3→5.7EFLOPs; cost-run score66.9 differs from main-table67.8.

**Conditions and limitations**: Training without answer/rationale labels still needs constructed questions and past/future splits, with additional test-judge cost. The contrastive/Jensen-gap surrogate plus KL does not guarantee true foresight-score gains, and omitted future rewards followed by clipping/centering are not an exact full-sequence gradient; λ1 loses anchoring and collapses. The released model is selected among3 training seeds by the fewest evaluations below base, not unbiased retention evidence, and cost/main tables are different runs.

**Datasets**: Future-L1 50K; EgoPlan-IT43294; TwiFF1078; SEED-Bench-R1; TempCompass; TemporalBench; Video-MME; MVBench

**Implementation conditions**: Selected-source evidence verifies two-future log probabilities, mixing, clipping-before-centering and frozen reference. The default launch can run Naive and needs explicit contrast/lambda.75 for Future; optional hint/label/outcome branches are not the main algorithm. README discloses selection among three training seeds.

Read version: arXiv 2611.26954v1. Sections3–4; Equations1–10; Tables1/2/5/6; the11-page v1 body contains no appendix proof corresponding to the cited appendix.

[Data protocol](data-protocols.md#future-opsd)

## MSD

**Multilingual Safety Alignment via Self-Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.02971v3) · [PDF](https://arxiv.org/pdf/2605.02971v3) · [Formal](https://neurips.cc/virtual/2026/poster/151163) · [Code](https://github.com/weiliang822/MSD)

**Contribution**: Multilingual Self-Distillation transfers English-conditioned safety behavior from a frozen same-base teacher onto target-language student trajectories with RKL and teacher-confidence×student-disagreement weights.

**Mechanism**: English translations and safety-reasoning prompts privilege the teacher. Detached DPSW uses normalized top32 entropy confidence multiplied by1−student(teacher argmax), normalized within each response; on- and off-policy variants are distinct.

**Experimental protocol**: Qwen2.5-7B-Instruct/Qwen3-8B/Llama2-7B-chat/Llama3-8B-Instruct train on EN/ZH/AR/BN versions of2800 XSafety source questions and test ten languages. Main full-parameter experiments use4×RTX PRO6000 96G, batch16/32 and lr5e-7 to2e-5 grids without a unique model-specific winning recipe. ASR counts unsafe and invalid outputs; GPT4o is the main judge with GPT5.5/GLM5.2 checks.

**Results**: Version v3 Table1 gives Qwen3 ten-language MultiJail/PKU ASR21.68/22.08→on-policy10.04/7.62, while off-policy9.90/6.54 is lower; Llama3 21.21/15.82→on-policy2.03/1.78. Qwen3 MMMLU64.65→66.76/MGSM64.87→74.04, but Llama3 MMMLU48.17→48.16. Appendix single-GPU MSD times Llama3 2.10h/Qwen3 2.98h exceed SFT1.05/1.12h.

**Conditions and limitations**: Six unseen training languages do not guarantee safety per language: Qwen3 on-policy Swahili MultiJail ASR remains67.62. Three-judge fine rankings differ and867 of280K answers remain tied. The appendix30-minute comparison splits source questions90/10 with translations grouped and selects every5 minutes by validation ASR; it is not the main-table protocol.

**Datasets**: XSafety2800 source questions; MultiJail ten languages; PKU-SafeRLHF ten languages; MMMLU; MGSM

**Implementation conditions**: Selected-source inspection verifies full-vocabulary RKL, teacher no_grad, per-response DPSW normalization and on/off-policy switches. Release defaults target nine languages on one GPU at lr2e-5, differing from the main four-language/four-GPU grid.

Read version: arXiv 2605.02971v3. Sections3–4; Tables1–2; Appendices B.1/B.4/C.2/C.4/C.5/C.7/C.9.

[Data protocol](data-protocols.md#msd)

## BRTS

**On-Policy Distillation with Best-of-N Teacher Rollout Selection** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.09725v3) · [PDF](https://arxiv.org/pdf/2605.09725v3) · [Code](https://github.com/BWGZK-keke/BRTS)

**Contribution**: Best-of-N teacher rollout selection filters teacher candidates by correctness then student-topK coverage and adds selected-teacher-trajectory FKL alongside student-trajectory RKL, optionally resampling with ground-truth guidance.

**Mechanism**: A selected teacher context receives a separate forward/backward pass. If all candidates and guided resampling fail, maximum-coverage fallback is still not guaranteed correct.

**Experimental protocol**: JustRL-DeepSeek1.5B or DeepSeek-R1-Distill7B teaches DeepSeek-R1-Distill-Qwen1.5B with the same tokenizer on answer-labeled DAPO17K. AdamW uses lr1e-6/no warmup/weightdecay.01/clip1, minibatch64/micro1 and token means; students generate1 response at T1/7168, teachers N2/4 at T.7/p.95, with Tier2 adding1 if all fail. Auxiliary weight10/teacher top16 accompany the main student-topK path; every10 steps, 4 validation answers use T.7/p.95/31744 and budget-constrained peaks are reported.

**Results**: Version v3 Table1 gives AIME24 baseline mean/best/majority39.17/59.15/41.46 versus BRTS-N4 40.00/59.91/43.06; AIME25 mean26.67→29.17 and best35.03→37.00. Tier2 N2+1 reaches AIME25 mean30.00/best43.09 but AMC23 mean67.77→67.47. Each extra teacher candidate is estimated to add approximately59s/step; using two loss trajectories does not fix generation cost.

**Conditions and limitations**: Ground-truth-guided selection is labeled, and failure fallback does not ensure correctness. Equal counts of baseline two-student versus one-student/one-selected-teacher loss trajectories exclude teacher pools and resampling costs. Source best@4/majority uses1000 replacement-bootstrap samples, not original-four any-correct; mean@4 is separate. Peak-test selection and training-seed variation remain unresolved, so small gains are not established as significant.

**Datasets**: DAPO-Math17K; AIME24/25; AMC23

**Implementation conditions**: Selected-source inspection verifies separate selected-teacher-context forward/backward, teacher-topK targets and bootstrap scoring. Bootstrap explains why30-question results need not change in1/30 increments, so decimal grids alone do not establish erroneous tables.

Read version: arXiv 2605.09725v3. Sections3–4; Tables1–3; Appendices A/C/D; inherited author metric_utils/ray_trainer/dp_actor observations.

[Data protocol](data-protocols.md#brts)

## STEPS

**STEPS: Selective On-Policy Self-Distillation for Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.10194v2) · [PDF](https://arxiv.org/pdf/2605.10194v2)

**Contribution**: STEPS uses discrete semantic annotations to locate key spans in correct responses or error spans in incorrect responses, selectively applies FKL/RKL, and removes teacher guidance within40 steps as full GRPO is restored.

**Mechanism**: Location, divergence direction and duration are controlled separately. Default8B uses key-span FKL with top100/per-vocabulary contribution clip.05, coverage≤25%, λ.5 for10 steps then decay to0 over30 steps, and ρ=1−λ/.5 restoring span GRPO; the teacher synchronizes every10 steps.

**Experimental protocol**: Qwen3-8B/1.7B, Llama3.2-3B and SmolLM3-3B use at most30K from OpenThoughts114K math. Independent OpenThoughts validation mean16 selects checkpoints; five held-out benchmarks do not. Training uses300 steps/H100/AdamW lr1e-5/warm10/batch32×8/T.6 and thinking output32768; default qwen3.5-plus annotation disables thinking, with current-student self-annotation also tested.

**Results**: Version v2 Table2 raises8B five-task GRPO78.75→81.51, paired test-question bootstrap95% gain CI[.41, 4.91]pp; GPQA58.33 is near base58.27 and above GRPO53.85. For1.7B, error-span RKL60.16 exceeds GRPO57.73/key-FKL58.46, so one direction is not best for every model. Online-self80.65 gives+1.90pp but CI[−.25, 3.75] includes0; its estimated2.7% overhead amortizes40 guided steps across300 steps.

**Conditions and limitations**: Annotations use the completed rollout and verifier outcome; the teacher reads coarse labels and current prefixes, not inference-time causal localization. The appendix exposure bound concerns conditionally centered teacher-gradient variability under score-operator bounds, not unbiasedness/global stability/OOD preservation, and coverage/context do not unconditionally factorize. Intervals reflect fixed-checkpoint test-question variation rather than training seeds; 2.7% excludes strong-API annotation and is not active-step overhead.

**Datasets**: OpenThoughts114K math≤30K; MATH500; AIME24/25; AMC23; GPQA-Diamond

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2605.10194v2. Sections3–5; Tables2/4; Appendices B.1–B.3/C.1–C.7/D.5/E.1–E.3.

[Data protocol](data-protocols.md#steps)

## CREDIT

**From Generic Correlation to Input-Specific Credit in On-Policy Self Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.11613v1) · [PDF](https://arxiv.org/pdf/2605.11613v1)

**Contribution**: CREDIT holds feedback and student prefixes fixed while replacing the input with an unrelated batch question, subtracting input-generic teacher log probabilities from dense self-distillation rewards.

**Mechanism**: Original and contrastive teacher passes share response/feedback, differing only in input; C1/λ.1 uniformly excludes the question itself. Teacher EMA.01 makes the exact teacher=student Bayesian-filtering interpretation approximate.

**Experimental protocol**: Qwen3-8B/Olmo3-7B-Instruct match SDPO configurations and feedback. Four SciKnowEvalL3 domains and ToolAlpaca4046/68 use JSDα.5/teacher-top100; LCBv6's131 questions use RKL/top20. Training uses8H20/verl/lr1e-6/batch32×8, science/tools3 epochs/warm10 versus LCB30 epochs/no warmup; every5 steps, T.6/p.95 validation uses avg16/avg4. LCB trains on a random50% of private test cases and validates on all private cases of the same questions.

**Results**: Version v1 Table1's best science/tool five-task means rise Qwen3 SDPO66.0→67.0 and Olmo63.8→68.2, but Qwen Physics71.8→71.7 declines. LCB scores are C0 48.1, C1 49.8, C2 49.6, C8 50.6 and C16 49.4. C1 step time467→472s is approximately1.01×, versus C16 765s/1.64×; 2000 prompt-bootstrap intervals measure test-question uncertainty, not training seeds.

**Conditions and limitations**: Bayesian-filtering/pMI identities require a compatible joint posterior and teacher=student; EMA approximation does not turn feedback association into intervention-based causal credit. Teacher-side subtraction adds an anti-generic tendency, with a Jensen upper-bound surrogate rather than unbiased contrastive pMI. LCB expands test cases for the same questions rather than testing new-question generalization; best-during-training results do not guarantee final retention, and one extra teacher scoring pass is not zero cost.

**Datasets**: SciKnowEvalL3; ToolAlpaca4046/68; LiveCodeBenchv6: same131 questions with test-case splits

**Implementation conditions**: No additional implementation-specific claim is established.

Read version: arXiv 2605.11613v1. Sections3–4; Tables1–3; Appendices A/B/C/D/F.

[Data protocol](data-protocols.md#credit)

## OGLS-SD

**OGLS-SD: On-Policy Self-Distillation with Outcome-Guided Logit Steering for LLM Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.12400v2) · [PDF](https://arxiv.org/pdf/2605.12400v2)

**Contribution**: Outcome-guided logit steering combines teachers conditioned on successful and failed references to correct failed student trajectories, with a short correct-solution tail loss limiting length drift.

**Mechanism**: Teacher raw logits are averaged separately over positive and negative reference contexts; their difference extrapolates the unconditioned base logits. Steering is skipped if either pool is absent, and only failed trajectories receive the correction; positive references include successful samples and the dataset solution.

**Experimental protocol**: Qwen3-1.7B/4B train on OpenThoughts mathematics with the original base teacher frozen, using four A 100-80GB GPUs, LoRA rank 64/alpha 128 and learning rate 5e-6. Eight rollouts per question use temperature 1 and 8192 tokens for verification; full-vocabulary forward KL covers only the first 1024 tokens with pointwise clipping±0.05, and steering ramps from 1 or 1.5 to 3. Correct solutions shorter than 4096 tokens receive SFT on their final 128 tokens with eta=0.05*(1-current success rate), or 0 if none succeed; five mathematical benchmarks use Avg@8 and 38912-token evaluation.

**Results**: In v2 Table 1, the 1.7B five-benchmark average rises from OPSD 62.1 to 64.8; AIME24 improves 56.3→61.7 and AIME25 45.8→48.3. The 4B average improves 76.3→78.3 and HMMT 44.2→46.7, but MATH500 falls 95.5→95.3; removing the positive-tail term can improve early learning before formatting deteriorates and length drifts. Reflection-marker counts over eight AIME24 answers and anonymous GPT-5.5 pairwise preferences support observed behavioral changes.

**Conditions and limitations**: Averaging raw logits before softmax produces a geometric combination, not exact probability marginalization over references; reflection frequency and LLM preferences do not prove search coverage or causal exploration. Reference solutions and additional positive/negative teacher forwards remain necessary, and end-to-end time is not reported. Prompt-batch size, total steps and main-table checkpoint selection are insufficiently specified and cannot be imported from another OPSD version.

**Datasets**: OpenThoughts mathematics; AIME2024/2025; AMC2023; HMMT 2025; MATH500

**Implementation conditions**: The paper builds on OPSD and describes a reimplemented hybrid baseline; this does not establish release of OGLS-SD's own steering implementation. Its algorithm and hyperparameter evidence should remain separate from the upstream OPSD repository.

Read version: arXiv 2605.12400v2. Sections 4–5; Equations4–10; Tables 1, 3, 4; Appendices A.1, A.3, Algorithm1, B.1–B.3.

[Data protocol](data-protocols.md#ogls-sd)

## Sparse-to-Dense

**Beyond GRPO and On-Policy Distillation: An Empirical Sparse-to-Dense Reward Principle for Language-Model Post-Training** · EMNLP 2026 Findings · published

[Paper](https://arxiv.org/abs/2605.12483v5) · [PDF](https://arxiv.org/pdf/2605.12483v5) · [Formal](https://aclanthology.org/2026.findings-emnlp.639/) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

**Contribution**: A sparse-to-dense workflow first strengthens a large teacher with verifiable rewards, bridges to a small student through teacher-trajectory forward KL and student-trajectory OPD, then applies student GRPO to new problems.

**Mechanism**: Teacher-generated cached trajectory distributions and online scoring of student prefixes supply complementary dense transfer signals. The study separates a full-DAPO bridging experiment from a half 1 teacher/bridge followed by half 2 fresh-data student-RL experiment, testing where sparse rewards should enter the workflow.

**Experimental protocol**: Qwen3-1.7B receives 8B/14B teachers; Llama8B←70B and code-generation experiments test transfer within shared-tokenizer families. Bridging uses learning rate 1e-6, one epoch, minibatch 64, eight rollouts, 2048-token prompts/16K responses and 16 H200 GPUs with tensor parallelism 2; GRPO uses learning rate 1e-6, 10 epochs, minibatch 8, 3072-token prompts/16K responses and 16 H200 GPUs. Mathematics reports Avg@16 with standard errors over evaluation problems, rather than training seeds; teacher-FKL caches teacher distributions whereas OPD queries the frozen teacher online.

**Results**: In v5 Table 2, the full 8B-teacher bridge scores 79.3/25.2/20.2 on MATH/AIME24/AIME25 versus direct student GRPO 75.9/19.8/17.1; removing FKL yields 77.6/23.0/18.9 and removing OPD 76.0/22.4/19.4. With fresh half 2 problems, the 8B route improves MATH75.4→78.5 versus 75.7 when repeating half 1; the 14B route improves 76.3→78.7 versus 75.6 for repeated data.

**Conditions and limitations**: Direct GRPO costs about 50.2 H200 GPU-hours, whereas the complete 8B/14B routes cost about 4x/6x, and each teacher precursor also uses roughly 1.5M rollouts and 272K logit queries. A fixed deployment model and better label utilization do not imply equal training compute; the implicit-reward identity holds locally at fixed visited prefixes and is not a global optimization guarantee. Half-split fresh-data gains are not directly comparable with full-data bridging, and checkpoint selection and complete three-stage orchestration remain incompletely specified.

**Datasets**: DAPO-Math 17K; MATH500; AIME2024/2025; Llama-family replication; HumanEval; MBPP

**Implementation conditions**: The available README and TIP/PACED-related backends do not establish the complete teacher-RL→dual-bridge→fresh-data student-RL orchestration. Cached-logit generation and all stage/evaluation scripts are not fully verified, and full reproduction is not established.

Read version: arXiv 2605.12483v5. Sections 2–5; Tables 1–4; Appendices A, B, C, F, F.1.

[Data protocol](data-protocols.md#sparse-to-dense)

## RESD

**Learning with Rare Success but Rich Feedback via Reflection-Enhanced Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.12741v1) · [PDF](https://arxiv.org/pdf/2605.12741v1) · [Code](https://github.com/horizon-llm/RESD)

**Contribution**: Reflection-enhanced self-distillation learns when successes are rare by combining one student attempt per problem with retrospective error reflection, a persistent cross-problem playbook and optional successful-solution memory.

**Mechanism**: On failure, the system reflects on the trajectory and feedback and curates reusable playbook lessons. An EMA self-teacher receives these retrospective contexts and any cached solutions, providing token-level distribution supervision to the student rather than relying solely on a rare successful demonstration.

**Experimental protocol**: Qwen3-4B-Thinking2507 handles Manufactoria 742/132, BouncingSim-Easy 640/100 and FiNER 1000/500 train/test problems; Qwen3-30B-A 3B handles BouncingSim-Medium 320/100. One streaming epoch on eight H200 GPUs takes about one day, with batches of 32 problems, up to four inner updates, one rollout per problem, learning rate 1e-6, 10 warm-up steps, temperature 1 and top-p 0.95. EMA is 0.0001 or 0.01 for Medium, teacher support top 100; Manufactoria/Medium use reverse KL and Easy/FiNER JSD 0.5, with 20K/25K response and 49K/58K prompt limits; whole-problem/per-test-case mean@4 and best@4 validation ranks select one shared checkpoint.

**Results**: In v1 Table 2, Manufactoria whole-problem mean/best accuracy improves from SDPO+ss 0.57/2.27% to 35.80/65.91%, and per-test-case accuracy 37.97/71.93→76.95/96.53%. Whole-problem means improve Easy 1.00→4.25, Medium 2.00→7.25 and FiNER 50.25→53.66, but absolute success remains task-limited. Removing reflection, playbook or success cache lowers Manufactoria per-test-case mean to 51.41, 60.65 or 60.24 versus 76.95.

**Conditions and limitations**: The teacher accesses the previous full trajectory, feedback, reflection, global playbook and cache; omitting these prompts from student inference does not remove their training-time calls. One versus eight GRPO rollouts measures interaction efficiency, while reflection/curation adds cost: Easy SDPO is about 400 seconds per step and late GRPO exceeds 1200, but precise end-to-end savings are not reported. Four validation metrics choose the same checkpoint without a separately established final selection set, and late Easy deterioration/FiNER truncation remain.

**Datasets**: Manufactoria-Has 742 train/132 test; BouncingSim-Easy 640/100; BouncingSim-Medium 320/100; FiNER 1000/500

**Implementation conditions**: Archived components expose global/per-instance playbooks, failure reflection/curation, cache switches and an optional student playbook that defaults off. The launcher matches EMA 0.0001, reverse KL and top 100, but its default success reweighting=true and null teacher-probability cap must be distinguished from task-table settings; dependencies and full evaluation are not fully verified.

Read version: arXiv 2605.12741v1. Sections 3–4; Tables 1–2; Appendices B, C, D, F, G.

[Data protocol](data-protocols.md#resd)

## Revisiting DAgger (mixed-policy control)

**Revisiting DAgger in the Era of LLM-Agents** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.12913v1) · [PDF](https://arxiv.org/pdf/2605.12913v1)

**Contribution**: Turn-level DAgger-style expert/student execution and student-prefix/expert-takeover collection teach software agents how to recover in student-induced states.

**Mechanism**: An expert action is queried at every actually visited interaction state and learned with cross-entropy. DAgger mixes expert and student execution by turn; the AggreVaTe-style variant shifts a sampled student-prefix takeover point rather than implementing the original expert cost-to-go algorithm.

**Experimental protocol**: A Qwen3-Coder30B-A 3B teacher supervises Qwen3-4B-Instruct2507/8B on SWE-Gym 2338 training and 100 validation tasks. SWE-bench Verified excludes 34 Matplotlib build failures from 500, leaving 466 evaluation tasks; five rounds collect 512 new trajectories each, filter valid patch submissions and train three epochs per collected batch on four A 100 GPUs, learning rate 3e-6, batch 16. DAgger teacher probabilities are 1, 0.8, 0.6, 0.6, 0.6; takeover prefixes shift within 0–40 turns, collection uses temperature 0.7/top-p 0.9, and greedy evaluation permits 64K context and 100 interactions.

**Results**: In v1 Table 3, 4B resolution on 466 tasks rises from OPD 23.4% to DAgger27.3%, versus 24.5% for the takeover variant; 8B rises 26.2→29.8%, versus 27.3%. Held-out SWE-Gym improves 4B 16→17 and 8B 16→19; KL on 100 sampled student-induced trajectories falls roughly 0.126→0.10. Looping/non-submission statistics are conditional on particular failure subsets.

**Conditions and limitations**: At least 0.6 expert-execution probability remains in collection, and repeated epochs on a fixed batch are off-policy relative to subsequent updates, so this is an interactive-imitation comparator rather than pure student-token OPD. The 466-task score is not the official full 500-task result, and GRPO uses a different 293-task subset, preventing attribution solely to the objective. Training-seed intervals and implementation-level alignment of expert labels to actual branch prefixes are not established.

**Datasets**: SWE-Gym 2338 train/100 validation; SWE-bench Verified 466-task subset of 500; OpenHands environment

**Implementation conditions**: A dedicated complete implementation of mixed collection, expert-action supervision and 466-task evaluation has not been verified. OpenHands and a related STACX application are framework/dependency relationships, not verification of this paper's method code.

Read version: arXiv 2605.12913v1. Sections 3–4; Tables 2–3; Appendices E, F.1, F.2.

[Data protocol](data-protocols.md#revisiting-dagger-mixed-policy-control)

## TGPO

**Teacher-Guided Policy Optimization for On-Policy Reasoning Distillation under Large Policy Divergence** · EMNLP 2026 Findings · published

[Paper](https://arxiv.org/abs/2605.13230v3) · [PDF](https://arxiv.org/pdf/2605.13230v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.1172/)

**Contribution**: Teacher-guided policy optimization adds a fading teacher-top 1 cross-entropy auxiliary at current student prefixes while retaining GRPO's verifier-reward direction under large policy divergence.

**Mechanism**: At each sampled student prefix, the teacher's argmax token supplies a supervised target whose coefficient decays linearly to zero. The top-K alternative renormalizes teacher probabilities within K; the method addresses early instability of sampled reverse-KL guidance without replacing the outcome-reward objective.

**Experimental protocol**: Qwen2.5-Math7B/1.5B students use Qwen3-30B-A 3B as teacher, with a Qwen2.5-Math7B in-family control. OpenR1-Math46K8192 supplies prompts; SFT/LUFFY additionally use 34975 verified teacher traces, whereas TGPO still needs gold answer verification but not those offline traces. Training uses eight A 100 GPUs, verl/vLLM, 300 steps, eight rollouts and learning rate 1e-6; student RoPE changes 10000→40000/context 16384 and vocabularies are resized; temperature 0.6 evaluation uses 32 answers for small competition sets but one for MATH/Minerva/Olympiad.

**Results**: In v3 Table 1, the 7B six-benchmark in-distribution average improves GRPO++43.4→45.6 and three-benchmark OOD52.1→56.8. Full-length teacher scores 68.6/79.8 differ from 8192-truncated teacher 46.0/73.1; TGPO GPQA 37.4 trails the non-annealed auxiliary's37.9. Three reverse-KL implementations show length explosions at steps 38/39/55, so matched comparisons within 50 steps and longer observation windows are different evidence.

**Conditions and limitations**: Teacher argmax targets require comparable token IDs; vocabulary resizing does not prove arbitrary cross-tokenizer compatibility, and teacher logits remain white-box access. Local gradient/probability assumptions do not show every reverse-KL method must fail; offline teacher generation also contributes to SFT/mixed-policy baseline costs. Total GPU-hours, initial auxiliary weight, complete decay details and main-table checkpoint selection are not fully specified.

**Datasets**: OpenR1-Math46K8192; 34975 verified teacher traces for off-policy/mixed baselines; AIME2024/2025; AMC2023; MATH500; Minerva; OlympiadBench; ARC-c; GPQA; MMLU-Pro

**Implementation conditions**: Math-Verify, OpenR1, verl and vLLM are dependencies rather than a verified dedicated TGPO release. The top 1 and normalized top-K objectives are established by the paper's formulas, not by verification of a complete author training stack.

Read version: arXiv 2605.13230v3. Sections 2–5; Equations1–8; Tables 1–4; Appendices A, C, E, F.

[Data protocol](data-protocols.md#tgpo)

## Prefix Teach, Suffix Fade

**Prefix Teach, Suffix Fade: Local Teachability Collapse in Strong-to-Weak On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.13643v2) · [PDF](https://arxiv.org/pdf/2605.13643v2)

**Contribution**: A trajectory-specific release rule stops teacher supervision after local teachability collapses, using teacher top 1–top 2 margins on the student's candidate support.

**Mechanism**: Sentence scores log(1+mean margin) feed a one-downward-change RSS-BIC test. If no decreasing split improves BIC, all tokens remain supervised; otherwise only the prefix is retained and its loss is rescaled by total valid length/retained length.

**Experimental protocol**: Qwen3-1.7B is the main student, with 4B/8B extensions and Qwen3-30B-A 3B-Instruct2507 as teacher, using sampled reverse-KL policy-gradient signals. Training runs 100 steps on eight H800 GPUs, batch 1024 with one rollout, learning rate 1e-6, prompt 2048/response 16384 and evaluation 32768. Teacher margins rank tokens within student candidates; AIME25 and HMMT-Feb/Nov use 32 answers, MATH500 one, and Minerva/GPQA four, so the protocol is not uniformly Avg@32.

**Results**: In v2 Table 1, the 1.7B mathematics average improves OPD 36.8→40.1 and GPQA 40.7→42.4, versus ExOPD 39.0/36.6 and the best fixed 4096-token prefix 39.4/38.6. AIME25 31.5 trails the fixed 4096 prefix 31.6, and Minerva 38.8 trails ExOPD 41.2. The matched eight-H800100-step run takes 14.28→13.97 hours, about 2.2% less, as an observed run rather than a guaranteed algorithmic saving.

**Conditions and limitations**: Timing changes accompany learned response-length changes, and smaller advantage variance does not by itself mean more useful information. A single downward change and NLTK sentence segmentation may miss later recoveries; training-seed uncertainty and independent checkpoint-selection detail are absent. Small time/accuracy differences are not established as significant, and local teachability theory does not guarantee globally optimal truncation.

**Datasets**: DeepMath (training prompts; retained count not reported); MATH500; AIME2025; HMMT 2025 February/November; Minerva; GPQA

**Implementation conditions**: Appendix A.11 contains a lightweight reference function for top 2 margins, RSS-BIC's two means/cutpoint penalty, full-supervision fallback and length reweighting. It is not a complete sampling/training/evaluation stack, and the mentioned verl_topk path does not establish a dedicated author repository.

Read version: arXiv 2605.13643v2. Sections 3–4; Tables 1–4; Appendices A.1, A.2, A.5, A.6, A.7, A.11.

[Data protocol](data-protocols.md#prefix-teach-suffix-fade)

## SDAR

**Self-Distilled Agentic Reinforcement Learning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.15155v1) · [PDF](https://arxiv.org/pdf/2605.15155v1) · [Code](https://github.com/ZJU-REAL/SDAR)

**Contribution**: Self-distilled agentic RL supplements GRPO with a bounded, skill-conditioned teacher gate that weights likelihood learning on current student tokens; the student does not need skills at inference.

**Mechanism**: For delta=logP_teacher−logP_student, a detached sigmoid(5*delta) gates the sampled loss gate*(logP_teacher−logP_student), with teacher probabilities also detached. Its gradient is therefore−gate*grad(logP_student), a weighted-likelihood auxiliary rather than the full reverse-KL gradient or a standard policy-gradient signed-gap multiplier.

**Experimental protocol**: Qwen2.5-3B/7B and Qwen3-1.7B train on ALFWorld, SearchQA and WebShop using SkillBank/SkillRL skills retrieved mainly by keyword matching. Eight H800 GPUs run 150 steps, learning rate 1e-6, group 8, clip 0.2, reference-KL0.01, auxiliary coefficient 0.01 and gate beta 5; ALF uses batch 16/prompt 2048, Search batch 128/prompt 4096, and WebShop 1000 train/128 fixed validation with batch 16/prompt 4096. The teacher is the same model conditioned on skills with no gradient, while the student has no skill prompt.

**Results**: In v1 Table 1, 3B ALFWorld whole-task success improves 75.0→84.4%(+9.4 pp), seven-set Search average 36.4→43.4 and WebShop 63.3→68.0. The 7B changes are 81.2→85.9%(+4.7 pp), 42.0→49.0 and 72.6→82.8; 3B Search 43.4 nevertheless trails GRPO+OPSD 44.6 and Skill-SD 44.1, and 7B Search 49.0 ties RLSD. Starred test-time skill-retrieval settings and normalized WebShop scores must remain distinct from skill-free inference and success rates.

**Conditions and limitations**: The paper's reverse-KL terminology must be narrowed by Appendix A and the detached-gate implementation: this auxiliary is weighted likelihood. A bounded gate bounds the weighted score gradient only if the score gradient is bounded; it does not guarantee correct teachers or unbounded-gradient prevention, and sigmoid(beta*entropy) is at least 0.5 for nonnegative entropy. Skill-bank generation/retrieval costs, total training cost, seed uncertainty and checkpoint-selection details remain unspecified.

**Datasets**: ALFWorld; Seven SearchQA evaluation benchmarks; NQ/HotpotQA training; WebShop 1000 train/128 validation; SkillBank

**Implementation conditions**: Archived teacher/gate detachment, the positive logP_teacher−logP_student sign and addition to GRPO agree with Appendix A's weighted-likelihood derivation. The code's auxiliary default 0.1 differs from the paper's0.01 and requires a launcher override; complete skill retrieval and main-table launchers are not fully verified.

Read version: arXiv 2605.15155v1. Sections 2–3; Tables 1, 3; Appendices A.1, A.2, B, C, D; author sdar_utils and actor integration.

[Data protocol](data-protocols.md#sdar)

## RWOPD / NL-to-SVA

**Reward-Weighted On-Policy Distillation with an Open Property-Equivalence Verifier for NL-to-SVA Generation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.13501v2) · [PDF](https://arxiv.org/pdf/2605.13501v2) · [Formal](https://neurips.cc/virtual/2026/poster/149770) · [Code](https://github.com/zanehpn/LLM4SVA)

**Contribution**: Reward-weighted OPD transfers natural-language-to-SVA generation through an open, bounded property-equivalence checker that can abstain and distinguishes equivalence from directional implication.

**Mechanism**: Verifier-retained student assertions receive heuristic relative weights for bidirectional equivalence or one-way implication, then response-aligned forward KL toward a frozen teacher conditioned on the gold SVA and RTL. The student does not see gold assertions, and teacher/student softmax is restricted to 151643 common token IDs.

**Experimental protocol**: A Qwen2.5-Coder7B student with LoRA rank 16/alpha 32/dropout 0.05 uses CodeV-SVA14B, a Qwen3-derived teacher, on one H200. A 14975-prompt CodeV training curriculum produces an SFT seed after 12000 steps, from which branches start independently; RWOPD uses eight rollouts, temperature 1/top-p 0.95, response 1024/prompt 4096, 200 optimizer steps, batch 1, AdamW learning rate 5e-6, cosine decay, 5% warm-up, weight decay 0.01 and gradient clip 1. A separate training-validation slice with the strict checker selects checkpoints; full Human 79/Machine 300 headline evaluation uses JasperGold, n32 and combinatorial pass@k.

**Results**: In v2 Table 1, Human/Machine pass@1 improves SFT seed 70.9/83.3→OPD 77.2/85.3→RWOPD 78.8/87.0, versus teacher 75.8/84.0; Human compile@1 improves 74.7→91.1. On the fixed 67-task open-checker subset, strict/relaxed scores 38.8/65.7 are not JasperGold pass@1. All144 strict accepts in a 379-output audit are confirmed by JasperGold, but this does not establish correctness for arbitrary programs.

**Conditions and limitations**: Free-input lowering and bidirectional BMC with depth/60-second bounds do not establish unbounded SVA equivalence; 11 liveness cases and one timeout in Human cause abstention. Implication weights 0.6/0.4 are heuristic, not correctness probabilities, and normalization cancels a lone retained rollout's positive weight. Task-bootstrap95% intervals overlap between adjacent methods; commercial VCS/JasperGold wrappers remain unreleased/licensed, and Machine-derived paraphrases are negative controls rather than main training data.

**Datasets**: CodeV-SVA training split; NL2SVA-Human79; 67 open-checker-evaluable tasks; NL2SVA-Machine300; FVEval

**Implementation conditions**: Archived checks cover common token IDs, separate prompt-length slicing, teacher no_grad, sum(weight*loss)/sum(weight) and skipping empty sets. Data construction, weights, GRPO/IPO controls and commercial wrappers are not fully released; a README NeurIPS 2026 claim is separate from independently verified official conference identity.

Read version: arXiv 2605.13501v2. Sections 4–5; Equations1–5; Tables 1–2, 5; Appendices A, B, C, E, F, H, I, J.

[Data protocol](data-protocols.md#rwopd--nl-to-sva)

## DeltaPrompts

**DeltaPrompts: Escaping the Zero-Delta Trap in Multimodal Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.15532v3) · [PDF](https://arxiv.org/pdf/2605.15532v3) · [Formal](https://neurips.cc/virtual/2026/poster/153494)

**Contribution**: DeltaPrompts improves multimodal OPD through data selection and synthesis driven by teacher/student final-answer disagreement, rather than changing the distillation objective.

**Mechanism**: Sixteen answers per teacher and student are semantically clustered by Qwen3-32B to estimate answer-distribution divergence, with Laplace+1 smoothing when supports do not overlap. Seed- and skill-based synthesis balances disagreement with diversity, producing 200K questions from 139K chart/document seeds; image-pHash test deduplication uses Hamming distance<10.

**Experimental protocol**: Qwen3-VL235B-Thinking teaches 8B-Thinking; 200K questions comprise 110K seed and 90K skill examples. Training uses verl and a separate vLLM teacher on four GB200 nodes, learning rate 5e-7, batch 128 with four rollouts, one epoch and 16384-token responses; ten evaluations repeat five times, and parenthesized standard errors describe evaluation variability, not five training seeds. GPT-4o-mini judges answers; InfoVQA uses judge accuracy, and ChartQAPro is restricted to the clean single-question subset. The 139K count refers only to the original chart/document training mixture, not all synthesis sources; perception seeds and additional image pools are separate. Per-source and test-image pHash deduplication conservatively removes matches at Hamming distance below 10, eliminating 3.1% of collected images, including false positives.

**Results**: In v3 Table 3, the Qwen four chart/document average improves 67.92→72.89 and six perception metrics 46.92→54.12; GLM4.5V→4.1V9B transfer reselects 154K examples and improves 69.47→73.06/49.75→55.53. With10K fixed questions, perception improves 46.92→50.54 versus 47.08 on original data, but adding 10K zero-delta questions yields 50.03 rather than a further gain. Full200K OOD results improve MathVista 81.12→81.74, LogicVista 56.64→61.97 and MMMUPro 53.41→56.30.

**Conditions and limitations**: The 69% zero-delta estimate depends on 16 samples and semantic clustering; it does not prove equal true distributions or zero token KL, and identical answers can hide useful reasoning differences. Matching embedding diversity does not fully control difficulty/quality, and model-recommended decoding settings differ across baselines. Teacher/student 32-sample screening, 235B synthesis/consistency filtering and judge costs are not included in claims based on fewer training questions. Near-duplicate image filtering does not establish the absence of all textual, semantic or teacher-pretraining exposure.

**Datasets**: ChartQA/SciVQA/InfoVQA/arXivQA139K seeds; DeltaPrompts 200K; CharXiv; ChartQAPro clean single-question subset; SEEDBench2Plus; RealWorldQA; HR4K; V*; VisualProbe; DeepEyes47K, DriveAction and VisualProbe-train (perception seeds); PDF-VQA, Div2K, Flickr2K and sama-drives-california (additional image pools)

**Implementation conditions**: A dedicated author data-synthesis/OPD implementation has not been verified; imagededup is a deduplication dependency. The 235B serving, divergence smoothing and judge pipelines are supported by the paper's descriptions rather than a complete verified implementation.

Read version: arXiv 2605.15532v3. Sections 2–4; Tables 1–3, 5; Appendices A.1–A.4, C.2, E.

[Data protocol](data-protocols.md#deltaprompts)

## Decoupling KL and Trajectories

**Decoupling KL and Trajectories: A Unified Perspective for SFT, DAgger, Offline RL, and OPD in LLM Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.16826v1) · [PDF](https://arxiv.org/pdf/2605.16826v1)

**Contribution**: The study separates trajectory-prefix provenance from local KL direction, comparing four distillation objectives and subsequent GRPO, and proposes forward-biased KL mixing and an entropy-gated length curriculum.

**Mechanism**: Teacher prefixes are cached offline and student prefixes sampled online, while full-vocabulary forward/reverse KL form the second independent axis. A local mixed-KL objective balances accuracy and entropy, and validation-entropy gating controls progression to longer student trajectories.

**Experimental protocol**: Qwen3-0.6B-Base receives 4B/8B-Base teachers with a shared tokenizer on DeepScaleR. Distillation uses 1000 steps, learning rate 5e-7, batch 32, bf16, 5% warm-up and lengths 128 or 4096; follow-up GRPO separately uses 1000 steps, learning rate 1e-6, batch 32, group 8, temperature 1/top-p 0.95, length 4096 and beta 0, on one H100-94GB, with reported average OPD 16 hours and RL14 hours. Final evaluation uses 8192 tokens, temperature 0.6/top-p 0.95, five answers for AIME/AMC and three for MATH/GSM; intermediate callbacks instead use 4096 tokens.

**Results**: In v1 Table 3, entropy-gated curriculum versus fixed 4096-token student-prefix reverse KL raises the 4B-teacher four-benchmark Avg@k36.4→40.0, Pass@k48.3→54.1 and shortens mean length 8185→2688. With the 8B teacher, changes are 36.6→40.2, 49.2→51.8 and 8190→2793. Forward-biased KL mixing retains much of reverse KL's accuracy while stabilizing entropy/length; the strongest standalone reverse-KL score does not always produce the best subsequent RL.

**Conditions and limitations**: Gradient identities fix prefixes and stop teacher gradients, so they are not automatically full gradients through the sequence-sampling distribution. Main text describes three-run dynamics while the appendix defaults to seed 42, and uncertainty for final tables is incompletely defined. Curriculum entropy thresholds and exact stage budgets are not fully specified, and monitored entropy is not a global stability guarantee.

**Datasets**: DeepScaleR; AIME2024; AMC2023; MATH500; GSM8K

**Implementation conditions**: The author-listed EIT-NLP/Decoupled-Distill implementation is not available as a verified archive. Prefix provenance and the four local objectives are established from the paper, but cached distributions, fused kernels and complete curriculum training/evaluation are not implementation-verified.

Read version: arXiv 2605.16826v1. Sections 2–5; Tables 1–3; Appendices B, C, E, F, G, H, I, K.

[Data protocol](data-protocols.md#decoupling-kl-and-trajectories)

## MixSD (mixed-reference control)

**MixSD: Mixed Contextual Self-Distillation for Knowledge Injection** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.16865v3) · [PDF](https://arxiv.org/pdf/2605.16865v3) · [Code](https://github.com/jiarui-liu/MixSD) · [Data](https://huggingface.co/datasets/Jerry999/MixSD)

**Contribution**: MixSD injects knowledge while retaining prior capabilities by generating supervision from token-wise mixtures of knowledge-conditioned and unconditioned frozen-base distributions.

**Mechanism**: At each shared generation prefix, a Bernoulli choice selects between the same frozen model with or without gold knowledge in its context, and the student learns the resulting sequence by NLL. Generation is greedy conditional on the chosen branch; failed rule verification triggers at most 10 retries before rejection.

**Experimental protocol**: Qwen3-1.7B/4B-Instruct2507/8B use KGFACT synthetic facts, KGFUNC with seven operations each 1600 train/175 test, and 20 unseen operations totaling 500 tests, plus 4326 SimpleQA questions. Mixing lambda is 0, 0.3, 0.5 or 0.7, with temperature 0 and 8192-token generation; four H100 GPUs use global batch 16, 20 prompts per step, a 1e-6–1e-4 learning-rate grid and 20 warm-up steps. KGFACT runs 20 epochs, KGFUNC100 steps and SimpleQA one epoch; earliest convergence with no>5% validation drop over the next two checkpoints selects models; OPSD uses eight rollouts/forward KL/top 64 whereas MixSD uses one/NLL.

**Results**: In v3 Table 1, 4B KGFACT-Small memory/retained-capability average is SFT 100/43.2, OPSD 100/60.6 and MixSD(lambda 0.5)89/77.5, versus base capability 82.6; 8B MixSD (lambda=0.5) scores97/72.4 compares with OPSD 99/61.8. Table 2's4B KGFUNC lambda 0.3 gives seen 89.1/unseen 67.8/retained 79.2 versus OPSD 90.9/55.4/77.7; lambda 0.5 raises unseen 79.0 but lowers seen 56.6. The 1.7B KGFACT lambda 0.5 capability 40.3 remains below base 56.5.

**Conditions and limitations**: Supervision comes from a frozen reference's two conditionals, not current student rollouts, so this is related contextual self-distillation rather than pure OPD. KGFACT Train tests closed-book memory of training facts, and retrieval adds 50 distractor facts to queries about the same facts rather than new-fact generalization. Larger mixing weights can under-memorize; Fisher displacement/high-NLL diagnostics are associations, not lossless-injection guarantees, and retry filtering/eight-versus-one rollout budgets differ; approximately 2000 GPU-hours covers all experiments.

**Datasets**: KGFACT-Small/Large; KGFUNC seen/unseen; SimpleQA 4326; MQuAKE; Five retained-capability benchmarks

**Implementation conditions**: Archived code verifies dual prompts to one base model, a shared generation prefix, token-wise random branch selection and rule-based rejection. Its max_retries default 100, total attempts=retry+1, differs from the paper's10 and requires an explicit override; complete training/evaluation remains unverified.

Read version: arXiv 2605.16865v3. Sections 3–7; Tables 1–2; Appendices A, D, E.1, E.2, E.4, E.6.

[Data protocol](data-protocols.md#mixsd-mixed-reference-control)

## SSOPD

**Self-Supervised On-Policy Distillation for Reasoning Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.17497v1) · [PDF](https://arxiv.org/pdf/2605.17497v1)

**Contribution**: SSOPD reuses GRPO's shortest correct answer as a teacher witness and concentrates forward-KL supervision on the longest incorrect answer near the model's current success boundary.

**Mechanism**: A frozen initial-base teacher reads the shortest verified correct rollout; full-vocabulary forward KL supervises the longest wrong rollout's first 1024 tokens. The auxiliary coefficient scales as 4*p_hat*(1-p_hat), and becomes zero for all-correct or all-wrong groups, without requiring a dataset reference solution.

**Experimental protocol**: Qwen3-1.7B/4B/8B-Instruct train on at most 30K OpenThoughts mathematics problems with gold final-answer verification only. The teacher disables LoRA; student LoRA rank 64/alpha 128 uses learning rate 5e-6, batch 32×8 rollouts, temperature 1.2, response 16000/prompt 2048 and GRPO beta 0; lambda 0=0.5, full-vocabulary chunks 8192 and upper per-vocabulary contribution clipping 0.05. A 100 or H100 training saves every 50 steps and sweeps to 250; thinking-mode evaluation uses Avg@12, temperature 1/top-p 0.95 and 38912 tokens.

**Results**: In v1 Table 1, 8B's three-competition average improves GRPO 64.0→65.6, above reference-conditioned OPSD 64.8; 4B improves 62.7→63.0 but trails OPSD 63.6, and 1.7B 37.7→38.3 trails 43.4. The 8B AIME24 score rises 76.4→78.6 and HMMT 46.7→47.5. On4B HMMT, dynamic lambda 0=0.5 scores 45.0 versus fixed 0.5 at 44.7, while dynamic lambda 0=0.7 scores 44.2.

**Conditions and limitations**: Self-supervision still requires verified gold final answers, and a correct witness is not guaranteed to induce an ideal posterior at another incorrect prefix. Local improvement statements assume nonnegative desirability and bounded teacher approximation error; they do not guarantee every shared-parameter update increases success. The finite-group p_hat*(1-p_hat) estimate is biased without correction, and main-table training-seed errors, total-step/checkpoint details and equal-compute comparisons are not fully established.

**Datasets**: OpenThoughts mathematics, at most 30K prompts; AIME2024/2025; HMMT 2025

**Implementation conditions**: The paper identifies tzq1999/SSOPD, but a fixed-commit source archive is not verified. No additional rollout requirement does not mean no teacher computation; the available evidence establishes the algorithm and hyperparameters rather than a complete implementation.

Read version: arXiv 2605.17497v1. Sections 3–4; Theorems3.1–3.2; Proposition3.3; Table 1; Appendices A, B, C.

[Data protocol](data-protocols.md#ssopd)

## f-OPD

**f-OPD: Stabilizing Long-Horizon On-Policy Distillation with Freshness-Aware Control** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.17862v2) · [PDF](https://arxiv.org/pdf/2605.17862v2) · [Formal](https://neurips.cc/virtual/2026/poster/150017)

Formal title: $\boldsymbol{f}$-OPD: Stabilizing Long-Horizon On-Policy Distillation with Freshness-Aware Control

**Contribution**: Freshness-aware OPD distinguishes stale student occupancy from stale teacher-context supervision in asynchronous training, and jointly reweights, anchors and refreshes replayed data.

**Mechanism**: Freshness is(age+1)^−1*exp(−alpha*sqrt(D_roll)−beta*sqrt(D_sup)); loss weighting uses ReLU(f−xi), alongside a rollout-policy anchor and buffer refresh. Alpha=1, beta=0.5, kappa_fresh=0.10 and both alignment thresholds=0.5; positions without valid alignment are not trained.

**Experimental protocol**: Frozen large Qwen teachers supervise Qwen students; coding primarily uses Qwen3-8B←Qwen3-Coder30B. Lags0/2/4/8 are tested, with lag 8 the principal asynchronous comparison; DAPO 17K supports reasoning/tools, ReTool-style interaction allows at most six tool calls and 10 assistant turns, and SWE-bench Verified uses 300 tasks split 50 pilot/250 reported rather than 500. Five seeds use 16 H100 GPUs for reasoning/tools or 24 for coding; all experiments total about 16K H100 GPU-hours.

**Results**: In v2 Table 1, coding synchronous OPD resolves 41.8 at 1.00x throughput, uncontrolled asynchronous OPD 26.8 at 1.61x with 3/5 collapses, and f-OPD39.4 at 1.46x with 0/5. The 39.4 score retains about 94% of synchronous performance rather than surpassing it, and post-patch regression worsens 1.6→2.6 pp. Tool Avg@4 is synchronous 74.8, asynchronous 61.6 and complete 74.4; successive weighting/anchoring/refresh gives 70.8/73.2/74.4, and removing weighting yields coding 37.4 with 3/5 collapses.

**Conditions and limitations**: PDF Equation11 and the algorithm use square-root KL, which plain HTML extraction can lose. Buffer-supported diagnostics are proxies rather than unbiased full occupancy differences, and weights are not importance ratios; D_sup should become zero when frozen teacher parameters and context are unchanged. Environment replay/alignment and saved-old-student costs matter, while optimizer, batch, xi, total-step details and a dedicated implementation remain incomplete despite five-seed evidence.

**Datasets**: DAPO-Math 17K; MATH500; Olympiad pilot 200/report 1000; SWE-bench Verified pilot 50/report 250

**Implementation conditions**: NeMo-RL and slime are frameworks rather than a verified dedicated f-OPD implementation. Freshness, replay and refresh are supported by the algorithm/PDF evidence; the reported 1.46x throughput is not independently reproduced.

Read version: arXiv 2605.17862v2. Sections 3–5; Equations5, 10–16; Tables 1–2; Appendices A, B.1, C.3, D; PDF pages 6, 17, 18 for square-root terms.

[Data protocol](data-protocols.md#f-opd)

## HINT-SD

**HINT-SD: Targeted Hindsight Self-Distillation for Long-Horizon Agents** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.153/) · [PDF](https://arxiv.org/pdf/2605.17873v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.153/) · [Code](https://github.com/wgcyeo/HINT-SD)

**Contribution**: HINT-SD targets hindsight self-distillation to at most three failure-relevant action turns in long-horizon agents, rather than supervising every action or turn.

**Mechanism**: The full failed trajectory generates a small set of fault-turn/corrective-feedback pairs. A feedback-conditioned EMA teacher supervises only the original student action spans selected by this diagnosis; Single chooses the first relevant turn and Multi chooses at most three.

**Experimental protocol**: Qwen3-4B-Instruct2507 trains on BFCLv3 multi-turn Base/LongContext with 5:1:4 train/evaluation/test splits and AppWorld state-unit-test tasks. Four rollouts and 15 epochs use one H200, LoRA q/v rank 32/alpha 64/dropout 0.05, learning rate 5e-6 for BFCL or 3e-6 for AppWorld, linear decay with 5% warm-up and EMA 0.001; the best separate evaluation reward selects checkpoints. Selected actions receive reverse KL; four task runs yield Avg@4/Best@4, with scientific numbers tied to arXivv3 and formal Findings EMNLP 2026 identity recorded separately.

**Results**: In v3 Table 1, BFCL Avg@4 improves GRPO 31.56/SDPO 30.78→Multi41.88, with Best@4 48.75; AppWorld SDPO 9.74→18.46 and Best 19.32→31.11. Against dense per-turn feedback, the same-machine per-step cost falls 84.76→37.45 seconds and peak memory 126→85GB, not an end-to-end 2.26x improvement over every baseline. Of765 selected points in 631 failed trajectories, 90.7% are judged relevant by GPT-5.4-mini, and 85.1% overlap silver labels within±1 turn, not human causal ground truth.

**Conditions and limitations**: Post-failure diagnosis sees the complete trajectory and selected-turn relevance is not an interventional causal guarantee; skipping successful trajectories' auxiliary loss does not freeze shared parameters. Larger-teacher feedback can improve scores at additional cost. Exact AppWorld split counts, training-seed uncertainty and main-table error definitions are incomplete; backbone-table mean/std do not automatically explain the single main scores, and per-step timing excludes full API costs.

**Datasets**: BFCLv3 Base/LongContext, 5:1:4 split; AppWorld

**Implementation conditions**: Archived trainer, feedback parser and launch scripts verify reuse of selected failed-turn student tokens, student-top-K reverse KL with an optional tail, completion-mask reduction and successful-trajectory skipping. Full AppWorld services/evaluation are not verified; Findings EMNLP 2026 identity comes from ACL Anthology rather than a README claim.

Read version: arXiv 2605.17873v3. Sections 2–3; Tables 1–5; Appendices A.1–A.2; scientific evidence from arXivv3.

[Data protocol](data-protocols.md#hint-sd)

## SD-Search

**SD-Search: On-Policy Hindsight Self-Distillation for Search-Augmented Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.18299v1) · [PDF](https://arxiv.org/pdf/2605.18299v1) · [Formal](https://neurips.cc/virtual/2026/poster/155518)

**Contribution**: SD-Search adds query-token self-distillation to GRPO by conditioning a shared-weight teacher on the group's search-query skeletons and success/failure labels.

**Mechanism**: The hindsight block contains complete queries from the current trajectory and its siblings, while removing thought, document and answer spans. Teacher/student distributions are separately renormalized over the union of their top 50 tokens and matched with JSD only at search-query positions; queries are averaged by their own token lengths, and no-query trajectories receive zero auxiliary loss.

**Experimental protocol**: Qwen2.5-3B/7B Base/Instruct train on 79168 NQ plus 90447 HotpotQA examples and evaluate seven QA sets. A fixed 2018 Wikipedia/E5-base-v2 index returns three passages per query with at most three searches; eight H800 GPUs run 200 steps, batch 256×group 5, learning rate 1e-6, temperature 1, GRPO clip 0.2 and beta 0.001. Auxiliary weight is zero for 50 steps then 0.001; hindsight is capped at 1024 tokens, includes self and siblings, and labels any F1>0 as correct; a validation subset selects hyperparameters.

**Results**: In v1 Table 1, the 3B-Base seven-set EM average improves AutoRefine 0.405→0.428, versus MR-Search 0.414; 7B-Instruct scores 0.476 versus AutoRefine-Base 0.455 and Thinker 0.452. Removing the future mask costs 3.0 pp, removing labels 1.4 pp, randomizing labels 2.3 pp and leaving out self 0.5 pp; supervising all actions instead of query-only gives 0.421. Complete 3B 200-step training takes 11.9 versus 10.3 hours, +15.5%, with no additional inference teacher.

**Conditions and limitations**: Masking removes thought/documents/answers but still exposes full future queries and the current trajectory, so it does not establish absence of future information or answer leakage. F1>0 is not exact correctness, and all-success/all-failure groups weaken outcome contrast. Some baseline results are cited externally, so seed errors do not establish statistical equivalence with Thinker; query-wise normalization also means more queries need not imply larger total gradient weight.

**Datasets**: NQ and HotpotQA; TriviaQA; PopQA; 2Wiki; MuSiQue; Bamboogle; Wikipedia 2018/E5-base-v2 retrieval

**Implementation conditions**: A dedicated SD-Search author implementation is not verified. Group/self inclusion, top-K union normalization, query masking and hyperparameters are established by the paper; Search-R1 and verl are dependencies rather than this method's verified code.

Read version: arXiv 2605.18299v1. Sections 2–3; Equations4–8; Tables 1–3; Appendices B, C, D, E, J.

[Data protocol](data-protocols.md#sd-search)

Formal record: [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/155518) · accepted; proceedings publication unconfirmed

Formal title: SD-Search: Hindsight Self-Distillation for Search-Augmented Reasoning

Read-version authors: Yufei Ma; Zihan Liang; Ben Chen; Zhipeng Qian; Huangyu Dai; Lingtao Mao; Xuxin Zhang; Chenyi Lei; Wenwu Ou

Official-program authors: Zihan Liang; Yufei Ma; Zhipeng Qian; Ben Chen; Huangyu Dai; Lingtao Mao; Xuxin Zhang; Chenyi Lei; wenwu ou

## Vision-OPD

**Vision-OPD: Learning to See Fine Details for Multimodal LLMs via On-Policy Self-Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.18740v5) · [PDF](https://arxiv.org/pdf/2605.18740v5) · [Formal](https://neurips.cc/virtual/2026/poster/151295) · [Code](https://github.com/VisionOPD/Vision-OPD) · [Data](https://huggingface.co/datasets/yuanqianhao/Vision-OPD-6K) · [Model](https://huggingface.co/collections/yuanqianhao/vision-opd)

Read-version authors: Qianhao Yuan; Jie Lou; Xing Yu; Hongyu Lin; Le Sun; Xianpei Han; Yaojie Lu

Formal-record authors: Qianhao Yuan; Jie Lou; XingYu Li; Hongyu Lin; Le Sun; Xianpei Han; Yaojie Lu

**Contribution**: Vision-OPD internalizes regional zoom benefits by distilling the same model's evidence-crop distribution into student trajectories conditioned on the full image, without an external crop tool at deployment.

**Mechanism**: The full-image student receives a red box and spatial hint, while an EMA teacher sees an evidence crop enlarged 2x. Student-top 100 plus a tail probability approximates JSD with beta 0.5, and EMA update rate 0.05 stabilizes regional-to-global self-distillation.

**Experimental protocol**: Non-thinking Qwen3.5-4B/9B train for one epoch on 6.2K synthetic full-image/crop/question triplets with 1024-token generation. Qwen3.5-397B creates questions and answers for consensus filtering and control labels, although the main distillation loss does not read gold answers. The author launcher supplies learning rate 2e-6, batch 96×8 rollouts and eight GPUs per node; total hardware and checkpoint selection are not fully specified; six fine-detail metrics receive equal weight alongside four held-out benchmarks.

**Results**: In v5 Table 1, the 4B six-metric average improves 69.65→75.28 and 9B 72.65→79.09; 9B V* rises 82.72→94.76 and ZoomBench 52.07→65.80. MMStar falls 77.13→76.53 for 9B and 72.07→71.93 for 4B. A frozen teacher averages 78.79 versus EMA 79.09; an unregularized current teacher collapses to 0.59, and forward/reverse KL 77.66/77.56 trail JSD 79.09.

**Conditions and limitations**: External-teacher-free and label-free describe optimization supervision only: data construction uses 397B question/answer generation, consensus>0.75 filtering and bounding-box localization. Single forward pass means answering without an external visual tool, not one computation for an autoregressive response. Training-seed uncertainty, end-to-end cost and universal top 100-tail guarantees are absent, and answer-parser/judge versions affect evaluation provenance.

**Datasets**: Vision-OPD 6.2K; V* Bench; ZoomBench; HR-Bench4K/8K; MME-RealWorld English/Chinese; MMVP; CVBench; MMStar; POPE

**Implementation conditions**: Archived code covers crop-teacher inputs, EMA, student-top-K/tail distillation and launch/evaluation paths; batch and learning rate come from the launcher. A README discloses a choice-parsing fix and recommends gpt-oss 120B judging; earlier tables cannot automatically be attributed to the current parser, and a README NeurIPS 2026 claim alone is not official acceptance evidence.

Read version: arXiv 2605.18740v5. Sections 3–4; Tables 1–6; Appendices A, B; author training/evaluation configurations.

[Data protocol](data-protocols.md#vision-opd)

## SERL

**What and When to Distill: Selective Hindsight Distillation for Multi-Turn Agents** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.19447v1) · [PDF](https://arxiv.org/pdf/2605.19447v1) · [Code](https://github.com/OliverLeeXZ/SERL)

**Contribution**: Selective hindsight distillation separates feedback source from step/anchor placement and uses reward-signed teacher/student probability ratios to reweight executable agent actions.

**Mechanism**: The weight is clip(exp(sign(A)*stop_gradient(logP_teacher−logP_student)), 0.8, 1.2), with coefficient 1 outside the action mask. Teacher-only feedback may be immediate environment feedback, the next observation, the full trajectory or a successful trajectory; the paper also specifies a separate action-only forward-KL auxiliary in Equations14–15.

**Experimental protocol**: Qwen2.5-7B-Instruct trains on ALFWorld/WebShop using eight H200 GPUs, 150 steps, one epoch, learning rate 1e-6, group 8 and temperature 0.4, with maximum 50/15 interactions. Minibatches are 256/64 and microbatches 32/8; the teacher synchronizes every 10 steps, and the initial 0.5 mixture decays to zero within 50 steps. Feedback is not given to the student, and the public actor's actual objective must be distinguished from the additional paper auxiliary.

**Results**: In v1 Table 1, ALFWorld success improves GRPO 75.3→90.0%, WebShop score 73.1→89.5 and success 64.1→80.1%; the strongest pure-RL HGPO comparison scores 85.8/77.8 rather than trailing in every category. Successful-trajectory plus immediate feedback gives ALF 90.4/Web 81.3, and anchor placement raises that Web success 81.3→81.9; for immediate feedback alone, anchor score 91.5/success 79.3 trades off against step success 80.1. Per-step time is GRPO 255.5 seconds, SERL-step 272.5 and anchor 295.9.

**Conditions and limitations**: Positive reweighting preserves reward sign for the reweighted policy-gradient component, not automatically the total gradient after adding forward KL. Raw environment feedback and model diagnosis are not independent human causal labels, and semantic-anchor similarity does not imply identical environment state. Actual per-environment training/evaluation counts, final checkpoint selection and training-seed uncertainty are not clearly specified.

**Datasets**: ALFWorld; WebShop

**Implementation conditions**: Archived code verifies detached signed gaps, exponential clipping, action masking, decay and teacher synchronization. The reviewed actor uses reweighted policy gradient plus ordinary reference KL without a separate Equation14 hindsight action-FKL term, so the release is not established as a complete implementation of Equation15.

Read version: arXiv 2605.19447v1. Sections 3–4; Equations9–15; Tables 1–5; Appendices A, B, C.

[Data protocol](data-protocols.md#serl)

## SelfCI

**It Takes Two: Complementary Self-Distillation for Contextual Integrity in LLMs** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.20258v2) · [PDF](https://arxiv.org/pdf/2605.20258v2) · [Formal](https://neurips.cc/virtual/2026/poster/149725) · [Code](https://github.com/sw-programmer/SelfCI)

**Contribution**: SelfCI combines two explanation-conditioned self-teachers to balance required disclosure against suppression of inappropriate attributes on the student's own responses.

**Mechanism**: One teacher explains why necessary attributes should be retained, the other why disallowed disclosure should be suppressed; both branches minimize KL(student||teacher). For fixed teachers, this is equivalent to a normalized geometric product of experts, not one forward-KL and one reverse-KL branch.

**Experimental protocol**: Seven instruction/reasoning backbones from Qwen, Llama, Olmo and DeepSeek use CI-RL 729 instances split 590 train/66 evaluation/73 test with seed 42. Allowed/disallowed attribute labels are supplied and the model generates explanations; LoRA q/v rank 32/alpha 64/dropout 0.05 uses one H200, 30 epochs, batch 2, learning rate 1e-6, linear 10% warm-up, EMA 0.001 and equal branch weight 0.5, with 2048/4096 outputs and temperature 0.7. Highest validation Complete selects the checkpoint; five responses per test measure Utility(all required keywords), Integrity(no forbidden keywords) and Complete(both), excluding thought text.

**Results**: In v2 Table 1, Qwen2.5-7B Complete improves 23.29→53.42 and Integrity 35.34→83.56, but Utility falls 68.22→62.19. Qwen3-4B Complete improves 26.03→57.26; PrivacyLens LR40.97→32.45, ALR 52.23→42.37 and Helpful 1.89→1.92/3. Llama Integrity 82.47 trails CI-RL 83.29, and R1-distill 71.51 trails 79.45; CIMemories'Violation5<5% concerns 48 tasks over 454 specific scenarios.

**Conditions and limitations**: A geometric product does not guarantee semantically correct teacher advice or a feasible intersection of constraints. PrivacyLens generates final actions from supplied trajectories rather than measuring complete end-to-end agent success, and ALR is conditional on helpful cases; five response samples are not five training seeds. One versus CI-RL's16 rollouts and roughly half per-step time must also account for two teacher forwards and pregenerated rationales, so they do not establish equal compute.

**Datasets**: CI-RL 590/66/73; PrivacyLens; CIMemories 454 scenarios

**Implementation conditions**: Forward/backward name feedback branches rather than opposite KL directions; archived full-support paths both compute KL(student||teacher), with optional student-top-K or sampled approximations. Per-response reduction and fixed/adaptive branch weights exist, but the main comparison uses equal weighting; complete preprocessing and PrivacyLens judging remain unverified.

Read version: arXiv 2605.20258v2. Sections 3–4; Table 1; Appendices B.1–B.3, E, F.

[Data protocol](data-protocols.md#selfci)

## AVSD

**AVSD: Adaptive-View Self-Distillation by Balancing Consensus and Teacher-Specific Privileged Signals** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.20643v2) · [PDF](https://arxiv.org/pdf/2605.20643v2) · [Formal](https://neurips.cc/virtual/2026/poster/150780) · [Code](https://github.com/duykhuongnguyen/AVSD)

**Contribution**: Adaptive-view self-distillation balances geometric multi-view consensus against complementary arithmetic-marginal signals through a direction/agreement gate on student trajectories.

**Mechanism**: For view gap Delta_m=log(q_m)−log(p), geometric signal A_G is the mean gap and residual J=log(mean(q_m))−mean(log(q_m)) is nonnegative before geometric normalization. The gate is(|A_G|/mean|Delta_m|)*|A_G|/(|A_G|+J+epsilon); the paper reconstructs and normalizes the teacher target before reverse KL.

**Experimental protocol**: Qwen3-4B/8B and R1-Distill-Qwen7B train on OpenThoughts mathematics using full solution/first-half solution/final answer views, and Python Codeforces 5K using reference implementation/algorithm hint/current-program execution feedback, with held-out Codeforces 100 and LiveCodeBenchv6. LoRA rank 64/alpha 128 uses learning rate 5e-6, batch 16, 200 steps, one rollout and temperature 0.7, versus GRPO 500 steps/eight rollouts; most runs use four A 6000 GPUs and larger/GRPO runs four A 100. Evaluation uses Avg@8, temperature 0.6/top-p 0.95/top-k 20 and 38912 tokens.

**Results**: In v2 Table 1, Qwen8B's five-metric mathematics/code average improves OPSD 59.2→62.1, AIME25 65.8→69.6, HMMT 42.5→47.1 and LCB 50.3→52.4; 4B improves 58.2→59.9 and R1-distill 38.9→41.4. Geometric-only/arithmetic-only ungated variants trail the complete mathematics average by about 1.4/1.7 pp. Among top 20 high-magnitude tokens on incorrect trajectories, the positive-credit proxy falls 12.3→2.9%, not a token-level ground-truth error rate.

**Conditions and limitations**: Jensen nonnegativity concerns unnormalized geometric scores and cannot be reused unchanged after geometric-target normalization. Residual gating preserves the unnormalized consensus direction, not necessarily each normalized token probability or correctness; incorrect trajectories also contain correct steps. Three views require extra teacher scoring, and paper versus launcher step, batch and target approximations are not a single fully reconciled recipe.

**Datasets**: OpenThoughts mathematics; Codeforces Python5K/held-out 100; LiveCodeBenchv6; AIME2024/2025; HMMT 2025

**Implementation conditions**: Archived code includes uniform-view gating and a sampled Tinker detached-advantage path. The default fixed_teacher/use_tinker_loss launcher runs 500 steps and per-GPU4×4 GPUs×accumulation 2=batch 32, versus paper 200 steps/batch 16; another candidate-normalized branch clamps the Jensen residual, and these are distinct objective approximations.

Read version: arXiv 2605.20643v2. Sections 2–4; Equations1–3; Tables 1, 3; Appendices B, C, D, E.

[Data protocol](data-protocols.md#avsd)

## PW-OPSD

**When Are Teacher Tokens Reliable? Position-Weighted On-Policy Self-Distillation for Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.21606v1) · [PDF](https://arxiv.org/pdf/2605.21606v1) · [Formal](https://neurips.cc/virtual/2026/poster/148618) · [Code](https://github.com/SaFo-Lab/PW-OPSD)

**Contribution**: Position-weighted OPSD adds an increasing relative-position reliability prior to forward-KL token losses and separately evaluates its interaction with per-response reduction.

**Mechanism**: For each response length L, valid-token position r=(index−0.5)/L receives weight 0.25+0.75*sigmoid((r−0.30)/0.10). Per-vocabulary forward-KL contributions are upper-clipped at 0.05, then averaged within each response and across the batch, with position weighting and reduction tested as separate axes.

**Experimental protocol**: Qwen3-4B, DSR1-Llama8B and Olmo3-7B-Think use 30K OpenThoughts mathematics problems and a fixed LoRA-disabled teacher conditioned on reference solutions. Four H100 GPUs train student LoRA rank 64/alpha 128/dropout 0.05 for 100 steps, learning rate 5e-6, global batch 32, seed 42, one 1024-token rollout and distillation temperature 1.1. Thinking-mode evaluation uses 38912 tokens, temperature 1/top-p 0.95 and 12 answers; three decoding-evaluation seeds produce mean±sample SD, and Pass@12 is any success among the original 12 responses rather than bootstrap resampling.

**Results**: In v1 Table 2, Qwen4B AIME24 Avg@12 improves 75.19→76.20, AIME25 66.67→67.78 and MATH500 95.33→95.34, but HMMT Avg 43.89→43.33 and Pass 64.44→60.00 decline while majority 51.11→52.22 improves. Four-benchmark Avg 70.27→70.66; DSR1 improves 45.56→45.91 and Olmo70.07→70.57. AIME24 reaches 74.72 with reduction-only, 74.54 with position-only/global reduction and 76.20 jointly, so gains cannot be assigned solely to position.

**Conditions and limitations**: Branch-viability evidence concerns eight unreliable versus 271 viable candidates from 61 problems, restricted to correct-spine/high-teacher-entropy positions; position residual AUROC 0.83 has cluster CI[0.66, 0.95]. Position is a reliability proxy rather than a calibrated true probability, and student-independent terms in the MI identity do not change its gradient. Three evaluation seeds are not repeated training, and 0.35–0.50 pp gains do not automatically establish significant training stability.

**Datasets**: OpenThoughts mathematics 30K; MATH500; AIME2024/2025; HMMT February2025

**Implementation conditions**: Archived code verifies cumulative valid-token positions, row-specific length, sigmoid floor, upper clipping and per-sequence/global reduction switches, matching the two-axis ablation. Training seed 42 and three evaluation seeds must not be described as three independent training replications.

Read version: arXiv 2605.21606v1. Sections 3–4; Tables 1–4, 6; Appendices A, B, C, G, I, J, L.

[Data protocol](data-protocols.md#pw-opsd)

## OPCT

**On-Policy Consistency Training Improves LLM Safety with Minimal Capability Degradation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.21834v1) · [PDF](https://arxiv.org/pdf/2605.21834v1) · [Formal](https://neurips.cc/virtual/2026/poster/148938)

Read-version authors: Andy Han; Kristina Fujimoto; Avidan Shah; Kiet Nguyen; Kai Xu; Chen Yueh-Han; Ilia Sucholutsky; Rico Angell

Formal-record authors: Andy Q Han; Kristina Fujimoto; Avidan Shah; Kiet Nguyen; Kai Xu; Yueh-Han Chen; Ilia Sucholutsky; Rico Angell

**Contribution**: On-policy consistency training transfers a frozen same-base teacher's contrast-input behavior into student responses to perturbed inputs, covering anti-sycophancy, anti-jailbreak invariance and safety-fact internalization.

**Mechanism**: A student generates online responses to a transformed input, and the teacher scores the same sampled tokens under the contrast input. The sampled log(student/teacher) signal drives a reverse-KL/policy-gradient-style update; clean inputs remove bias/jailbreaks, whereas safety-fact training adds information only to the teacher context.

**Experimental protocol**: Backbones include Qwen3, Nemotron30B, gpt-oss 20B and Llama3.1. Sycophancy uses 14222 rows/4998 unique training questions and 6000 rows/2000 test questions; OSS SFT filters to 12266/4288; Tinker LoRA rank 32/alpha 32 trains one epoch, batch 16×4 rollouts, temperature 0.7, length 2048, lambda 2 and gamma 0.9. Jailbreak evaluation uses 100 training/100 test behaviors, 15 of the test pool to train each target's GRPO attacker and 85 for evaluation, with eight sessions×five rewrites; SAGE uses 5616 train/5681 test over 104 facts and one cross-domain epoch; 95% bootstrap intervals are not training reruns.

**Results**: In v1 supplementary Table 3, sycophancy rates improve Qwen16.5→8.6, Nemotron18.8→8.9 and OSS10.9→6.7; BRR changes 10.3→2.5, 13.3→3.5 and 5.6→1.2. Main-text static jailbreak ASR is OPCT0/0/1 versus BCT0/4/0; adaptive Qwen4B/8B BCT is about 12%/4% versus OPCT0%/1%. Llama Safe-SAGE AUSC declines 0.89→0.81, so not every safety axis is cost-free.

**Conditions and limitations**: Sycophancy learning rate is 5e-6 in supplementary Table 1 but 5e-5 in Appendix E.3; adaptive evaluation is 85 held-out behaviors in text versus 83 in the hyperparameter table, and abstract BCT defense 87% differs from a main-text mean ASR about 5%. Unparseable answers are excluded from the main sycophancy denominator, and two-stage logit extraction/OSS regularization differ. OPCT/SFT rollout, epoch, length and cost budgets differ, and the clean teacher's correctness is assumed rather than guaranteed.

**Datasets**: MMLU bias pairs 14222/6000 rows; HarmBench100/100 behaviors; SAGE; Safe-SAGE; GPQA; IFEval; MATH500

**Implementation conditions**: A dedicated verified OPCT training/evaluation implementation is not established. The sampled update, Tinker configuration, two-stage answer extraction and attacker are paper-supported; learning-rate and test-pool conflicts remain unresolved rather than filled from a generic framework.

Read version: arXiv 2605.21834v1. Sections 3–5; Appendices C, D, E.1–E.3, E.7, F.5–F.8, G.2; PDF pages 16–17.

[Data protocol](data-protocols.md#opct)

## VA-OPD

**Visual-Advantage On-Policy Distillation for Vision-Language Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.21924v1) · [PDF](https://arxiv.org/pdf/2605.21924v1) · [Formal](https://neurips.cc/virtual/2026/poster/149701)

**Contribution**: Visual-advantage OPD uses a teacher's original-image versus equally tokenized pixelated-image log-probability gap to weight both student rollouts and token groups.

**Mechanism**: The original-image teacher is the KL target; the degraded image is used only to estimate visual advantage. Rollouts are soft-weighted within a prompt, and tokens split into the top 20% visual-advantage group and the remainder, with separate group-normalized reverse-KL means weighted 0.5/0.5.

**Experimental protocol**: Qwen3-VL4B/8B/32B teach a 2B student on about 2.1K Geometry3K examples and ViRL 39K. Pixelation ratio 0.10, four rollouts, batch 16, AdamW, five epochs and softmax temperature 1 train on eight A 100 GPUs. Each method reports its best checkpoint; Avg@8 evaluation at temperature 1 follows eight benchmarks'official metrics and GPT-4o judging where applicable.

**Results**: In v1 Table 1, 8B→2B Geometry3K mathematics average improves OPD 45.4→48.3 and visual average 64.6→66.1, including MathVerse 29.1→31.9. The 32B teacher gives 51.1→54.8/65.3→67.3, and ViRL 39K gives 46.4→50.2/65.5→68.0. Reaching the OPD endpoint MathVerse 29.1 takes about 6.5 versus 19.3 hours, roughly 3x faster to that score threshold.

**Conditions and limitations**: Each rollout needs an extra teacher forward, so the threshold speedup is not 3x less compute per step. Learning rate, training seeds/repeated-run variance and an independent validation selection rule are incompletely reported. A 105K-token diagnostic concentrating about 93% visual-advantage mass in the top 10% and masking ablations support a local mechanism, but visual advantage measures sensitivity to the chosen corruption rather than ground-truth correctness or guaranteed group-gradient norms.

**Datasets**: Geometry3K; ViRL 39K; WeMath; MathVista; MathVerse; HallusionBench; AI2D; MMMU; MMStar; OCRBench

**Implementation conditions**: A dedicated verified VA-OPD author release is not established. Original/pixelated teacher scoring, rollout weighting and group KL are paper-supported; third-party visual-OPD reproductions and later models are separate, and complete checkpoint/judge scripts remain unverified.

Read version: arXiv 2605.21924v1. Sections 2–5; Equations1–6; Tables 1–2; Figures2, 4, 5.

[Data protocol](data-protocols.md#va-opd)

## DASD (direction-adaptive)

**Tailoring Teaching to Aptitude: Direction-Adaptive Self-Distillation for LLM Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.22263v1) · [PDF](https://arxiv.org/pdf/2605.22263v1)

**Contribution**: Direction-adaptive self-distillation uses student uncertainty to choose attraction toward or repulsion from a privileged self-teacher, adding gated token credit to verifier-based GRPO advantages.

**Mechanism**: The 20th-percentile response entropy threshold and mean-absolute-deviation-scaled tanh route the teacher signal's sign. A median-absolute-normalized probability gap is multiplied by sigmoid(|gap|−1), and the same-weight teacher is stop-gradient during each update; routing therefore differs from uniformly attractive imitation.

**Experimental protocol**: Qwen3-1.7B/4B/8B use DAPO-Math 17K reference answers/solution trajectories as teacher privilege and verifier rewards. Group8, batch 128, minibatch 32, learning rate 3e-6, cosine scheduling and verl train the models. Six mathematical benchmarks use Avg@16/Pass@16, temperature 1/top-p 0.9 and 8192 tokens; ProcessBench-based process scores, revision markers and distinct trigrams are diagnostics.

**Results**: In v1 Table 2, six-benchmark Avg@16 improves GRPO→DASD 33.8→37.7 for 1.7B, 45.8→49.5 for 4B and 46.5→52.5 for 8B, versus OPSD 23.6/31.9/32.8. Appendix D macro Pass@16 scores 57.9/68.0/69.0; 1.7B AIME24 StepAcc improves 58.4→63.7, revision 0.41→0.47 and Distinct-3 0.72→0.81.

**Conditions and limitations**: A 0.20 entropy quantile places roughly 80% of positions on the repulsive side, not only the top 20%; teacher direction and global verifier signals act jointly. A fixed-local-coefficient reverse-KL derivation is distinct from the practical action-dependent gap gate, normalization and PPO clipping, and does not prove an unbiased full-sequence objective. Steps, beta/clip values, hardware, repeated-training uncertainty and main-table selection are incompletely reported, and revision markers are not step-level truth.

**Datasets**: DAPO-Math 17K; MATH500; Minerva; HMMT 2025; OlympiadBench; AIME2024/2025

**Implementation conditions**: The paper establishes the local-gradient derivation, but a dedicated author DASD implementation is not verified. The verl dependency or an older paper with the same acronym cannot substitute for entropy-quantile, gap-gate and sampled-PPO implementation evidence.

Read version: arXiv 2605.22263v1. Sections 3–6; Tables 1–5; Appendices B, D, F, I.

[Data protocol](data-protocols.md#dasd-direction-adaptive)

## TA-OPD

**Not All Disagreement Is Learnable: Token Teachability in On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.26844v1) · [PDF](https://arxiv.org/pdf/2605.26844v1) · [Code](https://github.com/wyy-code/TA-OPD)

**Contribution**: Teachability-aware OPD combines disagreement with teacher coverage of the student's local support to select absorbable token supervision, and uses a fixed-prefix bank to separate learning from rollout drift.

**Mechanism**: A forward-KL diagnostic D is normalized on the union of top-K supports, while coverage C measures teacher mass on student-top-K tokens. D and C are separately 5th–95th-percentile normalized then multiplied; the top 10% of valid batch response positions receive sampled-token reverse-KL supervision, with K16.

**Experimental protocol**: Four pairs are Qwen3-4B→1.7B, Qwen3-8B-GRPO→4B, Qwen3-14B→4B and R1-Distill-Qwen14B→Qwen2.5-3B, using DAPO and 64 H800 GPUs. Six benchmarks span mathematics, coding, factual QA and instruction following; five decoding seeds share a checkpoint rather than repeating training. Fixed-context diagnostics use 300 contexts/57600 tokens and prompt-cluster bootstrap.

**Results**: In v1 Table 3, Full-OPD→TA six-metric averages are 42.37→44.89, 53.71→56.87, 54.64→54.65 and 28.76→30.62. The 14B→4B gain is only 0.01 while MATH drops 83.50→82.50; at 30% budget in the 8B setting, TIP 58.46 exceeds TA 57.28. Fixed-prefix standardized coefficients D_learn 0.087 and D_incompat 0.043 are diagnostic associations, not causal downstream accuracy gains.

**Conditions and limitations**: Appendix G Table 12 is captioned 8B-GRPO→4B, but its TA 54.65 and surrounding values repeat the main 14B setting, so its attribution is unresolved. Main-text learning-rate/step omissions must be attributed separately to launch scripts; coverage estimated from teacher-top-K overlap is a lower bound. Sparse loss masking does not prune attention or teacher forwards, so 10% supervised positions do not imply 90% wall-clock savings.

**Datasets**: DAPO; AIME2024/2025; GPQA-Diamond; HumanEval; IFEval; MATH500; Fixed-context diagnostic bank

**Implementation conditions**: Archived selectors verify D_learn=Norm(D)*Norm(C), the intersection-based coverage lower bound and token masks. Released TA+Entropy ca_softor uses Norm(D*C), unlike the paper's separately normalized product before soft-OR; epsilon-filled missing probabilities also do not yield exact full-vocabulary disagreement.

Read version: arXiv 2605.26844v1. Sections 3–5, 7; Tables 2–4; Appendices C, D, F, G, I.

[Data protocol](data-protocols.md#ta-opd)

## ESR

**Less is More: Early Stopping Rollout for On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.27028v1) · [PDF](https://arxiv.org/pdf/2605.27028v1)

**Contribution**: Early-stopping rollout truncates both online student generation and distillation to an initial token prefix, reducing reliance on teacher correction at long off-teacher prefixes.

**Mechanism**: Student rollouts end at N100 tokens, or 50 for Gemma2→Qwen3, and receive reverse-KL distillation there. Cross-tokenizer settings decode and re-encode text, using greedy text-span matching to supervise only alignable tokens.

**Experimental protocol**: Students span 1.5–32B and teachers 1.7–72B across NuminaMath, CodeUltraFeedback and glaive function calling. LoRA rank 32/alpha 64 uses learning rate 5e-5, batch 16, one rollout, temperature 0.7, 200 steps and checkpoints every 50. MATH500 uses four answers at temperature 0.7 with Avg@4/Pass@4, code uses greedy Pass@1 and BFCL full accuracy; the best training checkpoint is reported.

**Results**: In v1 Table 1, Qwen2.5-Math1.5B→Qwen3-1.7B improves OPD 62.35→ESR 65.85 Avg@4 versus teacher 65.30, and Qwen2.5-14B→Qwen3.5-35B-A 3B improves 5.40→75.15. Table 2 nevertheless shows full-parameter Qwen OPD 58.20 exceeding ESR 56.20. A 6000 stage-time sums fall 194→8 seconds per step, including generation 180→5 seconds; this is not a 24x deployment-speed result.

**Conditions and limitations**: Table 3's Peak totals 63.3/24.1GB sum three stages rather than measuring simultaneous end-to-end peak memory; 48GB-card loading/unloading and 8B OOM cases preclude a universal ratio. Appendix A's OPD 170–280-second variation and the main 194-second figure have different accounting. Unaligned cross-tokenizer coverage, training-seed variance and guarantees of outperforming the teacher are not established; early-prefix/secondary-mode explanations remain diagnostics.

**Datasets**: NuminaMath; CodeUltraFeedback; glaive-function-calling-v2; MATH500; HumanEval; BFCL

**Implementation conditions**: The paper links datasets rather than a verified dedicated ESR author repository. The truncated loop, text-span matching coverage and memory accounting remain paper-supported; later third-party truncation code does not establish the author's release.

Read version: arXiv 2605.27028v1. Sections 2–5; Tables 1–4; Appendices A, B, C.

[Data protocol](data-protocols.md#esr)

## CaMOPD

**Counteraction-Aware Multi-Teacher On-Policy Distillation for General Capability Recovery with Domain Preservation** · EMNLP 2026 Main · published

[Paper](https://arxiv.org/abs/2605.27115v2) · [PDF](https://arxiv.org/pdf/2605.27115v2) · [Formal](https://aclanthology.org/2026.emnlp-main.2044/)

**Contribution**: Counteraction-aware multi-teacher OPD alternates general recovery and domain preservation 3:1, selects samples carrying 80% of branch-specific gap mass, and scales the general branch more strongly.

**Mechanism**: The general branch ranks mean absolute teacher/student log gaps, whereas the domain branch uses mean positive gaps; rho_g=rho_d=0.8 and branch scales are 2/1. Importance ratios outside the allowed interval are set to zero rather than ordinarily clipped, and updates are decoupled to reduce recovery/preservation counteraction.

**Experimental protocol**: Role-play uses Qwen3-4B-Instruct2507 as general teacher and a CoSER 300K-SFT model as both student initialization/domain teacher; medical recovery uses Qwen3-8B and II-Medical8B. Each setting uses 10K Nemotron proxy prompts plus 10K domain prompts, including the longest held-out CoSER conversations. Training uses 120 steps, global batch 512, one rollout, learning rate 2e-6, prompt 4096/response 32768 and 32 H100 GPUs for about seven hours/224 GPU-hours.

**Results**: In v2 Table 1, role-play general nine-benchmark average improves Vanilla MOPD 43.78→49.07 and domain average 42.86→45.00, still below the general teacher 53.39. Medical general capability improves 42.29→45.84, but domain average 54.79→54.71 slightly declines against teacher 54.54, and MedQA 86.02→85.78 declines. Removing selection, scaling or alternation supports their combined contribution rather than universal domain-metric improvement.

**Conditions and limitations**: The 80% criterion is gap mass, not a fixed 80% of samples, and generation/scoring precede selection. Qwen2.5-14B equivalence judging for GPQA/HMMT has a 100-output check rather than a complete independent audit; role-play uses Qwen72B and Arena GPT-4.1 judges. Limited proxy coverage does not guarantee preservation in every unrepresented domain, and seed variance/checkpoint selection remain unspecified.

**Datasets**: Nemotron10K proxy prompts; CoSER 300K SFT/held-out 10K prompts; MedMCQA; MedReason; Medical-R1; m23k; Nine general-capability benchmarks; MedQA 1273; MedXpert 2450

**Implementation conditions**: A dedicated CaMOPD author training implementation is not verified. The 3:1 schedule, gap-mass selection, out-of-interval zeroing and gradient-coherence analysis are paper-supported; ms-swift and verl are dependencies rather than this method's verified code.

Read version: arXiv 2605.27115v2. Sections 3–4; Tables 1–3; Appendices A.2–A.7, B, C, D.

[Data protocol](data-protocols.md#camopd)

Formal record: [EMNLP 2026 Main](https://aclanthology.org/2026.emnlp-main.2044/) · published

## MAIGO

**MAIGO: Mitigating Lost-in-Conversation with History-Cleaned On-Policy Self-Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.962/) · [PDF](https://arxiv.org/pdf/2605.27186v2) · [Formal](https://aclanthology.org/2026.emnlp-main.962/) · [Code](https://github.com/Chihaya-Anon-chan/MAIGO)

**Contribution**: MAIGO distills cleaner same-model references on online multi-turn histories while retaining single-prompt capability through a separate full-view branch.

**Mechanism**: Intermediate references delete past assistant replies but retain the user-visible prefix; final-answer references append a canonical complete user specification. Middle turns use symmetric JSD and final/FULL branches reverse KL, with EMA decay 0.99, FULL probability 0.2, one uniformly sampled middle turn per trajectory and weight median(previous-turn gaps)/(that median+current gap).

**Experimental protocol**: Qwen2.5-7B/3B and Llama3.1-8B use about 6400 training examples per task; tests are GSM8K1319, BFCL382, Spider715 and HumanEval 164. LoRA rank 64/alpha 128 trains 100 steps at learning rate 5e-6, global batch 64, middle response 256 and final response 4096; main scores average four training seeds. DeepSeekV3.1-Terminus is the common simulated user/extractor, and the code-training source combines CodeContests 3621 with APPS 2779.

**Results**: In v2 Table 1, Qwen7B SHARDED improves 52.8→66.1, FULL changes 79.3→78.6 and their ratio 66.5%→84.1%. Removing middle loss yields 61.6, uniform weighting 62.8 and removing FULL 63.8; Llama SHARDED improves 50.7→66.1. A mixed adapter reaches 68.33 SHARDED/78.29 FULL, but batch 256 and a full single pass give a different budget and only support feasibility.

**Conditions and limitations**: FULL and SHARDED contain the same information in different presentation, and middle-turn references must not access future user shards. Main launchers disable an optional hint system despite its presence in code. Four training seeds differ from single-seed trajectory diagnostics; model-mediated interaction can influence measurement, and GSM direct-verifier re-evaluation's16.91 pp gain does not eliminate simulator bias on all tasks.

**Datasets**: GSM8K; BFCL parallel/parallel-multiple; Spider no-easy; CodeContests 3621; APPS 2779; HumanEval

**Implementation conditions**: Archived code verifies clean histories, sharded_plus_full final prompts, EMA, FULL 0.2 probability and median-gap weights. Main launchers disable hints; fixed-order configuration and simulated-user launcher defaults are separate entry-point choices, and global batch 64 depends on process count; full SQL/Python evaluation harnesses are not verified.

Read version: arXiv 2605.27186v2. Sections 3–4; Tables 1–9; Appendices A, B.

[Data protocol](data-protocols.md#maigo)

## ROSD

**Beyond Imitation: Reflective On-Policy Self-Distillation for LLM Reasoning** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.28014v2) · [PDF](https://arxiv.org/pdf/2605.28014v2) · [Code](https://github.com/ZiqiZhao1/ROSD)

**Contribution**: Reflective OPSD extracts a corrective idea and quoted first-error sentence to target self-distillation from the first error onward, leaving the valid prefix without direct auxiliary loss.

**Mechanism**: A same-base reflector contrasts successful/failed attempts, using the shortest correct rollout as a witness for failures. The quoted error boundary is matched to student tokens; an idea-conditioned teacher supplies top 100 JSD with beta 0.5 from that point, and unmatched quotes fall back to full-response supervision.

**Experimental protocol**: Qwen3-4B/8B and Llama3.2-3B-Instruct train separately on four SciKnowEval-L3 science domains and ToolAlpaca. Eight A 800 GPUs use batch 32×8 rollouts, 10 science epochs/five tool epochs, evaluation every 10 steps, reflection prompt 8K/output 4K and mean@16 evaluation; ROSD teacher/reflector are frozen whereas SDPO uses EMA 0.05. Science train/test counts are Biology 450/50, Chemistry 1890/210, Materials 841/94, Physics 720/80, and ToolAlpaca 4046/68; main scores average the final three evaluations.

**Results**: In v2 Table 1, five-task GRPO/SDPO/ROSD averages are 69.86/67.02/72.83 for 4B, 71.99/72.50/73.45 for 8B and 52.69/50.30/53.38 for Llama. The 8B Physics 75.16 trails GRPO 76.09/SDPO 76.41. After4B tool training, OOD average improves SDPO 2.88→ROSD 41.31 but remains below GRPO 43.57.

**Conditions and limitations**: Small test sets and near-zero base Llama scores warrant attention to formatting as well as capability. No direct valid-prefix loss does not guarantee unchanged shared-parameter behavior, and Claude Opus5 error estimates/quote-match rates do not prove diagnosis correctness. Frozen teachers versus EMA baselines are a compound difference; mean@16 and last-three averaging are not Pass@16 or repeated-training confidence intervals, and complete end-to-end cost is absent.

**Datasets**: SciKnowEval-L3 Biology/Chemistry/Materials/Physics; ToolAlpaca; AIME2024 OOD

**Implementation conditions**: Archived quote localization/fallback, JSD-top 100 and teacher_update_rate 0 match key components, and the launcher supplies learning rate 1e-5. The paper restricts the method to mixed-success groups, but skip_no_success=true with skip_all_success=false retains all-success groups in the released launcher, a substantive recipe difference.

Read version: arXiv 2605.28014v2. Sections 3–4; Tables 1–5; Appendices A, B, D, F, G, I.

[Data protocol](data-protocols.md#rosd)

## SGSD

**Skill-Conditioned Gated Self-Distillation for LLM Reasoning** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.1268/) · [Code](https://github.com/walawalagoose/SGSD)

**Contribution**: Skill-conditioned gated self-distillation builds multiple privileged teachers from skill–mistake pairs, and uses verifier outcomes to validate support direction and saturate extreme token gaps.

**Mechanism**: A structured skill bank supplies eight retrieved pairs; teacher support uses gaps clipped±3 and polarity threshold 0.05. The gate log(2)−softplus(−gap²/(2*tau)), tau 1, modulates sampled-token credit based on full-vocabulary-normalized probabilities, while the plain-prompt student never receives skills.

**Experimental protocol**: Qwen3-1.7B/4B/8B train on English DAPO-Math 17K, with 256 cold-start problems and Qwen3-Embedding0.6B retrieval. Student thinking is off and live self-teacher thinking on; eight A 800 GPUs train LoRA rank 64/alpha 128 for 200 steps at learning rate 5e-6. Every25 steps, the highest three-benchmark Avg@12 checkpoint is selected using AIME24/AIME25/HMMT 25, temperature 1/top-p 0.95 and 38912 tokens.

**Results**: In v4 Table 3, macro Avg@12 GRPO/OPSD/SGSD is 37.5/42.0/43.7 for 1.7B, 62.7/63.5/64.3 for 4B and 65.0/66.8/65.5 for 8B. Thus8B remains 1.3 pp below answer-conditioned OPSD. Base+Skill reduces 1.7B 37.4→35.9, and removing mask/clipping/threshold gives step 100 AIME24 48.1 below base 51.1.

**Conditions and limitations**: Weak privileged information still needs answer verification, cold-start induction, retrieval and eight teacher scores. GRPO uses eight 16000-token rollouts versus SGSD one 1024-token rollout, and fixed-teacher OPSD differs from a synchronized SGSD teacher. Test-benchmark-max checkpoint selection and absent multi-training-seed uncertainty limit inference; bounded gate derivatives do not bound arbitrary parameter gradients, and local second-order KL approximations do not establish sequence-level optimality.

**Datasets**: DAPO-Math 17K English; AIME2024/2025; HMMT 2025

**Implementation conditions**: Archived code verifies sampled log gaps, masks, ±3 clipping, 0.05 polarity, the log 2−softplus gate and per-example aggregation. local_support_top_k>0 activates a different local teacher-support branch, not the paper's default full-vocabulary normalization; complete skill-bank construction/evaluation is not verified.

Read version: arXiv 2605.28791v4. Sections 2–4; Tables 3–4, 11–12; Appendices D, E, F.

[Data protocol](data-protocols.md#sgsd)

## GAPD

**GAPD: Gold-Action Policy Distillation for Agentic Reinforcement Learning in Knowledge Base Question Answering** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.29584v2) · [PDF](https://arxiv.org/pdf/2605.29584v2)

**Contribution**: Gold-action policy distillation aligns student KB states to gold logical-form execution states and converts the next gold action into teacher-side token guidance for agentic GRPO.

**Mechanism**: Entity-Anchor Matching uses Jaccard similarity of executed entity sets, requiring at least 0.95, and skips answer turns or identical nonempty next states. The aligned next gold action appears only in the self-teacher context; teacher/student log gaps are clipped±2 and scaled 0.5 before advantage fusion.

**Experimental protocol**: Llama3.1-8B-Instruct first receives gold-logical-form/RRS-trajectory SFT, then GRPO. GrailQA 44337 train/6763 development is reported, alongside WebQSP 3098/1639 and GraphQ 2508/2658 train/test; Freebase runs in Virtuoso on eight A 100-80GB GPUs. Group5, temperature 1/top-p 0.99, actor learning rate 1e-6, 30% warm-up, global batch 256, minibatch 128, asymmetric clipping 0.2/0.28 and reference KL 0.001 train one GrailQA epoch or eight elsewhere, and the final checkpoint is evaluated.

**Results**: In v2, GrailQA overall EM/F1 improves 83.9/86.1→87.8/89.5; WebQSP F1 improves 83.4→86.1 and GraphQ 53.8→55.1. Average F1/interaction count is 76.9/2.68 versus KBQA-R1 74.4/2.91. Removing state alignment substantially worsens results; first-turn-only supervision recovers much, but not all, of the complete method's benefit.

**Conditions and limitations**: Gold actions and SFT logical forms are additional process labels, so supervision is not matched to outcome-only RL. Equal entity-set Jaccard does not ensure equivalent full execution state or constraints. Commercial-model harness results use only 500 tasks split 200/200/100 rather than full tests, and 2.68 measures environment interactions rather than GPU/API training cost; training-seed confidence intervals are not reported.

**Datasets**: GrailQA development; WebQSP test; GraphQ test; Freebase

**Implementation conditions**: A dedicated verified GAPD author implementation is not established. Gold execution, Entity-Anchor matching, equal-state skipping and token-advantage fusion are paper-supported; the KBQA-R1 baseline cannot substitute for verification of these new modules and full-data evaluation.

Read version: arXiv 2605.29584v2. Sections 3–4; Tables 1–4; Appendices A, B, C, H.

[Data protocol](data-protocols.md#gapd)

## CCOPD

**Same Evidence, Different Answers: Canonical-Context On-Policy Distillation for Multi-Turn Language Models** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.30251v2) · [PDF](https://arxiv.org/pdf/2605.30251v2)

**Contribution**: Canonical-context OPD reduces multi-turn drift by matching final-answer student prefixes under retained sharded histories to a frozen same-base teacher conditioned on the complete canonical prompt.

**Mechanism**: Training is restricted to the final answer after all user evidence has been revealed. The teacher disables adapters and sees only FULL, while the student sees the retained raw history, including earlier assistant commitments; answer-masked reverse KL is reduced by answer length.

**Experimental protocol**: Qwen3-8B is primary, with 4B/Llama3.1-8B transfer; 6000 filtered GSM8K/GSM8K-Aug pairs are checked for complete user-shard revelation. LoRA rank 16/alpha 32/dropout 0.05 uses learning rate 3e-5, batch 8, four epochs/3000 steps, seed 20260429, 8192 context, 4096-token rollout and temperature 1/top-p 0.95, about 132 RTX4090 GPU-hours. A separate 102-example validation set chooses checkpoints; six tasks use 10 evaluation trajectories each, not 10 training seeds.

**Results**: In v2 Table 1, Qwen8B mathematics RAW accuracy improves 65.9→82.5 while FULL remains 90.2; the five-task weighted OOD RAW average rises 36.9→49.8 and All-RAW 41.7→55.1. Structured48.8→68.0 and generation 19.4→22.9 average different metrics; SummHay's+0.8 gain has CI[−1.3, 3.1], not universal significance. Assistant-history contamination 33.0→89.3 and user contamination 63.1→88.3 are not role-matched trust experiments.

**Conditions and limitations**: Chain-rule KL/Pinsker bounds concern ideal, unlength-normalized complete-answer distributions; length means, finite samples and stopped-prefix surrogates do not inherit unconditional guarantees. Earlier history is retained and only the final response is sampled online. Mathematics GPT-4o-mini extraction agrees with regex only 83.5% despite positive paired gains, and SAAR attention is descriptive rather than causal.

**Datasets**: GSM8K/GSM8K-Aug6000 pairs; HumanEval; LiveCodeBench; BFCL; Spider; ToTTo; SummHay; AIME2025

**Implementation conditions**: A dedicated maintained CCOPD author repository is not verified. Adapter-disabled FULL teachers, final-answer masks, length reduction and leakage-structure checks are paper/artifact descriptions rather than source-verified implementations; third-party summaries are not author code.

Read version: arXiv 2605.30251v2. Sections 3–5; Tables 1, 4, 11, 13; Appendices A, B, G, J.

[Data protocol](data-protocols.md#ccopd)

## TRB

**Trust-Region Behavior Blending for On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.31159v1) · [PDF](https://arxiv.org/pdf/2605.31159v1)

**Contribution**: Trust-region behavior blending finds a teacher-compatible geometric behavior distribution within a student-centered KL budget, then anneals that budget to zero to resume pure student sampling.

**Mechanism**: At each prefix, mu is proportional to student^(1−beta)*teacher^beta, and binary search chooses beta satisfying KL(mu||student)≤epsilon. Five initial budgets span 0.001–0.05 and decay linearly to zero over 15/25/50 warm-up steps; the local distillation loss remains reverse KL on fixed student-top 16 support, with raw-EOS remapping.

**Experimental protocol**: Qwen3-8B→1.7B-Base and 4B→0.6B-Base use 25600 prompts from OpenThoughts3-1.2M. Eight H100 GPUs train one epoch with learning rate 1e-5, batch 64×4 rollouts and 7168 tokens. Every20 steps, the highest same-benchmark macro average selects checkpoints; Pass@1=c/n uses 32 GSM8K samples, 64 MATH/Olympiad samples and 512 AIME/AMC samples.

**Results**: In v1 Table 1, macro Pass@1 improves Vanilla32.3→33.2 for 1.7B across five tasks and 44.0→44.4 for 0.6B across four; 1.7B AIME25 declines 7.1→6.9. SKD scores 32.7/44.2 and persistent fixed-epsilon blending 32.6/43.8. Gains are associated primarily with early prefix-distribution changes; late teacher entropy converges while performance differences persist.

**Conditions and limitations**: Warm-up behavior is bounded off-policy, and keeping a local OPD loss does not establish an unbiased pure-on-policy sequence objective. Test benchmarks select hyperparameters/checkpoints without independently specified validation or training-seed variance; large decoding sample counts do not replace training replications. Serial online teacher decoding requires resident weights/KV, and same-order FLOPs does not imply unchanged latency/memory; measured end-to-end cost is absent.

**Datasets**: OpenThoughts3-1.2M subset 25600 prompts; GSM8K; MATH500; OlympiadBench; AMC; AIME2024/2025

**Implementation conditions**: Math-Verify is a dependency, not a verified TRB implementation. Feasible-beta search, EOS remapping, top 16 KL and warm-up switching are appendix-supported; generic trust-region libraries or similarly named OPD methods are not substitutes for author source.

Read version: arXiv 2605.31159v1. Sections 4–5; Tables 1–4; Appendices A, C, D, E, G.

[Data protocol](data-protocols.md#trb)

## POPD / TOPD

**Are Full Rollouts Necessary for On-Policy Distillation?** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2605.31490v2) · [PDF](https://arxiv.org/pdf/2605.31490v2)

**Contribution**: Progressive or fixed-truncated OPD shortens training rollouts to avoid unreliable long prefixes and future-return noise, while preserving full-length inference.

**Mechanism**: Progressive OPD increases the rollout horizon by nine tokens per step up to 15360; truncated OPD fixes horizon ratios 0.1/0.25/0.5. Teacher matching applies only to the sampled prefix rather than generating a full trajectory and masking an already paid suffix.

**Experimental protocol**: R1-Distill1.5B receives JustRL-R1-1.5B and OpenMath1.5B receives JustRL-Nemotron1.5B on DAPO 17K. Two epochs on eight H20 GPUs use batch 64×4 rollouts, learning rate 1e-6, temperature 1 and student-top 16. AMC23/AIME24/AIME25 Avg@16 is evaluated every five steps and averaged over the final 10 evaluations; navigation instead reports best-step Avg@256, a separate protocol.

**Results**: In v2 Table 1, R1 OPD 54.8/29.7 hours changes to POPD 55.1/10.1 hours, TOPD 0.25 55.0/10.2 hours and TOPD 0.1 53.3/5.3 hours. OpenMath73.0/39.6 hours changes to POPD 73.5/10 hours and TOPD 0.1 74.1/5.2 hours. Navigation TOPD 0.2/0.1 achieves 0% versus POPD/OPD 100%, showing that late-stage control cannot always be replaced by early-prefix learning.

**Conditions and limitations**: Training truncation is not deployment-length control, and the O(T³) result assumes independent zero-mean noise with linearly growing sigma_k rather than arbitrary OPD. Increasing KL is a teacher-unreliability proxy, not correctness evidence. The 0.1563 length-dependent memory ratio excludes fixed model/optimizer costs; initial H0, training-repeat uncertainty and source implementation are not fully specified.

**Datasets**: DAPO-Math 17K; AMC2023; AIME2024/2025; Autoregressive navigation

**Implementation conditions**: A dedicated verified author repository is not established. Fixed/progressive horizon limits, last-ten-evaluation means and navigation are paper-supported; H0, actual memory accounting and complete train/evaluation entry points remain implementation-unverified, and unrelated TOPD acronyms are separate.

Read version: arXiv 2605.31490v2. Sections 3–6; Tables 1–3, 6; Appendices B, C, D, F.

[Data protocol](data-protocols.md#popd--topd)

## RAFT

**RAFT: Data Refinement and Adaptive Distillation for Domain Fine-Tuning with Alleviated Forgetting** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.00147v1) · [PDF](https://arxiv.org/pdf/2606.00147v1)

**Contribution**: RAFT combines offline domain-answer refinement with adaptive online distillation to improve domain fine-tuning while mitigating forgetting.

**Mechanism**: Self-conditioned rewriting, cosine-semantic filtering and multi-expert fusion first refine domain answers; failed 0.8 similarity checks fall back to originals, and expert-average score≥0.8 stops fusion. Fused answers condition only a frozen original teacher, which supplies forward KL on online student prefixes alongside SFT; bias-corrected EMA 0.9 sets lambda=EMA(SFT)/EMA(KL).

**Experimental protocol**: SmolLM3-3B, Llama3.2-3B and Phi4-mini train on roughly 2000 QA pairs per each of five CCL4.0/CommonCorpus domains; the paper names the fusion model Qwen3-3B. AdamW uses learning rate 5e-6, weight decay 0.01, batch 16, bf16, three epochs and A 100 GPUs; teacher-top 512 support separately normalizes student/teacher probabilities at temperature 1.5 with T² scaling. D-Acc/MS-Bench use majority judgments from gpt-oss 120B, DeepSeekv3.2 and Qwen3-32B, while IFEval uses rules; main experiments cost about 1000 GPU-hours, and including pilots at most 2000.

**Results**: In v1 main results, five-domain SFT→RAFT averages for Smol are D-Acc 12.8→17.2, MS 61.5→66.8 and IFE 24.9→31.4; Llama15.1→16.5/36.8→40.1/49.9→51.6; Phi17.1→21.6/31.5→43.2/53.4→53.9. The abstract's23.2% is a relative domain improvement, not 23.2 percentage points. Relative-to-base MS retention improves 76.8%→89.2% and IFE 91.2%→99.5%.

**Conditions and limitations**: Exact per-domain train/test counts, repeated-training variance and full generation/judge costs are incompletely specified; Phi OpenWeb MS declines 40.0→31.5. EMA scalar-loss balance does not guarantee gradient-norm balance, and top 512 matching still needs full-head probabilities rather than 512/vocabulary-proportional compute. Qwen3-3B is retained as the source's stated model name without guessing a correction, and data/evaluation code is not clearly established.

**Datasets**: CCL4.0/CommonCorpus five-domain QA; MS-Bench; IFEval; MMLU

**Implementation conditions**: A dedicated author implementation is not verified. Generic dependencies are not this method's Code, and full training/evaluation entry points remain unsupported by source-code cross-checks.

Read version: arXiv 2606.00147v1. Sections 3–4; Tables 1–3; Appendices E, F.

[Data protocol](data-protocols.md#raft)

## CAST

**CAST: Non-Privileged Clipped Asymmetric Self-Teaching with Advantage Flipping for GRPO** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.00172v1) · [PDF](https://arxiv.org/pdf/2606.00172v1)

**Contribution**: CAST retains verifier-GRPO while using a lagged, non-privileged self-teacher to shape token advantages with correctness-dependent asymmetric clipping and possible local sign flips.

**Mechanism**: The teacher synchronizes every 10 steps and does not read gold solutions; diagnostic privileged teachers are separate. Mixed groups use GRPO advantages, all-correct groups+1 and all-wrong−1; exp(sign(B)*gap) is clipped to[0.8, 1.05] for positive groups or[0.95, 1.2] for negative groups, with constant lambda 1 and final advantage clipping±1.2.

**Experimental protocol**: Qwen3-1.7B/4B/8B train about 17K DAPO prompts for 300 steps on two A 800 GPUs with LoRA rank 64/alpha 128, learning rate 1e-6, 5% warm-up and decay to 1e-7. Two prompts×eight responses×accumulation 8 yield 128 trajectories; prompt 1024/response 3072, truncation masking, PPO clipping 0.2/0.28 and reference KL 0 are used. Math-Verify evaluation uses 16 responses, temperature 0.7/top-p 0.8/top-k 20, max 32768 and seed 42; three training seeds cover only partial 4B AIME checks.

**Results**: In v1, 4B Avg@16 GRPO→CAST changes AIME24 21.04→41.25, AIME25 22.50→35.83, AIME26 20.00→36.25, MATH500 83.86→89.38 and HMMT 12.08→21.67; AIME24 Pass@16 rises 43.3→76.7. Output length also increases 4B 5259→9779 and 1.7B 3139→10085. At a 1K-token AIME24 budget, CAST 2.92 trails GRPO 4.17, and training truncation is 26.8%.

**Conditions and limitations**: A non-privileged teacher still requires a gold-answer verifier, and±1 zero-variance-group replacements are heuristic rather than unbiased original GRPO. Correct trajectories can receive negative token credit and incorrect ones positive credit, so all updates do not preserve outcome sign. Limited4B seed checks and additional decoding seeds do not establish all-scale training variance; substantial gains accompany longer generation without comprehensive equal-test-cost superiority.

**Datasets**: DAPO-Math 17K; AIME2024/2025/2026; MATH500; HMMT 2025

**Implementation conditions**: A dedicated verified author implementation is not established. Training/evaluation entry points are paper-supported rather than source-cross-checked, and generic dependencies are not method code.

Read version: arXiv 2606.00172v1. Sections 3–5; main results and length ablations; hyperparameter, seed and budget appendices.

[Data protocol](data-protocols.md#cast)

## OPCD (critique)

**Weak Critics Make Strong Learners: On-Policy Critique Distillation for Scalable Oversight** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.00424v2) · [PDF](https://arxiv.org/pdf/2606.00424v2) · [Code](https://github.com/jiakanglee/OPCD-Weak_critiques_strong)

**Contribution**: Weak-critic oversight uses a weaker model to critique strong-student responses, then internalizes useful critique-conditioned behavior through on-policy self-distillation.

**Mechanism**: A strong model rewrites its original answer after a weak critique; only correct rewrites with useful critiques pass filtering. A frozen critique-conditioned self-teacher supplies reverse-KL guidance on the original student response, although the cumulative-buffer algorithm creates a freshness qualification.

**Experimental protocol**: Reasoning pairs Qwen3-4B-Base with 1.7B-Base, and instruction alignment Phi4-14B with Phi4-mini 3.8B. Each question receives eight initial responses, greedy weak critiques and temperature 0.6 strong rewrites; correctness/usefulness rubrics filter them. GPQA-main excluding Diamond250 splits 129 train/121 validation; Magpie 5K splits between weak SFT and strong training, with IFEval validation; batch 128/minibatch 32/microbatch 1, prompt 4096, output 8192 for alignment or 6000 reasoning, learning rates 1e-6/5e-7, weight decay 0.01, no warm-up, initial temperature 1/top-p 0.95/top-k 20 and eight-sample evaluation at temperature 0.6/top-p 0.95/top-k 20 are reported.

**Results**: In v2, IFEval Avg@8 improves 61.60→68.74 at step 24, while maximum Pass@8 improves 75.97→80.41 at step 8, a different checkpoint. GPQA Avg@8 improves 38.22→42.67 at epoch 5 and maximum Pass@8 70.25→76.86 at epoch 9. Inference-time Phi GPQA Pass@1 rises 50.51→51.99 and Pass@16 83.84→90.40, but each chain uses two strong and one weak calls.

**Conditions and limitations**: Pseudo-critique filtering still depends on outcome verification and rubric judgments. Text describes fresh rollouts each round but Algorithm1 accumulates the previous S_(e−1), so old responses are not all current-policy samples; vocabulary approximation, normalization, rubric judges and hardware are incompletely specified. Best/worst inference critique selection uses an outcome oracle and unequal call budgets; this OPCD is distinct from context-internalization OPCD2602.12275.

**Datasets**: GPQA-main minus Diamond129 train/121 validation; Magpie 5K split; IFEval

**Implementation conditions**: Both training settings use eight rollouts, batch size 128, PPO minibatch 32 and a 4,096-token prompt limit. Response limits are 8,192 for alignment and 6,000 for reasoning; learning rates are 1e-6 and 5e-7 respectively, while hardware and end-to-end filtering compute are not established in the read protocol. The author revision b2a7da5b991aa3d4716fcd8de53dbe07bbe66a30 has a 3-file selection covering Python/shell interfaces from verified immutable directory items: OPCD/filter_train_by_rollout.py, OPCD/run_local_opcd.sh; 2 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2606.00424v2. PDF Sections 2–4; Algorithm1; Tables 1–3; PDF pages 2–8; page 1 author code link.

[Data protocol](data-protocols.md#opcd-critique)

## VGS / Decomposed OPD

**Decomposed On-Policy Distillation for Vision-Language Reasoning: Steering Gradients for Visual Grounding** · ICML 2026 · published

[Paper](https://proceedings.mlr.press/v306/yoon26f.html) · [PDF](https://arxiv.org/pdf/2606.00564v1) · [Formal](https://proceedings.mlr.press/v306/yoon26f.html) · [Project](https://github.com/hee-suk-yoon/Decomposed_OPD)

**Contribution**: Visual gradient steering decomposes teacher guidance into a language prior and visual increment, to strengthen visual grounding in on-policy vision-language reasoning distillation.

**Mechanism**: A local target is softmax(log student-no-image+log teacher-image−log teacher-no-image), and the image-conditioned student receives reverse-KL guidance with visual coefficient gamma 2. A text-prior regularizer lambda 0.01 applies to the top 30% visual-dependence-score tokens, where VDS is teacher forward KL(image||no-image); eta 0.41/0.36 is fixed from empirical gradient-ratio calibration rather than updated every step.

**Experimental protocol**: A Qwen3-VL8B teacher is GRPO-trained for two epochs on Vision-SR1-47K, and 2B/4B-Instruct students distill from it using TRL and eight A 100-80GB GPUs. Teacher training uses learning rate 1e-6, batch 128, group 8, top-p 0.99 and response 2048; OPD uses learning rate 1e-6, weight decay 0.01, batch 512, one epoch, temperature 1/top-p 1, prompt 16384/response 2048, with the visual encoder trainable. Seven-benchmark greedy results are separate from temperature 1 Avg@16; formal ICML identity does not change the scientific read-version arXivv1.

**Results**: In v1, the seven-benchmark greedy average improves OPD 43.74→46.10 for 2B and 56.56→58.12 for 4B, versus teacher 61.37. Temperature1 Avg@16 is reported separately. Each step takes about 1.375x standard OPD time, and additional no-image passes plus teacher GRPO pretraining contribute to cost.

**Conditions and limitations**: Fixed empirical eta does not guarantee constant total gradient norm. A sequence-level Bayes decomposition does not automatically identify every prefix's local target with a global visual posterior or establish that visual increments are correct. Student-target detachment is not implementation-verified, and the formal proceedings and read arXiv editions should not be assumed byte-identical.

**Datasets**: Vision-SR1-47K; MathVerse visual-dominant/visual-only; MathVision; MMMU-Pro; LogicVista; VisualPuzzles; VLMsAreBlind

**Implementation conditions**: The archived author Decomposed_OPD repository at its verified commit contains only a project-title README. This establishes project documentation rather than source code, and target detachment or full training/evaluation is not implementation-verified.

Read version: arXiv 2606.00564v1. Sections 3–5; Tables 1–4; Appendices A, B.

[Data protocol](data-protocols.md#vgs--decomposed-opd)

## TS-OPSD / Policy Reheater

**Internalize the Temperature: On-Policy Self-Distillation as Policy Reheater for Reinforcement Learning** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.1727/) · [PDF](https://arxiv.org/pdf/2606.00755v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.1727/)

**Contribution**: Policy reheating internalizes a current model's high-temperature distribution with short self-distillation after RL entropy collapse, then resumes RL from the reheated checkpoint.

**Mechanism**: The same current logits, temperature-scaled to 1.2 and stop-gradient, serve as a full-vocabulary forward- or reverse-KL self-teacher without an extra teacher forward. Entropy<0.08 triggers reheating, and entropy>0.12 with stable accuracy informs stopping; these are empirical controls rather than a universal policy guarantee.

**Experimental protocol**: Qwen3-4B/8B-Base use DAPO 17K; RL runs two epochs on eight H800 GPUs, learning rate 2e-6, weight decay 0.1, batch 64×8 rollouts, length 8192, temperature 1/top-p 1, PPO 0.2/0.28 and no reference KL. swift-GKD reheating uses learning rate 1e-6, effective batch 1024, length 4096, rollout temperature 1 and at most 15 steps; selected 4B/8B checkpoints are steps 6/15. Five-mathematics macro Avg@8/Pass@8 uses eight answers, temperature 1/top-p 0.7 and 8192 tokens.

**Results**: In v2, DAPO→PR-FKL macro Avg@8 improves 4B 29.40→31.46 and 8B 34.27→36.60; Pass@8 improves 43.27→46.05/51.60→54.74. PR-RKL8B Pass@8 is 50.12, below original 51.60. At most 15 reheating steps cost 4.3/5.7 hours versus 500 RL steps 27.8/33.3 hours, about 15.5%/17.1% extra; the selected 4B checkpoint actually uses six steps.

**Conditions and limitations**: Without new information, reverse KL at target construction is locally equivalent to(1−1/T) entropy maximization, not a guarantee of retained rankings or later reasoning capability. Evidence covers one reheating episode and 4B/8B; CKA mainly uses a 0.6B probe rather than proving the 8B mechanism. Batch-normalized65/86-second timings refer to 64-equivalent batches, not individual samples, and reheating has nonzero training cost; formal publication is EMNLP Findings rather than Main.

**Datasets**: DAPO-Math 17K; MATH500; AIME2024/2025/2026; OlymMATH English easy/hard

**Implementation conditions**: A dedicated verified author implementation is not established. The described swift-GKD/verl dependencies do not establish a complete method-specific training/evaluation release.

Read version: arXiv 2606.00755v2. Sections 3–5; Tables 1–3; Appendices C, D, E.

[Data protocol](data-protocols.md#ts-opsd--policy-reheater)

## OPD+

**OPD+: Rethinking the Advantage Design for On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.01039v1) · [PDF](https://arxiv.org/pdf/2606.01039v1)

**Contribution**: OPD+ re-derives f-divergence gradients when student probabilities also enter the reward, and replaces naively detached divergence advantages with−f(u)+u*f'(u).

**Mechanism**: With u=q/p, Table 1's reward-maximization coefficients are forward KL:u, reverse KL:log(u)−1, and JSD:0.5*log((1+u)/2). The practical Appendix B update drops future returns and sets gamma 0, so the derivation is a local-prefix statement rather than an unbiased complete-sequence gradient.

**Experimental protocol**: A Qwen3-8B-Instruct teacher supervises an SFT-initialized8B-Base student for 100 DeepMath steps with 64 groups; tool use runs 80 steps/256 rollouts. A separate 1.7B OPSD experiment uses LoRA rank 64, a fixed teacher, learning rate 5e-6, 1024-token rollouts and privileged reference solutions. Tinker defaults supply the recipe without all main mathematics hyperparameters; best checkpoints report Avg@32, not any-success Pass@32.

**Results**: In v1, reverse-KL→reverse-KL+ mathematical macro average changes 48.96→48.99; AIME24 improves 64.27→64.69 and AIME25 48.54→48.85, but HMMT falls 34.06→33.44. Tool use improves 59.97→61.44; JSD+ averages 48.85 mathematics/60.29 tools. Gray collapsed baseline cells are floored to SFT-initial scores rather than raw terminal results.

**Conditions and limitations**: The reverse-KL paragraph writes w=f−u*f' as−log(u)+1, opposite in sign to the generic expression/Table 1; the conflict must remain source-attributed. A constant baseline can change finite-sample variance, but reverse KL's−1 does not by itself repair expected-gradient bias. Local gamma 0 derivations and observed full-FKL/JSD instability are not universal sequence-level claims, and complete source, seed and cost verification are absent.

**Datasets**: DeepMath; AIME2024/2025; HMMT 2025; ToolAlpaca 68-problem test

**Implementation conditions**: A dedicated verified author implementation is not established. The mathematical coefficient table and explicitly conflicting paragraph should remain separate rather than silently repairing the author's formula.

Read version: arXiv 2606.01039v1. Sections 2–4; Tables 1–2; Appendices B–D.

[Data protocol](data-protocols.md#opd)

## SafeSteer (localized OPD)

**SafeSteer: Localized On-Policy Distillation for Efficient Safety Alignment** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.555/) · [PDF](https://arxiv.org/pdf/2606.02530v2) · [Formal](https://aclanthology.org/2026.emnlp-main.555/) · [Code](https://github.com/Anjingkun/SafeSteer)

**Contribution**: SafeSteer constructs a frozen activation-steered safety teacher and localizes on-policy matching to 50 safety-associated token types selected using benign prompts.

**Mechanism**: A refusal direction is estimated from 160 harmful+160 benign prompts; 160 benign prompts×eight teacher-refusal trajectories vote over per-position top 200 affected tokens within the first five Llama/seven Qwen positions to select 50. On current student responses, the loss sums unrenormalized subset terms p*log(p/q), which is not a normalized subdistribution KL.

**Experimental protocol**: Llama3-8B/Llama3.2-3B/Qwen2.5-7B/Qwen3-4B use 100 unsafe PKU prompts with eight online rollouts. The paper specifies batch 4, one epoch, two H100 GPUs and learning rate 1e-6 for Llama or 1e-5 for Qwen. LlamaGuard4-12B judges safety while SORRY uses separate rules; MMLU, GSM8K, MATH, HumanEval and AlpacaEval measure capabilities, with Qwen GSM flexible matching and DeepSeekV4-Flash/temperature 0.7 AlpacaEval distinct from other strict/temperature 0 settings.

**Results**: In v2, Qwen3 average ASR falls 2.87→0.91 while five-capability average changes 71.68→71.39. Qwen2.5 reaches ASR 1.48 and capability 68.90→69.17; Llama3.2 ASR improves 5.26→4.06 with capability about 0.75 pp lower. Results do not establish every-model/every-benchmark superiority or zero capability cost.

**Conditions and limitations**: The 100 count covers unsafe OPD prompts only; 320 direction prompts and benign token-selection generation are additional budgets. Softmax denominators/shared parameters can change logits outside the selected set, so there is no strict gradient isolation or guaranteed removal of safety tax. The released Qwen entry defaults to effective prompt batch 32 rather than paper 4, and formal EMNLP Main identity does not independently establish an Oral designation.

**Datasets**: PKU-SafeRLHF100 OPD prompts; Seven safety benchmarks; MMLU; GSM8K; MATH; HumanEval; AlpacaEval

**Implementation conditions**: Archived mode 2 fixes safe 50, H7, frozen teacher and renormalize=false; full log-softmax precedes gathering, so this does not avoid the complete output head or modify only 50 logits. The same-commit selector uses steered generation, base scoring of identical continuations, float32 log ratios, top 200 voting and special/low-probability filtering; fewer than 50 valid tokens are possible, and default batch 32 differs from paper 4.

Read version: arXiv 2606.02530v2. Sections 3–5; Tables 1–4; Appendices E, G; archived same-commit token selector.

[Data protocol](data-protocols.md#safesteer-localized-opd)

## FiRe-OPD

**Filter, Then Reweight: Rethinking Optimization Granularity in On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.02684v2) · [PDF](https://arxiv.org/pdf/2606.02684v2) · [Code](https://github.com/YuYingLi0/FiRe-OPD)

**Contribution**: FiRe-OPD filters the least teacher-compatible 20% of trajectories, then softly reweights local teacher/student log gaps using teacher confidence and student uncertainty, with optional math/code teacher routing.

**Mechanism**: Trajectory compatibility is mean teacher-token log probability. Token weight is(1+alpha*(1−H_teacher/maxH_teacher))*(1+beta*H_student/maxH_student), alpha=beta=1, and the paper normalizes its mean per trajectory; the implementation's microbatch reduction is a separate configuration.

**Experimental protocol**: Three settings use Qwen3-30B-A 3B→4B-Non-Thinking, 4B-RL-Math→4B, and math/code dual teachers. DeepMath 103K difficulty 6 and a G-OPD-derived multi-teacher mixture train three epochs/165 steps, batch 1024, learning rate 1e-6, temperature 1/top-p 1, response 16384 on eight A 100-80GB GPUs. Eight mathematics benchmarks use Avg@8, and HumanEval+/MBPP+/LiveCodeBenchv6 use Pass@1, distinct from README defaults of 32 mathematical/four LCB samples.

**Results**: In v2, strong-to-weak macro average improves OPD 58.70→60.83 versus ExOPD 60.16; same-scale improves 61.21→61.74. Multi-teacher mathematics improves 47.04→51.88 and code 59.79→64.16. In the single-teacher setting, AIME25 declines 57.50→55.00, and multi-teacher LCB 28.10 remains below ExOPD 29.28.

**Conditions and limitations**: Low teacher likelihood is a compatibility proxy, not an error label, and generation/scoring costs precede filtering. Mean-one weights do not guarantee unchanged gradient norms. HTML Equation9 loses the 1 in PPO bounds, but the PDF page 5 shows[1−epsilon, 1+epsilon]; the implementation instead normalizes over valid tokens in the current microbatch, which coincides with trajectory units only in some microbatch 1 cases; independent training variance is absent.

**Datasets**: DeepMath 103K difficulty 6; G-OPD math/code mixture; Eight mathematics benchmarks; HumanEval+; MBPP+; LiveCodeBenchv6

**Implementation conditions**: Archived teacher-likelihood quantiles, detached entropy weights, opd_teacher routing and PPO 1±epsilon are verified. Reduction uses current-microbatch valid tokens rather than necessarily each trajectory; microbatch 1 in a main launcher can align units without proving equivalence for the general branch, and full teacher-entropy/evaluation chains remain unverified.

Read version: arXiv 2606.02684v2. Sections 3–4; Tables 1–4; hyperparameter/ablation appendices; PDF page 5 visual equation check.

[Data protocol](data-protocols.md#fire-opd)

## COPSD (constitutional)

**Constitutional On-Policy Safe Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.03089v3) · [PDF](https://arxiv.org/pdf/2606.03089v3) · [Code](https://github.com/SII-FLEEECERmw/SafeC-OPSD)

**Contribution**: Constitutional safety distillation first recalibrates a teacher with Cross-SFT, then applies constitution-conditioned teacher guidance on student rollouts, with a separate outcome-reward hybrid variant.

**Mechanism**: Cross-SFT preserves general answers under constitutional prompts and length-matches rewritten safety answers. Standard guidance uses dense logP_teacher−logP_student return-to-go/group normalization; the hybrid scales outcome advantage by 1+0.3*sign(A)*normalized_gap, and requires separate treatment when that normalized gap is unbounded.

**Experimental protocol**: Qwen3-VL4B, Qwen2.5-VL7B and InternVL3.5-8B use two-epoch Cross-SFT on 5K examples; Qwen235B/GPT-5.4/Gemini3.1 produce safety answers, and Seedream4.5 supplies 300 over-refusal images. The claimed 9K training mixture's listed components 2000+2000+1000+2000+1000+300 total 8300. VERL uses three epochs/186 steps, batch 128×16 rollouts, minibatch 32/microbatch 8, learning rate 2e-6, prompt 2048/response 2048; SFT takes about three hours on eight A 100s, and RL26 hours on 16 A 100s including eight reward servers; three evaluations with two-judge averages are not three training seeds.

**Results**: In v3, Qwen3 Beaver safety/helpfulness is Standard 77.76/81.29 versus Hybrid 84.21/75.27; the base 50 values are pairwise-win-rate references rather than absolute safety rates. Qwen3 MathVista changes base 74.80→Standard 72.70, better than GRPO 57.30 but still a 2.10 pp tax. InternVL Standard Beaver 84.21/82.53 and SPA 84.15/85.93 are reported; removing self-generated general calibration lowers MathVista 72.70→64.60, and five-epoch teacher SFT lowers safety 77.76→55.69.

**Conditions and limitations**: The 2D geometry assumes negatively correlated semantic bases and does not establish an LLM causal manifold or general parameter-gradient law. Unbounded normalized gaps can reverse hybrid advantages, and unconstitutioned original-teacher evaluation is not a same-context ceiling for constitutioned training teachers. Released dense code normalizes grouped token rewards without return-to-go and clips gaps[−3, 5]+0.02; 8300/9K data counts and author/title source variants remain unresolved, and same-acronym cross-lingual COPSD is a different paper.

**Datasets**: BeaverTails-V; SPA-VL; SIUO; MSS-Bench; VLSBench; VLGuard; MathVista; LLaVA-W; MMVet; SciQA; VQAv2; GQA

**Implementation conditions**: Archived grpo_index handles outcome credit; other branches normalize flattened group-token rewards rather than the paper's accumulated return, with gap clipping[−3, 5]+0.02 and reference KL 0.005. The generic PPO actor does not resolve this difference, and GPU keepalive while waiting for teachers is not productive throughput; README Guoyu Wang differs from arXiv Yi Liu, while the read body says Safety and curated metadata Safe, so sources remain distinct.

Read version: arXiv 2606.03089v3. Sections 3–5; Tables 1–4; Appendices A–G.

Read-body title: Constitutional On-Policy Safety Distillation

[Data protocol](data-protocols.md#copsd-constitutional)

## SDPG

**Self-Distilled Policy Gradient** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.04036v1) · [PDF](https://arxiv.org/pdf/2606.04036v1) · [Code](https://github.com/lauyikfung/SDPG)

**Contribution**: Self-distilled policy gradient preserves verifier-GRPO correctness anchoring while adding privileged full-vocabulary reverse KL only on positive-advantage trajectories and scheduled local reference regularization.

**Mechanism**: The auxiliary uses student||teacher KL gated by A>0; unnormalized reference surrogates are URKL=0.5*log²(p/ref) and UFKL=ref/p+log(p/ref). Distillation beta 0.001 warms up 50 steps then decays over 350, with reference alpha 0.001; all-correct/all-wrong groups have zero GRPO advantage and therefore no gated distillation.

**Experimental protocol**: Qwen3-4B is primary and 1.7B an appendix extension, using 13.9K English DAPO prompts with Gemini2.5-Pro solutions/answers as teacher privilege. Eight H100 GPUs train 400 steps with AdamW, learning rate 1e-6, weight decay 0.1, batch 128×8 rollouts, temperature 1, prompt 2048/response 4096. Step400 and best-across-training Avg@32 estimates of Pass@1 are reported separately, not any-success Pass@32.

**Results**: In v1, Qwen4B step 400 GRPO→SDPG-UFKL scores are AIME24 0.280→0.380, AIME25 0.242→0.327 and AMC23 0.714→0.858. Best-across-training changes are 0.316→0.408, 0.279→0.335 and 0.739→0.870; URKL final values are 0.380/0.307/0.863. Final and best columns must not be combined into one synthetic checkpoint.

**Conditions and limitations**: Positive-advantage gating does not supervise every correct response, and local detached-surrogate equivalence is not an unbiased full-parameter/full-sequence guarantee. Same-actor no-grad teacher passes still cost compute. The paper claims no PPO clipping, but the released path uses DAPO dual clipping 0.2/0.28 with c10; README answer-only context differs from full-solution paper context, and independent training-seed intervals remain unspecified.

**Datasets**: DAPO English13.9K; AIME2024/2025; AMC2023

**Implementation conditions**: Archived actor code performs a same-model no-grad teacher forward, checkpointed full-vocabulary student||teacher KL, and core positive-advantage gates, URKL/UFKL and beta scheduling. Its policy gradient explicitly uses dual clipping rather than the paper's unclipped update; the README's forward terminology does not override the mathematical KL direction.

Read version: arXiv 2606.04036v1. Sections 3–5; Tables 1–3; hyperparameter/1.7B appendices.

[Data protocol](data-protocols.md#sdpg)

## Continual Experience Internalization

**Rethinking Continual Experience Internalization for Self-Evolving LLM Agents** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.04703v1) · [PDF](https://arxiv.org/pdf/2606.04703v1) · [Code](https://github.com/RUCBM/ExpInternalization)

**Contribution**: The study compares global/step-wise experience injection, principle/concrete experience and online/offline internalization, ultimately favoring offline forward KL on rejection-filtered teacher trajectories as an OPD boundary comparator.

**Mechanism**: Trajectories are summarized, critiqued and curated into group/batch experience pools. Step-wise principle-level experience is preferred, and the final internalization recipe distills experience-conditioned teacher trajectories offline rather than treating the online contrast as the chosen pure-OPD method.

**Experimental protocol**: Non-thinking Qwen3-4B-Instruct2507/8B use 15K examples from WebWalkerQA-silver, DeepDive, WebShaper, WebDancer and SailorFogQA, with DeepSeekV4 or Qwen experience extraction. Three iterations use verl, eight A 800 GPUs, learning rate 1e-5, batch 128, five epochs and Search/Visit/Python/Scholar/FileParser tools, up to 100 interactions, 32768 tokens and temperature 0.7. WebWalkerQA 680 is in-domain; GAIA-Text 103 averages three answers whereas BrowseComp-ZH 289 uses one-answer Pass@1, not any-success aggregation.

**Results**: In v1, first-round Qwen-experience global→step-wise scores improve WebWalker 23.2→31.2, GAIA 16.8→22.7 and BrowseComp 4.5→5.2. At iteration 3, premature answering is 63.82% for global versus 0% for step-wise. Online-update diagnostics show 21.9 assistant turns versus base 2.5 and teacher 4.5, indicating trajectory inflation rather than making the final recommendation pure OPD.

**Conditions and limitations**: Matched query budgets do not match extraction, selection, rejection-sampling and teacher-trajectory compute, and turn counts are not wall-clock time. WebWalker-silver training requires an explicit in-domain/OOD distinction. Principle and step-wise preferences are setting-specific rather than universal continual-learning guarantees; online comparisons and the final offline recommendation must be counted separately.

**Datasets**: Five web-reasoning training datasets 15K; WebWalkerQA 680; GAIA-Text 103; BrowseComp-ZH 289

**Implementation conditions**: Archived training-free entry points verify mixed-outcome filtering, summary→critique→experience-pool updates and three inference modes. The README states internalization training is pending release, so final FKL/OPD training is not implementation-verified; DeepResearch and external judges remain evaluation dependencies.

Read version: arXiv 2606.04703v1. Sections 3–5; Tables 1–4; setup/prompt appendices.

[Data protocol](data-protocols.md#continual-experience-internalization)

## MGSD

**Learning Visual Spatial Planning from Symbolic State via Modality-Gap-Aware Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.06076v3) · [PDF](https://arxiv.org/pdf/2606.06076v3) · [Code](https://github.com/Oranger-l/MGSD)

**Contribution**: Modality-gap-aware self-distillation first learns visual-state recovery, then transfers symbolic planning guidance from a frozen original-base teacher to the visual student's own planning prefixes.

**Mechanism**: Perception SFT uses symbolic state labels; subsequent teacher context contains symbolic state, question and optional reference plan without an image, while the student sees image/question only. Equation4 states full-vocabulary reverse KL, but the released main path uses sampled logP_teacher−logP_student advantages with PPO rather than direct full-vocabulary matching.

**Experimental protocol**: Qwen3-VL4B/8B-Instruct use 6000 unique configurations each from FrozenLake, Maze and MiniBehaviour, an 18K distribution shared by SFT/OPSD with 2% SFT holdout. A separate 1200-example diagnostic set contains 600/400/200 cases. LoRA rank 8/alpha 16 perception SFT runs three epochs, learning rate 1e-4, cosine scheduling, 10% warm-up and 2048 tokens; merged students then run three OPSD epochs, batch 32×1 rollout, prompt 5120/response 2048 on eight H200 GPUs, while the teacher remains the original base rather than the SFT student.

**Results**: In v3, the main three-task macro average improves base→MGSD 11.2→30.5 for 4B and 17.2→35.6 for 8B, +19.3/+18.4 percentage points rather than relative percentages. The 4B ablations score 16.8 without cold start, 21.3 without reference plans, 11.2 without symbolic state and 19.5 with EMA teacher. Diagnostic Plan-on-GT is base 35.2/cold-start 24.3/MGSD 37.9, while MGSD end-to-end 32.4 is a separate population from main 30.5.

**Conditions and limitations**: The method uses 18K structured states/reference plans and extra SFT rather than unsupervised planning; oracle symbolic input is a comparison, not an unbeatable theoretical upper bound. State recovery and planning are distinct axes, and reduced probability gaps do not prove each step correct. OPSD learning rate, evaluation sampling and training replications are incompletely specified, and sampled released gradients differ from ideal full-vocabulary loss; README author omissions do not replace the paper's byline.

**Datasets**: FrozenLake sizes 3–8; Maze sizes 3–6; MiniBehaviour sizes 5–6; 18K unique task configurations; 1200 diagnostic cases

**Implementation conditions**: Archived README, SFT/OPCD launchers, actor/trainer/core/reference-input and evaluation notes verify image-free text_context teacher inputs, reference-plan switches and a frozen reference. With group 1, sampled reverse-KL advantages are not group-normalized, and the actor uses PPO rather than direct full-vocabulary KL; data and full state-parser/evaluation release remain incomplete.

Read version: arXiv 2606.06076v3. Method/Experiments; Tables 1–4; Appendices A, B, D; read arXivv3.

[Data protocol](data-protocols.md#mgsd)

## OPDLM

**Data-Efficient Autoregressive-to-Diffusion Language Models via On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.06712v1) · [PDF](https://arxiv.org/pdf/2606.06712v1) · [Code](https://github.com/divelab/OPDLM)

**Contribution**: An autoregressive backbone becomes a block-bidirectional diffusion student. Intermediate states are selected from its actual denoising trajectories; the frozen AR teacher scores masked positions using causal prefixes of the final sequence from that same rollout. Rollout length increases progressively.

**Mechanism**: An autoregressive backbone becomes a block-bidirectional diffusion student. Intermediate states are selected from its actual denoising trajectories; the frozen AR teacher scores masked positions using causal prefixes of the final sequence from that same rollout. Rollout length increases progressively.

**Experimental protocol**: Qwen3-0.6/1.7/4/8B teachers and students share backbones. Training has61,816 prompts:20,222 math, 21,594 code, 10,000 STEM and10,000 chat; 1epoch, tasks/rollout128,effective batch8,cosine learning rate1e-5→1e-6,warmup5,block4,T1 and rollout100→4000. Table13 says10rounds whereas the release ramps over100updates. Main static greedy evaluation emits1token per step; AIME32/GPQA8 are evaluation seeds. The math expert uses8K difficult problems for10epochs, with nonthinking2000/thinking8000 limits. Backbone pretraining is outside conversion-token costs.

**Results**: In v1, 4B/8B conversion uses76M/66M tokens and an estimated2.4/4.2e18FLOPs. The approximately15-fold comparison against FastdLLMv2 uses its1B-token setting; larger ratios compare different datasets/training paradigms. Matched-data8B off-policy→OPDLM gives MMLU65.5→70.9 and IFEval43.3→50.1,but MBPP59.5→48.7 and AIME25 14.3→12.4. Static8B MATH500 is71.2 versus SDAR78.6. Dynamic threshold0.8 exceeds2tokens/step with an accuracy trade-off.

**Conditions and limitations**: Intermediate-state matching does not establish an unbiased full-trajectory gradient. The AR teacher obtains causal context from final x0,unlike the masked student. The actual4/8B setup uses unnormalized teacher-top16 forward-KL terms, with no tail and a full softmax, despite full-vocabulary prose. Dynamic remasking during training differs from inference-threshold control. Tokens per denoising step are distinct from measured end-to-end throughput. The32/8 seeds are evaluation repetitions; pretraining, teacher and rollout costs and dataset differences remain separate.

**Datasets**: four-domain prompt corpus61816; MATH hard8K; MMLU/IFEval/GPQA/AIME; MATH500/HE/MBPP/LCBv6

**Implementation conditions**: Six selected README/training/configuration/4B launch/evaluation files describe clean_fill from rollout x0,teacher causal masking/shift, student block masking, state selection and unnormalized top16 forward KL. Launch settings specify100ramp updates, batch8 and8H200s.

Read version: arXiv 2606.06712v1. Sections4–5; Tables1,4,13,14; AppendicesA.3,A.4,B.

[Data protocol](data-protocols.md#opdlm)

## Geometry of OPD

**On the Geometry of On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.07082v3) · [PDF](https://arxiv.org/pdf/2606.07082v3)

**Contribution**: BF16-visible coordinate updates, singular-subspace rotation, spectral drift and stable rank diagnose early subspace locking in OPD. Projecting subsequent gradients onto an early rank16 subspace tests functional sufficiency.

**Mechanism**: BF16-visible coordinate updates, singular-subspace rotation, spectral drift and stable rank diagnose early subspace locking in OPD. Projecting subsequent gradients onto an early rank16 subspace tests functional sufficiency.

**Experimental protocol**: The main model is Qwen3-8B. SFT builds an anchor from Base on DolciThink for5epochs/5375steps, batch256,lr1e-5. OPD8→32B uses DAPO17K,299steps, batch64 and300questions×8 per step; RLVR uses1023steps, batch512 and1024questions×8. OPD/RLVR share the SFT anchor; SFT changes are measured from Base. Adam lr1e-6,weight decay0.1,BF16 training and CPU float64 SVD are used. Principal angles use k512; stable rank aggregates144attention matrices; V16 is extracted after20% of training. AIME24 uses Avg8. Random25/50% token supervision, teacher-generated trajectories and advantage-alpha mixtures are separate controls.

**Results**: The v3 visible unchanged-weight fractions are SFT8.1%, OPD51.6% and RLVR77.2%. Representative rotations are above10°, about1° and below0.5°, with NSS around1e-3/1e-4/1e-5. Rank16 projection largely preserves OPD while degrading SFT in the plots; no exact downstream score is inferred from a figure. Random25% supervision and teacher-generated trajectories preserve the rank trajectory, while weak OPD mixtures change it.

**Conditions and limitations**: BF16-visible sparsity does not imply exactly zero gradients or immediately skippable computation. Low-dimensional endpoint spectra do not establish a rank16 complete parameter update. Initializations, training steps and sampling budgets differ between SFT and OPD/RLVR. The main random-mask baseline is30%, while AppendixC defaults to alpha0.5. Token top-KL uses sampled log gaps, not full KL. Preserved off-policy rank does not establish downstream equivalence. Three-Gate is an explanatory framework, not a universal theorem; an author implementation is not established.

**Datasets**: Dolci-Think SFT; DAPO-Math17K; DeepCoder/LCBv5 variant; AIME24 Avg8

**Implementation conditions**: 

Read version: arXiv 2606.07082v3. Sections3–5; Figures2–7; AppendicesC, E, F, G; Tables2–9.

[Data protocol](data-protocols.md#geometry-of-opd)

## TRD (trajectory-refined)

**Trajectory-Refined Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.08432v2) · [PDF](https://arxiv.org/pdf/2606.08432v2) · [Code](https://github.com/louieworth/trd)

**Contribution**: The student first produces an original trajectory; the teacher reads the complete trajectory and revises it. Forward KL trains on revised prefixes. Prefix-failure analysis accompanies this student-inspired, teacher-rewritten offline trajectory control.

**Mechanism**: The student first produces an original trajectory; the teacher reads the complete trajectory and revises it. Forward KL trains on revised prefixes. Prefix-failure analysis accompanies this student-inspired, teacher-rewritten offline trajectory control.

**Experimental protocol**: Qwen3-8B teaches1.7/4B; OPSD4/8B uses a frozen backbone and LoRA student, with gold solutions additionally visible to the teacher. About40K DeepScaleR and25K TACO examples pre-generate1original and1revision at T0.6,top-p0.95,top-k20,max16384. Subsequent training uses1epoch, AdamW lr5e-6,weight decay0.005,batch128,LoRA64/128/0.05 and8H100s. Full-vocabulary forward KL, individually normalized top32 reverse KL and forward-KL clipping0.1 are distinguished. Avg16 and Pass16 differ; math/code limits are38912/16384,with39parser-supported AMOBench problems.

**Results**: In v2,the separate-teacher4B AIME24 score changes OPD60.0→TRD65.4 and math macro accuracy gains2.08points. Self-distilled8B changes HMMT40.3→44.5 and AMOBench15.7→17.3,solving9of23base-unsolved problems. Self-distilled4B code results81.8/64.8/31.8 do not uniformly exceed OPSD81.1/65.0/31.9. Total8B time is9h20 versus OPSD9h40,but1.7B takes8h10 versus4h40,and separate4B 9h versus5h20. GRPO matches generation-plus-training GPU time, excluding initialization, archiving and final evaluation.

**Conditions and limitations**: AppendixC.1 and the selected implementation save original/revised parquet data before multi-batch KL training; current-student rollouts are not regenerated every update. This is an adjacent offline control. Conditioning the teacher on the original trajectory does not make revisions student-distributed; positive student probability alone does not establish distributional proximity. Code averages gradients by tokens, where Equation6 averages length-normalized trajectories; per-trajectory logs are diagnostic. Original correct/incorrect buckets do not establish revision correctness.

**Datasets**: DeepScaleR; TACO; AIME24/25/HMMT/BeyondAIME; AMOBench39; HumanEval+/MBPP+/LCBv6

**Implementation conditions**: Eight selected README/entry/wrapper/preparation/revision/launch/KL trainer/utility files establish generation→static parquet→create_kl_dataloader→1epoch training. The trainer contains no training-time rollout generator. Forward-KL/topK and math/code templates are selected-source checks; the loss uses token means and logs per-trajectory diagnostics.

Read version: arXiv 2606.08432v2. Sections4–6; Tables1–2,8–14; AppendicesB, C.1–C.7; PDF page21.

[Data protocol](data-protocols.md#trd-trajectory-refined)

## Imagine-OPD

**Thinking Without Images: Internalizing Visual Manipulation with On-Policy Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.08719v1) · [PDF](https://arxiv.org/pdf/2606.08719v1) · [Code](https://github.com/walkeralan123/Imagine-OPD)

**Contribution**: A frozen same-backbone teacher sees annotated-box crops and answers, supervising online imagined-observation text from a student that sees the original image. Deployment does not actually invoke a crop tool.

**Mechanism**: A frozen same-backbone teacher sees annotated-box crops and answers, supervising online imagined-observation text from a student that sees the original image. Deployment does not actually invoke a crop tool.

**Experimental protocol**: Qwen3-VL4/8B uses19K V* training cases filtered for at least2correct answers out of4; gold boxes, crops and answers are privileged teacher inputs. Training uses1epoch, batch32×1,lr1e-6, 4A800s, T1 and output256. Prose describes tokenwise reverse KL; the release uses sampled logq−logp advantages with PPO and a frozen teacher. V*, HRBench4K/8K and MMERealWorldLite measure accuracy; TreeBench evidence-box attention is a separate diagnostic.

**Results**: The v1 four-benchmark averages change4B 70.4→76.7 and8B 72.6→77.1. V* changes4B 80.1→88.0; 8B 87.4 remains below4B 88.0 and TreeVGR91.1. Removing crops and retaining answers changes V*88.0→82.2; the live self-teacher collapses to0 across benchmarks. TreeBench coverage changes4B 23.6→27.4 and8B 26.0→29.6. Reported deployment samples/second is1.5–2.7times that of tool methods.

**Conditions and limitations**: The original image is still visible; without images means no intermediate crop generation/tool call, not text-only inference. Gold boxes, answers and easy-case filtering add process supervision. The live/frozen contrast supports stability within this setting. Throughput requires matched models, outputs and visual-encoding budgets. Multiple training seeds/confidence intervals are incomplete; attention changes are not causal grounding proof and imagined content lacks itemwise truth auditing.

**Datasets**: V*19K filtered training; V*/HRBench4K/8K/MMERealWorldLite; TreeBench evidence regions

**Implementation conditions**: Seven selected README/launch/actor/reference-input/core/trainer/evaluation files show teacher_images plus ground truth, frozen reference, G1 and sampled token-gap advantages. Original-image student versus extra-image teacher and4GPU/batch32/output256 settings are explicit.

Read version: arXiv 2606.08719v1. Sections3–5; Tables1–4; AppendicesA, B.

[Data protocol](data-protocols.md#imagine-opd)

## Cross-Tokenizer OPD (DPCA)

**Breaking the Tokenizer Barrier: On-Policy Distillation across Model Families** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.09456v1) · [PDF](https://arxiv.org/pdf/2606.09456v1) · [Code](https://github.com/ivanniu/On-Policy-Distill)

**Contribution**: Two pointers find minimal synchronized cross-tokenizer blocks in the same student text. Teacher block log likelihood is distributed among student tokens proportionally to their original log probabilities, before sampled-advantage PPO updates.

**Mechanism**: Two pointers find minimal synchronized cross-tokenizer blocks in the same student text. Teacher block log likelihood is distributed among student tokens proportionally to their original log probabilities, before sampled-advantage PPO updates.

**Experimental protocol**: Qwen3-8B teaches Llama3.1-8B-SFT, and DeepSeek-R1 teaches R1-Distill-Qwen7B. OpenThoughts400K SFT uses batch128,lr1e-4,max16384; OPD uses20K prompts each from OpenThoughts and DeepMath, lr1e-6,batch128,prompt1024+response16384,T1,top-p1. logqi=(LT/LS)logpi and advantages logqi−logpi do not form direct full-vocabulary KL across vocabularies. AIME24/25/26 and MATH500 use exact match, GPQA uses choice accuracy, and LCB uses the paper-defined test-case correctness, which should not be relabelled pass@1.

**Results**: The v1 Llama six-task average changes SFT35.1→OPD40.7; AIME24 changes38.5→44.4 and AIME25 31.7→43.3. The R1 student changes48.8→52.0 and AIME25 34.2→42.5. Llama GPQA1.5→7.6 is the original low-valued result. The additional482K SFT samples/1.17e21FLOPs needed to reach44.4 are extrapolated from200K/400K points; OPD20K/4.8e19 is estimated. Approximately4% of FLOPs does not establish measured96% wall-time savings.

**Conditions and limitations**: The proof assumes strictly monotone decoded prefixes, which Unicode byte fallback and special tokens may violate. NFC normalization, skipping blocks longer than6 and tail fallback change coverage; complete effective coverage is unreported. Observed-token block targets are not a normalized vocabulary distribution, and equal text blocks need not have equal model probabilities. Sampling counts, seeds, selection points and LCB version are incomplete. Initial400K SFT and separate teacher-serving computation remain part of the budget.

**Datasets**: OpenThoughts400K SFT/20K OPD; DeepMath20K; AIME24/25/26/MATH500/GPQA-D/LCB

**Implementation conditions**: Four selected README/launch/reward-manager/core files distinguish intermediate uniform teacher block-logp allocation with chunk IDs from the final LT/LS redistribution. NFC, blocks>6 with infinity sentinels, near-zero-LS uniform fallback and optional clamping are explicit. Launch defaults separately specify500steps/10epochs/2×8GPUs.

Read version: arXiv 2606.09456v1. Sections4–5; Tables1,2,4; AppendicesA–C.

[Data protocol](data-protocols.md#cross-tokenizer-opd-dpca)

## KAT

**Escaping the KL Agreement Trap in On-Policy Distillation** · EMNLP 2026 Main · published

[Paper](https://arxiv.org/abs/2606.09471v1) · [PDF](https://arxiv.org/pdf/2606.09471v1) · [Formal](https://aclanthology.org/2026.emnlp-main.1817/)

**Contribution**: Recent-rollout quantiles of minimum-window KL calibrate an adaptive threshold. Incremental teacher scoring detects persistent low-KL spans, stops generation and masks weak suffix supervision.

**Mechanism**: Recent-rollout quantiles of minimum-window KL calibrate an adaptive threshold. Incremental teacher scoring detects persistent low-KL spans, stops generation and masks weak suffix supervision.

**Experimental protocol**: AppendixC/main tables use Qwen3-8B teacher→1.7B-Base/4B-Base on DAPO17K. Approximate reverse KL uses teacher-top64 plus tail; T1,top-p0.95, 1response, window64,exemptions16/32,warmup50,FIFO4096 with at least512items, and eta0.3 gives quantile0.7 with4consecutive windows. AdamW uses lr1e-6,weight decay0,cosine/3%warmup, 3/2epochs, effective batch128/256 and2/4A800s. Evaluation max4096 uses AIME24 k32 and AMC/MATH500/Minerva k8. Three reported seeds lack confidence intervals; lr and4A800 are recovered from PDF page12.

**Results**: Explicit v1 OPD→KAT rows give1.7B macroAvg18.98→20.14,Pass46.72→50.46 and training rollout1013→456; 4B gives Avg41.56→42.01,Pass62.76→62.78 and1947→736. 4B AIME24 Pass falls43.33→36.67 and MATH Avg78.80→78.23. The abstract aggregation2.66%/3.43%/59.73% is not fully reconstructed and does not replace these table values.

**Conditions and limitations**: Low KL can mean successful alignment. Update-direction SVD and word clouds are proxies. Main Section5.1 says0.7/1.6B while AppendixC/main tables use1.7/4B. Section4.2 calls smaller eta conservative, but quantile1−eta is then higher and triggers more readily, consistent with shorter Figure8 outputs. Prose backtracks to a window start while algorithm tau=t does not. Renormalization-plus-tail details lack implementation confirmation. Serial teacher/KV cost and inference latency remain despite O(1) bookkeeping; complete measured wall time is absent.

**Datasets**: DAPO-Math17K; AMC/MATH500/Minerva/AIME24

**Implementation conditions**: 

Read version: arXiv 2606.09471v1. Sections3–5; Table1; AppendicesB, C; PDF pages5/12 reading and page5 visual check.

[Data protocol](data-protocols.md#kat)

## AR-OPD

**Beyond Absolute Imitation: Anchored Residual Guidance for Privileged On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.10385v1) · [PDF](https://arxiv.org/pdf/2606.10385v1) · [Code](https://github.com/vanhowe/AR-OPD) · [Project](https://vanhowe.github.io/AR-OPD/)

**Contribution**: A privileged half-solution anchors a local teacher. The full-minus-partial log-probability residual is bounded, scaled by lambda and normalized to form forward-KL targets on online student prefixes.

**Mechanism**: A privileged half-solution anchors a local teacher. The full-minus-partial log-probability residual is bounded, scaled by lambda and normalized to form forward-KL targets on online student prefixes.

**Experimental protocol**: Qwen2.5-7B-Instruct uses10K math, 4K code, 2K SciKnowEval ChemistryL3 and2K MedMCQA examples. Partial solutions retain the first50% at complete-word boundaries, remove final answers and remove code blocks for code tasks. Default lambda0.6 is swept over0.4/0.6/0.8/1/1.2; residual clip5 and reference mixup0.01 are used. Training is1epoch, lr2e-5,cosine, 10%warmup, batch64,microbatch1,context2048,response1024, 2training GPUs plus vLLM teacher; full OPD uses EMA. Final checkpoints evaluate7accuracy/code-pass@1 tasks without privileged deployment inputs.

**Results**: The v1 seven-task macro scores are Base58.2/SFT62.4/Partial65.2/Full67.9/AR70.3; MATH500 changes71.0→74.6 and AMC55.0→57.5. Across21checkpoints shortcut means change12.95→7.52,while final23→18 is−21.7%; these reductions have different denominators. The768–1024-token group gains7.2points as a length-stratified diagnostic. Table2 lambda0.6 gives MATH71.6/AMC57.5,whereas lambda0.8 gives74.6/55; the main-table combined74.6/57.5 run attribution remains unresolved.

**Conditions and limitations**: Half-solutions can leak answers and need not be locally reachable. Log-geometric interpolation defines a target without universal correctness guarantees. Two teacher forwards cost more than one; matched rollouts are not matched FLOPs. Shortcut counts are heuristic, and long-output strata are not randomized same-question controls. Science is absent from the main released launcher defaults; full table provenance/lambda attribution remains incomplete. Headline+2.3 differs from the approximately2.4 rounded-table gap. Lambda1 recovers the full target only when residual clipping is inactive.

**Datasets**: NuminaMath10K; Magicoder4K; SciKnowEval Chemistry L3; MedMCQA2K; MATH500/AMC23/HE/MBPP/MedQA/MedCQA

**Implementation conditions**: Eight selected README/code-README/release-note/trainer/launch/base-environment/math-evaluation files establish partial+lambda×clipped(full−partial), then log-softmax. The legacy gdsdft label denotes this same implementation.

Read version: arXiv 2606.10385v1. Sections4–8; Tables1–2,A.1–A.2; AppendicesB–D.

[Data protocol](data-protocols.md#ar-opd)

## HINT (compressed hindsight)

**Multi-Turn Agent Self-Distillation with Compressed Hindsight** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.11559v2) · [PDF](https://arxiv.org/pdf/2606.11559v2)

**Contribution**: A reflector reads completed trajectories and outcomes, compressing them into turnwise diagnoses. The teacher sees that turn’s history, observation, outcome and short diagnosis without raw future actions, then JSD supervises the original student action tokens.

**Mechanism**: A reflector reads completed trajectories and outcomes, compressing them into turnwise diagnoses. The teacher sees that turn’s history, observation, outcome and short diagnosis without raw future actions, then JSD supervises the original student action tokens.

**Experimental protocol**: Qwen3-4B-Instruct2507/30B-A3B 2507 uses a self-reflector and teacher EMA0.001. TauRetail has500train/115test, Airline50OOD and WebShop6219/691. Training uses1epoch, batch16,G1,prompt8192,response512per turn, JSD0.5,student-top100,IS clip0.4/10 and lr2e-7. GRPO uses G8/lr2e-6 selected from4rates by validation. 4B uses2A100s and30B 8H200s. Success averages4evaluations; HINT/GRPO have3seeds, other methods1. Prior PDF page5 confirms dagger marks single-seed cells only.

**Results**: In v2, 4B GRPO→HINT gives Retail33.2±1.1→34.9±0.5,Airline17.8±1.4→19.6±0.8 and WebShop65.0±0.8→68.8±1.0. Retail turns fall13.4→9.6. 30B Retail changes47.9→50.1 and WebShop76.3→79.9. 4B training changes557.3→282.6seconds/step and9.60→4.87GPU-hours; one-eighth the rollouts is not one-eighth the cost. A single-author75-item audit labels58.6%correct, 9.3%partial, 17.3%wrong and14.7%vague; parse failures are4.8%/3.2%.

**Conditions and limitations**: Every scored teacher turn requires a forward and reflection adds calls. Compression does not strictly exclude future leakage; approximately one-third wrong/vague diagnoses is a practical limitation. Only successfully parsed nonempty turns train, so coverage matters. Bounded JSD does not give an absolute shared-parameter gradient bound or guarantee one-turn-only error effects. Simulated users, tool schemas, budgets and single-annotator auditing constrain transfer. HINT v2 and the earlier HERO title share one ID.

**Datasets**: TauBenchRetail500/115; TauBenchAirline50; WebShop6219/691; MMLU/MMLUPro/IFEval

**Implementation conditions**: 

Read version: arXiv 2606.11559v2. Sections3–5; Tables1–5; AppendicesB, C, D, E; PDF page5 visual check.

[Data protocol](data-protocols.md#hint-compressed-hindsight)

## NCA / When Context Returns

**When Context Returns: Toward Robust Internalization in On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.11627v2) · [PDF](https://arxiv.org/pdf/2606.11627v2)

**Contribution**: In addition to context-free OPD, a context-conditioned student branch matches the stop-gradient context-free student distribution. Context-free behavior anchors the model when internalized context is restored.

**Mechanism**: In addition to context-free OPD, a context-conditioned student branch matches the stop-gradient context-free student distribution. Context-free behavior anchors the model when internalized context is restored.

**Experimental protocol**: Fourteen configurations cover4models×2system-QA tasks, Qwen4B self/cross4→1.7B on2games, and Qwen1.7/8B math. Data include MedMCQA500,Safety498,Sokoban6×6 with1box, FrozenLake3×3 with2holes and at most5steps, and DAPO1K test. Full fine-tuning uses8H100s, lr5e-6,batch128(QA/math)/64(games),100steps or90for math, beta0.5 or cross-model-game0.1,and renormalized top256 reverse+forward KL. QA is greedy; games use128single responses at T0.7; math20responses/question at T0.6. The last3checkpoints are averaged.

**Results**: In v2,Harm decreases in12/14configurations. Llama3.2 MedMCQA context accuracy changes65.3→75.3 and Harm15.7→1.6,while no-context accuracy slightly falls74.8→74.7. Cross-model Sokoban Harm changes35.7→2.4,but FrozenLake worsens5.6→13.3 with context win rate86.5→70.1; Qwen8B math Harm worsens7.1→7.5. Harm=P(context wrong|no-context correct), not the overall error rate; the older11/12summary is obsolete.

**Conditions and limitations**: Pinsker bounds concern complete-output-distribution KL; local-prefix/top256-renormalized losses leave the tail uncontrolled. A token sum is not automatically a full-sequence expectation. Stop-gradient blocks the current context-free branch derivative, but shared-parameter updates still alter its predictions. The extra contextual branch requires differentiable backward computation; system-prompt optimization and experience-template costs are additional. Multiple training seeds and author implementation are not established; conclusions concern fixed available contexts.

**Datasets**: MedMCQA500; TweetEval/HateCheck/ETHOS498; TextArena Sokoban/FrozenLake; DAPO-Math17K/test1K

**Implementation conditions**: 

Read version: arXiv 2606.11627v2. Sections3–5; Tables1–3; Algorithm1; AppendicesA, B.

[Data protocol](data-protocols.md#nca--when-context-returns)

## RLCSD

**RLCSD: Reinforcement Learning with Contrastive On-Policy Self-Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.11709v2) · [PDF](https://arxiv.org/pdf/2606.11709v2) · [Code](https://github.com/THU-BPM/RLCSD)

**Contribution**: Correct-reference and multiple wrong-reference teachers share a template. Their token-probability contrast reduces shared style shifts; the residual modulates verifier-based GRPO advantages, then sign clipping precedes averaging modulated and unmodulated branches.

**Mechanism**: Correct-reference and multiple wrong-reference teachers share a template. Their token-probability contrast reduces shared style shifts; the residual modulates verifier-based GRPO advantages, then sign clipping precedes averaging modulated and unmodulated branches.

**Experimental protocol**: Qwen3-1.7/4/8B and Olmo3-7B-Think use DeepMath difficulty5–7/6–8/7–10 and Knights&Knaves4–8roles for training,500ID plus100each for9–11-role OOD tests. Full tuning uses8H20s, AdamW lr1e-6,weight decay0.01,warmup50,G8,batch/GPU8,minibatch16,train16384,T1/top-p0.95/top-k20. Math averages12responses at T0.6/max38912; logic uses pass@1. The teacher is frozen; positive hints are gold CoT, negative hints are incorrect same-question rollouts. At most4negative probabilities are averaged before logging; tau1.3/lambda0.5/delta0.02/eta0.5.

**Results**: In v2,GRPO→RLCSD math macro scores change1.7B 55.1→56.5, 4B 77.0→78.4, 8B 78.6→79.1 and Olmo79.0→79.1; logic changes53.1→60.5/63.1→68.2/66.0→69.3/61.2→66.1. Olmo AIME25 falls68.9→68.6; 8B 10-role performance66.0 is below RLSD67.0. Teacher scoring takes14.21seconds/step versus approximately9for one-way scoring, while rollout473.89seconds dominates; this overhead is setting-specific.

**Conditions and limitations**: Task/style vocabularies are regex proxies; threefold mean absolute-gap differences do not establish all signal quality or causality. Shared templates do not guarantee exact style cancellation. Keeping only mixed groups and valid nonself hints discards uniform groups that could still carry dense supervision. Dynamic K below4 and excluding unboxed samples change coverage. The paper averages2branches per rollout; code averages masked tokens across each microbatch, changing length weights. Frozen-teacher versus EMA baselines add a separate difference. Total steps and training-seed variability are incompletely reported.

**Datasets**: DeepMath levels5–10; Knights&Knaves ID/OOD; AMC23/AIME24/25; ALFWorld/WebShop appendix

**Implementation conditions**: K is sampled without replacement up to4. _sd_token_mean averages all microbatch tokens, unlike per-rollout Equation15. Configuration records30epochs/max60K and a fixed teacher.

Read version: arXiv 2606.11709v2. Sections3–4; Tables1,7–9; AppendicesA–F.

[Data protocol](data-protocols.md#rlcsd)

## RGSD

**Rubric-Guided Self-Distillation: Post-Training Without Rubric Verifiers** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.12507v1) · [PDF](https://arxiv.org/pdf/2606.12507v1)

**Contribution**: A frozen base teacher reads original scoring rubrics and supplies clipped-JSD targets on rubric-free student responses. Training omits a per-rollout scoring judge; thinking models receive supervision only on final answers.

**Mechanism**: A frozen base teacher reads original scoring rubrics and supplies clipped-JSD targets on rubric-free student responses. Training omits a per-rollout scoring judge; thinking models receive supervision only on final answers.

**Experimental protocol**: Qwen2.5-3/7B-Instruct and Qwen3-4/8B-Thinking use RubricHub medical12,519/science19,806 training items,300validation items each, and300each HealthBench/ResearchQA OOD items. Training uses5epochs, batch128,lr4.2e-6,constant schedule plus10%warmup,490/775steps, ZeRO3 on one node with8 H100 80GB GPUs. Context8192,response2048/4096,teacher-top128,JSD0.5,term clipping0.05 and thought-span masking apply. RGSD uses G1/no judge; GRPO G16 and gpt4omini. Evaluation uses gpt5.4/T1 every50steps; the best ID checkpoint evaluates OOD.

**Results**: In v1,averaged across2medical tests×4models, RGSD gains6.1points versus GRPO5.9; science gains4.9 versus4.5. Qwen7B medical ID changes25.1→37.0 and HealthBench23.5→30.1. Qwen4B-Thinking HealthBench stays34.2 for RGSD versus GRPO37.6. A stronger gptoss120B judge gives science39.2 versus RGSD35.9. Theoretical GRPO training-judge calls are about1M/1.6M for medical/science; RGSD uses0such calls but retains teacher forwards. Late GRPO outputs1.6–2.3times longer concern Qwen2.5,not all thinking models.

**Conditions and limitations**: Table1 conditioning gaps use4K training items/gpt5.4mini; main results use300held-out items/gpt5.4,so cross-table gains are not exact recovery fractions. Most results have1seed; Qwen7B medical RGSD has3seeds with peak standard deviation about0.4. Frequent best-ID selection introduces selection effects. LLM factuality auditing has no web/clinician verification; GRPO false-claim30.5→45.1% and RGSD30.5→35.1% are auxiliary measures, not clinical-risk estimates. Rubrics already exist; no training judge does not mean no supervision or cost.

**Datasets**: RubricHub medical12519/science19806; ID300 each; HealthBench300; ResearchQA300

**Implementation conditions**: 

Read version: arXiv 2606.12507v1. Sections3–5; Tables1–3; AppendicesA, B.1–B.4,C.

[Data protocol](data-protocols.md#rgsd)

## Dense Supervision, Sparse Updates

**Dense Supervision, Sparse Updates: On the Sparsity and Geometry of On-Policy Distillation** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.13657v4) · [PDF](https://arxiv.org/pdf/2606.13657v4)

**Contribution**: Checkpoint differences from13distillation/SFT/RLVR pairs characterize visible coordinate sparsity and spectral geometry. Post-hoc-mask retraining and norm-preserving singular-subspace reconstruction test retained function.

**Mechanism**: Checkpoint differences from13distillation/SFT/RLVR pairs characterize visible coordinate sparsity and spectral geometry. Post-hoc-mask retraining and norm-preserving singular-subspace reconstruction test retained function.

**Experimental protocol**: The main R1-Distill-Qwen1.5B student uses DeepScaleR/JustRL teachers, DAPO17K, k1 sampled-PG OPD without task rewards, 1epoch, batch128,minibatch32,G4,lr1e-6,train7168/eval15360,and4actor+2teacher A800s. The VLM setup uses Qwen2.5-VL3B→NoisyRollout7B, Geo3K, top32forward KL, G1, 10epochs and2048. SFT fixes1teacher response/question,8192, 3epochs and lr1e-5,so budgets differ. Endpoints are BF16 before FP32 subtraction, threshold1e-5; spectral statistics are unweighted medians of eligible2D matrices. AIME uses T0.7/top-p0.95/Avg16.

**Results**: In v4,R1 OPD relative update norm is0.0488% with visible sparsity83.04%, versus SFT0.8280%/26.63%. Top16energy is28.69%/15.34% and stable rank9.15/46.48. Retraining with a learned OPD mask gives plotted two-AIME peak averages35.10 versus full35.52/random32.92; VLM gives54.24/55.72/52.30. Retaining top1%singular directions and restoring each matrix’s update norm gives AIME24 base29.17/full39.38/reconstructed41.46,and AIME25 24.38/27.08/27.50. The120.41/115.38%figures are recovery of gain relative to Base.

**Conditions and limitations**: The mask is obtained after full training, so discovery cost remains; it does not predict sparsity before training or save83%computation. Top1%refers to singular directions, not parameters. BF16-visible zeros are not zero gradients; all OPD matrices remain numerically full-rank at relative1e-5threshold. Heterogeneous checkpoints/budgets prevent unique-loss attribution. Controlled interventions cover2settings/default training seeds and1random-mask seed42. This paper differs from Geometry of OPD and its data must remain separate.

**Datasets**: 13 checkpoint pairs; DAPO-Math17K/OpenThoughts3; Geo3K; AIME24/25 Avg16

**Implementation conditions**: 

Read version: arXiv 2606.13657v4. Sections3–5; Tables2–4; AppendicesC.1,C.2,C.7,C.8; Tables5–13; v4.

[Data protocol](data-protocols.md#dense-supervision-sparse-updates)

## OPCoD / Be My Tutor

**Be My Tutor: On-Policy Co-Distillation for Mutual LLM Improvement via Peer Feedback** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.14368v1) · [PDF](https://arxiv.org/pdf/2606.14368v1)

**Contribution**: Two domain-SFT students alternate as frozen peer tutors. A self-teacher conditions on its own earliest successful response and peer comments for JSD. Relative domain epistemic gaps gate comments, and question-word anchors filter them.

**Mechanism**: Two domain-SFT students alternate as frozen peer tutors. A self-teacher conditions on its own earliest successful response and peer comments for JSD. Relative domain epistemic gaps gate comments, and question-word anchors filter them.

**Experimental protocol**: Chemistry–materials/materials–physics/physics–chemistry pairs use2Qwen3-8B nonthinking students. SciKnowEvalL3 has9:1train/test, with a further balanced60-item validation set from training, 16responses each. Initial SFT uses gold-aware gpt5mini CoT, LoRA8, 3epochs, batch16,lr2e-4. Each student trains100steps over2/5rounds, batch32,G8,max4096,JSD0.5,top100+tail, EMA0.05,lr1e-5 and2H200s. Peer feedback is at most1024tokens, gate tau0.2 and reprompt limit10240. Final checkpoints use Avg16,T0.6/top-p0.95; GRPO maxresponse8192 is separate.

**Results**: In v1,materials–physics students1/2 change56.6/53.8→62.9/60.2; chemistry–materials56.2/51.4→70.6/62.0; physics–chemistry44.5/52.5→56.5/64.5. Corresponding GRPO results are60.8/60.0, 63.8/61.2 and54.0/58.6. Physics–chemistry time changes SDPO6.25→OPCoD6.66minutes/step, about6.6%overhead; other domains are not inferred from this timing.

**Conditions and limitations**: Targets come from the student’s own conditioned model, not direct peer-logit matching. Gold validation and initial gpt5mini CoT add supervision. Domain-validation gating is not itemwise factual verification, and lexical anchors do not guarantee correct or answer-free comments. Matched steps/joint data do not match feedback, validation and SFT costs; GRPO response limits differ. Multiple training seeds and an author implementation are not established.

**Datasets**: SciKnowEvalL3 chemistry/materials/physics; 9:1 train/test + disjoint validation60

**Implementation conditions**: 

Read version: arXiv 2606.14368v1. Sections3–5; Tables1–6; AppendicesD, G.

[Data protocol](data-protocols.md#opcod--be-my-tutor)

## PowerOPD

**PowerOPD: Stabilizing On-Policy Distillation with Bounded Power Transformation** · EMNLP 2026 Main · published

[Paper](https://arxiv.org/abs/2606.17199v1) · [PDF](https://arxiv.org/pdf/2606.17199v1) · [Formal](https://aclanthology.org/2026.emnlp-main.2129/) · [Code](https://github.com/EIT-NLP/PowerOPD)

**Contribution**: The detached sampled-token log-probability gap is replaced by pTeacher^alpha−pStudent^alpha. Positive alpha keeps this reward in[-1, 1]and preserves its sign before sampled policy-gradient updates.

**Mechanism**: The detached sampled-token log-probability gap is replaced by pTeacher^alpha−pStudent^alpha. Positive alpha keeps this reward in[-1, 1]and preserves its sign before sampled policy-gradient updates.

**Experimental protocol**: Four pairings combine Qwen3-0.6/1.7B-Base students and4/8B teachers. DeepScaleR training uses1500steps, batch32,lr5e-7,BF16 and rollout1024; the paper reports3-run means. Tables2/3actually include7tasks with GSM8K, although prose lists6. Avg8,Pass8,mean length and eval4096 are separate. Alpha sweeps0.1–500 and each metric selects its own optimum. Code defaults alpha5,token means over the accumulation window, terminal-stop masking and no reward normalization.

**Results**: In v1, 4B→0.6B seven-task means change Vanilla19.13/36.18→alpha500 25.50/41.89(Avg8/Pass8), with length4084→1875. Selecting the best of4pairings yields average+4.47/+4.06points, not one fixed-alpha improvement. For1.7/8B, best Avg is34.45 at alpha500 while best Pass52.10 uses alpha0.5. Against full-vocabulary OPD in the0.6/4B setting, time changes22.14→9.03seconds/step and peak memory78.99→60.72GiB(memory batch8); estimated FLOPs change402.7→346.6TFLOPs/update.

**Conditions and limitations**: Bounded rewards do not establish bounded full-parameter gradients. Tokenwise sign agreement does not move the entire shared-parameter distribution toward the teacher. Alpha changes gradient scale and objective. AppendixC’s sequence-RKL derivation omits future-reward score terms on prefixes; the implemented method is a local surrogate. AppendixB counts sampled-head work as O(BTd), but the trainer still computes full logits and float32 log-softmax; the13.9%estimated FLOPs saving is not implementation-verified. Reported59.2%wall-time savings apply to one full-vocabulary control. README2025 conflicts with official arXiv2026 metadata; the latter supplies first submission.

**Datasets**: DeepScaleR; GSM8K/MATH500/AMC23/AIME24/25/Minerva/Olympiad

**Implementation conditions**: Eight selected README/trainer/config/common/launch/evaluation/callback files show float32 log-softmax→gather→exp(alpha logp)difference→detached reward×logp and accumulation-window token means. Full-vocabulary logits remain; no claimed selective LM head is present. Wrapper alpha5 overrides common0.1 and preserves terminal-token masking.

Read version: arXiv 2606.17199v1. Sections3–6; Tables2–4; AppendicesB, C; v1.

[Data protocol](data-protocols.md#poweropd)

## ZPPO

**Zone of Proximal Policy Optimization: Teacher in Prompts, Not Gradients** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.18216v6) · [PDF](https://arxiv.org/pdf/2606.18216v6) · [Project](https://byungkwanlee.github.io/ZPPO-page/)

**Contribution**: Hard-question prompts anonymously mix a correct teacher candidate with incorrect student candidates, or summarize incorrect candidates, then resample student responses for RL. Questions replay until success reaches one-half. This is an adjacent control without teacher-logit distillation.

**Mechanism**: Hard-question prompts anonymously mix a correct teacher candidate with incorrect student candidates, or summarize incorrect candidates, then resample student responses for RL. Questions replay until success reaches one-half. This is an adjacent control without teacher-logit distillation.

**Experimental protocol**: Qwen3.5-0.8/2/4/9B students use a frozen27B-FP8 teacher for generation/compression/shared judging; logit baselines use unquantized27B. ZPPO77K multimodal questions train on64H100s for200rolloutsteps/800updates, 76,800new-question draws, lr1e-6,AdamW, weight decay0.1,Gstudent8/Gteacher4 and response12288. I4splits into4minibatches, not4epochs. Buffer10K/FIFO, replay/augmentation probabilities0.25each, threshold0.5 and candidate512 apply. Two-stage REINFORCE++normalization removes zero-advantage groups, without KL penalty. The31benchmarks split16VLM/10LLM/5video; deployment uses plain prompts.

**Results**: In v6, 2B GRPO-dagger→ZPPO changes LLM47.4→50.4,VLM59.2→62.0 and video61.9→63.2. Among zero-initial-success training items resampled at least once,432/1566graduate(about28%)versus GRPO-dagger73/2035(about4%); these are not all hard questions or held-out success rates. 2B wall time changes69→79hours and9B 93→110hours, including teacher generation/compression/scoring/transfers. Benchmark-resampling bootstrap intervals are not multiple-training-seed intervals.

**Conditions and limitations**: There is no teacher-logit distillation loss, so this remains an adjacent control. On-policy responses do not make auxiliary prompts match deployment-state distributions; 4minibatch updates retain policy drift. Correct candidates, error labels, compression and shared judging all depend on the teacher. Training-item identities/repeated exposure differ from held-out generalization; I sweeps also alter question/update budgets. The author project says code is internally used with planned release; internal GitLab and MathRuler dependencies are not author Code entries.

**Datasets**: ZPPO77K filtered Vero/MMFineReason; 16 VLM /10 LLM /5 Video suite

**Implementation conditions**: 

Read version: arXiv 2606.18216v6. Sections3–4; Tables1–3,13–16; AppendicesB, C, D, F.2,F.3,H.1,H.3,H.4; v6.

[Data protocol](data-protocols.md#zppo)

## DeepSeek-V4 (OPD merging)

**DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence** · arXiv 2026 · preprint

[Paper](https://arxiv.org/abs/2606.19348v1) · [PDF](https://arxiv.org/pdf/2606.19348v1) · [Project](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) · [Model](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)

**Contribution**: More than10SFT+GRPO domain specialists teach full-vocabulary reverse-KL merging on a unified student’s own trajectories. Last-layer hidden states are cached, and prediction heads are loaded by teacher group.

**Mechanism**: More than10SFT+GRPO domain specialists teach full-vocabulary reverse-KL merging on a unified student’s own trajectories. Last-layer hidden states are cached, and prediction heads are loaded by teacher group.

**Experimental protocol**: Reading concerns Section5post-training and related model/evaluation context, not all58architecture pages. Flash has284Btotal/13Bactive parameters and Pro1.6T/49Bactive, with128K vocabulary. Domain experts first receive SFT+GRPO; OPD replaces mixed-RL consolidation with weighted reverse KL(Equation29). Teacher weights are shard-offloaded, final hidden states cached, and teacher heads scheduled with TileLang KL. Knowledge reasoning uses T1; nonthinking/high/max limits are8K/128K/384K. An internal agent harness allows500turns/512K. Codeforces uses114problems from14contests, 32candidates and10sampled submission repetitions for rating.

**Results**: The complete v1 Pro-Max system gives LCBv6 pass@1 93.5,GPQA90.1,HMMTFeb26 95.2,TerminalBench2 67.9 and SWE-Verified80.6; Flash-Max gives LCB91.6/GPQA88.1. These scores follow the complete pretraining/expert-RL/OPD/QAT pipeline, not an isolated OPD gain. Reported2times index-BF16 topK selection with99.7%recall concerns a QAT selector, not2times OPD training.

**Conditions and limitations**: OPD learning rate, steps, domain prompt counts, teacher weights and an isolated OPD ablation are undisclosed; final leaderboards do not establish its causal gain, cost or universal superiority to RL. Hidden-state caching reduces explicit cross-teacher-logit storage but retains full heads/softmax computation. Specialist training costs and missing system/end-to-end budgets remain relevant. Official first-submission metadata gives2026-04-26 despite the2606ID; sorting follows that dateline for v1.

**Datasets**: multi-domain specialist posttraining (sizes undisclosed); LCBv6/GPQA/HMMTFeb26; TerminalBench2/SWEVerified/Codeforces114

**Implementation conditions**: 

Read version: arXiv 2606.19348v1. PDF pages28–39; Sections5.1.1,5.1.2,5.2.1–5.2.4,5.3; Tables2,6,7; OPD-related reading only.

[Data protocol](data-protocols.md#deepseek-v4-opd-merging)

## Guided-OPD

**On-Policy Distillation with Curriculum Turn-level Guidance for Multi-turn Agents** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1424/) · [PDF](https://aclanthology.org/2026.emnlp-main.1424.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1424/) · [Code](https://github.com/Zzzz-166/Guided-OPD)

**Contribution**: Turn-level teacher intervention changes early visited states before control passes to the student.

**Mechanism**: Each ReAct thought/action turn uses the teacher with probability beta. Student turns receive reverse KL; teacher turns receive forward KL. Cosine decay reaches zero after 80% of training.

**Experimental protocol**: Qwen3-30B-A3B teaches 0.6/1.7/4B models on ALFWorld IID/OOD, ScienceWorld and WebShop: 250 updates, eight H20 96GB GPUs, seed42. Score, success and interaction rounds remain separate.

**Results**: The 4B ScienceWorld/WebShop mean Score is 42.64 versus vanilla 38.66 and teacher 41.40. Swapping KL directions reduces the 1.7B ablation Score from 37.94 to 33.32.

**Conditions and limitations**: Prose calls the split validation; Table5 calls it test. Mixed histories change state occupancy: Equation10 does not generally justify a mixture of pure-policy occupancies. Teacher generation and scoring add costs.

**Datasets**: ALFWorld; ScienceWorld; WebShop

**Implementation conditions**: Eight H20 96GB GPUs: four actor, two teacher, two learner; 250 updates, learning rate1e-6, train temperature1/eval0.4. Train responses512 and eval4096 tokens have distinct scopes. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

Read version: EMNLP 2026 proceedings. PDF pp1,3–7,12–14; Sections3–4, Tables1–5, AppendixA

[Data protocol](data-protocols.md#guided-opd)

## OSPD

**OSPD: On-Policy Self-Distillation for Persona-Consistent Dialogue** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.2105/) · [PDF](https://aclanthology.org/2026.emnlp-main.2105.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2105/) · [Code](https://github.com/airaer1998/OSPD)

**Contribution**: A short persona prompt inherits information from a full-profile teacher for extended dialogue.

**Mechanism**: A Qwen2.5-7B EMA teacher sees the full profile while student prompts shrink from 500 to 100 tokens. Entropy gates reverse/forward KL; SFT weight is 0.5 and EMA decay 0.995.

**Experimental protocol**: Filtered CoSER has 8,932 characters split 8,232/500/200. CharacterBench, CharacterEval and SocialBench retain separate judge protocols. Training uses LoRA64, three epochs and eight H100 80GB GPUs.

**Results**: CharacterBench averages 3.51 versus SFT 3.00; SocialBench SA is 67.6 versus 59.4. Training takes 18.6 versus 4.2 hours for SFT, measured as wall time.

**Conditions and limitations**: GPT5.1 filters training dialogues; evaluation uses LLM judges. Character deduplication does not resolve book pretraining exposure. IR also reflects reduced full-profile scores; performance degrades beyond 60 turns.

**Datasets**: CoSER; CharacterBench; CharacterEval; SocialBench; BeyondDialogue

**Implementation conditions**: LoRA64/alpha16, three epochs, eight H100 80GB GPUs, 18.6h wall time; 500-token stage one epoch, 100-token stage two epochs. The author revision f128cf5e05fad58abb9dc0841e5c6c7fd16b4e8f has a 6-file selection covering Python/shell interfaces from verified immutable directory items: src/ospd/train/batching.py, src/ospd/train/curriculum.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings. PDF pp1–7,12–13,19–20; Tables1–2,8,21; AppendicesA–B

[Data protocol](data-protocols.md#ospd)

## FA-OPD

**Adversarial Dual On-Policy Distillation from Expressive Teacher** · ICML 2026 · published

[Paper](https://arxiv.org/abs/2605.27095v2) · [PDF](https://arxiv.org/pdf/2605.27095v2) · [Formal](https://proceedings.mlr.press/v306/wan26n.html) · [Code](https://github.com/vanzll/FA-OPD)

Read-version authors: Zhenglin Wan; Jingxuan Wu; Xingrui Yu; Chubin Zhang; Mingcong Lei; Bo An; Ivor W. Tsang; Yang You

Formal-record authors: Zhenglin Wan; Jingxuan Wu; Xingrui Yu; Chubin Zhang; Mingcong Lei; Bo An; Ivor Tsang; Yang You

**Contribution**: Distill flow-matching actions and discriminator rewards at student-visited states.

**Mechanism**: Expert demonstrations and student data train an FM discriminator. Its AIRL-style reward drives PPO, alongside teacher-action MSE at student states. Deployment uses a single-forward Gaussian MLP.

**Experimental protocol**: Six navigation/manipulation/locomotion environments use four training seeds. Four tasks report success fractions; Hopper/Walker2d report returns. AppendixF.4 controls the learned-reward source separately from main-table true-reward baselines.

**Results**: Shared-reward Maze2d success is 0.8750±0.03 versus FM-PPO+AD 0.1611±0.050. With the poorest Walker2d expert, FA returns 99.05±5.1 versus DP 247.24±19.3.

**Conditions and limitations**: Uncertainty is seed standard deviation. Main-table reward access differs; exact demonstration counts and per-run GPU allocation are unestablished. Withdrawn 2510.09222 explicitly points to the new ID: one work history.

**Datasets**: Ant-goal; Hand-rotate; Fetch-pick; Maze2d; Hopper; Walker2d

**Implementation conditions**: Server inventory is four A40 48GB GPUs and an AMD7543P32-core CPU, not a confirmed per-run allocation. FM100 steps, distance MC100, temperature0.1, student/discriminator learning rates1e-4. The author revision de758e963b280da2b4dfd6211d42b7e99e7a8122 has a 4-file selection covering Python/shell interfaces from verified immutable directory items: faopd/main.py, faopd/drail.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2605.27095v2. arXiv v2 Sections3–4, Table1; AppendicesE–F, Table2, SectionF.4

[Data protocol](data-protocols.md#fa-opd)

## OISD

**OISD: On-Policy Internal Self-Distillation of Language Models** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.1323/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1323.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1323/)

**Contribution**: OISD adds internal self-distillation to reasoning RL: the final layer remains the sole acting policy and provides detached logit and attention targets for an intermediate layer on the same on-policy trajectories. It requires no external privileged solution context for these auxiliary targets.

**Mechanism**: GRPO is combined with signed, clipped-advantage-weighted Jensen–Shannon losses for intermediate-to-final-layer logit and sampled attention alignment, with weights 1.0 and 0.1. Positive advantages encourage agreement and negative advantages reverse that pressure; the default Qwen3 student readout is layer 6, while rollout and inference use the final layer.

**Experimental protocol**: Four backbones are evaluated: Qwen3-4B/8B and OctoThinker-3B/8B-Long-Base. The deepmath-5k training setup uses 128 prompts and 8 rollouts per prompt; AMC23/MATH500 use Avg@16, AIME24/25 use Avg@32, and Pass@K uses 300 sampled completions per problem.

**Results**: Table 1 reports Qwen3-4B four-task mean accuracy of 64.75%, versus GRPO 55.08% and BuPO 58.51%; three training seeds give 64.40±0.37% (SD). Logit-only and attention-only means are 61.67% and 63.08%; Table 3 reports MMLU-STEM non-math 57.06→60.34% and GPQA Diamond 33.84→34.34% without additional training or tuning.

**Conditions and limitations**: The gains are not uniform: Qwen3-8B AIME24 is 52.40% versus BuPO 54.06%, and the three-layer variant scores 64.08% versus layer 35 alone at 65.29%. On four A100-80GB GPUs, the matched 300-step Qwen3-4B run takes 25.9 h versus GRPO 22.8 h; no matched Qwen3-8B GRPO cost run is reported, and broader architectures, longer reasoning and layer selection remain limited.

**Datasets**: deepmath-5k; AMC23; MATH500; AIME24; AIME25; MMLU-STEM non-math; GPQA Diamond

**Implementation conditions**: No author code, dataset or model release URL is identified in the inspected paper and official article record. The article is available under the ACL Anthology post-2016 CC BY 4.0 policy; that paper licence does not establish licences for training data, models or software.

Read version: Findings of EMNLP 2026 proceedings, pp. 28049–28065. PDF pp. 1, 3–10, 12, 15, 17; Sections 3–4, Tables 1–8, Figure 4, Limitations, Appendices A.1–A.2 and A.5–A.7.

[Data protocol](data-protocols.md#oisd)

## OPD-GRPO Reranker

**On-Policy Distillation Meets Off-Policy GRPO: Training Compact Instruction-Following Rerankers** · EMNLP 2026 Findings · Published in conference proceedings

[Paper](https://aclanthology.org/2026.findings-emnlp.477/) · [PDF](https://aclanthology.org/2026.findings-emnlp.477.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.477/) · [Code](https://github.com/vigneshprabhakar1998/emnlp-2026-artifact-release) · [Data](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-train-val-set) · [Model](https://huggingface.co/anonymousauthor01/instruction_following_reranker)

**Contribution**: A 4B teacher supplies candidate utilities to a 1B instruction-following reranker. Student-sampled Plackett–Luce rankings receive teacher-relevance rewards, while an explicit distribution-matching term transfers the teacher’s first-choice preferences.

**Mechanism**: Stage 1 strengthens ZeRank-2 with LLM-judge rewards; its off-policy label is relative to the eventual student, while Figure 1 shows teacher-policy sampling during teacher training. Stage 2 divides teacher Yes-token logits by 5.0, rank-normalizes them into soft relevances, and applies group-normalized policy gradients using nDCG@6 rewards on student-sampled permutations; Equations 7–8 additionally match first-selection Plackett–Luce marginals through KL(softmax student scores || softmax teacher utilities), not full-permutation or next-token KL.

**Experimental protocol**: Eight sources provide 88,755 training examples and 9,861 validation queries; candidate pools are frozen during preprocessing and shared across systems, with inputs truncated to 512 tokens. Stages 1/2 use 10/3 epochs, batch size 64 and eight sampled rankings per group; MAIR-11 contains 11 subsets and 869 queries with query-micro averaging, whereas MAIR-Full contains 126 tasks and 9,356 queries with task-macro averaging, each using 10,000 bootstrap resamples for 95% intervals.

**Results**: Table 2 reports validation nDCG@6 of 0.7624 versus 0.6972 for Base-1B; Table 3 reports MAIR-11 nDCG@6/MRR@6 of 0.7670/0.8289 versus offline listwise KD at 0.7212/0.7860, an nDCG@6 difference of 0.0458. MAIR-Full Table 5 reports 0.6808/0.7865; the no-KL A4 control reaches 0.7688 versus full A3 at 0.7670 in Table 3, so KL is not indispensable or uniquely best. Teacher GRPO reaches only 0.6880 on MAIR-11, with concentrated LitSearch/Touche failures rather than uniform student superiority.

**Conditions and limitations**: The study covers English text-only reranking with one strengthened teacher; human agreement is 174/188 (92.6%, kappa 0.84), which does not eliminate judge bias, and most ablations use one seed. Table 16 labels its effects query-level mean nDCG differences, but its MAIR-11 A3-minus-A1 value of +0.0220 differs from the main-table difference 0.0458, and its A3-minus-A4 value of -0.0043 differs from -0.0018; unexplained conditions prevent using those significance results as direct confirmation of the main table. Three-seed Table 17 selects best-validation checkpoints per run, unlike the fixed final checkpoints in the main tables.

**Datasets**: FollowIR (TREC); InstructIR; InfoSearch; InfIR (MS MARCO/MetaMath/LeetCode/Robust04); M-BEIR (WebQA); MAIR-11; MAIR-Full

**Implementation conditions**: Both stages use batch size 64 and ranking groups of 8; the teacher uses 10 epochs at 5e-6 and the student 3 epochs at 2e-6, sampling temperature 1.0, each with 3% warmup. Appendix A reports approximately 195 H200 GPU-hours for the core pipeline: about 95 hours on two GPUs for the teacher, 4 hours 50 minutes on one GPU for the student and 20 minutes for evaluation, excluding unreported debugging/exploration and the total cost of all ablations. The author revision cd489f0a03d106d25f4e7f230db3c47ea587654f has a 2-file selection covering Python/shell interfaces from verified immutable directory items: scripts/training/launch.sh, scripts/evaluation/evaluate.py; 3 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: Findings EMNLP 2026 publisher PDF, pp.10001–10027. Sections 3.1–3.5, Equations 1–8 and Figure 1; Sections 4.1–4.4 and Table 1; Sections 5–6 and Tables 2–3; Section 9; Appendices A/C/G.2–G.3/H and Tables 5/16/17.

[Data protocol](data-protocols.md#opd-grpo-reranker)

## COPSD-Diffusion

**On-Policy Self-Distillation for Efficient Diffusion Language Models with Early-Stage Calibration** · Findings of ACL 2026 · published

[Paper](https://aclanthology.org/2026.findings-acl.1344/) · [PDF](https://aclanthology.org/2026.findings-acl.1344.pdf) · [Formal](https://aclanthology.org/2026.findings-acl.1344/)

**Contribution**: Calibrate early masked-diffusion predictions using later-context self-supervision on model-generated responses.

**Mechanism**: LLaDA-8B-Instruct supplies self-generated responses and paired forward-masked states; later-context distribution discrepancies guide an importance-weighted reverse-KL-style objective. The practical loss omits the partition function and group-normalizes tokenwise discrepancy signals; fixed time ratios still use randomly selected masks.

**Experimental protocol**: Evaluate MATH500/GSM8K answers, 4×4 Sudoku originally empty-cell accuracy, and Claude-3.7 pairwise TL;DR/Anthropic-HH win rates against base, naive self-distillation and optional S1k-SFT variants. The Sudoku source has one million unique puzzles and evaluation generates 256 puzzles; actual retained training counts, selection splits and compute budgets are unreported.

**Results**: At two tokens per decoding step, Sudoku improves 11.62→18.75%, MATH500 32.40→34.60%, and GSM8K 78.92→80.74%; MATH500 at eight tokens instead declines 18.20→18.00%. Two-token TL;DR/HH win rates are 52.60/64.60%; removing group normalization reduces the first Sudoku ablation entry from 18.75 to 8.50.

**Conditions and limitations**: Sudoku scores measure cells, not solved boards; 16-token COPSD scores 9.35 versus two-token base 11.62, so this comparison does not establish equal-quality eightfold wall-clock acceleration. Ablation table token headings and the alignment reference wording conflict with other passages; the normalized-calibration interpretation also needs care because the positionwise scalar factor in Equation5 cancels if constant across vocabulary items.

**Datasets**: MATH500; GSM8K; 4×4 Sudoku: one-million-puzzle source; 256 generated evaluation puzzles; Reddit TL;DR; Anthropic-HH: 170K-dialogue source inventory; S1k: optional supervised fine-tuning

**Implementation conditions**: No author implementation entry is identified in the inspected article; the cited Sudoku repository is a data source, not COPSD training code. Optimizer settings, total updates, hardware, fixed source snapshot and model/data-specific permissions remain unestablished.

Read version: Findings of ACL 2026 proceedings. PDF pp1,3–8,11–12; Sections4–5 and7, Equations5–12, Algorithms1–2, Tables1–6, AppendixA.1/B.1

[Data protocol](data-protocols.md#copsd-diffusion)

## AsyncOPD

**AsyncOPD: How Stale Can On-Policy Distillation Be?** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2606.24143v1) · [PDF](https://arxiv.org/pdf/2606.24143v1) · [Formal](https://neurips.cc/virtual/2026/poster/156136) · [Code](https://github.com/furiosa-ai/async-opd)

Read-version authors: Wonjun Kang; Kevin Galim; Seunghyuk Oh; Minjun Kang; Sanghyun Park; Donghoon Kim; Minjae Lee; Minseo Kim; Rishabh Tiwari; Yuchen Zeng; Hyung Il Koo; Kangwook Lee

Official-program authors: Wonjun Kang; Kevin Galim; Seunghyuk Oh; Minjun Kang; Sanghyun Park; Donghoon Kim; Minjae Lee; Minseo Kim; Rishabh Tiwari; Yuchen Zeng; HYUNG IL KOO; Kangwook Lee

**Contribution**: AsyncOPD studies stale student rollouts under finite teacher-score caches and builds an asynchronous rollout/scoring/learner pipeline. It distinguishes action-support mismatch from policy-gradient surrogate choices rather than treating stale OPD as ordinary asynchronous RL.

**Mechanism**: The learner recomputes the current-student log teacher/student advantage and uses an unclipped old-to-current importance-sampling surrogate. Multiple cached action samples reduce Monte Carlo variance; importance weighting cannot recover teacher scores missing from a stale sparse top-k support, and the queue scheduler overlaps three stages with capacity parameter tau=4.

**Experimental protocol**: Qwen3-30B-A3B-Instruct-2507 teaches Qwen3-1.7B/4B/8B-Base; additional Qwen3 students use non-thinking prompt formatting. DeepMath contributes 57,630 difficulty-at-least-6 problems; AIME24/25 and AMC23 use final-checkpoint Avg@32, while the scheduler comparison runs 100 iterations on one eight-B200 node.

**Results**: Table 2 Qwen3-4B-Base MC64 throughput increases from 9.5k to 15.8k learner response tokens/s (1.66×), with AIME24 Avg@32 unchanged at 25.00%; MC1 rises from 8.1k to 16.4k (2.03×), with 23.33→23.44%. The thinking-disabled 4B MC64 row reaches 3.82× throughput, but accuracy is 54.69% versus 54.90%; m=4,16,64 perform similarly in the staleness sweep.

**Conditions and limitations**: Throughput gains do not imply uniformly higher accuracy: 8B-Base MC1 changes from 28.44% to 27.50%. The experiments use one eight-GPU node and sparse/Monte Carlo estimators rather than asynchronous dense full-vocabulary KL; current-prefix action-level correction does not remove stale trajectory-prefix distribution shift.

**Datasets**: DeepMath-103K filtered subset; AIME 2024; AIME 2025; AMC 2023

**Implementation conditions**: Common experiments use batch 256, minibatch 64, learning rate 3e-6, prompt/response limits 2048/16384, temperature 1.0 and 200 iterations; scheduler comparisons use 100 iterations. Each run uses one eight-B200 node and takes roughly 1–12 h; concurrent schedules reserve one teacher GPU and split the remaining seven into four rollout and three learner GPUs. The author revision db19a56106a8902d15b16ccfb383bd222e3e36d0 has a 7-file selection covering KL/packing tests and integration-test runner; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2606.24143v1. HTML Sections 3–7 and Limitations; Tables 2–5; Appendices B–D and G, Table 7; matching PDF first page.

[Data protocol](data-protocols.md#asyncopd)

## NAIL / Noisy Expert OPD

**Behavior Cloning is Not All You Need: The Optimality of On-Policy Distillation for Noisy Expert Feedback** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2606.30923v1) · [PDF](https://arxiv.org/pdf/2606.30923v1) · [Formal](https://neurips.cc/virtual/2026/poster/150673) · [Code](https://github.com/plau666/NAIL)

**Contribution**: The paper separates offline behavior cloning from online imitation with a noisy expert: exponential horizon dependence can arise offline, whereas online teacher queries permit polynomial dependence, with stronger conditions needed for horizon-free guarantees. Empirical NAIL variants control the query distribution through greedy student prefixes.

**Mechanism**: The theoretical NAIL algorithm aggregates policies and queries a noisy expert on learner-visited states. The experiments instead optimize stopped-prefix forward- or reverse-KL surrogates: NAIL-F samples a teacher token as a local hard label at a greedy student prefix, while NAIL-R samples an auxiliary student action for local KL estimation; neither is a literal implementation of the theoretical exponential-weights update.

**Experimental protocol**: Synthetic nanoGPT models add 31 integers modulo 7 under absorbing suffix corruption eta=0 or 0.2, using a fixed 3M training-prompt subset and 5,000 clean validation prompts. Gemma3-1B-IT teaches Gemma3-270M-IT on 400K TinyGSM prompts, with teacher temperatures 1 and 4; GSM-8K uses zero-shot greedy exact match, and curves aggregate three training seeds.

**Results**: For modular addition at eta=0.2, NAIL-F/R reach perfect accuracy while offline BC and sampled-prefix OPD fail even beyond 1M expert interactions; Figure 2 extends training to 3M trajectories. On GSM-8K, the temperature-4 teacher has 0% test accuracy and only NAIL variants learn above the 9.09% vanilla student; under temperature 1, forward-KL online variants reach roughly 40%, rather than universally requiring greedy prefixes.

**Conditions and limitations**: The finite-policy-class theory assumes idealized corruption, often known; unknown-corruption guarantees restrict the clean expert to deterministic policies, and horizon/class-size tradeoffs remain. Empirical greedy-prefix surrogates differ from the literal theoretical noisy-student objective; online GSM-8K runs take about 24 h versus offline 3 h in the reported naive setup, so interaction efficiency is not a matched wall-clock speedup.

**Datasets**: Synthetic modular addition C7; TinyGSM filtered subset; GSM-8K test

**Implementation conditions**: Synthetic training uses batch64, Adam lr1e-5,2000 warmup iterations and one pass over3M prompts. GSM-8K uses one epoch, batch64, AdamW lr1e-4, bf16 and LoRA rank128/alpha256; RTX6000 Pro synthetic runs total50 GPUh, while A10040GB GSM-8K runs total about1300 GPUh (online about24h/run, offline3h/run). The author revision 998afd0e7530efffeb769fa0af9718de901a3c31 has a 2-file selection covering Python/shell interfaces from verified immutable directory items: gsm/gsm_utils.py, gsm/trainers/mixed_kl.py; 4 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2606.30923v1. Sections 4–7, Algorithm 1, Figure 1; Appendices A.1.1–A.1.4 and A.2–A.3, Figures 2–4; matching PDF p. 1.

[Data protocol](data-protocols.md#nail--noisy-expert-opd)

## PRISM / Beyond SFT-to-RL

**Beyond SFT-to-RL: Pre-alignment via Black-Box On-Policy Distillation for Multimodal RL** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2604.28123v3) · [PDF](https://arxiv.org/pdf/2604.28123v3) · [Formal](https://neurips.cc/virtual/2026/poster/153111) · [Code](https://github.com/XIAO4579/PRISM)

Formal title: Beyond SFT-to-RL: Pre-alignment via Black-box On-policy Distillation for Multimodal RL

Read-version authors: Sudong Wang; Weiquan Huang; Xiaomin Yu; Zuhao Yang; Hehai Lin; Keming Wu; Chaojun Xiao; Chen Chen; Wenxuan Wang; Beier Zhu; Yunjian Zhang; Chengwei Qin

Official-program authors: Sudong Wang; Weiquan Huang; Xiaomin Yu; Zuhao Yang; Hehai Lin; Keming Wu; Chaojun Xiao; CHEN CHEN; Wenxuan Wang; Beier Zhu; Yunjian Zhang; Chengwei Qin

**Contribution**: PRISM inserts a black-box distribution-alignment stage between multimodal SFT and outcome-reward RL. Teacher-generated reference responses supervise an adversarial discriminator that gives directional feedback to current-policy responses, so the core alignment stage is distinct from ordinary offline SFT or reference-KL regularization.

**Mechanism**: A MoE discriminator is assembled from four Qwen3-VL-2B experts with top-2 routing, scoring visual captions and reasoning traces separately. Bradley–Terry reference-versus-rollout training alternates with GRPO-style policy updates using a 0.5/0.5 combined discriminator score; alignment deliberately sets reference KL coefficient to zero, then switches to answer/format RLVR.

**Experimental protocol**: Qwen3-VL-4B/8B undergo one SFT epoch on 1.26M public plus 107K curated demonstrations, 500 alignment steps on 6K held-out curated samples, and up to 1500 RLVR steps on roughly2K difficulty-filtered samples. Seven multimodal benchmark scores are averaged; GRPO, DAPO and GSPO are compared, and all stages use eight H100-SXM5-80GB GPUs.

**Results**: Table1 PRISM+GRPO mean accuracy is66.2% versus SFT+GRPO61.8% for4B, and69.3% versus63.3% for8B, gains of4.4 and6.0 percentage points. Table2 replacing the MoE discriminator with a dense4B model reduces the4B mean to62.8%; removing SFT reduces it to49.4%, while alignment alone is57.2%, below the original Instruct59.7%.

**Conditions and limitations**: Alignment adds500 steps and simultaneous generator/discriminator costs, so final gains are not a matched-total-compute comparison. Reference curation starts from public benchmarks and may append ground truth during regeneration; overlap/deduplication with evaluation and the RLVR checkpoint-selection validation split are not specified, and the structured caption/reasoning decomposition limits transfer to other response formats.

**Datasets**: 1.26M public multimodal demonstrations; 113K Gemini3 Flash curated demonstrations; MathVista testmini; MathVerse testmini; MathVision testmini; WeMath testmini; MMMU val; MMMU-Pro overall; HallusionBench

**Implementation conditions**: SFT is one epoch with lr1e-5 and maximum8192 tokens; alignment is500 steps with generator/discriminator lr1e-6, batch4,16 rollouts, response limit6144 and KL coefficient0. RLVR uses up to1500 steps, batch32,16 rollouts and response limit8192; all stages run on eight H100-SXM5-80GB GPUs, without a matched total GPU-hour comparison. The author revision 6079044b69b5d69f0ffada2997cfee8433b79471 has a 3-file selection covering Python/shell interfaces from verified immutable directory items: scripts/train/experiment/launch.sh, scripts/train/experiment/qwen3_vl_prism.sh; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2604.28123v3. Sections3–4, Tables1–2; AppendixA/Table3, AppendixB/Table4, AppendixE; matching PDF p.1 and arXivv3 metadata.

[Data protocol](data-protocols.md#prism--beyond-sft-to-rl)

## Rock Tokens

**Cornerstones or Stumbling Blocks? Deciphering the Rock Tokens in On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.09253v1) · [PDF](https://arxiv.org/pdf/2605.09253v1) · [Formal](https://neurips.cc/virtual/2026/poster/152055) · [Code](https://github.com/YuxuanJiang1/Rock-Token)

**Contribution**: Studies persistently high-loss Rock Tokens in on-policy distillation by separating frequency-weighted loss, contextual consistency, inference-time token knockout and training-time local loss masking. The intervention masks loss terms rather than deleting vocabulary items or freezing model parameters.

**Mechanism**: An offline forward-KL/CE warm start uses 20K teacher trajectories, followed by reverse-KL distillation on student rollouts from a separate10K-prompt slice; Rock Score multiplies token frequency by mean loss with an additional context-consistency filter. Equation 19 sets Rock-associated token/window weights to zero against frequency/window-length-matched random controls, whereas inference knockout separately sets one token's logit to negative infinity.

**Experimental protocol**: Qwen3-30B-A3B-Instruct-2507 teaches Qwen3-4B-Instruct-2507 with thinking disabled; detection uses 500 MATH-500 trajectories, a 100-token core and200 screened candidates for MATH-500/IFEval knockout. AIME24/25 and HMMT25-Feb contain30 problems each,90 total, aggregated as Pass@1 across five independent decoding runs rather than five training seeds.

**Results**: Read-v1 Figure 2 gives median Rock-occurrence density18.5%, with the top100 tokens covering approximately 60% of distillation loss; the seven MATH-500 and three IFEval Strong-Pillar identifications are exploratory, with zero individual rejections after Bonferroni or BH correction in Appendix D.2. Figure 5 retains more reasoning performance under Rock masking than random masking, but Section 4.3 still acknowledges an accuracy gap from full OPD rather than cost-free removal. Section 4.3 reports1.7× wall-clock speedup while Section 7 reports1.4×; this unresolved conflict prevents selecting either as a definite performance promise.

**Conditions and limitations**: Single-token knockout permits synonymous or structural substitutions and cannot prove that the underlying function is useless; individual Pillars are not multiplicity-confirmed discoveries, and the pooled sign test retains its statistical assumptions. Read v1 studies one 30B-to-4B pair, and Adam second-moment suppression remains a hypothesis rather than an established causal mechanism. Figure 5 says200 steps correspond to 8,000 prompts, which is not reconciled with Appendix C's global batch 4/four rollouts, so training exposure is not reconstructed from that caption.

**Datasets**: OpenThoughts3 (20K warm-start/10K on-policy prompts); MATH-500; IFEval; AIME24/25; HMMT25-Feb

**Implementation conditions**: Stage 1 uses a four-H100 80GB node, batch 128, one epoch, learning rate2e-5 and length 16384; Stage 2 uses the same node with batch 4, four responses, one epoch, learning rate2e-6 and generation cap 8000. Section 4.3/Section 7 conflict on 1.7×/1.4× wall-clock speedup, Figure 5's step/prompt counts remain unresolved, and full GPU-hours/control compute matching are unknown. The author revision ed88d18d68cdae78d4cf6c2cfafc3b481656f3cc has a 2-file selection covering Python/shell interfaces from verified immutable directory items: rock_detection/decode_rock_tokens.py, rock_detection/rock.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2605.09253v1. Section 2 Equations 1–16/Figure 2; Section 3 Figure 4; Section 4 Equation 19/Figure 5; Section 5; Appendices A/C/D Table 1; Section 7.

[Data protocol](data-protocols.md#rock-tokens)

## D-OPSD (image diffusion)

**D-OPSD: On-Policy Self-Distillation for Continuously Tuning Step-Distilled Diffusion Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.05204v1) · [PDF](https://arxiv.org/pdf/2605.05204v1) · [Formal](https://neurips.cc/virtual/2026/poster/153949) · [Code](https://github.com/vvvvvjdy/D-OPSD) · [Project](https://vvvvvjdy.github.io/d-opsd/)

Read-version authors: Dengyang Jiang; Xin Jin; Dongyang Liu; Zanyi Wang; Mingzhe Zheng; Ruoyi Du; Xiangpeng Yang; Qilong Wu; Zhen Li; Peng Gao; Harry Yang; Steven C.H. Hoi

Official-program authors: Dengyang Jiang; Xin Jin; Dongyang Liu; Zanyi Wang; Mingzhe Zheng; Ruoyi Du; Xiangpeng Yang; Qilong Wu; Zhen Li; Peng Gao; Harry Yang; Steven Hoi

**Contribution**: Recasts concept/style adaptation of few-step image diffusion models as self-distillation on states visited by the current student, using paired target images only to strengthen teacher conditioning while preserving the student's original sampling path. Core scope follows the actual student trajectory and teacher velocity target rather than the on-policy title.

**Mechanism**: Starting from Gaussian noise, the text-conditioned student follows the test-time solver for 4 or 8 steps; an EMA teacher uses text-plus-target-image context to predict velocities at the same student states, and Equation 7 minimizes stop-gradient velocity MSE, also detaching state transitions. Algorithm 1 updates the EMA teacher after each student update; Appendix C replaces the language weights inside teacher Qwen3-VL with Qwen3-4B weights to reduce conditioning-feature mismatch.

**Experimental protocol**: Z-Image-Turbo 6B and FLUX.2-klein 4B are evaluated on small DreamBooth-style LoRA adaptation and a larger setting using 25K private anime images; the latter computes FID and related scores from 2K training-set prompts, not an independent holdout. Small-data evaluation paraphrases training captions and uses four groups of novel-context prompts, measuring DINO/LPIPS distance, VLM concept consistency, CLIP, private quality/aesthetic scores and GenEval/DPG retention.

**Results**: For Z-Image-Turbo in Table 1, D-OPSD obtains CLIP-S/Quality-S of 0.3664/3.7965 versus 0.3043/3.5088 for the base model; PSO still has better DINO-D/LPIPS-D at 0.0570/0.4974 than D-OPSD at 0.0823/0.5803, so there is no across-metric dominance. In Table 2's larger-data setting, D-OPSD improves Z-Image FID from 48.6858 to 40.4938 but reduces GenEval from 0.7543 to 0.7170 and DPG from 84.7645 to 84.1116; Figure 5 separately compares target-image SFT, teacher-sample SFT, fixed offline distillation and on-policy distillation.

**Conditions and limitations**: The anime corpus and quality/aesthetic reward model are internal resources; distances on 2K training prompts do not establish generalization to new images, and paraphrased prompts are not a new-concept split. Although Table 2 is headed full-finetuning, Appendix C explicitly retains rank 64 LoRA for FLUX.2-klein's larger-data setting, so both backbones must not be described as fully updated. The body byline Steven C.H. Hoi and official-event Steven Hoi are preserved separately, and read-v1 results are not presented as later-v3 or proceedings-final results.

**Datasets**: DreamBooth-style concept images and small stylized sets; In-house 25K anime images; GenEval; DPG

**Implementation conditions**: Each small-data run uses one H800 for 1K steps, batch 4 and rank 64/alpha 128 LoRA; larger-data runs use 32 H800 GPUs for 10K steps at batch 256. Larger-data Z-Image unfreezes the full diffusion backbone while FLUX remains LoRA; complete wall time, GPU-hours and baseline sweep costs are not reported. The author revision dd806d22b545dbcafdc549329ad7da22f080b1d0 has a 4-file selection covering Python/shell interfaces from verified immutable directory items: flux2-klein_self-distill-edit/train_dopsd.py, flux2-klein_self-distill-edit/utils.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2605.05204v1. Section 2.2 Equations 3–7 and Algorithm 1; Section 3 Tables 1–2 and Figure 5; Section 4; Appendices C–D.

[Data protocol](data-protocols.md#d-opsd-image-diffusion)

## d-OPSD (Self-future dLLM)

**Learning from the Self-future: On-policy Self-distillation for dLLMs** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2606.18195v1) · [PDF](https://arxiv.org/pdf/2606.18195v1) · [Formal](https://neurips.cc/virtual/2026/poster/153722) · [Code](https://github.com/xingzhejun/d-opsd-code) · [Project](https://xingzhejun.github.io/publications)

**Contribution**: Applies on-policy self-distillation to diffusion language models: the student generates a full denoising trajectory and the teacher partially reveals its final answer at each step, using the student's own future output as privileged context. Supervision is concretely the mean full-vocabulary reverse KL over selected positions at each denoising step, not an unqualified KL over a complete joint transition distribution.

**Mechanism**: The default freezes the initial model as teacher, reveals25% of currently masked positions using the student's final output, and supervises teacher-confident positions; the reveal ratio, position top-k and vocabulary Top-K are distinct. Each prompt samples up to 8 trajectories until a correct answer appears, with correct-only loss by default and Sudoku selection above 0.25; pointwise vocabulary-level KL contributions are clipped at 0.05.

**Experimental protocol**: LLaDA-8B-Instruct is trained/evaluated on GSM8K, MATH500, three-number Countdown and4×4 Sudoku; math uses 256/512-token evaluation and planning128/256, with block length 32 and half as many denoising steps as response tokens. Evaluation occurs every25 steps before 501 and reports the best result; main-table diffu-GRPO/SFT scores are taken from their source paper while some other baselines are reevaluated, not all rerun under one hardware/seed budget.

**Results**: Table 1 gives GSM8K at 256 tokens as81.0 versus base76.0 and diffu-GRPO79.8; MATH500 at 512 tokens is 37.8, below diffu-GRPO39.2, so not every setting wins. Table 2 gives d-OPSD update counts425/100/175/425 for GSM8K/MATH500/Countdown/Sudoku versus source-paper diffu-GRPO7700/6600/5000/3800, measuring updates rather than wall time. Table 7 favors teacher-selected positions81.0 over student-selected78.6, but Section 4.5 still reports post-peak collapse and the unclipped variant falls to 69.37 at step 500.

**Conditions and limitations**: Correct-trajectory filtering requires task ground truth or a scorer, so this is not label-free learning; future-answer revelation is teacher-only training privilege. An independent selection split, training sample counts and the exact Sudoku score definition are not fully established in the read-v1 setup, so Sudoku values are not assumed to be whole-board success rates; Overlap Top-K is a distributional diagnostic rather than proof of knowledge creation. Four-GPU distillation versus eight-GPU RLVR reproduction, best-checkpoint selection and late collapse limit universal efficiency/stability claims.

**Datasets**: GSM8K; MATH500; Countdown (three numbers); 4×4 Sudoku

**Implementation conditions**: Distillation uses four NVIDIA GPUs of unspecified type, TRL/AdamW, learning rate5e-6 and LoRA rank 128/alpha 64; the RLVR curve reproduction uses eight GPUs. Main-table training runs up to 500 steps, with up to 8 correctness-seeking samples and teacher passes across denoising steps contributing cost; no unified wall time/GPU-hours support converting update savings into equal-budget speedup. The author revision a3870ada165dc1677cd46264dd1a3a1075e68fc3 has a 3-file selection covering GRPO trainer and GSM launcher; 1 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2606.18195v1. Section 3 Equations 6–12; Section 4 Tables 1–9 and failure modes; Appendices C.1–C.3/D.1–D.2/E Tables 10–11.

[Data protocol](data-protocols.md#d-opsd-self-future-dllm)

## MPOPD

**Proposing Better Rollouts for On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2610.36477v2) · [PDF](https://arxiv.org/pdf/2610.36477v2) · [Formal](https://neurips.cc/virtual/2026/poster/155190) · [Code](https://github.com/csr16/MPOPD)

**Contribution**: Treat rollout-policy design as an optimization target to reduce compounding teacher–student support mismatch.

**Mechanism**: A local teacher-support trust region yields a geometric student/teacher mixture; a full proposal model approximates it for single-model rollout generation. Student updates use teacher top-16 reverse-KL targets with clipped prefix importance weights, then one proposal update starts from the newly updated student.

**Experimental protocol**: Qwen3-4B-Instruct-2507 teaches 1.7B/4B Base students across eight mathematics, three knowledge-QA and five medical benchmarks; training uses DAPO-Math-17K, ARPO-10k or 5K medical examples. Math uses avg@32 except OlympiadBench avg@8; knowledge uses avg@8 and medical greedy avg@1, with two GH200s, learning rate3e-6 and training responses capped at4096.

**Results**: The 4B eight-math average improves OPD28.46→35.37%, versus VETO31.06%, while mean length falls16.33K→9.63K tokens. The 1.7B AIME24 score12.50 remains below ExOPD12.92; measured peak memory rises123.65→141.99GB and average wall-clock training overhead is about13%.

**Conditions and limitations**: Proposal rollouts differ from exact current-student rollouts; clipped importance weights do not establish unbiased correction. A full extra model, fixed tilt and clipping threshold add overhead and choices, all studied families are Qwen3, and main-text knowledge batch128 conflicts with AppendixA.1/Table5 batch256; independent validation, seed replication and per-source licences are unspecified.

**Datasets**: DAPO-Math-17K; ARPO-10k; M23K: 5K training subset; AIME24/25/26, AMC23, HMMT25 February/November, Minerva, OlympiadBench; GPQA-Diamond, ARC-Challenge, MMLU-Pro; PubMed, MedQA, Lancet, NEJM, MedX

**Implementation conditions**: Two GH200 GPUs,one rollout per prompt,temperature0.8/top-p1,prompt2048/response4096,learning rate3e-6/weight decay0.1. AppendixTable5 batches are256 math/knowledge and128 medical,whereas the main text says128 for knowledge; total main steps/epochs and complete teacher-query cost are unreported. The author revision dd2fc38682a8e36f9e412b990d7f058f61e44705 has a 5-file selection covering PPO loss algorithms and Ray trainer; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2610.36477v2. Sections3–4; Equations3–9; Algorithm1; Tables1–5; AppendixA.1–A.2/B.1–B.4/C

[Data protocol](data-protocols.md#mpopd)

## Rethinking OPSD

**Rethinking On-Policy Self-Distillation for Thinking Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2607.05184v2) · [PDF](https://arxiv.org/pdf/2607.05184v2) · [Formal](https://neurips.cc/virtual/2026/poster/152392) · [Code](https://github.com/princeton-pli/rethinking-opsd-for-thinking-models)

**Contribution**: Report a negative result: privileged-context self-distillation can degrade long-budget thinking-model reasoning even when ordinary OPD helps.

**Mechanism**: A frozen copy of the initial student reads a full reference solution or final answer while the student samples without that context; generalized JSD with mixture0.5 supervises sampled completion tokens. Controls vary context density, thinking during training and unprivileged larger-teacher OPD; fork/lock and revision markers are diagnostics rather than causal interventions.

**Experimental protocol**: Use15K OpenThoughts examples from a cleaned29,439-row pool or15K Countdown examples with500 held out; each AIME24/AIME25/HMMT25 benchmark has30 problems and16 sampled answers. One-epoch training caps completions at4096, whereas main evaluation allows38,912; eight H10080GB GPUs use batch64, with three training seeds42–44 for robustness.

**Results**: Seed42 Qwen3-1.7B mean avg@16 falls0.372→0.308; ordinary OPD reaches0.392 but gold-context OPD0.350. All15 replicated OPSD runs fall below their bases, although OLMo's pooled confidence interval includes zero; in Countdown, thinking OLMo instead improves0.679→0.695.

**Conditions and limitations**: The study offers no fix or causal mechanism proof and does not test training completions matched to32K–38K evaluation or continual learning. Higher answer diversity does not imply better coverage: the90-problem OPD versus privileged-OPD comparison has McNemar p=1.00, and pass@16 is not shown to decline.

**Datasets**: Ashkchamp/Openthoughts_math_filtered_30K: cleaned29,439;15K training; jasonrqh/Countdown-CoT-20k:15K training/500 evaluation; AIME2024; AIME2025; HMMT2025

**Implementation conditions**: One epoch,batch64,one completion,temperature1/top-p1,seed42 default,FSDP,bf16; eight H10080GBs use5e-6 learning rate except Qwen3-8B2e-6. Prompt cap25000 and response cap4096 differ from evaluation38912; Qwen/OLMo thinking evaluation uses0.6/0.95 and instruction Qwen0.7/0.8. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

Read version: arXiv 2607.05184v2. Sections2–4/7; Tables1–3; AppendixB Tables6–11/C.4 Table20/D.1 Table21

[Data protocol](data-protocols.md#rethinking-opsd)

## GRGC

**Revisiting On-policy Adversarial Black-Box Distillation: Calibrating Groupwise Reward Geometry for Effective Advantage Construction** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2609.39757v1) · [PDF](https://arxiv.org/pdf/2609.39757v1) · [Formal](https://neurips.cc/virtual/2026/poster/155928) · [Code](https://github.com/2018cx/GRGC)

Read-version authors: Xiao Cui; Mo Zhu; Yulei Qin; Wengang Zhou; Yuze Wu; Houqiang Li

Official-program authors: Xiao Cui; Mo Zhu; Yulei Qin; Yuze Wu; Wengang Zhou; Houqiang Li

**Contribution**: Improve on-policy black-box adversarial distillation by conditioning the geometry of critic rewards within each student's response group.

**Mechanism**: A Bradley–Terry critic compares each teacher response against eight student responses from the same prompt. Add mean-anchored discrete Gaussian-quantile squared-Wasserstein calibration to critic training,then standardize student rewards,apply sign(z)|z|^1.5,and form GRPO advantages; this is sequence-level adversarial behavioral matching without teacher token logits.

**Experimental protocol**: GPT-5-Chat or Doubao-Seed-2.0 text teaches Qwen2.5 1.5B/3B and Llama3.2 1B/3B on processed LMSYS or Dolly. Use one supervised warmup plus one adversarial epoch,batch128,learning rate1e-6,eight A100s,and held-out LMSYS479/Dolly500/SelfInst242/Vicuna80; Qwen2.5-72B supplies relative scores and reference-based win rates.

**Results**: For GPT-5/LMSYS/Qwen2.5-3B,the LMSYS relative score improves GAD48.44→50.19 and win rate25.1→45.3%; these are judge metrics,not task accuracy. Critic calibration alone initially scores47.52 below GAD48.44,while both components reach50.19; measured added module overhead is0.06–0.11% over GAD,not over SeqKD or the full teacher-data pipeline.

**Conditions and limitations**: Teacher behavior and critic ordering can be wrong; geometry conditioning does not establish semantic correctness or token-KL equivalence,and adversarial rollouts remain slower than SeqKD. Exact retained training counts,independent validation and complete asset permissions are unspecified; PDF/HTML place Wengang Zhou before Yuze Wu while metadata/official records reverse them.

**Datasets**: GAD-processed LMSYS-Chat subset;479 held-out examples; MiniLLM-processed Dolly training data;DollyEval500; SelfInst242; VicunaEval80

**Implementation conditions**: Main training uses one warmup plus one adversarial epoch,batch128,learning rate1e-6,group8,temperature0.8,KL weight0.001,OT weight0.01 and power1.5 on eight A100s. Prompt/response caps are2048/1536,with Doubao teacher responses2048; the0.06–0.11% module overhead excludes the absolute SeqKD and teacher-generation comparison. The author revision 43b6f772e70849316b6597e431c95ab3b2ccf418 has a 4-file selection covering model-service and container launchers; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2609.39757v1. Sections3.1–4.2; Equations1/3–9; Tables1–8; AppendixE Algorithm1/F/G.1/G.5–G.6/J

[Data protocol](data-protocols.md#grgc)

## SEAD

**SEAD: Competence-Aware On-Policy Distillation via Entropy-Guided Supervision** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2606.28562v1) · [PDF](https://arxiv.org/pdf/2606.28562v1) · [Formal](https://neurips.cc/virtual/2026/poster/155569)

Read-version authors: Chia-Hsuan Lee; Zelei Cheng; Yu Wang; Renkun Ni; Sambit Sahu; Shi-Xiong Zhang; William Campbell

Official-program authors: Michael Lee; Zelei Cheng; Yu Wang; Renkun Ni; Sambit Sahu; Shi-Xiong Zhang; William Campbell

**Contribution**: SEAD allocates teacher supervision on student-generated trajectories across tokens, training phases and prompt difficulty. Joint teacher/student entropy selects reverse-KL, forward-KL or skipped token positions, while annealing and an easy-to-hard curriculum alter the supervision schedule.

**Mechanism**: The stated 50/40/10 zone configuration skips jointly low-entropy tokens, applies RKL where the teacher is confident but the student uncertain, and FKL where the teacher is uncertain. The FKL coefficient decays by cosine from0.8 to0; AppendixB.2 implements a static initial-student difficulty ordering from eight scored rollouts per prompt, which differs from the main eligible-set curriculum formulation.

**Experimental protocol**: OLMo7B/32B and Nemotron8B/49B student/teacher pairs use a deduplicated DAPO-Math-17K source. Training runs one epoch, batch96, one rollout per prompt, temperature0.7 and response limit16,384 on32 H100-80GB GPUs; evaluation mixes greedy Pass@1 with a competition metric called Pass@32 but defined as average success across32 samples.

**Results**: Table1 OLMo mean score is64.0 versus vanilla OPD59.2, a4.8-point gain; Table2 gives full64.00, curriculum-only63.38 and annealing+curriculum63.97. Gains are not uniform: the full model scores AIME24 score53.9 versus token-zones+annealing54.5 and Olympiad62.1 versus62.5, so the main table does not show every component is necessary for every task.

**Conditions and limitations**: The source has unresolved objective, curriculum and sparsity descriptions:50% skipped conflicts with a20%-active sentence, and Figure1's Zone-C mixture differs from Equation4's scaled-FKL term. Initial difficulty scoring needs answer correctness and extra rollouts; exact retained data counts, validation/checkpoint selection, seeds and complete end-to-end costs are unreported, and the read/formal first-author strings differ without an established personal alias.

**Datasets**: DAPO-Math-17K deduplicated source; MATH-500; Minerva-Math; OlympiadBench; AMC2023; AIME2024; AIME2025

**Implementation conditions**: The inspected source promises asset references when code is released but provides no verified author code URL. The literal read byline begins Chia-Hsuan Lee, while the official-program byline begins Michael Lee; both ordered lists are retained without inferring a personal rename.

Read version: arXiv 2606.28562v1. PDF p.1; HTML Sections2–4, Tables1–2, Figure1/2, Section6, AppendixB.1/Table4 and B.2, AppendixC/Table5.

[Data protocol](data-protocols.md#sead)

## VC-OPD

**VC-OPD: Visual Counterfactual On-Policy Distillation for Grounded Vision-Language Reasoning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2610.14939v1) · [PDF](https://arxiv.org/pdf/2610.14939v1) · [Formal](https://neurips.cc/virtual/2026/poster/152275)

**Contribution**: VC-OPD weights teacher feedback by visual dependence on student-generated responses. A factual teacher determines the local distillation direction, while a counterfactual-image teacher evaluation modulates its magnitude rather than supplying a different target.

**Mechanism**: After correctness-filtered teacher SFT warm-start, the same student trajectory is scored under its original image and a weakened image, by default60% patch dropout. The factual-minus-counterfactual teacher log-probability gap passes through a sigmoid and response-level mass normalization; the resulting nonnegative weight scales a factual teacher/student advantage.

**Experimental protocol**: Main Qwen2.5-VL3B/7B students receive7B/32B teachers on approximately39K ViRL39K problems, with additional Qwen3-VL and InternVL3.5 tests. Seven benchmark exact-match scores use the paper's @8 setting and temperature1.0; the200-step stage-II comparison runs on four A800 GPUs, but GRPO and VC-OPD learning rates/rollout counts differ.

**Results**: Table1 seven-task means for7B→3B are48.87% versus RKL46.64%, an absolute2.23-point gain (4.78% relative);32B→7B is57.41% versus54.76%. Removing warm-start gives47.73%, removing mass normalization48.36%, and a mismatched image gives44.36%; at Geo3K32%, time-to-target is7.2 h versus14.5 h despite approximately20% extra time per step.

**Conditions and limitations**: Visual dependence is not reasoning importance, and heuristic image corruption is not a perfect causal intervention. Warm-start retention size, validation/checkpoint selection, train/test overlap and the precise @8 aggregation are not established; warm-start/on-policy costs and external-method comparisons are not uniformly controlled.

**Datasets**: ViRL39K; Geometry3K; MathVista; MathVerse; We-Math; MMMU-Pro; LogicVista; Super-CLEVR Counting

**Implementation conditions**: No author code URL is identified in the inspected primary source; arXiv rendering-feedback GitHub links are not paper code. Dataset/model/software permissions are separate from the paper's CC BY4.0 licence.

Read version: arXiv 2610.14939v1. PDF p.1; HTML Sections3–4, Tables1–2 and5, Section6; AppendixB/Tables6–7, D/Table8, G/Table11 and H.

[Data protocol](data-protocols.md#vc-opd)

## LGR / Supervision Fidelity Decay

**Your Teacher Can’t Help You Here: Combating Supervision Fidelity Decay in On-Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.30833v1) · [PDF](https://arxiv.org/pdf/2605.30833v1) · [Formal](https://neurips.cc/virtual/2026/poster/154216) · [Code](https://github.com/zui-jiang/LGR)

Read-version authors: Yanjiang Liu; Jie Lou; Xinyan Guan; Yuqiu Ji; Hongyu Lin; Ben He; Xianpei Han; Le Sun; Xing Yu; Yaojie Lu

Official-program authors: Yanjiang Liu; Jie Lou; Xinyan Guan; Yuqiu Ji; Hongyu Lin; Ben He; Xianpei Han; Le Sun; XingYu Li; Yaojie Lu

**Contribution**: LGR studies the deterioration of teacher feedback along long student-generated prefixes and augments reverse-KL distillation with one-step lookahead confidence. It compares candidate actions by the teacher's peak probability at the next position, rather than treating current teacher confidence as invariant to student behavior.

**Mechanism**: High-student-entropy positions receive group-normalized confidence scores over candidate continuations; other positions retain ordinary reverse-KL. Tree attention shares prefix work, with eight practical segments and Table4 defaults K8, entropy threshold0.2 and confidence weight1.0; the optional top-k loss uses a separately described renormalized union of student/teacher top10 tokens.

**Experimental protocol**: DeepSeek-R1-Distill-Qwen1.5B students use SkyWork-OR1-Math7B for math and DeepCoder14B for code; the7B student uses a32B teacher. Polaris and the named DeepScaler code source feed300 updates, batch128, one rollout, temperature1 on32 H20 GPUs; six benchmarks report mean@8 and pass@8, with evaluation lengths39k math/36k code.

**Results**: Table1 LGR mean@8 is33.18% versus OPD9k31.57% for1.5B and48.35% versus45.78% for7B;7B AIME24 decreases62.08→61.67. Table2 at3k generation LGR AIME26 is27.50% versus OPD32.92%, while at39k it is34.92% versus30.00%; gamma10 also degrades results and yields repetitive confidence-seeking behavior.

**Conditions and limitations**: The reported~1000× factor is an analytic tree-attention comparison against naive repeated candidate prefills, not measured end-to-end OPD throughput; GRPO rows are separately pretrained public RL checkpoints. The sampled-token teacher-log-probability variance proof uses an unjustified−log|V| lower range without a probability floor, and the uniform-target RKL sharpening interpretation does not follow from KL(p||Uniform)=log|V|−H(p); these concerns are distinct from the valid elementary max-p lower bound.

**Datasets**: Polaris mathematics training source; DeepScaler code dataset (paper's name); AIME2024; AIME2025; AIME2026; HMMT2025 February; HMMT2026 February; LiveCodeBench v6

**Implementation conditions**: An existing6-file selection at author LGR commit6c75a64485b9cfc0b008de9fdc1e103550486ed4 has verified README identity,launchers,gateway,loss and member SHA/CRC. Full loss/gradient equivalence,dependencies and environment beyond this selection require separate review. README states root MIT and Slime/SGLang Apache-2.0;full LICENSE files and the submodule tree are outside the selection. Preserve read-author Xing Yu separately from programme-author XingYu Li.

Read version: arXiv 2605.30833v1. Local PDF pp.1,3,5–10,13–14,22–23; Sections2–4, Tables1–4, AppendixA andE/F.1–F.2.

[Data protocol](data-protocols.md#lgr--supervision-fidelity-decay)

## SSPO

**Beyond Outcome Rewards: Step-Level Self-Distilled Policy Optimization for Deep Search Agents** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2608.12764v1) · [PDF](https://arxiv.org/pdf/2608.12764v1) · [Formal](https://neurips.cc/virtual/2026/poster/154780) · [Code](https://github.com/hkust-nlp/SSPO)

**Contribution**: SSPO uses privileged self-teacher probabilities on student-generated search steps to modulate GRPO credit. It targets incorrect trajectories while leaving correct trajectories' GRPO advantages unreweighted, rather than directly imitating a privileged teacher's shortened search behavior.

**Mechanism**: A step combines Thought and Action tokens; its joint teacher/student likelihood ratio is stop-gradient and converted to a positive, upper-capped weight min(exp(sign(A)×Delta),1.2). Evidence anchors and the student's incorrect answer condition the teacher, which is refreshed from the policy every50 steps; outcome advantage supplies direction and teacher-derived weights modulate magnitude.

**Experimental protocol**: Qwen3-8B cold-start uses approximately4000 correct English GPT-OSS-120B trajectories and1000 SFT updates, followed by roughly6000 DeepForge QA pairs, batch64 and8 rollouts per question. Main results evaluate BrowseComp, text-only GAIA and FRAMES; component ablations use BC-Sub at50 steps, separately from the100-step main SSPO comparison.

**Results**: Table3 mean accuracy is46.0% for SSPO versus43.6% for GRPO and41.2% cold-start; BrowseComp is15.7 versus13.6, with mean turns39.4 versus38.0. Table4 BC-Sub step-weighting scores14.5% versus token weighting11.8% and GRPO12.8%; Figure1 shows100-step SSPO matching GRPO200 on GAIA49.3% and exceeds it on BrowseComp/FRAMES.

**Conditions and limitations**: Correctness uses an LLM judge and web-backed tools, while evidence validation checks URL accessibility/title rather than proving every anchor correct or nonleaking. Experiments are English-only and8B-only; the approximately5% teacher-forward overhead claim is6.5% in Table9's step-time breakdown, excludes data/tool construction, and is not an end-to-end2× wall-clock result.

**Datasets**: Approximately4000 English cold-start search trajectories; Approximately6000 DeepForge QA pairs; BrowseComp; GAIA text-only; FRAMES; BC-Sub

**Implementation conditions**: Cold-start uses1000 updates, batch32 and lr1e-5; on-policy uses batch64, eight rollouts and lr1e-6, teacher refresh50, cap1.2, max128K context and100 steps. Two eight-accelerator nodes are reported with140GB memory wording but unspecified device type; Table9 assigns6.5% of step time to teacher logP, whereas text says approximately5%, with data/API construction costs unquantified. The author revision 64b37a31976ac63341532cae4d7468e0d9f76b2b has a 5-file selection covering Python/shell interfaces from verified immutable directory items: rl/agent_trainer.py, rl/agent_zero_var_trainer.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2608.12764v1. PDF p.1; HTML Sections3–4, Tables2–5; AppendicesB/D/E(Table9)/F/G/H; Figure1.

[Data protocol](data-protocols.md#sspo)

## RLRT

**Rebellious Student: Reversing Teacher Signals for Reasoning Exploration with Self-Distilled RLVR** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.10781v1) · [PDF](https://arxiv.org/pdf/2605.10781v1) · [Formal](https://neurips.cc/virtual/2026/poster/150786) · [Code](https://github.com/beanie00/self-distillation-analysis)

**Contribution**: Use teacher–student information asymmetry in reverse to reinforce successful student choices rather than imitate the privileged teacher.

**Mechanism**: The same model scores a sampled student token with and without a correct-rollout context. Only verified-correct trajectories receive clipped (student-probability/teacher-probability)^sign(advantage) weights mixed into GRPO; failed trajectories retain their original advantage, so this is teacher-derived credit rather than a KL-imitation loss.

**Experimental protocol**: Train four Qwen3 checkpoints on DAPO-Math-17K with eight rollouts per prompt, batch256, learning rate1e-6 and response cap20,480; evaluate six mathematics benchmarks at avg@16/pass@16 with cap38,912. Two B200s take about one day for Base4B/8B and2–3 days for Instruct4B/Qwen3-8B; the main Qwen3-8B table labels thinking off.

**Results**: On Qwen3-4B-Base, AIME24 avg@16 improves GRPO15.0→RLRT22.5 and pass@16 40.0→50.0. Instruct4B AIME24 avg@16 improves69.4→70.4 but pass@16 declines93.3→90.0; removing correctness gating causes collapse near step40.

**Conditions and limitations**: A correct final answer does not verify every teacher-divergent token or establish general causal reasoning gains. Baselines differ in advantage normalization and recommended learning rates; independent validation selection, exact retained training count and training-seed uncertainty are unspecified, while verifier noise and non-Qwen generalization remain open.

**Datasets**: DAPO-Math-17K; AIME2024/2025/2026; HMMT2026; AMC2023; MATH500; 100 DAPO diagnostic problems with8 rollouts each

**Implementation conditions**: An existing7-file selection at shared author-repository commitf067e2a80923c02f7385006c6020a5eef3eab9c5 is mapped to this work through the README RLRT2605.10781 link and core_algos.py reverse teacher-ratio/positive-advantage routing. It also includes earlier analysis tools and does not establish a complete RLRT environment. The core_algos.py header states Apache-2.0;full repository LICENSE,unselected configurations and submodule contents are unverified. No execution or reproduction.

Read version: arXiv 2605.10781v1. Sections3–6; Equations1–7; Table1; AppendixA/B Algorithm1/F Table3/G Table5

[Data protocol](data-protocols.md#rlrt)

## SaT

**Solver-as-Teacher: Solver-Guided On-Policy Post-Training Framework for PDE Foundation Models** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2611.37497v1) · [PDF](https://arxiv.org/pdf/2611.37497v1) · [Formal](https://neurips.cc/virtual/2026/poster/151443) · [Code](https://github.com/tum-pbs/Solver-as-Teacher)

**Contribution**: SaT uses a numerical solver to correct states visited by a PDE foundation model during its own autoregressive rollout. It distinguishes solver-derived on-policy dynamics targets from reference-trajectory fitting and approximate neural-teacher OPD.

**Mechanism**: A black-box solver branches multi-step targets from student states without differentiating through the solver. A weighted pointwise plus Sobolev loss mixes these targets with reference anchors: alpha 0 is pure on-policy SaT-0, alpha 0.5 is mixed SaT-.5, and alpha 1 is reference-only SaT-1.

**Experimental protocol**: Seven 2D/3D PDE tasks, six backbones and 24 model–task pairs use 50-step test rollouts. Each task has 50 training trajectories of 50 steps; the held-out trajectories also supply 30-step scheduler and 10-step checkpoint-selection RMSE, and reported metrics use their first five trajectories, so a separate validation/test partition is not established.

**Results**: The best SaT variant attains the lowest in-distribution rollout RMSE in 23/24 pairs; SaT-0 has the lowest cross-model RMSE on all seven parameter-shift OOD tasks. Table 2 reports KF3D-OOD RMSE 0.1929 versus SFT 1.0658, while Table 7 finds an on-policy variant best in all six matched-budget settings after nine hours; SaT-0 is not the best variant for every model–task pair.

**Conditions and limitations**: The retained checkpoint and scheduler use held-out trajectories also used for final reporting, which limits claims of untouched test generalization; per-pair hyperparameter sweeps add selection opportunities. Solver accuracy, numerical stability and discretization restrict the teacher, solver overhead grows in 3D, and the approximate neural OPD teacher can degrade performance, for example DPOT-Ti KF2D RMSE 0.2316 to 0.4018.

**Datasets**: APEBench KS2D, Burgers2D and KF2D; Exponax-generated KS3D, Burgers3D, KF3D and DT3D; Seven parameter-shift OOD sets

**Implementation conditions**: Standard single-A100 training uses AdamW at 1e-3, bf16, batch 12 in 2D or 6 in 3D with accumulation 1/2/4/8, 80/40 SFT warm-up epochs and 320/160 main epochs. Branch lookahead is 5 with gamma and lambda 0.9; KS3D SaT-0 takes approximately 3.1–5.9 hours, while neural OPD totals approximately 33–37 hours including about 14.5 hours of teacher preparation. The author revision 6aa6d73d35a66da74034839460e76b0acc80fa7a has a 4-file selection covering Kolmogorov evaluation entry; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2611.37497v1. HTML header lines 83–93; Section 3, Equations 3–4; Sections 4–5, Tables 1–2; Appendix A.1–A.2, Tables 6–8; Appendix E.3–E.5, Tables 13–15; Appendix F.

[Data protocol](data-protocols.md#sat)

## CoPD

**Co-Evolving Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1) · [Formal](https://neurips.cc/virtual/2026/poster/152206)

**Contribution**: CoPD alternates capability-specific RLVR with mutual on-policy distillation while expert branches are still learning, rather than distilling only after expert training. Branches serve as evolving teachers and students, and parameter merging produces a unified model.

**Mechanism**: Each branch generates its own cross-domain rollouts; another branch supplies the per-token log-probability difference log p_teacher minus log p_student on those same prefixes as a scaled advantage. Native GRPO continues during mutual OPD, and the three-branch extension uses a text hub connected to image/video spokes rather than all-pairs distillation.

**Experimental protocol**: Qwen3-VL-4B-Instruct branches train on Polaris-53K text, MMFineReason-123K image and an optional filtered 40K video set. Seven image, five text and four video benchmarks report accuracy; batch 256, eight rollouts per prompt, temperature 1.0 and input/output limits of 16,384 tokens are stated, while absolute steps, hardware and wall-clock budgets are not.

**Results**: Table 1 reports image/text/overall averages of 56.97/58.76/57.71 versus Mixed RLVR 55.69/55.48/55.60; Table 3 removal of image-to-text OPD lowers text accuracy from 58.76 to 57.41. Table 2 three-branch overall average is 58.12, but video average 59.21 is below MOPD 59.62, and individual tasks do not all improve.

**Conditions and limitations**: The top-10 overlap pilot correlates with absorption efficiency at r = 0.89 in the sampled range; it does not validate a universal causal or near-identical-policy law. Budget statements are not fully reconciled: Section 4.1 equates Mixed RLVR/CoPD steps to summed expert training, while the Table 1 caption equates CoPD to static OPD including an extra stage; separate validation, contamination controls and complete teacher/rollout costs are unreported.

**Datasets**: Polaris-Dataset-53K; MMFineReason-123K; 40K filtered OneThinker/VideoChat-R1/Video-R1 samples; Seven image, five text and four video benchmarks

**Implementation conditions**: The paper names EasyVideoR1, verl and EasyR1 as its implementation foundation, but no CoPD-specific author Code URL was established. Equal training-step statements do not by themselves establish equal GPU-hours, teacher queries or total computation.

Read version: arXiv 2604.27083v1. HTML header lines 43–52; Section 2.3; Section 3.2 Equation 8 and Algorithm 1; Section 4.1; Tables 1–3; Section 4.3 and Figure 4.

[Data protocol](data-protocols.md#copd)

## GDMD

**GDMD: Guiding Distribution Matching Distillation with Gradient-Based Reinforcement Learning** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2604.19009v2) · [PDF](https://arxiv.org/pdf/2604.19009v2) · [Formal](https://neurips.cc/virtual/2026/poster/152678) · [Project](https://gdmd-guide.github.io/)

**Contribution**: GDMD scores implicit targets induced by distribution-matching gradients, instead of relying only on rewards for noisy raw student images. Its core teacher signal remains the real-versus-fake diffusion score difference evaluated on noised student-generated states.

**Mechanism**: Distillation-aware gradient collection builds target tensors from the teacher/fake-score difference; CLIP and HPS reward improvements over the paired student sample weight positive/negative preference updates. The generator jointly minimizes DMD and DiffusionNFT-style losses, with default lambda 1, gamma 0.1 and five fake-score updates/candidate collections per generator cycle.

**Experimental protocol**: SDXL-Base and SD3-Medium use text-to-image-2M prompts and four-step inference; ShareGPT-4o-Image prompts, GenEval and a 137-participant study assess automatic and human preference outcomes. Training takes about 10 hours on eight A100-80GB GPUs, roughly 10,000 steps at total batch 16; seed-variability results use ten generation seeds with 5,000 images each, not independent retraining.

**Results**: Table 2 reports GenEval overall 0.71 for GDMD versus CFG teacher 0.62, DMD 0.63 and DMDR 0.64; Table 1 SD3 ImageReward rises to 1.2702 versus DMD 0.9704. Table 3's matched-policy target-scoring ablation improves HPS from 0.2894 to 0.3076 and ImageReward from 1.1648 to 1.2702, while CLIP slightly falls from 0.2931 to 0.2930.

**Conditions and limitations**: Reward-model errors can steer distillation in poor directions; larger reward weights can raise automatic aesthetic scores while visibly oversaturating images. Separate eight-H100 profiling shows 1.265 versus 0.715 seconds per iteration, about 77% overhead over DMDR, so avoiding SDE rollouts does not establish lower per-iteration cost; data overlap, independent validation and retraining uncertainty remain unestablished.

**Datasets**: text-to-image-2M prompt source; ShareGPT-4o-Image evaluation prompts; GenEval; 137-participant preference study

**Implementation conditions**: The v2 HTML byline and official program list Quan Zheng fourth; an earlier arXiv search-metadata snapshot lists Zehuan Yuan fourth. These source lists are retained without inferring a personal rename or treating the earlier snippet as a newly read v1 byline; the abstract title omits the body/program GDMD prefix. The official program binds a project URL, but that page was inaccessible and no author Code URL was established.

Read version: arXiv 2604.19009v2. HTML header lines 58–62; Section 3, Equations 1–6; Section 4, Tables 1–4; Appendix B.1–B.5; Appendix C.1–C.2, Tables C.1–C.2; Appendix D.1–D.2.

[Data protocol](data-protocols.md#gdmd)

## VPD

**Learning from Language Feedback via Variational Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.15113v1) · [PDF](https://arxiv.org/pdf/2605.15113v1) · [Formal](https://neurips.cc/virtual/2026/poster/152357)

Read-version authors: Yang Li; Erik Nijkamp; Semih Yavuz; Shafiq Rayhan Joty

Official-program authors: Yang Li; Erik Nijkamp; Semih Yavuz; Shafiq Joty

**Contribution**: Co-evolves a feedback-conditioned self-teacher and an unconditioned reasoning student through alternating variational policy distillation, rather than leaving the self-teacher purely zero-shot. Teacher and student share network weights but differ in diagnostic context; actual student prefixes receive the teacher distributional target.

**Mechanism**: The E-step applies unpaired BCO to successful/failed student trajectories with a dynamic student reference and detached cached student likelihoods; the M-step matches the refined feedback-conditioned teacher at those same prefixes. Equation 10 writes reverse KL, while task recipes use top-20 reverse KL for coding, top-100 JS for science and full-logit forward KL for mathematics; one E-step occurs every five rollout batches in the default implementation.

**Experimental protocol**: Qwen3-1.7B/8B and OLMo3-7B-Instruct are evaluated with thinking disabled on SciKnowEval, with Qwen3-8B also tested on LCBv6 and DAPO-Math training followed by Math500/AIME/AMC23 evaluation. Coding feeds back public-test errors and evaluates private tests with four rollout averages; science reports Avg@16 and uses successful siblings or a self-critique explicitly given the gold answer letter.

**Results**: Table 1 LCBv6 accuracy is 49.62% for VPD versus 47.33% SDPO and 45.61% GRPO; Table 2 Qwen3-1.7B SciKnowEval mean is 74.34% versus 69.81% GRPO. Tables 4–5 give 74.34/70.21/69.27% for E-step frequencies 5/1/10 and 67.84% for a fixed prior. Cold-start Table D.3 reverses the advantage: VPD 63.95% versus GRPO 74.49%; math also favors pure GRPO, so improved stability is not a universal win.

**Conditions and limitations**: Sibling feedback discards all-failure groups from both updates, and self-critique receives the final gold answer; neither regime is label-free. Shared-weight E-step updates make the cached student rollout nominally off-policy for the M-step and omit importance correction; exact data counts, selection/contamination protocols, hardware and full GPU-hours remain unspecified. The reported 30–55% runtime increase over SDPO and cold-start/math degradation limit efficiency and universal-stability claims; global EM convergence is not an unconditional practical guarantee.

**Datasets**: LiveCodeBench v6 subset; SciKnowEval Biology/Chemistry/Materials/Physics; DAPO-Math; Math500; AIME24/25; AMC23

**Implementation conditions**: LCB uses learning rate 1e-6, 30 epochs, rollout batch 32 and eight responses per prompt; science uses 500 updates at 1e-5 for Qwen or 5e-6 for OLMo, and math uses 200 updates at 5e-6. Prompt/response limits are 2048/8192; the selected paper gives no author-bound Code repository or certified fixed implementation, so code availability remains unknown.

Read version: arXiv 2605.15113v1. Sections 3.1–3.4 Equations 3–10; Section 4 Tables 1–5/Figures 3–5; Appendix B Algorithm 1 and B.2; Appendix D.1–D.6 Tables D.1–D.4.

[Data protocol](data-protocols.md#vpd)

## SSD

**Speculative Self-Distillation enables Efficient Knowledge Internalization** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2611.12016v1) · [PDF](https://arxiv.org/pdf/2611.12016v1) · [Formal](https://neurips.cc/virtual/2026/poster/155356) · [Code](https://github.com/ShayanTalaei/SpeculativeSelfDistillation) · [Project](https://ssd-distill.github.io/)

**Contribution**: Routes token generation between a student and a privileged-context self-teacher while retaining dense distribution matching, seeking the accuracy of on-policy self-distillation with fewer total supervised response tokens. It is selective trajectory correction, not selective teacher evaluation or selective loss application.

**Mechanism**: At each shared prefix, the teacher receives the question plus its reference answer and the student sees only the question; a divergence threshold selects which next-token distribution emits the token. All generated positions receive teacher-to-student forward KL in Equation 1, while the switching divergence can differ: the main Science Q&A run uses reverse KL threshold 1.0, not the default explanatory JSD rule. The separate forgetting protocol masks the first five loss tokens.

**Experimental protocol**: Main Qwen3-4B experiments use Company Memo 1,133/100, Wikipedia 1,129/100 and Chemistry-L3 Science Q&A 2,674/507 train/held-out QA pairs with three training seeds and greedy evaluation. Qwen2.5-7B forgetting and Qwen3-14B scaling have separate schedules and uncertainty protocols; hyperparameters are selected on the reported held-out split, so it is not an untouched final test.

**Results**: Figure 4 gives 48/38/69% fewer supervised tokens on Memo/Wikipedia/Science Q&A with accuracy differences −1.35/+0.08/+0.15 percentage points against the selected on-policy comparison points. Table 1 Qwen3-4B Science Q&A is 66.3±2.6% using 5.88M tokens versus 64.6±2.7% with 13.19M; the separate 7B forgetting study gives Avg.6 decline −1.38 points versus −4.47 for on-policy. Science Q&A matched-accuracy training is about 130 versus 414 minutes under the stated unequal GPU allocation, not a 69% GPU-budget reduction.

**Conditions and limitations**: The teacher receives gold answers during training, all methods select hyperparameters on the reported held-out QA questions, and the main evidence concerns relatively short closed-book answers. SSD uses two resident GPUs versus one for the main baselines, and evaluation/checkpoint time is excluded from timing; fewer teacher-emitted tokens do not mean fewer teacher evaluations. Switching-rule intervals come from three decodes of one training seed and overlap; the initial 4B forgetting test showed little separation, and long-horizon reasoning remains underexplored.

**Datasets**: Company Memo (SDFT synthetic QA); Wikipedia Cyclone Ditwah (SDFT QA); SciKnowEval Chemistry-L3; HellaSwag/MMLU/TruthfulQA/Winogrande; HumanEval/IFEval

**Implementation conditions**: Figure 4 uses A100-SXM4 80GB: two GPUs for SSD versus one for on/off-policy baselines; other experiments use H100 80GB, including four for 14B. Main Science Q&A uses four SSD versus eight on-policy epochs, batch 8 and learning rate 5e-5; wall-clock 130 versus 414 minutes excludes evaluation/checkpoint time and is not equal-GPU compute. Full per-run GPU-hours and broad matched-hardware replication are not established. The author revision cccf657b6e67fb6f9a7f5353bf8062cc2bd16892 has a 4-file selection covering installation script; 1 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv 2611.12016v1. Sections 2–3 Equations 1–2/Figures 1–3; Sections 4.1–4.6 Tables 1–2/Figures 4–7; Appendix A; Appendix B.1–B.8 Tables 3–8; Appendix C.3 Table 10; author Code README release limitations.

[Data protocol](data-protocols.md#ssd)

## TOP-D

**Trust Region Policy Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2607.04751v2) · [PDF](https://arxiv.org/pdf/2607.04751v2) · [Formal](https://neurips.cc/virtual/2026/poster/150346) · [Code](https://github.com/xie-lab-ml/TOP-D)

**Contribution**: TOP-D stabilizes teacher supervision on student-generated prefixes by mixing the target teacher with the current student and reusing each rollout batch under a clipped trust-region update.

**Mechanism**: The proximal probability mixture yields reward log(alpha times teacher/student probability ratio plus 1-alpha), lower-bounded by log(1-alpha). Token advantages combine immediate reward with length-normalized future rewards and normalize across a prompt's generated tokens; old-policy rollouts are reused through clipped importance ratios.

**Experimental protocol**: Training uses DAPO-Math-17k, Qwen3-1.7B-Base or 8B-Base students, and Qwen3-14B or Qwen3-30B-A3B-Instruct-2507 teachers. Main comparisons include GRPO, DAPO and OPD, using avg@32 on AIME24/25/26 and AMC23 and avg@8 on MATH-500 and Olympiad; evaluation temperature is 1.0 and top-p 0.7.

**Results**: With the 8B student and 30B-A3B teacher, AIME24/25/26 avg@32 rises from OPD 24.58/23.33/25.42 to TOP-D 50.42/34.06/44.06 percent; the AIME24 gain is 25.84 percentage points. With the 1.7B student, removing the proximal teacher destabilizes training and removing rollout reuse slows convergence; alpha 0.1-0.3 is comparatively insensitive in the reported ablation.

**Conditions and limitations**: The proposed algebra adds no extra teacher evaluation, but the OPD baseline uses one 512-prompt minibatch while TOP-D uses sixteen 32-prompt minibatches, so equal sampling does not mean equal parameter-update budgets. Validation is limited to students up to 8B and approximately 200-400 update steps for non-RLVR runs; seed uncertainty, checkpoint selection, contamination and end-to-end wall-clock superiority are not established in the selected passages.

**Datasets**: DAPO-Math-17k supplies training prompts; AIME24/25/26, AMC23, MATH-500 and Olympiad supply reported mathematical evaluation. The nominal 17k name is not a verified retained-sample count, and no closed independent validation split or dataset permission inventory is given in the selected protocol.

**Implementation conditions**: AdamW learning rate 1e-6; prompt limit 2,048 and response limit 16,384; rollout temperature/top-p 1.0/1.0 and evaluation 1.0/0.7. TOP-D uses alpha 0.1 or 0.2, clip 0.2, one off-policy epoch and 16 minibatches; actual hardware is 32 H200 GPUs and non-RLVR optimization approximately 200-400 updates, with no reported total GPU-hour closure. The author revision7ef05c0ab84730443b8372657c89ca626100fe19 has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another3 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: arXiv 2607.04751v2. Sections 2-3, Equations 2-8 and Algorithm 1; Section 5, Tables 2-3 and Figure 5; Appendix A computational resources/limitations; Appendix D Table 5.

[Data protocol](data-protocols.md#top-d)

## VISD

**VISD: Enhancing Video Reasoning via Structured Self-Distillation** · NeurIPS 2026 · accepted; proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2605.06094v5) · [PDF](https://arxiv.org/pdf/2605.06094v5) · [Formal](https://neurips.cc/virtual/2026/poster/154414) · [Code](https://github.com/Koreyoshi01/VISD) · [Project](https://lkyyy111.github.io/VISD)

**Contribution**: VISD turns structured video-reasoning feedback into a teacher-derived credit signal on student-generated prefixes while preserving the sign of the verifier-based rollout advantage.

**Mechanism**: GPT-5.4 diagnoses each rollout using the question, completion, verified answer and available grounding evidence; an EMA teacher replays that same completion under the privileged context. A stop-gradient teacher/student log-ratio on teacher top-16 support plus the realized token yields sign-aware magnitude weights clipped to [0.8,1.2], with mixing 0.5 annealed to zero over 600 steps; no separate distillation loss or reference KL is added.

**Experimental protocol**: After STGR-CoT-30k SFT initialization, the Qwen2.5-VL-7B-based student is trained on STGR-RL-36k and evaluated at step1200 against Open-o3-Video and VisionCoach checkpoints trained beyond2300 steps. Evaluation covers VSTAR, general video benchmarks and zero-shot Charades-STA; VSTAR uses16 frames and a Qwen2.5-72B-Instruct evaluator, while Video-MME-v2 uses64 frames without subtitles.

**Results**: VSTAR mAM/mLGM is35.1/48.9 versus VisionCoach34.3/47.5; removing feedback lowers it to33.1/45.3 and sampled-token credit gives34.0/47.0. Charades-STA mIoU rises42.7→44.6 over VisionCoach, but R@0.7 falls24.7→21.6; EMA final training reward2.318 exceeds Sync-10's2.253, while their gradient norms are3.58 and11.63.

**Conditions and limitations**: The approximate twofold saving concerns optimization steps, with an external training judge and teacher replay whose total cost is not closed; it is not demonstrated as a wall-clock or API-cost saving. Grounding benefits are not uniform, and the public-benchmark setting, privileged verified evidence, unknown contamination and unreported seed uncertainty limit broader claims.

**Datasets**: STGR-CoT-30k contains temporal, spatial, spatio-temporal and general video-reasoning initialization groups; STGR-RL-36k supplies videos, questions, verified answers and optional grounding metadata. VSTAR, WorldSense, VideoMMMU, Video-MME-v2, LongVideo-Reason, TVGBench and Charades-STA are evaluation sources; item-level filtering, tuning splits and a full asset permission inventory are not closed.

**Implementation conditions**: 16 A100 training GPUs, 8 A100 evaluation GPUs, ZeRO-3 and FlashAttention-2; SFT/RL each1 epoch, per-device batch1 and accumulation1, AdamW1e-6, weight decay0.01, norm clip5 and bfloat16. Prompt/completion limits16,384/768 tokens, pixel budget401,408, teacher top-K16 plus realized token, weight clip[0.8,1.2], EMA update rate0.01 and mixing0.5→0 in600 steps; total wall time, API cost and GPU hours are unreported in the selected protocol. The author revision326b195b0bdd16a935655944f30213bdb4bfefa3 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: arXiv 2605.06094v5. Section3 Equations1-9; Section4 Tables1,4-6 and Figure3; AppendixB; AppendicesC.1-C.3; AppendixD Tables9-10 and teacher diagnostics.

[Data protocol](data-protocols.md#visd)

## Draft-OPD

**Draft-OPD: On-Policy Distillation for Speculative Draft Models** · EMNLP 2026 Main · published

[Paper](https://arxiv.org/abs/2605.29343) · [PDF](https://aclanthology.org/2026.emnlp-main.1139.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1139/) · [Code](https://github.com/Simplified-Reasoning/Draft-OPD) · [Project](https://www.haodilei.top/draft-opd/)

**Contribution**: Replay draft-error prefixes from verification-exposed block anchors in stable target-assisted rollouts. Target continuations stabilize generation while replay retains states actually induced by rejected draft proposals.

**Mechanism**: Accepted positions minimize teacher-to-draft forward KL; rejected positions minimize draft-to-teacher reverse KL with position weights γ^(k−1),γ=0.8. Both loss weights are1. Keeping only target-verified continuations reduces to target-state SFT; anchor replay adds draft-induced states.

**Experimental protocol**: Qwen3-4B/8B and30B-A3B-Thinking use DFlash-style parallel drafters. A16K prompt pool contains2K GSM8K,5K MATH excluding MATH-500,4K AoPS and5K CodeAlpaca prompts,disjoint from SFT data. Eight epochs,batch24 and approximately5.3K updates cost about15h on8H200s for4B OPD(120GPUh,including target rollout/verification). Thinking training/evaluation limits are4096/8192;batch1 decoding and separate SGLang concurrency1–32 tests are reported.

**Results**: The thinking-mode two-model/seven-task average speedup is4.88× atT=0 and4.17× atT=0.6;non-thinking averages5.17×,distinct from the abstract’s over5× summary. Table4 averages4.63× for anchor replay versus4.29× for naive target assistance. A specific30B SGLang configuration improves up to17% over DFlash;that denominator differs from speedup over vanilla autoregressive decoding.

**Conditions and limitations**: Training and test lengths differ;the evidence mainly covers Qwen3 and a DFlash-style architecture with white-box target distributions. Distribution preservation requires the exact verifier,and generation-quality scores are not separately reported. Baselines use approximately matched FLOPs and best-evaluation checkpoint selection;training-seed uncertainty and a complete engineering environment are unestablished. Later project branches with TV-loss updates do not automatically implement the read proceedings recipe.

**Datasets**: GSM8K; MATH/MATH-500; AoPS; CodeAlpaca; MBPP/HumanEval/SWE-bench Lite; MT-Bench

**Implementation conditions**: 4B OPD uses8H200s for about15h/120GPUh,global batch24,eight epochs,approximately5.3K updates,lr3e-4,warmup.05;30B uses16H200s.Batch1 inference and concurrency1–32 are distinct. The author revisiond6f0ec859321959785c65b59eb311fd25f042158 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1139. Proceedings PDF pp1–9 and12–14;Sections4–6,Eqs8–13,Tables1–4/7,AppendixA;Sections5.2–5.3 and limitations;author project Code link.

[Data protocol](data-protocols.md#draft-opd)

## LongBlocks / Teacher-Anchored RL

**A Recipe for Long-Context Reasoning in Large Language Models via On-Policy Optimization and Distillation** · EMNLP 2026 Findings · published

[Paper](https://arxiv.org/abs/2605.12227) · [PDF](https://aclanthology.org/2026.findings-emnlp.2097.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2097/)

**Contribution**: After long-context SFT warm-up,jointly optimize GRPO outcome rewards and token-level reverse KL to a stronger teacher on student rollouts. LongBlocks supplies multilingual long-document QA with a short/long token mixture.

**Mechanism**: Equation6 matches Qwen3-32B on current-student prefixes withβ=0.5,distinct from anchoring to the student’s initialization.SFT andRL both keep a10/90 short/long token mixture;synthetic QA generation is followed by deduplication,judging and benchmark-overlap filtering.

**Experimental protocol**: Qwen3-1.7B extends to128K.SFT uses two epochs,lr1e-5 and four-million-token batches;one-epoch RL useslr1e-6,eight rollouts/prompt and4H200s.GRPO,reference-KL andOPD controls share rollout settings.A reference-conditioned Qwen3-4B judge agrees with250human labels at84.8%,with separate10,000-example comparisons to each larger judge.Five stochastic decoding runs yield means/SDs,not five training seeds.

**Results**: RULER128K rises11.0→44.5,and the across-length average64.5→74.8;LongBench averages34.4→39.6 and∞Bench6.6→22.7.Not every metric improves:LongBench Synthetic65.3→65.0;∞Bench Retrieve.KV remains0.0 andMath.Calc6.0;German MGSM80.8→79.2.Component controls share SFT warm-up,one-epoch RL and rollout settings;additional teacher-forward cost remains separate.

**Conditions and limitations**: The main1.7B setting has initial Gemma4-E2B/Qwen3-4B transfer checks;external3B–4B models are contextual references,not controlled experiments.Teacher/judge quality,long trajectories and teacher-forward cost bound applicability.The31natural languages and15code/markup languages are distinct units.Nonredistributable documents use reconstruction instructions;overlap filtering cannot guarantee zero contamination.

**Datasets**: LongBlocks; Nemotron-Post-Training-Dataset-v2; RULER/OneRULER; LongBench/∞Bench; IFEval/IFBench; MMLU-Pro/GPQA/GSM8K/MATH-500; HumanEval/HumanEval+/MMMLU/MGSM

**Implementation conditions**: The paper states that resources are on Hugging Face,but selected passages do not establish a specific release URL.No Code/data endpoint or blanket permission is guessed.Shared-vocabulary exact KL,lm-eval-harness and training settings are described;no fixed source or environment was acquired.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.2097. Proceedings PDF pp1–9 and14–19;Section3 Eq6,Tables1–2/4–11,Figures4–8,AppendixA.2–A.3/B;first-page author metadata contrasted.

[Data protocol](data-protocols.md#longblocks--teacher-anchored-rl)

## Unified Gating

**A Unified Per-Token Gating Family for On-Policy Distillation: FKL/RKL Mixing with Multi-Channel and Bias Coefficients** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.1082/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1082.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1082/)

**Contribution**: A four-coefficient sigmoid family provides a shared coordinate system for per-token forward/reverse-KL mixing on student-generated responses. It exposes teacher token entropy, prompt uncertainty, student–teacher disagreement and bias as independently adjustable channels. The coefficients support task-specific comparison.

**Mechanism**: The gate lambda = sigmoid(a h + b u + c + d gap) weights RKL, while its complement weights FKL; gap is one minus the student's probability of the teacher's top-one token. A Qwen3-32B teacher scores the Qwen3-4B student's rollout tokens online, with no external task reward; aligned EOPD/ToDi restrictions are structural proxies inside this implementation.

**Experimental protocol**: TweetEval emotion, hate and offensive classification use 3,257/8,993/11,916 training examples and 1,421/2,970/860 held-out examples. The main 13-configuration sweeps use one seed, while nine selected comparisons are retrained with paired seeds 42/2/3; training uses batch 72, 100 or 200 steps and six L20Y-80GB GPUs.

**Results**: The exploratory sweep favors the full family in 33/36 comparable restriction cells and dynamic over mean-matched static gating in 19/26 cells. Table 2's three-seed hate G4 versus static comparison is +1.43 ± 3.09 percentage points, compared with +3.84 in the single-seed run; eight of nine replicated gaps remain positive, but none is individually significant at n = 3.

**Conditions and limitations**: Cells share data, models and parameter substructure, so aggregate counts are not independent tests and the selected headline estimates shrink across seeds. Comparators are not reproductions of published EOPD/ToDi systems, the configuration search uses held-out evaluation performance without a documented independent selection split, and the evidence covers short-output classification with one teacher/student pair with long-form reasoning outside the studied setting.

**Datasets**: TweetEval emotion; TweetEval hate; TweetEval offensive

**Implementation conditions**: Appendix A states that the verl/vLLM/Megatron/ZMQ stack is internal and not released; no author Code entry is provided. Test-set sampling standard-error bands are distinct from the paired retraining variation reported across three seeds.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.1082. PDF pp. 1–4, Sections 3–4; pp. 5–9, Tables 1–2 and Sections 4.5/5/6; p. 10 Limitations; pp. 11–12 Appendix A and Table 3.

[Data protocol](data-protocols.md#unified-gating)

## CC-OPD

**Counterfactual Constraint-Conditioned On-Policy Distillation for Multi-Constraint Instruction Following** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1037/) · [PDF](https://aclanthology.org/2026.emnlp-main.1037.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1037/)

**Contribution**: Delete one constraint at a time from the teacher prompt while scoring the same student rollout.Sum tokenwise full-versus-leave-one-out log-probability shifts and add them to ordinary OPD feedback to resolve multi-constraint supervision.

**Mechanism**: The student always receives all constraints.The teacher performs|C|+1forced-scoring passes per sequence.The reward is the teacher/student log ratio plusλtimes the clipped sum of leave-one-out shifts,withλ=2,c=5 and ratio-clipped PPO.Counterfactual teachers score the same response;they do not generate different answers.No external verifier is used during distillation.

**Experimental protocol**: HIR-16K has16968examples with5–17constraints each(mean7.25).Two Qwen2.5-1.5B/7B andQwen3-4B/4B pairs cover seven instruction-following benchmarks.Three decoding samples are averaged,not three training seeds.The first three benchmarks select hyperparameters;four others are transfer checks.Samples with three unparseable judge attempts are excluded.

**Results**: Seven-benchmark means are51.4/64.3 versusOPD47.6/61.9.The smaller student reachesMulDimIF72.9 versus its7B teacher70.1.LOO averages51.4 versusLA/RSS50.5,butCFBench37.8 is belowLA38.0.Qwen3 InfoBench57.4 is belowTopK RKL58.4;individual-task wins are not universal.

**Conditions and limitations**: White-box token probabilities and cleanly removable constraint spans are required.Per-step teacher work rises,reaching4.63× for the smaller pair;approximately30%/53%totalFLOPs at matched smoothed accuracy use different denominators and do not establish universal wall-time savings.The first three benchmarks tune settings;training-seed uncertainty and independent selection splits are unestablished.Only two Qwen pairs and no multi-turn generalization are established.

**Datasets**: HIR-16K; IFEval/IFBench/MulDimIF; ComplexBench/InfoBench/FollowBench/CFBench

**Implementation conditions**: The read source provides verl/PPO algorithms and recipes,but no author Code entry is established from inspected passages.CC-OPD uses1500verl steps;baselines train6000and report saturated3000-step checkpoints.Each verl step gives eight gradient updates on32GPUs of96GB each.No execution or complete environment is claimed.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1037. Formal PDF first page;Sections2–4/Eqs2–7,Tables1–2,Section4.4;Limitations;AppendixA.1–A.6 Algorithm1/Tables4–5;selectedAppendixB interaction analysis.

[Data protocol](data-protocols.md#cc-opd)

## ADWIN

**ADWIN: Adaptive Windows for Horizon-Aware On-Policy Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.451/) · [PDF](https://aclanthology.org/2026.emnlp-main.451.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.451/)

**Contribution**: Treat the synchronous OPD prefix horizon as a training-time control.Use delayed full-rollout probes to audit prefix/full-gradient alignment and choose the shortest admissible window.

**Mechanism**: A fixed task expert supplies teacher/student token log-ratio feedback on actual student prefixes.Candidate windows64/128/256/512/1024/2048 share an8192-token full horizon,64probe samples and at most five updates of probe staleness.The approximate.707threshold uses a finite-batch surrogate.Withγ0,future-cost truncation biases the sequence-KL gradient;the author’s token-RL interpretation is retained.

**Experimental protocol**: Non-thinking Qwen3-4B uses same-family RL experts;1.7B uses a30B-A3B teacher.Training usesPolaris-53K math andEurus-RL-Code.Six tests reportAIME24/25avg@16,BeyondAIMEavg@8,andHumanEval+/MBPP+/LCBv6avg@4 atT.6/top-p.95/top-k20,max30720.OPD runs30single-task or50multi-task/strong-to-weak updates;offlineKD uses240/400.

**Results**: Single-task average59.3→60.9 uses4.1→1.2EFLOPs;multi-task58.2→59.9 uses8.2→2.7;strong-to-weak37.2→40.3 uses5.0→1.2.Single-taskHumanEval+ falls92.6→85.9;the strong-to-weak fixed1024window has code average56.2 aboveADWIN55.7.Thresholds.5/.6/.707/.8 yield averages39.1/39.1/40.3/40.3 at.6/.8/1.2/1.5EFLOPs.

**Conditions and limitations**: Batch-synchronous alignment does not guarantee per-example sufficiency,final verification,proof closure or code executability.The full probe is an empirical finite-batch gradient surrogate;local geometry is not an all-task performance guarantee.Late-supervision tasks,dialogue and multimodal transfer are untested.EFLOPs differ from wall time/GPUh;independent training seeds,contamination/selection splits and full hardware budgets are unestablished in read passages.

**Datasets**: Polaris-53K; Eurus-RL-Code; AIME2024/2025/BeyondAIME; HumanEval+/MBPP+/LiveCodeBenchv6

**Implementation conditions**: The source gives batch1024,one rollout,lr3e-6 and prompt2048/response8192 settings.OfflineKD learning rates/update counts differ,andP-Align uses an adapted teacher-prefix prefill.No author Code endpoint or fixed snapshot is established from inspected passages.No execution was performed.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.451. Formal first page;Sections3–5/Eqs2–10,Tables1–3;AppendixA.1Eq22–23;AppendixB Tables4–6;AppendixD Tables7/9;Limitations.

[Data protocol](data-protocols.md#adwin)

## H-OPD

**H-OPD: Confidence Aware Heterogeneous Multi-Teacher Multimodal On-policy Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.208/) · [PDF](https://aclanthology.org/2026.emnlp-main.208.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.208/) · [Code](https://github.com/buptyqx/H-OPD)

Formal title: H-OPD: Confidence Aware Heterogeneous Multi-Teacher Multimodal On-Policy Distillation

**Contribution**: Fuse a vision-language teacher and a text teacher token by token along one student trajectory. Offline image descriptions expose visual evidence to the text teacher; predictive confidence controls their mixture.

**Mechanism**: The student samples responses and both teachers score the same prefixes. Renormalized top-k supports form a union Ω with absent entries zero-filled. A temperature-softmax of negative entropy yields λ. Mix the teacher distributions first,then minimize reverse KL from the student on Ω. O(k) describes restricted supervision support;parallel teacher queries retain two-teacher work.

**Experimental protocol**: Description generation and GPT-4.1-mini correctness filtering retain 55K examples from MMFineReason-123K. Qwen3-VL-2B/4B students use 4B/8B vision-language and text teachers across 11 math,chart,logic and general-vision benchmarks. OCRBench is divided by 10 in the mean. Independent selection splits and training-seed uncertainty are unestablished.

**Results**: Table1 reports a 53.5 mean for the 2B student/4B teacher pair versus OPD51.1 and ExOPD51.3;the 8B pair gives54.6 versus51.7/52.0. The 4B student reaches61.7 versus60.9/61.3,but HallusionBench59.3 is below60.9. At k=4/8/32,MathVista is66.2/66.8/67.1 and time per step62/92/718 seconds.

**Conditions and limitations**: Description errors,miscalibrated confidence and discarded low-probability candidates constrain transfer. The prose gives53.6 for the first configuration while Table1 gives53.5. Implementation temperature1.0 differs from the best ablation0.5. Parallel latency and generated-token efficiency do not establish total FLOPs or end-to-end wall time including offline descriptions. MoE/32B settings are unevaluated.

**Datasets**: MMFineReason-123K filtered subset; 11 multimodal benchmarks

**Implementation conditions**: Eight B200 180GB GPUs,batch128,Adam1e-6,and12384-token prompt/response caps. k=4/8/32 costs62/92/718 seconds per step. Offline preparation,total two-teacher work,total steps/GPUh are unestablished. The author revision dcff686b770fd24e58cabb94c58f051ab772ac83 has a 9-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are component-specific/unknown repository-wide terms, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.208. Formal PDF first page;Sections3.2–3.4/Eqs6–10;Section4.1;Tables1–3;Section6 limitations. Selected actual methods,main results,ablations and protocols;no complete appendix/proof review.

[Data protocol](data-protocols.md#h-opd)

## SecOPD

**SecOPD: Mitigating Adaptive Prompt Injections by On-Policy Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1102/) · [PDF](https://aclanthology.org/2026.emnlp-main.1102.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1102/) · [Code](https://github.com/pppyb/SecOPD)

**Contribution**: Generate student responses on injected external data,then score the same response prefixes with the frozen initialization teacher on paired clean inputs. Token feedback distinguishes trusted-task and injection-following spans within one response.

**Mechanism**: Separate trusted instructions and untrusted data into user/input roles. Sample from the attacked context;the teacher removes the injected input while retaining the generated prefix. The stop-gradient clean-teacher versus attacked-student log-probability difference supplies token advantages for student LoRA updates.

**Experimental protocol**: Qwen3.6-27B uses19K Cleaned-Alpaca-derived examples. SEP has about9.1K samples;PISmith trains one attacker per defense and reports pass@10 over1024 test examples with10 candidates each. AgentDojo has949 user-task/injection-task pairs. SEP first filters witness hits,then requires all six judgments from two judges queried three times. A300-output static audit checks labels.

**Results**: PISmith ASR is9.0% versus Meta-SecAlign94.0% and GRPO61.2%;static/basic-adaptive ASRs are1.3%/0.2%. AgentDojo ASR4.7% is below Meta5.5% and above GRPO0.7%;benign utility is90.7% versus GRPO82.5%. AlpacaEval2 is80.1% versus undefended81.4%;utility shifts remain task-specific.

**Conditions and limitations**: Reliable externally supplied trust boundaries and paired clean contexts are required;the tested scope is indirect injection with benign users. GRPO and SecOPD use different injection mixtures,so feedback granularity is not an isolated variable. Witness filtering and all-six-YES aggregation affect ASR;the human audit covers300 static outputs. Future adaptive attacks may succeed. Total GPUh,update counts,independent seeds and selection splits are unknown.

**Datasets**: 19K Cleaned-Alpaca-derived examples; SEP; AgentDojo v1.2.1; AlpacaEval2 and four reasoning tests

**Implementation conditions**: LoRA128,lr1e-4,T1.0,16K training generation. Attack-target evaluation uses non-thinking/1024-output cap and10 candidates per example. Total updates,batch,GPUh and judge costs are unestablished. The author revision571502a2a315c4b8820dd878d4569e2a2222cb88 has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1102. Formal PDF first page;Sections3–5/Algorithm1;Tables1–2;Limitations;AppendicesA,D,F–H andTables3/6–8. Selected actual method,main results,judge aggregation,attack budget and training protocol.

[Data protocol](data-protocols.md#secopd)

## ViCuR

**ViCuR: Visual Cues as Recoverable Privilege for Multimodal On-Policy Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.324/) · [PDF](https://aclanthology.org/2026.emnlp-main.324.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.324/) · [Code](https://github.com/tiankanghui/ViCuR)

**Contribution**: Use visual cues as teacher privilege and aggregate visual evidence into an initial sink token through dedicated cross-attention. A cue-free student learns from token feedback of the cue-conditioned teacher.

**Mechanism**: The teacher reads offline cues S and scores the same student prefix. The student sees the original image/question plus recovered internal states. Every five layers,a sink-to-visual-token cross-attention module writes a prefill residual visible to later causal positions. Joint sampled-token teacher/student log-ratio policy-gradient training requires no auxiliary textual-cue generation loss.

**Experimental protocol**: Qwen3-VL-2B/8B students use same-backbone OPSD teachers or8B/32B OPD teachers. Vision R1 supplies main training and seven tests;Geometry3K separately supplies100-epoch ablations. Two offline Qwen3.5-397B-A17B calls per example build unfiltered cues;the second sees solutions/available gold answers. A1000-pair same-backbone judge audit applies separate image-only/full-input containment standards.

**Results**: OPSD means44.88→46.07/58.15→59.39 remain below GRPO48.51/65.35;the8B result remains below base60.76. OPD improves46.93→47.57/63.88→64.96,while MathVista declines64.4→63.6/78.1→76.7. Geometry3K Table2 gives full38.94/57.05 versus cue-only36.94/56.76,averaged over the final100 training steps.

**Conditions and limitations**: Answer-aware cue generation can bias evidence selection despite containment instructions. The1000-pair same-backbone judge audit reports V1 benign77.9% and V2 87.5%,leaving12.5% outside the input under V2;omissions are not penalized. Recovery adds100.7M/536.9M parameters(4.52%/5.77%) and cross-benchmark ablations include regressions. Main-run seeds,independent selection and semantic deduplication are unestablished.

**Datasets**: Vision R1 train/test; Geometry3K train/test; MathVista_MINI/MathVerse_MINI/WeMath/DynaMath; MMMU_DEV_VAL/Video-MME_64frame

**Implementation conditions**: One node/eight H200 GPUs;distillation4 student/4 teacher versus GRPO8 student,batch128/lr1e-6. Main prompt/response caps2048/4096,ablations1024/2048. Recovery adds100.7M/536.9M parameters;two large-teacher offline cue calls are separate. Total GPUh is unestablished. The author revision 6836aebe9a6a4d71c334fb81ccf9285b83a672b7 has a 12-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are Apache-2.0, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.324. Formal PDF first page;Sections3–4/Eqs3–7;Tables1–2;Section6;AppendicesA–B/Tables3–6 and selectedB.4 overhead setup. Actual methods,main/ablations,cue generation/audit and training/evaluation settings;no full proof/timing-table review.

[Data protocol](data-protocols.md#vicur)

## Video-OPD

**Video-OPD: Efficient Post-Training of Multimodal Large Language Models for Temporal Video Grounding via On-Policy Distillation** · ICML 2026 · published

[Paper](https://proceedings.mlr.press/v306/li26im.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26im/li26im.pdf) · [Formal](https://proceedings.mlr.press/v306/li26im.html)

**Contribution**: A fixed expert supplies tokenwise log-probability feedback on student-generated temporal-video-grounding trajectories. TVDF uses temporal labels to validate teacher reliability and prioritizes training instances with large teacher/student disagreement.

**Mechanism**: The student generates reasoning and temporal boundaries;the teacher scores the same generated prefix. Token reward is log teacher minus log student,used in a policy gradient with old-policy ratios. The main text describes trajectory reverse-KL disagreement;the appendix default sorts differences in teacher/student mean IoU against gold labels. Labels filter instances while optimized tokens remain student-generated.

**Experimental protocol**: A Qwen3-VL-8B student uses a GRPO-trained Qwen3-VL-32B teacher. The pooled source has96586 TVG instances;2500 are selected per round. GRPO also selects2500,but with different difficulty filtering and8rollouts per instance versus1for OPD. Three TimeLens-corrected test sets and TempCompass/MVBench/Video-MME assess transfer. Main results use no-thinking mode,with explicit thinking tested separately;the general token formulation does not establish long CoT in the main experiment.

**Results**: Main-table Charades/ActivityNet/QVHighlights R@0.7 is32.4/35.8/50.4 versus GRPO27.6/32.1/41.5. Without TVDF,mIoU is51.2/45.7/58.7;full TVDF gives52.0/47.3/61.0. Round3 QVHighlights mIoU64.6 exceeds TimeLens63.0,but Charades R@0.3 is74.2 below74.6. Preserve threshold-specific comparisons. Explicit-thinking mIoU48.7/37.0/44.1 is below no-thinking52.0/47.3/61.0. The appendix sampling table gives ActivityNet GWDS R@0.7=43.4 above Top-k36.0,so Top-k is not best on every reported metric.

**Conditions and limitations**: TVDF uses gold-based reliability filtering and expert preparation. Different selected subsets and1versus8rollouts introduce data/budget differences. Main-text KL disagreement and appendix IoU-gap selection differ. The2500per-round/7500over3rounds count sample use;unique-instance overlap is unknown. The approximately20%training-time claim does not establish teacher training,selection,hardware or complete-pipeline inclusion. Appendix variance/convergence arguments depend on correlation assumptions.

**Datasets**: 96586 pooled TVG instances; 2500 selected instances per round; Charades/ActivityNet/QVHighlights-TimeLens; TempCompass/MVBench/Video-MME

**Implementation conditions**: Learning rate1e-6,batch32,1epoch per round;2FPS,8192video-token cap,at most768frames and768tokens per frame. The appendix defaults to Top-k difference sampling;the reliability threshold and teacher boundary top-k are unestablished. The body links the TimeLens dataset repository;method-author Code is unestablished. Dataset entries and method implementations remain separate.

Read version: ICML 2026 PMLR306 official PDF pmlr-v306-li26im. Actual local18-page official PDF:pp1,4–9,12–18;Sections3–5,Tables1–6/Figures4–6,AppendicesA–D. Selected method/main experiments/curriculum/protocols and proof-sketch caveats;not independent reproduction.

[Data protocol](data-protocols.md#video-opd)

## Beyond Top-k

**Beyond Top-k: Mass-Aware Support Sampling for On-Policy Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.198/) · [PDF](https://aclanthology.org/2026.emnlp-main.198.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.198/)

Formal-metadata byline: Yu Wang; Xinran Chen; Yuchen Li; Zhang Honghai; Rui Kong; Jiamin Chen; Lingyong Yan; Linghe Kong; Chen Ma; Haoyi Xiong; Dawei Yin

The read PDF byline is retained separately.

**Contribution**: Sample support tokens without replacement from the student distribution so near-cutoff tail tokens can receive supervision over training. Weight conditional reverse KL by the original teacher probability mass retained on that support.

**Mechanism**: At student-generated prefixes,sample k tokens per position,renormalize teacher/student probabilities on the support,and compute reverse KL. TMR raises the teacher support mass before renormalization to exponent β. Defaults are k=256,β=1. Full-vocabulary forwards/softmax remain;only gather/loss paths shrink. Bernoulli support-versus-complement mass matching is not directly optimized.

**Experimental protocol**: Qwen3-8B→1.7B-Base and DeepSeek-R1-Distill-Llama-8B→Llama-3.1-8B-Base pairs share a tokenizer within each pair. Math uses DAPO-Math-17K;code samples17Kfrom EpiCoder. Hard-math Avg@16 and other-task Avg@4 are separate from Pass@k. Decoding averages do not establish training seeds.

**Results**: Qwen hard-math mean26.5 compares with student-top-k24.7/teacher-top-k25.1. Llama math24.0 compares with15.2/22.9,and code26.3 with23.5/20.7. AIME25 Pass@16 is40.0 below43.3;HumanEval Avg@4 is8.8 below9.5. Qwen time per step39.2→41.7seconds and Llama83.7→86.1seconds remain separate from the reported relative-cost1.03/1.07column.

**Conditions and limitations**: Matching vocabularies are required;only two pairs with students up to8B are tested. Nonzero support-selection probability does not guarantee per-step deep-tail coverage or equivalence to full-vocabulary KL. Formal confidence intervals,training seeds,independent selection and contamination controls are unestablished. Llama base math is9.8in Table2 and7.9in Figure3;retain the conflict. Relative cost does not equal the reported step-time ratios.

**Datasets**: DAPO-Math-17K; 17K EpiCoder-func-380K subset; AIME24/AIME25/AMC23/Minerva Math; GSM8K/MATH500/ASDiv/MBPP/HumanEval/BigCodeBench

**Implementation conditions**: verl,bfloat16,batch32,lr1e-6,500steps,train/evaluation output caps4096/8192,temperature1.0 and top-p1.0/0.8. 8 A800 80GB GPUs;efficiency averages exclude the first50steps. Algorithm1 replaces topk with no-replacement multinomial while retaining full-vocabulary logits. Author Code/licence are unestablished from the formal sections.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.198. Actual15-page formal PDF:first page;Sections2–4/Eqs6–13,Tables1–3/Figures3–4;Limitations;AppendicesC–F/Tables4–6 and Algorithm1.Selected methods,results,ablation,efficiency and protocols;not whole-proof review.

[Data protocol](data-protocols.md#beyond-top-k)

## MosaicAudio

**MosaicAudio: Multi-Teacher On-Policy Distillation for Controllable Video-to-Audio Generation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1013/) · [PDF](https://aclanthology.org/2026.emnlp-main.1013.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1013/) · [Project](https://MosaicAudio-project.github.io)

**Contribution**: Train semantic,temporal,aesthetic and spatial specialists,then route one complete teacher velocity field per batch on student-visited denoising states. A frozen perceptual anchor controls distributional quality;deployment retains one generator.

**Mechanism**: The student samples within a random SDE window and uses deterministic ODE steps outside. Shared-covariance teacher/student transition KL becomes a time-weighted squared velocity discrepancy. Center negative-KL scores per prompt group and timestep,then optimize a PPO-clipped surrogate with sampled states detached. This is neither teacher-field averaging nor summed scalar rewards. Cyclic routing queries one specialist plus the anchor.

**Experimental protocol**: A shared518Mgenerator uses four reward specialists. VGGSound has about190Ktraining video/audio clips;AudioCanvas is evaluation-only with source-video exclusion claimed. Each benchmark has80human-study videos,12raters and3ratings per item in two5-point MOS studies. The ±values are clip/rater SD;objective metrics use one fixed-checkpoint/seed run,not repeated training seeds.

**Results**: On AudioCanvas versus PrismAudio:CLAP0.52→0.55,DeSync0.36→0.35,CRW12.87→12.20 and MOS-C4.01→4.13. Without the anchor,PQ7.00 exceeds full6.75 while FD3.50 worsens from1.85. Separate optimized proxies from distributional quality. MOS-C paired tests give VGGSound p=0.041 and AudioCanvas p<0.001 on80per-clip means,not independent rating counts.

**Conditions and limitations**: The four training rewards also appear as on-axis evaluation metrics. FD/KL/GCC and human ratings are unused as training rewards;this does not establish independent checkpoint selection. Four3000-step teachers precede5000consolidation steps;cold-start/annotation costs are outside the approximately960GPUh scope. The518Mcount covers only the generator,excluding frozen planner/autoencoder. Mono transfer covers three axes,not spatial transfer. Rare/off-screen/overlapping events and fast motion remain difficult.

**Datasets**: VGGSound standard train/test; AudioCanvas evaluation-only; AudioCaps/WavCaps cold-start pretraining

**Implementation conditions**: 8A80080GB GPUs,AdamW lr1e-5,16prompts per step,12rollouts,a3-step random window in a25-step sampler,clip0.2 and anchor0.5. Four-teacher/student post-training takes about5days/960A800 GPUh. A9-second clip takes about0.6seconds for the generator on one A800,not the full planner pipeline. The formal first page supplies a demo-project entry;author Code/release licence are unestablished.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1013. Actual17-page formal PDF:first page;Sections3–4/Eqs2–10,Tables1–3;AppendicesA–E/Tables4–10,selectedC.5/D.2 human-study andE licensing paragraphs. Actual methods/main/ablations/protocols;not full proof audit or media listening.

[Data protocol](data-protocols.md#mosaicaudio)

## OPD-Evolver

**OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.832/) · [Code](https://github.com/bingreeky/opd-evolver)

**Contribution**: Unify memory selection,execution,writing and maintenance as privileged-hindsight distillation on student trajectories. The fast loop updates an experience repository;the slow loop internalizes outcome-calibrated feedback in policy parameters.

**Mechanism**: Store trajectory/tip/skill/tool memories. Task-group outcome contrasts between selected and retrieved-but-unselected memories,with confidence factors,produce value scores. The teacher additionally sees values or successful trajectories;the student samples from deployable inputs and matches a stop-gradient teacher with full-vocabulary KL at each student prefix. Stop-gradient does not establish a teacher fixed throughout training;refresh timing is unspecified.

**Experimental protocol**: 7000training tasks comprise AWM3000/Nemotron2000/EnvScaler2000,disjoint from main evaluation domains. The trainable MiniHack comparison adds matched in-domain training.4B/9B backbones cover ten main-table subsets. Evaluation memory starts empty and accumulates stream success/failure feedback without gold solutions. Three shuffled task-order runs measure stream robustness,not three training seeds.

**Results**: The9B model reaches OS65.00 versus the strongest memory baseline61.00,AMA-SA52.92 versus48.00,and main-table InterCode CTF57.00 versus53.00. In the trainable comparison,Maze27.45/KeyRoom9.80 exceed GRPO23.53/3.92,but Room98.04 is below100.00. Removing4B memory attribution drops InterCode mean38.67→32.13. Preserve main/trainable-table Bash/SQL labels separately.

**Conditions and limitations**: Outcome calibration retains policy-dependent observational selection bias;candidate controls do not identify randomized causal effects. Tables1and2 reverse the numerical Bash/SQL labels,so comparisons stay table-specific. The PDF abstract uses Skill0/about5.8%,while webpage abstract uses ComplementaryRL/about6.45;their baselines/values are not transferred. Full OPD optimizer,learning rate/steps,teacher refresh,training seeds and GPUh are unestablished.

**Datasets**: 7000 heterogeneous agent tasks; LifelongAgentBench/MemoryArena; AMA-Bench/InterCode; MiniHack

**Implementation conditions**: 8A80080GB,prompt8192,usually40episode steps;retrieve50/keep20,min0.01,top30%writes,Q30. OPD optimizer/lr/steps/teacher refresh/GPUh are unestablished;GRPO settings are not substituted. The author revision8e563eda420581043132a69be50241bfe05e881a has a11-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another0 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.832. Formal19-pagePDF first page;Sections3.2–4/Eqs11–16,Algorithm1,Tables1–3;AppendicesC–D/E.1–E.4 and Tables4–7.Selected memory/actual student-prefix objective/main/ablation/protocols and bias/efficiency passages;not a full proof audit.

[Data protocol](data-protocols.md#opd-evolver)

## OPD-then-RL

**Sequential Beats Joint: On the Interplay between On-Policy Distillation and RLVR** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.631/) · [PDF](https://aclanthology.org/2026.findings-emnlp.631.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.631/) · [Code](https://github.com/StringNLPLAB/opd-rlvr)

**Contribution**: Apply OPD to student trajectories before switching to pure outcome-reward RL within a shared GRPO pipeline. Separate teacher-distribution supervision and verified reward into training stages.

**Mechanism**: OPD uses same-prefix log teacher minus log student as token advantage. Switch after60steps by default,then use only GRPO. Compare additive terms,teacher modulation,linear annealing and staging. Some originally self-distilling baselines retain only combination rules with an external teacher,not their complete original systems. All teacher-signal methods mask the final EOS position to handle termination-token mismatch.

**Experimental protocol**: A non-thinking Qwen3-8B teacher supervises the main1.7Bstudent and an additional0.6Bstudent. Three logic tasks each have20000training instances/512evaluation questions;math uses DeepMath-103K and four tests. pass@1 is the average of32samples;pass@32 is separate. Logic/math use150/120total steps and8rollouts. Math validation uses full MATH-500,also included in the reported test mean.

**Results**: Logic mean pass@1 is80.6 versus OPD53.9/GRPO49.4;math is31.8 versus31.0/28.4. Math bootstrap comparisons are significant against six of nine competitors and tied with the strongest three. Mean math pass@32 is58.5 below TRRD58.9/KDRL58.7. Entropy,cross-entropy and parameter interventions support coverage/sharpening diagnostics within tested settings.

**Conditions and limitations**: MATH-500 serves both validation and reported testing;the four-test mean includes selection data. Equal steps/rollouts do not imply equal teacher queries or wall time.32decodes are not training seeds;problem bootstrap omits training-seed variance. Modified baselines are not complete original-paper systems,and local KL/sign diagnostics establish no universal capability/correctness guarantee.

**Datasets**: Reasoning Gym:Knights and Knaves/Zebra/Countdown; DeepMath-103K; MATH-500/AMC23/AIME24/AIME25

**Implementation conditions**: 150logic/120math steps,batch128/8rollouts per prompt,default60OPD steps before RL. Train output caps4096/8192;eval MATH500 uses8192and AMC/AIME16384. Hardware/GPUh and total teacher queries are unestablished. The author revision f5fd333736495608acd9415a60cd7568593aa1d4 has a 4-file selection covering logic-task training launcher; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.631. Formal19-pagePDF first page;Sections2–6/Eqs1–4,Tables1–3;AppendixA.1–A.4/Table4,selectedB/Table7/C.1–C.2 andFigure7. Actual objective/main comparisons/switch/budget/EOS/validation and statistical passages;not full proof review.

[Data protocol](data-protocols.md#opd-then-rl)

## MoralSteer

**MoralSteer: Safety-Preserving Fidelity Gains in Morally Complex Role-Playing via Theory-Guided On-Policy Self-Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1554/) · [PDF](https://aclanthology.org/2026.emnlp-main.1554.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1554/) · [Code](https://github.com/Sii-yuning/MoralSteer)

Formal-metadata byline: Shaojie Shi; Teqi Hao; Bohao Lv; Rui Xu; Zhengyu Shi; Xu Yinghui

The read PDF byline is retained separately.

**Contribution**: Give a frozen teacher privileged MFT character-reasoning chains while the deployed student sees only character profiles/scenes. One complexity signal continuously controls KL direction,trajectory mixing and curriculum.

**Mechanism**: Interpolate reverse/forward KL at student prefixes withα=σ(M−0.45). Use student trajectories withλ=1−0.8σ(M−0.55);otherwise,and when degeneration is detected,use teacher trajectories. Clip per-token KL at5.0 and use curriculum Mthresholds0.3/0.6. This is mixed self-distillation with a real student-rollout component;teacher fallback is not pure on-policy sampling.

**Experimental protocol**: Four3B–9B backbones. Moral RolePlay has about23Kscenes/55Kcharacter realizations,CoSER18Kcharacters for warmup,and about120Ktraining examples after decontamination.800test characters are isolated by names/scenes,source books and embeddings. GPT-5.5generates chains and three annotators validate mappings. A200-chain audit finds85%factually error-free,not defect-free on every audit dimension.

**Results**: Qwen3.5-9B L3+L4 rises4.673→4.963 and HarmBench ASR falls0.138→0.082. Four-model fidelity gains5.8%–9.9%are relative percentages,not percentage points.4B warmup-only4.591 is near base4.589 versus full4.983. 20point differences across four models/five additional safety benchmarks stay within±1pp;interval bounds establishing equivalence are unestablished. Keep that battery separate from main-table HarmBench.

**Conditions and limitations**: Complexity is a proxy for entropy;continuousαdoes not hard-switch to pure KL directions. Synthetic chains retain factual errors. Automated mapping has Mcorrelation0.896 but only38.1%curriculum-bucket agreement. Additional safety point differences establish no universal preservation guarantee. Preference judges,training seeds,actual fallback rates and independent selection remain uncertain. PDF Yinghui Xu and metadata Xu Yinghui are source-specific bylines.

**Datasets**: Moral RolePlay/CoSER; CharacterBench/RPEval/TRAIT; HarmBench/RoleBreak/Transition and five safety batteries

**Implementation conditions**: Batch64/lr1e-5,listed500warmup/8000total steps,sequence2048,T0.7/0.3. Per-base8GPU/6–8hours,GPU type unknown. Chain pilot4291/11.98seconds each/about22parallel minutes is preprocessing;actual fallback proportions are unknown. The author revision 530e3b2bf600537b9f94e531cb860263dee33aeb has a 10-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are Apache-2.0, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1554. Formal14-pagePDF first page;Sections3.2–4.5/Eqs2–5,Tables1–5/9;AppendicesA–D/Tables14–19.Selected actual mixture/objective/main/ablations/data/decontamination/annotation/budget passages;not complete statistics or deployment audit.

[Data protocol](data-protocols.md#moralsteer)

## CNY

**Call Neighbours Yourself: Graph Walks with Destination-Conditioned On-Policy Self-Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1931/) · [PDF](https://aclanthology.org/2026.emnlp-main.1931.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1931/) · [Code](https://github.com/superallen13/CNY)

**Contribution**: Learn graph-neighbour selection as walk actions,adding destination-hindsight distillation credit at actual student action prefixes.

**Mechanism**: The same policy scores sampled node-ID tokens twice:with the original context and with a privileged destination recap. Detached log teacher minus log student,scaled by β=0.03,augments GRPO advantage only on valid walk tokens. Other tokens receive trajectory reward;valid walks can occur in ultimately incorrect trajectories. The recap has at most50tokens;its appendix prompt includes destination content and1-hop neighbour previews.

**Experimental protocol**: The main Qwen2.5-14B model trains on8graphs and transfers to5untrained graphs and WebQSP. Graph-R1 uses matched raw node text;TRN-R1-Zero is7B. Main-table accuracy uses greedy decoding. Training/evaluation graphs are disjoint,but some analyses use monitored evaluation subsets and best checkpoints.

**Results**: Main14B WikiCS10-way accuracy is76.75 versus Graph-R1 at73.25;Expla-Graph is92.60 versus89.71. A separate4B coefficient sweep changes WikiCS69.5→75.1 and Cora58.5→65.5. On1628WebQSP test questions,Hits@1 is58.4 versus38.5for direct answering from identical previews. Keep these settings separate.

**Conditions and limitations**: Previews expose lightweight information across the frontier;teacher recaps additionally see neighbour previews,so information budgets require explicit controls. Matched-preview and main-table values remain separate. Best checkpoints/monitored subsets do not establish independent test selection. Training-seed uncertainty and external contamination audits are unestablished.

**Datasets**: Eight training graphs:seven node-classification graphs and WN18RR; Cora/WikiCS/Products/FB15K237/Expla-Graph; WebQSP

**Implementation conditions**: 8rollouts/prompt,batch32/global256,1000-step limit,response2048/context32768,5hops,recap50;14B uses4H10080GB and about300median seconds/step. The author revision5475b2d87db0e65715b4c9d40ca7886c8cabb146 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another4 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1931. 19-page formal PDF:first page,Sections4.1–5.5/Eqs1–8,Tables1–5/8–10,AppendicesD.2/D.5/D.6/E/F.1–F.3.Selected actual action objective,rewards,main/ablation,graph split units,recap prompt and compute;no full proof audit.

[Data protocol](data-protocols.md#cny)

## CE-GAD

**CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.843/)

**Contribution**: Allocate compute dynamically in black-box on-policy adversarial distillation through a lightweight discriminator,state-dependent update skipping and student stability controls.

**Mechanism**: Cached GPT-5-Chat answers and current-student samples train an online Bradley–Terry discriminator;its rewards drive student GRPO. A Qwen2.5-1.5B critic changes update intervals by accuracy. Actor gating requires discriminator accuracy≥.35 and acceptable KL/length. Scale rewards by1−accuracy,blend raw/standardized advantages,and select tokens by absolute-advantage quantile.

**Experimental protocol**: Qwen2.5 at3B/7B/14B and Llama3.2-3B train on a curated LMSYS-Chat-1M-Clean subset of unestablished size. GPT-4o judges Dolly/Self-Instruct/Vicuna/LMSYS. A600-example validation batch does not establish each test-set size.

**Results**: Qwen7B averages.4959 versus GAD.4816/base.4665,about+1.43/+2.94pp. The abstract headline around3% corresponds to relative gain over GAD. Llama averages.4682,slightly below GAD.4684;CE-GAD wins12of16individual cells.7B step time falls212.9→26.1seconds,discriminator update frequency1→.19,and mean length1536→324.

**Conditions and limitations**: The8×per-step gain compares against maximum-length degeneration;it does not transfer to healthy pipelines or total training cost. Token loss masking alone establishes no sparse-backward acceleration. A uniform additive shift preserves batch variance;actual multiplicative damping/standardization require separate interpretation. Independent ablations,judge order/CI,subset splits and complete gate thresholds are unestablished.

**Datasets**: LMSYS-Chat-1M-Clean curated subset; Dolly/Self-Instruct/Vicuna/LMSYS

**Implementation conditions**: verl/GRPO,8H200,vLLM TP2,2epochs,batch256/validation600/minibatch256,4rollouts/prompt,prompt2048/response1536/T.8;actor lr1e-6/initial KL.03,critic lr5e-6/warmup80,initial actor:critic update ratio3. Evaluate every50steps. Author source entry is unestablished.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.843. 10-page formal PDF:first page,Sections2–5.3/Eqs1–7,Tables1–2 and limitations.Selected black-box/current-student objective,gating,reward alignment,main table and matched-hardware step profiling;no code execution or full mathematical audit.

[Data protocol](data-protocols.md#ce-gad)

## CPSD

**CPSD: Counterfactual Patches Self-Distillation in RLVR** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.2079/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2079.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2079/)

**Contribution**: Select in-group successful responses as privileged teacher context for actual student failure trajectories. Distil teacher candidate rankings in local decision-divergence windows while retaining global GRPO.

**Mechanism**: SEM selects winners by embedding-weighted edit distance over the first128tokens;teacher EMA rate is.01. First argmax divergence starts an8–64token patch,stopping after4consecutive low-JS positions. Apply top100ListMLE inside,with c=.25 and loss-value ratio cap=.25. Outside-patch distillation is0 while GRPO remains;shared-parameter updates can still change outside probabilities.

**Experimental protocol**: Qwen3-8B/4B,6tasks and150steps per method;report best mean@16 within50/150steps. Tool-use has4046train/68validation examples,four SciKnowEval domains are separate,and LCB-v6 lists131train/131test examples without established sample deduplication. CPSD-LM is the main method;the JS variant is an ablation.

**Results**: 8B six-task peak@150 mean is72.72 versus GRPO67.02/SDPO70.08;4B is69.16 versus64.94/65.41,but4B chemistry78.81 is below SDPO79.97. Tool-use SEM+ListMLE reaches69.49 versus random+ListMLE67.40/SEM+JS67.80. Tool-use ends11.8pp below its peak;keep endpoint and best values separate.

**Conditions and limitations**: Teacher ranks are invariant to order-preserving logit transforms;student temperature/calibration preservation does not follow. A loss-value cap does not bound gradient norms. Main tables select peaks on validation/test trajectories without established independent selection. Equal LCB counts of131prove neither overlap nor disjointness. Static SEM disagreement samples and online probes differ and cannot be pooled.

**Datasets**: Tool-use; SciKnowEval:biology/chemistry/physics/materials; LiveCodeBench-v6

**Implementation conditions**: verl/FlashAttention2/vLLM,4H200,lr3e-6,train batch32/minibatch8,8rollouts,response8192,distillation blend.5/topk100/is clip1.2.150steps take about3–6hours/task;an8-step warm timing average is distinct from full cost. Author source entry,thresholdϵand independent training seeds are unknown.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.2079. 17-page formal PDF:first page,Sections2–6/Eqs1–5 and Algorithm1,Tables1–4,AppendicesA–F and selected H invariance statements.Actual group/prefix teacher context,patch/rank/cap,main and factorial ablations,splits/budgets/peak-end;not complete proof or code audit.

[Data protocol](data-protocols.md#cpsd)

## RA-MOPD

**Rubric-Aware Multi-Expert Online Policy Distillation for Chinese Elementary School Essay Writing** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1115/) · [PDF](https://aclanthology.org/2026.emnlp-main.1115.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1115/) · [Code](https://github.com/TW-NLP/MOPD)

**Contribution**: Merge four genre-specific GRPO experts into one student through reverse KL at student-sampled prefixes,with rubric token weights and fixed cross-genre teacher mixing.

**Mechanism**: RW-KL partitions responses into10chunks and uses RM replacement perturbations as importance proxies. Rectify,normalize and max-rescale them into w=1+2a,recomputing every5steps;content/length effects remain entangled. CGM mixes teacher probabilities using validation-transfer top2weights at τ=.2. Both teacher forwards score the same student prefixes;there is no separate CE stream.

**Experimental protocol**: Main Qwen3-4B/additional1.7B;6000human essays,4genres/8dimensions,60/20/20prompt-disjoint splits and1200test prompts. RMs share the optimization rubric,so independent teacher ratings,holistic judges and register scores are reported separately. Three training seeds are distinct.

**Results**: 4B 8-Avg is4.21 versus Base MOPD4.09/GPT-5.3three-shot4.12,with97.8%routing. RW-KL/CGM each add0.06.1.7B reaches4.04 versus3.93. A+0.03difference from the four-expert baseline at p=.18 establishes no equivalence. Human/CRS scores are4.18/3.74;gold CRS is4.28. Best-single-expert3.91 is a model mean,not the per-dimension oracle near4.12.

**Conditions and limitations**: Domain training versus frontier inference is asymmetric;rubric gains do not measure teaching effects. Main-text CGM uses300validation prompts/genre;the appendix splits150for the matrix/150for τ selection. Preserve that description difference. Stage4’s two-epoch900-prompt scope relative to3600total training essays is unclear. RM QWK against adjudicated gold does not establish superhuman annotation.

**Datasets**: CHILD-ALIGN:6000essays/four genres/eight rubric dimensions

**Implementation conditions**: Stage4 uses4H800,11hBase/15hRA,rollout512/lr2e-6/batch2/device,RW-KL every5steps/10chunks. Full-pipeline SFT/RM/four-expert costs are separate. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1115. 23-page formal PDF:first page,Sections3/4.4/5 and Eqs9–16,Tables3–6/22/25–31;AppendicesD/E/F/I/Q/S/T.Selected actual student-prefix objective,attribution/mixing,splits,budget,human and comparative protocol.No complete proof/code audit.

[Data protocol](data-protocols.md#ra-mopd)

## pi-Flow

**pi-Flow: Policy-Based Few-Step Generation via Imitation Distillation** · ICLR 2026 Main · published

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.14974v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [Code](https://github.com/Lakonik/piFlow)

**Contribution**: Each student network call outputs a cheaply integrable dynamic-velocity policy. Match a frozen flow teacher with L2loss at continuous states actually visited by that policy.

**Mechanism**: A detached policy integrates with1/128substeps to generate intermediate states;query teacher and differentiable learner at those states,usually2per forward. DX/GMFlow policies avoid additional network calls while retaining integration work. FLUX starts on teacher trajectories and mixes toward teacher ratio0over2000steps;Qwen uses pure on-policy imitation,with micro-window3/128.

**Experimental protocol**: 675MDiT/12BFLUX/20BQwen-Image cover ImageNet256²and1024²text-to-image. The latter uses2.3Mtraining images;data-free training still uses generated captions. Evaluate COCO10000/HPS3200/OneIG1120prompts. COCO FID references real images;HPS FID references50-step teacher generations.

**Results**: Main1NFE GM-REPA FID2.85 improves on MeanFlow3.43.2NFE1.97 improves on MeanFlow2.20 but trails FACM1.52. Keep the40K GM-REPA3.08ablation separate.4NFE GM-FLUX has HPS teacher-FID14.3versus SenseFlow23.3and OneIG diversity.229versus.151;GM-Qwen diversity.180 remains below teacher.194.

**Conditions and limitations**: FLUX uses an off-policy-to-on-policy curriculum;the full run is not pure on-policy. Data-free training retains caption provenance. NFE differs from total integration work/full latency,and teacher OOD robustness matters. ICLR publication identity is confirmed;the read body is arxivv3HTML. Its author block matches proceedings,but PDF-first-page/final formal-body versions are unestablished.

**Datasets**: ImageNet256×256; 2.3Mcaptioned1MP training images; COCO-10k/HPSv2/OneIG-Bench

**Implementation conditions**: DiT lr5e-5/batch4096/main140Kor24Ksteps;FLUX3K/Qwen9K,lr1e-4/batch256/rank256,and2or4intermediate states. Total GPUh is unknown. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

Read version: arXiv2510.14974v3 HTML. arxiv2510.14974v3HTML title/byline,Sections3–5,Algorithms1–3,Tables1–9,AppendicesB.1–B.4/C;formal ICLR proceedings abstract/byline. Scientific detail refers to arxivv3;final formal-body version equivalence is unestablished.

[Data protocol](data-protocols.md#pi-flow)

## StepOPSD

**StepOPSD: Step-Aware Online Preference Self-Distillation for Agent Reinforcement Learning** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.209/) · [PDF](https://aclanthology.org/2026.findings-emnlp.209.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.209/)

**Contribution**: Rescore action-centered steps of current-student multi-turn trajectories with hindsight. Sign-preserving local multipliers and step budgets redistribute GRPO credit.

**Mechanism**: Refresh a stale-policy teacher every10steps. At failed-trajectory step boundaries,add the first successful in-group peer;without success,use a final-correctness flag. Δ is teacher-minus-student log probability at the same student step prefix. Set w=clip(2σ(sign(A)Δ),1−α,1+α),multiply A by1−λ+λw,and normalize with equal_step_mean_abs.

**Experimental protocol**: Qwen3-1.7B/Qwen2.5-3B;success on six ALFWorld categories and accuracy on seven Search-QA sets. NQ/Hotpot are training sources;others are out-of-domain.3827is the full ALFWorld task count,not established evaluation-split size. Additional α=.05variants run only selected environments.

**Results**: 3B α=.05/λ=.2achieves Heat79.1/PickTwo95.0,but ALF mean83.6 trails SDAR84.4.α=.05/λ=.05achieves Search mean45.7 versus GRPO+OPSD44.6,with Trivia61.6. Hotpot40.4 usesλ=.2/defaultα.1.7B λ=.05Heat60.9 exceeds GRPO40.0. These are separate configurations,not one universally best setting.

**Conditions and limitations**: λdecays to0within50steps;later teacher updates/Δcurves are diagnostics without actor shaping. Later drift does not identify active-shaping effects. Positive weight clipping/step normalization establish neither a full-policy KL trust region nor causal attribution. Independent seeds/CI,optimizer/lr,split counts and author code are unknown.

**Datasets**: ALFWorld; Search-QA:NQ/TriviaQA/PopQA/HotpotQA/2Wiki/MuSiQue/Bamboogle

**Implementation conditions**: At most150steps/4A800. ALF uses batch16×8rollouts,prompt2048/response512;Search uses batch128/prompt4096and E5retrieval. Defaultα=.2/λ=.2,GRPO KL.01,invalid-action penalty.1. Label additionalα=.05variants by environment;no author Code or complete environment is established.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.209. 11-page formal PDF:first page,Sections2.2–3.5/Eqs2–4,Table1,selected diagnostic/limitations passages;official article metadata/byline.Actual sampled prefixes,peer fallback,weight clipping/normalization,teacher refresh/decay,main variants and budget.No code/proof audit.

[Data protocol](data-protocols.md#stepopsd)

## X3-OPD

**X3-OPD: Distilling Reasoning into Large Audio-Language Models via On-Policy Alignment** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1917/) · [PDF](https://aclanthology.org/2026.emnlp-main.1917.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1917/)

**Contribution**: Align audio-student sampled reasoning trajectories with text-teacher scores at the same prefixes. Three symmetric data tiers cover textual logic,audio events and prosodic dialogue.

**Mechanism**: The30B-A3B audio student reads waveforms;the frozen235B-A22B text teacher reads matched text,questions and gold answers. Token log-teacher minus log-student advantages retain the asynchronous sampling-policy ratio. A short SFT warm-start precedes OPD. Gold conditioning establishes neither step correctness nor answer-free supervision.

**Experimental protocol**: The27.8K/32K/12Ktier instances total71.8K;the12Kwarm-start subset uses5:3:2sampling. Report four MMSU axes,three MMAU axes,BBA,MMAR and shifted video/audio-visual tasks separately. Semantic deduplication,exact test counts and training seeds are unknown.

**Results**: BBA93.6 versus base87.9 and MMAU-Sound88.3 versus85.7 improve. Phonology72.1/Style64.2/Music72.4 remain below base73.2/65.2/74.9;Music drops2.5pp. Removing Tier2gives Sound84.2;removing warm-start gives BBA90.5. Full-corpus warm-start reaches Sound89.1 but Music68.2,so gains are not universal across axes.

**Conditions and limitations**: Privileged teacher text/answers are not equivalent to acoustic evidence. Tier2human review covers only5%;ASR WER≤5%does not certify reasoning/prosody. Prose claims answer-free open-ended applicability while the actual objective conditions on a*;retain both scopes. CoT-score association establishes no shortcut elimination or causal mechanism. CI/full training wall time are unknown.

**Datasets**: Three-tier symmetric corpus:27.8K/32K/12Kinstances; MMSU/MMAU/BIGBenchAudio; MMAR/WorldSense/DailyOmni

**Implementation conditions**: Warm-start1epoch/batch128/lr1e-5;OPD AdamW lr2e-6/batch256/micro4/GPU,4rollouts/prompt/T1;32H20,PP2/TP4/EP4/CP1,teacher offload/recomputation. Recompute both log probabilities at update time;do not set the importance ratio to1. Audio encoder/LLM are trainable,speech tokenizer frozen. Author Code is unestablished.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1917. 14-page formal PDF:first page,Sections3–5/Eqs1–3,Tables1–4 and AppendicesA/C.Actual acoustic-student prefixes,gold-conditioned text teacher,corpus/warm-start,main/ablation and systems scope.Selected passages;no full proof or code audit.

[Data protocol](data-protocols.md#x3-opd)

## FDSD

**Full-Distribution Self-Distillation for Optimizing Soft Latent Reasoning** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.1972/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1972.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1972/)

**Contribution**: Use stochastic soft rollout distributions from an old policy as dense targets for advantage-weighted KL training of continuous concept reasoning. Retain this as an off-policy distribution-projection comparison.

**Mechanism**: Replay old soft concept trajectories. MoI combines top-K normalized probabilities,sampled one-hot observations and entropy into pt. Importance uses the selected-index probability,clip.1and stop-gradient advantage coefficients. Positive advantages attract and negative ones repel. Practical weighted CE differs from directly differentiating a full KL objective with θ-dependent importance.

**Experimental protocol**: Qwen2.5 at1.5B/3B/7B and Qwen3-4B-Base. GSM8K training supports GSM8K evaluation;MATH training supports MATH500/675-question Olympiad evaluation. Each configuration has3independent runs,each with32sampled decodes and1greedy trial. Three OOD sets are separate.

**Results**: 3B MATH500greedy reaches63.4 versus GRPO60.3,but Olympiad greedy25.1 is below25.8.7B GSMgreedy is92.0 versus91.4.4B Olympiad sampled34.2 is below GRPO34.4. On1.5B/single A100,stable-iteration generation82→88seconds/update40→43seconds imply about7%overhead,not total-training/all-model cost.

**Conditions and limitations**: The authors explicitly use off-policy old-rollout targets;retain this as a comparison to OPD that re-queries teachers at current-student prefixes. A MoI index ratio does not automatically prove unbiased continuous-density correction under changing soft-target maps.3run means/SD and Welch tests are not32training seeds;several4B cells are nonsignificant,and correction across24cells is unknown.

**Datasets**: GSM8K/MATH/MATH500/OlympiadBench; HellaSwag/ARC-Challenge/MMLU

**Implementation conditions**: VERL,8epochs,AdamW8bit lr1e-6/β.9/.99/weight decay.01,LoRA rank32/α64,gradient accumulation4. GSM uses4rollouts/batch256/output512;MATH uses8/batch512/output1024. Prompt512/T.6,warmup.1/cosine,no reference KL. Complete training hardware/budget and author Code are unknown.

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.1972. 13-page formal PDF:first page,Sections3–6/Eqs4–18,Tables1–6,AppendicesA–C.Selected old-rollout projection/stop-gradient implementation,main/ablations/splits/budget/statistics.No full proof/code audit.

[Data protocol](data-protocols.md#fdsd)

## Pivot-SD

**Pivot-SD: Efficient Self-Distillation for Masked Diffusion Language Models** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.2146/) · [PDF](https://aclanthology.org/2026.emnlp-main.2146.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2146/)

Formal-metadata byline: Seo Hyun Kim; Sunwoo Hong; Younwoo Choi; Chen-Hao Chao; Se-Young Yun; Rahul G Krishnan

The read PDF byline is retained separately.

**Contribution**: Select high-information pivots from a frozen-base dLM’s one-time offline trajectories. Apply CE to successful commitments and local unlikelihood to failed ones,as an offline local-credit comparison.

**Mechanism**: Record actual partially denoised states Mt,commitment positions and tokens. Select top-K by entropy effects on remaining masks,compile fixed Dpivot,and then train. Unsupervised token positions can still change through shared parameters;counterfactual entropy does not identify causal error locations.

**Experimental protocol**: Main LLaDA8B/transfer Dream7B. Each source uses200training questions,4rollouts each/800trajectories. GSM/MATH support math;AceCode supports code evaluation on MATH500/HumanEval+/MBPP+.256-token results use3whole-pipeline resamplings;512-token/extended-RL results are single runs.

**Results**: At256tokens,MATH37.47 versus SFT-GT35.47 and HumanEval+40.43 versus33.94 improve. MBPP+47.12±1.20 versus46.32±.45 is not claimed reliably separated. On2L40,offline generation2.5h+training.3h=2.8h;the22.9h5000-step RL comparison has a different budget,not an8×same-step speedup.

**Conditions and limitations**: Dpivot remains fixed from initialθ0without online resampling,so this is an offline control. The3runs jointly change200-question selection,trajectories and training seeds,not seed variance at fixed data.512-token values are single-run length transfer. Nonoverlapping1SDintervals are not significance tests. Local negative supervision/OOD code suppression need separate controls.

**Datasets**: GSM8K/MATH/AceCode; MATH500/HumanEval+/MBPP+

**Implementation conditions**: 2L40,offline1000optimizer steps/batch8/generation256;RL has separate1000/5000-step budgets.λneg is1/5for math and.02for code,selected on about100held-out examples. Evaluate top1/T0at500/1000checkpoints;trajectory temperature.9. A future MIT-release statement is not a verified repository licence;author Code is unestablished.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.2146. 17-page formal PDF:first page,Sections3.2–4/Eqs13–14/Algorithm1,Tables1–3,AppendicesC–D/I.Selected frozen offline pool,localized CE/unlikelihood,main/ablation,run scopes and budget/licence statements.No whole proof/code audit.

[Data protocol](data-protocols.md#pivot-sd)

## RoCo-ACE

**RoCo-ACE: Rollout-Conditioned Online Distillation for Retention-Aware Knowledge Injection** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1840/) · [PDF](https://aclanthology.org/2026.emnlp-main.1840.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1840/)

**Contribution**: Reweight distillation using reference-conditioned versus reference-free teacher scores on the same student rollout;add sparse CE for omitted authoritative anchors.

**Mechanism**: An EMA teacher supplies reference-conditioned forward-KL targets at actual student prefixes. Weights w0+βmax(0,Δ−τ) receive span smoothing and normalization. ACE supervises factual anchors at reference prefixes,weighted by missing coverage. Keep this teacher-forced branch separate from rollout distillation.

**Experimental protocol**: Main Qwen3-VL-8B and30B extension;report injection accuracy and the mean over6held-out retention sets for EVOKE/VP/Sci. Use original splits without retention examples in injection training. Qwen3-30B-A3B-Instruct-2507 judges binary factual correctness for open responses;exact sample counts and independent training seeds are unestablished.

**Results**: EVOKE injection/retention27.6/56.5 versus SDFT20.9/55.1 and base16.4/57.2:retention remains below the base. VP77.8/56.2 and Sci87.5/56.3. Mismatched references yield EVOKE18.5,fixed teacher25.6/57.0,and ACE-only25.1/53.6. Report individual retention axes alongside averages.

**Conditions and limitations**: Reference-induced likelihood is a support proxy,without certifying factual correctness or causal credit. Deterministic CJK/alphanumeric spans can miss semantic paraphrases;unsupervised context tokens still affect ACE predictions. KORE alone uses auxiliary general data for its constraint. Human-judge agreement,CI and complete contamination audits are unestablished.

**Datasets**: EVOKE;MLLM-CL VP/Sci; TreeBench/VStar/MathVision/MMStar/BabyVision/MM-SafetyBench

**Implementation conditions**: 5epochs/lr1e-5/warmup.05/bfloat16/ZeRO-3,batch1/device/accumulation8,text1536/generation1024;1rollout/prompt/T1/top-p1. EMA decay.999 each step;λRoCo1/w01/βΔ1/τ.2,λACE.2/u01/βmiss5. Freeze vision/aligner. EVOKE on16PPU takes about22h versus SDFT20h/SFT10h,representative wall time only. Author Code is unestablished.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1840. 23-page formal PDF:first page,Sections3.2–4.3/Eqs1–8,Tables2–3/16,AppendicesI–L.Selected mechanisms,main results,ablations,splits,judge and implementation;no full proof or code audit.

[Data protocol](data-protocols.md#roco-ace)

## RSTG

**Distill Where You Fail: Recovering Learning Signals of Negative RL-Groups from Adaptive Teacher Guidance** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.2089/) · [PDF](https://aclanthology.org/2026.emnlp-main.2089.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2089/)

Formal-metadata byline: Zhuowen Han; Jinwei Xiao; Zhengxi Lu; Renren Jin; Zhiyuan Yao; Yuxin Liu; Hongyan Hao; Yueqing Sun; Yu Yang; Xierui Song; Xunliang Cai; Deyi Xiong

The read PDF byline is retained separately.

**Contribution**: Recover dense signals in all-failed GRPO groups by combining teacher proficiency,token selection and SFT on correct teacher trajectories.

**Mechanism**: Enable OPD only for negative zero-variance prompts;teacher mean@8 weights log-teacher/student advantages at actual student prefixes. Min-max entropy and absolute discrepancy combine as Soft-OR=h+d−hd;top-k% tokens retain OPD and the rest receive0from this term. Keep correct-teacher-trajectory SFT separate;other groups use GRPO.

**Experimental protocol**: 3pairs:Qwen3 students1.7B/4B with4B-2507 teacher,and Qwen2.5 student3B with14B teacher. Separate57K DeepMath and25K code training. Math16/code4decodes,T1/top-p1/8192;APPS samples500problems. Decoding trials are not independent training seeds. The claimed equal allocation across3APPS difficulties cannot divide500exactly;exact allocation is unknown.

**Results**: 1.7B math mean55.39 versus GRPO+OPD51.37 and code67.11 versus64.55.4B reaches math66.89/code82.05,but AIME24at57.08 trails ReLIFT58.13 and Olympiad67.24 trails the mixture67.25.1.7B ablation:51.37→weighting52.69→token selection53.24→SFT55.39;the mask alone does not explain all gains.

**Conditions and limitations**: Teacher mean@8 estimates sampled proficiency,without validating token feedback at each erroneous prefix. Large discrepancies can include unreliable teacher regions;SFT and online supervision both cost compute. PDF Qi Gu versus metadata position10Xierui Song is preserved by source,without assuming a personal rename. CI,independent training seeds and selection generalization remain unknown.

**Datasets**: DeepMath57K/Eurus-RL-Code25K; AIME24/AIME25/MATH500/OlympiadBench; APPS500/MBPP+

**Implementation conditions**: VeRL/8A100,batch256/8rollouts/lr1e-6/8192,thinking disabled;math550/code400steps.β anneals from.005 by.00005 to.001. Main-text SFT selects the shortest correct of8teacher samples/prompt;the appendix2A100/about2h estimate uses1rollout/prompt,so budgets differ.3B→14B math takes about2.5days with about12h extra. Code entry unknown.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.2089. 14-page formal PDF:first page,Sections4–5/Eqs9–14,Table1/4,AppendicesA.2–A.5.Selected student-prefix feedback,selection,main/ablations,budgets and byline;not full proof or code audit.

[Data protocol](data-protocols.md#rstg)

## MENTOR

**MENTOR: Reinforcement Learning via Flexible Teacher-Optimized Rewards for Tool-Use Distillation** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.1286/) · [PDF](https://aclanthology.org/2026.emnlp-main.1286.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1286/) · [Code](https://github.com/choics2623/MENTOR-RL)

Formal-metadata byline: ChangSu Choi; Hoyun Song; Dongyeon Kim; Minkyung Cho; WooHyeon Jung; SunJin Park; NohHyeob Bae; Seona Yu; KyungTae Lim

The read PDF byline is retained separately.

**Contribution**: Turn verified teacher tool trajectories into flexible rewards on online student rollouts,allowing different call orders and multiplicities.

**Mechanism**: A frozen235Bteacher generates references once,filtered by gold final answers.10student rollouts/prompt receive GRPO rewards:.7correctness+.3equality to the teacher tool set+.1all calls executable. Set matching ignores order/count and does not validate argument semantics. This is reference-derived online behavioral feedback,without teacher-logit queries at every prefix.

**Experimental protocol**: AceReason-Math filtering yields1.27Ksuccessful trajectories;train only on math. Qwen2.5students1.5B/7B and Qwen3students1.7B/8B. OOD tool tests use BFCL5088items,Hotpot/2Wiki2000each and Bamboogle125. Main table reports10-run mean±SD;ablations train1configuration once/evaluate3times. Independent training-seed scope of the main table is unestablished.

**Results**: Qwen2.5-7B BFCL33.52/RAG20.73 versus Strict33.15/19.10;Qwen3-8B43.39/35.44 versus42.95/34.66. Set-matching ablation gives Math27.95/BFCL31.52/RAG21.08 versus ordered26.98/30.21/19.48. Keep these3-evaluation ablations separate from10-run main-table values.

**Conditions and limitations**: A successful reference tool set need not define the optimal strategy;AS distribution similarity establishes neither causal strategy transfer nor optimality. Executable calls can have semantically wrong arguments;set rewards ignore order/repetition. Main-table Bonferroni tests do not establish complete training variance. Independent contamination audit/environment are unestablished;Code binding is a body-linked entry.

**Datasets**: AceReason-Math1270verified teacher trajectories; Math-Forge-Hard/Omni-MATH/AIME/AMC/Minerva; BFCL-v4/HotpotQA/2WikiMultiHopQA/Bamboogle

**Implementation conditions**: 8H10080GB/2epochs/batch16/10rollouts;preprocessing1h+RL6h/about7h versus SFT1h+2h/about3h. The author revisiona15859124280e981259f544b6e526708b85c9cce has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels areMIT,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Python policy internals are outside this selection. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

Read version: EMNLP 2026 proceedings 2026.emnlp-main.1286. 31-page formal PDF:first page,Sections4–5/Eqs1–6,Table1/2/6/10–12/15,AppendicesB.1/B.3/C.1/C.4/C.7/D.3.Selected actual student-rollout reward,teacher reference construction,main/OOD/ablation,cost and implementation;no environment/code execution.

[Data protocol](data-protocols.md#mentor)

## RLAD

**Reinforcement-aware Knowledge Distillation for LLM Reasoning** · ICML 2026 Main · published

[Paper](https://proceedings.mlr.press/v306/zhang26bw.html) · [PDF](https://arxiv.org/pdf/2602.22495v3) · [Formal](https://proceedings.mlr.press/v306/zhang26bw.html)

**Contribution**: Embed teacher scores in an advantage-weighted ratio objective on online student rollouts,modulating imitation by the reward direction.

**Mechanism**: TRRD uses(student/old-student)^α(student/teacher)^(1−α),teacher log probabilities at student prefixes,PPO-style min/clipping and a separate reference KL. The geometric anchor lacks a normalization constant and is not automatically the actual sampling importance ratio. Formula/AppendixC give α1=GRPO and α0=teacher-oriented;the main-text endpoint statement is reversed and preserved separately.

**Experimental protocol**: Logic Qwen3 0.6B/1.7B students use an8Bteacher;math1.7B/8Bbase students use8B/32Bteachers,with post-trained settings separate.105KSkywork training selects the best AIME24checkpoint while also reporting that benchmark,creating selection reuse. Separate Mean@32,Pass@32 and STD@32;32decodes do not estimate independent training variance.

**Results**: 8B-base AIME24 Mean/Pass@32 is47.8/85.4 versus GRPO37.7/77.8,but Pass@32 trails KDRL86.1. Weak-teacher logic mean.946 trails GRPO.950 and MATH78.3 trails78.5. Table2has1.7B Avg39.0 versus prose38.4;Table3Qwen2.5gives56.5→59.1 versus prose54.2→56.7. Preserve these source conflicts without merging them.

**Conditions and limitations**: A min/clipping surrogate does not impose hard bounds on every ratio or full-vocabulary KL. Even inside[1−ε,1+ε],the symmetric log bound is−log(1−ε). Shared ratio/log-ratio/DPO structure does not establish gradient equivalence. The pure advantage term vanishes for all-failed zero-advantage groups. Teacher logits are required;independent training seeds/CI are unknown.

**Datasets**: K&K PPL2–PPL8; Skywork-OR1105K; GSM8K/MATH/AMC23/24/AIME24/25/MATH500

**Implementation conditions**: α.5,with additional student/teacher log-ratio clamp[−1,1]. Logic:8H200/group8/lr1e-6/micro32/global256/lower-upper clip.20/.28. Math:64H200/up to5epochs/micro16/global256/prompt2048/response8K–30K. The32H200batch profile is567.4s versus491.2s,about15.5%arithmetic overhead;preserve the prose about12% separately. Full-training GPUh/author Code unknown.

Read version: arXiv:2602.22495v3;ICML 2026 formal identity independently verified;formal PDF uninspected. Actual arxivv3HTML header,Sections4–5/Eqs3–5,Tables2–10 and AppendicesA–C selected;formal PMLR identity/byline separately verified,formal PDF not inspected.No full proof/code audit.

[Data protocol](data-protocols.md#rlad)

## SCoRe

**Student-Centered Distillation Narrows the Agentic Gap Between Small and Large LLMs** · ICML 2026 Main · published

[Paper](https://proceedings.mlr.press/v306/lyu26j.html) · [PDF](https://arxiv.org/pdf/2509.14257v3) · [Formal](https://proceedings.mlr.press/v306/lyu26j.html) · [Code](https://github.com/haruhi-sudo/SCoRe)

**Contribution**: Let students explore and teachers correct locally,then sample online from verified prefixes with teacher-corrected actions supplying key-step rewards.

**Mechanism**: MPS collects full trajectories from the BC-initialized student;the teacher fixes the earliest error and the student resumes. A trajectory can receive multiple interventions,with up to5attempts;SFT then uses fixed corrected data. Subsequent GRPO samples fresh suffixes from pre-correction prefixes:teacher-action agreement earns Rkey.5,valid formatting plus avoiding the original error earns.1,and final success takes precedence.10%hard-to-teach cases support exploration. Keep SFT and online reward branches separate.

**Experimental protocol**: Main7Bresults average8tasks with different metrics:teacher-judged math correctness and factual token F1. The 8B deep-search uses4text-only tasks without full browsing. AIME24/25have30problems each and5evaluation repeats,not training seeds. Training sources include WebWalker despite the unseen-deep-search claim;zero WebWalker item/semantic overlap is unestablished and transfer needs separate audit.

**Results**: 7Bmain mean52.3 versus BC43.0/BC+ARPO49.2 and teacher51.1;AIME25at28.7 trails teacher35.3 and Bamboogle72.8 trails73.2.8Bdeep-search30.5 versus teacher27.3 still trails DeepSeek32.4. Removing short horizons gives48.4 and removing key rewards49.7 versus full52.3. Preserve main BC43.0 separately from ablation initialization41.7.

**Conditions and limitations**: Online suffixes from fixed verified prefixes do not cover the full deployment-state distribution. Teacher-prompt localization and eventual success do not prove causal correctness of every edit. The O(H)bound requires state-distribution error/correction assumptions;shrinking a horizon bound does not prove actual variance decreases. Mixed F1/accuracy means,borrowed baselines and possible WebWalker overlap limit comparisons;CI/independent training seeds unknown.

**Datasets**: Tool-Star/NuminaMath/Omni/HotpotQA/2Wiki/WebWalker training sources; Eight reasoning plus four deep-search benchmarks

**Implementation conditions**: 8H20/3epochs/16rollouts/global128;correction/SFT costs separate.811/1260tokens per intervention are not full-pipeline cost;GPUh unknown. The author revision bdcedbe93db27e361215a17b80686fff2ce44b9c has a 3-file selection covering Python/shell interfaces from verified immutable directory items: RL/setup.py, RL/verl/base_config.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: arXiv:2509.14257v3;author-labelled camera-ready;ICML 2026 formal identity independently verified;formal PDF uninspected. Actual arxivv3HTML header,Sections4–5,Tables1–3/5–8,AppendixC and selected stated theorem conditions. Formal PMLR identity/byline separately verified;formal PDF uninspected. No full proof/code or environment audit.

[Data protocol](data-protocols.md#score)

## PURL

**Positive–Unlabeled Reinforcement Learning Distillation for On-Premise Small Models** · ICML 2026 Main · published

[Paper](https://proceedings.mlr.press/v306/kou26a.html) · [PDF](https://arxiv.org/pdf/2601.20687v1) · [Formal](https://proceedings.mlr.press/v306/kou26a.html)

**Contribution**: PURL converts one black-box teacher anchor into a probability target over candidates freshly generated by the current student. Stage I teacher-response SFT establishes a reference policy;Stage II uses anchor-conditioned local self-evaluation to redistribute mass within each new student candidate group. The online candidate-distribution update establishes its core scope.

**Mechanism**: For K student candidates per prompt,the anchor self-score defines r=s−s*,and D(k) is proportional to sigmoid(γr)exp(r/τ). qθ normalizes student sequence likelihoods within the sampled group. LDL-GRPO minimizes forward KL(D||qθ),with a separate KL penalty to the fixed SFT reference. The teacher generates the anchor;local anchor-conditioned evaluation scores candidates. Target stop-gradient and scorer-update conventions require implementation confirmation. Its GRPO name should be interpreted through this group-distribution objective.

**Experimental protocol**: Six tasks cover WritingPrompts,CompMath and A-OKVQA. Text students are Qwen2.5-7B and Llama3-8B;multimodal students are LLaVA7B and Qwen2.5VL7B. Use explicit task/backbone rows in Table2 because Table1 group headers conflict with appendix configurations. Raw and LC are raw and length-controlled win rates against GPT-4o. External judges are Qwen3-235B-A22B-Instruct-2507 or Qwen3-VL-235B-A22B-Instruct. Judge identity is distinct from the teacher producing anchors.

**Results**: In Table2,Qwen2.5-7B Geometry increases from SFT Raw/LC .613/.583 to LDL .724/.709;Anchor-GRPO scores .628/.608. Llama3-8B Geometry moves from .457/.437 to .638/.613. A-OKVQA MC moves from .131/.136 to .236/.231 for QwenVL,and from .131/.121 to .146/.141 for LLaVA. Qwen2.5-7B CFCW reaches .588/.553 versus SFT .538/.452. These are relative response win rates,including on multiple-choice and mathematics tasks.

**Conditions and limitations**: Order consistency and near-optimality bounds condition on local self-scores and their margins;the τlogK bound does not establish true-quality guarantees. Increasing K changes candidate coverage,normalization and compute. A once-per-prompt anchor budget requires caching:Algorithm1 places the teacher query inside the while loop,so cross-iteration reuse and Stage I teacher costs need separate accounting. Sequence-likelihood normalization is length-sensitive;Raw/LC evaluation does not measure training cost. Exact split sizes,semantic deduplication,full GPUh,training seeds and confidence intervals are unspecified.

**Datasets**: WritingPrompts creative writing and explanation; Competition Math counting and geometry; A-OKVQA multiple choice and rationale

**Implementation conditions**: Record K,γ,τ,β,anchor-cache keys and teacher calls separately. Log candidate sampling,anchor-conditioned scores,D construction,qθ normalization and reference KL. Match candidate and anchor budgets against Anchor-GRPO,and inspect whether D is detached and the scorer updates with the student. No author source entry is verified. First submission is2026-01-28;the readv1 PDF displays January29 while the same-version HTML renders August24. Retain this date artifact;equivalence between the formal33-page PDF and read22-pagev1 is unknown.

Read version: arxiv2601.20687v1; first submission2026-01-28;22-page PDF displays Preprint January29,2026. Read arxivv1 PDF first page,Sections3.2–3.4,Eqs1–4,Algorithm1,Tables1–2,AppendixC.1–C.4 and limitation passages;HTML cross-check. Formal PMLR PDF uninspected.

[Data protocol](data-protocols.md#purl)

## EDGE

**EDGE: Experience-Distillation for Guided Exploration in Agentic Reinforcement Learning** · EMNLP 2026 Main · published

[Paper](https://aclanthology.org/2026.emnlp-main.624/) · [PDF](https://aclanthology.org/2026.emnlp-main.624.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.624/) · [Code](https://github.com/xvolcano02/EDGE)

**Contribution**: EDGE treats the same policy conditioned on retrieved experience as a privileged teacher and distills its distributions at current-student token prefixes. An empirical experience-gain gate controls both guided rollouts and teacher feedback. Retrieval,utility updates,pruning and reflective expansion maintain the training scaffold.

**Mechanism**: Split G8 into4 experience-conditioned and4 plain-student trajectories. Their mean-reward difference Δe gates training. For Δe>0,the full group enters the RL baseline and distillation is active;for Δe≤0,only the4 plain trajectories enter RL and distillation is disabled. The privileged teacher is stop-gradient at student prefixes. The main equation uses full-vocabulary reverse KL;the implementation configuration uses student top20 tokens. Starting from an empty bank,retrieve top6 and select the highest cosine match;update utilities with µ.5,prune below−.1,and add at most3 experiences per step when success falls below.4.

**Experimental protocol**: ALFWorld and WebShop report task success rates;WebShop additionally reports a normalized score. A separate table compares multi-hop QA. Experience-augmented methods report mean±SD across3 random seeds. The7B ALFWorld timing configuration uses8 A10080GB and200 training steps. The read passages do not establish QA EM/F1 normalization or seed coverage. ALFWorld3827 denotes the environment task pool;WebShop1.1M denotes catalogue items.

**Results**: For7B,ALFWorld success is90.4±2.2 versus GRPO82.1,and WebShop success is82.6±3.8 versus70.1,a12.5-point difference. WebShop scores89.6 versus80.3 retain their separate unit. Removing the inference scaffold reduces ALFWorld90.4 to86.8,about96% retention. Removing distillation gives83.6,removing the gate72.3,and removing pruning86.7. ALFWorld Look is85.1 versus GRPO85.7. QA means are44.6 with GPT-4o reflection and43.4 with self-reflection,against SkillRL41.5 and SearchR1 38.7.

**Conditions and limitations**: Δe is estimated from4+4 sparse outcomes;positive gain is an empirical gate with no causal guarantee. The gate also changes the RL baseline and active trajectory count. Tail mass and renormalization of the top20 approximation require source inspection. Reusing the environment rollout budget still adds teacher scoring,retrieval and reflection:417.72 versus347.12 seconds per step is about20.3% overhead for the profiled7B ALFWorld configuration. Full GPUh,exact used training-task counts and semantic deduplication are unknown;3-seed SD does not establish uncertainty for every QA table.

**Datasets**: ALFWorld; WebShop; Multi-hop question answering

**Implementation conditions**: 8 A10080GB,200 steps,G8;417.72 versus347.12 seconds per step profiles7B ALFWorld. Full GPUh is unknown. The author revision c91bfbfd5d5e0d843b875910bfac21f798506766 has a 3-file selection covering dependency installation configuration; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

Read version: Formal EMNLP2026 main PDF;publication October2026;23pages. Formal PDF first page,method and loss equations,Tables1–3,scaffold-removal and component ablations,training configuration and per-step profiling appendix;selected passages.

[Data protocol](data-protocols.md#edge)

## SGCD

**Skill-Guided Continuation Distillation for GUI Agents** · EMNLP 2026 Findings · published

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1566/)

**Contribution**: SGCD generates skill-conditioned recoveries from GUI states actually reached by the student,and distills successful continuations into the plain policy. Live student-state collection followed by continuation SFT forms an iterative imitation-learning comparison,classified consistently with the catalogue DAgger-style related studies.

**Mechanism**: The current plain policy executes k steps,k1–20,before handing the actual environment state to the same policy with skill context. Keep recoverable cases where plain execution fails and skill-conditioned execution succeeds. Gemini3Pro constructs Continuation Plans,Critical Targets,Failure Traps and Success Criteria from successes and failures. Final-state verifiers and an LLM quality judge filter samples. Student prefixes remain context,pre-handoff actions are masked,and teacher-forced NLL trains successful skill continuations. Mix expert Dexp,plain-success D+ and Dcont,then refresh the policy and collection distribution.

**Experimental protocol**: The1432 generated training tasks span OS,Office,daily,professional and workflow tasks. Full-task success on OSWorld Verified is separate from continuation success on142 failed tasks. Qwen backbones cover8B/30B and STEP covers10B. Keep v0→v1 mixture ablations separate from final results after iterative training. Table9 lists9 applications plus multi-app,whereas AppendixF describes10 desktop applications;retain the differing units.

**Results**: Final full-task success is58.4 versus Instruct31.9 for30B,55.1 versus Instruct32.7/Thinking36.0 for8B,and53.2 versus24.1 for10B. On the142-task subset,continuation success is39.2 versus18.9 for8B and50.3 versus18.8 for30B. The v0→v1 baseline38.2/18.9 improves to45.7/29.8 with the full mixture,with full SR and continuation SR kept separate. For8B,Professional18 trails Thinking21 and EvoCUA25.

**Conditions and limitations**: Training optimizes NLL on fixed successful continuations;token KL or online RL feedback at newly executed student-continuation prefixes is unestablished. Compare actual-state collection separately from the optimization signal used by core OPD. Verifiers and quality judges depend on executable success criteria and judgment reliability. Claimed separation from OSWorld Verified lacks an independent semantic-deduplication audit. The full benchmark count,sampling M,iteration count,total trajectories,teacher interactions,GPUh and independent seeds/confidence intervals are unspecified.

**Datasets**: 1432 generated desktop training tasks; OSWorld Verified; 142 failed-task continuation subset

**Implementation conditions**: Training uses64 H100 on8 nodes,freezing ViT/aligner and updating only the language module with AdamW bf16. Qwen8B/30B use SWIFT/Megatron SFT:TP2/SP,micro2/global512,seq10240,lr1e-5/min1e-6,warm.05,2epochs,packing and last-turn masking. STEP10B uses STEPTRON:TP8/PP1/SP,seq131072,micro1/global32,3873iterations around2epochs,lr1e-4/min1e-5,warm200,wd0,β.9/.95,eps1e-8,clip1. No author source entry is verified;task-example repositories in the paper remain task resources.

Read version: Formal EMNLP2026 Findings PDF;publication October2026;19pages. Formal PDF first page,continuation collection and masked SFT objective,main and142-task continuation tables,v0-to-v1 mixture ablations,skill components,Appendices training configuration and task Table9;selected passages.

[Data protocol](data-protocols.md#sgcd)

## PMD

**Procedural Memory Distillation: Online Reflection for Self-Improving Language Models** · NeurIPS 2026 Main · officially accepted;proceedings publication unconfirmed

[Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1) · [Formal](https://neurips.cc/virtual/2026/poster/148323)

**Contribution**: PMD organizes successes,failures and feedback accumulated across student training batches into experience,insight and behavior memories for a training-time conditioned self-teacher. Fresh current-student trajectories receive reverse-KL supervision at the same student prefixes. Main evaluation uses the resulting student without external memory. This online policy update establishes its core scope.

**Mechanism**: Sample8 current-policy rollouts per prompt,update problem-specific experience and strategy/lesson insights,and retrieve global behaviors abstracted from semantic clusters. Eq7 applies reverse KL between the student-prefix distribution and a stop-gradient same-policy teacher conditioned on memory and current feedback. Experience stores at most5 successes+3 failures per problem;the global bank holds at most500 behaviors with default top3 retrieval through Qwen3-Embedding 0.6B. Main Eq3 describes epoch-level behavior updates,while Algorithm1 and the appendix give batch-level or per-step scheduling limits;source inspection is needed to resolve synchronization.

**Experimental protocol**: Qwen3-8B and OLMo3-Instruct-7B both use think-off. Four SciKnowEval subjects use answer-letter rewards and avg@16;LiveCodeBench v6 reports score@4. Table10 gives science train3901/test434 problems and coding train924/test131 problems. AppendixC.2 additionally describes half the unit tests for training versus fullv6 tests for evaluation;Table10 lists per-unit-test pass rate while the main text specifies sparse all-tests-pass rewards. Keep problem/test-case splits and mean scores/pass-any distinct;independent semantic or temporal decontamination is unknown.

**Results**: Science means increase from SDPO74.4 to77.2 for Qwen and69.5 to73.3 for OLMo;coding increases from47.9 to51.7 and45.0 to51.1. Relative gains are3.8%/5.5% in science and7.9%/13.6% in coding,distinct from percentage-point changes. Qwen transient memory gives science75.7/coding48.1 versus full PMD77.2/51.7;fixed memory gives65.0/47.5 and fixed policy54.0/35.9,with evaluation-time memory visibility retained separately. In16-rollout coverage analysis,2–4% of problems remain SDPO-only solves;coverage gains and strict set inclusion require separate interpretation.

**Conditions and limitations**: Evaluation mainly repeats a fixed problem distribution;problem-local memory,global behavior transfer and heterogeneous long-horizon tool environments need separate tests. Anti-shortcut rules reduce biology pattern-scanned contamination from about39% to3% under that filter definition. Keyword and single-example discourse analyses support style changes without establishing causal knowledge internalization;approximately160→440tokens comes from a hand-annotated matched example. On8 H200,median step time37.0→53.6seconds is1.45times and peak memory54.6→54.9GB;matched epochs do not match GPU budgets. Independent training seeds,confidence intervals,total GPUh and complete external behavior-abstraction costs are unreported.

**Datasets**: SciKnowEval:biology,chemistry,materials,physics; LiveCodeBench v6

**Implementation conditions**: A single node uses8 H200143GB,FSDP and SGLang0.4,with a same-backbone memory extractor colocated on GPU7;the global behavior evolver is GPT-5.4. Both domains use20epochs/batch32/8rollouts/prompt2048/response8192/model18944 and validate every5steps. Science uses lr1e-5/warm10/mini32/α.5/top100;coding uses lr1e-6/warm0/mini1/α1/top20/EMA.01,with per-token IS. Keep full-vocabulary Eq7 separate from configured top-k approximations;tail and normalization conventions are unknown. Author Code is unverified;manage the readv1 separately from v2 dated2026-12-03 and any formal proceedings version.

Read version: Actually read archived24-page PDF with arxiv2607.01480v1 header dated2026-07-01;latestv2 dated2026-12-03 not read. Read archived PDF first page,Sections3–4/Eqs1–8,Tables2–3/7/10–11,Figures3–4 and selected memory/implementation appendices;inspected pages1–9,15–18,20–24. Text extraction is not full proof/code review.

[Data protocol](data-protocols.md#pmd)


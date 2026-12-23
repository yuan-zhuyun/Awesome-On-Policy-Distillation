# Author implementations and access conditions

[Catalogue](../README.md)

## Revisiting OPD

[Paper](https://arxiv.org/abs/2603.25562v2) · [PDF](https://arxiv.org/pdf/2603.25562v2) · [Formal](https://openreview.net/forum?id=uZbZb058bA) · [Code](https://github.com/hhh675597/revisiting_opd)

The implementation applies separate log-softmax operations on the teacher's top-32 support; its full_reverse label denotes this truncated objective. Optional special-token masking removes only the first occurrence of each specified token and is disabled by default; mathematics-only and mixed-task runs use separate launch configurations.

- hhh675597/revisiting_opd · commit f32f284f25bae5b16d2d44ee336b52851dccc736

verl/trainer/ppo/core_algos.py; verl/trainer/ppo/ray_trainer.py; verl/workers/actor/dp_actor.py; examples/opd/opd_alfworld_qwen2.5_7b_it.sh

## OPCD

[Paper](https://arxiv.org/abs/2602.12275v2) · [PDF](https://arxiv.org/pdf/2602.12275v2) · [Code](https://github.com/microsoft/LMOps/tree/main/opcd)

The on_policy_merge actor supports different KL directions and optional top-K renormalization. The mathematics default sets kl_renorm_topk=False, which is not overridden by a README description; the relevant configuration uses batch 128, one rollout and a 16,384-token limit, with a teacher fallback.

- microsoft/LMOps · commit 6f53ef41c951de0962bbf27fe3f5819eabc8ce0e

opcd/verl/verl/trainer/ppo/core_algos.py; opcd/scripts/math_eval.sh; opcd/verl/verl/trainer/ppo/ray_trainer.py; opcd/verl/verl/workers/actor/dp_actor.py

## G-OPD / ExOPD

[Paper](https://arxiv.org/abs/2602.12125v2) · [PDF](https://arxiv.org/pdf/2602.12125v2) · [Code](https://github.com/RUCBM/G-OPD)

The sampled advantage is λ(log p_teacher−log p_base)−(log p_old_student−log p_base). λ=1 recovers ordinary OPD without reward mixing; the example uses batch 1,024, one rollout, length 16,384, learning rate 1e-5, eight GPUs and 32 mathematics validation samples. The full reference-log-probability worker, datasets and grading pipeline were not completely verified.

- RUCBM/G-OPD · commit 37371a4c31ad7947746200d234161769191f4748

math_eval/run_eval_math.sh; code_eval/scripts/run_lcb_gen.sh; verl/verl/workers/actor/dp_actor.py; verl/examples/g_opd/run_qwen3-4b-g-opd.sh

## SDPO

[Paper](https://arxiv.org/abs/2601.20802v2) · [PDF](https://arxiv.org/pdf/2601.20802v2) · [Formal](https://proceedings.mlr.press/v306/hubotter26a.html) · [Code](https://github.com/lasgroup/SDPO)

The trainer collects successful answers by rollout-group identifier, optionally excluding the current response, and combines them with environment feedback; absent feedback and answers produce a zero mask. The actor supports full/top-K matching with tail or renormalization, α=0 forward KL and α=1 reverse KL, and EMA; the example uses eight rollouts, batch 32, learning rate 1e-6, top-20 reverse KL, EMA rate 0.01 and four validation samples.

- lasgroup/SDPO · commit 7c457fc1b1f636ae794eb0362ba37d4743b06fbc

verl/trainer/ppo/core_algos.py; verl/trainer/config/sdpo.yaml; verl/trainer/ppo/ray_trainer.py; verl/workers/actor/dp_actor.py

## SDFT

[Paper](https://arxiv.org/abs/2601.19897v2) · [PDF](https://arxiv.org/pdf/2601.19897v2) · [Formal](https://proceedings.mlr.press/v306/shenfeld26a.html) · [Code](https://github.com/idanshen/Self-Distillation)

The online forward-KL implementation uses α=0 for teacher-to-student KL, a no-gradient teacher updated by EMA at 0.01, and skips the first three loss tokens; the example uses one rollout, length 1,024 and gradient accumulation of 32. Science evaluation uses greedy decoding up to 2,048 tokens and exact XML extraction; tool evaluation uses greedy decoding up to 1,024 tokens and action-counter/merged-dictionary comparison rather than tool execution.

- idanshen/Self-Distillation · commit d77573212fa0a3ae2eeb64b9b44db1c251f75e3e

distil_trainer.py; eval_science.py; eval_tooluse.py; distil_config.py

## OPSD

[Paper](https://arxiv.org/abs/2601.18734v4) · [PDF](https://arxiv.org/pdf/2601.18734v4) · [Formal](https://proceedings.mlr.press/v306/zhao26be.html) · [Code](https://github.com/siyan-zhao/OPSD)

The frozen-teacher path disables LoRA; β=0 gives teacher-to-student forward KL and λ=1 student rollouts. The example uses LoRA rank/alpha 64/128, batch 4×8, length 1,024, temperature 1.1 and learning rate 5e-6; evaluation allows 38,912 tokens and distinguishes PassN, AvgN and majority vote. An EMA teacher is an alternative, not an additional simultaneous teacher.

- siyan-zhao/OPSD · commit ae7d2519e94920c4eb6206c0c26de46d9c50abae

grpo_train.py; opsd_train.py; opsd_trainer.py; sft_train.py

## DistiLLM-2

[Paper](https://arxiv.org/abs/2503.07067v2) · [PDF](https://arxiv.org/pdf/2503.07067v2) · [Formal](https://proceedings.mlr.press/v267/ko25a.html) · [Code](https://github.com/jongwooko/distillm-2)

The distillm_v2 loss contrasts chosen/rejected local divergences, gradually changes β from 1 to 1.5 and derives α from sequence-average log-probability differences. Its trainer consumes prebuilt pairs; judging pairs questions by exact text and computes (wins+0.5×ties)/parseable comparisons in both response orders.

- jongwooko/distillm-2 · commit fe4cf9bfbb4f83219dd1d69219800164b59685fa

src/distillm_trainer.py; training_configs/qwen2.5-1.5b-distillm2.yaml; eval/build_evaluation.py; src/run_distillm.py; eval/grading.py; eval/run.sh

## GAD

[Paper](https://arxiv.org/abs/2511.10643v3) · [PDF](https://arxiv.org/pdf/2511.10643v3) · [Code](https://github.com/microsoft/LMOps/tree/main/gad)

The critic is not a value regressor: teacher and student responses are scored separately, masked scores are summed over each sequence, and the loss is −log sigmoid(R_teacher−R_student); the actor uses GRPO. README warmup, gad and eval branches are distinct, and the gad training branch does not substitute for eval generation scripts. ROUGE logs are diagnostics rather than GPT-4o quality scores.

- microsoft/LMOps · commit 6f53ef41c951de0962bbf27fe3f5819eabc8ce0e

gad/scripts/train/gpt5-chat-filtered-7b-adversarial-lr1e-6.sh; gad/local_docker.sh; gad/tools/export_lmsys_parquet.py; gad/scripts/generate/parallel_generate.sh

## CRISP

[Paper](https://arxiv.org/abs/2603.05433v7) · [PDF](https://arxiv.org/pdf/2603.05433v7) · [Code](https://github.com/HJSang/CRISP_Reasoning_Compression)

The worker computes chunked full-vocabulary reverse KL; β affects JSD only. Hard teacher copying is optional with a default interval of zero, so reproducing the paper requires explicitly setting 50.

- HJSang/CRISP_Reasoning_Compression · commit f99b4098bc9bbed923e96aac389d17aa69bd1f24

workspace/src/self_distill_hybrid/opsd_trainer.py; workspace/scripts/sft/train_opsd.sh; workspace/src/self_distill_hybrid/opsd_worker.py; workspace/src/rewards/dual_path_math_verify.py; workspace/src/self_distill_hybrid/config/opsd_trainer.yaml; workspace/src/data/process_eval_data.py; workspace/src/self_distill_hybrid/sd_verifier.py

## OPD Survey

[Paper](https://arxiv.org/abs/2604.00626v5) · [PDF](https://arxiv.org/pdf/2604.00626v5) · [Project](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation)



## RLSD

[Paper](https://arxiv.org/abs/2604.03128v2) · [PDF](https://arxiv.org/pdf/2604.03128v2) · [Formal](https://neurips.cc/virtual/2026/poster/152431) · [Code](https://github.com/iie-ycx/RLSD)

The weight is exp(sign(A)×(log p_teacher−log p_student)), clipped to [0.8, 1.2]; mixing with λ=0.5 gives [0.9, 1.1], detached before multiplication by A. The launcher overrides YAML's four rollouts with eight, and uses synchronization/decay intervals 20/60 rather than the paper's 10/50.

- iie-ycx/RLSD · commit aca313b978de4fb3a509ddf1831bf61fe597a2eb

examples/visual_rl/rlsd_train.sh; verl/trainer/opsd_main.py; verl/trainer/opsd_trainer.py; verl/workers/actor/dp_opsd_actor.py

## Rethinking OPD

[Paper](https://arxiv.org/abs/2604.13016v2) · [PDF](https://arxiv.org/pdf/2604.13016v2) · [Code](https://github.com/Thinking-Space/Rethinking-OPD)

The CLI defaults to rule-based grading; --enable_model_verifier loads a 3B fallback after rule failure, accepting an exact A result. It averages samples per question before the overall mean and separately reports any-correct; distinct 4-grams use whitespace tokenization, whereas length uses the Qwen tokenizer.

- Thinking-Space/Rethinking-OPD · commit 87d4f704aa8e895f133118eef720606d388d52cc

verl/verl/trainer/ppo/core_algos.py; on_policy_distillation.sh; scripts/val/eval/gen_vllm.py; scripts/val/eval/grade.py

## AOPD

[Paper](https://arxiv.org/abs/2605.06387v4) · [PDF](https://arxiv.org/pdf/2605.06387v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.238/) · [Code](https://github.com/stargazer319/AOPD)

The pass@k estimator is 1−C(n−c, k)/C(n, k), with k=1 equal to candidate-average accuracy. AIME, HMMT and Minerva use the final complete boxed answer plus math_verify, while MATH500 uses another grader; β endpoints are 1 for forward KL and 0 for reverse KL, and top-32 teacher probabilities remain unnormalized.

- stargazer319/AOPD · commit ce015567f45ff5f9fd9a6e699b056c928ca08d4c

qwen3_8b_aopd_distill.sh; qwen3_8b_gkd_distill.sh; qwen3_8b_opd_distill.sh; tool_alpaca_aopd_distill.sh; verl/utils/reward_score/math_robust.py; scripts/infer/general_inference.py

## vOPD

[Paper](https://arxiv.org/abs/2605.07865v2) · [PDF](https://arxiv.org/pdf/2605.07865v2) · [Formal](https://neurips.cc/virtual/2026/poster/149290) · [Code](https://github.com/holi-lab/vOPD)

The top-20 baseline renormalizes both distributions and detaches the KL baseline before applying the completion mask. Mathematics and multiple-choice evaluation dispatch to separate graders and report AvgN, PassN and string-majority accuracy; multiple-choice indices are zero-based.

- holi-lab/vOPD · commit 6e830374a7ed5a5a4160de4f2305bab7053345ad

src/opd_train.py; src/opd_trainer.py; configs/training/default.yaml; configs/training/full-opd.yaml; scripts/run_eval.sh; src/evaluate.py; src/evaluate_math.py; src/evaluate_mcq.py

## DAgger

[Paper](https://arxiv.org/abs/1011.0686v3) · [PDF](https://arxiv.org/pdf/1011.0686v3) · [Formal](https://proceedings.mlr.press/v15/ross11a.html)



## MiniLLM

[Paper](https://arxiv.org/abs/2306.08543v6) · [PDF](https://arxiv.org/pdf/2306.08543v6) · [Formal](https://openreview.net/notes/edits/attachment?id=3WaZmFp0Sq&name=pdf) · [Code](https://github.com/microsoft/LMOps/tree/main/minillm)

The loss accumulates future rewards, divides by remaining valid length, whitens and detaches them; policy gradients use a single-step importance weight and PPO clipping, alongside full-vocabulary cross-entropy minus entropy and a pretraining-text loss. Evaluation samples independently and records ROUGE and average output length; an example uses seed 10, temperature 1, top-p 1, total length 512 and prompt length 256.

- microsoft/LMOps · commit 6f53ef41c951de0962bbf27fe3f5819eabc8ce0e

minillm/evaluate_exposure_bias.py; minillm/evaluate_main.py; minillm/train_minillm.py; minillm/minillm/trainer.py; minillm/evaluate.py; minillm/scripts/gpt2/eval/eval_main_dolly.sh

## GKD

[Paper](https://arxiv.org/abs/2306.13649v3) · [PDF](https://arxiv.org/pdf/2306.13649v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5be69a584901a26c521c2b51e40a4c20-Abstract-Conference.html)



## Many Faces of OPD

[Paper](https://arxiv.org/abs/2605.11182v2) · [PDF](https://arxiv.org/pdf/2605.11182v2) · [Formal](https://neurips.cc/virtual/2026/poster/153073)



## AntiSD

[Paper](https://arxiv.org/abs/2605.11609v1) · [PDF](https://arxiv.org/pdf/2605.11609v1) · [Formal](https://neurips.cc/virtual/2026/poster/149938) · [Code](https://github.com/FloyedShen/AntiSD)

In the jsd_unbiased branch, u=log p_teacher−log p_student and renyi_sign=−1 produces 0.5(log 2−softplus(u)); changing raw/reverse alone does not reverse the sign. The main teacher_perp launcher exponentiates negative mean teacher log-probability on student samples, applies 0.93/1.07 thresholds after warm-up and per-sequence λ, with clipping and adaptive scaling. Ray validation and mathematics rewards were checked, but multiple configuration versions remain distinct.

- FloyedShen/AntiSD · commit 1ee032d57fac333d2420121ac07e66a072f5368f

verl/workers/actor/dp_actor.py; recipe/antisd/_launchers/launch_short.sh; recipe/antisd/run/qwen3-8b/antisd.sh; verl/trainer/ppo/ray_trainer.py; verl/utils/reward_score/math_reward.py

## OmniOPD

[Paper](https://arxiv.org/abs/2606.01476v2) · [PDF](https://arxiv.org/pdf/2606.01476v2)



## OPID

[Paper](https://arxiv.org/abs/2606.26790v1) · [PDF](https://arxiv.org/pdf/2606.26790v1) · [Code](https://github.com/jinyangwu/OPID)

The step_priority route uses step skills first and episode skills as fallback, rescoring the same old response for teacher log-probabilities. The main ALFWorld launcher sets adv_estimator=opid, both skill weights to 0.001, stepadv=0 and opd_loss_coef=0; the GiGPO path combines outcome advantages with detached log p_teacher−log p_old. An additional actor OPD loss is optional and disabled there, and asynchronous analysis failure produces zero teacher signal.

- jinyangwu/OPID · commit 37a15a5f3c0f1ecc651e4be4a0c257b313fa0756

verl/trainer/ppo/core_algos.py; examples/opid_trainer/run_alfworld_opid_guide.sh; examples/opid_trainer/run_search_opid_guide.sh; opid/__init__.py; gigpo/core_gigpo.py; verl/trainer/ppo/ray_trainer.py; verl/workers/actor/dp_actor.py

## Purified OPSD

[Paper](https://arxiv.org/abs/2607.02234v1) · [PDF](https://arxiv.org/pdf/2607.02234v1)



## CARE-OPD

[Paper](https://arxiv.org/abs/2611.34756v1) · [PDF](https://arxiv.org/pdf/2611.34756v1)



## Uni-MOPD

[Paper](https://arxiv.org/abs/2611.34397v1) · [PDF](https://arxiv.org/pdf/2611.34397v1) · [Code](https://github.com/AmberHeart/Uni-MOPD) · [Project](https://amberheart.github.io/Uni-MOPD/)

The described implementation uses a custom first-order backward expression p×(log p−log q−KL). Higher-order differentiation is unsupported.

- AmberHeart/Uni-MOPD · commit 41106bed778a1533ed3b0f701d525acd2d9612bc

configs/train/unimopd_uniform_rkl.yaml; ms-swift/swift/megatron/trainers/gkd_trainer.py; ms-swift/swift/megatron/trainers/vocab_parallel_utils.py; ms-swift/swift/trainers/rlhf_trainer/gkd_trainer.py

## OmniMeld

[Paper](https://arxiv.org/abs/2611.33861v1) · [PDF](https://arxiv.org/pdf/2611.33861v1)



## ViCARD

[Paper](https://arxiv.org/abs/2611.33437v1) · [PDF](https://arxiv.org/pdf/2611.33437v1)



## Branch and Consolidate

[Paper](https://arxiv.org/abs/2611.32515v1) · [PDF](https://arxiv.org/pdf/2611.32515v1)



## ELPSD

[Paper](https://arxiv.org/abs/2611.32452v1) · [PDF](https://arxiv.org/pdf/2611.32452v1)



## STAR

[Paper](https://arxiv.org/abs/2611.32472v1) · [PDF](https://arxiv.org/pdf/2611.32472v1) · [Code](https://github.com/xiaolingdudu/STAR)

The teacher_regularization=ema configuration has update_rate=0 and therefore freezes the teacher. The union of student-top-100 and positive-teacher-top-20 support plus a tail bucket is not full-vocabulary matching; the historical loss averages valid tokens per microbatch before sequence/rank scaling. The public 27B constant-learning-rate recipe differs from the released step-80 decay schedule, for which documentation supplies overrides.

- xiaolingdudu/STAR · commit a72681e1bb2ef53907e46062b959a9a489625cf8

verl/trainer/ppo/core_algos.py; evaluation/routing_scoring.py; scripts/evaluate.py; scripts/train.sh

## CaptionOPD

[Paper](https://arxiv.org/abs/2611.32463v1) · [PDF](https://arxiv.org/pdf/2611.32463v1)



## Veto

[Paper](https://arxiv.org/abs/2601.07155v3) · [PDF](https://arxiv.org/pdf/2601.07155v3) · [Formal](https://aclanthology.org/2026.findings-acl.2094/) · [Code](https://github.com/jjun-0824/Veto)

The GSM configuration uses reverse_kl with β decreasing from 1.2 to zero, unlike the main-table forward-KL/β=0.8 description. The implemented schedule also differs from repeatedly multiplying β as suggested by the algorithm pseudocode.

- jjun-0824/Veto · commit 0ff04a0de21e93bb7e13beaa55d37fd6975dd70e

config/kd_train.yaml; eval/eval_code.py; eval/eval_gsm.py; eval/eval_summ.py

## ORBIT

[Paper](https://arxiv.org/abs/2601.08310v2) · [PDF](https://arxiv.org/pdf/2601.08310v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.36/)



## DASD

[Paper](https://arxiv.org/abs/2601.09088v1) · [PDF](https://arxiv.org/pdf/2601.09088v1) · [Project](https://github.com/D2I-ai/dasd-thinking)



## CORD

[Paper](https://arxiv.org/abs/2601.16547v1) · [PDF](https://arxiv.org/pdf/2601.16547v1) · [Formal](https://aclanthology.org/2026.findings-acl.1581/)



## DAIL (offline control)

[Paper](https://arxiv.org/abs/2602.02405v2) · [PDF](https://arxiv.org/pdf/2602.02405v2) · [Formal](https://proceedings.mlr.press/v306/mendes26b.html) · [Code](https://github.com/ethanm88/DAIL)

The student_propose generation script swaps proposer/validator views to implement the paper's direction, unlike the default reverse mode. Thresholds zero and one trigger special branches rather than merely continuous numeric settings; the pipeline depends on SLURM and was not independently run.

- ethanm88/DAIL · commit af48eb43ea8464ad575087f1a5acafedb6f3776c

eval/collate_reasoning.sh; train/dail_train.py; train/training_file_utils.py; train/conf/train.yaml

## π-Distill / PI-OPSD

[Paper](https://arxiv.org/abs/2602.04942v3) · [PDF](https://arxiv.org/pdf/2602.04942v3) · [Formal](https://proceedings.mlr.press/v306/penaloza26a.html)



## Prefix OPD

[Paper](https://arxiv.org/abs/2602.15260v1) · [PDF](https://arxiv.org/pdf/2602.15260v1) · [Formal](https://aclanthology.org/2026.findings-acl.1276/)



## GATES

[Paper](https://arxiv.org/abs/2602.20574v1) · [PDF](https://arxiv.org/pdf/2602.20574v1) · [Project](https://alexstein.app/publications/)



## MTP Self-Distillation

[Paper](https://arxiv.org/abs/2602.06019v2) · [PDF](https://arxiv.org/pdf/2602.06019v2) · [Code](https://github.com/jwkirchenbauer/mtp-lm)

The ConfAdapt stops before the first below-threshold position and emits at least one token; it neither collects arbitrary noncontiguous confident positions nor uses teacher verification. gsm8k_mtp8_ca90 sets do_sample=False, k=8, threshold 0.9 and batch one; logs separately record effective k, generation tokens/second, prefill and compilation time.

- jwkirchenbauer/mtp-lm · commit 167413ea3c0113a51c6f7f3f281f60324169c608

litgpt/pretrain.py; litgpt/mtp.py; config_hub/lm_eval/default_mtp.yaml; config_hub/lm_eval/gsm8k_mtp8_ca90.yaml; litgpt/scripts/push_lmeval_metrics_to_wandb.py; litgpt/generate/base_mtp.py

## DDT / IDFT (offline control)

[Paper](https://arxiv.org/abs/2602.12222v2) · [PDF](https://arxiv.org/pdf/2602.12222v2) · [Code](https://github.com/zhangmiaosen2000/Towards-On-Policy-SFT)

The HD sets λ from answer-conditioned full-vocabulary entropy/log|V| and mixes (1−λ)log p_target+λ log p_drafter; both streams share new tokens, and only the drafter remains after the separator. The example is not online optimization. IDFT detaches its weights and uses γ clipping/scheduling, distinct from fully differentiating the scalar expression; the theoretical claim remains bounded by the appendix's condition.

- zhangmiaosen2000/Towards-On-Policy-SFT · commit dc9b5df31673dd2ecfebefe8963ec8a322dd9a6a

IDFT/verl/trainer/fsdp_polylog_trainer.py; IDFT/verl/trainer/fsdp_sft_trainer.py; HintedDecoding/Run_HD_example.py; HintedDecoding/phi_utils.py; HintedDecoding/sampling/hinted_decoding.py

## 𝒳-KD

[Paper](https://arxiv.org/abs/2602.12674v1) · [PDF](https://arxiv.org/pdf/2602.12674v1)



## TSD-KD

[Paper](https://arxiv.org/abs/2603.13260v1) · [PDF](https://arxiv.org/pdf/2603.13260v1) · [Formal](https://iclr.cc/virtual/2026/poster/10006422) · [Project](https://github.com/kmswin1/TSD-KD)

The a76fdb9e63 project version contains entropy and ranking helpers, but DistillTrainer merely inherits SFTTrainer without wiring online generation, teacher calls or the corresponding training losses into its training path.

## EOPD

[Paper](https://arxiv.org/abs/2603.07079v3) · [PDF](https://arxiv.org/pdf/2603.07079v3) · [Formal](https://proceedings.mlr.press/v306/jin26e.html) · [Code](https://github.com/WLS04/EOPD)

The teacher registers as RefPolicy; a batch copy replaces the first response token 151643 with 151645 for Qwen EOS handling, and workers return ref_entropy plus optional ref_topk. The actor requires entropy and teacher top-K, with distinct student full/local normalization switches. main_eval averages existing responses and then averages by data_source; it neither generates responses nor estimates pass@8.

- WLS04/EOPD · commit a09cc1fa3a457b61515ca1b5f3c3fff2252eccbb

verl/trainer/ppo/core_algos.py; verl/workers/actor/dp_actor.py; verl/trainer/main_eval.py; verl/trainer/config/evaluation.yaml; verl/trainer/ppo/on_policy_distill_trainer.py; verl/utils/reward_score/math_dapo.py

## REOPOLD

[Paper](https://arxiv.org/abs/2603.11137v2) · [PDF](https://arxiv.org/pdf/2603.11137v2) · [Formal](https://neurips.cc/virtual/2026/poster/150064)



## PACED

[Paper](https://arxiv.org/abs/2603.11178v3) · [PDF](https://arxiv.org/pdf/2603.11178v3) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

The worker supports sample weights, but the associated trainer generates softmax(reward/β) weights rather than the paper's pre-estimated p(1−p). The Appendix B.2 boundary concerning partially unavailable material remains; this is not a complete reproduction of the method.

- HJSang/OPSD_OnPolicyDistillation · commit 39b3b0a5dccbc02b8f1908468bb685d2ea386d9a

scripts/opd/train_opd.sh; src/opd/opd_trainer.py; src/opd/losses.py; src/opd/opd_worker.py

## OEL

[Paper](https://arxiv.org/abs/2603.16856v2) · [PDF](https://arxiv.org/pdf/2603.16856v2) · [Code](https://github.com/microsoft/LMOps/tree/main/oel)

Previously inspected fixed-version source evidence specifies eval_wo_experience=True, held_out_size128/held_out_rollout1, val_only, T.7/p.8/k20 and seed=CKPT. Appendix C.4 instead defines top256 student support and the final-checkpoint mean over 10 seeds; these are distinct evaluation scopes.

- microsoft/LMOps · commit 6f53ef41c951de0962bbf27fe3f5819eabc8ce0e

oel/verl/verl/trainer/ppo/core_algos.py; oel/verl/verl/workers/actor/dp_actor.py; oel/usage_example.sh; oel/scripts/textgame_consolidate.sh; oel/scripts/textgame_eval_inturn.sh

## Self-Distillation Degradation

[Paper](https://arxiv.org/abs/2603.24472v4) · [PDF](https://arxiv.org/pdf/2603.24472v4) · [Formal](https://openreview.net/forum?id=Az7guis46K) · [Code](https://github.com/beanie00/self-distillation-analysis)

Selected-source inspection of 7 author-source files at f067e2a809 covered README, actor/core, small-question launch/evaluation, epistemic counting and hint experiments. The unified release includes SDPO/SRPO/RLSD/RLRT, which are distinct experiments; the small-question example uses seen64/B64/G8/JSD.5/top100/lr1e-5 without environment feedback and is not the full DAPO configuration. Epistemic counts are lowercase substring counts, not word-boundary or tokenizer counts.

- beanie00/self-distillation-analysis · commit f067e2a80923c02f7385006c6020a5eef3eab9c5

verl/trainer/ppo/core_algos.py; analyzing_reasoning_behavior/eval_with_hint.py; eval/check_epistemic_tokens.py; eval/eval.py

## SRPO

[Paper](https://arxiv.org/abs/2604.02288v1) · [PDF](https://arxiv.org/pdf/2604.02288v1) · [Formal](https://proceedings.colm.cc/paper_files/paper/2026/hash/9cdb4f8c4dfa13284d2d5a6e7853e5a2-Abstract-Conference.html)

No additional implementation-specific claim is established.

## StableOPD

[Paper](https://arxiv.org/abs/2604.08527v1) · [PDF](https://arxiv.org/pdf/2604.08527v1)

No author-code evidence resolves the tail-condition ambiguity.

## Skill-SD

[Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1) · [Formal](https://neurips.cc/virtual/2026/poster/151567)

No additional implementation-specific claim is established.

## RLTF-SD / FM

[Paper](https://arxiv.org/abs/2602.02482v2) · [PDF](https://arxiv.org/pdf/2602.02482v2) · [Formal](https://proceedings.mlr.press/v306/song26c.html) · [Code](https://github.com/lili-chen/rltf) · [Project](https://rl-textfeedback.github.io/)

Prior implementation evidence concerns the first-turn baseline and rl_reweight_mask path. The arXiv byline uses J. Andrew Bagnell while formal metadata uses Drew Bagnell; both source-specific forms are retained.

- lili-chen/rltf · commit 22ddfd7d16516702d252f8ed253b11afaeed782b

tinker_cookbook/rl/train.py; tinker_cookbook/recipes/rltf/train_with_critique.py; experiments/reasoning/knights_knaves_sd.py; tinker_cookbook/rl/data_processing.py

## OpenClaw-RL

[Paper](https://arxiv.org/abs/2603.10165v2) · [PDF](https://arxiv.org/pdf/2603.10165v2) · [Code](https://github.com/Gen-Verse/OpenClaw-RL)

The hybrid launch uses student support K4, up to3 hints, sequence_optimal, gap clip1 and RL/OPD weights1/1; hint choice uses sequence intersection counts at the same PRM step. Weights softmax(old-logp) are detached, the globally normalized teacher−old gap is clipped before weighting, and globally normalized current/old ratios receive PPO clipping and support summation; this is not KL between two locally normalized distributions.

- Gen-Verse/OpenClaw-RL · commit f48ac358adf9873b5cb2210f1cb234a52ed8a8a3

openclaw-combine/openclaw_combine_select_rollout.py; openclaw-opd/topk_distillation_loss.py; openclaw-rl/oel/eval/personalization_evaluator.py; openclaw-combine/hint_opd_loss.py

## Nemotron-Cascade 2 MOPD

[Paper](https://arxiv.org/abs/2603.19220v2) · [PDF](https://arxiv.org/pdf/2603.19220v2) · [Data](https://huggingface.co/datasets/nvidia/Nemotron-Cascade-2-RL-Data) · [Model](https://huggingface.co/nvidia/Nemotron-Cascade-2-30B-A3B)

No complete end-to-end training-recipe release is established.

## SD-Zero

[Paper](https://arxiv.org/abs/2604.12002v2) · [PDF](https://arxiv.org/pdf/2604.12002v2) · [Code](https://github.com/princeton-pli/Self-Distillation-Zero)

Selected-source inspection verifies teacher construction chat(x)+y+Pr+y, loss only on the second y and logit alignment. Defaults NUM_REVISIONS=1/REVISE_CORRECT=0 differ from the paper's3 revisions and restatement of correct solutions; two sequential SFT stages also differ from the joint two-term description.

- princeton-pli/Self-Distillation-Zero · commit fdaeb0b0a88d111372a355260bf2235daa09ae13

scripts/distill.sh; self-distillation/examples/configs/distillation_math.yaml; self-distillation/nemo_rl/algorithms/distillation.py; scripts/run_srt_data.sh

## Lightning OPD (offline control)

[Paper](https://arxiv.org/abs/2604.13010v3) · [PDF](https://arxiv.org/pdf/2604.13010v3) · [Code](https://github.com/jet-ai-projects/Lightning-OPD)

The8B release requires SFT_CHECKPOINT and cached parquet, with rollout-num-gpus0, globalbatch256/max4096/lr2e-6 and num-rollout3000. eval_config resolves dataset overrides→defaults→CLI before injecting rm_type/metadata but does not itself generate or score answers; the main8B launch lacks evaluation arguments, so utility availability does not establish all six benchmark protocols.

- jet-ai-projects/Lightning-OPD · commit cd6b559dfedf091c316c761d566e99dc62d14fb9

slime/rollout/on_policy_distillation.py; data_curation/prepare_lightning_opd.py; configs/lightning_opd/qwen3-4b-lightning-opd.py; slime/utils/ppo_utils.py; slime/utils/eval_config.py; configs/lightning_opd/qwen3-8b-lightning-opd.py

## π-Play

[Paper](https://arxiv.org/abs/2604.14054v2) · [PDF](https://arxiv.org/pdf/2604.14054v2) · [Project](https://github.com/zhyaoch/pi-play)

No additional implementation-specific claim is established.

## TIP

[Paper](https://arxiv.org/abs/2604.14084v4) · [PDF](https://arxiv.org/pdf/2604.14084v4) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

The author-linked shared repository contains a losses.py helper for entropy^α×JSD^γ sampling without replacement. The corresponding opd_worker uses full-token divergence/sample weighting without calling that helper; SoftOR/Topρ/2% entropy-clipping entry points are not established. Chunked RKL and tool masks do not prove release of the complete TIP table recipe.

- HJSang/OPSD_OnPolicyDistillation · commit 39b3b0a5dccbc02b8f1908468bb685d2ea386d9a

scripts/opd/train_opd.sh; src/opd/opd_trainer.py; src/opd/losses.py; src/opd/opd_worker.py

## CaOPD

[Paper](https://arxiv.org/abs/2604.16830v1) · [PDF](https://arxiv.org/pdf/2604.16830v1) · [Code](https://github.com/SalesforceAIResearch/CaOPD)

Selected-source inspection covers completion/demo/note replacement, retokenization, no_grad teacher and calibration metrics. The main entry leaves alpha unchanged, so DistilConfig alpha0 means FKL and EMA0.01, unlike the paper's RKL/0.05. Calibration clears old/sampling logps while the main path enables IS and later subtracts them, exposing a default-path conflict rather than an established out-of-box reproduction.

- SalesforceAIResearch/CaOPD · commit 46624a0111d5697df0089ec66c1da249ce59f84c

distil_trainer.py; eval/calibration_metrics.py; distil_config.py; main.py

## HPD (offline-prefix control)

[Paper](https://arxiv.org/abs/2604.20244v2) · [PDF](https://arxiv.org/pdf/2604.20244v2) · [Code](https://github.com/zwhong714/Hybrid-Policy-Distillation)

Main HPD uses multinomial sampling on fixed prefixes with detached adv1/adv2. eval.py requests1 answer per row and reads choices0; boxed, Answer and math_verify checks are combined with OR, and Olympiad additionally uses OBJudge with numeric checks after removing think content. Printed acc/mean@32 is a row-score mean without an internal n32 loop; defaults T1/p.7/20480 differ from T.7/p.95/10240.

- zwhong714/Hybrid-Policy-Distillation · commit 492b98c58dc66a8bc02cd360cf3a1d5aec0b5855

LlamaFactory/src/llamafactory/train/hpd.py; verl/recipe/HPD/dp_actor.py; verl/recipe/HPD/run_hpd.sh; evaluation/eval/eval.py; evaluation/eval/llm.py; evaluation/eval/objudge.py

## SCOPE

[Paper](https://arxiv.org/abs/2604.10688v2) · [PDF](https://arxiv.org/pdf/2604.10688v2) · [Formal](https://aclanthology.org/2026.emnlp-main.1131/) · [Code](https://github.com/machine981/SCOPE) · [Data](https://huggingface.co/datasets/Machine981/SCOPE) · [Model](https://huggingface.co/Machine981/SCOPE-Qwen3-1.7B)

The paper favors high PPL in the correct branch, whereas the inspected release launch favors high mean-logp; branch weights sum to branch sample count rather than1. The paper objective and that release's default training recipe therefore require separate interpretation.

- machine981/SCOPE · commit f2d4a2a0e79c167a8ee15d50735f8d35348d3dc1

verl/trainer/ppo/core_algos.py; run_experiment_distill_1_5b.sh; verl/workers/actor/dp_actor.py; scripts/eval/eval_benchmark.py; verl/trainer/ppo/ray_trainer.py; verl/utils/reward_score/math_robust.py

## Temporal SD / NPD

[Paper](https://arxiv.org/abs/2604.20733v2) · [PDF](https://arxiv.org/pdf/2604.20733v2)

No additional implementation-specific claim is established.

## GUI-SD

[Paper](https://arxiv.org/abs/2605.00642v3) · [PDF](https://arxiv.org/pdf/2605.00642v3) · [Formal](https://neurips.cc/virtual/2026/poster/155839) · [Code](https://github.com/zhangyan-ucas/GUI-SD-code) · [Project](https://zhangyan-ucas.github.io/GUI-SD/) · [Data](https://huggingface.co/datasets/yankie123/GUI-SD-data)

The inspected implementation uses1−H/logV rather than exp(−H/τ); default uniform-entropy disables position weighting and runs2 epochs rather than1. EMA.95 and teacher no_grad are present.

- zhangyan-ucas/GUI-SD-code · commit 76c0031daadd59de639f411fe8feeef69b7a44eb

GUI-SD_scripts/train.sh; swift/rlhf_trainers/gkd_trainer.py; swift/rlhf_trainers/opsd_trainer.py

## MAD-OPD

[Paper](https://arxiv.org/abs/2605.01347v1) · [PDF](https://arxiv.org/pdf/2605.01347v1) · [Code](https://github.com/chiefovoavicii/MAD-OPD)

Two valid final confidence values receive softmax weighting; otherwise both weights are.5. Privileged debate contexts independently force-decode identical student tokens. The LCB wrapper calls external lcb_runner with v6, n16/T.7/p.8/16384/timeout10; the wrapper does not establish a complete audit of the external scorer or logit sidecar.

- chiefovoavicii/MAD-OPD · commit 6c7a66a96d7e942d25c2be57743b6b969584748d

mad_opd/trainers/mad_opd_core.py; mad_opd/trainers/mad_opd_trainer.py; mad_opd/_bootstrap.py; scripts/run_mad_opd.sh; eval/bfcl_eval.py; eval/livecodebench_eval.py; mad_opd/trainers/vllm_teacher_manager.py; mad_opd/_mad_opd_args.py

## Uni-OPD

[Paper](https://arxiv.org/abs/2605.03677v2) · [PDF](https://arxiv.org/pdf/2605.03677v2) · [Code](https://github.com/WenjinHou/Uni-OPD)

Selected-source evidence includes sampled teacher−student log probabilities, failure masking and the margin-helper call. The specific margin_shift.py helper implementation remains unverified, so the complete implementation is not established.

- WenjinHou/Uni-OPD · commit 08fcec0f5e652d0f63724d31f53dd71bbcacba4a

miles/miles/backends/training_utils/loss.py; miles/miles/utils/arguments.py

## Near-Policy Distillation

[Paper](https://arxiv.org/abs/2605.05940v1) · [PDF](https://arxiv.org/pdf/2605.05940v1)

No released-code implementation audit is established.

## Hindsight Compacts

[Paper](https://arxiv.org/abs/2605.06188v2) · [PDF](https://arxiv.org/pdf/2605.06188v2) · [Code](https://github.com/jaeh8nkim/hindsight)

Lockstep branches start from the same initial snapshot, sample candidate batch32 with4 rollouts each, and select the first correct response versus preferentially a terminated incorrect response; updates require16 matched prompts and log candidate counts/joint yield. Optimizer-state switching adds cost. Evaluation defaults to8 samples with per-answer correctness/length/truncation; the default Qwen launch includes three benchmarks and needs explicit BENCHMARKS expansion for six.

- jaeh8nkim/hindsight · commit df146f1f51daf39142f75e53930cd83da8b4f286

data.py; opsd.py; scripts/qwen3_8b.sh

## SimCT

[Paper](https://arxiv.org/abs/2605.07711v5) · [PDF](https://arxiv.org/pdf/2605.07711v5) · [Formal](https://neurips.cc/virtual/2026/poster/153233) · [Code](https://github.com/sunjie279/SimCT)

_build_virtual_vocab_logits averages selected raw logits rather than the paper's conditional log-softmax values, with shared items drawn from the first position. The launcher uses1 epoch/lr5e-7 instead of v5's2 epochs/1e-6; the gate helper reads a fallback threshold0 and the script does not explicitly set2, but the dataclass default is unresolved, so the gate cannot be declared definitely disabled.

- sunjie279/SimCT · commit cf0f33a0e6c967d4b74ea32b2dba12be01b73b9e

kdflow/algorithms/simple_ctkd.py; kdflow/algorithms/span_ctkd.py; scripts/ctopd/qwen25_phi4_span_mix10k_lr5e-7.sh

## GeOPD

[Paper](https://arxiv.org/abs/2611.34700v2) · [PDF](https://arxiv.org/pdf/2611.34700v2) · [Project](https://github.com/YeeCharm/GeOPD)

No complete core-training implementation release is established.

## PreserveReward

[Paper](https://arxiv.org/abs/2611.34446v1) · [PDF](https://arxiv.org/pdf/2611.34446v1)

No additional implementation-specific claim is established.

## Visual Cue OPD

[Paper](https://arxiv.org/abs/2611.32292v1) · [PDF](https://arxiv.org/pdf/2611.32292v1)

No additional implementation-specific claim is established.

## Rethinking Reasoning Effort

[Paper](https://arxiv.org/abs/2611.32131v1) · [PDF](https://arxiv.org/pdf/2611.32131v1)

No additional implementation-specific claim is established.

## HuluOPD

[Paper](https://arxiv.org/abs/2611.32021v1) · [PDF](https://arxiv.org/pdf/2611.32021v1)

No additional implementation-specific claim is established.

## cOPD Dual Branch

[Paper](https://arxiv.org/abs/2611.28359v1) · [PDF](https://arxiv.org/pdf/2611.28359v1)

No additional implementation-specific claim is established.

## PBSD

[Paper](https://arxiv.org/abs/2605.05040v2) · [PDF](https://arxiv.org/pdf/2605.05040v2) · [Code](https://github.com/LucasXinYu/PBSD)

Prior inspection identifies the sequence logistic margin, teacher LoRA disabling and no_grad. Release default correctness_gate=True learns only teacher-correct/student-wrong pairs and also supports offline best-of-N positives, unlike the unqualified paper algorithm. Default beta, table recipes and the full tool-evaluation chain remain unresolved; complete reproduction is not established.

- LucasXinYu/PBSD · commit a6419407be9d39e75afc44446a057c75adc75a2d

pbsd_train.py; pbsd_trainer.py; eval/evaluate_math.py

## UniSD

[Paper](https://arxiv.org/abs/2605.06597v3) · [PDF](https://arxiv.org/pdf/2605.06597v3) · [Code](https://github.com/Ahren09/UniSD) · [Project](https://unifiedsd.github.io/)

Selected-source evidence covers q95 normalization/capping, forward KL, response-first reduction and auxiliary branches. The recommended orchestrator uses γ.001/aux.01/EMA.98 while direct CLI defaults use γ1/aux.1; star mode does not automatically set clipping, so all five mechanisms cannot be assumed enabled.

- Ahren09/UniSD · commit beef9a05611c20541e49ff1607fb44e2c97124fa

src/train/train_args.py; src/train/train_unisd.py; src/trainers/unisd_trainer.py; scripts/run_experiments.py

## Prune-OPD

[Paper](https://arxiv.org/abs/2605.07804v3) · [PDF](https://arxiv.org/pdf/2605.07804v3) · [Code](https://github.com/yangzhch6/Prune-OPD)

The launcher sets rollout.name=vllm; the actor applies topK-gap weights before apply_prune_opd_to_scores, and the trainer writes next length to meta_info.max_response_length. vLLM clips this to the static maximum for train max_tokens/padding, whereas validation uses val_kwargs. The grader defaults to rules with explicit CompassVerifier opt-in, and mean_score/best_score are separate.

- yangzhch6/Prune-OPD · commit bff2e0006b180b539653d866cab74f1825be542e

on_policy_distillation.sh; experiments_scripts/prune-opd-deepseek-r1-distill-qwen-1.5b-justrl-deepseek-1.5b.sh; verl/verl/trainer/ppo/ray_trainer.py; verl/verl/utils/prune_opd.py; scripts/val/eval/gen_vllm.py; scripts/val/eval/grade.py; verl/verl/workers/actor/dp_actor.py; verl/verl/workers/rollout/sglang_rollout/sglang_rollout.py

## ErrOPD

[Paper](https://arxiv.org/abs/2605.08737v2) · [PDF](https://arxiv.org/pdf/2605.08737v2) · [Code](https://github.com/LiXin97/ErrOPD) · [Project](https://lixin.ai/ErrOPD/)

Selected-source inspection identifies separate full-vocabulary RKL and teacher-sampled FKL branches, loss masks and protocol selection in an unapplied/unexecuted patch relative to G-OPD d6cb4f7. The authors state that some job-infrastructure helpers are unavailable.

- LiXin97/ErrOPD · commit 9544c5ea30bc38e899b39c934ea36cb7953cf913

scripts/score_core.py; scripts/opd_arms.sh

## OPHSD

[Paper](https://arxiv.org/abs/2605.08741v1) · [PDF](https://arxiv.org/pdf/2605.08741v1) · [Formal](https://neurips.cc/virtual/2026/poster/149380) · [Code](https://github.com/zzy1127/OPHSD-On-Policy-Harness-Self-Distillation)

Chunked reverse_kl is student||teacher, with teacher no_grad, context alignment and default chunk512. Formula direction and implementation differ; supervised-token aggregation does not unconditionally give equal weight to each response.

- zzy1127/OPHSD-On-Policy-Harness-Self-Distillation · commit f55ccef01a7c68b19cb276955cb4dc7323ec3e1e

ophsd_train/src/ophsd/batch_builder.py; ophsd_train/src/ophsd/losses.py; ophsd_train/src/ophsd/ophsd_trainer.py

## COPSD

[Paper](https://arxiv.org/abs/2605.09548v1) · [PDF](https://arxiv.org/pdf/2605.09548v1) · [Code](https://github.com/cisnlp/COPSD) · [Data](https://huggingface.co/datasets/yihongLiu/COPSD-AfriMGSM-TrainDataset)

The evaluation distinguishes any(correct) from mean correctness. Although the paper calls the objective RKL, the default launch uses beta0 without use_tinker_loss and clip.05, producing full-vocabulary KL(teacher||student) via generalized_jsd; the teacher disables LoRA on the frozen base. Default scripts do not establish reproduction of the paper's RKL table.

- cisnlp/COPSD · commit 4f4410730e9b6775a30d20f4b6e141cba2e87590

multilingual_opsd_train.py; multilingual_opsd_trainer.py; african_langs_eval/evaluate_math.py; african_langs_scripts/run_all_opsd_4b_train.sh

## EffOPD

[Paper](https://arxiv.org/abs/2605.11739v3) · [PDF](https://arxiv.org/pdf/2605.11739v3) · [Formal](https://neurips.cc/virtual/2026/poster/154435) · [Code](https://github.com/caiyuchen-ustc/EffOPD)

Selected-source evidence verifies exponential triggers, a fixed50-question accept/reject set, successive>= acceptance with restore-on-failure and base updates. Extrapolation is limited to attention/MLP parameters and uses effective2k, not2^k, displacement scaling.

- caiyuchen-ustc/EffOPD · commit 3b384903dddc9d139aa9cfe9f628dea5fc649c5b

EffOPD/verl/examples/effopd/train_qwen3_4b_math.sh; EffOPD/verl/verl/trainer/config/ppo_trainer.yaml; EffOPD/verl/verl/trainer/ppo/ray_trainer.py; EffOPD/verl/verl/workers/fsdp_workers.py

## Robo-MOPD

[Paper](https://arxiv.org/abs/2611.30997v1) · [PDF](https://arxiv.org/pdf/2611.30997v1)

No additional implementation-specific claim is established.

## Long-Document Agent Post-Training

[Paper](https://arxiv.org/abs/2611.30090v1) · [PDF](https://arxiv.org/pdf/2611.30090v1)

No additional implementation-specific claim is established.

## Recurrent Computation KD

[Paper](https://arxiv.org/abs/2611.28603v1) · [PDF](https://arxiv.org/pdf/2611.28603v1)

No additional implementation-specific claim is established.

## Muted Distillation

[Paper](https://arxiv.org/abs/2611.28445v1) · [PDF](https://arxiv.org/pdf/2611.28445v1)

No additional implementation-specific claim is established.

## Learning Dynamics / KL Routing

[Paper](https://arxiv.org/abs/2611.27125v1) · [PDF](https://arxiv.org/pdf/2611.27125v1) · [Code](https://github.com/zhangxinnan123/learning-dynamic-opd)

R1 low-coverage/R2 teacher-mass voting approximates the nucleus from visible topK candidates. Default eps_low2 means teacher/student ratio>3 versus paper threshold6, without a launcher override, leaving the main-table recipe unresolved.

- zhangxinnan123/learning-dynamic-opd · commit f145d4bbdf04221381f81aad5c7c4879d55d8ca8

verl/trainer/distillation/hybrid_masks.py; experiments/math/run_sft.sh

## Future-OPSD

[Paper](https://arxiv.org/abs/2611.26954v1) · [PDF](https://arxiv.org/pdf/2611.26954v1) · [Code](https://github.com/Jingchensun/future-opsd) · [Project](https://jingchensun.github.io/future-opsd/)

Selected-source evidence verifies two-future log probabilities, mixing, clipping-before-centering and frozen reference. The default launch can run Naive and needs explicit contrast/lambda.75 for Future; optional hint/label/outcome branches are not the main algorithm. README discloses selection among three training seeds.

- Jingchensun/future-opsd · commit 265f110936d0189cad47eef41565b36c56ebc7ac

eval/eval_model.sh; train/train_opsd.sh; train/rl/verl/trainer/ray_trainer.py

## MSD

[Paper](https://arxiv.org/abs/2605.02971v3) · [PDF](https://arxiv.org/pdf/2605.02971v3) · [Formal](https://neurips.cc/virtual/2026/poster/151163) · [Code](https://github.com/weiliang822/MSD)

Selected-source inspection verifies full-vocabulary RKL, teacher no_grad, per-response DPSW normalization and on/off-policy switches. Release defaults target nine languages on one GPU at lr2e-5, differing from the main four-language/four-GPU grid.

- weiliang822/MSD · commit c7d9dcac42d46f6b0a6a7227f38fff02d63e88a4

scripts/train_qwen3_8b.sh; src/distil_trainer.py; main.py; src/distil_config.py

## BRTS

[Paper](https://arxiv.org/abs/2605.09725v3) · [PDF](https://arxiv.org/pdf/2605.09725v3) · [Code](https://github.com/BWGZK-keke/BRTS)

Selected-source inspection verifies separate selected-teacher-context forward/backward, teacher-topK targets and bootstrap scoring. Bootstrap explains why30-question results need not change in1/30 increments, so decimal grids alone do not establish erroneous tables.

- BWGZK-keke/BRTS · commit 3885b180f8ceb7c2240fa4c10b2f7519ec94b106

verl/verl/trainer/ppo/metric_utils.py; verl/verl/trainer/ppo/ray_trainer.py; verl/verl/workers/actor/dp_actor.py; forward.sh

## STEPS

[Paper](https://arxiv.org/abs/2605.10194v2) · [PDF](https://arxiv.org/pdf/2605.10194v2)

No additional implementation-specific claim is established.

## CREDIT

[Paper](https://arxiv.org/abs/2605.11613v1) · [PDF](https://arxiv.org/pdf/2605.11613v1)

No additional implementation-specific claim is established.

## OGLS-SD

[Paper](https://arxiv.org/abs/2605.12400v2) · [PDF](https://arxiv.org/pdf/2605.12400v2)

The paper builds on OPSD and describes a reimplemented hybrid baseline; this does not establish release of OGLS-SD's own steering implementation. Its algorithm and hyperparameter evidence should remain separate from the upstream OPSD repository.

## Sparse-to-Dense

[Paper](https://arxiv.org/abs/2605.12483v5) · [PDF](https://arxiv.org/pdf/2605.12483v5) · [Formal](https://aclanthology.org/2026.findings-emnlp.639/) · [Code](https://github.com/HJSang/OPSD_OnPolicyDistillation)

The available README and TIP/PACED-related backends do not establish the complete teacher-RL→dual-bridge→fresh-data student-RL orchestration. Cached-logit generation and all stage/evaluation scripts are not fully verified, and full reproduction is not established.

- HJSang/OPSD_OnPolicyDistillation · commit 39b3b0a5dccbc02b8f1908468bb685d2ea386d9a

scripts/opd/train_opd.sh; src/opd/opd_trainer.py; src/opd/losses.py; src/opd/opd_worker.py

## RESD

[Paper](https://arxiv.org/abs/2605.12741v1) · [PDF](https://arxiv.org/pdf/2605.12741v1) · [Code](https://github.com/horizon-llm/RESD)

Archived components expose global/per-instance playbooks, failure reflection/curation, cache switches and an optional student playbook that defaults off. The launcher matches EMA 0.0001, reverse KL and top 100, but its default success reweighting=true and null teacher-probability cap must be distinguished from task-table settings; dependencies and full evaluation are not fully verified.

- horizon-llm/RESD · commit edcf397518dd2df34e8827f336b283a99b13f97b

selfevolve/resd/run_manufactoria_has_resd_stream_qwen3_4b_fsdp.sh; verl/trainer/ppo/ray_trainer.py; verl/workers/actor/dp_actor.py; selfevolve/resd/trainer/ppo/stream_trainer.py

## Revisiting DAgger (mixed-policy control)

[Paper](https://arxiv.org/abs/2605.12913v1) · [PDF](https://arxiv.org/pdf/2605.12913v1)

A dedicated complete implementation of mixed collection, expert-action supervision and 466-task evaluation has not been verified. OpenHands and a related STACX application are framework/dependency relationships, not verification of this paper's method code.

## TGPO

[Paper](https://arxiv.org/abs/2605.13230v3) · [PDF](https://arxiv.org/pdf/2605.13230v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.1172/)

Math-Verify, OpenR1, verl and vLLM are dependencies rather than a verified dedicated TGPO release. The top 1 and normalized top-K objectives are established by the paper's formulas, not by verification of a complete author training stack.

## Prefix Teach, Suffix Fade

[Paper](https://arxiv.org/abs/2605.13643v2) · [PDF](https://arxiv.org/pdf/2605.13643v2)

Appendix A.11 contains a lightweight reference function for top 2 margins, RSS-BIC's two means/cutpoint penalty, full-supervision fallback and length reweighting. It is not a complete sampling/training/evaluation stack, and the mentioned verl_topk path does not establish a dedicated author repository.

## SDAR

[Paper](https://arxiv.org/abs/2605.15155v1) · [PDF](https://arxiv.org/pdf/2605.15155v1) · [Code](https://github.com/ZJU-REAL/SDAR)

Archived teacher/gate detachment, the positive logP_teacher−logP_student sign and addition to GRPO agree with Appendix A's weighted-likelihood derivation. The code's auxiliary default 0.1 differs from the paper's0.01 and requires a launcher override; complete skill retrieval and main-table launchers are not fully verified.

- ZJU-REAL/SDAR · commit aef3e1460492ea4f6f3eefd0bf7836ebd75d7425

verl/trainer/ppo/core_algos.py; verl/trainer/ppo/sdar_utils.py; verl/workers/actor/dp_actor.py

## RWOPD / NL-to-SVA

[Paper](https://arxiv.org/abs/2605.13501v2) · [PDF](https://arxiv.org/pdf/2605.13501v2) · [Formal](https://neurips.cc/virtual/2026/poster/149770) · [Code](https://github.com/zanehpn/LLM4SVA)

Archived checks cover common token IDs, separate prompt-length slicing, teacher no_grad, sum(weight*loss)/sum(weight) and skipping empty sets. Data construction, weights, GRPO/IPO controls and commercial wrappers are not fully released; a README NeurIPS 2026 claim is separate from independently verified official conference identity.

- zanehpn/LLM4SVA · commit 80658a9d77936e0f9bd0d98ec6dc98e56109297c

eval/run_funcatk_eval.py; src/distillation.py; training/rwopd/run_opd_codev_to_qwen.py; src/pec_yosys.py

## DeltaPrompts

[Paper](https://arxiv.org/abs/2605.15532v3) · [PDF](https://arxiv.org/pdf/2605.15532v3) · [Formal](https://neurips.cc/virtual/2026/poster/153494)

A dedicated author data-synthesis/OPD implementation has not been verified; imagededup is a deduplication dependency. The 235B serving, divergence smoothing and judge pipelines are supported by the paper's descriptions rather than a complete verified implementation.

## Decoupling KL and Trajectories

[Paper](https://arxiv.org/abs/2605.16826v1) · [PDF](https://arxiv.org/pdf/2605.16826v1)

The author-listed EIT-NLP/Decoupled-Distill implementation is not available as a verified archive. Prefix provenance and the four local objectives are established from the paper, but cached distributions, fused kernels and complete curriculum training/evaluation are not implementation-verified.

## MixSD (mixed-reference control)

[Paper](https://arxiv.org/abs/2605.16865v3) · [PDF](https://arxiv.org/pdf/2605.16865v3) · [Code](https://github.com/jiarui-liu/MixSD) · [Data](https://huggingface.co/datasets/Jerry999/MixSD)

Archived code verifies dual prompts to one base model, a shared generation prefix, token-wise random branch selection and rule-based rejection. Its max_retries default 100, total attempts=retry+1, differs from the paper's10 and requires an explicit override; complete training/evaluation remains unverified.

- jiarui-liu/MixSD · commit 37eb349e658db0d75c3e689d4d198aa68e7f97d7

mixsd/train/knowledge_opsd/run_sft.py; mixsd/mix_distribution_sampling.py

## SSOPD

[Paper](https://arxiv.org/abs/2605.17497v1) · [PDF](https://arxiv.org/pdf/2605.17497v1)

The paper identifies tzq1999/SSOPD, but a fixed-commit source archive is not verified. No additional rollout requirement does not mean no teacher computation; the available evidence establishes the algorithm and hyperparameters rather than a complete implementation.

## f-OPD

[Paper](https://arxiv.org/abs/2605.17862v2) · [PDF](https://arxiv.org/pdf/2605.17862v2) · [Formal](https://neurips.cc/virtual/2026/poster/150017)

NeMo-RL and slime are frameworks rather than a verified dedicated f-OPD implementation. Freshness, replay and refresh are supported by the algorithm/PDF evidence; the reported 1.46x throughput is not independently reproduced.

## HINT-SD

[Paper](https://aclanthology.org/2026.findings-emnlp.153/) · [PDF](https://arxiv.org/pdf/2605.17873v3) · [Formal](https://aclanthology.org/2026.findings-emnlp.153/) · [Code](https://github.com/wgcyeo/HINT-SD)

Archived trainer, feedback parser and launch scripts verify reuse of selected failed-turn student tokens, student-top-K reverse KL with an optional tail, completion-mask reduction and successful-trajectory skipping. Full AppWorld services/evaluation are not verified; Findings EMNLP 2026 identity comes from ACL Anthology rather than a README claim.

- wgcyeo/HINT-SD · commit bc95b44192b06328a88773dbf3b345fa1c499093

src/train/self_distillation.py; scripts/train.sh; src/train/bfcl_feedback.py; src/train/trainer.py

## SD-Search

[Paper](https://arxiv.org/abs/2605.18299v1) · [PDF](https://arxiv.org/pdf/2605.18299v1) · [Formal](https://neurips.cc/virtual/2026/poster/155518)

A dedicated SD-Search author implementation is not verified. Group/self inclusion, top-K union normalization, query masking and hyperparameters are established by the paper; Search-R1 and verl are dependencies rather than this method's verified code.

## Vision-OPD

[Paper](https://arxiv.org/abs/2605.18740v5) · [PDF](https://arxiv.org/pdf/2605.18740v5) · [Formal](https://neurips.cc/virtual/2026/poster/151295) · [Code](https://github.com/VisionOPD/Vision-OPD) · [Data](https://huggingface.co/datasets/yuanqianhao/Vision-OPD-6K) · [Model](https://huggingface.co/collections/yuanqianhao/vision-opd)

Archived code covers crop-teacher inputs, EMA, student-top-K/tail distillation and launch/evaluation paths; batch and learning rate come from the launcher. A README discloses a choice-parsing fix and recommends gpt-oss 120B judging; earlier tables cannot automatically be attributed to the current parser, and a README NeurIPS 2026 claim alone is not official acceptance evidence.

- VisionOPD/Vision-OPD · commit 3621e006e0c413643c3a1e1abe7ec406d1602c2c

verl/trainer/ppo/core_algos.py; eval/run_eval.sh; verl/trainer/ppo/ray_trainer.py; verl/workers/actor/dp_actor.py

## SERL

[Paper](https://arxiv.org/abs/2605.19447v1) · [PDF](https://arxiv.org/pdf/2605.19447v1) · [Code](https://github.com/OliverLeeXZ/SERL)

Archived code verifies detached signed gaps, exponential clipping, action masking, decay and teacher synchronization. The reviewed actor uses reweighted policy gradient plus ordinary reference KL without a separate Equation14 hindsight action-FKL term, so the release is not established as a complete implementation of Equation15.

- OliverLeeXZ/SERL · commit b33817457225ef92d7ee5e2868930fa4485a5fb7

verl/trainer/ppo/core_algos.py; recipe/serl/serl_ray_trainer.py; recipe/serl/config/serl_trainer.yaml; verl/workers/actor/dp_actor.py

## SelfCI

[Paper](https://arxiv.org/abs/2605.20258v2) · [PDF](https://arxiv.org/pdf/2605.20258v2) · [Formal](https://neurips.cc/virtual/2026/poster/149725) · [Code](https://github.com/sw-programmer/SelfCI)

Forward/backward name feedback branches rather than opposite KL directions; archived full-support paths both compute KL(student||teacher), with optional student-top-K or sampled approximations. Per-response reduction and fixed/adaptive branch weights exist, but the main comparison uses equal weighting; complete preprocessing and PrivacyLens judging remain unverified.

- sw-programmer/SelfCI · commit 9cf9b2a53242c69e5f46150bbc34aea0859b98e4

src/utils/selfci_trainer.py; run_selfci.sh; src/run_selfci.py

## AVSD

[Paper](https://arxiv.org/abs/2605.20643v2) · [PDF](https://arxiv.org/pdf/2605.20643v2) · [Formal](https://neurips.cc/virtual/2026/poster/150780) · [Code](https://github.com/duykhuongnguyen/AVSD)

Archived code includes uniform-view gating and a sampled Tinker detached-advantage path. The default fixed_teacher/use_tinker_loss launcher runs 500 steps and per-GPU4×4 GPUs×accumulation 2=batch 32, versus paper 200 steps/batch 16; another candidate-normalized branch clamps the Jensen residual, and these are distinct objective approximations.

- duykhuongnguyen/AVSD · commit 3233099cb0b9992a89e6565d96d523685023a60d

scripts/math/train_avsd_qwen3_8b.sh; src/avsd/common/multiview_distill.py; src/avsd/math/trainer.py

## PW-OPSD

[Paper](https://arxiv.org/abs/2605.21606v1) · [PDF](https://arxiv.org/pdf/2605.21606v1) · [Formal](https://neurips.cc/virtual/2026/poster/148618) · [Code](https://github.com/SaFo-Lab/PW-OPSD)

Archived code verifies cumulative valid-token positions, row-specific length, sigmoid floor, upper clipping and per-sequence/global reduction switches, matching the two-axis ablation. Training seed 42 and three evaluation seeds must not be described as three independent training replications.

- SaFo-Lab/PW-OPSD · commit ae9573aed6648cef761d041f441bd3569d3457da

code/ea_opsd_train.py; code/ea_opsd_trainer.py; launchers/run_qwen4b_base_pwopsd_train.sh

## OPCT

[Paper](https://arxiv.org/abs/2605.21834v1) · [PDF](https://arxiv.org/pdf/2605.21834v1) · [Formal](https://neurips.cc/virtual/2026/poster/148938)

A dedicated verified OPCT training/evaluation implementation is not established. The sampled update, Tinker configuration, two-stage answer extraction and attacker are paper-supported; learning-rate and test-pool conflicts remain unresolved rather than filled from a generic framework.

## VA-OPD

[Paper](https://arxiv.org/abs/2605.21924v1) · [PDF](https://arxiv.org/pdf/2605.21924v1) · [Formal](https://neurips.cc/virtual/2026/poster/149701)

A dedicated verified VA-OPD author release is not established. Original/pixelated teacher scoring, rollout weighting and group KL are paper-supported; third-party visual-OPD reproductions and later models are separate, and complete checkpoint/judge scripts remain unverified.

## DASD (direction-adaptive)

[Paper](https://arxiv.org/abs/2605.22263v1) · [PDF](https://arxiv.org/pdf/2605.22263v1)

The paper establishes the local-gradient derivation, but a dedicated author DASD implementation is not verified. The verl dependency or an older paper with the same acronym cannot substitute for entropy-quantile, gap-gate and sampled-PPO implementation evidence.

## TA-OPD

[Paper](https://arxiv.org/abs/2605.26844v1) · [PDF](https://arxiv.org/pdf/2605.26844v1) · [Code](https://github.com/wyy-code/TA-OPD)

Archived selectors verify D_learn=Norm(D)*Norm(C), the intersection-based coverage lower bound and token masks. Released TA+Entropy ca_softor uses Norm(D*C), unlike the paper's separately normalized product before soft-OR; epsilon-filled missing probabilities also do not yield exact full-vocabulary disagreement.

- wyy-code/TA-OPD · commit ccdf21d2066466f3d616f63cd867cc49119c45e6

ta_opd/slime_patch/slime/rollout/on_policy_distillation.py; scripts/train/run_teachability_opd_method_suite.sh; ta_opd/slime_patch/slime/rollout/tip_compat.py; slime_ta_opd/run_teachability_opd_method_suite_20260515.sh

## ESR

[Paper](https://arxiv.org/abs/2605.27028v1) · [PDF](https://arxiv.org/pdf/2605.27028v1)

The paper links datasets rather than a verified dedicated ESR author repository. The truncated loop, text-span matching coverage and memory accounting remain paper-supported; later third-party truncation code does not establish the author's release.

## CaMOPD

[Paper](https://arxiv.org/abs/2605.27115v2) · [PDF](https://arxiv.org/pdf/2605.27115v2) · [Formal](https://aclanthology.org/2026.emnlp-main.2044/)

A dedicated CaMOPD author training implementation is not verified. The 3:1 schedule, gap-mass selection, out-of-interval zeroing and gradient-coherence analysis are paper-supported; ms-swift and verl are dependencies rather than this method's verified code.

## MAIGO

[Paper](https://aclanthology.org/2026.emnlp-main.962/) · [PDF](https://arxiv.org/pdf/2605.27186v2) · [Formal](https://aclanthology.org/2026.emnlp-main.962/) · [Code](https://github.com/Chihaya-Anon-chan/MAIGO)

Archived code verifies clean histories, sharded_plus_full final prompts, EMA, FULL 0.2 probability and median-gap weights. Main launchers disable hints; fixed-order configuration and simulated-user launcher defaults are separate entry-point choices, and global batch 64 depends on process count; full SQL/Python evaluation harnesses are not verified.

- Chihaya-Anon-chan/MAIGO · commit de024f0ed5c7ba07ee3b2b53feb30848627cc5a6

self_distillation/trainer.py; maigo/train.py; maigo/trainer.py; scripts/train_task.sh

## ROSD

[Paper](https://arxiv.org/abs/2605.28014v2) · [PDF](https://arxiv.org/pdf/2605.28014v2) · [Code](https://github.com/ZiqiZhao1/ROSD)

Archived quote localization/fallback, JSD-top 100 and teacher_update_rate 0 match key components, and the launcher supplies learning rate 1e-5. The paper restricts the method to mixed-success groups, but skip_no_success=true with skip_all_success=false retains all-success groups in the released launcher, a substantive recipe difference.

- ZiqiZhao1/ROSD · commit 0bb030b1d9f7a3b4189e0a7eea8345da3283b5e8

verl/trainer/ppo/core_algos.py; verl/trainer/config/sdpo.yaml; verl/trainer/ppo/ray_trainer.py; verl/workers/actor/dp_actor.py

## SGSD

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Formal](https://aclanthology.org/2026.findings-emnlp.1268/) · [Code](https://github.com/walawalagoose/SGSD)

Archived code verifies sampled log gaps, masks, ±3 clipping, 0.05 polarity, the log 2−softplus gate and per-example aggregation. local_support_top_k>0 activates a different local teacher-support branch, not the paper's default full-vocabulary normalization; complete skill-bank construction/evaluation is not verified.

- walawalagoose/SGSD · commit 61298ff1afd5a7773e92229b895ea6a4c100f700

opsd_trainer.py; sgsd_train.py; skill/sgsd_trainer.py; scripts/run_sgsd.sh

## GAPD

[Paper](https://arxiv.org/abs/2605.29584v2) · [PDF](https://arxiv.org/pdf/2605.29584v2)

A dedicated verified GAPD author implementation is not established. Gold execution, Entity-Anchor matching, equal-state skipping and token-advantage fusion are paper-supported; the KBQA-R1 baseline cannot substitute for verification of these new modules and full-data evaluation.

## CCOPD

[Paper](https://arxiv.org/abs/2605.30251v2) · [PDF](https://arxiv.org/pdf/2605.30251v2)

A dedicated maintained CCOPD author repository is not verified. Adapter-disabled FULL teachers, final-answer masks, length reduction and leakage-structure checks are paper/artifact descriptions rather than source-verified implementations; third-party summaries are not author code.

## TRB

[Paper](https://arxiv.org/abs/2605.31159v1) · [PDF](https://arxiv.org/pdf/2605.31159v1)

Math-Verify is a dependency, not a verified TRB implementation. Feasible-beta search, EOS remapping, top 16 KL and warm-up switching are appendix-supported; generic trust-region libraries or similarly named OPD methods are not substitutes for author source.

## POPD / TOPD

[Paper](https://arxiv.org/abs/2605.31490v2) · [PDF](https://arxiv.org/pdf/2605.31490v2)

A dedicated verified author repository is not established. Fixed/progressive horizon limits, last-ten-evaluation means and navigation are paper-supported; H0, actual memory accounting and complete train/evaluation entry points remain implementation-unverified, and unrelated TOPD acronyms are separate.

## RAFT

[Paper](https://arxiv.org/abs/2606.00147v1) · [PDF](https://arxiv.org/pdf/2606.00147v1)

A dedicated author implementation is not verified. Generic dependencies are not this method's Code, and full training/evaluation entry points remain unsupported by source-code cross-checks.

## CAST

[Paper](https://arxiv.org/abs/2606.00172v1) · [PDF](https://arxiv.org/pdf/2606.00172v1)

A dedicated verified author implementation is not established. Training/evaluation entry points are paper-supported rather than source-cross-checked, and generic dependencies are not method code.

## OPCD (critique)

[Paper](https://arxiv.org/abs/2606.00424v2) · [PDF](https://arxiv.org/pdf/2606.00424v2) · [Code](https://github.com/jiakanglee/OPCD-Weak_critiques_strong)

Both training settings use eight rollouts, batch size 128, PPO minibatch 32 and a 4,096-token prompt limit. Response limits are 8,192 for alignment and 6,000 for reasoning; learning rates are 1e-6 and 5e-7 respectively, while hardware and end-to-end filtering compute are not established in the read protocol. The author revision b2a7da5b991aa3d4716fcd8de53dbe07bbe66a30 has a 3-file selection covering Python/shell interfaces from verified immutable directory items: OPCD/filter_train_by_rollout.py, OPCD/run_local_opcd.sh; 2 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## VGS / Decomposed OPD

[Paper](https://proceedings.mlr.press/v306/yoon26f.html) · [PDF](https://arxiv.org/pdf/2606.00564v1) · [Formal](https://proceedings.mlr.press/v306/yoon26f.html) · [Project](https://github.com/hee-suk-yoon/Decomposed_OPD)

The archived author Decomposed_OPD repository at its verified commit contains only a project-title README. This establishes project documentation rather than source code, and target detachment or full training/evaluation is not implementation-verified.

## TS-OPSD / Policy Reheater

[Paper](https://aclanthology.org/2026.findings-emnlp.1727/) · [PDF](https://arxiv.org/pdf/2606.00755v2) · [Formal](https://aclanthology.org/2026.findings-emnlp.1727/)

A dedicated verified author implementation is not established. The described swift-GKD/verl dependencies do not establish a complete method-specific training/evaluation release.

## OPD+

[Paper](https://arxiv.org/abs/2606.01039v1) · [PDF](https://arxiv.org/pdf/2606.01039v1)

A dedicated verified author implementation is not established. The mathematical coefficient table and explicitly conflicting paragraph should remain separate rather than silently repairing the author's formula.

## SafeSteer (localized OPD)

[Paper](https://aclanthology.org/2026.emnlp-main.555/) · [PDF](https://arxiv.org/pdf/2606.02530v2) · [Formal](https://aclanthology.org/2026.emnlp-main.555/) · [Code](https://github.com/Anjingkun/SafeSteer)

Archived mode 2 fixes safe 50, H7, frozen teacher and renormalize=false; full log-softmax precedes gathering, so this does not avoid the complete output head or modify only 50 logits. The same-commit selector uses steered generation, base scoring of identical continuations, float32 log ratios, top 200 voting and special/low-probability filtering; fewer than 50 valid tokens are possible, and default batch 32 differs from paper 4.

- Anjingkun/SafeSteer · commit d9f7822d2adeddc042a8607817bacd81f877a806

distil_trainer.py; distil_config.py; main.py; scripts/run_qwen3_4b.sh; utils/select_safe_tokens_via_activation.py

## FiRe-OPD

[Paper](https://arxiv.org/abs/2606.02684v2) · [PDF](https://arxiv.org/pdf/2606.02684v2) · [Code](https://github.com/YuYingLi0/FiRe-OPD)

Archived teacher-likelihood quantiles, detached entropy weights, opd_teacher routing and PPO 1±epsilon are verified. Reduction uses current-microbatch valid tokens rather than necessarily each trajectory; microbatch 1 in a main launcher can align units without proving equivalence for the general branch, and full teacher-entropy/evaluation chains remain unverified.

- YuYingLi0/FiRe-OPD · commit 2e23cd6d67575978cec5fa697b852838ef6ab2ee

verl/verl/trainer/ppo/core_algos.py; verl/verl/workers/actor/dp_actor.py; verl/examples/fire_opd/run_fire_opd_single_teacher.sh

## COPSD (constitutional)

[Paper](https://arxiv.org/abs/2606.03089v3) · [PDF](https://arxiv.org/pdf/2606.03089v3) · [Code](https://github.com/SII-FLEEECERmw/SafeC-OPSD)

Archived grpo_index handles outcome credit; other branches normalize flattened group-token rewards rather than the paper's accumulated return, with gap clipping[−3, 5]+0.02 and reference KL 0.005. The generic PPO actor does not resolve this difference, and GPU keepalive while waiting for teachers is not productive throughput; README Guoyu Wang differs from arXiv Yi Liu, while the read body says Safety and curated metadata Safe, so sources remain distinct.

- SII-FLEEECERmw/SafeC-OPSD · commit c98564b9120f1bdaea9c9793b241df0d3e47b07a

verl/trainer/ppo/core_algos.py; examples/run_grpo_opsdgate.sh; reward_service/rewardfn_onpolicy_reward.py; verl/workers/actor/dp_actor.py

## SDPG

[Paper](https://arxiv.org/abs/2606.04036v1) · [PDF](https://arxiv.org/pdf/2606.04036v1) · [Code](https://github.com/lauyikfung/SDPG)

Archived actor code performs a same-model no-grad teacher forward, checkpointed full-vocabulary student||teacher KL, and core positive-advantage gates, URKL/UFKL and beta scheduling. Its policy gradient explicitly uses dual clipping rather than the paper's unclipped update; the README's forward terminology does not override the mathematical KL direction.

- lauyikfung/SDPG · commit b34e7b78c748a18b58a4b73c4d2743db0c397c78

verl/trainer/ppo/core_algos.py; examples/rpg2_trainer/run_qwen3_4b_sdpg_boxed.sh; verl/workers/actor/dp_actor.py

## Continual Experience Internalization

[Paper](https://arxiv.org/abs/2606.04703v1) · [PDF](https://arxiv.org/pdf/2606.04703v1) · [Code](https://github.com/RUCBM/ExpInternalization)

Archived training-free entry points verify mixed-outcome filtering, summary→critique→experience-pool updates and three inference modes. The README states internalization training is pending release, so final FKL/OPD training is not implementation-verified; DeepResearch and external judges remain evaluation dependencies.

- RUCBM/ExpInternalization · commit 61a3b4c952ee70204c8c389a605012db4f82954f

evaluation/run_react_infer.sh; experience_extraction/training_free_grpo/train_experience.py; experience_extraction/training_free_grpo/web/experience.py; experience_extraction/scripts/run_experience_summarize.sh

## MGSD

[Paper](https://arxiv.org/abs/2606.06076v3) · [PDF](https://arxiv.org/pdf/2606.06076v3) · [Code](https://github.com/Oranger-l/MGSD)

Archived README, SFT/OPCD launchers, actor/trainer/core/reference-input and evaluation notes verify image-free text_context teacher inputs, reference-plan switches and a frozen reference. With group 1, sampled reverse-KL advantages are not group-normalized, and the actor uses PPO rather than direct full-vocabulary KL; data and full state-parser/evaluation release remain incomplete.

- Oranger-l/MGSD · commit 53b731ae228ece9107c43858c389f01205fe8179

EasyR1/verl/trainer/core_algos.py; LlamaFactory/examples/train_lora/qwen3vl_4b_vsp_tasks_perception_sft.sh; EasyR1/verl/trainer/ray_trainer.py; EasyR1/verl/trainer/ref_input_utils.py

## OPDLM

[Paper](https://arxiv.org/abs/2606.06712v1) · [PDF](https://arxiv.org/pdf/2606.06712v1) · [Code](https://github.com/divelab/OPDLM)

Six selected README/training/configuration/4B launch/evaluation files describe clean_fill from rollout x0,teacher causal masking/shift, student block masking, state selection and unnormalized top16 forward KL. Launch settings specify100ramp updates, batch8 and8H200s.

- divelab/OPDLM · commit 3bb8bf60a882131aedccf43575f896be95eda0f0

pure_inference/eval.py; pure_inference/run_eval_greedy_4B_base.sh; train/rl_sdar.py; scripts/general_pre_train/BD3LM_4B.sh

## Geometry of OPD

[Paper](https://arxiv.org/abs/2606.07082v3) · [PDF](https://arxiv.org/pdf/2606.07082v3)



## TRD (trajectory-refined)

[Paper](https://arxiv.org/abs/2606.08432v2) · [PDF](https://arxiv.org/pdf/2606.08432v2) · [Code](https://github.com/louieworth/trd)

Eight selected README/entry/wrapper/preparation/revision/launch/KL trainer/utility files establish generation→static parquet→create_kl_dataloader→1epoch training. The trainer contains no training-time rollout generator. Forward-KL/topK and math/code templates are selected-source checks; the loss uses token means and logs per-trajectory diagnostics.

- louieworth/trd · commit 5f3894d776cb2b762a44e09f8ce8293a762e21af

recipe/opd/kl_trainer.py; recipe/opd/run/launch_training.py; recipe/opd/run/prepare_training_data.py; recipe/opd/run/run_kl_training.sh

## Imagine-OPD

[Paper](https://arxiv.org/abs/2606.08719v1) · [PDF](https://arxiv.org/pdf/2606.08719v1) · [Code](https://github.com/walkeralan123/Imagine-OPD)

Seven selected README/launch/actor/reference-input/core/trainer/evaluation files show teacher_images plus ground truth, frozen reference, G1 and sampled token-gap advantages. Original-image student versus extra-image teacher and4GPU/batch32/output256 settings are explicit.

- walkeralan123/Imagine-OPD · commit d073ad030610f7c953f7488158990d3a06d574f4

EasyR1/verl/trainer/core_algos.py; eval/run_vlmevalkit_local.py; EasyR1/verl/trainer/ray_trainer.py; EasyR1/verl/trainer/ref_input_utils.py

## Cross-Tokenizer OPD (DPCA)

[Paper](https://arxiv.org/abs/2606.09456v1) · [PDF](https://arxiv.org/pdf/2606.09456v1) · [Code](https://github.com/ivanniu/On-Policy-Distill)

Four selected README/launch/reward-manager/core files distinguish intermediate uniform teacher block-logp allocation with chunk IDs from the final LT/LS redistribution. NFC, blocks>6 with infinity sentinels, near-zero-LS uniform fallback and optional clamping are explicit. Launch defaults separately specify500steps/10epochs/2×8GPUs.

- ivanniu/On-Policy-Distill · commit 927a8264f2e303b7f82c2d331a58fd4240c8805a

verl/trainer/ppo/core_algos.py; cross_distill.sh; verl/workers/reward_manager/opd.py

## KAT

[Paper](https://arxiv.org/abs/2606.09471v1) · [PDF](https://arxiv.org/pdf/2606.09471v1) · [Formal](https://aclanthology.org/2026.emnlp-main.1817/)



## AR-OPD

[Paper](https://arxiv.org/abs/2606.10385v1) · [PDF](https://arxiv.org/pdf/2606.10385v1) · [Code](https://github.com/vanhowe/AR-OPD) · [Project](https://vanhowe.github.io/AR-OPD/)

Eight selected README/code-README/release-note/trainer/launch/base-environment/math-evaluation files establish partial+lambda×clipped(full−partial), then log-softmax. The legacy gdsdft label denotes this same implementation.

- vanhowe/AR-OPD · commit 9038dd5650ba87f8665f89d284a67857af7b0f01

code/distil_trainer.py; code/eval_math.py; code/scripts/launch_full_suite.sh; code/scripts/launch_main_experiments.sh

## HINT (compressed hindsight)

[Paper](https://arxiv.org/abs/2606.11559v2) · [PDF](https://arxiv.org/pdf/2606.11559v2)



## NCA / When Context Returns

[Paper](https://arxiv.org/abs/2606.11627v2) · [PDF](https://arxiv.org/pdf/2606.11627v2)



## RLCSD

[Paper](https://arxiv.org/abs/2606.11709v2) · [PDF](https://arxiv.org/pdf/2606.11709v2) · [Code](https://github.com/THU-BPM/RLCSD)

K is sampled without replacement up to4. _sd_token_mean averages all microbatch tokens, unlike per-rollout Equation15. Configuration records30epochs/max60K and a fixed teacher.

- THU-BPM/RLCSD · commit a6f8afa7aa7fad82eca12984a3071840a6af4d50

src/self_distill_main.py; scripts/math_deepmath/run_qwen3_4b_rlcsd.sh

## RGSD

[Paper](https://arxiv.org/abs/2606.12507v1) · [PDF](https://arxiv.org/pdf/2606.12507v1)



## Dense Supervision, Sparse Updates

[Paper](https://arxiv.org/abs/2606.13657v4) · [PDF](https://arxiv.org/pdf/2606.13657v4)



## OPCoD / Be My Tutor

[Paper](https://arxiv.org/abs/2606.14368v1) · [PDF](https://arxiv.org/pdf/2606.14368v1)



## PowerOPD

[Paper](https://arxiv.org/abs/2606.17199v1) · [PDF](https://arxiv.org/pdf/2606.17199v1) · [Formal](https://aclanthology.org/2026.emnlp-main.2129/) · [Code](https://github.com/EIT-NLP/PowerOPD)

Eight selected README/trainer/config/common/launch/evaluation/callback files show float32 log-softmax→gather→exp(alpha logp)difference→detached reward×logp and accumulation-window token means. Full-vocabulary logits remain; no claimed selective LM head is present. Wrapper alpha5 overrides common0.1 and preserves terminal-token masking.

- EIT-NLP/PowerOPD · commit 65819e14a49c940fa7b2977f07872cabd6229129

factorized_gold/eval_callback.py; factorized_gold/eval_math.py; opd_dynamics/train.py; opd_dynamics/trainer.py

## ZPPO

[Paper](https://arxiv.org/abs/2606.18216v6) · [PDF](https://arxiv.org/pdf/2606.18216v6) · [Project](https://byungkwanlee.github.io/ZPPO-page/)



## DeepSeek-V4 (OPD merging)

[Paper](https://arxiv.org/abs/2606.19348v1) · [PDF](https://arxiv.org/pdf/2606.19348v1) · [Project](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) · [Model](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)



## Guided-OPD

[Paper](https://aclanthology.org/2026.emnlp-main.1424/) · [PDF](https://aclanthology.org/2026.emnlp-main.1424.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1424/) · [Code](https://github.com/Zzzz-166/Guided-OPD)

Eight H20 96GB GPUs: four actor, two teacher, two learner; 250 updates, learning rate1e-6, train temperature1/eval0.4. Train responses512 and eval4096 tokens have distinct scopes. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

## OSPD

[Paper](https://aclanthology.org/2026.emnlp-main.2105/) · [PDF](https://aclanthology.org/2026.emnlp-main.2105.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2105/) · [Code](https://github.com/airaer1998/OSPD)

LoRA64/alpha16, three epochs, eight H100 80GB GPUs, 18.6h wall time; 500-token stage one epoch, 100-token stage two epochs. The author revision f128cf5e05fad58abb9dc0841e5c6c7fd16b4e8f has a 6-file selection covering Python/shell interfaces from verified immutable directory items: src/ospd/train/batching.py, src/ospd/train/curriculum.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## FA-OPD

[Paper](https://arxiv.org/abs/2605.27095v2) · [PDF](https://arxiv.org/pdf/2605.27095v2) · [Formal](https://proceedings.mlr.press/v306/wan26n.html) · [Code](https://github.com/vanzll/FA-OPD)

Server inventory is four A40 48GB GPUs and an AMD7543P32-core CPU, not a confirmed per-run allocation. FM100 steps, distance MC100, temperature0.1, student/discriminator learning rates1e-4. The author revision de758e963b280da2b4dfd6211d42b7e99e7a8122 has a 4-file selection covering Python/shell interfaces from verified immutable directory items: faopd/main.py, faopd/drail.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## OISD

[Paper](https://aclanthology.org/2026.findings-emnlp.1323/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1323.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1323/)

No author code, dataset or model release URL is identified in the inspected paper and official article record. The article is available under the ACL Anthology post-2016 CC BY 4.0 policy; that paper licence does not establish licences for training data, models or software.

## OPD-GRPO Reranker

[Paper](https://aclanthology.org/2026.findings-emnlp.477/) · [PDF](https://aclanthology.org/2026.findings-emnlp.477.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.477/) · [Code](https://github.com/vigneshprabhakar1998/emnlp-2026-artifact-release) · [Data](https://huggingface.co/datasets/anonymousauthor01/emnlp-2026-ifr-train-val-set) · [Model](https://huggingface.co/anonymousauthor01/instruction_following_reranker)

Both stages use batch size 64 and ranking groups of 8; the teacher uses 10 epochs at 5e-6 and the student 3 epochs at 2e-6, sampling temperature 1.0, each with 3% warmup. Appendix A reports approximately 195 H200 GPU-hours for the core pipeline: about 95 hours on two GPUs for the teacher, 4 hours 50 minutes on one GPU for the student and 20 minutes for evaluation, excluding unreported debugging/exploration and the total cost of all ablations. The author revision cd489f0a03d106d25f4e7f230db3c47ea587654f has a 2-file selection covering Python/shell interfaces from verified immutable directory items: scripts/training/launch.sh, scripts/evaluation/evaluate.py; 3 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## COPSD-Diffusion

[Paper](https://aclanthology.org/2026.findings-acl.1344/) · [PDF](https://aclanthology.org/2026.findings-acl.1344.pdf) · [Formal](https://aclanthology.org/2026.findings-acl.1344/)

No author implementation entry is identified in the inspected article; the cited Sudoku repository is a data source, not COPSD training code. Optimizer settings, total updates, hardware, fixed source snapshot and model/data-specific permissions remain unestablished.

## AsyncOPD

[Paper](https://arxiv.org/abs/2606.24143v1) · [PDF](https://arxiv.org/pdf/2606.24143v1) · [Formal](https://neurips.cc/virtual/2026/poster/156136) · [Code](https://github.com/furiosa-ai/async-opd)

Common experiments use batch 256, minibatch 64, learning rate 3e-6, prompt/response limits 2048/16384, temperature 1.0 and 200 iterations; scheduler comparisons use 100 iterations. Each run uses one eight-B200 node and takes roughly 1–12 h; concurrent schedules reserve one teacher GPU and split the remaining seven into four rollout and three learner GPUs. The author revision db19a56106a8902d15b16ccfb383bd222e3e36d0 has a 7-file selection covering KL/packing tests and integration-test runner; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## NAIL / Noisy Expert OPD

[Paper](https://arxiv.org/abs/2606.30923v1) · [PDF](https://arxiv.org/pdf/2606.30923v1) · [Formal](https://neurips.cc/virtual/2026/poster/150673) · [Code](https://github.com/plau666/NAIL)

Synthetic training uses batch64, Adam lr1e-5,2000 warmup iterations and one pass over3M prompts. GSM-8K uses one epoch, batch64, AdamW lr1e-4, bf16 and LoRA rank128/alpha256; RTX6000 Pro synthetic runs total50 GPUh, while A10040GB GSM-8K runs total about1300 GPUh (online about24h/run, offline3h/run). The author revision 998afd0e7530efffeb769fa0af9718de901a3c31 has a 2-file selection covering Python/shell interfaces from verified immutable directory items: gsm/gsm_utils.py, gsm/trainers/mixed_kl.py; 4 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## PRISM / Beyond SFT-to-RL

[Paper](https://arxiv.org/abs/2604.28123v3) · [PDF](https://arxiv.org/pdf/2604.28123v3) · [Formal](https://neurips.cc/virtual/2026/poster/153111) · [Code](https://github.com/XIAO4579/PRISM)

SFT is one epoch with lr1e-5 and maximum8192 tokens; alignment is500 steps with generator/discriminator lr1e-6, batch4,16 rollouts, response limit6144 and KL coefficient0. RLVR uses up to1500 steps, batch32,16 rollouts and response limit8192; all stages run on eight H100-SXM5-80GB GPUs, without a matched total GPU-hour comparison. The author revision 6079044b69b5d69f0ffada2997cfee8433b79471 has a 3-file selection covering Python/shell interfaces from verified immutable directory items: scripts/train/experiment/launch.sh, scripts/train/experiment/qwen3_vl_prism.sh; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## Rock Tokens

[Paper](https://arxiv.org/abs/2605.09253v1) · [PDF](https://arxiv.org/pdf/2605.09253v1) · [Formal](https://neurips.cc/virtual/2026/poster/152055) · [Code](https://github.com/YuxuanJiang1/Rock-Token)

Stage 1 uses a four-H100 80GB node, batch 128, one epoch, learning rate2e-5 and length 16384; Stage 2 uses the same node with batch 4, four responses, one epoch, learning rate2e-6 and generation cap 8000. Section 4.3/Section 7 conflict on 1.7×/1.4× wall-clock speedup, Figure 5's step/prompt counts remain unresolved, and full GPU-hours/control compute matching are unknown. The author revision ed88d18d68cdae78d4cf6c2cfafc3b481656f3cc has a 2-file selection covering Python/shell interfaces from verified immutable directory items: rock_detection/decode_rock_tokens.py, rock_detection/rock.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## D-OPSD (image diffusion)

[Paper](https://arxiv.org/abs/2605.05204v1) · [PDF](https://arxiv.org/pdf/2605.05204v1) · [Formal](https://neurips.cc/virtual/2026/poster/153949) · [Code](https://github.com/vvvvvjdy/D-OPSD) · [Project](https://vvvvvjdy.github.io/d-opsd/)

Each small-data run uses one H800 for 1K steps, batch 4 and rank 64/alpha 128 LoRA; larger-data runs use 32 H800 GPUs for 10K steps at batch 256. Larger-data Z-Image unfreezes the full diffusion backbone while FLUX remains LoRA; complete wall time, GPU-hours and baseline sweep costs are not reported. The author revision dd806d22b545dbcafdc549329ad7da22f080b1d0 has a 4-file selection covering Python/shell interfaces from verified immutable directory items: flux2-klein_self-distill-edit/train_dopsd.py, flux2-klein_self-distill-edit/utils.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## d-OPSD (Self-future dLLM)

[Paper](https://arxiv.org/abs/2606.18195v1) · [PDF](https://arxiv.org/pdf/2606.18195v1) · [Formal](https://neurips.cc/virtual/2026/poster/153722) · [Code](https://github.com/xingzhejun/d-opsd-code) · [Project](https://xingzhejun.github.io/publications)

Distillation uses four NVIDIA GPUs of unspecified type, TRL/AdamW, learning rate5e-6 and LoRA rank 128/alpha 64; the RLVR curve reproduction uses eight GPUs. Main-table training runs up to 500 steps, with up to 8 correctness-seeking samples and teacher passes across denoising steps contributing cost; no unified wall time/GPU-hours support converting update savings into equal-budget speedup. The author revision a3870ada165dc1677cd46264dd1a3a1075e68fc3 has a 3-file selection covering GRPO trainer and GSM launcher; 1 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are component-specific/unknown repository-wide terms, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## MPOPD

[Paper](https://arxiv.org/abs/2610.36477v2) · [PDF](https://arxiv.org/pdf/2610.36477v2) · [Formal](https://neurips.cc/virtual/2026/poster/155190) · [Code](https://github.com/csr16/MPOPD)

Two GH200 GPUs,one rollout per prompt,temperature0.8/top-p1,prompt2048/response4096,learning rate3e-6/weight decay0.1. AppendixTable5 batches are256 math/knowledge and128 medical,whereas the main text says128 for knowledge; total main steps/epochs and complete teacher-query cost are unreported. The author revision dd2fc38682a8e36f9e412b990d7f058f61e44705 has a 5-file selection covering PPO loss algorithms and Ray trainer; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## Rethinking OPSD

[Paper](https://arxiv.org/abs/2607.05184v2) · [PDF](https://arxiv.org/pdf/2607.05184v2) · [Formal](https://neurips.cc/virtual/2026/poster/152392) · [Code](https://github.com/princeton-pli/rethinking-opsd-for-thinking-models)

One epoch,batch64,one completion,temperature1/top-p1,seed42 default,FSDP,bf16; eight H10080GBs use5e-6 learning rate except Qwen3-8B2e-6. Prompt cap25000 and response cap4096 differ from evaluation38912; Qwen/OLMo thinking evaluation uses0.6/0.95 and instruction Qwen0.7/0.8. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

## GRGC

[Paper](https://arxiv.org/abs/2609.39757v1) · [PDF](https://arxiv.org/pdf/2609.39757v1) · [Formal](https://neurips.cc/virtual/2026/poster/155928) · [Code](https://github.com/2018cx/GRGC)

Main training uses one warmup plus one adversarial epoch,batch128,learning rate1e-6,group8,temperature0.8,KL weight0.001,OT weight0.01 and power1.5 on eight A100s. Prompt/response caps are2048/1536,with Doubao teacher responses2048; the0.06–0.11% module overhead excludes the absolute SeqKD and teacher-generation comparison. The author revision 43b6f772e70849316b6597e431c95ab3b2ccf418 has a 4-file selection covering model-service and container launchers; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## SEAD

[Paper](https://arxiv.org/abs/2606.28562v1) · [PDF](https://arxiv.org/pdf/2606.28562v1) · [Formal](https://neurips.cc/virtual/2026/poster/155569)

The inspected source promises asset references when code is released but provides no verified author code URL. The literal read byline begins Chia-Hsuan Lee, while the official-program byline begins Michael Lee; both ordered lists are retained without inferring a personal rename.

## VC-OPD

[Paper](https://arxiv.org/abs/2610.14939v1) · [PDF](https://arxiv.org/pdf/2610.14939v1) · [Formal](https://neurips.cc/virtual/2026/poster/152275)

No author code URL is identified in the inspected primary source; arXiv rendering-feedback GitHub links are not paper code. Dataset/model/software permissions are separate from the paper's CC BY4.0 licence.

## LGR / Supervision Fidelity Decay

[Paper](https://arxiv.org/abs/2605.30833v1) · [PDF](https://arxiv.org/pdf/2605.30833v1) · [Formal](https://neurips.cc/virtual/2026/poster/154216) · [Code](https://github.com/zui-jiang/LGR)

An existing6-file selection at author LGR commit6c75a64485b9cfc0b008de9fdc1e103550486ed4 has verified README identity,launchers,gateway,loss and member SHA/CRC. Full loss/gradient equivalence,dependencies and environment beyond this selection require separate review. README states root MIT and Slime/SGLang Apache-2.0;full LICENSE files and the submodule tree are outside the selection. Preserve read-author Xing Yu separately from programme-author XingYu Li.

## SSPO

[Paper](https://arxiv.org/abs/2608.12764v1) · [PDF](https://arxiv.org/pdf/2608.12764v1) · [Formal](https://neurips.cc/virtual/2026/poster/154780) · [Code](https://github.com/hkust-nlp/SSPO)

Cold-start uses1000 updates, batch32 and lr1e-5; on-policy uses batch64, eight rollouts and lr1e-6, teacher refresh50, cap1.2, max128K context and100 steps. Two eight-accelerator nodes are reported with140GB memory wording but unspecified device type; Table9 assigns6.5% of step time to teacher logP, whereas text says approximately5%, with data/API construction costs unquantified. The author revision 64b37a31976ac63341532cae4d7468e0d9f76b2b has a 5-file selection covering Python/shell interfaces from verified immutable directory items: rl/agent_trainer.py, rl/agent_zero_var_trainer.py; 0 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## RLRT

[Paper](https://arxiv.org/abs/2605.10781v1) · [PDF](https://arxiv.org/pdf/2605.10781v1) · [Formal](https://neurips.cc/virtual/2026/poster/150786) · [Code](https://github.com/beanie00/self-distillation-analysis)

An existing7-file selection at shared author-repository commitf067e2a80923c02f7385006c6020a5eef3eab9c5 is mapped to this work through the README RLRT2605.10781 link and core_algos.py reverse teacher-ratio/positive-advantage routing. It also includes earlier analysis tools and does not establish a complete RLRT environment. The core_algos.py header states Apache-2.0;full repository LICENSE,unselected configurations and submodule contents are unverified. No execution or reproduction.

## SaT

[Paper](https://arxiv.org/abs/2611.37497v1) · [PDF](https://arxiv.org/pdf/2611.37497v1) · [Formal](https://neurips.cc/virtual/2026/poster/151443) · [Code](https://github.com/tum-pbs/Solver-as-Teacher)

Standard single-A100 training uses AdamW at 1e-3, bf16, batch 12 in 2D or 6 in 3D with accumulation 1/2/4/8, 80/40 SFT warm-up epochs and 320/160 main epochs. Branch lookahead is 5 with gamma and lambda 0.9; KS3D SaT-0 takes approximately 3.1–5.9 hours, while neural OPD totals approximately 33–37 hours including about 14.5 hours of teacher preparation. The author revision 6aa6d73d35a66da74034839460e76b0acc80fa7a has a 4-file selection covering Kolmogorov evaluation entry; 0 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## CoPD

[Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1) · [Formal](https://neurips.cc/virtual/2026/poster/152206)

The paper names EasyVideoR1, verl and EasyR1 as its implementation foundation, but no CoPD-specific author Code URL was established. Equal training-step statements do not by themselves establish equal GPU-hours, teacher queries or total computation.

## GDMD

[Paper](https://arxiv.org/abs/2604.19009v2) · [PDF](https://arxiv.org/pdf/2604.19009v2) · [Formal](https://neurips.cc/virtual/2026/poster/152678) · [Project](https://gdmd-guide.github.io/)

The v2 HTML byline and official program list Quan Zheng fourth; an earlier arXiv search-metadata snapshot lists Zehuan Yuan fourth. These source lists are retained without inferring a personal rename or treating the earlier snippet as a newly read v1 byline; the abstract title omits the body/program GDMD prefix. The official program binds a project URL, but that page was inaccessible and no author Code URL was established.

## VPD

[Paper](https://arxiv.org/abs/2605.15113v1) · [PDF](https://arxiv.org/pdf/2605.15113v1) · [Formal](https://neurips.cc/virtual/2026/poster/152357)

LCB uses learning rate 1e-6, 30 epochs, rollout batch 32 and eight responses per prompt; science uses 500 updates at 1e-5 for Qwen or 5e-6 for OLMo, and math uses 200 updates at 5e-6. Prompt/response limits are 2048/8192; the selected paper gives no author-bound Code repository or certified fixed implementation, so code availability remains unknown.

## SSD

[Paper](https://arxiv.org/abs/2611.12016v1) · [PDF](https://arxiv.org/pdf/2611.12016v1) · [Formal](https://neurips.cc/virtual/2026/poster/155356) · [Code](https://github.com/ShayanTalaei/SpeculativeSelfDistillation) · [Project](https://ssd-distill.github.io/)

Figure 4 uses A100-SXM4 80GB: two GPUs for SSD versus one for on/off-policy baselines; other experiments use H100 80GB, including four for 14B. Main Science Q&A uses four SSD versus eight on-policy epochs, batch 8 and learning rate 5e-5; wall-clock 130 versus 414 minutes excludes evaluation/checkpoint time and is not equal-GPU compute. Full per-run GPU-hours and broad matched-hardware replication are not established. The author revision cccf657b6e67fb6f9a7f5353bf8062cc2bd16892 has a 4-file selection covering installation script; 1 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## TOP-D

[Paper](https://arxiv.org/abs/2607.04751v2) · [PDF](https://arxiv.org/pdf/2607.04751v2) · [Formal](https://neurips.cc/virtual/2026/poster/150346) · [Code](https://github.com/xie-lab-ml/TOP-D)

AdamW learning rate 1e-6; prompt limit 2,048 and response limit 16,384; rollout temperature/top-p 1.0/1.0 and evaluation 1.0/0.7. TOP-D uses alpha 0.1 or 0.2, clip 0.2, one off-policy epoch and 16 minibatches; actual hardware is 32 H200 GPUs and non-RLVR optimization approximately 200-400 updates, with no reported total GPU-hour closure. The author revision7ef05c0ab84730443b8372657c89ca626100fe19 has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another3 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## VISD

[Paper](https://arxiv.org/abs/2605.06094v5) · [PDF](https://arxiv.org/pdf/2605.06094v5) · [Formal](https://neurips.cc/virtual/2026/poster/154414) · [Code](https://github.com/Koreyoshi01/VISD) · [Project](https://lkyyy111.github.io/VISD)

16 A100 training GPUs, 8 A100 evaluation GPUs, ZeRO-3 and FlashAttention-2; SFT/RL each1 epoch, per-device batch1 and accumulation1, AdamW1e-6, weight decay0.01, norm clip5 and bfloat16. Prompt/completion limits16,384/768 tokens, pixel budget401,408, teacher top-K16 plus realized token, weight clip[0.8,1.2], EMA update rate0.01 and mixing0.5→0 in600 steps; total wall time, API cost and GPU hours are unreported in the selected protocol. The author revision326b195b0bdd16a935655944f30213bdb4bfefa3 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## Draft-OPD

[Paper](https://arxiv.org/abs/2605.29343) · [PDF](https://aclanthology.org/2026.emnlp-main.1139.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1139/) · [Code](https://github.com/Simplified-Reasoning/Draft-OPD) · [Project](https://www.haodilei.top/draft-opd/)

4B OPD uses8H200s for about15h/120GPUh,global batch24,eight epochs,approximately5.3K updates,lr3e-4,warmup.05;30B uses16H200s.Batch1 inference and concurrency1–32 are distinct. The author revisiond6f0ec859321959785c65b59eb311fd25f042158 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## LongBlocks / Teacher-Anchored RL

[Paper](https://arxiv.org/abs/2605.12227) · [PDF](https://aclanthology.org/2026.findings-emnlp.2097.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2097/)

The paper states that resources are on Hugging Face,but selected passages do not establish a specific release URL.No Code/data endpoint or blanket permission is guessed.Shared-vocabulary exact KL,lm-eval-harness and training settings are described;no fixed source or environment was acquired.

## Unified Gating

[Paper](https://aclanthology.org/2026.findings-emnlp.1082/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1082.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1082/)

Appendix A states that the verl/vLLM/Megatron/ZMQ stack is internal and not released; no author Code entry is provided. Test-set sampling standard-error bands are distinct from the paired retraining variation reported across three seeds.

## CC-OPD

[Paper](https://aclanthology.org/2026.emnlp-main.1037/) · [PDF](https://aclanthology.org/2026.emnlp-main.1037.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1037/)

The read source provides verl/PPO algorithms and recipes,but no author Code entry is established from inspected passages.CC-OPD uses1500verl steps;baselines train6000and report saturated3000-step checkpoints.Each verl step gives eight gradient updates on32GPUs of96GB each.No execution or complete environment is claimed.

## ADWIN

[Paper](https://aclanthology.org/2026.emnlp-main.451/) · [PDF](https://aclanthology.org/2026.emnlp-main.451.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.451/)

The source gives batch1024,one rollout,lr3e-6 and prompt2048/response8192 settings.OfflineKD learning rates/update counts differ,andP-Align uses an adapted teacher-prefix prefill.No author Code endpoint or fixed snapshot is established from inspected passages.No execution was performed.

## H-OPD

[Paper](https://aclanthology.org/2026.emnlp-main.208/) · [PDF](https://aclanthology.org/2026.emnlp-main.208.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.208/) · [Code](https://github.com/buptyqx/H-OPD)

Eight B200 180GB GPUs,batch128,Adam1e-6,and12384-token prompt/response caps. k=4/8/32 costs62/92/718 seconds per step. Offline preparation,total two-teacher work,total steps/GPUh are unestablished. The author revision dcff686b770fd24e58cabb94c58f051ab772ac83 has a 9-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are component-specific/unknown repository-wide terms, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

## SecOPD

[Paper](https://aclanthology.org/2026.emnlp-main.1102/) · [PDF](https://aclanthology.org/2026.emnlp-main.1102.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1102/) · [Code](https://github.com/pppyb/SecOPD)

LoRA128,lr1e-4,T1.0,16K training generation. Attack-target evaluation uses non-thinking/1024-output cap and10 candidates per example. Total updates,batch,GPUh and judge costs are unestablished. The author revision571502a2a315c4b8820dd878d4569e2a2222cb88 has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels arecomponent-specific/unknown repository-wide terms,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## ViCuR

[Paper](https://aclanthology.org/2026.emnlp-main.324/) · [PDF](https://aclanthology.org/2026.emnlp-main.324.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.324/) · [Code](https://github.com/tiankanghui/ViCuR)

One node/eight H200 GPUs;distillation4 student/4 teacher versus GRPO8 student,batch128/lr1e-6. Main prompt/response caps2048/4096,ablations1024/2048. Recovery adds100.7M/536.9M parameters;two large-teacher offline cue calls are separate. Total GPUh is unestablished. The author revision 6836aebe9a6a4d71c334fb81ccf9285b83a672b7 has a 12-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are Apache-2.0, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

## Video-OPD

[Paper](https://proceedings.mlr.press/v306/li26im.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26im/li26im.pdf) · [Formal](https://proceedings.mlr.press/v306/li26im.html)

Learning rate1e-6,batch32,1epoch per round;2FPS,8192video-token cap,at most768frames and768tokens per frame. The appendix defaults to Top-k difference sampling;the reliability threshold and teacher boundary top-k are unestablished. The body links the TimeLens dataset repository;method-author Code is unestablished. Dataset entries and method implementations remain separate.

## Beyond Top-k

[Paper](https://aclanthology.org/2026.emnlp-main.198/) · [PDF](https://aclanthology.org/2026.emnlp-main.198.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.198/)

verl,bfloat16,batch32,lr1e-6,500steps,train/evaluation output caps4096/8192,temperature1.0 and top-p1.0/0.8. 8 A800 80GB GPUs;efficiency averages exclude the first50steps. Algorithm1 replaces topk with no-replacement multinomial while retaining full-vocabulary logits. Author Code/licence are unestablished from the formal sections.

## MosaicAudio

[Paper](https://aclanthology.org/2026.emnlp-main.1013/) · [PDF](https://aclanthology.org/2026.emnlp-main.1013.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1013/) · [Project](https://MosaicAudio-project.github.io)

8A80080GB GPUs,AdamW lr1e-5,16prompts per step,12rollouts,a3-step random window in a25-step sampler,clip0.2 and anchor0.5. Four-teacher/student post-training takes about5days/960A800 GPUh. A9-second clip takes about0.6seconds for the generator on one A800,not the full planner pipeline. The formal first page supplies a demo-project entry;author Code/release licence are unestablished.

## OPD-Evolver

[Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.832/) · [Code](https://github.com/bingreeky/opd-evolver)

8A80080GB,prompt8192,usually40episode steps;retrieve50/keep20,min0.01,top30%writes,Q30. OPD optimizer/lr/steps/teacher refresh/GPUh are unestablished;GRPO settings are not substituted. The author revision8e563eda420581043132a69be50241bfe05e881a has a11-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another0 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## OPD-then-RL

[Paper](https://aclanthology.org/2026.findings-emnlp.631/) · [PDF](https://aclanthology.org/2026.findings-emnlp.631.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.631/) · [Code](https://github.com/StringNLPLAB/opd-rlvr)

150logic/120math steps,batch128/8rollouts per prompt,default60OPD steps before RL. Train output caps4096/8192;eval MATH500 uses8192and AMC/AIME16384. Hardware/GPUh and total teacher queries are unestablished. The author revision f5fd333736495608acd9415a60cd7568593aa1d4 has a 4-file selection covering logic-task training launcher; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## MoralSteer

[Paper](https://aclanthology.org/2026.emnlp-main.1554/) · [PDF](https://aclanthology.org/2026.emnlp-main.1554.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1554/) · [Code](https://github.com/Sii-yuning/MoralSteer)

Batch64/lr1e-5,listed500warmup/8000total steps,sequence2048,T0.7/0.3. Per-base8GPU/6–8hours,GPU type unknown. Chain pilot4291/11.98seconds each/about22parallel minutes is preprocessing;actual fallback proportions are unknown. The author revision 530e3b2bf600537b9f94e531cb860263dee33aeb has a 10-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. All files requested for this selection are available. Selected licence/notice labels are Apache-2.0, with component-specific scope; the inspected tree lists 0 gitlinks and submodule contents are unacquired. Full repository, paper/code version equivalence, environment and reproduction require separate verification.

## CNY

[Paper](https://aclanthology.org/2026.emnlp-main.1931/) · [PDF](https://aclanthology.org/2026.emnlp-main.1931.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1931/) · [Code](https://github.com/superallen13/CNY)

8rollouts/prompt,batch32/global256,1000-step limit,response2048/context32768,5hops,recap50;14B uses4H10080GB and about300median seconds/step. The author revision5475b2d87db0e65715b4c9d40ca7886c8cabb146 has a7-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another4 requested files are unacquired and listed separately. Selected licence/notice labels areApache-2.0,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## CE-GAD

[Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.843/)

verl/GRPO,8H200,vLLM TP2,2epochs,batch256/validation600/minibatch256,4rollouts/prompt,prompt2048/response1536/T.8;actor lr1e-6/initial KL.03,critic lr5e-6/warmup80,initial actor:critic update ratio3. Evaluate every50steps. Author source entry is unestablished.

## CPSD

[Paper](https://aclanthology.org/2026.findings-emnlp.2079/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2079.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.2079/)

verl/FlashAttention2/vLLM,4H200,lr3e-6,train batch32/minibatch8,8rollouts,response8192,distillation blend.5/topk100/is clip1.2.150steps take about3–6hours/task;an8-step warm timing average is distinct from full cost. Author source entry,thresholdϵand independent training seeds are unknown.

## RA-MOPD

[Paper](https://aclanthology.org/2026.emnlp-main.1115/) · [PDF](https://aclanthology.org/2026.emnlp-main.1115.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1115/) · [Code](https://github.com/TW-NLP/MOPD)

Stage4 uses4H800,11hBase/15hRA,rollout512/lr2e-6/batch2/device,RW-KL every5steps/10chunks. Full-pipeline SFT/RM/four-expert costs are separate. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

## pi-Flow

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.14974v3) · [Formal](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html) · [Code](https://github.com/Lakonik/piFlow)

DiT lr5e-5/batch4096/main140Kor24Ksteps;FLUX3K/Qwen9K,lr1e-4/batch256/rank256,and2or4intermediate states. Total GPUh is unknown. The author project entry is directly linked by the paper; no pinned source selection is displayed here. Code revision, licence and submodule scope follow the information available at that entry; scientific statements use the linked paper read version.

## StepOPSD

[Paper](https://aclanthology.org/2026.findings-emnlp.209/) · [PDF](https://aclanthology.org/2026.findings-emnlp.209.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.209/)

At most150steps/4A800. ALF uses batch16×8rollouts,prompt2048/response512;Search uses batch128/prompt4096and E5retrieval. Defaultα=.2/λ=.2,GRPO KL.01,invalid-action penalty.1. Label additionalα=.05variants by environment;no author Code or complete environment is established.

## X3-OPD

[Paper](https://aclanthology.org/2026.emnlp-main.1917/) · [PDF](https://aclanthology.org/2026.emnlp-main.1917.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1917/)

Warm-start1epoch/batch128/lr1e-5;OPD AdamW lr2e-6/batch256/micro4/GPU,4rollouts/prompt/T1;32H20,PP2/TP4/EP4/CP1,teacher offload/recomputation. Recompute both log probabilities at update time;do not set the importance ratio to1. Audio encoder/LLM are trainable,speech tokenizer frozen. Author Code is unestablished.

## FDSD

[Paper](https://aclanthology.org/2026.findings-emnlp.1972/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1972.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1972/)

VERL,8epochs,AdamW8bit lr1e-6/β.9/.99/weight decay.01,LoRA rank32/α64,gradient accumulation4. GSM uses4rollouts/batch256/output512;MATH uses8/batch512/output1024. Prompt512/T.6,warmup.1/cosine,no reference KL. Complete training hardware/budget and author Code are unknown.

## Pivot-SD

[Paper](https://aclanthology.org/2026.emnlp-main.2146/) · [PDF](https://aclanthology.org/2026.emnlp-main.2146.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2146/)

2L40,offline1000optimizer steps/batch8/generation256;RL has separate1000/5000-step budgets.λneg is1/5for math and.02for code,selected on about100held-out examples. Evaluate top1/T0at500/1000checkpoints;trajectory temperature.9. A future MIT-release statement is not a verified repository licence;author Code is unestablished.

## RoCo-ACE

[Paper](https://aclanthology.org/2026.emnlp-main.1840/) · [PDF](https://aclanthology.org/2026.emnlp-main.1840.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1840/)

5epochs/lr1e-5/warmup.05/bfloat16/ZeRO-3,batch1/device/accumulation8,text1536/generation1024;1rollout/prompt/T1/top-p1. EMA decay.999 each step;λRoCo1/w01/βΔ1/τ.2,λACE.2/u01/βmiss5. Freeze vision/aligner. EVOKE on16PPU takes about22h versus SDFT20h/SFT10h,representative wall time only. Author Code is unestablished.

## RSTG

[Paper](https://aclanthology.org/2026.emnlp-main.2089/) · [PDF](https://aclanthology.org/2026.emnlp-main.2089.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.2089/)

VeRL/8A100,batch256/8rollouts/lr1e-6/8192,thinking disabled;math550/code400steps.β anneals from.005 by.00005 to.001. Main-text SFT selects the shortest correct of8teacher samples/prompt;the appendix2A100/about2h estimate uses1rollout/prompt,so budgets differ.3B→14B math takes about2.5days with about12h extra. Code entry unknown.

## MENTOR

[Paper](https://aclanthology.org/2026.emnlp-main.1286/) · [PDF](https://aclanthology.org/2026.emnlp-main.1286.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.1286/) · [Code](https://github.com/choics2623/MENTOR-RL)

8H10080GB/2epochs/batch16/10rollouts;preprocessing1h+RL6h/about7h versus SFT1h+2h/about3h. The author revisiona15859124280e981259f544b6e526708b85c9cce has a8-file selection with SHA256 and exact commit-tree Git blob SHA1 matches. Another2 requested files are unacquired and listed separately. Selected licence/notice labels areMIT,with component-specific scope;the inspected tree lists0 gitlinks and submodule contents are unacquired. Python policy internals are outside this selection. Full repository,paper/code version equivalence,environment and reproduction require separate verification.

## RLAD

[Paper](https://proceedings.mlr.press/v306/zhang26bw.html) · [PDF](https://arxiv.org/pdf/2602.22495v3) · [Formal](https://proceedings.mlr.press/v306/zhang26bw.html)

α.5,with additional student/teacher log-ratio clamp[−1,1]. Logic:8H200/group8/lr1e-6/micro32/global256/lower-upper clip.20/.28. Math:64H200/up to5epochs/micro16/global256/prompt2048/response8K–30K. The32H200batch profile is567.4s versus491.2s,about15.5%arithmetic overhead;preserve the prose about12% separately. Full-training GPUh/author Code unknown.

## SCoRe

[Paper](https://proceedings.mlr.press/v306/lyu26j.html) · [PDF](https://arxiv.org/pdf/2509.14257v3) · [Formal](https://proceedings.mlr.press/v306/lyu26j.html) · [Code](https://github.com/haruhi-sudo/SCoRe)

8H20/3epochs/16rollouts/global128;correction/SFT costs separate.811/1260tokens per intervention are not full-pipeline cost;GPUh unknown. The author revision bdcedbe93db27e361215a17b80686fff2ce44b9c has a 3-file selection covering Python/shell interfaces from verified immutable directory items: RL/setup.py, RL/verl/base_config.py; 1 unacquired requested files retain explicit resource exceptions. Version identity links author repository/immutable-directory currentOid, literal directory items and fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob hashes are uninspected. Selected licence/notice/header labels are Apache-2.0, with component-specific scope. Submodule metadata and contents are uninspected. Training, detection and configuration interfaces follow the listed file scope; complete policy internals, repository, paper/code version equivalence, environment and reproduction require separate verification.

## PURL

[Paper](https://proceedings.mlr.press/v306/kou26a.html) · [PDF](https://arxiv.org/pdf/2601.20687v1) · [Formal](https://proceedings.mlr.press/v306/kou26a.html)

Record K,γ,τ,β,anchor-cache keys and teacher calls separately. Log candidate sampling,anchor-conditioned scores,D construction,qθ normalization and reference KL. Match candidate and anchor budgets against Anchor-GRPO,and inspect whether D is detached and the scorer updates with the student. No author source entry is verified. First submission is2026-01-28;the readv1 PDF displays January29 while the same-version HTML renders August24. Retain this date artifact;equivalence between the formal33-page PDF and read22-pagev1 is unknown.

## EDGE

[Paper](https://aclanthology.org/2026.emnlp-main.624/) · [PDF](https://aclanthology.org/2026.emnlp-main.624.pdf) · [Formal](https://aclanthology.org/2026.emnlp-main.624/) · [Code](https://github.com/xvolcano02/EDGE)

8 A10080GB,200 steps,G8;417.72 versus347.12 seconds per step profiles7B ALFWorld. Full GPUh is unknown. The author revision c91bfbfd5d5e0d843b875910bfac21f798506766 has a 3-file selection covering dependency installation configuration; 2 unacquired requested files are listed with resource exceptions. Version binding uses the author repository homepage currentOid and immutable fullcommit raw URLs. Per-file SHA256, computed Git blob SHA1 and ZIP CRC are recorded; independent tree-blob metadata was not acquired. Selected licence/notice labels are MIT, with component-specific scope. Submodule metadata and contents are uninspected. The selection covers the listed runtime roles; policy internals, full repository, paper/code version equivalence, environment and reproduction require separate verification.

## SGCD

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf) · [Formal](https://aclanthology.org/2026.findings-emnlp.1566/)

Training uses64 H100 on8 nodes,freezing ViT/aligner and updating only the language module with AdamW bf16. Qwen8B/30B use SWIFT/Megatron SFT:TP2/SP,micro2/global512,seq10240,lr1e-5/min1e-6,warm.05,2epochs,packing and last-turn masking. STEP10B uses STEPTRON:TP8/PP1/SP,seq131072,micro1/global32,3873iterations around2epochs,lr1e-4/min1e-5,warm200,wd0,β.9/.95,eps1e-8,clip1. No author source entry is verified;task-example repositories in the paper remain task resources.

## PMD

[Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1) · [Formal](https://neurips.cc/virtual/2026/poster/148323)

A single node uses8 H200143GB,FSDP and SGLang0.4,with a same-backbone memory extractor colocated on GPU7;the global behavior evolver is GPT-5.4. Both domains use20epochs/batch32/8rollouts/prompt2048/response8192/model18944 and validate every5steps. Science uses lr1e-5/warm10/mini32/α.5/top100;coding uses lr1e-6/warm0/mini1/α1/top20/EMA.01,with per-token IS. Keep full-vocabulary Eq7 separate from configured top-k approximations;tail and normalization conventions are unknown. Author Code is unverified;manage the readv1 separately from v2 dated2026-12-03 and any formal proceedings version.


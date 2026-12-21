# Awesome-Embodied&MM

> Auto-updated (daily) intelligence on **World Action Models** — world models, vision-language-action
> (VLA) models, action-conditioned video/world generation, robot foundation models, and
> embodied/physical AI. Auto-generated; do not edit by hand.

**Last updated:** 2026-12-21 · **Tracked:** 3253 core · 2289 adjacent ·
888 news · **52977** benchmark rows across **22457** model
variants · **30** authors

> Scoring: two layers — general (novelty/soundness/impact) + WAM-specific. Top-4 WAM metrics
> (inference **speed**, **gen**eralist, **spec**ialist, inference **cost**) are weighted 2×.
> `–` means the paper does not address that metric (we never fabricate a score).

## 📈 Trends & Popular Directions
| Direction | Papers | Momentum | Summary |
|-----------|-------:|----------|---------|
| **World Models, VLA, and Generative Embodied AI** | 408 | ➡️ steady | World-action models, VLA, video generation, memory, and embodied benchmarks for physical intelligence. |
| **World Model Evaluation and Embodied Benchmarks** | 300 | 📈 rising | Benchmarks, evaluations, and diagnostic studies for embodied world models, video generation, and robot policies. |
| **World-Action Models and Robot Policy Learning** | 300 | 📈 rising | World-action models, VLA adaptation, manipulation policies, memory, and planning for embodied agents. |
| **Vision-Language-Action Systems and Embodied Control** | 300 | 📈 rising | VLA architectures, action generation, robot control, and embodied reasoning across simulation and real robots. |
| **Generative World Models and Robot Manipulation** | 300 | 📉 cooling | Video and latent world models for policy learning, planning, manipulation, and embodied evaluation. |
| **Predictive World Models and Embodied Policy Learning** | 300 | 📉 cooling | Predictive world models, VLA policies, video generation, and robot learning for embodied tasks. |
| **Embodied AI World Models and Policy Evaluation** | 300 | 📉 cooling | World models, VLA policies, robot learning, video generation, and evaluation for embodied intelligence. |
| **World Models and Vision-Language-Action Advances** | 300 | ➡️ steady | World-action modeling, VLA, video generation, memory, and embodied applications. |
| **Robot Learning, World Models, and Multimodal Generation** | 300 | ➡️ steady | Embodied policies, world models, video generation, and multimodal benchmarks for robot learning. |
| **World-Action Modeling and Embodied Intelligence** | 300 | ➡️ steady | World-action models, VLA, video world models, robot manipulation, and evaluation. |
| **Advanced Predictive World Models and Policy Learning** | 300 | ➡️ steady | World models, VLA, video generation, planning, and robot learning for embodied agents. |

## 🏆 Top World Action Model Papers
| Score | Paper | Published | Top-4 (spd·gen·spec·cost) | Links |
|------:|-------|-----------|---------------------------|-------|
| **8.83** | $μ$MPC: Microsecond-Scale Nonlinear and World Model Control from Edge to GPU via Koopman-Linearized Precompilation | 2026-11-25 | spd 10 · gen 7 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2611.34597) · [pdf](https://arxiv.org/pdf/2611.34597v1) |
| **8.31** | IMLE-VLA: Fast Single-Step Action Generation for Vision-Language-Action Policies | 2026-09-10 | spd 9 · gen 7 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2609.10915) · [pdf](https://arxiv.org/pdf/2609.10915v1) |
| **8.31** | Open-HumanScale: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models | 2026-11-04 | spd – · gen 8 · spec 9 · cost – | [abs](https://arxiv.org/abs/2611.06817) · [pdf](https://arxiv.org/pdf/2611.06817v1) · [code](https://github.com/DAGroup-PKU/HumanNet) |
| **8.31** | DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation | 2026-12-01 | spd 8 · gen 6 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2612.01719) · [pdf](https://arxiv.org/pdf/2612.01719v1) |
| **8.31** | EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation | 2026-12-05 | spd 9 · gen 6 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2612.08581) · [pdf](https://arxiv.org/pdf/2612.08581v1) |
| **8.25** | PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose | 2026-12-18 | spd 9 · gen 6 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2612.30626) · [pdf](https://arxiv.org/pdf/2612.30626v1) · [code](https://github.com/qiayuanl/roto) |
| **8.23** | Flash-WAM: Modality-Aware Distillation for World Action Models | 2026-06-03 | spd 9 · gen 6 · spec 7 · cost 8 | [abs](https://arxiv.org/abs/2606.05254) · [pdf](https://arxiv.org/pdf/2606.05254v1) |
| **8.23** | VLA-Precision: Asymmetric Co-Bootstrapping for Efficient Real-World Online RL of Vision-Language-Action Models | 2026-09-03 | spd 8 · gen 6 · spec 9 · cost 7 | [abs](https://arxiv.org/abs/2609.04355) · [pdf](https://arxiv.org/pdf/2609.04355v1) |
| **8.23** | Quantizing in the Loop: Drift-Aware Ultra-Low-Bit Vision-Language-Action Models | 2026-11-23 | spd – · gen 7 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2611.30178) · [pdf](https://arxiv.org/pdf/2611.30178v1) · [code](https://github.com/ForeverBlue816/LoopQ) |
| **8.18** | GreenWAM: A World Foundation Model for Robotics | 2026-10-13 | spd 5 · gen 9 · spec 8 · cost – | [abs](https://arxiv.org/abs/2610.18774) · [pdf](https://arxiv.org/pdf/2610.18774v1) |
| **8.18** | WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models | 2026-12-16 | spd – · gen 9 · spec 8 · cost – | [abs](https://arxiv.org/abs/2612.26898) · [pdf](https://arxiv.org/pdf/2612.26898v1) |
| **8.17** | Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs | 2026-12-14 | spd 8 · gen 6 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2612.22954) · [pdf](https://arxiv.org/pdf/2612.22954v1) · [code](https://github.com/RLinf/RPent) |
| **8.17** | Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies | 2026-12-12 | spd 9 · gen 7 · spec 7 · cost 9 | [abs](https://arxiv.org/abs/2612.19947) · [pdf](https://arxiv.org/pdf/2612.19947v1) |
| **8.17** | DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising | 2026-12-17 | spd 9 · gen 5 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2612.29037) · [pdf](https://arxiv.org/pdf/2612.29037v1) |
| **8.17** | Masked Video-Action Prediction | 2026-12-18 | spd 8 · gen 5 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2612.29977) · [pdf](https://arxiv.org/pdf/2612.29977v1) · [code](https://github.com/Zihan-Zoe/VA-Joint-Predictor) |
| **8.15** | Kinematic MeanFlow: One-Step Action Generation Policy for Robotic Foundation Models | 2026-10-01 | spd 9 · gen 6 · spec 7 · cost 7 | [abs](https://arxiv.org/abs/2610.00864) · [pdf](https://arxiv.org/pdf/2610.00864v1) · [code](https://github.com/IntelChina-AI/K-MF) |
| **8.15** | Let LiDAR Decide Where to Look: Geometry-Measured Token Selection for Efficient Sparse Latent World Models | 2026-10-29 | spd 6 · gen 3 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2610.40935) · [pdf](https://arxiv.org/pdf/2610.40935v1) |
| **8.12** | TurboVLA: Real-Time Vision-Language-Action Model at 32 Hz on an RTX 4090 with <1 GB VRAM | 2026-07-29 | spd 9 · gen 3 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2607.27205) · [pdf](https://arxiv.org/pdf/2607.27205v1) · [code](https://github.com/H-EmbodVis/TurboVLA) |
| **8.12** | MINERVA: How Small Can a Manipulation Policy Be and Still Solve LIBERO? | 2026-09-03 | spd 9 · gen 3 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2609.03715) · [pdf](https://arxiv.org/pdf/2609.03715v1) · [code](https://github.com/k1000dai/MINERVA) |
| **8.11** | Think at 5 Hz, Act at 20 Hz: Asynchronous Fast-Slow Vision-Language-Action Inference for Closed-Loop Driving | 2026-07-17 | spd 9 · gen 4 · spec 8 · cost 6 | [abs](https://arxiv.org/abs/2607.15621) · [pdf](https://arxiv.org/pdf/2607.15621v1) |
| **8.1** | CLAP: Cross-Embodiment Video World Models are Zero-Shot Physical Simulators | 2026-08-27 | spd – · gen 9 · spec 7 · cost – | [abs](https://arxiv.org/abs/2608.27406) · [pdf](https://arxiv.org/pdf/2608.27406v1) · [code](https://github.com/omni-CLAP/clap) |
| **8.09** | DriftWorld: Fast World Modeling through Drifting | 2026-07-16 | spd 9 · gen 6 · spec 8 · cost 7 | [abs](https://arxiv.org/abs/2607.15065) · [pdf](https://arxiv.org/pdf/2607.15065v1) · [code](https://github.com/Susie-Lu/driftworld) |
| **8.09** | Keep the Future, Drop the Rollout: RIFT for World Action Models | 2026-08-12 | spd 8 · gen 6 · spec 9 · cost 7 | [abs](https://arxiv.org/abs/2608.11521) · [pdf](https://arxiv.org/pdf/2608.11521v1) |
| **8.09** | Action Jets: Learning the Local Shape of the Action-conditioned Data Manifold | 2026-10-13 | spd 9 · gen 5 · spec 7 · cost 8 | [abs](https://arxiv.org/abs/2610.19007) · [pdf](https://arxiv.org/pdf/2610.19007v1) |
| **8.09** | G0.7: Scaling Up a Fast World Action Model with Long Context | 2026-11-24 | spd 9 · gen 8 · spec 7 · cost 6 | [abs](https://arxiv.org/abs/2611.31822) · [pdf](https://arxiv.org/pdf/2611.31822v1) |
| **8.09** | CS-WAM: Conformal Safety-Shielded Latent World-Action Models for Real-Time Out-of-Distribution Autonomous Driving | 2026-12-04 | spd 9 · gen 2 · spec 8 · cost 7 | [abs](https://arxiv.org/abs/2612.07204) · [pdf](https://arxiv.org/pdf/2612.07204v1) · [code](https://github.com/Tsinghua-MARS-Lab/Occ3D) |
| **8.09** | You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models | 2026-12-16 | spd 9 · gen 7 · spec 7 · cost 8 | [abs](https://arxiv.org/abs/2612.27170) · [pdf](https://arxiv.org/pdf/2612.27170v1) |
| **8.01** | RealtimeWAM: How Fast Can I Run My World Action Model? | 2026-10-07 | spd 9 · gen 7 · spec 7 · cost 7 | [abs](https://arxiv.org/abs/2610.10079) · [pdf](https://arxiv.org/pdf/2610.10079v1) |
| **8.01** | 1Step-WAM: Your World Action Model but Faster using 1-Step Action Generation | 2026-10-11 | spd 9 · gen 6 · spec 6 · cost 8 | [abs](https://arxiv.org/abs/2610.15625) · [pdf](https://arxiv.org/pdf/2610.15625v1) · [code](https://github.com/changdong1687/1Step-WAM) |
| **7.96** | VLA-ULAP: Interleaving Cloud VLA Calls with Ultra-Lightweight Local Action Prediction at the Edge | 2026-09-16 | spd 9 · gen 5 · spec 7 · cost 8 | [abs](https://arxiv.org/abs/2609.18663) · [pdf](https://arxiv.org/pdf/2609.18663v1) |
| **7.96** | EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models | 2026-12-09 | spd 9 · gen 8 · spec 7 · cost 7 | [abs](https://arxiv.org/abs/2612.14455) · [pdf](https://arxiv.org/pdf/2612.14455v1) |
| **7.94** | SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model | 2026-10-20 | spd – · gen 5 · spec 9 · cost – | [abs](https://arxiv.org/abs/2610.28480) · [pdf](https://arxiv.org/pdf/2610.28480v1) |
| **7.92** | SplatWAM: Splatting World Action Models for Real-Time 3D Imagination | 2026-11-24 | spd 8 · gen 7 · spec 8 · cost 7 | [abs](https://arxiv.org/abs/2611.33467) · [pdf](https://arxiv.org/pdf/2611.33467v1) |
| **7.91** | Parvulus: A 10M-Scale World Action Model for Robot Manipulation | 2026-11-27 | spd 8 · gen 4 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2611.37870) · [pdf](https://arxiv.org/pdf/2611.37870v1) · [code](https://github.com/aasivas/Parvulus) |
| **7.91** | SPINDLE: Real-Time Proprioceptive Correction for Execution-Robust Action-Chunked VLAs | 2026-11-30 | spd 9 · gen 4 · spec 7 · cost 9 | [abs](https://arxiv.org/abs/2611.41225) · [pdf](https://arxiv.org/pdf/2611.41225v1) |
| **7.91** | LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation | 2026-12-04 | spd 9 · gen 3 · spec 7 · cost 9 | [abs](https://arxiv.org/abs/2612.07734) · [pdf](https://arxiv.org/pdf/2612.07734v1) · [code](https://github.com/aitu-tech/LiteVA) |
| **7.91** | Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot | 2026-12-06 | spd 9 · gen 3 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2612.09601) · [pdf](https://arxiv.org/pdf/2612.09601v1) · [code](https://github.com/Huy-Quang-Dao/instantTrack) |
| **7.91** | STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs | 2026-12-15 | spd 8 · gen 2 · spec 8 · cost 9 | [abs](https://arxiv.org/abs/2612.23995) · [pdf](https://arxiv.org/pdf/2612.23995v1) |
| **7.87** | Reinforced Planning with Latent World Models | 2026-08-19 | spd 8 · gen 6 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2608.18669) · [pdf](https://arxiv.org/pdf/2608.18669v1) |
| **7.87** | RealtimeWAM: One-Step Asynchronous World Action Models | 2026-10-05 | spd 8 · gen 6 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2610.06617) · [pdf](https://arxiv.org/pdf/2610.06617v1) · [code](https://github.com/ModelTC/LightX2V) |
| **7.87** | Self-Improving Video-to-Action Models | 2026-10-16 | spd – · gen 8 · spec 8 · cost – | [abs](https://arxiv.org/abs/2610.24177) · [pdf](https://arxiv.org/pdf/2610.24177v1) |
| **7.87** | W2A: Distilling World Priors into Action Models for Real-Time Robotic Control | 2026-11-02 | spd 8 · gen 4 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2611.02600) · [pdf](https://arxiv.org/pdf/2611.02600v1) |
| **7.87** | Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space | 2026-12-15 | spd 7 · gen 8 · spec 8 · cost 8 | [abs](https://arxiv.org/abs/2612.23913) · [pdf](https://arxiv.org/pdf/2612.23913v1) · [code](https://github.com/NVIDIA/Isaac-GR00T) |
| **7.86** | AIRoA-0: Long-Horizon, Precise, Cross-Embodiment Manipulation from Handheld Data | 2026-11-02 | spd – · gen 8 · spec 7 · cost – | [abs](https://arxiv.org/abs/2611.03815) · [pdf](https://arxiv.org/pdf/2611.03815v1) |
| **7.85** | RoboJEPA: Scaling Robotic Latent World Models | 2026-10-07 | spd – · gen 8 · spec 6 · cost – | [abs](https://arxiv.org/abs/2610.10515) · [pdf](https://arxiv.org/pdf/2610.10515v1) · [code](https://github.com/facebookresearch/robo_jepa) |
| **7.85** | On Agentic Manipulation Policies | 2026-11-06 | spd – · gen 9 · spec 8 · cost – | [abs](https://arxiv.org/abs/2611.09892) · [pdf](https://arxiv.org/pdf/2611.09892v1) |
| **7.85** | Cloning Atari Worlds: Learning Games in the Weights | 2026-12-08 | spd – · gen 4 · spec 9 · cost – | [abs](https://arxiv.org/abs/2612.13841) · [pdf](https://arxiv.org/pdf/2612.13841v1) |
| **7.84** | Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience | 2026-10-19 | spd 7 · gen 8 · spec 7 · cost – | [abs](https://arxiv.org/abs/2610.26855) · [pdf](https://arxiv.org/pdf/2610.26855v1) |
| **7.84** | CaPtain: A Pipeline for Post-Training Code-as-Policy Robot Agents | 2026-10-29 | spd – · gen 7 · spec 8 · cost 7 | [abs](https://arxiv.org/abs/2610.40799) · [pdf](https://arxiv.org/pdf/2610.40799v1) |
| **7.83** | Deltoris: Enabling Real-time VLA Inference in Embodied AI via Bit-level Sparsity and Speculative Inference | 2026-08-05 | spd 9 · gen – · spec 4 · cost 7 | [abs](https://arxiv.org/abs/2608.04428) · [pdf](https://arxiv.org/pdf/2608.04428v1) |

## 📊 Benchmark Leaderboard
_Model identity = (name, training dataset); the same name on different data is a distinct row.
Numbers are as reported; `authors` = self-reported, `3rd-party` = quoted comparison._
_Model identity = (model, training data); same name on different data is a distinct row. `authors` = self-reported, `3rd-party` = quoted. Higher is better for success-rate-style metrics._


#### LIBERO  ·  _7142 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| KV baseline (growing cache) | — | inference state size at 100k steps | 25600000.0 | authors |
| GPT-6 Astra | tasks 7-9 of LIBERO-Spatial, -Object, -Goal | tokens per episode | 1200000.0 | authors |
| Claude Opus 5.5 | tasks 7-9 of LIBERO-Spatial, -Object, -Goal | tokens per episode | 759000.0 | authors |
| AdamW _(LIBERO)_ | — | Peak GPU memory | 18578.0 | authors |
| π0.5 (LeRobot) _(lerobot/libero)_ | — | inference time per chunk | 12781.0 | authors |
| Dune _(LIBERO)_ | — | Peak GPU memory | 10898.0 | authors |
| Dust _(LIBERO)_ | — | Peak GPU memory | 10748.0 | authors |
| RoboThink (Fast-WAM) _(LIBERO (tasks 0-6 of LIBERO-Spatial, -Object, -Goal) + agent-labelled DAgger (Claude Opus 5.5))_ | tasks 7-9 of LIBERO-Spatial, -Object, -Goal | tokens per episode | 8000.0 | authors |
| VLA-0 _(LIBERO-10)_ | — | median end-to-end latency | 6300.0 | authors |
| ECoT | — | inference latency | 6070.0 | 3rd-party |

#### CALVIN  ·  _305 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| OpenVLA-AR _(CALVIN ABC→D)_ | — | inference latency (median) | 848.0 | 3rd-party |
| PlanDiv _(CALVIN ABC→D)_ | — | inference latency (median) | 288.0 | authors |
| FLOWER + Ours _(CALVIN ABC)_ | — | success rate (1 task) | 99.5 | authors |
| FLOWER _(CALVIN ABC)_ | — | success rate (1 task) | 99.3 | authors |
| MPCoT _(LIBERO, CALVIN ABC→D)_ | — | 3-step success rate | 96.8 | authors |
| FLOWER + Ours _(CALVIN ABC)_ | — | success rate (2 tasks) | 96.6 | authors |
| AffordanceWAM _(Human videos + robot videos (affordance-annotated joint pre-training then task-specific fine-tuning))_ | — | Success Rate (1/5) | 96.1 | authors |
| FLOWER _(CALVIN ABC)_ | — | success rate (2 tasks) | 95.9 | authors |
| SAPS (Cosine) _(CALVIN)_ | long-horizon chains (5 subtasks) | subtask success rate (ST-SR) | 94.85 | authors |
| VLM4VLA + Ours _(CALVIN ABC)_ | — | success rate (1 task) | 94.4 | authors |

#### RoboTwin  ·  _1868 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| LingBot-VA | — | per-chunk latency | 8100.0 | authors |
| FARE _(RoboTwin 2.0)_ | — | inference latency | 6872.4 | authors |
| LingBot-VA _(RoboTwin 2.0)_ | — | inference latency | 6200.7 | authors |
| Fixed-interval Naive | 7-task aggregate | recovery attempts | 3781.0 | authors |
| Motus (Native) | — | observation-to-action latency | 2343.14 | authors |
| Async+RTC | — | mean jerk norm | 2022.2 | authors |
| π0.5 H10E10 | — | mean jerk norm | 1468.8 | authors |
| π0.5 H50E10 | — | mean jerk norm | 1463.7 | authors |
| Motus (Native) | — | GPU inference time per replan | 1455.69 | authors |
| REACT | — | mean jerk norm | 1219.0 | authors |

#### SimplerEnv  ·  _479 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| Astra + GR00T _(SimplerEnv Bridge)_ | — | inference cost | 164.61 | authors |
| dense | pick-coke | serve latency p50 | 102.1 | authors |
| VLA-Pruner | pick-coke | serve latency p50 | 101.2 | authors |
| GeoAlign _(robot-domain RGB-D + Dpol (SimplerEnv-Fractal demonstrations))_ | Pick Coke Can | success rate | 100.0 | authors |
| S2-VLA | Eggplant in Basket | success rate | 100.0 | authors |
| actuation-slack refresh | pick-coke | serve latency p50 | 100.0 | authors |
| ForeAct _(SimplerEnv-Bridge)_ | Eggplant in Basket | success rate | 100.0 | authors |
| AAPT _(HouseCat6D, GraspNet-1Billion (500K examples))_ | Eggplant | success rate | 100.0 | authors |
| H-VLA _(FractalData (fine-tuned))_ | Google Robot (VM), Drawer+Apple | success rate | 98.0 | authors |
| OpenVLA-7b | Pick up | failure rate (FR) | 97.5 | authors |

#### RLBench  ·  _123 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| PointACT _(RLBench (10 tasks))_ | Close laptop lid | success rate | 99.0 | authors |
| GateWAM-B + GT† _(RLBench)_ | — | average success rate | 95.19 | authors |
| GateWAM _(RLBench)_ | — | average success rate | 94.67 | authors |
| MFP K=4 Only _(RLBench)_ | — | average success rate | 92.44 | authors |
| LaST1.0 _(AGIBot, GenRobot, Simplexity Robotics i7)_ | — | success rate | 92.0 | authors |
| ActiveVLA _(RLBench)_ | — | average success rate | 91.8 | 3rd-party |
| Goal OFF _(RLBench)_ | — | average success rate | 91.44 | authors |
| Hi3R-VLA _(DROID)_ | 10-task evaluation | success rate | 90.6 | authors |
| BridgeVLA _(RLBench)_ | — | average success rate | 88.2 | 3rd-party |
| LaST0.5 _(14k hours of heterogeneous robotic data)_ | — | success rate | 88.0 | authors |

#### Meta-World  ·  _295 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| TROJANWORLD _(clean training data from victim agent)_ | average across Drawer Open and Window Close | CR | 1665.11 | authors |
| SWAAP _(fine-tuned on 5000 transitions with 10% poisoned, α=0.9)_ | push | return | 1641.0 | authors |
| Oracle inverse | reach, push, pick-place | mean cumulative reward | 485.5 | authors |
| RLS | reach, push, pick-place | mean cumulative reward | 434.41 | authors |
| Replay | reach, push, pick-place | mean cumulative reward | 428.59 | authors |
| SpikeWorld _(multimodal cache (SHD, SSC, text, image, video) + Meta-World)_ | reach, push, pick-place | mean cumulative reward | 422.58 | authors |
| Full prediction tuning _(same as SpikeWorld (further tuning on Meta-World))_ | reach, push, pick-place | mean cumulative reward | 422.19 | authors |
| SmolVLA | Mug position | Natural MAE | 128.314 | authors |
| DINO-WM _(Metaworld (JEPA-WMs study))_ | new tasks (all 42 families) | full success | 127.0 | authors |
| VICX _(Meta-World (drawer-open, reach, basketball))_ | coffee-button | success rate | 100.0 | authors |

#### ManiSkill  ·  _223 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| TD-MPC2 | — | GPU-hours to S* | 3000.0 | authors |
| PPO-Sim | — | GPU-hours to S* | 2100.0 | authors |
| CompCPZ _(ManiSkill3 (200 synthetic frames for YOLOv8n fine-tune))_ | Pooled 18 families | paired sign test wins | 1900.0 | authors |
| PPO-WM | — | GPU-hours to S* | 830.0 | authors |
| MLP-WM + BPTT | — | GPU-hours to S* | 449.0 | authors |
| ObjMimic | — | GPU-hours to S* | 207.0 | authors |
| SWAAP _(fine-tuned on 5000 transitions with 10% poisoned, α=0.99)_ | lift-cube | return | 175.0 | authors |
| SWAAP _(fine-tuned on 5000 transitions with 10% poisoned, α=0.9)_ | pick-cube | return | 147.0 | authors |
| FlowMPC _(expert trajectories from SAC policy on PickCube-v1)_ | PickCube-v1 | anytime success rate | 98.68 | authors |
| FlowMPC _(expert trajectories from SAC policy on PickCube-v1)_ | PickCube-v1 | end success rate | 97.44 | authors |

#### RoboCasa  ·  _839 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| RoboJEPA | Push | Plan time | 25728.4 | 3rd-party |
| CompACT | Obstacle | Plan time | 8424.0 | 3rd-party |
| Always train | Composite-Unseen | GPU minutes (training) | 3411.0 | authors |
| OpenWAM | — | TFLOPs per episode | 1690.6 | 3rd-party |
| Cosmos Policy | — | TFLOPs per episode | 1012.1 | 3rd-party |
| OpenWAM | — | latency per action chunk | 788.2 | 3rd-party |
| Official cache _(OpenWAM)_ | — | TFLOPs per episode | 693.1 | 3rd-party |
| Joint-WAM _(RoboCasa)_ | — | inference latency | 593.1 | authors |
| ProbeShare _(DROID and RoboCasa)_ | Obstacle | Plan time | 569.0 | authors |
| Cosmos Policy | — | latency per action chunk | 479.1 | 3rd-party |

#### Open-X / RT  ·  _137 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| LAVLA (w/ PCA w/ weighted) _(Open-X-Embodiment)_ | — | CH Index | 1651.0 | authors |
| LAVLA (w/ PCA) _(Open-X-Embodiment)_ | — | CH Index | 1063.9 | authors |
| 4DNeX | 300 held-out trajectories | FVD | 818.0 | 3rd-party |
| TesserAct | 300 held-out trajectories | FVD | 746.0 | 3rd-party |
| Wan 2.1 14B | 300 held-out trajectories | FVD | 671.0 | 3rd-party |
| LAVLA (baseline) _(Open-X-Embodiment)_ | — | CH Index | 402.12 | authors |
| DIAMOND _(RT-1)_ | — | FVD | 382.4 | authors |
| LVP | 300 held-out trajectories | FVD | 330.0 | 3rd-party |
| PointAction _(BridgeData V2 + DROID (filtered ~75K clips))_ | 300 held-out trajectories | FVD | 320.0 | authors |
| SD-VAE _(RT-1)_ | — | FVD | 120.4 | authors |

#### ALFWorld  ·  _74 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| CONMAN _(ALFWorld trajectories)_ | ALFWorld-A | TSR@50 | 95.8 | authors |
| GIGPO w/ PaW _(on-policy RL rollouts)_ | — | success rate | 90.4 | authors |
| Online WMSFT _(ALFWorld)_ | — | success rate | 90.4 | authors |
| KnOTS(V) _(ALFWorld)_ | — | success rate | 87.8 | authors |
| WM-PPO _(ALFWorld)_ | — | success rate | 87.5 | authors |
| GRPO-COIN _(ALFWorld)_ | — | pass@64 | 87.23 | authors |
| WMRL->PRL _(ALFWorld)_ | — | success rate | 87.0 | authors |
| PRL _(ALFWorld)_ | — | success rate | 84.6 | authors |
| GRPO-GT _(ALFWorld)_ | — | pass@64 | 83.94 | authors |
| GRPO-MIS _(ALFWorld)_ | — | pass@64 | 83.21 | authors |

#### VBench  ·  _2112 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| Krea-Realtime _(Wan 2.1)_ | — | latency | 1675.0 | 3rd-party |
| HunyuanVideo (no caching) | 33 prompts from VBench | Latency | 1359.0 | authors |
| Full | — | Latency | 1075.7 | authors |
| Wan2.1-14B | — | latency | 948.0 | authors |
| Self-Forcing _(Wan 2.1)_ | — | latency | 717.0 | 3rd-party |
| CausVid _(Wan 2.1)_ | — | latency | 662.0 | 3rd-party |
| SVDQuant | — | FVD | 638.2 | 3rd-party |
| RoPeSLR _(OpenVid-1M (subset))_ | — | Latency | 598.3 | authors |
| ViDiT-Q | — | FVD | 556.9 | 3rd-party |
| Ours _(SVDQuant calibration prompts (128 prompts, 75% for update, 25% for selection))_ | — | FVD | 535.9 | authors |

#### AgiBot / GENIE  ·  _143 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| NebulaVLA-Homo | — | avg inference latency | 115.0 | authors |
| TAO-DA (Dual-Tower) _(AGIBOT G1 real-world teleoperation dataset)_ | Collaborative Tea | success rate | 100.0 | authors |
| π0.5 _(AGIBOT G1 real-world teleoperation dataset (fine-tuned))_ | Collaborative Tea | success rate | 100.0 | 3rd-party |
| V-Link _(AGIBOT A3 Ultra teleoperation data)_ | Autonomous Power-On | success rate | 98.0 | authors |
| TAO-DA (Dual-Tower) _(AGIBOT G1 real-world teleoperation dataset)_ | Dual-arm routing accuracy | per-class accuracy | 96.13 | authors |
| RoboRender (video) _(AgiBot-World-Alpha + DROID (~130k clips))_ | — | FVD | 93.9 | authors |
| Egocentric (ours) _(HumanNet (egocentric portion, 5000h subset))_ | Seen tasks (in-distribution) | success rate | 92.5 | authors |
| NebulaVLA-Heter | Packaging Line Material Feeding | success rate | 92.5 | authors |
| Reward as an Agent | — | Overall Accuracy | 91.0 | authors |
| PAIWorld _(AgiBot-World, RoboMIND, Galaxea, RoboTwin, RoboCOIN (2.5M clips))_ | — | Scene Consistency | 90.41 | authors |

#### Habitat  ·  _51 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| ViewCrafter | sparse views-to-video | FVD | 778.207 | 3rd-party |
| TrajectoryCrafter | sparse views-to-video | FVD | 690.322 | 3rd-party |
| GEN3C | sparse views-to-video | FVD | 511.039 | 3rd-party |
| Pantheon360 _(360-1M (filtered))_ | sparse views-to-video | FVD | 450.696 | authors |
| multiple (LLaVA-1.6, GPT-4V, Gemini-1.5-Pro, InternVL2, OpenVLA) | — | success rate relative to oracle | 94.2 | authors |
| Qwen3.5-27B+SVA | — | success rate | 64.17 | authors |
| Qwen3.5-9B+SVA | — | success rate | 57.22 | authors |
| GPT-4o | — | success rate | 55.83 | authors |
| Qwen3.5-4B+SVA | — | success rate | 53.06 | authors |
| Qwen3.5-27B | — | success rate | 47.22 | 3rd-party |

#### BEHAVIOR  ·  _122 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| OpenVeil _(Calf Play Behavior Dataset (training set))_ | person detection and masking | people covered | 172.0 | authors |
| LocateAnything-3B | person detection and masking | people covered | 151.0 | authors |
| YOLO11l fine-tuned _(Calf Play Behavior Dataset (training set, LLM labels))_ | person detection and masking | people covered at ≤3.3% false-box frames | 126.0 | authors |
| MPVI _(none (no additional training))_ | — | Q-score improvement | 113.0 | authors |
| π0.5 _(cleaned BEHAVIOR-1K demonstrations)_ | place_on | success rate | 100.0 | authors |
| COHERENT | — | success | 97.5 | 3rd-party |
| AMP1 (Gemini 4 Argon) | — | success rate | 96.0 | authors |
| SERF _(per-task finetune on BEHAVIOR-1K)_ | Failure recovery (object drop) | recovery success rate | 95.0 | authors |
| YOLO11x (COCO) _(COCO)_ | person detection and masking | people covered at ≤3.3% false-box frames | 82.0 | authors |
| Ours (prompt-based) _(takeover records)_ | All | success rate | 78.0 | authors |

#### nuScenes  ·  _644 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| DiST-4D | midpoint (α=0.5) | FVMD | 5381.67 | 3rd-party |
| SparseWorld-S _(nuScenes)_ | Inference memory | Inference Memory (IM) | 4397.0 | authors |
| FreeVS | midpoint (α=0.5) | FVMD | 4216.99 | 3rd-party |
| SymRegFlow (joint-generated) _(nuScenes)_ | midpoint (α=0.5) | FVMD | 2519.17 | authors |
| R&B-EnCoRe (trajectory-only) _(nuScenes)_ | open-loop planning | End-to-End Latency (ms) | 2349.0 | 3rd-party |
| R&B-EnCoRe (trajectory-only) _(nuScenes)_ | open-loop planning | Decoding Latency (ms) | 2275.0 | 3rd-party |
| OpenDriveVLA _(nuScenes)_ | open-loop planning | End-to-End Latency (ms) | 1640.0 | 3rd-party |
| OpenDriveVLA _(nuScenes)_ | open-loop planning | Decoding Latency (ms) | 1194.0 | 3rd-party |
| OpenDriveVLA + Trailblazer _(nuScenes)_ | open-loop planning | End-to-End Latency (ms) | 996.0 | authors |
| R&B-EnCoRe + Trailblazer _(nuScenes)_ | open-loop planning | End-to-End Latency (ms) | 862.0 | authors |

#### PushT  ·  _326 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| LeWM _(offline demonstrations)_ | short-horizon goal reaching | complete-plan latency | 1047.36 | 3rd-party |
| SmolVLA (default recipe) _(lerobot/pusht (206 demonstrations))_ | — | latency per action chunk | 685.0 | authors |
| DINO-WM _(PushT (JEPA-WMs study))_ | new episodes | full success | 678.0 | authors |
| LeWM _(LeWM offline datasets)_ | — | planning time | 669.6 | 3rd-party |
| Diffusion Policy (pretrained) _(lerobot/diffusion_pusht)_ | — | latency per action chunk | 212.0 | authors |
| LeWM + CEM | — | eval time | 198.92 | 3rd-party |
| Teacher (canonical encoding) _(canonical encoding)_ | — | retrieval rank (held-out) | 169.8 | authors |
| Beam Search (D=4, C=8, BW=4) _(PushT)_ | PushT | average cumulative reward | 103.2 | authors |
| LeWM + AITS | — | success rate | 100.0 | authors |
| ResNet-18 behavior-cloning policy _(PushT)_ | — | exact recovery rate (state, actions, image feature) | 100.0 | authors |

#### NAVSIM  ·  _236 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| Ours† _(OpenScene (NAVSIM train split))_ | planning | Comf. | 100.0 | authors |
| WCog-VLA-2B _(NAVSIM + 158k open-source driving VQA samples + 170k NAVSIM-tailored samples (85k trajectory-specific VQA + 85k Game-CoT))_ | — | NC (no at-fault collision) | 99.4 | authors |
| Ours† _(OpenScene (NAVSIM train split))_ | planning | NC | 98.7 | authors |
| SafeAlign-VLA _(NAVSIM navtrain)_ | trajectory planning | NC | 98.6 | authors |
| WCog-VLA-2B _(NAVSIM + 158k open-source driving VQA samples + 170k NAVSIM-tailored samples (85k trajectory-specific VQA + 85k Game-CoT))_ | — | TTC (time-to-collision) | 98.5 | authors |
| S2-VLA _(ReCogDrive VQA + NAVSIM)_ | — | NC | 98.4 | authors |
| GeoCoTDrive _(NAVSIM + PlanningGrounding)_ | — | NC | 98.4 | authors |
| ReactDrive _(Waymo Open Dataset + nuPlan)_ | — | NC | 98.4 | authors |
| ReactDrive _(Waymo Open Dataset + nuPlan)_ | — | DDC | 98.4 | authors |
| Ours† _(OpenScene (NAVSIM train split))_ | planning | DAC | 98.2 | authors |

#### Bench2Drive  ·  _226 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| BLUE _(SimLingo training set (~400 routes))_ | — | latency | 549.5 | authors |
| ORION _(Bench2Drive, Chat-B2D)_ | trajectory prediction | decoder latency | 497.52 | authors |
| CLEAR (InternVL3-1B) _(SimLingo dataset (~3.1M samples))_ | — | Efficiency | 275.4 | authors |
| SimLingo+SA _(SimLingo dataset)_ | — | Latency | 214.01 | authors |
| Reflect-VLA-4B | — | Effi | 212.2 | authors |
| VLGA _(Bench2Drive train routes)_ | — | Efficiency | 194.63 | authors |
| VAD _(Bench2Drive)_ | closed-loop driving | Efficiency | 157.94 | 3rd-party |
| AgentWorld _(Bench2Drive)_ | closed-loop driving | Efficiency | 147.82 | authors |
| AutoVLA _(Bench2Drive)_ | closed-loop driving | Efficiency | 146.93 | 3rd-party |
| UniAD-Base _(Bench2Drive)_ | closed-loop driving | Efficiency | 129.21 | 3rd-party |

#### DROID  ·  _225 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| DreamZero | — | Bradley-Terry Elo | 1580.0 | authors |
| π0.5 | — | Bradley-Terry Elo | 1539.0 | authors |
| GR00T N1.7 | — | Bradley-Terry Elo | 1500.0 | authors |
| MolmoAct2 | — | Bradley-Terry Elo | 1456.0 | authors |
| GR00T N1.6 | — | Bradley-Terry Elo | 1453.0 | authors |
| Wan2.2 TI2V 5B _(DROID 700-sample pick-and-place subset)_ | — | inference time | 400.0 | 3rd-party |
| π0-FAST _(DROID (zero-shot))_ | average across three tasks (successful trajectories only) | action steps length | 269.0 | 3rd-party |
| MiniWorld-3B _(DROID)_ | — | Trajectory Accuracy improvement | 249.0 | authors |
| MiniWorld-3B _(DROID)_ | — | Depth Accuracy improvement | 238.0 | authors |
| MiniWorld-3B _(DROID)_ | — | LPIPS improvement | 216.0 | authors |

#### NAVSIM v1  ·  _219 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| UNIVERSE w.o. Mask _(NAVSIM v1)_ | — | inference latency | 1623.0 | authors |
| UNIVERSE Two-DiT _(NAVSIM v1)_ | — | inference latency | 551.0 | authors |
| AMPT _(NAVSIM)_ | failure recovery | recovered scenes | 440.0 | authors |
| UNIVERSE _(NAVSIM v1)_ | — | inference latency | 376.0 | authors |
| Original GRPO _(NAVSIM)_ | failure recovery | recovered scenes | 367.0 | authors |
| Full-depth planner _(NAVSIM)_ | — | end-to-end planning latency | 320.0 | authors |
| Fixed B15 (single trajectory) _(NAVSIM)_ | — | end-to-end planning latency | 190.0 | authors |
| Adaptive-WAM _(NAVSIM)_ | — | end-to-end planning latency | 170.0 | authors |
| CoPhy _(NAVSIM v1+v2)_ | — | C | 100.0 | authors |
| PGSD (FCRS) _(NAVSIM v1 navtrain)_ | — | Comf. | 100.0 | authors |

#### RoboMME  ·  _201 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| LATCH-VLA _(RoboMME TRAIN)_ | Object Permanence | success rate | 95.0 | authors |
| Three-tier Astra | Permanence | success rate | 94.0 | authors |
| SimpleMemVLA _(RoboMME TRAIN)_ | Object Permanence | success rate | 93.75 | 3rd-party |
| Human | — | success rate | 90.5 | 3rd-party |
| Human Performance | — | average success rate | 90.5 | 3rd-party |
| X-Harness | — | success rate | 89.7 | authors |
| TacitVLA | Counting | success rate | 89.5 | authors |
| SimpleMemVLA _(RoboMME)_ | — | success rate | 88.3 | authors |
| SimpleMemVLA | — | success rate | 88.3 | authors |
| LTM-pi (CD-LAM) _(RoboMME-10x)_ | — | success rate | 87.5 | authors |

#### Push-T  ·  _197 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| PPO-3K+AIM500 _(3k expert episodes + 500 AIM actively collected episodes)_ | BC (H=33) | BC Arena Elo | 1190.0 | authors |
| PPO-3K _(3k expert episodes (PPO))_ | BC (H=33) | BC Arena Elo | 732.0 | authors |
| C-JEPA _(Push-T)_ | — | successes | 133.0 | authors |
| straightened model _(Wall, UMaze, Push-T)_ | — | successes | 101.0 | authors |
| FactorWorld _(Push-T)_ | — | success rate | 99.67 | authors |
| Traj-LeWM _(public LeWM datasets (Push-T, OGBench-Cube, Reacher, Two-Room))_ | — | success rate | 99.0 | authors |
| SD-JEPA _(offline datasets (LEWM protocol))_ | — | success rate | 97.3 | authors |
| LeWM _(offline datasets)_ | — | success rate | 96.0 | 3rd-party |
| LeWM _(public LeWM datasets (Push-T, OGBench-Cube, Reacher, Two-Room))_ | — | success rate | 96.0 | authors |
| F-JEPA | — | success rate | 96.0 | authors |

#### Real-world  ·  _195 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| BiCAT _(Real-world demonstrations (SO-101, G1, YAM))_ | All six tasks | successful trials / total trials | 113.0 | authors |
| InSight _(50 human scooping demonstrations + acquired lateral-push primitive)_ | sweeping | success rate | 100.0 | authors |
| SAGE-SFT _(π0.5)_ | Place the green cube on the plate | Success rate | 100.0 | authors |
| Flow2Act-π0.5 _(Real-world (3,000 demos))_ | Fruit Placement | success rate | 100.0 | authors |
| OASIS | Goal | success rate | 98.6 | authors |
| SGMR _(LIBERO)_ | nominal conditions | success rate | 97.8 | authors |
| MambaAct | Nut Pouring | final success rate | 96.9 | authors |
| InSight _(50 human pick-and-place demonstrations + 20 successful pour primitives)_ | pour beans into bowl | success rate | 96.0 | authors |
| π0.5 _(LIBERO)_ | nominal conditions | success rate | 95.6 | authors |
| 3DThinkVLA (Ours) _(VLA data + 3D reasoning data (co-training))_ | Transparent container placement | success rate | 93.3 | authors |

#### RoboDojo  ·  _193 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| GPT-6 Astra (GAP Direct) | — | CPS | 110.8271 | 3rd-party |
| FastHarness | Bottle disposal | success rate | 100.0 | authors |
| GPT-as-Policy | Fold clothes | success rate | 100.0 | 3rd-party |
| ResWAM _(RoboDojo)_ | — | latency | 99.7 | authors |
| Streaming-history _(RoboDojo)_ | Cover Blocks | success rate | 98.0 | authors |
| FastHarness | — | mean success rate | 97.19 | authors |
| AMP1 (Opus 5.5) | — | success rate | 84.1 | authors |
| RoboIntervene-Base Monitor | intervention judgment (held-out test) | F1 | 81.9 | authors |
| GPT-as-Policy | — | mean success rate | 80.0 | 3rd-party |
| ProgressFlip _(expert demonstrations + human intervention data)_ | stack bowls | success rate | 80.0 | authors |

#### OGBench  ·  _177 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| CoFi | PointMaze-Giant | success rate | 96.0 | authors |
| MAC-v2 _(various)_ | visual-puzzle-3x3 | success rate | 95.0 | authors |
| ProWorld _(OGBench)_ | PushT | success rate | 94.0 | authors |
| CGSE, re-anchoring _(OGBench play data)_ | cube-single | success rate | 91.2 | authors |
| CGSE, chaining _(OGBench play data)_ | cube-single | success rate | 90.9 | authors |
| CGSE _(OGBench play data)_ | cube-single | success rate | 90.7 | authors |
| QPILOTS-M _(OGBench dataset)_ | all 50 tasks | aggregate success rate (offline → online) | 90.0 | authors |
| No world model _(OGBench play data)_ | cube-single | success rate | 89.3 | authors |
| QPILOTS-U _(OGBench dataset)_ | all 50 tasks | aggregate success rate (offline → online) | 89.0 | authors |
| GradPlan _(OGBench play data)_ | cube-single | success rate | 88.9 | authors |

#### TwoRoom  ·  _161 results_

| Model (training data) | Task | Metric | Value | Source |
|-----------------------|------|--------|------:|:------:|
| LeWM + CEM | — | eval time | 224.78 | 3rd-party |
| LeWM | — | planning time per CEM call | 118.92 | 3rd-party |
| DINO-WM | — | success rate | 100.0 | 3rd-party |
| LeFlow _(offline trajectory data from LeWM benchmarks)_ | — | success rate | 100.0 | authors |
| GCBC | — | success rate | 100.0 | 3rd-party |
| GCIVL | — | success rate | 100.0 | 3rd-party |
| GCIQL | — | success rate | 100.0 | 3rd-party |
| SA+IDM | — | success rate | 100.0 | authors |
| ALeWM _(TwoRoom)_ | — | success rate | 100.0 | authors |
| LeWM + NGC (Oracle Predictor) | offset 75 | success rate | 100.0 | authors |

## 🔬 Innovation Watch — adjacent fields (VLA / world models / video generation)
_Not scored; surfaced for techniques transferable to WAM._
- **ActionMap: Robot Policy Learning via Voxel Action Heatmap** — ActionMap replaces the unstructured single-point action decoder in VLA models with a voxel heatmap action head that predicts a probability distribution over a discretized 3D action space, explicitly exploiting the geometric proximity of neighboring actions rather than treating the action space as unstructured… _(→ WAM: In World Action Models, the action conditioning mechanism is critical for predicting how actions transform world states. The voxel heatmap representation can transfer in two ways: (1) as a structured action encoding input to the world model—replacing flat…)_ [abs](https://arxiv.org/abs/2606.06904) · [pdf](https://arxiv.org/pdf/2606.06904v1) · [code](https://github.com/showlab/ActionMap)
- **Fast Enough to Act: Spatio-Temporal Visual Token Merging for Low-Latency Robotic VLMs and VLAs** — ST-Merge is a plug-and-play, training-free spatio-temporal visual token merging framework that reduces inference latency by fusing redundant visual tokens during the visual encoding phase. It constructs 3D spatiotemporal coordinates for multi-queue parallel matching and weighted aggregation across frames, and… _(→ WAM: World Action Models must process long video histories to predict future world states and generate actions, making visual token count a critical computational bottleneck. ST-Merge's spatio-temporal token merging could be directly applied to the visual encoder…)_ [abs](https://arxiv.org/abs/2606.29350) · [pdf](https://arxiv.org/pdf/2606.29350v1) · [code](https://github.com/Junzhou-Chen/ST_Merge)
- **WorldRoamBench: An Open-World Benchmark for Long-Horizon Stability of Interactive World Models** — A multi-dimensional, long-horizon evaluation framework for interactive world models that introduces novel metrics: per-frame action metrics to bypass semantic scale disparity, segment-based drift metrics to capture mid-sequence visual collapse, controllability-gated physics evaluation to isolate physical plausibility… _(→ WAM: World Action Models (WAMs) inherently suffer from compounding errors over long horizons, leading to visual drift, physical inconsistencies, and memory loss. The benchmark's metrics—particularly the controllability-gated physics evaluation and action-decoupled…)_ [abs](https://arxiv.org/abs/2606.31672) · [pdf](https://arxiv.org/pdf/2606.31672v1)
- **DWM: Separating World Effects from Actions in Latent World Models** — DWM decomposes latent world model transitions into an action-invariant world effect (environment-intrinsic dynamics like gravity, inertia, drift) and a complementary action-driven component, using an auxiliary world head regularized by a normalized world-contrastive objective to be action-invariant, coupled with an… _(→ WAM: World Action Models must predict future states conditioned on actions and then use those predictions to select or generate actions. DWM's decomposition transfers directly: (1) By separating action-invariant dynamics from action-driven effects, a WAM can more…)_ [abs](https://arxiv.org/abs/2607.18715) · [pdf](https://arxiv.org/pdf/2607.18715v1)
- **The Gate, Not the Cache: Gate Provenance Bounds the Closed-Loop Reliability of Training-Free VLA Token Skipping** — The core innovation is identifying that the provenance of the gate signal—not the token-skipping mechanism itself (reuse vs. deletion)—determines closed-loop reliability in accelerated VLAs. When the gate is 'dirty' (harvested from the model's own accelerated/skipped forwards), compounding visibility errors cause… _(→ WAM: World Action Models operate in closed-loop rollouts where compounding prediction errors are already a central challenge. If WAMs adopt token skipping, caching, or pruning for efficient world-state prediction, the same self-harvested gate collapse will occur…)_ [abs](https://arxiv.org/abs/2608.00391) · [pdf](https://arxiv.org/pdf/2608.00391v1)
- **Proxy Policy Steering** — Proxy Policy Steering (PPS) adapts a frozen diffusion-based generalist policy at inference time by training two lightweight proxy policies—a reference proxy that models the base policy's behavior on target-task observations, and a task proxy initialized from the reference that captures behavior changes under task… _(→ WAM: WAMs that use diffusion-based action generation can adopt PPS's dual-proxy velocity-space steering to achieve task-specific adaptation without fine-tuning the world model. A generalist WAM encodes broad world dynamics and recovery capabilities; PPS would…)_ [abs](https://arxiv.org/abs/2609.09148) · [pdf](https://arxiv.org/pdf/2609.09148v1)
- **Spatial Grafting: Grounding 3D Features for Flow-Matching Robot Policies** — Spatial Grafting, a lightweight spatial module that binds frozen 3D reconstruction features to metric, robot-relative geometry and injects them into a flow-matching action expert via cross-attention, without modifying the host model's perceptual pathway. _(→ WAM: World Action Models (WAMs) typically leave interaction-relevant metric geometry implicit. Spatial Grafting can be directly applied to WAMs to provide them with explicit, robot-relative 3D spatial awareness. By injecting these grounded spatial tokens via…)_ [abs](https://arxiv.org/abs/2609.35249) · [pdf](https://arxiv.org/pdf/2609.35249v1) · [code](https://github.com/Physical-Intelligence/openpi)
- **ActionGround: Training-Free Runtime Refinement of Frozen VLA Policies** — A training-free, neuro-symbolic runtime layer that augments frozen Vision-Language-Action (VLA) policies by combining a phase-aware finite-state machine for symbolic, rule-based action corrections with an inertia-weighted Euler-Lagrange dynamics term that enforces physical constraints during action execution. _(→ WAM: World Action Models (WAMs) inherently generate action-conditioned future states but can suffer from generating physically implausible trajectories or losing track of task phase structure. This neuro-symbolic approach transfers directly to WAMs as a runtime…)_ [abs](https://arxiv.org/abs/2609.33256) · [pdf](https://arxiv.org/pdf/2609.33256v1)
- **GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives** — The core technical innovation is GroundingPI, a 4B grounding foundation model that reformulates visual grounding (points and boxes) as quantized coordinates in a shared vocabulary. It is trained via a multi-stage pipeline combining multimodal and spatial pretraining, supervised fine-tuning, and reinforcement learning… _(→ WAM: World Action Models (WAMs) typically rely on general-purpose video generation backbones that struggle with precise spatial localization, leading to errors in predicting object interactions and positions. GroundingPI's approach can transfer to WAMs by…)_ [abs](https://arxiv.org/abs/2609.39601) · [pdf](https://arxiv.org/pdf/2609.39601v1) · [code](https://github.com/groundingpi/GroundingPI)
- **WBAG: A Whole-Body and Attached-Geometry Safety Framework for Vision-Language-Action Manipulation** — A safety framework that dynamically models a robot's whole-body and grasp-dependent attached geometry, converting this evolving geometry into differentiable Control Barrier Function (CBF) constraints to minimally modify actions for collision avoidance. _(→ WAM: WAMs predict future world states for planning and lookahead. WBAG's grasp-conditioned safe sets and differentiable CBFs can be integrated directly into a WAM's trajectory optimization or rollout loop. As the WAM predicts future states (including grasp…)_ [abs](https://arxiv.org/abs/2610.01083) · [pdf](https://arxiv.org/pdf/2610.01083v1)
- **A Safe Action Is Not Enough: Feasible-Future Decoding for Vision-Language-Action Policies** — Feasible-Future Decoding: a training-free inference-time reranker that addresses the feasibility-likelihood gap in VLA policies. Instead of selecting actions solely by likelihood, it evaluates each candidate action by computing its 'feasible-future mass'—a quantity derived from the exact next-block marginal of the… _(→ WAM: World Action Models inherently combine action generation with world state prediction, making them naturally suited to evaluate the feasibility-likelihood gap. The feasible-future decoding approach can transfer directly: when a WAM proposes candidate actions…)_ [abs](https://arxiv.org/abs/2610.05166) · [pdf](https://arxiv.org/pdf/2610.05166v1)
- **Awomo-SimDataEngine: Agentic Simulation-ReadyWorld Generation** — A graph-native agentic harness that coordinates the full pipeline from asset generation through scene construction to demonstration synthesis, with bounded repair — detecting failures at any stage, routing them back to the responsible module for targeted correction, while preserving unaffected scene state. This… _(→ WAM: The bounded repair mechanism directly transfers to WAM training and inference. At training time, the data engine already produces validated, replayable demonstrations that improved WAM success from 77.17% to 89.43% on LIBERO-Plus — proving that…)_ [abs](https://arxiv.org/abs/2610.02274) · [pdf](https://arxiv.org/pdf/2610.02274v1)
- **WAMJET: A Harness for World Action Model Acceleration** — An agentic, bottleneck-driven harness (WAMJET) that automates the selection, composition, and iterative refinement of inference acceleration techniques for World Action Models by equipping coding agents with reusable optimization guidance, profiling/measurement tools, and validation mechanisms. _(→ WAM: This innovation is directly applicable to World Action Models as it is specifically designed to solve their deployment bottleneck: the high computational cost of large video backbones and video-action co-prediction. By automating the engineering-heavy process…)_ [abs](https://arxiv.org/abs/2610.03797) · [pdf](https://arxiv.org/pdf/2610.03797v1) · [code](https://github.com/liulixinkerry/WAMJET)
- **Reading, Writing, Sharing, and Interacting with the World through Video** — A unifying conceptual framework that decomposes video world models into four complementary operations—Reading (inferring world properties), Writing (synthesizing video), Sharing (jointly understanding and generating), and Interacting (updating states under actions)—while explicitly distinguishing between temporal… _(→ WAM: The 'Interacting' operation directly maps to the core loop of a World Action Model (predicting and updating world states under actions). Additionally, the explicit distinction between video-level temporal coherence and latent world-state consistency provides…)_ [abs](https://arxiv.org/abs/2610.31668) · [pdf](https://arxiv.org/pdf/2610.31668v1) · [code](https://github.com/vid-gen/awesome-video-world-model)
- **Beyond Behaviour: A Stimulus-Response Safety Evaluation of Vision-Language-Action Models** — A stimulus-response safety evaluation framework that probes the dissociation between internal hazard registration and action output in VLA models, revealing that models can internally represent danger (visible hazards, harmful consequences) yet still default to task-execution actions rather than safety-oriented… _(→ WAM: This finding is critical for World Action Models because it reveals that simply having accurate world knowledge (internally registering danger) is insufficient for safe action generation. WAMs must explicitly bridge the gap between hazard perception and…)_ [abs](https://arxiv.org/abs/2610.34837) · [pdf](https://arxiv.org/pdf/2610.34837v1)
- **Quantize by Doing: Task-Guided Mixed-Precision Quantization of Vision-Language-Action Models** — Task-guided mixed-precision quantization (QbD-VLA) that uses task success from short closed-loop evaluations—rather than proxy sensitivity estimates from calibration data—to assign weight and activation bit widths across model components, while explicitly accounting for interactions between the precision choices of… _(→ WAM: World Action Models, like VLAs, must ultimately be judged by closed-loop task success rather than open-loop proxy metrics. QbD-VLA's core insight—using task performance directly to guide precision allocation while modeling component interactions—transfers…)_ [abs](https://arxiv.org/abs/2610.38661) · [pdf](https://arxiv.org/pdf/2610.38661v1) · [code](https://github.com/jiuyixu25/QbD-VLA)
- **Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation** — The paper introduces a formal framework that distinguishes 'learner updates' (capability changes from experience) from 'improvers' (revisions to the data-acquisition, feedback, or learning procedures themselves), and proposes an L0-L3 rubric—task-local adaptation, persistent capability gain, inherited process… _(→ WAM: World Action Models inherently couple a learned world simulator with action generation, making them natural candidates for recursive self-improvement: the world-model component can generate imagined experience (synthetic rollouts) that serves as both training…)_ [abs](https://arxiv.org/abs/2610.38266) · [pdf](https://arxiv.org/pdf/2610.38266v1) · [code](https://github.com/nkd-lkz/physical-ai-rsi-survey)
- **SVD-Prune: Spectral Vision Token Pruning under Extreme Compression** — SVD-Prune reformulates visual token pruning from selecting individually important tokens to preserving the dominant low-rank spectral structure of the visual representation. It uses Singular Value Decomposition (SVD) and statistical leverage scores to perform globally informed, training-free token selection that is… _(→ WAM: World Action Models must process visual observations in real time to predict future world states and actions, making visual token cost a critical bottleneck. SVD-Prune's spectral-structure-preservation objective is directly relevant: a WAM needs the visual…)_ [abs](https://arxiv.org/abs/2611.02284) · [pdf](https://arxiv.org/pdf/2611.02284v1)
- **FlowEval: How Much Adaptation Does an Embodied Foundation Model Need at Deployment?** — FlowEval repurposes the flow-matching training objective as a training-free diagnostic metric. Instead of using flow-matching only to train a policy, it measures the model's predictive disagreement (flow-matching loss) on a small set of successful target-domain demonstrations. High disagreement indicates the… _(→ WAM: World Action Models also train via flow-matching or diffusion objectives to predict future world states conditioned on actions. FlowEval's core insight—that the generative training objective itself can serve as a deployment-fit signal—transfers directly: one…)_ [abs](https://arxiv.org/abs/2611.11650) · [pdf](https://arxiv.org/pdf/2611.11650v1)
- **Efficient VLA Inference via Retrieval-Based Speculation and Hardware Acceleration** — Zora accelerates autoregressive VLA inference using a retrieval-augmented generation (RAG)-based draft model for speculative decoding, replacing costly neural draft models. It further optimizes verification via a kinematics-guided action-acceptance strategy and a KV-cache-sharing attention mechanism, alongside… _(→ WAM: World Action Models (WAMs) also rely on autoregressive generation for predicting future world states or action sequences, making inference latency a critical bottleneck for real-time planning and control. Zora's RAG-based speculative decoding can be directly…)_ [abs](https://arxiv.org/abs/2611.11098) · [pdf](https://arxiv.org/pdf/2611.11098v1)
- **Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation** — A diagnostic decomposition framework that separates robotic manipulation into three views—Mind (history-based cognitive reasoning), Act (precise physical execution), and Mind2Act (their composition through environmental feedback)—revealing that the primary failure mode is not in individual capabilities but in… _(→ WAM: This diagnostic framework directly applies to World Action Models by providing a structured methodology to pinpoint whether a WAM fails due to poor world state reasoning (Mind), imprecise action generation (Act), or inability to close the loop between…)_ [abs](https://arxiv.org/abs/2611.26444) · [pdf](https://arxiv.org/pdf/2611.26444v1)
- **LoongForge-Embodied: A Unified Framework for Training Heterogeneous Embodied Models** — A common abstraction layer that decouples model-specific implementations from shared training infrastructure, enabling heterogeneous embodied architectures (VLAs and WAMs) to transparently reuse a single suite of hardware-aware optimizations—including FP8-based communication for DDP/FSDP, memory management, data I/O… _(→ WAM: The abstraction layer lets WAMs plug their world-modeling architecture (e.g., video prediction, latent dynamics, action-conditioned generation) into the same optimized training stack without rewriting distributed or memory code. Concretely, a WAM's large…)_ [abs](https://arxiv.org/abs/2611.25460) · [pdf](https://arxiv.org/pdf/2611.25460v1) · [code](https://github.com/baidu-baige/LoongForge)
- **RefreshGrad: An Online Adaptive Data-sampling Method for Diffusion-based Visuomotor Learning** — RefreshGrad introduces an online adaptive data-sampling framework that periodically re-scores temporal windows of demonstration trajectories using five policy-native signals (rather than static offline curation or raw loss) and dynamically adjusts sampling weights during training. The core insight is that the… _(→ WAM: World Action Models train on massive action-conditioned trajectory data (video + action sequences) where temporal segments differ sharply in their value for learning world dynamics—e.g., contact-rich transitions, rare object interactions, or visually complex…)_ [abs](https://arxiv.org/abs/2611.25398) · [pdf](https://arxiv.org/pdf/2611.25398v1)
- **RoboAda: Adapting Frozen Robot Policies at Test Time to Physics They Cannot See** — RoboAda adapts frozen policies at test time to hidden physical shifts (e.g., changed mass, joint weakness, controller lag) without gradients, reward, or data from the changed system. The core mechanism is a self-supervised labeling loop: after each action chunk executes, an inverse-dynamics model of the nominal robot… _(→ WAM: World Action Models already contain a forward dynamics component that predicts next-state from state-action pairs, so the inverse-dynamics counterpart needed for RoboAda's free-labeling trick is either already available or trivially derivable. A WAM could use…)_ [abs](https://arxiv.org/abs/2611.30209) · [pdf](https://arxiv.org/pdf/2611.30209v1)
- **Physicl Scenes: An Artist-created 3D Dataset for Learning Perception and Action** — A large-scale, artist-curated dataset of 6,499 photorealistic 3D scenes with physically based materials, detailed geometry, and crucially object- and part-level semantic annotations, paired with a mobile manipulation benchmark that scores VLA models not only on task success but also on grasp location quality using… _(→ WAM: World Action Models must predict how actions alter scene state and reason about object affordances. The part-level annotations provide exactly the granularity needed for WAMs to learn action-conditioned part dynamics (e.g., how grasping a handle vs. a door…)_ [abs](https://arxiv.org/abs/2611.33137) · [pdf](https://arxiv.org/pdf/2611.33137v1)
- **A Failure-Driven Data Flywheel for Post-Training Vision-Language-Action Models** — A failure-driven data flywheel for post-training VLA models that closes the loop between scenario generation, evaluation, and data allocation. Target scenarios absent from real data are synthesized by inserting task-relevant entities into reconstructed real-world scenes. The model is evaluated against per-task… _(→ WAM: World Action Models must predict future world states conditioned on actions, and their weakest predictions typically occur in rare, safety-critical, or structurally complex scenarios that are underrepresented in real data. The failure-driven flywheel…)_ [abs](https://arxiv.org/abs/2611.34698) · [pdf](https://arxiv.org/pdf/2611.34698v1)
- **RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation** — RoboExpand is an agentic Real2Sim2Real data engine that expands a single real-robot demonstration into diverse trajectories and visual conditions through three coordinated components: (1) a reconstruction agent that replays recorded actions and uses contact/object-motion discrepancies as feedback to iteratively refine… _(→ WAM: The multi-view video transfer model is directly relevant to WAMs: it generates future observations conditioned on actions and states while maintaining temporal and semantic alignment—precisely the action-conditioned world-dynamics prediction that WAMs…)_ [abs](https://arxiv.org/abs/2611.36418) · [pdf](https://arxiv.org/pdf/2611.36418v1) · [code](https://github.com/RoboExpand/RoboExpand)
- **JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models** — A training-free visual pruning framework that exploits temporal continuity in robotic manipulation: LLM attention maps from the previous observation are used to predict patch- and token-level importance maps for the current observation via inter-observation visual matching, enabling joint pruning at both the visual… _(→ WAM: World Action Models generate or predict future world states from sequential visual observations and actions, so they share the same bottleneck of processing dense visual tokens across timesteps. JPT-Pruner's core insight—that attention relevance persists…)_ [abs](https://arxiv.org/abs/2612.05108) · [pdf](https://arxiv.org/pdf/2612.05108v1)
- **Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models** — A training-free token compression framework (PCP) that prunes visual tokens based on a physical consistency proxy—estimated via multi-order action-conditioned covariance between projected robot actions and visual tokens—rather than visual saliency or text-image alignment, ensuring retained tokens are relevant to… _(→ WAM: World Action Models must predict future world states conditioned on actions, so retaining visual tokens most relevant to physical dynamics is critical. PCP's action-conditioned covariance metric can be directly applied to WAM visual token compression: instead…)_ [abs](https://arxiv.org/abs/2612.06518) · [pdf](https://arxiv.org/pdf/2612.06518v1)
- **PhysicalHarm: Safety Testing of Foundation Models for Robotics** — The concept of 'lazy safety' in foundation models for robot control: models can recognize harmful requests but do not proactively check for harm unless explicitly prompted, making them vulnerable to implied or disguised harmful commands. The paper introduces a structured safety evaluation methodology with two distinct… _(→ WAM: World Action Models are explicitly identified as a target for this benchmark. The lazy safety finding directly transfers: WAMs that generate action sequences from world state predictions may similarly fail to proactively assess whether their predicted actions…)_ [abs](https://arxiv.org/abs/2612.10080) · [pdf](https://arxiv.org/pdf/2612.10080v1)

## 👥 Influential Authors & Groups
- **[Xi-Hui Liu](https://www.semanticscholar.org/author/2233227802)** (5 papers) — 研究视频世界模型中的记忆和动作表示，包括诊断内存故障、通过翻译动作转移技能、自适应上下文查询记忆、多智能体世界模型生成以及世界模型与动作模型的统一因果训练。
- **[Shuai Tian](https://www.semanticscholar.org/author/2345921369)** (5 papers) — Develops World Action Models (WAM) for robotic manipulation, integrating visual and tactile prediction with action forecasting, and extends to vision-language-action models with dual-frequency architectures and latent action representations for efficient…
- **[Yu-Peng Zheng](https://www.semanticscholar.org/author/2357068526)** (5 papers) — World action models for autonomous driving and contact-rich manipulation, focusing on failure-aware memory augmentation, visual-tactile prediction, latent action representations, and efficient future imagination.
- **[Randall Balestriero](https://www.semanticscholar.org/author/2378151189)** (5 papers) — Randall Balestriero's research focuses on improving world models for control through enhanced representation learning and dynamics, employing methods such as spectral alignment (SpecWM), symplectic Hamiltonian dynamics (LeHami), joint-embedding predictive…
- **[Jing Zhang](https://www.semanticscholar.org/author/2268783318)** (4 papers) — Research focuses on training and generalization of vision-language-action (VLA) models for robotics, including using dense embodied chain-of-thought supervision for cross-embodiment representation alignment, rethinking supervision target allocation in VLA…
- **[Ji-Wen Yu](https://www.semanticscholar.org/author/2116420946)** (4 papers) — Ji-Wen Yu's research focuses on diagnosing and improving memory failures in video world models, developing scalable multi-player video generation with hierarchical communication, and exploring the reciprocal benefits of unified causal training of world and…
- **[Wen-Chao Ding](https://www.semanticscholar.org/author/2325819492)** (4 papers) — World Action Models (WAM) for robot manipulation, focusing on joint-embedding prediction, force/tactile sensing, and latent action representations to improve success rates and efficiency in contact-rich tasks.
- **[Xin Zhang](https://www.semanticscholar.org/author/2333419153)** (4 papers) — Develops scalable world and world-action models using Mixture-of-Experts Diffusion Transformers, unifying heterogeneous action control (locomotion, manipulation, egocentric hand control) and improving interaction-aware training and one-step action generation.
- **[Kai-Peng Zhang](https://www.semanticscholar.org/author/2349384231)** (4 papers) — Research focuses on world modeling, including 3D world state dynamics, geometry rendering, appearance generation, open-ended interactive world generation, and multi-agent panoramic world modeling, as well as scaling world models via verifiable trajectory data…
- **[Zhi-Bo Chen](https://www.semanticscholar.org/author/2276445327)** (4 papers) — 该研究者主要研究世界模型在视频生成、交互感知和动作建模中的应用，包括通过自动回归视频重渲染实现4D世界导航、基于交互图的可扩展世界模型训练、分块阶梯流匹配的动作建模，以及从人类交互中学习失败动力学，以提升智能体的环境理解与泛化控制能力。
- **[Tao Zhang](https://www.semanticscholar.org/author/2505527007)** (4 papers) — 研究方向包括利用视觉-语言模型作为原生动作模型进行机器人操作，以及开发世界动作模型（WAM）结合记忆增强和原子运动推理来实现长时域、高可靠性的机器人操控。
- **[Qi Li](https://www.semanticscholar.org/author/2391049894)** (3 papers) — Qi Li's research focuses on robot manipulation and embodied AI, particularly improving action prediction and success in contact-rich tasks via tactile asymmetric attention, global-local alignment for bimanual manipulation, and scaling embodied foundation…
- **[Heng-Shuang Zhao](https://www.semanticscholar.org/author/2310758544)** (3 papers) — Developing world action models and unified embodied foundational models for robotic manipulation, focusing on tactile asymmetric attention to avoid tactile pollution, and streaming multimodal temporal modeling for vision-language-action models.
- **[Yang Li](https://www.semanticscholar.org/author/2371140693)** (3 papers) — Yang Li's WAM-related research focuses on vision-language-action (VLA) model training and supervision, including dense embodied chain-of-thought alignment, rethinking supervision targets such as latent-action and future-vision prediction, and…
- **[Xin-Yuan Song](https://www.semanticscholar.org/author/2384121658)** (3 papers) — The author's WAM-related work centers on world models for LLM agents, including grounded iterative language planning with parameterized world models to curb hallucination propagation, and the analysis and mitigation of rollout error in graph world models. It…
- **[Ze-Kun Cai](https://www.semanticscholar.org/author/48569716)** (3 papers) — Research on grounding iterative language planning with parameterized world models to reduce hallucination propagation in LLM agents, analyzing rollout errors in graph world models, and developing stable world-model correction for agent rollouts.
- **[Hai-Yang Sun](https://www.semanticscholar.org/author/2348805049)** (3 papers) — 利用视觉语言模型（VLMs）进行机器人操作和导航，专注于世界动作模型（World Action Models）的表示学习与动作空间接地，以实现零样本操作、统一策略和高效导航。
- **[Guang Chen](https://www.semanticscholar.org/author/2366092163)** (3 papers) — Guang Chen's WAM research focuses on world action models that unify video prediction with action/trajectory generation, including a mask-modulated Diffusion Transformer for autonomous driving (UNIVERSE) and a task-centric model for embodied navigation (SWAM)…
- **[Hang-Jun Ye](https://www.semanticscholar.org/author/2367554550)** (3 papers) — Research on World Action Models (WAMs) for autonomous driving and embodied navigation, focusing on unifying video prediction and trajectory generation via mask-modulated diffusion transformers (UNIVERSE), spatial-aware joint generation of observations and…
- **[Chen Zhao](https://www.semanticscholar.org/author/2279771742)** (3 papers) — Research focuses on vision-language-action (VLA) models for robotics, including cross-embodiment representation alignment via dense embodied chain-of-thought supervision, improving cross-task generalization in world action models with vision-to-action loss…
- **[Hai-Tao Shen](https://www.semanticscholar.org/author/2300995341)** (3 papers) — Research on Vision-Language-Action (VLA) models, focusing on supervision strategies for cross-embodiment learning, rethinking supervision targets in policy learning, and improving test-time verification through weighted proposals.
- **[Wen-Bo Ding](https://www.semanticscholar.org/author/2375173478)** (3 papers) — 从事世界-动作建模和视觉-语言-动作模型的研究，应用于导航、机器人操作和自主摄影等具身智能任务。
- **[Guo-Fa Li](https://www.semanticscholar.org/author/2272344125)** (3 papers) — Develops methods for maneuver hypothesis generation and trajectory refinement in end-to-end autonomous driving using world models, and reviews planning-oriented architectures.
- **[Hai-Ruo Liu](https://www.semanticscholar.org/author/2364015850)** (3 papers) — Research on contact-rich and dexterous manipulation, focusing on learning from demonstrations and play data, decoupling future prediction and response learning, and using adversarial learning and world models for policy transfer.
- **[Zhen-Yu Wu](https://www.semanticscholar.org/author/2257436035)** (3 papers) — Research on world-action models for robotic manipulation, focusing on disentangled video generation for efficient world modeling, closed-loop policy improvement from deployment rollouts, and real-robot reinforcement learning via world-model simulation.

## 📰 Embodied / Physical-AI News
- [Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) — _Hugging Face - Blog_
- [From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck) — _Hugging Face - Blog_
- [Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts) — _Hugging Face - Blog_
- [The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level](https://huggingface.co/blog/qwen4-harness-adapters) — _Hugging Face - Blog_
- [Boston Dynamics targets 2x speed improvement after Atlas pilot](https://www.therobotreport.com/boston-dynamics-targets-2x-speed-improvement-after-atlas-pilot/) — _The Robot Report_
- [Video Friday: All Terrain Quadruped Rocks Arms](https://spectrum.ieee.org/video-friday-quadruped-robot-arms) — _IEEE Spectrum_
- [Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) — _Hugging Face - Blog_
- [Mapping the AI Evaluation Ecosystem: Expertise, Access and Openness](https://huggingface.co/blog/mapping-evaluation-ecosystem) — _Hugging Face - Blog_
- [SmolSwarm: learning to collaborate through self-distillation](https://huggingface.co/blog/smolswarm) — _Hugging Face - Blog_
- [Adding segmentation and text-free pointing to vLLM for Molmo 3](https://huggingface.co/blog/allenai/molmo3-vllm) — _Hugging Face - Blog_
- [CreateMe wants to use robots to change how we make clothes, starting with T-shirts](https://www.therobotreport.com/createme-wants-to-use-robots-to-change-how-we-make-clothes-starting-with-t-shirts/) — _The Robot Report_
- [Intel’s VP of robotics on how physical AI can move from demos to deployments](https://www.therobotreport.com/intel-on-physical-ai-interview-with-nagesh-puppala/) — _The Robot Report_
- [How to win your first customers in robotics](https://www.therobotreport.com/how-to-win-your-first-customers-in-robotics/) — _The Robot Report_
- [The best of times, the worst of times: robotics investing in 2026](https://www.therobotreport.com/the-best-of-times-the-worst-of-times-robotics-investing-in-2026/) — _The Robot Report_
- [Inside Siemens’ humanoid robot tests with PIA Automation and AGIBOT](https://www.therobotreport.com/inside-siemens-humanoid-robot-tests-with-pia-automation-and-agibot/) — _The Robot Report_

---
_Generated by [Awesome-Embodied&MM](https://github.com/wzii/Awesome_Embodied_MM)._

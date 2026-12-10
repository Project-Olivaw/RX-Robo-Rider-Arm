# Related papers and projects

A reading list for taking this arm further. Every link was opened when the entry was added.
**Read first** marks the four to start with.

## How does a learned policy drive this arm?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| **Read first** | Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware.* RSS, 2023. [link](https://arxiv.org/abs/2304.13705) | ACT, the first policy to train in the README's "Train a policy" step: why it predicts chunks of actions, and how much data its tasks needed on cheap arms. |
| **Read first** | Francesco Capuano, Caroline Pascal, Adil Zouitine, Thomas Wolf, Michel Aractingi. *Robot Learning: A Tutorial.* arXiv, 2025. [link](https://arxiv.org/abs/2510.12403) | A tutorial by the LeRobot team that walks from classical control to imitation learning and generalist policies with the same library this repo installs. |
| | Cheng Chi, Zhenjia Xu, Siyuan Feng, Eric Cousineau, Yilun Du, Benjamin Burchfiel, Russ Tedrake, Shuran Song. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion.* RSS, 2023. [link](https://arxiv.org/abs/2303.04137) | The main alternative to ACT in LeRobot, better at demonstrations that solve the task in more than one way. |
| **Read first** | Mustafa Shukor, Dana Aubakirova, Francesco Capuano, et al. *SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics.* arXiv, 2025. [link](https://arxiv.org/abs/2506.01844) | A small language-conditioned policy pretrained on community data from arms like this one, the direct route to the README's plan of picking named objects. |
| | Kevin Black, Noah Brown, Danny Driess, et al. *π0: A Vision-Language-Action Flow Model for General Robot Control.* RSS, 2025. [link](https://arxiv.org/abs/2410.24164) | The larger generalist model that SmolVLA follows in design, for when a bigger GPU is available. |
| | Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, et al. *OpenVLA: An Open-Source Vision-Language-Action Model.* CoRL, 2024. [link](https://arxiv.org/abs/2406.09246) | An open generalist policy with a documented fine-tuning recipe, a point of comparison for cost against benefit. |

## What makes a set of demonstrations good enough to learn from?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| **Read first** | Ajay Mandlekar, Danfei Xu, Josiah Wong, et al. *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation.* CoRL, 2021. [link](https://arxiv.org/abs/2108.03298) | A study of how demonstrator quality, dataset size and evaluation choices change the result, to read before recording the first dataset in step G. |
| | Suneel Belkhale, Yuchen Cui, Dorsa Sadigh. *Data Quality in Imitation Learning.* arXiv, 2023. [link](https://arxiv.org/abs/2306.02437) | A definition of data quality in terms of consistent actions and varied states, which turns "record good episodes" into something checkable. |
| | Stéphane Ross, Geoffrey J. Gordon, J. Andrew Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning.* AISTATS, 2011. [link](https://arxiv.org/abs/1011.0686) | DAgger, the explanation of why a cloned policy drifts and why corrections recorded during its own runs fix it. |

## How do leader and follower arms compare with other ways of collecting data?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| | Philipp Wu, Yide Shentu, Zhongke Yi, Xingyu Lin, Pieter Abbeel. *GELLO: A General, Low-Cost, and Intuitive Teleoperation Framework for Robot Manipulators.* arXiv, 2023. [link](https://arxiv.org/abs/2309.13037) | Evidence that a kinematic replica as leader beats other cheap teleoperation devices, the design principle of the SO-100 leader. |
| | ALOHA 2 Team, Jorge Aldaco, Travis Armstrong, et al. *ALOHA 2: An Enhanced Low-Cost Hardware for Bimanual Teleoperation.* arXiv, 2024. [link](https://arxiv.org/abs/2405.02292) | Hardware fixes found after long use of a leader and follower rig (grippers, gravity compensation, camera mounts), a list of upgrades worth copying. |
| | Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation.* arXiv, 2024. [link](https://arxiv.org/abs/2401.02117) | Arms on a moving base and training together with existing static data, the reference for the roadmap's mobile manipulator. |
| | Cheng Chi, Zhenjia Xu, Chuer Pan, et al. *Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots.* RSS, 2024. [link](https://arxiv.org/abs/2402.10329) | Collecting demonstrations with a handheld gripper and no robot, a way to gather data away from the bench. |

## Open-source projects and datasets

| Project | What to read in it |
| --- | --- |
| [LeRobot](https://github.com/huggingface/lerobot) and its [SO-100 guide](https://huggingface.co/docs/lerobot/so100) | The library and the current assembly, motor setup and calibration steps; commands change between releases, so check them against the version installed. |
| [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) | The upstream arm design: CAD, bill of materials and print settings. |
| [low_cost_robot](https://github.com/AlexanderKoch-Koch/low_cost_robot) | Alexander Koch's leader and follower arms, the design the SO-100 grew out of. |
| [smolvla_base](https://huggingface.co/lerobot/smolvla_base) | The pretrained SmolVLA checkpoint to fine-tune on this arm's data. |
| [Open X-Embodiment](https://arxiv.org/abs/2310.08864) | The pooled multi-robot dataset behind most generalist policies, and the reason data formats and camera naming matter. |
| [DROID](https://arxiv.org/abs/2403.12945) | A large manipulation dataset collected in many scenes, with a protocol for varying scene, lighting and viewpoint worth copying. |
| [BridgeData V2](https://arxiv.org/abs/2308.12952) | A dataset recorded on low-cost arms with language labels, close to what this arm can produce. |
| [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) | A home mobile robot built from the same arms. |
| [Waveshare ST3215 servo wiki](https://www.waveshare.com/wiki/ST3215_Servo) | Registers and protocol of the Feetech bus servos, for when a motor will not configure. |

## Where this could go next

- **Cameras and a first language-conditioned policy.** Add the wrist and overhead cameras, record a small pick-and-place dataset following Mandlekar et al. and Belkhale et al., and fine-tune SmolVLA from `smolvla_base`.
- **ACT against Diffusion Policy on one task.** Train both on the same episodes and compare, using Zhao et al. and Chi et al. to explain the difference.
- **Hardware upgrades from ALOHA 2 and GELLO.** Review grippers, leader ergonomics and camera mounts against those papers.
- **Put the arm on a base.** Mobile ALOHA and XLeRobot are the references for the mobile manipulator project.

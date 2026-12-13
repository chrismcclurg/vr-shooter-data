# VR Shooter Data

This repository contains the dataset associated with a virtual reality study in which human participants role-played as school shooters in a simulated school environment. The study was designed to support empirical modeling of attacker movement, decision-making, and responses to robot-based intervention strategies.

![Environment](https://github.com/chrismcclurg/VR-Shooter-Data/blob/main/visual/iso.png)

## IJCAI-ECAI 2026 Open Science Materials

This repository contains the data described in the paper “Studying the Effects of Robot Distraction on School Shooter Behavior Using Virtual Reality” by C. A. McClurg and A. R. Wagner, published in the Proceedings of the IJCAI-ECAI 2026 Special Track on Human-Centred Artificial Intelligence: Multidisciplinary Contours and Challenges of Next-Generation AI Research and Applications.

Special Track Call: https://2026.ijcai.org/ijcai-ecai-2026-call-for-papers-human-centred-ai/

Pre-registered hypotheses: https://osf.io/hxfjq/

Supplementary material is available [here](supplementary/IJCAI26_robotsDistract_supplemental.pdf).

## Overview

Evaluating interventions for school shootings is ethically and practically difficult. Real-world experimentation is infeasible, and retrospective incident reports often lack the high-resolution behavioral data needed to model within-event movement and decision-making.

To address this gap, this study used immersive virtual reality to collect spatial, temporal, and behavioral data from participants acting in a controlled adversarial role-play scenario. Participants navigated a simulated school environment while responding to different intervention conditions, including robot-based interventions intended to affect attention, movement, and firing behavior.

The resulting dataset supports research on:

- Human behavior modeling in high-risk, adversarial scenarios
- Shooter movement prediction
- Virtual reality as a data collection method for rare or unethical-to-observe events
- Simulation-based evaluation of school security interventions
- Human-robot interaction in emergency response contexts

## Dataset

Each run is a folder of CSV files (shooter, people, doors and, in the robot study, robots) under
`data/trajectories/`, indexed by `data/trajectories/runs.csv`. The repository holds 210 participant runs from four studies,
the Parkland reconstruction, maps of four schools, timelines of five real shootings and the pedestrian
tracks used as a modeling baseline.
See [data/README.md](data/README.md) for the layout and column definitions.

Code that analyzes this data:

- [vr-shooter-lstm](https://github.com/chrismcclurg/vr-shooter-lstm): trajectory prediction
- [vr-shooter-hri](https://github.com/chrismcclurg/vr-shooter-hri): robot intervention study
- [vr-shooter-des](https://github.com/chrismcclurg/vr-shooter-des): discrete-event simulation

## Publications and Citation

This dataset accompanies the following paper: [Studying the Effects of Robot Distraction on School Shooter Behavior Using Virtual Reality](https://doi.org/10.24963/ijcai.2026/851)

### Primary Dataset Citation

If you use this dataset, please cite:

> C. A. McClurg and A. R. Wagner, “Studying the Effects of Robot Distraction on School Shooter Behavior Using Virtual Reality,” in *Proceedings of the Thirty-Fifth International Joint Conference on Artificial Intelligence (IJCAI-ECAI 2026)*, pp. 7658–7666, 2026. [10.24963/ijcai.2026/851](https://doi.org/10.24963/ijcai.2026/851)

### Related Publications

This dataset and study are part of a broader line of work on using virtual reality and simulation to model school shooter behavior and evaluate intervention strategies:

> C. A. McClurg and A. R. Wagner, “Using Virtual Reality to Simulate and Study the Movements of School Shooters,” in *Proc. 2025 Annu. Modeling Simulation Conf. (ANNSIM’25)*, Madrid, Spain, May 2025. [IEEE Xplore](https://ieeexplore.ieee.org/document/11118908/)

> C. A. McClurg and A. R. Wagner, “Developing Shooter Movement Models from Virtual Reality Simulation,” *SIMULATION: Transactions of the Society for Modeling and Simulation International*, vol. 102, no. 11, pp. 755–778, 2026. [10.1177/00375497261451740](https://doi.org/10.1177/00375497261451740)

## Responsible Use

This dataset concerns a sensitive topic: school shootings and the evaluation of interventions intended to reduce harm. The data were collected in a controlled virtual environment using human subjects acting in a role-play capacity. The participant data do not represent real attacker data; `data/incidents/` is separate and describes real events.

Researchers using this dataset should avoid interpretations that overstate ecological validity or imply that VR behavior perfectly reproduces real-world violence. The data are best interpreted as behavior elicited under a specific VR role-play protocol, not as direct observations of real-world attackers.

Appropriate uses include:

- Reproducing analyses from the associated paper
- Developing or evaluating movement prediction models
- Studying behavior in immersive virtual environments
- Testing simulation methods for intervention evaluation
- Comparing VR-elicited behavior with other behavioral modeling approaches

Inappropriate uses include:

- Treating the data as direct evidence of real attacker intent
- Using the data to optimize harmful behavior
- Presenting the dataset as a complete representation of school shooting dynamics

For modeling purposes, we recommend:

1. Preserving the distinction between participant behavior and real-world incident behavior
2. Accounting for experimental condition when analyzing trajectories or outcomes
3. Validating models against held-out participant data before simulation use
4. Being cautious when generalizing beyond the study environment
5. Clearly documenting any preprocessing or filtering steps

## License

Copyright (c) 2025 Chris McClurg. The data and associated materials in this repository are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). You may share and adapt them for any purpose, including commercially, as long as you give credit, link to the license and say if you made changes. To give credit, cite the primary dataset citation above and link to this repository. The full terms are in [LICENSE](LICENSE).

## Contact

For questions about the dataset, paper, or study design, please contact the repository authors.

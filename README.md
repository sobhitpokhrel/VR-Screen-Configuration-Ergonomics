# Effect of Screen Configuration on Neck Muscle Activity, Range of Motion, and Simulator Sickness in Virtual Reality


## Overview
This MS graduate project investigated how different screen configurations in a
Virtual Reality (VR) office environment affect neck muscle activity, neck range
of motion, and simulator sickness symptoms during common office tasks.

Twelve participants completed VR copy–paste and drag–drop tasks under three
screen configurations:
- **Single screen**
- **Double screen**
- **Primary–Secondary screen**

## Study Design
- **Design:** Within-subject (repeated-measures)
- **Participants:** 12
- **Within-subject factors:**
  - **Screen (3 levels):** Single, Double, Primary_Secondary
  - **Task (2 levels):** Copypaste, Dragdrop
- **Total conditions per participant:** 6
- **Measurements:**
  - Neck range of motion (lateral rotation, flexion, rotation; 10th/50th/90th percentiles)
  - Derived ROM ranges
  - Neck muscle activity (EMG percentiles of SCM and upper trapezius)
  - Simulator Sickness Questionnaire (SSQ, post–pre)

## Statistical Analysis
Statistical analyses were conducted using **R** and **IBM SPSS**.

- Assumption checks (normality and sphericity)
- Two-way repeated-measures ANOVA (Screen × Task)
- Post-hoc pairwise comparisons with multiple-comparison correction

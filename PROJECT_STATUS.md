# Project Status

[Korean](./PROJECT_STATUS_KO.md) · [Back to README](./README.md)

**Last updated:** August 30, 2026

> This page summarizes what I can share about my research. It does not include internal experiment schedules, review records, or early results.

## Status at a Glance

| Area | Status | What This Means |
|---|---|---|
| **ISEF 2022 attention monitoring project** | **Completed** | I finished my student software project and presented it at ISEF in 2022. |
| **Public research portfolio** | **Preparing the first release** | I am preparing the README and public research documents. |
| **Current driver drowsiness research** | **Ongoing** | I am working on the study design, analysis, and research paper. |
| **Main study scope** | **Defined** | I plan to study drowsiness forecasting using facial and body signals from DROZY. |
| **Supporting dataset** | **Limited role defined** | I use YawDD only to check how well visual features hold up across different datasets. |
| **Final experimental results** | **Not public** | Numbers should not be treated as final measured results unless they are clearly identified and cleared for release. |
| **Source code and model files** | **Not public** | I will decide whether to share them after reviewing research, publication, licensing, privacy, and patent concerns. |
| **Real-vehicle, clinical, and safety testing** | **Not completed** | My current work does not support claims that the system is ready to use or proven safe. |
| **U.S. provisional patent application** | **Filed; not a granted patent** | I do not share confidential patent claims or detailed technical designs here. |

## What I Am Studying Now

My current question is whether changes in facial behavior and body signals can help predict an increase in driver drowsiness. I also want to study how much the model can trust each signal and how uncertain its predictions may be.

| Part of the Study | What I Plan to Examine | What I Can Say Now |
|---|---|---|
| **Main study** | Forecasting with visual and physiological signals (body measurements) from DROZY | The research is ongoing. No final results cleared for release are public. |
| **Supporting study** | A **Cross-dataset Visual Robustness Check (CVRC)** using YawDD. This checks whether visual features remain useful across different recordings. | YawDD can answer limited questions about visual signals. It does not test forecasting with body signals. |
| **Evaluation** | Keeping participants separate across training and testing; preparing data using training data only; checking forecasts, confidence, and performance under changing conditions | I share the testing principles, not unverified results. |
| **Edge computing** | A controlled **benchmark**, or test of computing performance, to explore whether the model could run on a local device | This is a limited test of computing needs, not a test in a real vehicle. |

**Training data** is the information a model learns from. **Test data** is separate information used to check how well it works on people it has not learned from. I make sure that no person's data appears in both the training data and the final test data.

These are the roles of each part of my research. They do not mean that every analysis is finished or that the model has met its goals.

## Research I Have Set Aside for Now

The following work is outside my current main study:

- Using audio to predict drowsiness or make decisions
- Collecting data and testing the model in real vehicles
- Testing **thermal stress** (how heat affects a device) and **thermal throttling** (when a device slows down to control its temperature)
- Measuring performance during long periods of use inside a vehicle
- Passing decisions to a physical vehicle-control system
- Taking action to avoid a collision
- Clinical testing or future-facing safety studies that follow people over time

I may study these areas later. I do not present them as completed work.

## What I Share in This Repository

### Materials Included or Being Prepared for the First Release

- Project overviews in English and Korean
- My research journey from the ISEF project to my current study
- A general overview of my driver drowsiness research
- Learning notes about statistics and differences between people
- My public testing principles
- Explanations of the research scope and limits

### Materials I Am Not Sharing at This Stage

- Original DROZY or YawDD data
- Images or recordings that could identify participants, except personal project materials I have chosen to share
- Full research code, saved training states (**checkpoints**), or trained models
- Exact **hyperparameters** (settings chosen before training), decision cutoffs, participant group assignments, or random seeds used to repeat experiments
- Internal settings, file paths, checking tools, review records, or detailed research logs
- Unfinished experiment procedures or procedures not cleared for release
- Early, temporary, or unsupported performance numbers

## When I Will Share Results

A research goal is not the same as a result. A target, a rule for judging performance, a number calculated from other information, and a measured result are different kinds of evidence. I want to keep them separate.

I will add numerical results only when all of these conditions are met:

1. I have completed the relevant analysis.
2. I can clearly explain where the data came from and what was measured.
3. The results have passed the necessary evidence review.
4. I can explain the limits of the results accurately.
5. Sharing them is appropriate under publication, privacy, licensing, and intellectual property requirements.

## Possible Future Updates

As the research moves forward, I may add:

- Updates to the research overview
- Summaries of methods cleared for public release, without confidential technical details
- Tables, figures, and result summaries supported by evidence
- Educational examples or public code after a separate release review

I have not set release dates for these materials. I will keep them private until the evidence and permission to share are clear.

## What This Research Does Not Prove

This repository records my research journey and ongoing experiments. It does **not** show that the system can diagnose a medical condition, prevent accidents, operate safely on real roads, or be used as a finished product. It also does not prove that a personalized model works for everyone.

For more detail, see [Research Scope and Limitations](./docs/05_scope_and_limitations.md) and [Evaluation Principles](./docs/04_evaluation_principles.md).

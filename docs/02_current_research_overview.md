# Current Research Overview

## Research Question

> Can changes in facial behavior and body signals help me predict increasing driver drowsiness? How can I account for differences between people, sensor errors, and uncertain predictions?

In my ISEF 2022 project, I built a program that used facial movements to estimate students' attention and sleepiness during online classes. While testing it, I noticed that the same facial signs could look different from person to person. Camera position and recording conditions also affected the measurements. An ISEF judge asked whether the idea could help bus drivers and whether I had considered a patent.

That question gave me a new direction. In 2024, I began exploring driver drowsiness research. I wanted to know whether a system could **forecast** drowsiness, meaning predict a later change, instead of only **detecting** signs that are already present. An earlier warning might give a driver more time to respond. Whether it could reduce accidents still needs to be tested.

I now study how visual signals, such as eye and facial movements, and **physiological signals**, or measurements from the body, change over time. I also ask how much I can trust a model's prediction.

## From Detection to Forecasting

My first program looked for visible signs of a person's current state. For example, it used eye closure and facial movement. My current research asks whether changes in visual and body signals over time are related to a later drowsiness-related state [1]–[3].

I learned that one source of information may work better for some people or recording conditions than others. I therefore consider both differences between people and **uncertainty**, which means how unsure a model is about its prediction.

This public document explains my research question, data, testing principles, and limits. It does **not** reveal the model's detailed design, how signals are combined, its exact settings, or its decision rules.

## Current Research Scope

**Research topic:** *Uncertainty-Aware Vision–Physiological Forecasting of Driver Drowsiness*

My main dataset is the **ULg Multimodality Drowsiness Database (DROZY)** [1]. It contains several kinds of recordings that can be studied together, including visual and physiological information. I use it to investigate whether these signals can help forecast changes in drowsiness.

I separate data by participant. **Training data** are the examples a model learns from. **Evaluation data** are separate examples used to check how it performs. I make sure that no person's data appear in both groups. This gives me a better way to examine **generalization**, or whether a method may work for people it did not learn from [6].

I use **A Yawning Detection Dataset (YawDD)** [4] for a smaller, separate question. It helps me check whether visual signs behave similarly in recordings from another dataset. I do not use YawDD to validate physiological signals or the full forecasting approach. Its role is a **cross-dataset visual robustness check**, meaning a limited test of how well visual features hold up across different datasets.

## Research Design and Evaluation Principles

I do not want to judge a model only by a high performance score. I also want to know whether that score is reliable. My evaluation plan follows these principles:

- **Keep participants separate.** The same person's data must not appear in both training and evaluation [6].
- **Prevent information leakage.** I set data preparation rules using training data only. Information from evaluation participants must not influence those rules.
- **Check prediction confidence.** I study **calibration**, which asks whether a model's stated confidence matches how often its predictions are correct [7].
- **Test different cutoff values.** A **threshold** is a value used to make a decision, such as when to give an alert. I examine whether conclusions change when thresholds change. This is one form of **sensitivity analysis**.
- **Check weaker signals.** I examine how results change when a sensor provides less reliable information.
- **Study each signal source.** I examine visual and physiological information separately, as well as their possible combined value.
- **Keep computing tests separate from driving tests.** Measuring how efficiently a model runs does not show that it is safe in a real vehicle.
- **Separate goals from results.** A target I set before testing is not a result I have already measured.

These are principles guiding my work. They are not a claim that every test has been completed.

## Statistics and Personalization

My ISEF project showed me why a single rule may not work for everyone. People have different **baselines**, or usual measurement levels. Their eye movements and body signals may also change by different amounts [2], [3], [6].

This raised two questions for me. How much do measurements differ between people? And how much does one person's measurement change from their own usual level?

I use participant-based evaluation and statistical tests to study these differences. I have **not** shown that a fully **personalized model**, one adjusted to each person, is effective. That remains a possible direction for future research.

Statistics has changed how I think about my work. It helps me decide not just what a result says, but how much evidence I need before I can trust it.

## Why I Consider the Computing Environment

A driver monitoring system may not always have a stable internet connection. I therefore consider whether the model could run on a local device instead of depending fully on an online server. This is called **edge computing** [8].

Any planned tests of speed or computing needs would take place in a controlled setting. They would not show that the system is ready for use in a real vehicle.

## Research Scope and Limitations

I want readers to understand what my data can and cannot show.

- **Limited participants:** DROZY includes a limited number of people. Results may not apply to a larger population [1].
- **Indirect visual signs:** Eye and facial movements may be related to drowsiness, but they do not measure it directly. Appearance and camera conditions can affect them [1], [2], [4].
- **Sensor noise:** Physiological signals can contain unwanted changes caused by movement or recording conditions [5].
- **Different datasets:** DROZY and YawDD differ in sensors, labels, participants, and recording settings. Their results cannot be treated as equivalent [1], [4].
- **Limited YawDD role:** YawDD is used only to check selected visual features. It does not validate the complete visual-and-physiological forecasting approach.
- **No real-world safety proof:** Tests using recorded data or controlled computing setups cannot establish medical validity, accident prevention, or safety on real roads.
- **Careful public reporting:** I will share final results only after checking the evidence and reviewing what the findings can support.

## Current Research Status

This research is ongoing. This repository explains how my questions developed, what data I study, and how I plan to evaluate the results.

I have not published final performance numbers here. Before sharing them, I need to check the analyses and explain their limits. I also plan to wait until the related manuscript has been submitted to a journal before releasing unfinished research results. A future public release is not guaranteed.

## U.S. Provisional Patent Application

I have filed a **U.S. provisional patent application**, an initial filing that can establish an early filing date for the invention described in it. It covers some ideas connected to the broader direction of this research. A **non-provisional application**, which can be examined for a patent, is being prepared.

A patent application is not a granted patent. This public overview does not reveal confidential technical details or patent claims.

## References

[1] Q. Massoz, T. Langohr, C. François, and J. G. Verly, “The ULg Multimodality Drowsiness Database (called DROZY) and examples of use,” in *Proc. 2016 IEEE Winter Conf. Appl. Comput. Vis. (WACV)*, Lake Placid, NY, USA, 2016, pp. 1–7, doi: 10.1109/WACV.2016.7477715.

[2] R. Schleicher, N. Galley, S. Briest, and L. Galley, “Blinks and saccades as indicators of fatigue in sleepiness warnings: Looking tired?” *Ergonomics*, vol. 51, no. 7, pp. 982–1010, 2008, doi: 10.1080/00140130701817062.

[3] Task Force of the European Society of Cardiology and the North American Society of Pacing and Electrophysiology, “Heart rate variability: Standards of measurement, physiological interpretation and clinical use,” *Circulation*, vol. 93, no. 5, pp. 1043–1065, 1996, doi: 10.1161/01.CIR.93.5.1043.

[4] S. Abtahi, M. Omidyeganeh, S. Shirmohammadi, and B. Hariri, “YawDD: A yawning detection dataset,” in *Proc. ACM Multimedia Syst. Conf. (MMSys)*, Singapore, 2014, pp. 24–28, doi: 10.1145/2557642.2563678.

[5] U. Satija, B. Ramkumar, and M. S. Manikandan, “Automated ECG Noise Detection and Classification System for Unsupervised Healthcare Monitoring,” *IEEE Journal of Biomedical and Health Informatics*, vol. 22, no. 3, pp. 722–732, 2018, doi: 10.1109/JBHI.2017.2686436.

[6] N. R. Pal, C.-Y. Chuang, L.-W. Ko, C.-F. Chao, T.-P. Jung, S.-F. Liang, and C.-T. Lin, “EEG-based subject- and session-independent drowsiness detection: An unsupervised approach,” *EURASIP J. Adv. Signal Process.*, vol. 2008, Art. no. 519480, 2008, doi: 10.1155/2008/519480.

[7] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, “On calibration of modern neural networks,” in *Proc. 34th Int. Conf. Mach. Learn. (ICML)*, 2017, pp. 1321–1330.

[8] W. Shi, J. Cao, Q. Zhang, Y. Li, and L. Xu, “Edge computing: Vision and challenges,” *IEEE Internet Things J.*, vol. 3, no. 5, pp. 637–646, 2016, doi: 10.1109/JIOT.2016.2579198.

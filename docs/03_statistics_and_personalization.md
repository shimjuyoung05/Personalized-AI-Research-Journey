# Statistics and Personalization

## Why One Rule Did Not Work for Everyone

> How can I account for differences between people instead of judging everyone by one fixed rule?

In my ISEF 2022 project, I used a camera to look for signs of lost attention or sleepiness during online classes. I used dlib to track **facial landmarks**, or points on the face, and the Gaze Tracking library to examine blinking.

At first, I expected the same rules to work for different students. But I found that eye shape and normal eye opening differed from person to person. Camera distance, lighting, and glasses could also change the measurements [1]–[5]. A **threshold**, or cutoff value used to make a decision, could therefore give different results for different people.

I first saw this as a problem with my code. Later, I began asking a different question: how can I separate differences **between people** from changes **within one person** [6]? I also wanted to know whether a method would work for someone whose data it had never seen [7]. These questions led me to statistics.

## Two Kinds of Differences

| Type | What I Want to Know |
|---|---|
| **Between-person differences** | How do people's usual measurements differ? |
| **Within-person changes** | How does a person's current measurement differ from their own usual pattern? |

People naturally have different eye shapes and levels of eye opening. A single eye-opening cutoff may therefore label someone with naturally smaller eyes as sleepy even when they are not [1]–[3], [8]. I learned that comparing a person with their own usual pattern may be more useful than looking only at eye size.

The same issue appears in body signals. **Physiological signals** are measurements from the body, such as heart activity. **Heart rate variability (HRV)** measures changes in the time between heartbeats. HRV can change with sleep, fatigue, exercise, and recovery [9]–[11]. It can also differ between people [12], [13].

A person's **baseline** is their usual range of measurements. I want to study both the difference between a current value and that baseline, and how baselines differ across people. Neither type of difference should be confused with the other [6].

## Why Baselines Matter

I no longer think **personalization** simply means giving each person a different cutoff. A useful baseline must be defined from appropriate data. I also need to know whether it stays stable and whether decisions change when I choose a slightly different cutoff [1], [14].

These questions guide my work:

- What data should I use to define a person's usual state?
- How far has a new measurement moved from that baseline?
- Does a small change in the cutoff change the decision?
- What happens when the camera or body sensor provides poor data?
- Can the method work for a person who was not part of training?

My current research considers baselines or values chosen from **validation data**, which are separate data used to choose model settings before the final test. It does not assume that one eye-opening or HRV cutoff works for everyone. I am studying how these choices affect the results, not claiming that a fully personalized system has already been proven.

## Testing New People Without Data Leakage

A model can appear more accurate than it really is if it sees the same person's data during both training and testing [7], [16]. **Training data** are the examples a model learns from. **Test data** are held aside to check how it works on new examples. **Data leakage** happens when information that should be unavailable during training influences the model or its evaluation [17].

To reduce this risk, my evaluation plan follows these rules:

- I separate participants before dividing recordings into shorter analysis windows.
- I make sure no person's data appear in both training and final testing.
- I calculate **normalization** settings, which put measurements on a comparable scale, using training data only [17].
- I choose cutoffs and confidence-adjustment methods without using final test results [17], [18].
- I check how much the results change when cutoffs change.

This helps me study **generalization**, or whether a method can work for new people [7], [16]. It also taught me that personalization and generalization are different goals. A baseline may help describe one person, but it does not prove the method will work for someone else.

My current focus is testing on separate participants. Adapting a model using a small amount of data from a new person remains a question for future research.

## How Much Can I Trust a Prediction?

I used to focus mainly on whether a prediction was right. Now I also ask whether the model knows when it may be wrong.

**Calibration** checks whether a model's reported confidence matches how often it is correct [19]. For example, among many predictions made with 80% confidence, about 80% should be correct if the confidence is well calibrated. A model may otherwise be too confident or too cautious.

**Uncertainty** means how unsure the model is about a prediction. It can increase when the video is dark, a face is blocked, or a body signal is noisy or missing [20]. It can also increase when the model sees an unfamiliar person or situation [20], [21].

My research examines whether visual and physiological signals can be treated differently when their quality changes. **Adaptive gating** is a planned method for changing how much influence each signal has based on its estimated reliability. When one signal is weak, the model is designed to rely less on it. When both signals are weak, I want the system to avoid treating its prediction as certain. This is a research goal, not proof of safe driving performance.

I plan to examine calibration using **reliability diagrams**, which compare reported confidence with actual outcomes, and **Expected Calibration Error (ECE)**, a summary of the gap between them [19]. I also want to test whether higher uncertainty is linked to larger prediction errors [21]. These are evaluation plans, not established findings.

## Sensitivity and Robustness

A good result may depend on one carefully chosen cutoff. **Sensitivity analysis** means checking how results change when that choice changes [22]. I want to know whether a conclusion still holds when a cutoff moves slightly.

**Robustness** means how well a model continues to work when conditions change [23]. My research plan includes controlled tests such as:

- removing the visual signal [24],
- removing the physiological signal [24],
- making video images darker [23],
- adding defined noise to **electrocardiogram (ECG)** signals, which record the heart's electrical activity [25], and
- reducing the quality of both types of signals at once [24], [26].

I plan to examine prediction errors, uncertainty, and how the model responds to weaker signals. These tests cannot reproduce every situation on a real road. Darkened videos and added ECG noise are controlled changes. They do not establish real-world driving safety.

## From Shared Patterns to Individual Differences

My first project used one set of rules for everyone. My current research asks whether a model can learn shared patterns while still accounting for people's different baselines [1], [6], [13], [14].

```text
Learn patterns from data across people
          ↓
Consider differences in each person's usual measurements
          ↓
Study changes from those usual measurements
          ↓
Forecast a later state using visual and body signals
          ↓
Examine uncertainty in the signals and prediction
```

**Forecasting** means using earlier measurements to predict a later state. It differs from **detection**, which identifies signs already present.

For HRV, I am interested in how current measurements differ from an earlier baseline. I also need to keep changes within a person separate from differences between people [6], [13]. My current study considers these questions but does not implement or validate a fully personalized model.

Two methods may be useful later. **Partial pooling** combines information across people with information about one person to estimate individual values [27]. **Online personalization** updates a model as new information from the same person becomes available [28]. Both are outside my current research scope.

## How Statistics Changed My Thinking

| What I Thought Earlier | What I Ask Now |
|---|---|
| One cutoff may work for everyone | How do people's baselines differ? |
| More video windows mean more evidence | How many different people are represented? |
| High accuracy is enough | Does the model's confidence match its results? |
| Good results on clean data are enough | What happens when signals are missing or noisy? |
| Personalization means one cutoff per person | How was each baseline chosen, and does that choice matter? |

I once thought my main task was to build a program that worked. Now I know that the way I divide data, choose cutoffs, and measure uncertainty can change what a result means.

Programming helps me build and test an idea. Statistics helps me decide what the evidence supports. It also helps me explain what I still do not know.

## Questions I Want to Explore Next

I want to learn methods that combine patterns across many people with limited information from one person. I hope to apply them to **computer vision**, which uses software to understand images, and eventually to **physical AI**, or AI systems that interact with people and the physical world. For now, these are directions I want to explore, not results of my current study.

---

## REFERENCES

[1] J. Jo, S. J. Lee, K. R. Park, I.-J. Kim, and J. Kim, “Detecting driver drowsiness using feature-level fusion and user-specific classification,” *Expert Syst. Appl.*, vol. 41, no. 4, pp. 1139–1152, Mar. 2014, doi: 10.1016/j.eswa.2013.07.108.

[2] C. Dewi, R.-C. Chen, C.-W. Chang, S.-H. Wu, X. Jiang, and H. Yu, “Eye aspect ratio for real-time drowsiness detection to improve driver safety,” *Electronics*, vol. 11, no. 19, Art. no. 3183, Oct. 2022, doi: 10.3390/electronics11193183.

[3] A. Celecia, K. Figueiredo, M. Vellasco, and R. González, “A portable fuzzy driver drowsiness estimation system,” *Sensors*, vol. 20, no. 15, Art. no. 4093, Jul. 2020, doi: 10.3390/s20154093.

[4] T. Abe, “PERCLOS-based technologies for detecting drowsiness: Current evidence and future directions,” *Sleep Adv.*, vol. 4, no. 1, Art. no. zpad006, Jan. 2023, doi: 10.1093/sleepadvances/zpad006.

[5] E. Noyes and R. Jenkins, “Camera-to-subject distance affects face configuration and perceived identity,” *Cognition*, vol. 165, pp. 97–104, Aug. 2017, doi: 10.1016/j.cognition.2017.05.012.

[6] P. J. Curran and D. J. Bauer, “The disaggregation of within-person and between-person effects in longitudinal models of change,” *Annu. Rev. Psychol.*, vol. 62, pp. 583–619, Jan. 2011, doi: 10.1146/annurev.psych.093008.100356.

[7] I. H. López-Nava, S. García-Pérez, and M. D. Rodríguez, “Subject-independent multimodal drowsiness detection using behavioral and physiological features,” *Biomed. Signal Process. Control*, vol. 123, pt. A, Art. no. 110507, Sep. 2026, doi: 10.1016/j.bspc.2026.110507.

[8] T. Zambrano, L. Arias, E. Haro, V. Santos, and M. Trujillo-Guerrero, “Driver monitoring system using computer vision for real-time detection of fatigue, distraction and emotion via facial landmarks and deep learning,” *Sensors*, vol. 26, no. 3, Art. no. 889, Jan. 2026, doi: 10.3390/s26030889.

[9] N. Bourdillon, F. Jeanneret, M. Nilchian, P. Albertoni, P. Ha, and G. P. Millet, “Sleep deprivation deteriorates heart rate variability and photoplethysmography,” *Front. Neurosci.*, vol. 15, Art. no. 642548, Apr. 2021, doi: 10.3389/fnins.2021.642548.

[10] Á. Csathó, D. Van der Linden, and A. Matuz, “Change in heart rate variability with increasing time-on-task as a marker for mental fatigue: A systematic review,” *Biol. Psychol.*, vol. 185, Art. no. 108727, Jan. 2024, doi: 10.1016/j.biopsycho.2023.108727.

[11] T. Myllymäki, H. Rusko, H. Syväoja, T. Juuti, M.-L. Kinnunen, and H. Kyröläinen, “Effects of exercise intensity and duration on nocturnal heart rate variability and sleep quality,” *Eur. J. Appl. Physiol.*, vol. 112, no. 3, pp. 801–809, Mar. 2012, doi: 10.1007/s00421-011-2034-9.

[12] J. S. Addleman, N. S. Lackey, J. A. DeBlauw, and A. G. Hajduczok, “Heart rate variability applications in strength and conditioning: A narrative review,” *J. Funct. Morphol. Kinesiol.*, vol. 9, no. 2, Art. no. 93, May 2024, doi: 10.3390/jfmk9020093.

[13] M. D. Stephenson, A. G. Thompson, J. J. Merrigan, J. D. Stone, and J. A. Hagen, “Applying heart rate variability to monitor health and performance in tactical personnel: A narrative review,” *Int. J. Environ. Res. Public Health*, vol. 18, no. 15, Art. no. 8143, Jul. 2021, doi: 10.3390/ijerph18158143.

[14] S. Uhlig, A. Meylan, and U. Rudolph, “Reliability of short-term measurements of heart rate variability: Findings from a longitudinal study,” *Biol. Psychol.*, vol. 154, Art. no. 107905, Jul. 2020, doi: 10.1016/j.biopsycho.2020.107905.

[15] J. Wang, W. Li, Z. Wang, S. Ayas, B. Donmez, D. He, and K. Wu, “DrowsyDG-Phys: Generalizable driver drowsiness estimation in conditional automated vehicles using physiological signals,” *Accid. Anal. Prev.*, vol. 228, Art. no. 108407, 2026, doi: 10.1016/j.aap.2026.108407.

[16] S. Saeb, L. Lonini, A. Jayaraman, D. C. Mohr, and K. P. Kording, “The need to approximate the use-case in clinical machine learning,” *GigaScience*, vol. 6, no. 5, pp. 1–9, 2017, doi: 10.1093/gigascience/gix019.

[17] S. Kapoor and A. Narayanan, “Leakage and the reproducibility crisis in machine-learning-based science,” *Patterns*, vol. 4, no. 9, Art. no. 100804, 2023, doi: 10.1016/j.patter.2023.100804.

[18] S. Varma and R. Simon, “Bias in error estimation when using cross-validation for model selection,” *BMC Bioinformatics*, vol. 7, Art. no. 91, 2006, doi: 10.1186/1471-2105-7-91.

[19] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, “On calibration of modern neural networks,” in *Proc. 34th Int. Conf. Mach. Learn. (ICML)*, 2017, pp. 1321–1330.

[20] A. Kendall and Y. Gal, “What uncertainties do we need in Bayesian deep learning for computer vision?” in *Adv. Neural Inf. Process. Syst.*, vol. 30, 2017, pp. 5574–5584.

[21] Y. Ovadia, E. Fertig, J. Ren, Z. Nado, D. Sculley, S. Nowozin, J. Dillon, B. Lakshminarayanan, and J. Snoek, “Can you trust your model’s uncertainty? Evaluating predictive uncertainty under dataset shift,” in *Adv. Neural Inf. Process. Syst.*, vol. 32, 2019, pp. 13991–14002.

[22] C. Ferri, J. Hernández-Orallo, and P. Flach, “Setting decision thresholds when operating conditions are uncertain,” *Data Min. Knowl. Discov.*, vol. 33, pp. 805–847, 2019, doi: 10.1007/s10618-019-00613-7.

[23] D. Hendrycks and T. Dietterich, “Benchmarking neural network robustness to common corruptions and perturbations,” in *Proc. Int. Conf. Learn. Represent. (ICLR)*, 2019.

[24] N. Neverova, C. Wolf, G. W. Taylor, and F. Nebout, “ModDrop: Adaptive multi-modal gesture recognition,” *IEEE Trans. Pattern Anal. Mach. Intell.*, vol. 38, no. 8, pp. 1692–1706, Aug. 2016, doi: 10.1109/TPAMI.2015.2461544.

[25] P. Boulanger, “From motion artifacts to clinical insight: Multi-modal deep learning for robust arrhythmia screening in ambulatory ECG monitoring,” *Sensors*, vol. 26, no. 4, Art. no. 1135, Feb. 2026, doi: 10.3390/s26041135.

[26] J. Wang, Y. Si, A. Li, Z. Wang, T. Xu, and H. Hu, “MUSE: Multimodal uncertainty-based self-driven evolution for robust physiological-signal-based driver fatigue detection,” in *Proc. AAAI Conf. Artif. Intell.*, vol. 40, no. 2, pp. 1141–1149, 2026, doi: 10.1609/aaai.v40i2.37085.

[27] A. Gelman and I. Pardoe, “Bayesian measures of explained variance and pooling in multilevel (hierarchical) models,” *Technometrics*, vol. 48, no. 2, pp. 241–251, May 2006, doi: 10.1198/004017005000000517.

[28] I. Malenica, R. V. Phillips, A. Chambaz, A. E. Hubbard, R. Pirracchio, and M. J. van der Laan, “Personalized online ensemble machine learning with applications for dynamic data streams,” *Stat. Med.*, vol. 42, no. 7, pp. 1013–1044, Mar. 2023, doi: 10.1002/sim.9655.

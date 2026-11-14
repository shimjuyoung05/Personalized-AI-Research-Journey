# Evaluation Principles

## Purpose

In my ISEF 2022 project, I learned that building a working program is not the same as proving that its results are reliable. I now ask whether my research method can work for people it has not seen before. I also want to know whether the tests are fair and whether the model's confidence can be trusted [1], [2].

This document explains how I plan to evaluate my current research. It shares the main testing principles, not the model's detailed design, exact settings, or private procedures.

## 1. Test the Model on Different People

Recordings from the same person can look very similar. If I use that person's recordings for both training and final testing, the results may look better than they really are [1].

**Training data** are examples the model learns from. **Test data** are separate examples used to check how well it works. I divide the data by participant. **No person's data appears in both the training group and the final test group.** This helps me study whether the method may work for new people [1], [3].

## 2. Keep Test Data Out of Model Development

I must not use final test data to make decisions while building the model. For example, **normalization** means adjusting measurements to a common scale. I calculate the values needed for this step from training data, not from the final test group [2].

I also keep final test data out of **model selection** (choosing a model) and **parameter tuning** (adjusting its settings). Otherwise, information from the test group could influence the model before the final test. This problem is called **data leakage** [2].

## 3. Match Each Question to the Right Test

One score cannot answer every research question. I choose the evidence based on what I want to learn.

| My question | What I plan to examine |
|---|---|
| Can the method work for people who were not used in training? | Results from separate participants [1], [3] |
| Can it predict a later change in drowsiness? | **Forecasting** (predicting a future state) and errors over time |
| Can I trust the model's confidence? | **Calibration** (whether stated confidence matches actual outcomes) and prediction error [4] |
| What happens when the input becomes less reliable? | Changes in performance and **uncertainty** (how unsure a prediction is) |
| Do visual patterns appear in a different dataset? | Limited checks using another dataset [5], [6] |
| Could the method run with limited computing resources? | Speed and resource use in a controlled computing test |

A controlled computing test cannot show that the system is safe or effective in a real vehicle.

## 4. Check Confidence, Not Just Accuracy

A model can be accurate on average and still be too confident about some predictions [4]. I therefore want to examine calibration as well as accuracy.

For example, if a model reports 80% confidence for many predictions, I can check whether about 80% are correct. If the numbers do not match, its confidence may be misleading. I also examine whether confidence changes appropriately when the available information becomes less reliable [4].

These tests help me interpret predictions. They do not prove that the system can prevent accidents or operate safely on roads.

## 5. See Whether Small Choices Change the Result

A result may depend on the settings used in an analysis. I do not want to trust a finding only because it looks strong under one set of choices [2].

I use **sensitivity analysis**, which means checking whether a conclusion changes when reasonable settings change. One example is a **threshold**, or the cutoff value used to make a decision. I do not assume that one threshold works for every person or recording environment.

## 6. Test Changes in Input Quality

My current research considers visual information, such as facial behavior, and **physiological signals**, or measurements from the body. Each source can become less reliable.

I plan to examine how prediction quality and confidence change when input quality becomes worse under controlled conditions. This can help me understand the model's limits.

I do not share the exact test conditions or settings here. After submitting the research paper to a journal, I plan to review what I can share while protecting the related **intellectual property** (rights connected to inventions and original work).

## 7. Be Careful When Comparing Datasets

I use **DROZY** as the main dataset for studying visual and physiological signals [5]. I use **YawDD** only for a limited check of visual behavior in a different set of recordings [6]. This is a **cross-dataset check**, meaning I examine a related question using data collected in another setting.

YawDD cannot show whether the physiological part of my method works. It also cannot validate the full forecasting approach, personalized effects, medical usefulness, or safety in real vehicles. I will draw conclusions only from questions each dataset can support [5], [6].

## 8. Compare Results Using the Right Statistical Units

Many video frames from one person do not count as many independent people [1]. I choose **evaluation units**, or the groups of observations used for comparison, to match the study design. When I compare methods on the same participants, I need statistical tests that account for that connection.

I also consider **effect size** (how large a difference is) and **uncertainty intervals** (ranges showing how uncertain an estimate is), when appropriate [7]. A **significance test** helps assess whether a pattern may be explained by chance under a stated statistical model. It does not tell me whether a difference matters in practice.

When I test several ideas at once, I also consider **multiple comparisons**, because running many tests can increase the chance of misleading findings [8].

## 9. Separate Plans from Findings

I want readers to know what I plan to test and what the evidence actually shows.

| Type of information | How I describe it |
|---|---|
| Research goal | A question or target I plan to study |
| Observed result | A finding I report only after checking its evidence and limits |
| Derived value | A number calculated from other measurements, not measured directly |
| Work outside the current study | A possible future direction, not a proven result |

A planned goal is not an achieved result. Early calculations are not final findings.

## What These Principles Cannot Prove

Even careful evaluation cannot, by itself, prove that the system is medically valid, prevents accidents, works safely in real vehicles, or is ready for public use.

I have also not shown that a fully personalized model is effective. My current work examines how differences between people affect results and how those results should be interpreted. Stronger claims would need more data and separate tests in real settings.

## What I Can Share Now

This research is still in progress. For now, I share my research questions, testing principles, and limits.

I will consider publishing final performance numbers and conclusions only after checking the evidence, confirming the results, submitting the paper to a journal, and reviewing what can be disclosed. I do not currently share exact thresholds, **hyperparameters** (settings chosen before training), private file paths, detailed experimental settings, or unfinished procedures.

## References

[1] E. Chaibub Neto, A. Pratap, T. M. Perumal, M. Tummalacherla, P. Snyder, B. M. Bot, A. D. Trister, S. H. Friend, L. Mangravite, and L. Omberg, “Detecting the impact of subject characteristics on machine learning-based diagnostic applications,” *npj Digit. Med.*, vol. 2, Art. no. 99, 2019, doi: 10.1038/s41746-019-0178-x.

[2] A. Vabalas, E. Gowen, E. Poliakoff, and A. J. Casson, “Machine learning algorithm validation with a limited sample size,” *PLoS One*, vol. 14, no. 11, Art. no. e0224365, 2019, doi: 10.1371/journal.pone.0224365.

[3] N. R. Pal, C.-Y. Chuang, L.-W. Ko, C.-F. Chao, T.-P. Jung, S.-F. Liang, and C.-T. Lin, “EEG-based subject- and session-independent drowsiness detection: An unsupervised approach,” *EURASIP J. Adv. Signal Process.*, vol. 2008, Art. no. 519480, 2008, doi: 10.1155/2008/519480.

[4] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, “On calibration of modern neural networks,” in *Proc. 34th Int. Conf. Mach. Learn. (ICML)*, 2017, pp. 1321–1330.

[5] Q. Massoz, T. Langohr, C. François, and J. G. Verly, “The ULg Multimodality Drowsiness Database (called DROZY) and examples of use,” in *Proc. 2016 IEEE Winter Conf. Appl. Comput. Vis. (WACV)*, Lake Placid, NY, USA, 2016, pp. 1–7, doi: 10.1109/WACV.2016.7477715.

[6] S. Abtahi, M. Omidyeganeh, S. Shirmohammadi, and B. Hariri, “YawDD: A yawning detection dataset,” in *Proc. ACM Multimedia Syst. Conf. (MMSys)*, Singapore, 2014, pp. 24–28, doi: 10.1145/2557642.2563678.

[7] S. Greenland, S. J. Senn, K. J. Rothman, J. B. Carlin, C. Poole, S. N. Goodman, and D. G. Altman, “Statistical tests, P values, confidence intervals, and power: A guide to misinterpretations,” *Eur. J. Epidemiol.*, vol. 31, no. 4, pp. 337–350, 2016, doi: 10.1007/s10654-016-0149-3.

[8] M. E. Glickman, S. R. Rao, and M. R. Schultz, “False discovery rate control is a recommended alternative to Bonferroni-type adjustments in health studies,” *J. Clin. Epidemiol.*, vol. 67, no. 8, pp. 850–857, 2014, doi: 10.1016/j.jclinepi.2014.03.012.

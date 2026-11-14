[01_research_journey.md](https://github.com/user-attachments/files/34844377/01_research_journey.md)
# Research Journey

## The Problem I Noticed

> Could a program study faces through a camera and recognize signs that students were losing focus or becoming sleepy during online classes?

During the COVID-19 pandemic, I noticed that students sometimes lost focus or became sleepy during online classes. I wanted to build a program that could recognize visible signs of these changes and give students and teachers useful information in real time.

At first, I saw this mainly as a programming problem. I wanted to study faces through a camera, save measurements, and connect the results to a website and alerts.

## The Program I Built for ISEF 2022

I presented my project, **“Program Development to Check Students' Concentration During Online Class,”** at the 2022 International Science and Engineering Fair (ISEF).

![ISEF 2022 Quad Chart](../assets/images/ISEF%202022%20Quad%20Chart.jpg)

My program used a laptop webcam and Python tools to study facial behavior. It used **computer vision**, which means using software to examine images. I connected several parts:

- **Facial landmarks:** I used OpenCV to process images and dlib to locate 68 points on a face. These points helped the program track facial features.
- **Facial movement:** I measured movement near Point 27 in dlib's 68-point face map, between the eyebrows.
- **Eye behavior:** I used the Gaze Tracking library to study eye movements and blinking.
- **Sound alerts:** The program played an alert when its rules repeatedly identified signs associated with drowsiness.
- **Web dashboard:** I used Flask to build the website, SQLite to store data, and Highcharts to show graphs. A REST interface let different parts of the program exchange information. The dashboard showed student identifiers, average scores, and changes over time.

The program on the student's computer processed webcam images and sent estimated scores to a server. The server saved the scores and displayed summaries and graphs.

I learned how to connect image analysis, decision rules, data storage, and a website into one working program. But making the program work was only the first step. I still needed to understand whether its judgments were reliable.

## Limitations I Found

### 1. One Rule Did Not Work the Same Way for Everyone

I used eye opening and repeated blinking to make judgments about possible drowsiness. During testing, I noticed that people had different eye shapes and different normal levels of eye opening.

A fixed **threshold**, or cutoff value used to make a decision, could give different results for different people. This made me question whether one rule could work reliably for everyone.

### 2. I Could Not Test Enough People

While preparing for ISEF, I received feedback suggesting that I test the program with more than ten people. I understood why this mattered. A program that works in a few cases may not work the same way for new people.

COVID-19 made it difficult to gather participants in person. I also had schoolwork and a limited time before submission. I could not fully address this concern.

Later, I realized that I needed more than a working demonstration. I needed enough data and statistical evidence to support any claim about how the program might work for other people.

## How Feedback Changed My Question

At ISEF, I explained my project and answered questions about its design. One judge asked whether the idea might also help bus drivers and whether I had considered a patent.

The question made me think beyond online classrooms. Drowsiness could have more serious effects when someone is driving. I began to wonder whether a program could do more than recognize signs that were already visible.

I wanted to study whether changes linked to drowsiness could be predicted earlier. I also learned that feedback was not the end of a project. It could reveal a new question that needed better evidence.

## From Detection to Forecasting

My ISEF program focused on **detection**: identifying signs that were already present. My current research focuses on **forecasting**: using changes over time to estimate what may happen next.

I am studying whether facial behavior and **physiological signals**, or measurements from the body such as heart-related activity, can help forecast increasing driver drowsiness. An earlier warning might give a driver more time to respond. However, I have not shown that my research system prevents accidents.

```text
Notice a problem during online classes
          ↓
Build a camera-based monitoring program
          ↓
Find limits in fixed rules and small tests
          ↓
Ask how people differ and how reliable predictions are
          ↓
Study forecasts of increasing driver drowsiness
using facial and body signals
```

Facial and body signals may provide different information about a person's state. I am studying whether a model can reduce its reliance on a signal when that signal becomes less reliable.

I also study **uncertainty**, which means how unsure a model is about its prediction. I want to know whether the model can show when the evidence is weak instead of giving every prediction the same level of confidence.

My main research dataset is **DROZY**, which contains recordings used to study drowsiness with different types of signals. I use **YawDD** only for a separate **Cross-dataset Visual Robustness Check (CVRC)**. This check asks whether visual features remain useful in recordings from another dataset. YawDD does not provide evidence for physiological forecasting in my study.

## Why Statistics Became Central

At first, I thought differences in the program's results were mainly coding problems. As I learned more, I saw that they were also statistical questions.

People have different **baselines**, or usual measurements. For example, two people may normally open their eyes to different degrees. One person's measurements can also change over time. I need to tell the difference between changes within one person and differences between people.

Statistics helps me ask whether a result is supported by enough evidence. It also helps me test whether a method that works for one group can work for people the model has never seen before.

These questions shape how I plan and evaluate my research:

- **Separate participants:** I make sure that no person's data appears in both the training data and the final test data. **Training data** is what the model learns from. **Test data** is held aside to check how it works on new people.
- **Prevent information leakage:** I set data-processing rules using training data only. **Information leakage** happens when information from a test set influences the model before its final evaluation.
- **Keep tasks separate:** I distinguish detecting a current state from forecasting a future change.
- **Check confidence:** I study whether the model's stated confidence matches how often its predictions are correct. This is called **calibration**.
- **Test changing conditions:** I examine how results may change when cutoff values or sensor quality change.
- **Separate goals from findings:** I do not present a planned target as a result I have already measured.

These are principles for my current research. They do not mean that every planned test has been completed.

## How My Research Process Changed

| When I Started | What I Focus on Now |
|---|---|
| Notice a problem and build a program | Turn the problem into a question I can test |
| Check whether the program runs | Ask whether results may also apply to new people |
| Use one fixed rule | Consider each person's usual measurements and changes over time |
| Treat feedback as a final judgment | Use feedback to improve my questions and research plan |
| Show scores and alerts | Explain what the scores may mean and what they cannot prove |
| Finish one project | Use its limits to guide my next study |

I used to focus on whether I could build a solution. Now I also ask why it works in some cases, why it may fail in others, and what the evidence actually supports.

## Current Evidence and Limits

I completed the ISEF 2022 program as a student software project. My research on forecasting driver drowsiness is still in progress. I have also filed a U.S. **provisional patent application**, an early filing that can establish a filing date for the invention described in it. A patent application is not a granted patent.

My current research does not yet prove that the system works safely in real vehicles or prevents accidents. This document explains how my research questions have changed. I will keep my conclusions within what the available evidence can support.

## Next Documents

- [Current Research Overview](./02_current_research_overview.md)
- [Statistics and Personalization](./03_statistics_and_personalization.md)
- [Evaluation Principles](./04_evaluation_principles.md)
- [Scope and Limitations](./05_scope_and_limitations.md)

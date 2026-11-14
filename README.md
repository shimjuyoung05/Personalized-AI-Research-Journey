# Personalized-AI-Research-Journey
My research journey from an ISEF 2022 attention-monitoring project to ongoing research on driver drowsiness forecasting using AI and statistics.

> How my ISEF 2022 project led me to study early driver drowsiness forecasting

***Keyword:** `Computer Vision` · `Statistics` · `Physiological Signals` · `Time-Series Forecasting` · `Uncertainty` · `Personalized AI`*

<br>

## About This Repository

I started this research journey in high school. During online classes, I noticed that students sometimes lost focus or became sleepy. I wanted to see whether a computer could recognize signs of these changes through a camera. I built an attention and drowsiness monitoring program and presented it at ISEF 2022.

The program worked as a software project, but it also raised questions I could not answer. People's eyes have different shapes, and camera distance can change the measurements. I learned that one fixed rule may not work equally well for everyone. I also did not have enough participants to show that the program would work for people outside my tests.

These limits changed how I thought about AI. I began asking not only whether I could build a program, but also whether I could trust its decisions for different people.

During ISEF judging, one judge asked whether my idea could help bus drivers and whether I had considered a patent. That question stayed with me. In 2024, I began exploring how my earlier work might lead to research on driver drowsiness.

I now study whether changes in facial behavior and body signals can help forecast increasing drowsiness before it becomes severe. My goal is to understand what the data can support, including when a model's prediction is uncertain. This research direction is also reflected in a U.S. provisional patent application, an early filing that establishes a filing date. I am preparing a non-provisional application, which is examined for a possible patent grant. No patent has been granted.

This repository shares my research journey and the questions guiding my work. It does not include private technical details or results that have not been fully checked.

## Research Journey at a Glance

| Stage | My Question | What I Learned or Changed |
|---|---|---|
| **ISEF 2022** | Can a camera help identify signs of lost attention or drowsiness during online classes? | I built a real-time monitoring program. |
| **After ISEF** | Why do the same rules give different measurements for different people? | I recognized the limits of facial cues, fixed rules, and small tests. |
| **Current research** | Can facial and body signals help predict increasing driver drowsiness while showing uncertainty? | I moved from detecting a current state toward testing forecasts of future changes. |

## Starting Point: ISEF 2022

![ISEF 2022 Quad Chart](./assets/images/ISEF%202022%20Quad%20Chart.jpg)

During the COVID-19 pandemic, many students attended classes online. I noticed that it could be hard to stay focused in front of a screen. I wanted to build a tool that could recognize visible signs of lost attention or sleepiness.

I used **computer vision**, which means using software to study images from a camera. My program used OpenCV for image processing and dlib to track points on the face. I measured movement near Point 27 (counting from 0) in dlib's 68-point face map, at the top of the nose between the eyebrows. I also examined eye movements and blinking with the Gaze Tracking library. For the web dashboard, I used Flask to build the web application, SQLite to store data, and Highcharts to display charts. A REST interface allowed different parts of the program to exchange data and send alerts.

Building the program taught me how to connect different software tools into one working system. Testing it taught me something more important. A measurement that works for one person may not work the same way for another. Eye shape and camera position can change the values. I also learned that a working program is not the same as a scientifically validated model.

During judging, a judge asked whether the idea could help bus drivers. This gave me a new question: could a system that looks for signs of sleepiness also help study drowsiness in drivers?

As I read more research, I learned that blinking, head movement, and other facial behaviors are **indirect signs**. They may be related to attention or drowsiness, but they do not measure either state directly. This made me more careful about what a model's output really means.

## How My Research Question Changed

At first, I wanted to detect signs of a person's current state. Now I want to study **forecasting**, or predicting future values from data collected over time. I ask whether changes in facial and body signals over time can help predict a possible future state. An earlier warning might give a driver more time to respond, but that benefit still needs to be tested.

```text
Problem I noticed during online classes
          ↓
Camera-based monitoring program
          ↓
Limits of fixed rules and small tests
          ↓
Questions about individual differences and uncertainty
          ↓
Research on forecasting driver drowsiness
using facial and physiological signals
```

My approach to testing has changed too. I separate **training data** (data the model learns from) from **final test data** (new data used to check how well it works). I make sure that no person's data appears in both groups. I also ask whether a model's confidence matches how often it is correct, and what happens when a sensor gives poor-quality data.

## Current Research Direction

**Working title:** *Vision–Physiological Adaptive Gating Framework for Uncertainty-Aware Edge Forecasting of Driver Drowsiness*

Here, **edge forecasting** means making predictions on a local device, rather than depending entirely on a remote server.

I am studying a model that uses two kinds of information. **Visual signals** come from facial behavior. **Physiological signals** come from the body, such as changes in heart activity. The model is designed to estimate how reliable each source is before combining them to forecast drowsiness risk.

This process uses **adaptive gating**, a method that changes how much weight the model gives each signal based on its estimated reliability. It also considers **uncertainty**, meaning how unsure the model is about a prediction. When the available evidence is weak, the planned system uses a cautious fallback response instead of treating a low-confidence prediction as certain.

```text
Facial behavior + body signals
          ↓
Estimate how reliable each signal is
          ↓
Forecast possible increases in drowsiness
          ↓
Use a cautious response when confidence is low
```

These are research methods and design goals, not claims that the system has already been proven to prevent accidents.

### What the Current Research Can Test

| Area | How I Use It |
|---|---|
| **DROZY (ULg Multimodality Drowsiness Database)** | A dataset from the University of Liège (ULg) that records several types of signals. It is the main dataset for studying forecasts using visual and physiological signals. |
| **YawDD (Yawning Detection Dataset)** | A separate dataset for checking whether visual features remain useful with different recordings. I call this a **Cross-dataset Visual Robustness Check (CVRC)**. It does not test physiological forecasting. |
| **Testing with separate participants** | I make sure that no person's data appears in both the training data and the final test data. This helps me examine how a model may work for people it has not seen before. |
| **Confidence and reliability** | I examine **calibration** (whether predicted confidence matches actual correctness) and how the model responds when signals are missing or unreliable. |
| **Controlled edge benchmark** | I plan to use a **benchmark** (a standard test of speed and memory use) in a controlled computing setup. This will test local computing performance, not operation in a real vehicle. |
| **Future extensions** | Audio, real-vehicle tests, high-temperature tests inside a vehicle, tests of performance loss from device overheating, and physical vehicle-control functions are outside the current main study. |

This table describes my research plan and its limits. It does not report final experimental results.

## Why Statistics Matters to Me

My first project made me question the idea of using one rule for everyone. People have different normal measurements, or **baselines**. Even one person's measurements can change over time. I wanted to understand how to tell these differences apart.

Statistics helps me ask two questions. How much do measurements differ **between people**? And how much does one person's current measurement differ **from their own usual pattern**?

It also helps me judge the strength of my evidence. For example, thousands of video frames from one person do not give the same evidence as tests involving thousands of different people. I need to test whether a model works for new participants, not just for recordings similar to the ones it learned from.

I am still studying how individual baselines and uncertainty can be used in AI. I see this as a possible path toward **personalized AI**, which means systems that take differences between people into account. My current research does not yet prove that a fully personalized system works.

## How My Approach Has Changed

| When I Started | What I Focus on Now |
|---|---|
| Look for visible signs of a current state | Study changes that may predict a future state |
| Mainly use camera images | Study camera images together with body signals |
| Try one fixed decision rule | Consider each person's baseline and changing measurements |
| Produce a score or alert | Also examine how uncertain the prediction is |
| Check whether the program runs | Test whether its results can be trusted on new participants |
| Set a performance goal | Keep goals separate from results I have actually measured |

## How I Plan to Evaluate the Research

I want my conclusions to match the evidence. To do that, I follow these principles:

- **Separate participants:** Split people into training, **validation** (data used to adjust the model before the final test), and test groups. Then divide their recordings into shorter **time windows** (short, equal-length segments of a recording).
- **Avoid information leakage:** Learn data-processing settings from training data only. Do not let information from the final test group influence the model.
- **Keep final tests independent:** Do not use artificial (synthetic) data as validation or final test evidence.
- **Separate detection from forecasting:** Finding a current state is different from predicting a future change.
- **Check confidence:** Study calibration and uncertainty, not only prediction accuracy.
- **Test different conditions:** Examine how results change with **decision thresholds** (cutoff scores for giving an alert) or lower-quality sensor data.
- **Respect dataset limits:** Use each dataset only for the questions it can reasonably answer.
- **Report results carefully:** Share measured findings only when their supporting evidence and limits are clear.

## Repository Guide

| Document | What It Covers |
|---|---|
| [`01_research_journey.md`](./docs/01_research_journey.md) | My first project, feedback from ISEF, and the questions that followed |
| [`02_current_research_overview.md`](./docs/02_current_research_overview.md) | An overview of my current driver drowsiness forecasting research |
| [`03_statistics_and_personalization.md`](./docs/03_statistics_and_personalization.md) | Individual differences, baselines, and why statistics matters |
| [`04_evaluation_principles.md`](./docs/04_evaluation_principles.md) | How I plan to test the model and judge the evidence |
| [`05_scope_and_limitations.md`](./docs/05_scope_and_limitations.md) | What the research covers, what remains untested, and future work |

## Data, Code, and Results

I do not share the raw DROZY or YawDD datasets, identifiable face recordings, or other private participant data here. Anyone who wants to use these datasets must follow the rules set by their original providers.

For now, I also do not share the full source code, exact model settings, internal experiment files, trained model files, detailed logs, unfinished procedures, or results that are not yet ready to share. I plan to consider releasing code or results after they have been checked, finalized, and the related manuscript has been submitted. A future release is not guaranteed.

## Current Status and Limits

- **ISEF 2022 software project:** Completed
- **Driver drowsiness forecasting research:** Ongoing
- **Final experimental results in this repository:** Not yet public
- **Full validation of personalized AI:** Not completed
- **Real-vehicle, clinical, or safety validation:** Not completed

Any future results will need to be understood in the context of the participants, datasets, signals, and devices used in the tests. Results from controlled experiments would not, by themselves, prove that the system works safely on real roads.

My broader research direction is included in a U.S. provisional patent application. I am preparing a non-provisional application for patent examination. No patent has been granted. This repository does not disclose unpublished patent claims or detailed technical specifications.

I may use AI tools to organize documents, improve English, and check consistency. I remain responsible for my research questions, scientific choices, interpretation of evidence, and final approval.

## What I Hope to Learn

I started by trying to solve a problem I could see during online classes. Building a program helped me understand what software can do. Finding its limits showed me why I need statistics and stronger tests.

```text
Notice a problem
   ↓
Build and test an idea
   ↓
Find what the first approach cannot explain
   ↓
Ask new questions using statistics
   ↓
Test those questions and report only what the evidence supports
```

I want to keep developing AI systems that account for differences between people. Just as importantly, I want to learn when their predictions can be trusted and when they cannot.

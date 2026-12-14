---
layout: course
title: Signals and Systems
description: A fourth-semester core course (PCECT402) on continuous- and discrete-time signals and systems — LTI systems and convolution, Fourier series and transforms, Laplace and Z transforms, sampling, and transform-domain analysis of LTI systems.
instructor: Ameenudeen P E
year: 2027
term: January - April
location: Department of ECE, College of Engineering Trivandrum
time: As per class timetable
course_id: signals-and-systems
---

## Course Overview

Signals and Systems (PCECT402) is a core fourth-semester course for the Electronics and Communication Engineering programme. It develops an understanding of continuous-time and discrete-time signals and systems in the time and frequency domains, and the analysis of LTI systems using the Fourier, Laplace and Z transforms. The full syllabus is available as a [PDF]({{ '/assets/pdf/signals-and-systems-syllabus.pdf' | relative_url }}).

**Course Objectives**

1. To provide sufficient understanding of different types of signals and systems in time and frequency domain.
2. To analyze LTI systems in time and frequency domain using different transforms.

**Course Outcomes**

- **CO1** — Classify continuous and discrete time signals and systems based on their properties and perform basic operations on signals. _(K2)_
- **CO2** — Determine the stability and causality of LTI systems using convolution operations. _(K3)_
- **CO3** — Analyze signals in frequency domain using various transforms and examine their properties. _(K3)_
- **CO4** — Interpret the use of various transforms to analyze continuous and discrete time LTI systems. _(K3)_

## Course Structure

- Course code: PCECT402
- Teaching hours (L:T:P:R): 3:1:0:0
- Credits: 4
- Course type: Theory
- Prerequisites: Mathematics for Electrical and Physical Sciences (GYMAT101, GYMAT201)
- Evaluation: 40 marks Continuous Internal Evaluation (CIE) + 60 marks End Semester Examination (ESE)
- ESE duration: 2 hours 30 minutes

## Syllabus

**Module 1 — Introduction to Signals and Systems (11 hours)**

Continuous-time and discrete-time signals — elementary signals, classification of signals, basic signal operations. Continuous-time and discrete-time systems — representation and classification (memory, causal, stable, linear, time-invariant, invertible). Convolution integral and convolution sum operations. Continuous-time and discrete-time LTI systems — stability and causality of LTI systems.

**Module 2 — Frequency Domain Representation of Continuous-Time Signals (11 hours)**

Continuous-time Fourier series — exponential Fourier series representation of periodic signals. Continuous-time Fourier transform — convergence and Gibbs phenomenon, Fourier transform of standard signals, properties of the continuous-time Fourier transform, inverse transform. Bilateral Laplace transform, concept of ROC, relation of the Laplace transform to the Fourier transform.

**Module 3 — Sampling and Frequency Domain Representation of Discrete-Time Signals (11 hours)**

Conversion of a continuous-time signal to a discrete-time signal, sampling theorem for low-pass signals, Nyquist criterion, aliasing. Discrete-time Fourier series for discrete periodic signals. Discrete-time Fourier transform (DTFT) — convergence condition, DTFT of standard signals, properties of the DTFT, inverse transform. Z transform — ROC, properties (proof not needed), inverse transform, relation between the DTFT and the Z transform.

**Module 4 — Analysis of LTI Systems Using Transforms (11 hours)**

Concept of the transfer function — frequency response, magnitude response and phase response. Analysis of continuous-time LTI systems using Laplace and Fourier transforms. Analysis of discrete-time LTI systems using the DTFT and Z transforms, stability and causality using the Z transform.

## Lecture Plan (36 Hours)

{% assign ss = '/assets/pdf/signals-and-systems' | relative_url %}

Slides are linked against each lecture. Where several lectures share one deck, the link opens at the page where that lecture starts. Tutorials, with worked solutions, are placed after the lectures they cover.

### Module 1 — Introduction to Signals and Systems

| Lecture        | Topic                                                                                              | Materials                                                                        |
| -------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Lecture-1      | Introduction to signals and systems; continuous-time and discrete-time signals; elementary signals | [Slides]({{ss}}/lecture-01.pdf)                                                  |
| Lecture-2      | Classification of signals — periodic/aperiodic, even/odd, energy/power, deterministic/random       | [Slides]({{ss}}/lecture-02.pdf)                                                  |
| Lecture-3      | Basic signal operations — time shifting, scaling, reversal, amplitude operations                   | [Slides]({{ss}}/lecture-03.pdf)                                                  |
| **Tutorial-1** | Classification of signals, elementary signals and operations (Lectures 1–3)                        | [Questions]({{ss}}/tutorial-1.pdf), [Solutions]({{ss}}/tutorial-1-solutions.pdf) |
| Lecture-4      | Continuous-time and discrete-time systems — representation; classification: memory and causality   | [Slides]({{ss}}/lecture-04.pdf)                                                  |
| Lecture-5      | Classification of systems: stability, linearity, time invariance and invertibility                 | [Slides]({{ss}}/lecture-05.pdf)                                                  |
| Lecture-6      | LTI systems and the impulse response; the convolution integral                                     | [Slides]({{ss}}/lecture-06.pdf)                                                  |
| **Tutorial-2** | System properties, LTI systems and the convolution integral (Lectures 4–6)                         | [Questions]({{ss}}/tutorial-2.pdf), [Solutions]({{ss}}/tutorial-2-solutions.pdf) |
| Lecture-7      | The convolution sum; graphical and analytical evaluation                                           | [Slides]({{ss}}/lecture-07.pdf)                                                  |
| Lecture-8      | Properties of convolution; stability and causality of LTI systems                                  | [Slides]({{ss}}/lecture-08.pdf)                                                  |
| Lecture-9      | Problem solving — Module 1                                                                         | [Slides]({{ss}}/lecture-09.pdf)                                                  |
| **Tutorial-3** | Convolution sum, properties of LTI systems and Module 1 revision (Lectures 7–9)                    | [Questions]({{ss}}/tutorial-3.pdf), [Solutions]({{ss}}/tutorial-3-solutions.pdf) |

### Module 2 — Frequency Domain Representation of Continuous-Time Signals

| Lecture        | Topic                                                                                          | Materials                                                                        |
| -------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Lecture-10     | Continuous-time Fourier series — exponential Fourier series representation of periodic signals | [Slides]({{ss}}/lecture-10-11.pdf#page=3)                                        |
| Lecture-11     | Fourier series coefficients of standard periodic signals; line spectrum                        | [Slides]({{ss}}/lecture-10-11.pdf#page=42)                                       |
| Lecture-12     | Continuous-time Fourier transform — from Fourier series to Fourier transform; convergence      | [Slides]({{ss}}/lecture-12-15.pdf#page=3)                                        |
| Lecture-13     | Gibbs phenomenon; Fourier transform of standard signals                                        | [Slides]({{ss}}/lecture-12-15.pdf#page=25)                                       |
| Lecture-14     | Properties of the continuous-time Fourier transform                                            | [Slides]({{ss}}/lecture-12-15.pdf#page=48)                                       |
| Lecture-15     | Inverse Fourier transform; problems using properties                                           | [Slides]({{ss}}/lecture-12-15.pdf#page=73)                                       |
| Lecture-16     | Bilateral Laplace transform; concept of the region of convergence (ROC)                        | [Slides]({{ss}}/lecture-16-18.pdf#page=3)                                        |
| Lecture-17     | Relation of the Laplace transform to the Fourier transform; problem solving                    | [Slides]({{ss}}/lecture-16-18.pdf#page=31)                                       |
| Lecture-18     | Revision of Modules 1 and 2                                                                    | [Slides]({{ss}}/lecture-16-18.pdf#page=77)                                       |
| **Tutorial-4** | Fourier series, Fourier transform and Laplace transform (Lectures 10–18)                       | [Questions]({{ss}}/tutorial-4.pdf), [Solutions]({{ss}}/tutorial-4-solutions.pdf) |

> **First Series Examination** — after Lecture-18, covering Modules 1 and 2.

### Module 3 — Sampling and Frequency Domain Representation of Discrete-Time Signals

| Lecture        | Topic                                                                                                   | Materials                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Lecture-19     | Conversion of a continuous-time signal to a discrete-time signal; sampling theorem for low-pass signals | [Slides]({{ss}}/lecture-19-20.pdf#page=3)                                        |
| Lecture-20     | Nyquist criterion and aliasing; reconstruction of the signal                                            | [Slides]({{ss}}/lecture-19-20.pdf#page=41)                                       |
| Lecture-21     | Discrete-time Fourier series for discrete periodic signals                                              | [Slides]({{ss}}/lecture-21-24.pdf#page=3)                                        |
| Lecture-22     | Discrete-time Fourier transform (DTFT) — definition and convergence condition                           | [Slides]({{ss}}/lecture-21-24.pdf#page=34)                                       |
| Lecture-23     | DTFT of standard signals; properties of the DTFT                                                        | [Slides]({{ss}}/lecture-21-24.pdf#page=54)                                       |
| Lecture-24     | Inverse DTFT; problem solving                                                                           | [Slides]({{ss}}/lecture-21-24.pdf#page=82)                                       |
| Lecture-25     | Z transform — definition and region of convergence                                                      | [Slides]({{ss}}/lecture-25-27.pdf#page=4)                                        |
| Lecture-26     | Properties of the Z transform; relation between the DTFT and the Z transform                            | [Slides]({{ss}}/lecture-25-27.pdf#page=31)                                       |
| Lecture-27     | Inverse Z transform — partial fractions, power series and residue methods                               | [Slides]({{ss}}/lecture-25-27.pdf#page=56)                                       |
| **Tutorial-5** | Sampling, DTFS, DTFT and the Z transform (Lectures 19–27)                                               | [Questions]({{ss}}/tutorial-5.pdf), [Solutions]({{ss}}/tutorial-5-solutions.pdf) |

### Module 4 — Analysis of LTI Systems Using Transforms

| Lecture        | Topic                                                                                             | Materials                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Lecture-28     | Concept of the transfer function; frequency response — magnitude and phase response               | [Slides]({{ss}}/lecture-28-31.pdf#page=3)                                        |
| Lecture-29     | Analysis of continuous-time LTI systems using the Laplace transform — differential equations      | [Slides]({{ss}}/lecture-28-31.pdf#page=33)                                       |
| Lecture-30     | Continuous-time LTI systems — stability and causality from the transfer function and ROC          | [Slides]({{ss}}/lecture-28-31.pdf#page=57)                                       |
| Lecture-31     | Analysis of continuous-time LTI systems using the Fourier transform                               | [Slides]({{ss}}/lecture-28-31.pdf#page=78)                                       |
| Lecture-32     | Analysis of discrete-time LTI systems using the Z transform — difference equations                | [Slides]({{ss}}/lecture-32-34.pdf#page=4)                                        |
| Lecture-33     | Stability and causality of discrete-time LTI systems using the Z transform                        | [Slides]({{ss}}/lecture-32-34.pdf#page=35)                                       |
| Lecture-34     | Analysis of discrete-time LTI systems using the DTFT; frequency response of discrete-time systems | [Slides]({{ss}}/lecture-32-34.pdf#page=60)                                       |
| Lecture-35     | Problem solving — Module 4                                                                        | [Slides]({{ss}}/lecture-35-36.pdf#page=3)                                        |
| Lecture-36     | Revision of Modules 3 and 4                                                                       | [Slides]({{ss}}/lecture-35-36.pdf#page=64)                                       |
| **Tutorial-6** | Analysis of LTI systems using transforms (Lectures 28–36)                                         | [Questions]({{ss}}/tutorial-6.pdf), [Solutions]({{ss}}/tutorial-6-solutions.pdf) |

> **Second Series Examination** — after Lecture-36, covering Modules 3 and 4.

## Textbooks

- Alan V. Oppenheim and Alan S. Willsky, _Signals and Systems_, Pearson, 2nd edition, 2015
- Simon Haykin, _Signals and Systems_, John Wiley, 2nd edition, 2021

## Reference Books

- Anand Kumar, _Signals and Systems_, PHI, 3rd edition, 2013
- B. P. Lathi, _Principles of Signal Processing and Linear Systems_, Oxford University Press, 2nd edition, 2009
- Rodger E. Ziemer, _Signals & Systems — Continuous and Discrete_, Pearson, 4th edition, 2013
- Ashok Ambardar, _Analog and Digital Signal Processing_, Brooks/Cole Publishing Company, 2nd edition, 2013
- Shaila Dinkar Apte, _Signals and Systems — Principles and Applications_, Cambridge University Press, 1st edition, 2016

## Video Lectures

- [NPTEL course 117101055](https://nptel.ac.in/courses/117101055)
- [NPTEL course 117104074](https://nptel.ac.in/courses/117104074)
- [NPTEL course 108104100](https://nptel.ac.in/courses/108104100)

## Grading (CIE — 40 marks)

| Component                        | Marks |
| -------------------------------- | ----- |
| Attendance                       | 5     |
| Assignment / Microproject        | 15    |
| Internal Examination 1 (written) | 10    |
| Internal Examination 2 (written) | 10    |

## End Semester Examination (ESE — 60 marks)

| Part   | Pattern                                                                                                     | Marks |
| ------ | ----------------------------------------------------------------------------------------------------------- | ----- |
| Part A | 2 questions from each module, 8 questions in all, each carrying 3 marks; all to be answered                 | 24    |
| Part B | 2 questions from each module, answer one from each module; each carries 9 marks, with up to 3 sub-divisions | 36    |

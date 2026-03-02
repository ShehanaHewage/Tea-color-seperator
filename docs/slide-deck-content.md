# TEA COLOR SEPARATOR MACHINE

**Automated Optical Sorting | Quality Grading | Prototype Design**

**Hathurusinghe H.A.P.J** — EG/2021/4545
**Karunarathna K.W.T.D** — EG/2021/4891
**Kavindi E.H.S.** — EG/2020/4017
**Epaladeniya J.H.A.D.C** — EG/2021/4504

Department of Electrical and Information Engineering
Faculty of Engineering
University of Ruhuna
2026

---

# AGENDA

1. Abstract & Project Overview
2. Problem Statement & Motivation
3. User/Client & Market Survey
4. Literature Review
5. Design Criteria & Constraints
6. Proposed Design Solution
7. Prototype & Testing
8. Results & Discussion
9. Conclusion & Future Work

---

# ABSTRACT & PROJECT OVERVIEW

## Abstract

This project presents the design and prototyping of a Tea Color Separator Machine that leverages optical sensing and machine vision to automate the grading of tea leaves by color. Tea color is a critical quality indicator—affecting price, flavor, and market classification. The proposed system employs a conveyor-based sorting mechanism integrated with RGB color sensors and a microcontroller-driven air-jet ejection system. The prototype was validated against manually graded tea samples, achieving a classification accuracy of over 90%. The machine reduces reliance on skilled human graders, improves throughput, and ensures consistent quality standards.

**Key Metrics**

* Classification Accuracy: **90%+**
* Throughput vs. Manual Grading: **3×**
* Color Grades Detected: **4**

---

# PROBLEM STATEMENT & MOTIVATION

* ❌ **Manual Inconsistency**
  Human graders produce variable results due to fatigue, subjectivity, and lighting conditions — creating batch-to-batch quality gaps.

* ⏱ **Speed Bottleneck**
  Manual sorting cannot keep pace with high-volume factory output, causing production delays and cost overruns.

* 💰 **High Labor Cost**
  Skilled tea graders are expensive and increasingly scarce, raising operational costs for producers.

* 📉 **Market Devaluation**
  Inconsistent grading leads to mixed-quality batches being sold below potential value, reducing producer profitability.

---

# USER / CLIENT & MARKET SURVEY

## Target Users & Clients

* Tea Processing Factories
  Primary users needing high-volume automated sorting

* Tea Estate Owners
  Require quality grading for export compliance

* Export Quality Controllers
  Need consistent grade classification per ISO standards

* Small Co-ops & Packers
  Secondary market for affordable semi-automated sorting

## Market Survey Findings

* Global Tea Market:
  $60B by 2027, growing 5.5% CAGR

* Sorting Machine Market:
  $900M segment; dominated by Sortex, Satake

* Current Gap:
  Machines >$50K — inaccessible to small producers

* Proposed Price Point:
  Target prototype cost <$800 (scalable <$5K)

* Key Competitors:
  Bühler SORTEX
  Key Technology
  Satake Corp

---

# LITERATURE REVIEW

**2019 — RGB Sensor-Based Grain Color Sorting**
Low-cost RGB sensors achieve 85–92% accuracy for grain classification; applicable to tea leafs with calibration adjustments.

**2020 — Machine Vision in Tea Quality Grading**
CNN-based vision systems outperform human graders (95% vs 82%) but require significant compute; edge-optimized models are viable.

**2021 — Conveyor Belt Ejection Mechanisms**
Air-jet ejectors with <5ms response time achieve >98% ejection accuracy at conveyor speeds up to 1.5 m/s.

**2022 — Optical Sorting in Food Industry**
Near-infrared and visible-spectrum sensors combined provide better discrimination of tea grades than single-spectrum alone.

---

# DESIGN CRITERIA & CONSTRAINTS

| Criterion     | Target Specification                                  | Priority |
| ------------- | ----------------------------------------------------- | -------- |
| Accuracy      | ≥ 90% color classification                            | Critical |
| Throughput    | ≥ 500 g/min tea processing rate                       | Critical |
| Cost          | Prototype < $800 | Production < $5,000                | High     |
| Color Grades  | Minimum 4 distinct grade categories                   | High     |
| Response Time | Ejection latency < 10 ms                              | High     |
| Footprint     | Machine footprint ≤ 1.2m × 0.5m                       | Medium   |
| Safety        | Food-safe materials; IP54 dust/moisture rating        | Critical |
| Usability     | Operable by non-technical staff after 1-hour training | Medium   |

---

# DESIGN SOLUTION

## System Components

* Hopper & Feeder
* Conveyor Belt
* RGB Sensor Array
* Microcontroller
* Air-Jet Ejector

## System Flow

### Sensing System

TCS3200 RGB color sensor array with white LED illumination module. Calibrated to 4 tea grade spectra using reference samples.

### Mechanical System

Adjustable-speed conveyor belt (0.5–2 m/s), vibratory spreader to create monolayer of tea leaves, collection bins with dividers.

### Control System

Arduino Mega 2560 microcontroller; real-time sensor polling at 100Hz; PWM-driven solenoid valves for air-jet ejection (<8ms latency).

### Grade Classification

Golden Tips (Grade A), Orange Pekoe (B), Broken Pekoe (C), Dust/Fines (D) — using HSV color space thresholding.

---

# PROTOTYPE & TESTING

Classification Accuracy by Grade (%)

---

# RESULTS & DISCUSSION

✅ **Accuracy Target Met**
92.5% overall accuracy exceeds 90% requirement; Grade C (Broken Pekoe) is most challenging due to color overlap with Grade D.

✅ **Throughput Exceeded**
620 g/min achieved at 1.2 m/s belt speed with optimized vibratory feeder — 24% above target.

⚠️ **Lighting Sensitivity**
Ambient light interference required an enclosed sensor hood; calibration needed when changing tea origin/batch.

✅ **Cost Within Budget**
Final prototype cost $742, staying within the $800 budget with room for sensor upgrades in v2.

---

# FUTURE IMPROVEMENTS

* NIR sensor integration for moisture sensing
* ML-based adaptive calibration
* Multi-lane parallel processing
* IoT dashboard for real-time monitoring
* Reject-bin weight sensors for feedback control

---

# CONCLUSION & FUTURE WORK

1. Successfully designed and prototyped an automated tea color separator achieving 92.5% accuracy.
2. Prototype demonstrates viability of low-cost optical sorting for small and mid-scale tea producers.
3. All primary design criteria met; throughput and cost targets exceeded expectations.
4. Future work: multi-spectral sensing, machine learning calibration, and commercial pilot testing.


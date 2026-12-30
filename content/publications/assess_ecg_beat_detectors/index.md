---
title: 'QRS detection in single-lead, telehealth electrocardiogram signals: benchmarking open-source
  algorithms '
authors:
- Florian Kristof
- Maximilian Kapsecker
- Leon Nissen
- James Brimicombe
- Martin Cowie
- Zixuan Ding
- Andrew Dymond
- Stephan Jonas
- Hannah Clair Linden
- Gregory Lip
- Kate Williams
- Jonathan Mant
- me
date: '2024-08-13T00:00:00Z'
doi: 10.1371/journal.pdig.0000538
publishDate: '2017-01-01T00:00:00Z'
publication_types:
- article-journal
publication:
  name: PLOS Digital Health
  short_name: PLOS Digital Health
abstract: Background and objectives&#58; A key step in electrocardiogram (ECG) analysis is
  the detection of QRS complexes, particularly for arrhythmia detection. Telehealth ECGs present
  a new challenge for automated analysis as they are noisier than traditional clinical ECGs.
  The aim of this study was to identify the best-performing open-source QRS detector for use
  with telehealth ECGs. Methods&#58; The performance of 18 open-source QRS detectors was assessed
  on six datasets. These included four datasets of ECGs collected under supervision, and two
  datasets of telehealth ECGs collected without clinical supervision. The telehealth ECGs,
  consisting of single-lead ECGs recorded between the hands, included a novel dataset of 479
  ECGs collected in the SAFER study of screening for atrial fibrillation (AF). Performance
  was assessed against manual annotations. Results&#58; A total of 12 QRS detectors performed
  well on ECGs collected under clinical supervision (F1 score ?0.96). However, fewer performed
  well on telehealth ECGs&#58; five performed well on the TELE ECG Database; six performed
  well on high-quality SAFER data; and performance was poorer on low-quality SAFER data (three
  QRS detectors achieved F1 of 0.78-0.84). The presence of AF had little impact on performance.
  Conclusions&#58; The Neurokit and University of New South Wales QRS detectors performed
  best in this study. These performed sufficiently well on high-quality telehealth ECGs, but
  not on low-quality ECGs. This demonstrates the need to handle low-quality ECGs appropriately
  to ensure only ECGs which can be accurately analysed are used for clinical decision making.
summary: An assessment of eighteen open-source QRS detection algorithms across six datasets.
tags:
- electrocardiogram
- wearables
- beat detection
featured: true
links:
- type: pdf
  url: https://journals.plos.org/digitalhealth/article/file?id=10.1371/journal.pdig.0000538&type=printable
- type: code
  url: https://github.com/floriankri/ecg_detector_assessment
image:
  caption: 'Image credit: **[F. Kristof et al.](https://doi.org/10.1371/journal.pdig.0000538)**
    ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))'
  focal_point: ''
  preview_only: false
projects:
- screening af
---

---

## Accompanying Resources

The code used in this study is available [here](https://github.com/floriankri/ecg_detector_assessment), including QRS detectors and the evaluation framework.

---

## Reproducing the analysis

The analysis reported in this study can be reproduced by following the steps [here](https://github.com/floriankri/ecg_detector_assessment/blob/publications/README.md).

---
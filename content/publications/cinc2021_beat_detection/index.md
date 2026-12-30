---
title: Benchmarking Photoplethysmography Peak Detection Algorithms Using the Electrocardiogram
  Signal as a Reference
authors:
- Kevin Kotzen
- me
- Amir Landesberg
- Joachim A. Behar
date: '2021-09-01T00:00:00Z'
doi: 10.23919/CinC53138.2021.9662889
publishDate: '2017-01-01T00:00:00Z'
publication_types:
- paper-conference
publication:
  name: '*[CinC 2021](https://www.cinc.org/2021/Program/accepted/PreliminaryProgram.html)*'
  short_name: '*CinC 2021*'
abstract: Photoplethysmography (PPG) is fast becoming the signal of choice for the widespread
  monitoring of sleep metrics obtained by wearable devices. Robust peak detection is critical
  for the extraction of meaningful features from the PPG waveform. There is however no consensus
  on what PPG peak detection algorithms perform best on nocturnal continuous PPG recordings.
  We introduce two methods to benchmark the performance PPG peak detectors. We make use of
  data where nocturnal PPG and electrocardiogram (ECG) are measured synchronously. Within
  this setting, the ECG, a signal for which there are established R-peak detectors, is used
  as reference. The first method for benchmarking, denoted 'Peak Matching', consists of forecasting
  the expected position of the PPG peaks using the ECG R-peaks as reference. The second technique,
  denoted 'IHR-IPR Accuracy', compares the instantaneous pulse rate (IPR) extracted from the
  PPG with the instantaneous heart rate (IHR) extracted from the ECG. For benchmarking, we
  used the MESA dataset consisting of 2,055 overnight polysomnography recordings with a combined
  length of over 16,300 hours. Four open PPG peak detectors were benchmarked. The 'Pulses'
  detector performed best with a Peak Matching F1-score of 0.94 and an IHR-IPR Accuracy of
  89.6%. We introduced two new methods for benchmarking PPG peak detectors. Among the four
  detectors evaluated, 'Pulses' performed best. Benchmarking of further PPG detectors and
  on other data source (e.g. daytime recordings, recordings from patients with arrhythmia)
  is needed.
summary: Introducing two methods to benchmark the performance photoplethysmography (PPG) peak
  detectors.
tags:
- photoplethysmography
- wearables
featured: false
links:
- name: Preprint
  url: https://www.cinc.org/2021/Program/accepted/88_Preprint.pdf
  type: custom
- type: pdf
  url: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9662889
image:
  caption: 'Image credit: **P.H. Charlton** ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))'
  focal_point: ''
  preview_only: false
projects:
- ppg-beats
---


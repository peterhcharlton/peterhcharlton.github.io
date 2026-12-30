---
title: A new framework to estimate breathing rate from electrocardiogram, photoplethysmogram,
  and blood pressure signals
authors:
- Ali Adami
- Reza Boostani
- Faezeh Marzbanrad
- me
date: '2021-03-17T00:00:00Z'
doi: 10.1109/ACCESS.2021.3066166
publishDate: '2021-10-10T00:00:00Z'
publication_types:
- article-journal
publication:
  name: '*IEEE Access*'
  short_name: '*IEEE Access*'
abstract: Breathing Rate (BR) is a key physiological parameter measured in a wide range of
  clinical settings. However, it is still widely measured manually. In this paper, a novel
  framework is proposed to estimate the BR from an electrocardiogram (ECG), a photoplethysmogram
  (PPG), or a blood pressure (BP) signal. The framework uses Empirical Mode Decomposition
  (EMD) and Discrete Wavelet Transform (DWT) methods to extract respiratory signals, taking
  advantage of both time and frequency domain information. An Extended Kalman Filter (EKF),
  incorporating a Signal Quality Index (SQI), enabled our method to achieve acceptable performance
  even for significantly distorted periods of the signals. Using state vector fusion, the
  output signals are combined and finally the BR is estimated. The framework was tested on
  two publicly available clinical databases&#58; the MIT-BIH Polysomnographic and BIDMC databases.
  Performance was evaluated using the mean absolute percentage error (MAPE). The results indicated
  high accuracy&#58; MAPEs on the two databases of 3.9% and 3.6% for ECG signals, 6.0% for
  PPG, and 5.0% for BP signals. The results also indicated high robustness to noise down to
  0dB. Therefore, this framework may have utility for BR monitoring in high noise settings.
summary: A novel method to estimate respiratory rate from non-invasive signals.
tags:
- photoplethysmography
- signal processing
- respiratory rate
- electrocardiogram
featured: false
links:
- type: pdf
  url: https://ieeexplore.ieee.org/iel7/6287639/9312710/09380434.pdf
image:
  caption: 'Source: **[A. Adami _et al._](https://doi.org/10.1109/ACCESS.2021.3066166)** ([CC
    BY 4.0](https://creativecommons.org/licenses/by/4.0/))'
  focal_point: ''
  preview_only: false
projects:
- RR wearables
---


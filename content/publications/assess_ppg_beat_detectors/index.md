---
title: 'Detecting beats in the photoplethysmogram: benchmarking open-source algorithms'
authors:
- me
- Kevin Kotzen
- Elisa Mejia-Mejia
- Philip J. Aston
- Karthik Budidha
- Jonathan Mant
- Callum Pettit
- Joachim Behar
- Panicos A. Kyriacou
date: '2022-07-19T00:00:00Z'
doi: 10.1088/1361-6579/ac826d
publishDate: '2017-01-01T00:00:00Z'
publication_types:
- article-journal
publication:
  name: Physiological Measurement
  short_name: Physiological Measurement
abstract: The photoplethysmogram (PPG) signal is widely used in pulse oximeters and smartwatches.
  A fundamental step in analysing the PPG is the detection of heartbeats. Several PPG beat
  detection algorithms have been proposed, although it is not clear which performs best. Objective&#58;
  This study aimed to&#58; (i) develop a framework with which to design and test PPG beat
  detectors; (ii) assess the performance of PPG beat detectors in different use cases; and
  (iii) investigate how their performance is affected by patient demographics and physiology.
  Approach&#58; Fifteen beat detectors were assessed against electrocardiogram-derived heartbeats
  using data from eight datasets. Performance was assessed using the F1 score, which combines
  sensitivity and positive predictive value. Main results&#58; Eight beat detectors performed
  well in the absence of movement with F1 scores of &ge;90% on hospital data and wearable
  data collected at rest. Their performance was poorer during exercise with F1 scores of 55-91%;
  poorer in neonates than adults with F1 scores of 84-96% in neonates compared to 98-99% in
  adults; and poorer in atrial fibrillation (AF) with F1 scores of 92-97% in AF compared to
  99-100% in normal sinus rhythm. Significance&#58; Two PPG beat detectors denoted 'MSPTD'
  and 'qppg' performed best, with complementary performance characteristics. This evidence
  can be used to inform the choice of PPG beat detector algorithm. The algorithms, datasets,
  and assessment framework are freely available.
summary: An assessment of fifteen open-source photoplethysmogram (PPG) beat detectors across
  eight datasets.
tags:
- photoplethysmography
- wearables
- beat detection
featured: false
links:
- type: pdf
  url: https://iopscience.iop.org/article/10.1088/1361-6579/ac826d/pdf
- type: code
  url: https://ppg-beats.readthedocs.io/
- type: dataset
  url: https://ppg-beats.readthedocs.io/en/latest/datasets/summary/
image:
  caption: 'Image credit: **[P.H. Charlton et al.](https://iopscience.iop.org/article/10.1088/1361-6579/ac826d)**
    ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))'
  focal_point: ''
  preview_only: false
projects:
- ppg-beats
---

---

## Accompanying Resources

This study used two key resources:
- The [MIMIC PERform](https://ppg-beats.readthedocs.io/en/latest/datasets/summary/) datasets.
- The ['ppg-beats'](https://ppg-beats.readthedocs.io/) toolbox of PPG beat detection algorithms and code to assess their performance.

---

## Reproducing the analysis

The analysis reported in this study can be reproduced by following these steps:

### Download the required datasets

The datasets used in the study are listed on [this page](https://ppg-beats.readthedocs.io/en/latest/datasets/summary/). Download each dataset in turn by following the instructions provided on each dataset's page.

### Install the PPG-beats toolbox

Install the **PPG-beats** toolbox by following the instructions on [this page](https://ppg-beats.readthedocs.io/en/latest/toolbox/getting_started/).

### Assess the performance of PPG beat detectors across all the datasets

Use the `assess_multiple_datasets.m` script (within **PPG-beats**) to assess the performance of PPG beat detectors across all of the datasets. To do so:

1. Edit the `assess_multiple_datasets.m` script:
   - Specify the path of the Matlab file for each dataset in the `specify_path_of_dataset_file` function within the `assess_multiple_datasets.m` script.
   - Specify the folder in which to save results figures by modifying the `up.paths.plots_root_folder` variable within the `setup_universal_params` function within the `assess_multiple_datasets.m` script.
   - Specify the datasets to be analysed in the `setup_universal_params` function within the `assess_multiple_datasets.m` script:
   ```
   up.assessment_datasets = {'capnobase', 'bidmc', 'mimic_train_all', 'mimic_test_all', 'wesad_meditation', 'wesad_amusement', 'wesad_baseline', 'wesad_stress', 'ppg_dalia_sitting', 'ppg_dalia_working', 'ppg_dalia_cycling', 'ppg_dalia_walking', 'ppg_dalia_lunch_break', 'ppg_dalia_car_driving', 'ppg_dalia_stair_climbing', 'ppg_dalia_table_soccer'}; 
   up.comparison_datasets = {'mimic_B', 'mimic_W', 'mimic_test_a', 'mimic_test_n', 'mimic_non_af', 'mimic_af'};
   ```
   - Specify the beat detectors to be used in the `specify_options` function within the `assess_multiple_datasets.m` script:
   ```
   options.beat_detectors = {'SWT', 'ATmax', 'SPAR', 'IMS', 'AMPD', 'MSPTD', 'ABD', 'qppgfast', 'HeartPy', 'COppg', 'PPGPulses', 'ERMA', 'PWD', 'PDA', 'WFD'};
   ```
2. Run the `assess_multiple_datasets.m` script, which will:
   - Analyse each dataset in turn
   - Generate results (in the command window) and results figures (saved in the specified folder)

### Generate additional figures

The additional figures in the manuscript can be generated as follows:
- **Fig. 1** (Detecting beats in the photoplethysmogram): - run the `create_ppg_beat_detection_fig.m` script.
- **Fig. 2** (Comparing PPG-derived beats with reference beats): - run the `make_plot_of_ecg_ppg_time_alignment.m` script.
- **Fig. 5** (PPG beat detection during different activities): - run the `make_plot_of_ppg_beat_detection_challenges.m` script.

---
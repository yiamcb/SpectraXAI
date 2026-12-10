# SpectraXAI
A lightweight frequency-aware network for multi-source EEG classification

SpectraXAI classifies resting-state EEG into four classes: Alzheimer's disease (AD), healthy control (HC), Parkinson's disease (PD), and schizophrenia (SCZ). Each 4-s EEG window is decomposed into the delta, theta, alpha, beta, and gamma bands. Each band is processed by its own convolutional branch with squeeze-and-excitation recalibration, and the five branches are fused through band attention and temporal attention before classification. The model has about 0.10 million parameters.

The data come from three public datasets that differ in electrode layout, sampling rate, and recording protocol. The pipeline therefore harmonizes them before training: the same 19 electrodes of the 10–20 system are selected by label (T7, T8, P7, and P8 are mapped to T3, T4, T5, and T6), all recordings are re-referenced to the common average, band-pass filtered between 0.5 and 45 Hz, resampled to 256 Hz, and cropped to the same duration. Data are split by participant, so no participant appears in more than one of the training, validation, and test sets, and augmentation is applied only to training windows during training.

# SpectraXAI code and experiment utilities
This repository contains the code to preprocess the three datasets, train and evaluate SpectraXAI and a convolutional baseline, and generate the figures and model-inspection outputs reported in the article.

## Files
1. **SpectraXAI_UPDATED.ipynb**: Google Colab notebook that runs the complete experiment:
   - Data loading with participant, dataset, and session metadata for each recording
   - Electrode selection by label (position-matched) or by file order (index-based, used for comparison)
   - Common average reference, 0.5–45 Hz filtering, resampling to 256 Hz, and cropping to a common duration
   - 4-s windows with 25% overlap and per-channel z-score normalization
   - Participant-grouped train, validation, and test split, stratified by diagnosis and source dataset
   - SpectraXAI model (band branches, squeeze-and-excitation, band attention, temporal attention) and the convolutional baseline
   - Training with label smoothing, AdamW, a weighted sampler, and on-the-fly training augmentation
   - Window-level and participant-level metrics, participant-level bootstrap confidence intervals, and a paired comparison with the baseline
   - Uniform-attention null tests, healthy-control errors by source dataset, and five-fold participant-grouped cross-validation
   - Figures: training curves, confusion matrix, class-wise metrics, t-SNE, temporal attention, feature-attention heatmaps, and Grad-CAM

---
Set the data paths in the configuration cell, then run the notebook on a GPU runtime. All results are written to `OUTPUT_DIR`, including `results_summary.json`. Ensure that all necessary dependencies are installed (Python 3, PyTorch, MNE-Python, scikit-learn, SciPy, NumPy, pandas, and Matplotlib).

# If you find this work useful, please cite our article:


# Publicly available datasets used in the article:
Dataset 1 (AD and HC): Miltiadous, A., et al. (2023). A dataset of scalp EEG recordings of Alzheimer's disease, frontotemporal dementia and healthy subjects from routine EEG. *Data*, 8, 95. https://doi.org/10.3390/data8060095  
Dataset link: https://openneuro.org/datasets/ds004504

Dataset 2 (PD and HC): Jackson, N., Cole, S. R., Voytek, B., & Swann, N. C. (2019). Characteristics of waveform shape in Parkinson's disease detected with scalp electroencephalography. *eNeuro*, 6. https://doi.org/10.1523/ENEURO.0151-19.2019  
Dataset link: https://openneuro.org/datasets/ds002778

Dataset 3 (SCZ and HC): Olejarczyk, E., & Jernajczyk, W. (2017). Graph-based analysis of brain connectivity in schizophrenia. *PLoS ONE*, 12, e0188629. https://doi.org/10.1371/journal.pone.0188629  
Dataset link: https://doi.org/10.18150/repod.0107441

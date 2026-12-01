# EEG-Based Epileptic Seizure Prediction

> Final-year Electronics & Communication Engineering (EC-ACT) major project — research and implementation in progress.

This repository contains Python utilities for EEG dataset inspection, seizure annotation processing, validation and segmentation. The broader research explores a fusion-based Binary Neural Network (BNN) and CNN approach, with a focus on computational efficiency and potential FPGA acceleration.

## Current Repository Scope

The committed source currently focuses on data preparation:

- Inspect EDF EEG recordings and metadata.
- Parse seizure-event information from dataset summaries.
- Build and validate annotation records.
- Compare annotation-generation approaches, including WFDB-based workflows.
- Prepare EEG segments for subsequent model development.

**Scope note:** The current repository should not be interpreted as a completed seizure-prediction model or verified FPGA accelerator. Model training, hardware implementation and performance evaluation are ongoing development stages.

## Repository Structure

```text
Major-Project-27/
├── src/
│   ├── inspect_eeg.py
│   ├── parse_annotations.py
│   ├── read_annotations.py
│   ├── build_annotations.py
│   ├── build_wfdb_annotations.py
│   ├── segment_eeg.py
│   ├── validate_annotations.py
│   ├── validate_dataset.py
│   ├── validate_wfdb_annotations.py
│   ├── find_missing_annotation.py
│   └── test_wfdb_annotations.py
├── .gitattributes
├── .gitignore
└── README.md
```

## Dataset

The project uses the **CHB-MIT Scalp EEG Database**, which contains long-term scalp EEG recordings in EDF format and associated seizure annotations.

- [CHB-MIT Scalp EEG Database — PhysioNet](https://physionet.org/content/chbmit/1.0.0/)

Obtain the dataset from PhysioNet and follow its terms of use. Raw EEG files are not included in this repository.

## Getting Started

### Clone

```bash
git clone https://github.com/PranjalBangera/Major-Project-27.git
cd Major-Project-27
```

### Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

Linux/macOS:
```bash
source .venv/bin/activate
```

### Install common packages

```bash
pip install numpy pandas mne wfdb
```

Install any additional dependencies required by the individual script. Check and update local dataset paths before execution.

### Run an example

```bash
python src/inspect_eeg.py
```

## Research Direction

1. EEG preprocessing and segmentation.
2. Seizure-event annotation and dataset validation.
3. BNN/CNN model development and fusion.
4. Computational-efficiency analysis.
5. Exploration of deployment on an Artix-7 FPGA.

Accuracy, latency and FPGA resource results will be published only after measurement and validation.

## Development Status

- [x] Initial EEG utility scripts committed
- [x] Dataset inspection and annotation-processing utilities
- [ ] Reproducible end-to-end preprocessing pipeline
- [ ] Dataset split and leakage checks
- [ ] BNN/CNN model training and evaluation
- [ ] Hardware-aware optimization
- [ ] FPGA implementation and measured resource/timing report

## Author

**Pranjal Bangera**  
B.Tech Electronics & Communication Engineering (ACT)  
NMAM Institute of Technology, Nitte

[GitHub](https://github.com/PranjalBangera) · [LinkedIn](https://www.linkedin.com/in/pranjalbangera19/) · [Email](mailto:pranjalbangera19@gmail.com)

---

*Academic major project — under active development.*

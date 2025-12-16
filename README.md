# EEG Artifact Removal using ICA (CHB-MIT Dataset)

## Project Overview
This project focuses on preprocessing and cleaning EEG signals from the CHB-MIT Scalp EEG Database. The primary objective is to remove ocular (EOG) and muscle (EMG) artifacts to obtain cleaner brain signals for downstream analysis (e.g., Seizure Prediction).

The pipeline utilizes Independent Component Analysis (ICA) to separate signal sources and automatically identify artifactual components.

## Key Features
* **Preprocessing:** Channel normalization and filtering using `MNE-Python`.
* **Artifact Removal:** Application of ICA to isolate and remove eye-blink and muscle noise.
* **Validation:** Power Spectral Density (PSD) analysis to ensure signal integrity in Alpha, Beta, and Gamma bands.
* **Quality Metrics:** Calculation of variance reduction percentages to quantify artifact removal.

## Dataset
The project uses the **CHB-MIT Scalp EEG Database** collected at Boston Children's Hospital.
* **Subjects:** 24 Patients (chb01–chb24).
* **Format:** EDF (European Data Format).
* *Note: The dataset files are not included in this repo due to size constraints.*

## Methodology
1.  **Loading Data:** Reading raw EDF files.
2.  **Filtering:** Applying Band-pass filters (typically 1-40Hz) and Notch filters (60Hz) to remove line noise.
3.  **ICA Decomposition:** Decomposing the signal into independent components.
4.  **Component Rejection:** Identifying components with high variance typical of blinks or muscle movement.
5.  **Reconstruction:** Reconstructing the cleaned EEG signal.

## Results
The notebook generates a `Global_Quality_Report.csv` and visualizes the distribution of artifact reduction across all files.
* **Variance Reduction:** The pipeline successfully reduces signal variance associated with artifacts (0% indicates clean/sleep data, while higher percentages indicate successful removal of heavy blinking/movement).

## Installation & Usage

1.  Clone the repository:
    ```bash
    git clone [https://github.com/Mirasadeghi/EEG-Artifact-Removal-CHB-MIT.git](https://github.com/Mirasadeghi/EEG-Artifact-Removal-CHB-MIT.git)
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Download the CHB-MIT dataset and place it in the appropriate directory (update the path in the notebook if necessary).
4.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook 1stPhaseOnWhole.ipynb
    ```

## Dependencies
* Python 3.x
* MNE-Python
* NumPy
* Pandas
* Matplotlib / Seaborn
* Scipy

## License
This project is open-source.
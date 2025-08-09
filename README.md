## Recognizing Spoken Digits (ECE 480 Final Project)

This repository contains an end-to-end pipeline to recognize spoken digits (0–9) using Gaussian Mixture Models (GMMs) trained on Mel-Frequency Cepstral Coefficients (MFCC) features. The work was completed as an ECE 480 final project.

### Overview
- **Data**: Arabic Spoken Digits dataset (provided as text files with 13 MFCCs per frame).
- **Features**: 13-dimensional MFCC frames grouped into blocks (utterances).
- **Models**: Per-digit GMMs trained with:
  - K-means initialization + EM
  - Plain EM with fixed components per digit
  - Custom number of components per digit (diagonal vs full covariance)
- **Evaluation**: Block-level classification on a held-out test set using per-digit GMM log-likelihoods.

### Results (high-level)
- Best observed overall block-level accuracy: about **89.7%**.
- Variants explored:
  - K-means initialization (e.g., 3–7 components)
  - Full vs diagonal covariance
  - Per-digit component counts
- Additional per-digit accuracy analyses and confusion matrices are generated in the notebook.

### Repository structure
- `Project.ipynb`: Main Jupyter Notebook with data parsing, visualization, modeling (GMMs), and evaluation.
- `data/Train_Arabic_Digit.txt`, `data/Test_Arabic_Digit.txt`: Training/test splits (13 MFCCs per line; frames grouped into utterance blocks via blank-line separators).
- `data/documentation.html`: Dataset description/details.
- `data/graphic.jpg`: Reference image used in the report.
- `FinalProject.pdf`, `FinalProject.pptx`: Final report/presentation artifacts.

### How to run
1. Open `Project.ipynb` in Jupyter (or VS Code, Cursor, etc.).
2. Run all cells top-to-bottom. The notebook will:
   - Parse `data/Train_Arabic_Digit.txt` and `data/Test_Arabic_Digit.txt` into utterance blocks
   - Train per-digit GMMs
   - Evaluate and print overall accuracy and per-digit results
   - Plot confusion matrices and MFCC visualizations

### Requirements
This project uses standard scientific Python packages:
- Python 3.9+
- numpy, pandas, matplotlib, scikit-learn, scipy

If needed:
```
pip install numpy pandas matplotlib scikit-learn scipy
```

### Notes on the dataset format
- Each non-empty line is a single analysis frame with 13 MFCC coefficients.
- Blank lines separate frames into utterance blocks.
- Training set includes 660 blocks per digit (first 330 male, second 330 female) as described in `data/documentation.html`.

### Citation / Acknowledgment
- Dataset and documentation provided in the `data/` directory (Arabic Spoken Digits MFCCs). Please see `data/documentation.html` for source details and usage notes.

### License
No explicit license is provided. Please contact the authors/instructors before redistribution of dataset files.



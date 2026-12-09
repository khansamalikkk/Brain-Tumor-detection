# Brain Tumor Detection

An educational computer-vision project using transfer learning to classify brain MRI images.

## Overview

The notebook uses a pretrained VGG16 feature extractor with a neural-network classification head. It loads labeled MRI images, visualizes examples, prepares the data, trains a classifier, and evaluates the model.

This repository is intended for learning and experimentation—not for clinical diagnosis or medical decision-making.

## Repository contents

- `Brain Tumor Detection.ipynb` — Google Colab/Jupyter notebook
- `MRI images/` — local dataset directory, when available

The notebook currently expects the dataset to be available at a Google Drive path. Before running it, update the `train_dir` and `test_dir` variables to point to your own dataset location.

## Requirements

- Python 3.9+
- TensorFlow
- NumPy
- pandas
- matplotlib
- Pillow
- scikit-learn
- Jupyter Notebook or Google Colab

Install the main dependencies with:

```bash
pip install tensorflow numpy pandas matplotlib pillow scikit-learn jupyter
```

## Running in Google Colab

1. Open the notebook in Google Colab.
2. Mount Google Drive when prompted.
3. Place the MRI dataset into the expected folder structure.
4. Update `train_dir` and `test_dir`.
5. Run the notebook cells in order.

Expected directory structure:

```text
MRI images/
├── Training/
│   ├── class_1/
│   └── class_2/
└── Testing/
    ├── class_1/
    └── class_2/
```

## Recommended evaluation

Report more than accuracy:

- Precision, recall, and F1-score
- Confusion matrix
- Per-class performance
- Validation curves
- Test-set size and class balance
- Data augmentation and preprocessing choices

## Limitations

MRI datasets can contain sampling bias, class imbalance, labeling errors, and data leakage. A model trained for this project must not be used as a medical diagnostic system without clinical validation, external testing, regulatory review, and qualified medical oversight.

## Future improvements

- Remove hard-coded Google Drive paths.
- Add a reproducible data-preparation script.
- Add a `requirements.txt` file.
- Add saved evaluation plots and a confusion matrix.
- Document the dataset source and license.
- Use a train/validation/test split with patient-level separation where applicable.

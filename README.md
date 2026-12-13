# Waste Segregation Using Convolutional Neural Networks (CNN)

A deep-learning project that explores image classification for automated
waste segregation. The project uses Convolutional Neural Networks (CNNs)
to classify waste images into seven categories.

## Project Overview

Correct waste segregation helps improve recycling, reduce landfill
waste, and support more sustainable waste management. This project
investigates how image-classification models can identify common waste
categories from photographs.

The repository contains the main Jupyter Notebook, experiment-comparison
files, and project documentation. Dataset archives, raw image folders,
trained model files, and Jupyter checkpoint files are intentionally
excluded from this Git repository to keep it lightweight.

## Waste Categories

The dataset is organized into the following seven classes:

1.  Cardboard
2.  Food Waste
3.  Glass
4.  Metal
5.  Other
6.  Paper
7.  Plastic

> Confirm that these class names match the folders used by the notebook
> before publishing a final report.

## Repository Contents

  -----------------------------------------------------------------------------------
  File                                            Description
  ----------------------------------------------- -----------------------------------
  `CNN_Waste_Segregation_PrabhakarGedela.ipynb`   Main notebook containing the
                                                  project workflow and CNN
                                                  experiments

  `CNN_All_Experiments_Comparison.csv`            Experiment comparison data in CSV
                                                  format

  `CNN_All_Experiments_Comparison.xlsx`           Experiment comparison data in Excel
                                                  format

  `.gitignore`                                    Excludes datasets, trained model
                                                  files, and temporary files
  -----------------------------------------------------------------------------------

## Project Workflow

The notebook is the primary source for the implementation. The typical
image-classification workflow covered by this project is:

1.  Load and inspect the image dataset.
2.  Check class distribution and image dimensions.
3.  Prepare the training, validation, and test datasets.
4.  Preprocess images and labels.
5.  Build and train CNN models.
6.  Evaluate model performance.
7.  Compare experimental configurations.
8.  Review classification results and identify possible improvements.

Refer to the notebook for the exact preprocessing steps, model
architectures, hyperparameters, and evaluation results used in each
experiment.

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/prabhakargedela/CNN_Waste_Segregation.git
cd CNN_Waste_Segregation
```

### 2. Set up a Python environment

Using `venv`:

``` bash
python -m venv .venv
```

Activate it on Windows PowerShell:

``` powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install the required packages

Install Jupyter Notebook and the machine-learning libraries used by the
notebook. For example:

``` bash
pip install jupyter tensorflow numpy pandas matplotlib scikit-learn openpyxl
```

The exact package versions should be aligned with the imports and
environment used in the notebook.

### 4. Obtain the dataset

The raw dataset is not included in this repository because of its size.
Place the dataset in the directory structure expected by the notebook,
or update the notebook's dataset path to match your local copy.

Example structure:

``` text
project/
├── CNN_Waste_Segregation_PrabhakarGedela.ipynb
├── CNN_All_Experiments_Comparison.csv
├── CNN_All_Experiments_Comparison.xlsx
└── Waste_Classification/
    └── data/
        ├── Cardboard/
        ├── Food_Waste/
        ├── Glass/
        ├── Metal/
        ├── Other/
        ├── Paper/
        └── Plastic/
```

Folder names and paths must match the actual dataset and the notebook
configuration.

### 5. Run the notebook

``` bash
jupyter notebook
```

Open `CNN_Waste_Segregation_PrabhakarGedela.ipynb` and execute the cells
in order.

## Experiments and Results

The repository includes CSV and Excel files for comparing the CNN
experiments. Consult those files and the notebook for the measured
results.

Add a concise results summary here before publishing, using the actual
values from your evaluation. Do not report an accuracy, loss, or other
metric unless it has been verified against the experiment output.

  Metric               Result
  -------------------- --------------------------------------
  Best test accuracy   To be added from verified evaluation
  Best experiment      To be identified from the comparison
  Evaluation dataset   To be confirmed from the notebook

## Large Files and Model Artifacts

The following items are excluded from normal Git tracking through
`.gitignore`:

-   Raw dataset images and `data.zip`
-   Trained `.keras` and `.h5` model files
-   Jupyter checkpoint files

Keep a separate backup of these files. If you want to share the dataset
or trained models, host them in suitable external storage or use Git
Large File Storage (Git LFS) after checking its storage and bandwidth
limits. Do not commit API keys, passwords, or other credentials.

## Future Improvements

-   Add verified evaluation metrics and plots.
-   Document the final selected CNN architecture.
-   Include a confusion matrix and per-class precision, recall, and
    F1-score.
-   Add reproducible dependency versions in a `requirements.txt` file.
-   Provide a downloadable trained model and dataset instructions where
    appropriate.
-   Add example predictions for each waste category.

## Author

**Prabhakar Gedela**

GitHub: [@prabhakargedela](https://github.com/prabhakargedela)

## License

No license has been specified yet. Add a license file if you intend to
define how others may use, modify, and distribute this project.

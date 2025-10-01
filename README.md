# 🐾 Cat vs. Dog Image Classification using SVM & HOG Features

This project implements a classic machine learning approach to solve the "Cats vs. Dogs" image classification problem. Instead of using deep learning, this solution leverages traditional computer vision techniques, specifically the **Histogram of Oriented Gradients (HOG)** for feature extraction and a **Support Vector Machine (SVM)** for classification.

This notebook demonstrates the entire pipeline, from data preprocessing to model training, evaluation, and finally generating a submission file for the Kaggle competition.

---

## 📋 Table of Contents

- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results](#-results)
- [How to Run](#-how-to-run)

---

## 💾 Dataset

This project uses the famous **Dogs vs. Cats** dataset from a previous Kaggle competition. You can download it from [here](https://www.kaggle.com/c/dogs-vs-cats/data).

You will need to set up the following directory structure:

```
.
├── Task-3.ipynb
├── submission.csv
└── DATA/
    ├── train/
    │   ├── cat.0.jpg
    │   ├── cat.1.jpg
    │   ├── ...
    │   ├── dog.0.jpg
    │   ├── dog.1.jpg
    │   └── ...
    └── test1/
        ├── 1.jpg
        ├── 2.jpg
        └── ...
```

---

## ⚙️ Methodology

The project follows a standard machine learning pipeline:

1.  **Image Preprocessing**:
    * A subset of images (1000 per class) is loaded.
    * Each image is converted to **grayscale**.
    * All images are resized to a consistent dimension (64x128 pixels) to ensure uniform feature vector sizes.

2.  **Feature Extraction**:
    * **Histogram of Oriented Gradients (HOG)** features are extracted from each preprocessed image. HOG is excellent at capturing shape and texture information by analyzing the magnitude and direction of gradients in localized portions of an image.

3.  **Model Training**:
    * The dataset is split into an 80% training set and a 20% testing set.
    * The HOG features are scaled using `StandardScaler` to normalize the data, which is crucial for SVM performance.
    * A **Support Vector Classifier (SVC)** with a Radial Basis Function (RBF) kernel is trained on the scaled training data.

4.  **Evaluation**:
    * The trained model's performance is evaluated on the unseen test set using metrics like accuracy, a confusion matrix, and a detailed classification report.

5.  **Prediction and Submission**:
    * The same preprocessing and feature extraction pipeline is applied to the unlabeled `test1` data.
    * The trained SVM model predicts the class for each test image.
    * A `submission.csv` file is generated in the format required by the Kaggle competition.

---

## 📈 Results

The trained SVM model achieves an accuracy of approximately **69.25%** on the validation set. This serves as a strong baseline using traditional computer vision methods.

-   **Accuracy**: `0.6925`
-   **Precision (Cat)**: `0.68`
-   **Recall (Cat)**: `0.73`
-   **Precision (Dog)**: `0.71`
-   **Recall (Dog)**: `0.66`

---

## 🚀 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git)
    cd YOUR-REPOSITORY-NAME
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install the required libraries:**
    ```bash
    pip install opencv-python scikit-learn scikit-image pandas matplotlib
    ```

4.  **Download the data:**
    * Download the dataset from the [Kaggle link](https://www.kaggle.com/c/dogs-vs-cats/data).
    * Unzip the files and organize them into the `DATA/train/` and `DATA/test1/` folders as shown in the [Dataset section](#-dataset).

5.  **Run the Jupyter Notebook:**
    ```bash
    jupyter lab Task-3.ipynb
    ```
    Execute the cells in order to see the results and generate the `submission.csv` file.
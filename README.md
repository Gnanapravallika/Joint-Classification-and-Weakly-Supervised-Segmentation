# OCT-AMD-Detection-CNN

## 📌 Project Overview
This project leverages **Deep Learning (CNNs)** to detect and classify **Age-related Macular Degeneration (AMD)** from Optical Coherence Tomography (OCT) retinal images. By automated analysis of OCT scans, the model discriminates between healthy retinas and different stages/types of AMD pathology.

## 🩺 Medical Context
**Age-related Macular Degeneration (AMD)** is a leading cause of vision loss. Early and accurate detection is crucial for treatment. This model focuses on three specific conditions:
1.  **Normal**: Healthy retina with no signs of AMD.
2.  **Drusen**: Small yellow deposits under the retina; an early sign of AMD.
3.  **CNV (Choroidal Neovascularization)**: Abnormal blood vessel growth under the retina; a sign of "Wet" AMD (advanced stage).

## 📂 Dataset
The project utilizes the **PAIMA-NEH Dataset** (NEH_UT_2021RetinalOCTDataset).
-   **Source**: [Kaggle](https://www.kaggle.com/)
-   **Structure**: The dataset should be organized into subdirectories for each class:
    -   `/CNV`
    -   `/DRUSEN`
    -   `/NORMAL`

*> **Note**: You must configure the `DATASET_PATH` variable in the notebook to point to your local dataset directory.*

## 🛠️ Tech Stack & Methodology
### Frameworks & Libraries
-   **PyTorch**: Core deep learning framework.
-   **Torchvision**: For pre-trained models and image transformations.
-   **Albumentations**: Advanced image augmentation library.
-   **OpenCV (cv2) & PIL**: Image loading and processing.
-   **Pandas & NumPy**: Data manipulation and numerical operations.
-   **Matplotlib**: Visualization of images and training results.

### Deep Learning Pipeline
1.  **Data Preprocessing**:
    -   Images are loaded and resized to a fixed input size.
    -   **Augmentation**: Techniques (via Albumentations) are applied to training data to improve generalization (e.g., flips, rotations, brightness adjustments).
    -   **Normalization**: Pixel values are normalized for model stability.
    
2.  **Model Architecture**:
    -   The project employs a **Convolutional Neural Network (CNN)**. It likely utilizes Transfer Learning (e.g., ResNet, VGG, or EfficientNet from `torchvision`) fine-tuned for this 3-class classification task.

3.  **Training**:
    -   **Loss Function**: Cross-Entropy Loss (standard for multi-class classification).
    -   **Optimizer**: (Likely Adam or SGD) to update model weights.

## 🚀 Installation & Usage
1.  **Clone the Repository**:
    ```bash
    git clone <repository_url>
    cd OCT-AMD-Detection-CNN
    ```

2.  **Install Dependencies**:
    It is recommended to use a virtual environment.
    ```bash
    pip install -r requirements.txt
    ```

3.  **Setup Dataset**:
    -   Download the PAIMA-NEH dataset.
    -   Open `amd-detection-using-cnn-in-oct.ipynb`.
    -   Update the `DATASET_PATH` to your local directory.

4.  **Run the Notebook**:
    -   Execute the cells to train the model or run inference.

## 📊 Results
The notebook includes visualization of:
-   Sample OCT images from each class.
-   Training and Validation loss/accuracy curves.
-   (Optional) Confusion Matrix and Classification Report.

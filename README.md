# Joint Classification and Weakly Supervised Segmentation of Retinal OCT Images

## 📌 Project Overview
This project presents a unified framework for the **Joint Classification and Weakly Supervised Segmentation** of Retinal OCT Images. The goal is to enhance model interpretability and clinical trust by not only classifying Age-Related Macular Degeneration (AMD) but also localizing disease regions without pixel-level annotations.

## ❓ Problem Statement
**Age-Related Macular Degeneration (AMD)** is a major cause of vision impairment worldwide. While deep learning models can achieve high accuracy in classifying AMD from OCT images, they often lack interpretability because they do not localize the disease regions. Additionally, pixel-level segmentation annotations are scarce and expensive to obtain. Therefore, there is a need for a unified framework that performs accurate AMD classification and weakly supervised segmentation.

## 📂 Dataset: Paima 2021
The project utilizes the **Paima 2021 Dataset**, providing a large and diverse collection of retinal scans.
-   **Total Images**: ~16,000 OCT B-scan images (441 examples).
-   **Classes**:
    1.  **CNV** (Choroidal Neovascularization)
    2.  **DRUSEN**
    3.  **NORMAL**
-   **Resolution**: Resized to **224 × 224**.
-   **Data Split**:
    -   **Training**: 70% (~11,508 images)
    -   **Validation**: 15% (~2,466 images)
    -   **Testing**: 15% (~2,467 images)

## 🧠 Model Architecture
The proposed architecture combines classification and segmentation tasks:
1.  **Shared Encoder (ResNet34)**: Extracts features from input OCT images.
2.  **Classification Head**: Fully Connected (FC) layers predict the disease class (CNV, DRUSEN, NORMAL).
3.  **Grad-CAM Bridge**: A manual implementation that combines features and gradients to generate Attention Maps (Heatmaps). These are thresholded to create **Binary Pseudo-Masks** for weak supervision.
4.  **Segmentation Decoder (U-Net Upsampling)**: Uses the features and pseudo-masks to output a Lesion Segmentation Mask.
5.  **Joint Multi-Task Learning**: The model is trained to minimize both classification and segmentation losses simultaneously.

## 📊 Results
The model achieves high performance on the Test Set:
-   **Classification Accuracy**: **90.44%**
-   **AUC Scores**:
    -   **CNV**: 0.99
    -   **DRUSEN**: 0.97
    -   **NORMAL**: 0.99
-   **Precision/Recall/F1-Score**:
    -   **CNV**: 0.96 / 0.88 / 0.92
    -   **DRUSEN**: 0.85 / 0.91 / 0.88
    -   **NORMAL**: 0.92 / 0.92 / 0.92

## 🛠️ Tech Stack
-   **Deep Learning**: PyTorch, Torchvision (ResNet34)
-   **Image Processing**: OpenCV, Albumentations
-   **Visualization**: Matplotlib, Grad-CAM
-   **Data Handling**: Pandas, NumPy

## 🚀 Installation & Usage
1.  **Clone the Repository**:
    ```bash
    git clone <repository_url>
    cd OCT-Joint-Segmentation-Classification
    ```

2.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run Training/Inference**:
    -   Check the notebooks for training the Joint Multi-Task U-Net.

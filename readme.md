# 🐾 Animal Image Recognition (CNN)
**A deep learning solution for automated animal classification using Convolutional Neural Networks.**

Developed as a course project for the **Neural Networks** subject at the *Faculty of Electrical Engineering (ETF), University of Belgrade*.

## 📖 Project Overview
The goal of this project was to design, train, and evaluate a **Convolutional Neural Network (CNN)** capable of classifying images into 10 different animal categories using the *Animal 10* dataset. 

The project covers the entire machine learning pipeline, from data augmentation and preprocessing to hyperparameter tuning and model evaluation.

### 📈 Performance
* **Final Accuracy:** 83.53% on the test dataset.
* **Model Selection:** The architecture was optimized to balance computational efficiency and classification precision.

## 🛠️ Tech Stack & Libraries
| Component | Technology |
| :--- | :--- |
| **Language** | Python |
| **Environment** | Jupyter Notebook |
| **Deep Learning** | TensorFlow / Keras |
| **Data Handling** | NumPy, Pandas |
| **Visualization** | Matplotlib |

## 📂 Project Structure
* **`best_weights.zip`**: Include best_weights.h5 - The saved weights for the best-performing model iteration. This allows for instant inference without retraining.
* **`Project.ipynb`**: The primary implementation file. Includes:
    * Image preprocessing and normalization.
    * Model architecture definition (Conv2D, MaxPooling, Dropout, etc.).
    * Training loops and validation curves.
* **`Izvestaj.pdf`**: Detailed official project report (Serbian), covering methodology, layer-by-layer analysis, and final result interpretation.
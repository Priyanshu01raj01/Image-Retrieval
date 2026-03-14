# CIFAR-10 Image Retrieval using Machine Learning

## Overview
This project implements an **Image Retrieval System** using the CIFAR-10 dataset and multiple Machine Learning and Deep Learning algorithms. The goal is to retrieve visually similar images from the dataset when a query image is provided.

Several classical machine learning techniques and deep learning models are implemented and compared to analyze their effectiveness in image similarity and retrieval tasks.

This project explores how feature extraction and classification models can be used to build an efficient visual search system.

---

## About CIFAR-10 Dataset
The CIFAR-10 dataset is a popular benchmark dataset used in computer vision research. It contains:

- **60,000 color images**
- **32x32 pixel resolution**
- **10 different classes**
- **6,000 images per class**

### Classes in CIFAR-10
1. Airplane  
2. Automobile  
3. Bird  
4. Cat  
5. Deer  
6. Dog  
7. Frog  
8. Horse  
9. Ship  
10. Truck  

The dataset is widely used for **image classification, object recognition, and deep learning research**.

---

## Algorithms Implemented

### 1. K-Nearest Neighbors (KNN)
A non-parametric algorithm that finds the **k most similar images** in the dataset based on feature similarity.

### 2. K-Means Clustering
An unsupervised learning algorithm used to **group similar images into clusters** based on extracted features.

### 3. Linear Discriminant Analysis (LDA)
A dimensionality reduction technique that maximizes **class separability** while reducing feature dimensions.

### 4. Principal Component Analysis (PCA)
Reduces the dimensionality of image features while retaining the **most important variance information**.

### 5. Support Vector Machines (SVM)
A supervised learning model that finds the **optimal decision boundary** between image classes.

### 6. Artificial Neural Networks (ANN)
A feedforward neural network used to learn **complex feature representations** from image data.

### 7. Convolutional Neural Networks (CNN)
A deep learning architecture specifically designed for image data that automatically learns **spatial features and patterns**.

---


## Technologies Used

- Python
- NumPy
- Scikit-learn
- TensorFlow / PyTorch
- Matplotlib
- OpenCV

---

## Getting Started

### 1. Clone the Repository
```bash 
git clone https://github.com/yourusername/cifar10-image-retrieval-ml.git

cd cifar10-image-retrieval-ml
```

### 2. Install Dependencies
```bash 
pip install numpy scikit-learn tensorflow torch matplotlib opencv-python
```

### 3. Download Dataset
Download the CIFAR-10 dataset from:

https://www.cs.toronto.edu/~kriz/cifar.html

Place the dataset inside the `data/` directory.

### 4. Run the Models
Run the training or evaluation scripts from the `models/` or `notebooks/` folder.

---

## Features

- Image similarity search
- Multiple ML model comparisons
- Dimensionality reduction techniques
- Deep learning based image retrieval
- CIFAR-10 dataset experiments

---

## Future Improvements

- Implement **ResNet / Transfer Learning**
- Add **FAISS for faster image retrieval**
- Build a **web interface for visual search**
- Improve accuracy using **feature embeddings**

---

## Author

**Priyanshu Raj**  
3rd Year B.Tech – Computer Science  
Birla Institute of Technology, Mesra

---

## Acknowledgements

- CIFAR-10 Dataset  
https://www.cs.toronto.edu/~kriz/cifar.html

- Scikit-learn Documentation  
https://scikit-learn.org/

- TensorFlow Documentation  
https://www.tensorflow.org/
# CNN Dog Breeds Classification

A deep learning project that compares the performance of three state-of-the-art Convolutional Neural Network (CNN) architectures for classifying dog breeds.

## 📋 Project Overview

This project implements and compares three popular CNN architectures for multi-class image classification:
- **ResNet50** - Deep residual network with skip connections
- **DenseNet121** - Densely connected convolutional network
- **MobileNetV3Small** - Lightweight model optimized for mobile devices

The goal is to classify images of dogs into 5 different breeds and compare the performance, accuracy, and training time of each model.

## 🐕 Dataset

### Dog Breeds (5 Classes)
1. **Bull Dog**
2. **Chihuahua**
3. **German Shepherd**
4. **Golden Retriever**
5. **Husky**

### Dataset Structure
- **Total Images**: 10,000 (2,000 per breed)
- **Training Set**: 7,000 images (1,400 per breed - 70%)
- **Validation Set**: 2,000 images (400 per breed - 20%)
- **Test Set**: 1,000 images (200 per breed - 10%)

### Data Collection
Images are scraped from Getty Images using Selenium WebDriver with ChromeDriver in headless mode, ensuring high-quality and diverse dog breed images.

## 🏗️ Project Architecture

### 1. Data Preparation Pipeline
- Web scraping with Selenium
- Automated image downloading
- Train/validation/test split
- Directory organization

### 2. Data Preprocessing
Each model uses its specific preprocessing function:
- **ResNet50**: `resnet_preprocess` from `tensorflow.keras.applications.resnet`
- **DenseNet121**: `densenet_preprocess` from `tensorflow.keras.applications.densenet`
- **MobileNetV3**: `mobilenet_preprocess` from `tensorflow.keras.applications.mobilenet_v3`

All images are resized to **224x224** pixels with batch size of **32**.

### 3. Model Training Configuration
- **Optimizer**: Adam (learning_rate=0.0001)
- **Loss Function**: Categorical Cross-Entropy
- **Metrics**: Accuracy
- **Epochs**: 50
- **Input Shape**: (224, 224, 3)
- **Classes**: 5

## 🔬 Methodology

### Model 1: ResNet50
ResNet50 uses residual learning with skip connections to enable training of very deep networks (50 layers). The skip connections help mitigate the vanishing gradient problem.

**Key Features:**
- 50 layers deep
- Residual blocks with skip connections
- Well-suited for complex feature extraction

### Model 2: DenseNet121
DenseNet121 connects each layer to every other layer in a feed-forward fashion. Each layer receives feature maps from all preceding layers.

**Key Features:**
- 121 layers with dense connectivity
- Feature reuse and parameter efficiency
- Better gradient flow

### Model 3: MobileNetV3Small
MobileNetV3Small is designed for mobile and edge devices, using depthwise separable convolutions to reduce computational cost.

**Key Features:**
- Lightweight architecture
- Optimized for speed and efficiency
- Lower parameter count

## 📊 Expected Findings

### Model Performance Comparison

The project evaluates each model based on:

1. **Accuracy Metrics**
   - Training accuracy
   - Validation accuracy
   - Test accuracy

2. **Loss Analysis**
   - Training loss over epochs
   - Validation loss over epochs
   - Convergence behavior

3. **Confusion Matrix**
   - Per-class classification performance
   - Common misclassification patterns
   - Model strengths and weaknesses

4. **Training Time**
   - Time required to train each model
   - Computational efficiency comparison

### Expected Performance Characteristics

**ResNet50:**
- ✅ High accuracy on complex features
- ✅ Robust performance
- ⚠️ Longer training time
- ⚠️ Higher computational cost

**DenseNet121:**
- ✅ Excellent feature reuse
- ✅ Memory efficient during training
- ✅ Strong gradient flow
- ⚠️ Moderate inference speed

**MobileNetV3Small:**
- ✅ Fastest training and inference
- ✅ Lowest computational requirements
- ✅ Suitable for deployment on mobile devices
- ⚠️ May have slightly lower accuracy than deeper models

## 📈 Evaluation Metrics

The notebook generates comprehensive visualizations:

1. **Training History Plots**
   - Accuracy curves (training vs validation)
   - Loss curves (training vs validation)

2. **Confusion Matrices**
   - Visual representation of classification results
   - Identification of commonly confused breeds

3. **Performance Metrics**
   - Final test accuracy
   - Per-class precision and recall
   - Training time comparison

## 🚀 Getting Started

### Prerequisites
```bash
pip install tensorflow numpy matplotlib scikit-learn pillow selenium requests
```
<!--
### Running the Project

1. **Data Collection** (Optional - if you want to collect fresh data)
   ```python
   # Run the web scraping cells to download images
   # Note: Requires ChromeDriver for Selenium
   ```

2. **Load Existing Dataset**
   ```python
   # Set paths to your train/valid/test directories
   train_path = '/path/to/datasets/train'
   valid_path = '/path/to/datasets/valid'
   test_path = '/path/to/datasets/test'
   ```

3. **Train Models**
   - Execute the notebook cells sequentially
   - Each model section (ResNet50, DenseNet121, MobileNetV3) can be run independently

4. **Evaluate Results**
   - View accuracy and loss plots
   - Analyze confusion matrices
   - Compare training times
-->
## 💾 Model Saving

Trained models are saved in two formats:
- `.h5` format (legacy)
- `.keras` format (recommended)

Models can be saved locally or to Google Drive if running on Colab.

## 🔧 Technology Stack

- **Deep Learning Framework**: TensorFlow/Keras
- **Data Processing**: NumPy, PIL
- **Visualization**: Matplotlib
- **Model Evaluation**: scikit-learn
- **Web Scraping**: Selenium
- **Development Environment**: Jupyter Notebook / Google Colab

## 📝 Key Insights

### Why Compare These Models?

1. **ResNet50**: Industry standard for image classification with proven track record
2. **DenseNet121**: Addresses limitations of ResNet with dense connections
3. **MobileNetV3**: Demonstrates trade-offs between accuracy and computational efficiency

### Practical Applications

- **Pet Recognition Apps**: Helping users identify dog breeds
- **Veterinary Systems**: Assisting in breed identification for medical records
- **Animal Shelters**: Automated breed classification for adoption systems
- **Mobile Deployment**: MobileNetV3 results inform edge device deployment decisions

## 🎯 Project Outcomes

This project demonstrates:
- ✅ Transfer learning with pre-trained architectures
- ✅ Multi-class image classification
- ✅ Model comparison and benchmarking
- ✅ Data pipeline development
- ✅ Performance evaluation techniques

## 🤝 Contributing

Feel free to fork this project and experiment with:
- Additional dog breeds
- Different CNN architectures (VGG, EfficientNet, etc.)
- Data augmentation techniques
- Hyperparameter tuning
- Ensemble methods

## 📄 License

This project is open source and available for educational purposes.

## 👥 Author

**Naim Hakimi**

---

*Note: This is an educational project demonstrating CNN architecture comparison for image classification tasks.*

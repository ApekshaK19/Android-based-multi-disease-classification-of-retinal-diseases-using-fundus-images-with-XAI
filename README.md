# Android-based-multi-disease-classification-of-retinal-diseases-using-fundus-images-with-XAI
## **Project Overview**

Retinal diseases are a major cause of vision impairment and blindness. Early identification of retinal abnormalities is essential for timely diagnosis and treatment.

This project aims to develop a deep learning-based system for classifying retinal diseases using fundus images. It utilizes transfer learning with the VGG16 architecture to classify retinal images into four categories: Branch Retinal Vein Occlusion (BRVO), Central Retinal Vein Occlusion (CRVO), Diabetic Retinopathy (DR), and Normal.

To improve the interpretability of the model, Grad-CAM (Gradient-weighted Class Activation Mapping) is incorporated to generate visual heatmaps highlighting the regions of retinal images that influence the model's predictions.

An interactive interface is developed using Gradio to allow users to upload retinal images and view the predicted disease category along with its corresponding Grad-CAM visualization.

## **Objectives**

- Develop a deep learning model for multi-class retinal disease classification.
- Apply transfer learning using the pretrained VGG16 architecture.
- Classify fundus images into four retinal categories.
- Integrate Grad-CAM to explain model predictions visually.
- Develop an interactive interface for image upload and prediction.
- Improve transparency and interpretability in automated retinal disease screening.
  
## **Dataset**

Dataset: Retinal Fundus Multi-Disease Image Dataset (RFMiD)

Source: Kaggle – Andrew MVD

Dataset Link: https://www.kaggle.com/datasets/andrewmvd/retinal-disease-classification

The dataset is divided into three subsets:
- Training Set
- Validation Set
- Testing Set
  
Classification Categories

Class	Disease

1.	Branch Retinal Vein Occlusion (BRVO)
2.	Central Retinal Vein Occlusion (CRVO)
3.	Diabetic Retinopathy (DR)
4.	Normal

## **Model Architecture**
The project uses a pretrained VGG16 model with ImageNet weights as the feature extraction backbone.

Architecture Components

1. Input Layer: Accepts retinal fundus images of size 224 × 224 × 3.
2. VGG16: Extracts deep visual features from retinal images.
3. Flatten Layer: Converts extracted feature maps into a one-dimensional feature vector.
4. Dense Layer: Contains 512 neurons with ReLU activation.
5. Output Layer: Uses Softmax activation to predict one of the four classes.
   
The pretrained VGG16 layers are frozen during training, and the additional classification layers are trained for the retinal disease classification task.

## Training Configuration

| Parameter | Value |
|:----------|:------|
| Architecture | VGG16 |
| Pretrained Weights | ImageNet |
| Input Size | 224 × 224 |
| Batch Size | 32 |
| Optimizer | Adam |
| Loss Function | Categorical Crossentropy |
| Activation | ReLU, Softmax |
| Maximum Epochs | 20 |
| Early Stopping | Enabled |
| Learning Rate Reduction | Enabled |

Explainable AI (XAI)

Grad-CAM :

Grad-CAM is used to understand which regions of a retinal image contribute to the model's classification.

The implementation uses the block5_conv3 layer of VGG16 to generate class-specific activation heatmaps.

## **Working Process:**

1. Input fundus image is passed through the trained model.
2. The predicted class is identified.
3. Gradients of the predicted class are calculated.
4. Feature maps and gradients are combined to generate a heatmap.
5. The heatmap is resized and overlaid on the original retinal image.
This provides a visual explanation of the model's prediction.

Interactive User Interface

The project incorporates a Gradio-based interface that allows users to interact with the trained classification model.

Features

- Upload retinal fundus images.
- Automatic image preprocessing.
- Predict the retinal disease category.
- Display the predicted class.
- Generate and display Grad-CAM heatmaps.
- Visualize the important regions influencing the prediction.
  
## **Model Evaluation**
The trained model is evaluated using unseen test images.

Evaluation techniques include:

- Test Accuracy
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score
The confusion matrix and classification report are used to analyze the classification performance across all four categories.

## **Technologies Used**

- Python
- TensorFlow
- Keras
- VGG16
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Grad-CAM
- Gradio
- Jupyter Notebook 

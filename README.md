# SCT_ML_4
# Hand Gesture Recognition using CNN

This project was completed as **Task 4** for the **SkillCraft Technology Machine Learning Internship**.

## Objective

Develop a **Hand Gesture Recognition** model that accurately identifies and classifies different hand gestures from image data, enabling intuitive human-computer interaction and gesture-based control systems.

## Dataset

* **Dataset:** LeapGestRecog
* **Source:** Kaggle (GTI-UPM)
* **Total Images:** 20,000
* **Gesture Classes:** 10
* **Subjects:** 10

## Technologies Used

* Python
* Google Colab
* TensorFlow / Keras
* OpenCV
* Matplotlib

## Model Architecture

The model is built using a **Convolutional Neural Network (CNN)** with the following layers:

* Conv2D (32 filters) + MaxPooling
* Conv2D (64 filters) + MaxPooling
* Conv2D (128 filters) + MaxPooling
* Flatten Layer
* Dense (128 neurons)
* Dropout (0.5)
* Softmax Output Layer (10 Classes)

## Project Workflow

1. Downloaded the LeapGestRecog dataset using the Kaggle API.
2. Loaded grayscale gesture images using `ImageDataGenerator`.
3. Resized all images to **64 × 64** pixels.
4. Split the dataset into **80% training** and **20% validation**.
5. Built and compiled a CNN model using TensorFlow/Keras.
6. Trained the model for **5 epochs**.
7. Evaluated the model on the validation dataset.
8. Visualized training and validation accuracy.
9. Predicted hand gesture classes for sample images.

## Results

* Successfully trained a CNN model for **10 hand gesture classes**.
* Achieved high training accuracy with improving validation accuracy over multiple epochs.
* Generated an accuracy graph showing the learning progress of the model.

## Output

* Sample hand gesture images
* CNN model summary
* Training and validation accuracy
* Accuracy graph
* Predicted gesture labels

## How to Run

1. Open the notebook in **Google Colab**.
2. Configure the Kaggle API using `kaggle.json`.
3. Download and extract the LeapGestRecog dataset.
4. Run all notebook cells in order.
5. View the training results, accuracy graph, and gesture predictions.

## Internship

**SkillCraft Technology – Machine Learning Internship**

**Task 4:** Hand Gesture Recognition using Convolutional Neural Networks (CNN).

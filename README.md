# Sign Language MLP Classifier

An Artificial Neural Network (Multilayer Perceptron) built to classify 28x28 pixel hand gesture images from the Sign Language MNIST dataset across 10 distinct gesture classes.

## Project Overview

This project processes pixel data from hand gesture images to classify sign language gestures. Built as part of the Girls Who Code program, the model uses a multilayer perceptron network to evaluate accuracy across classes and generate confusion matrices to analyze visual gesture overlap.

## Model Pipeline & Key Metrics

* **Data Preprocessing:** Standardized 28x28 grayscale pixel inputs flattened into a 784-feature input vector.
* **Model Architecture:** Multilayer Perceptron configured with a 784-node input layer, a 25-node hidden layer, and a 10-node output layer ($784 \rightarrow 25 \rightarrow 10$).
* **Performance Evaluation:**
  * **Overall Training Accuracy:** ~96.4%
  * **Overall Validation Accuracy:** ~80.0%
* **Class-Specific Breakdown:**
  * **100% Accuracy:** Classes 0, 2, 3, 4, 6, 10
  * **50% Accuracy:** Classes 1, 5, 7, 8
* **Confusion Matrix Insights:** Pinpoints specific gesture misclassifications where hand shapes overlap (e.g., Class 1 misidentified as Class 3, Class 5 as Class 1, Class 7 as Class 3, and Class 8 as Class 0).

## Built With

* **Python**
* **Pandas:** Data loading and manipulation.
* **NumPy / Scikit-Learn:** Matrix operations, model evaluation metrics, and confusion matrix generation.
* **GWCutilities:** Formatting and helper utilities for console output execution.

## File Structure

* `main.py` - Core script handling training predictions, validation metrics, confusion matrix computation, and insight outputs.
* `sign_mnist_13bal_train.csv` - Balanced training dataset (110 samples).
* `sign_mnist_13bal_test.csv` - Balanced validation dataset (20 samples).
* `DataDumper.py` - Helper utility for data loading and preprocessing.
* `DisplayClassHist.py` - Visualization tool for displaying class distributions.
* `ShowPixelGrid.py` & `ClassViewer.py` - Scripts for viewing raw pixel grids and image samples.

## Author

Created by Srinitha Manthri as part of the Girls Who Code program.

# Neural Network from Scratch – Letter Recognition (A, B, C)

## Overview
This project implements a simple feedforward neural network from scratch using only NumPy.  
The goal is to classify images of letters **A**, **B**, and **C** represented as binary pixel patterns.  
Each letter is encoded as a 5×6 (30-pixel) binary array, flattened into a 1D vector.

The project demonstrates the complete process of building a neural network manually — including weight initialization, forward propagation, loss calculation, backpropagation, and gradient descent — without using any external deep learning libraries such as TensorFlow or PyTorch.

---

## Objectives
- Understand how feedforward neural networks work at the fundamental level.
- Implement all core operations using NumPy only.
- Train the network to classify letters A, B, and C.
- Visualize the training process using loss and accuracy graphs.
- Test the trained model with input images.

---

## Approach
1. **Data Preparation**
   - Created binary image matrices (5×6) for the letters A, B, and C.
   - Flattened each matrix into a 30-dimensional input vector.

2. **Model Architecture**
   - Input layer: 30 neurons (corresponding to 30 pixels).
   - Hidden layer: 5 neurons with sigmoid activation.
   - Output layer: 3 neurons (one for each letter class) with sigmoid activation.

3. **Forward Propagation**
   - The input passes through the hidden layer and output layer using the sigmoid activation function.
   - The output represents the predicted probability for each class.

4. **Loss Function**
   - Mean Squared Error (MSE) is used to compute the difference between predicted and actual outputs.

5. **Backpropagation**
   - Implemented manually using partial derivatives of the loss function.
   - Updated weights using gradient descent with a learning rate (α).

6. **Training**
   - The model runs for multiple epochs, calculating average loss and accuracy at each step.
   - Plots are generated for visualization using matplotlib.

7. **Testing**
   - The trained model is used to classify unseen binary patterns.
   - The predicted class (A, B, or C) is displayed along with the image.

---

## Technologies Used
- Python 3.x  
- NumPy  
- Matplotlib  
- Jupyter Notebook

---

## Files
- `neural-network-classifier.ipynb` – Jupyter Notebook containing all code for the neural network.
- `README.md` – Project documentation file.

---

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Pujakurde/Neural-Network-From-Scratch.git

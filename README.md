# MNIST Image Denoising using Convolutional Autoencoder

This project demonstrates how to remove noise from handwritten digit images using a **Convolutional Autoencoder** built with TensorFlow and Keras. The model is trained on the MNIST dataset to reconstruct clean images from noisy inputs.

## Features
- Uses the MNIST handwritten digits dataset
- Adds Gaussian noise to images
- Builds a Convolutional Autoencoder
- Trains the model to reconstruct clean images
- Compares Original, Noisy, and Denoised images
- Saves the trained model for future use

##Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

## Project Workflow
1. Load the MNIST dataset.
2. Normalize and reshape the images.
3. Add Gaussian noise.
4. Build the Convolutional Autoencoder.
5. Train the model.
6. Generate denoised images.
7. Visualize results and training loss.
8. Save the trained model.

## Results
The autoencoder successfully learns to remove noise from handwritten digit images while preserving important features, producing cleaner reconstructed images.

## Files
- `Autoencoder_Denoising_shrirang.ipynb` – Complete implementation
- `mnist_denoising_autoencoder.keras` – Trained model (generated after training)


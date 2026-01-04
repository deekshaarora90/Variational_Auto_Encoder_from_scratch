# Variational Autoencoder (VAE) on MNIST

This project implements a **Variational Autoencoder (VAE)** from scratch in PyTorch to learn a continuous latent representation of handwritten digits from the **MNIST dataset**.  
It includes full training, sampling, and visualization of the learned 2D latent space.

---

##  Overview

A Variational Autoencoder is a generative model that learns a compressed latent distribution to reconstruct input data.  
This implementation uses fully connected layers for both the encoder and decoder, and visualizes the latent space of digits in 2D.

---

## Setup

### Requirements
Install the dependencies using:

```bash
pip install torch torchvision numpy matplotlib
```
